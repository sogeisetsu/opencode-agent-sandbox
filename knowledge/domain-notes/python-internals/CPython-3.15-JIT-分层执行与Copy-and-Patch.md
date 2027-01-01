# CPython 3.15 的 JIT：字节码解释器与 Copy-and-Patch 分层

> 依据：本机实跑（仅 Python 3.12.10，无 3.15 JIT 构建）+ CPython 3.15 分支源码核对（`Include/internal/pycore_backoff.h`、`Python/jit.c`、`Tools/jit/template.c`、`Tools/jit/README.md`、`InternalDocs/jit.md`）+ 官方文档（What's New 3.15、configure 文档、PEP 836）。**没有**在本机构建或运行 3.15 JIT；运行时行为与性能数字为源码级或文档级。未核实项见文末。有效窗口：Python 3.15 / 2027-01 前后。

## 结论

- 3.15 的 JIT 不是替换解释器的新引擎，而是自适应解释器（历史上叫 Tier 1）旁的一条 Tier 2 旁路：先照常解释执行并自适应特化单条字节码；热点出现后把一段实际执行路径录成 uops 并优化，再用构建期预编译好的 stencil 拼出机器码（Copy-and-Patch），挂到 executor 上。
- 没启用 JIT 时，执行链停在字节码：CPU 跑的是解释器自身的机器码，Python 字节码始终是数据。
- stencil 是**构建期输入**，不是运行时的分支；终端运行 Python 不需要装 LLVM。

## 执行路径总览

```mermaid
flowchart TD
    SRC["hello.py 源码"] --> AST["解析成 AST"]
    AST --> BC["编译成字节码<br/>code object：2 字节一条指令"]
    BC --> PYC[".pyc 缓存<br/>__pycache__"]
    PYC --> MODE{"JIT 已构建且本次运行启用？"}

    subgraph NOJIT["未启用 JIT：停在字节码"]
        direction TB
        T1["自适应解释器（Tier 1）<br/>取指令 → 分派到 C 处理函数<br/>分派：computed goto / tail call / switch"]
        SPEC["自适应特化<br/>单条指令就地改写<br/>如 BINARY_OP_ADD_INT"]
        CPU1["CPU 执行解释器自身的机器码<br/>Python 字节码始终是数据"]
        DONE["程序跑完"]
        T1 --> SPEC --> CPU1 --> DONE
    end

    MODE -- "否" --> T1

    subgraph JIT["启用 JIT：解释器 + 热点旁路"]
        direction TB
        T2["自适应解释器照常执行<br/>+ 同样的自适应特化<br/>（分派方式同上）"]
        CNT{"热点判定：计数器归零？<br/>JUMP_BACKWARD 回边：默认 4000<br/>RESUME 入口：默认 8190"}
        OPT["trace 录制：记录实际执行路径<br/>字节码逐条翻译成 uops<br/>→ 优化（类型特化/常量传播/寄存器分配）"]
        CP["Copy-and-Patch<br/>按 trace 拼接 stencil + 回填操作数与地址"]
        EXE["executor 挂到 code object<br/>起始指令替换为 ENTER_EXECUTOR"]
        RUN["CPU 执行运行时生成的机器码"]
        GUARD{"guard 失败 / 不支持的操作<br/>/ 异常？"}
        SIDE["side exit（EXIT_IF）<br/>可能触发录制另一条 trace"]
        DEOPT["deopt（DEOPT_IF）<br/>直接回 Tier 1，不录制"]

        T2 --> CNT
        CNT -- "否：冷代码继续解释执行" --> T2
        CNT -- "是：热点" --> OPT --> CP --> EXE --> RUN --> GUARD
        GUARD -- "否：继续跑机器码" --> RUN
        GUARD -- "是：side exit" --> SIDE --> T2
        GUARD -- "是：deopt" --> DEOPT --> T2
    end

    MODE -- "是" --> T2

    BUILD[("构建 CPython 时<br/>LLVM 21 把每种 uop 的 C 模板<br/>编译成机器码 stencil")] -. "作为输入" .-> CP
```

读图补充：

- 两条路径共用「源码 → AST → 字节码 → `.pyc`」这段，有没有 JIT 都一样。
- 热点触发点不止回边：图中并列画出 `JUMP_BACKWARD` 回边（默认 4000）和 `RESUME` 函数入口（默认 8190）；任一位置的计数器归零都会进入追踪。函数入口阈值更高，用来让函数先热起来、便于内联。
- 退出分成两类：side exit（`EXIT_IF` 型守卫失败）可能触发录制另一条 trace；deopt（`DEOPT_IF`）直接回 Tier 1、不触发录制；终止符是 `_EXIT_TRACE` / `_DEOPT`。
- 分派方式不一定是 `switch`：取决于构建方式（computed goto / tail call / switch）；3.15 官方 Windows 64 位二进制改用 tail-calling interpreter。

## 分层拆解

### Tier 1：字节码与自适应特化

- 每条指令占 2 字节（3.6 起），指令后可跟内联缓存条目；一个 code object 带字节码、常量、名字表和 `co_executors` 等字段（文档级）。
- 自适应特化把单条通用指令就地改写成带类型假设的专用指令（如 `BINARY_OP` → `BINARY_OP_ADD_INT`），靠内联缓存记录类型信息；这是 PEP 659 引入的机制（文档级）。
- 本机 Python 3.12.10 实测：热调用 100 次后 `dis.get_instructions(f, adaptive=True)` 输出含 `LOAD_FAST__LOAD_FAST`、`BINARY_OP_ADD_INT`（已验证，属 3.12 同类机制，不是 3.15 实测）。
- 没有 JIT 时，CPU 执行的是解释器（`ceval`）自身的机器码；Python 代码的指令流只是数据（源码级/机制结论）。

### 热点计数器（3.15 的数值）

| 触发位置 | 初值 | 初值 backoff | 失效/重启后 |
|---|---|---|---|
| `JUMP_BACKWARD`（循环回边） | 4000 | 6 | 8190 |
| `RESUME`（函数入口） | 8190 | 6 | 8190 |
| side exit 温度 | 4000 | 6 | 8190 |

- 依据：`Include/internal/pycore_backoff.h` 中 `JUMP_BACKWARD_INITIAL_VALUE 4000`、`RESUME_INITIAL_VALUE 8190`、`SIDE_EXIT_INITIAL_VALUE 4000`，均配 `*_INITIAL_BACKOFF 6`；`value_and_backoff_next` 表在 backoff=6 时给出 `MAKE_VALUE_AND_BACKOFF(8190, 6)`（源码级）。
- 计数器是 16 位：13 位倒数值 + 3 位 backoff；`backoff_counter_triggers` 在值为 0 且 backoff 不为 7（UNREACHABLE）时触发（源码级）。
- 归零后进入 tracing mode：调用 `_PyJit_TryInitializeTracing`，在追踪解释器里用 `TRACE_RECORD` 记录上一条指令和活跃值（源码级，`InternalDocs/jit.md`）。
- 阈值可用环境变量调整：`PYTHON_JIT_JUMP_BACKWARD_INITIAL_VALUE` / `..._BACKOFF`、`PYTHON_JIT_RESUME_INITIAL_*`、`PYTHON_JIT_SIDE_EXIT_INITIAL_*`；`PYTHON_JIT_STRESS=1` 把默认值压低到 63 / 127 / 63，用于压力测试（源码级，`Python/pystate.c`）。
- 退避表为 1 / 6 / 30 / 126 / 508 / 2052 / 8190，最高 backoff 6：编译器失效后不会马上重录，避免「编译—失效—再编译」反复抖动；源码注释还要求初值大于自适应冷却值 52（源码级）。

### Tier 2：trace 录制 → uops → 优化

- 3.15 换了 tracing frontend：记录**实际执行路径**及其活跃值，而不是 3.14 及以前那样估计路径（文档级，What's New 3.15；PEP 836 也称 3.15 为「JIT tracer rewritten to recording」）。
- 追踪过程中每条字节码经 `_PyJit_translate_single_bytecode_to_trace` 翻译成一段 uops；录制结束由 `_PyOptimizer_Optimize` 优化并构造 `_PyExecutorObject`（源码级，`InternalDocs/jit.md`）。
- 优化器对 uops 做类型分析：类型特化、守卫消除、常量传播、冗余引用计数消除、唯一引用对象上的 int/float 就地运算，以及 3.15 新增的基本寄存器分配（文档级/源码级）。
- executor 存在 code object 的 `co_executors` 数组里；trace 的起始指令被替换为 `ENTER_EXECUTOR`，其 `oparg` 是 executor 在数组中的下标（源码级，`InternalDocs/jit.md`；`Lib/dis.py` 里 `get_executor` 也按该 opcode 取 executor）。

### Copy-and-Patch 与 stencil

- 构建期：`regen-jit` 目标读取 `Python/executor_cases.c.h`（由 `Python/bytecodes.c` 生成），把每种 uop 的实现填进 `Tools/jit/template.c` 的模板，由 LLVM 21 编译成机器码函数，汇总生成 `jit_stencils.h`，再由 `Python/jit.c` include（源码级，`InternalDocs/jit.md`、`Tools/jit/README.md`）。
- 模板里用 `PATCH_VALUE` 留出操作数空洞，`PATCH_JUMP` / `TIER2_TO_TIER2` 用 `musttail` 保持续延式尾调用；运行时 `_PyJIT_Compile(executor, trace, length)` 按 trace 顺序拼接各 uop 的代码与数据，回填立即数、目标地址、GOT 槽和跳板（源码级，`Python/jit.c`、`Tools/jit/template.c`）。
- 内存先可写地拼装，再 `mark_executable` 改成只读可执行并刷新指令缓存，不留下既可写又可执行的页（源码级，`Python/jit.c`）。
- 构建需 LLVM 21 及 `clang`、`llvm-readobj`、`llvm-objdump`、`llvm-dwarfdump`；运行不需要 LLVM（文档级，`Tools/jit/README.md`）。

### 执行、退出与失效

- 全 JIT 构建：`ENTER_EXECUTOR` 跳到 executor 的 `jit_code`；只建「JIT 解释器」（`--enable-experimental-jit=interpreter`）时跳 `tier2_dispatch`，用 switch 解释 uops，仅用于调试 JIT（源码级/文档级）。
- 守卫失败时走 side exit 或 deopt：前者可能触发新 trace，后者直接回 Tier 1；终止符为 `_EXIT_TRACE` / `_DEOPT`（源码级，`InternalDocs/jit.md`、`Python/optimizer.c`）。
- executor 同时登记在解释器状态的 `executor_blooms` / `executor_ptrs` 数组里；构造时引用到的对象、类型等发生变化时可触发失效（源码级，`InternalDocs/jit.md`）。

## 启用方式与 3.15 现状

| 构建/运行 | 行为 |
|---|---|
| `--enable-experimental-jit=no`（默认） | 不构建 JIT |
| `--enable-experimental-jit=yes` | 构建并默认启用；`PYTHON_JIT=0` 可关 |
| `--enable-experimental-jit=yes-off` | 构建但默认关闭；`PYTHON_JIT=1` 可开 |
| `--enable-experimental-jit=interpreter` | 只启用 JIT 的 uop 解释器（调试用）；`PYTHON_JIT=0` 可关 |

- 上表来自官方 configure 文档（文档级）。`PYTHON_JIT` 在进程启动时读取（文档级）。
- 官方 Windows、macOS 3.15 二进制**内置** JIT 但默认关闭，用 `PYTHON_JIT=1` 开启（文档级，PEP 836 所述）。
- 查询：`sys._jit.is_available()`（是否构建进 JIT）、`is_enabled()`（本次进程是否启用）、`is_active()`（当前最顶层帧是否正在执行 JIT 代码；不能用来判断某段代码是否已编译）（源码级/文档级）。注意 `-E` / `-I` 会忽略 `PYTHON*` 环境变量，`PYTHON_JIT=1` 随之失效（标准行为，未实测）。
- 性能口径（官方，未本机复现）：3.15 的 What's New 报告 x86-64 Linux 相对解释器 7–8% 几何平均、AArch64 macOS 相对 tail-calling interpreter 11–12%；单个 benchmark 约 15% 慢到 100%+ 快。PEP 836 概括为各 Tier 1 平台约 4–12%（文档级）。
- 3.15 相比 3.14 的升级：LLVM 21、新 tracing frontend、基本寄存器分配、更多优化（常量传播、引用计数消除、int/float 就地运算）、GDB 与 GNU `backtrace()` 穿过 JIT 帧的栈展开、更好的机器码生成与更低内存（文档级，What's New 3.15）。

## 版本脉络与 2026 年的转折

- 3.11：自适应解释器（PEP 659）；3.12：字节码 DSL 与 uops 重构；3.13：引入实验性 JIT（PEP 744，Copy-and-Patch，opt-in）；3.14：继续重构；3.15：trace recording 前端、寄存器分配等（文档级，PEP 836）。
- PEP 836（JIT Go Brrr：把 JIT 变成受支持特性的路线图）状态为 **Withdrawn**，Resolution 日期 2026-10-19（文档级，PEP 页面）。讨论与二手报道称 Steering Council 此前设过六个月窗口，未获接受的 PEP 意味着 JIT 代码将离开 `main`、预计在 3.16 周期移除——这部分只到报道级，未在官方提交中核实。
- 2027-01-01 读取的 `main` 分支核对：`Include/internal/pycore_backoff.h` 仍存在且保留 JIT 相关阈值，`Python/optimizer.c` 仍调用 `_PyJIT_Compile`（源码级）→ 截至该日 JIT 代码仍在 `main`。
- Python 3.15.0 于 2026-10-09 发布并保留实验性 JIT（文档级）；它在这几个版本里始终是可选启用的实验特性。

## 常见误读

| 说法 | 事实 |
|---|---|
| 3.15 默认开启 JIT | 默认构建不包含 JIT；官方 Windows/macOS 二进制内置但默认关闭；要 `PYTHON_JIT=1` 或 `=yes` 构建 |
| 没 JIT 构建就没有 Tier 2 | 默认 `=no` 确实没有；但 `=interpreter` 会启用只解释 uops 的 Tier 2 解释器，用于调试 |
| stencil 是运行时生成的 | 构建期由 LLVM 21 生成；运行时只做拼接与地址回填 |
| JIT 把字节码改写成机器码、字节码消失 | 字节码保留，起始指令改成 `ENTER_EXECUTOR` 跳进 executor；Tier 1 仍是常态与回退路径 |
| 编译一次就永久有效 | 有类型等守卫；失效后 executor 可作废，计数器按退避重启 |
| JIT 会编译所有函数 | 只编译达到阈值的热点 trace/代码；冷代码继续解释执行 |
| Copy-and-Patch 是手写汇编 | 模板由 LLVM 从 C 模板编译而来，CPython 自动生成模板代码 |
| 阈值 4000 等于循环 4000 次必编译 | 4000 只是「尝试追踪」的触发点；录制可能中止，编译出的代码也可能随即失效并退避 |
| JIT 会一直留在 `main` | PEP 836 已撤回；截至 2027-01-01 代码仍在，后续以官方为准 |

## 验证记录（2027-01-01）

- 本机：`python --version` → `Python 3.12.10`；`sys._jit` 不存在（3.12）。本机未安装或构建 3.15 JIT，无法实测其运行行为。
- 本机 3.12.10 实测自适应特化：对 `def f(a, b): return a + b` 热调用 100 次后，`adaptive=True` 反汇编得到 `LOAD_FAST__LOAD_FAST`、`BINARY_OP_ADD_INT`（说明 Tier 1 的「单条指令就地改写」这层机制存在；不是 3.15 实测）。
- 源码核对（CPython 3.15 分支）：`Include/internal/pycore_backoff.h` 的 4000 / 8190 / backoff 6 / 退避表 8190；`Python/jit.c` 的 `_PyJIT_Compile`、`stencil_groups`、`mark_executable`；`Tools/jit/template.c` 的 `PATCH_VALUE` / `PATCH_JUMP`；`Tools/jit/README.md` 的 LLVM 21 与 configure 说明；`InternalDocs/jit.md` 的追踪、executor、`ENTER_EXECUTOR`、invalidating 说明。
- 文档核对：What's New 3.15 的 JIT 章节（7–8% / 11–12%）、configure 文档的四值说明、PEP 836 状态（Withdrawn，2026-10-19）。
- `main` 分支核对（2027-01-01）：`Python/optimizer.c` 仍调用 `_PyJIT_Compile`，`Include/internal/pycore_backoff.h` 仍有 JIT 初值，未移除。

## 未核实项

- 未在 3.15 JIT 构建上运行任何基准或验证 deopt/side exit 行为；所有运行时与性能结论为源码级/文档级。
- `sys._jit` 三接口在 3.15 的实际返回值只从源码/文档确认，未实跑；`-E` / `-I` 使 `PYTHON_JIT` 失效是标准行为推断，未单独实测。
- PEP 836 撤回后 JIT 从 `main` 移除的具体时间、PR 与 3.16 最终形态，只有二手报道，无官方提交核对。
- 3.16 之后的设计（例如是否改回 method frontend）仅见已撤回的 PEP 836，不能当作已定事项。
