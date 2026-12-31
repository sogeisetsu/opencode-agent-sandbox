# deepseek-harness/ —— 类内索引

本目录是整个 `knowledge/` 里关于 **DeepSeek Harness（DSH）** 的知识，目前 28 篇，按下面的六组分为三级子文件夹（`01-config-identity/`、`02-model-credentials/`、`03-permissions-sandbox/`、`04-plugins-mcp/`、`05-runtime-process/`、`06-session-capabilities/`），本 `README.md` 留在目录根部作为入口。总索引在 [knowledge/README.md](../../README.md)，这里只负责回答两件事：**每篇讲什么**、**它们之间怎么接**。

DSH 走 nightly 预发布，**多数篇**开头标了「核对」日期作为有效窗口起点；没标日期的按文内版本号判断。**读之前先看日期**，一个 rc 周期之外的行为要按当次版本复核。

## 怎么用

| 你想干什么 | 先看哪篇 |
|---|---|
| 改配置、找某个设置落在哪个文件 | [配置分层与目录.md](01-config-identity/配置分层与目录.md) |
| 搞清 profile 和预设到底谁管谁 | [Profile与预设-两层边界.md](01-config-identity/Profile与预设-两层边界.md) |
| 换模型、接自建网关、配子代理能用的模型 | [模型与provider配置.md](02-model-credentials/模型与provider配置.md) |
| 弄明白模型页那个绿点/红点是什么意思 | [模型设置的状态圆点.md](02-model-credentials/模型设置的状态圆点.md) |
| 配 key、查某条凭据从哪来 | [凭据体系与密钥打码.md](02-model-credentials/凭据体系与密钥打码.md) |
| 装插件、插件装了不生效、卸载有残留 | [插件体系与安装.md](04-plugins-mcp/插件体系与安装.md) |
| 改完插件要不要重启 / 刷新页面 | [插件热加载-三条通道与两个门槛.md](04-plugins-mcp/插件热加载-三条通道与两个门槛.md) |
| 想装第三方插件、担心安全 | [插件安全评审方法论.md](04-plugins-mcp/插件安全评审方法论.md) |
| 原生缺什么、该补哪个插件 | [插件生态-原生短板与包名核实.md](04-plugins-mcp/插件生态-原生短板与包名核实.md) |
| 把 Pi 接进 DSH / 在 DSH 里跑 Pi 扩展 / 迁移 Pi 会话 | [Pi连接-DSH与Pi桥接方案.md](04-plugins-mcp/Pi连接-DSH与Pi桥接方案.md) |
| shell 被拒、workspace 里写不进去 | [Windows沙箱-已有子目录不可写.md](03-permissions-sandbox/Windows沙箱-已有子目录不可写.md)、[权限-沙箱与提权.md](03-permissions-sandbox/权限-沙箱与提权.md) |
| 判断当前是桌面版还是浏览器版 | [运行环境-Desktop还是浏览器Web.md](05-runtime-process/运行环境-Desktop还是浏览器Web.md) |
| 自己起一个 web 端、想让它常驻 | [Web进程-启动常驻与Desktop共存.md](05-runtime-process/Web进程-启动常驻与Desktop共存.md) |
| 桌面版为什么占内存、社区 Tauri/GPUI 重写能不能用 | [Desktop壳与社区重写版-资源占用与选型.md](05-runtime-process/Desktop壳与社区重写版-资源占用与选型.md) |
| 让模型定时跑任务 | [自动化任务-Schedule机制与归档边界.md](06-session-capabilities/自动化任务-Schedule机制与归档边界.md) |
| 会话太长、压缩会不会丢东西 | [压缩-遮蔽边界与缓存代价.md](06-session-capabilities/压缩-遮蔽边界与缓存代价.md) |
| 轨迹面板看不懂、`run_code` 没出现 | [轨迹视图与run_code渲染.md](06-session-capabilities/轨迹视图与run_code渲染.md)、[run_code-双通道-工具化编排.md](06-session-capabilities/run_code-双通道-工具化编排.md) |
| 统计页签里的「工具用时」怎么算的 | [统计页签-工具用时.md](06-session-capabilities/统计页签-工具用时.md) |
| 累计 token 和上下文占用两个数为什么不一样、MCP 与 Skill 每轮怎么收钱 | [累计token与上下文占用-MCP与Skill重放.md](06-session-capabilities/累计token与上下文占用-MCP与Skill重放.md) |
| `/plan` 到底拦不拦改动 | [计划模式-plan-mode.md](06-session-capabilities/计划模式-plan-mode.md) |
| 搜索有时有、有时没有 | [Web搜索与抓取.md](02-model-credentials/Web搜索与抓取.md) |
| 回复里的价格符号不见了 | [聊天输出-成对美元符号被当行内公式.md](06-session-capabilities/聊天输出-成对美元符号被当行内公式.md) |
| AGENTS.md 为什么有的模式不读 | [预设-人格与指令挂载.md](01-config-identity/预设-人格与指令挂载.md)、[工作区-会话与指令链.md](01-config-identity/工作区-会话与指令链.md) |
| 子代理和「团队协作」是什么关系、要不要开任务板 | [子代理与团队模式-两层关系与开关.md](06-session-capabilities/子代理与团队模式-两层关系与开关.md) |
| 配 MCP、迁到 0.3.0 新写法、凭据注入 / 传输、MCP 挂不上、连接器页 | [MCP-配置凭据传输与排障.md](04-plugins-mcp/MCP-配置凭据传输与排障.md) |

## 文件总表

### 一、配置与身份（地基层）

整个 DSH 的心智模型都在这一组；后面五组都是它的特例或后果。

| 文件 | 讲什么 |
|---|---|
| [配置分层与目录.md](01-config-identity/配置分层与目录.md) | 配置是 **bundle 默认层 → profile patch → home patch → 命令行 overlay** 的叠加；覆盖条目时是**整段替换 `config`** 而不是字段合并。含三层目录（`~/.dsh` / 安装目录 / 工作区）各自放什么。 |
| [Profile与预设-两层边界.md](01-config-identity/Profile与预设-两层边界.md) | **Profile 管「这台机器跑哪个宿主」，预设管「这个会话是哪个 agent」**；预设不是独立文件，是配置树里一行 `preset-<id>`。含两类插件的挂载位置与完整注入链路。 |
| [预设-人格与指令挂载.md](01-config-identity/预设-人格与指令挂载.md) | 预设内部的两行：`dsh-persona`（你是谁）和 `dsh-agent-instructions`（该守什么约定，即 AGENTS.md 加载器）。没有后者，那个模式**根本不读 AGENTS.md**。 |
| [工作区-会话与指令链.md](01-config-identity/工作区-会话与指令链.md) | 默认工作区是「首启登记的第一条记录」而不是设置项；「未分组」是兜底分组；三种「消失」的语义差别；AGENTS.md 的注入与压缩后重新注入。 |

### 二、模型与凭据

这一组解释「模型从哪来、key 从哪来、为什么有的会话能搜」。其中三篇（模型与 provider、凭据、状态圆点）互相引用得很紧，一起读；Web 搜索是这一组的第四条线。

| 文件 | 讲什么 |
|---|---|
| [模型与provider配置.md](02-model-credentials/模型与provider配置.md) | 所有外部模型都走 `llm-pi-ai` 适配层，自建网关靠 `providers` 配置登记、**不需要插件**；内置模型目录是打包的静态快照（不刷新）；子代理白名单；思考强度默认值。 |
| [模型设置的状态圆点.md](02-model-credentials/模型设置的状态圆点.md) | 模型页行首圆点的判定：**绿 = 具名凭据引用已配置，红 = 确认缺失，无点 = 没有可供判断的引用**——无点既不等于缺 key，也不等于不可用。 |
| [凭据体系与密钥打码.md](02-model-credentials/凭据体系与密钥打码.md) | 凭据解析优先级（凭据库 → 启动环境 → 项目 `.env` → home `.env`）；`apiKeyEnv` 只是引用名；`.credentials.yaml` 的 `refs` 与 `records` 两种形态；聊天里的密钥打码规则。 |
| [Web搜索与抓取.md](02-model-credentials/Web搜索与抓取.md) | `web_search` 走 DeepSeek 付费接口、`web_fetch` 是本机免费直连；`searchReady` 的两道门槛决定了「有的会话能搜、有的不能」。 |

### 三、权限与沙箱

这一组是**最容易误判的一组**：文件工具和 shell 走两套完全不同的强制。

| 文件 | 讲什么 |
|---|---|
| [权限-沙箱与提权.md](03-permissions-sandbox/权限-沙箱与提权.md) | 三个独立的权限维度（preset / sandbox / approval）怎么组合；Windows 沙箱真实机制是**换一个 Low 完整性 + write-restricted 的令牌**；`danger-full-access` + 从不询问 = 需要审批的操作被自动拒绝。 |
| [Windows沙箱-已有子目录不可写.md](03-permissions-sandbox/Windows沙箱-已有子目录不可写.md) | 「工作区内修改」不等于「工作区内任意路径能写」：文件工具走**路径包含检查**，shell 走 **Windows ACL 真实执行**，所以目标必须有「工作区能力 SID 写项 + Low 完整性标签」。含整树补标签的两步修复配方与四条安全边界。 |

### 四、插件

按「装 → 生效 → 该不该装」排：先看体系，再看生效时机，最后看安全。

| 文件 | 讲什么 |
|---|---|
| [插件体系与安装.md](04-plugins-mcp/插件体系与安装.md) | 三份清单（profile 的 `package.json` / 包内 `package.json` / patch 的 row）各管什么；**插件能跑起来的充要条件是「包装得到 + 有一行 row」**；面板状态、安装状态、实际加载是三件事；`reconcile` 只写 `package.json` 从不写 patch。 |
| [插件热加载-三条通道与两个门槛.md](04-plugins-mcp/插件热加载-三条通道与两个门槛.md) | 三条更新通道（Host apply / client bundle stat-poll / client graph SSE）与两个硬门槛；绝大多数装卸改**不需要重启**。 |
| [插件生态-原生短板与包名核实.md](04-plugins-mcp/插件生态-原生短板与包名核实.md) | 原生四块短板（跨会话记忆、自动备份、单一付费搜索、无市场）与该补什么；含公共 registry 上包名存废的逐个核实结果。 |
| [Pi连接-DSH与Pi桥接方案.md](04-plugins-mcp/Pi连接-DSH与Pi桥接方案.md) | DSH 与 Pi coding agent 的 8 类跨宿主关系（T1–T8）与 24 项清单：Pi 扩展兼容（`pi2dsh`）、主循环替换（`dsh-pi-agent`）、子代理（`dsh-pi-subagent`）、反向 provider（`pi-dsh`）、双向互通（`dsh-pi-bridge`）、会话迁移（`dsh-chat-import`）等；含版本兼容线、场景选型、命名陷阱与安全边界。 |
| [插件安全评审方法论.md](04-plugins-mcp/插件安全评审方法论.md) | 插件是**进程内代码**，装上就等于交出当前用户全部权限；零执行读源码、扫描器只产证据、结论必须人给；26 条规则与输出契约。 |
| [MCP-配置凭据传输与排障.md](04-plugins-mcp/MCP-配置凭据传输与排障.md) | 0.3.0 的 `dsh-mcp-manager/server` **一服务一行**新写法（旧 `config.servers` 字典仍能跑）；`insert` 新增 / 顶层 `id` 覆盖的静默跳过坑；`${credential:...}` 必须有 credentials provider 与 `expandTemplates`、为什么得走 manager；stdio vs streamable-http（环境清洗）；连接器页默认关且只读 manager/server 行；`failOnStartupError: false` 工具消失但界面无提示；paddleocr 专项。 |

### 五、运行形态与进程

回答「我现在跑在什么上」和「怎么让它一直在」。

| 文件 | 讲什么 |
|---|---|
| [运行环境-Desktop还是浏览器Web.md](05-runtime-process/运行环境-Desktop还是浏览器Web.md) | `DSH_WEB_URL` 两边都有，**不具区分性**；以 `DSH_PROFILE` 为主，`ELECTRON_RUN_AS_NODE` 与 checkout 路径佐证。`headless` / `sdk` 等无 GUI 取值也要能识别。 |
| [Web进程-启动常驻与Desktop共存.md](05-runtime-process/Web进程-启动常驻与Desktop共存.md) | `dsh web` = `dsh --profile web`；用启动时打印的带 token URL 认证，裸地址 401；前台常驻要交给任务计划程序；Desktop 与 Web 可同时跑但有代价。 |
| [Desktop壳与社区重写版-资源占用与选型.md](05-runtime-process/Desktop壳与社区重写版-资源占用与选型.md) | 官方 Desktop 仍是 Electron（0.4.0-rc.2 / Electron 44.11.5 / Chromium 152 / Node 24.22.3）；本机 6 进程，工作集与私有内存约 1.1/1.3 GB；`dsh web` 去壳但留 Node；社区 `dsh-tauri` 仍内置 Chromium 且 MIT 附加"禁止商业性二次开发"条款，`dsh-bun` 仅 18 星且基准为作者自测，GPUI 重写仅 Apple Silicon、无发布包。 |

### 六、会话内能力与视图

围绕「一轮会话里能看到什么、能做什么」。

| 文件 | 讲什么 |
|---|---|
| [压缩-遮蔽边界与缓存代价.md](06-session-capabilities/压缩-遮蔽边界与缓存代价.md) | 压缩**不删历史**，只追加一条遮蔽记录；日志里原文还在，模型视图里被换成摘要。代价不在 token 账，而在**前缀缓存**——每压一次，从被替换处开始都要重新 prefill。 |
| [run_code-双通道-工具化编排.md](06-session-capabilities/run_code-双通道-工具化编排.md) | PTC 被绑死在 preset 上而 preset 会话中不可切换；解法不是再挂 executor（排他），而是在工具层多注册一个 `run_code`。 |
| [轨迹视图与run_code渲染.md](06-session-capabilities/轨迹视图与run_code渲染.md) | 轨迹是**原始事件流水**不是聊天记录；三条泳道；`run_code` 是工具名不是 UI 按钮，只在选了 `ptc` 预设且真调用过之后才出现。 |
| [统计页签-工具用时.md](06-session-capabilities/统计页签-工具用时.md) | 「工具用时」= 把当前步所有工具调用「发出到收到结果」的时间加总，含审批等外围开销；它是实验性客户端插件，默认不挂载。 |
| [累计token与上下文占用-MCP与Skill重放.md](06-session-capabilities/累计token与上下文占用-MCP与Skill重放.md) | 累计 token（整段逐桶求和）远大于上下文占用（最近一次整体快照）的机制：系统提示 + 工具定义（含 MCP Schema）每轮必发、MCP 返回与 Skill 正文进历史后每轮重放；含一组标注为外部未复核的对照数据。 |
| [计划模式-plan-mode.md](06-session-capabilities/计划模式-plan-mode.md) | `/plan` 是**软约束**：工具一个不少，靠提示词说「先别改」；状态是 log-only 事件，跨标签页、跨重启保留。 |
| [自动化任务-Schedule机制与归档边界.md](06-session-capabilities/自动化任务-Schedule机制与归档边界.md) | 自动化任务是**宿主级**记录而非会话文本；归档会话不会自动带走任务，但「有活动任务指向该会话」会挡住普通归档。 |
| [聊天输出-成对美元符号被当行内公式.md](06-session-capabilities/聊天输出-成对美元符号被当行内公式.md) | 聊天回复里裸写成对美元符号会被渲染器配对成行内公式、吞掉符号和空格；规避方式是写「美元」或用转义。 |
| [子代理与团队模式-两层关系与开关.md](06-session-capabilities/子代理与团队模式-两层关系与开关.md) | 子代理是一棵树（创建 + 生命周期），Team 只是在树上加共享任务板与 policy；Team 依赖 subagent，反向不成立。开关是根 Session 级持久状态、**不是自动的**，且有固定 token 成本。 |

## 它们怎么接

```mermaid
flowchart TB
  subgraph FOUND["地基层：配置与身份"]
    CFG["配置分层与目录"]
    PROF["Profile 与预设"]
    PERSONA["预设：persona / 指令"]
    WS["工作区与会话"]
  end
  subgraph MODEL["模型与凭据"]
    MP["模型与 provider"]
    DOT["状态圆点"]
    CRED["凭据体系与打码"]
    WEB["Web 搜索与抓取"]
  end
  subgraph PERM["权限与沙箱"]
    PERM1["权限-沙箱与提权"]
    ACL["Windows 沙箱子目录不可写"]
  end
  subgraph PLUG["插件"]
    PL1["插件体系与安装"]
    PL2["热加载三条通道"]
    PL3["生态与包名核实"]
    PL4["安全评审"]
    MCP["MCP 配置与凭据"]
    PL5["Pi 连接与选型"]
  end
  subgraph RUNTIME["运行形态"]
    RT1["Desktop 还是 Web"]
    RT2["Web 进程常驻"]
  end
  subgraph SESSION["会话内能力"]
    CP["压缩"]
    RC["run_code 双通道"]
    TRAJ["轨迹视图"]
    STAT["统计页签"]
    TOKEN["token 口径"]
    PLAN["计划模式"]
    SCH["自动化任务"]
    MD["美元符号渲染"]
    TEAM["子代理与团队"]
  end

  CFG --> PROF
  PROF --> PERSONA
  PROF --> PL1
  CFG --> WS
  PROF --> MP
  MP --> DOT
  MP --> CRED
  CRED --> WEB
  CRED --> DOT
  PERM1 --> ACL
  PL1 --> PL2
  PL1 --> PL4
  PL3 --> PL4
  PL1 --> MCP
  PL1 --> PL5
  CRED --> MCP
  RT1 --> RT2
  PROF --> RT1
  PL1 --> SESSION
  PERSONA --> SESSION
  WS --> CP
  CP --> SESSION
  RC --> TRAJ
  TOKEN --> STAT
  PL1 --> RC
```

几条主干关系（读的时候按这个顺序接）：

1. **[配置分层与目录.md](01-config-identity/配置分层与目录.md) 是全组的根**：profile patch 既是插件的 row 住的地方，也是模型路由落盘的地方，还是预设被打补丁的地方。其余几组出问题时，答案往往先落回「哪个文件在这一层被覆盖了」。
2. **[Profile与预设-两层边界.md](01-config-identity/Profile与预设-两层边界.md) 是第二个枢纽**：它向上接配置分层，向下分叉到「预设内部」（persona/指令）和「插件 row」（插件体系）。
3. **模型与凭据是同一件事的两面**：[模型与provider配置.md](02-model-credentials/模型与provider配置.md) 说 `apiKeyEnv` 是个引用名，[凭据体系与密钥打码.md](02-model-credentials/凭据体系与密钥打码.md) 说这个引用名去哪找值，[模型设置的状态圆点.md](02-model-credentials/模型设置的状态圆点.md) 说界面怎么把这个结果画成一个点。三篇合起来才闭合，单看任何一篇都会得出错误结论（比如把「无圆点」当成「没配 key」）。
4. **权限与沙箱两篇是递进的**：[权限-沙箱与提权.md](03-permissions-sandbox/权限-沙箱与提权.md) 讲三个维度怎么组合、令牌怎么降级；[Windows沙箱-已有子目录不可写.md](03-permissions-sandbox/Windows沙箱-已有子目录不可写.md) 是这个机制在 Windows ACL 上的一个具体后果与修复。
5. **插件四篇按生命周期排**：[插件体系与安装.md](04-plugins-mcp/插件体系与安装.md)（是什么、怎么装）→ [插件热加载-三条通道与两个门槛.md](04-plugins-mcp/插件热加载-三条通道与两个门槛.md)（改完什么时候生效）→ [插件生态-原生短板与包名核实.md](04-plugins-mcp/插件生态-原生短板与包名核实.md)（原生缺什么、该装哪个）→ [插件安全评审方法论.md](04-plugins-mcp/插件安全评审方法论.md)（装之前怎么判断该不该装）。安全评审的两个前提来自前两篇：插件是进程内代码（体系篇）、安装动作没有签名与权限声明（生态篇）。
6. **[run_code-双通道-工具化编排.md](06-session-capabilities/run_code-双通道-工具化编排.md) 来自 [Profile与预设-两层边界.md](01-config-identity/Profile与预设-两层边界.md) 的发现**：正因为预设会话中不可切换，才需要把「直调还是写脚本」这个决策从会话级挪到工具层。
7. **[MCP-配置凭据传输与排障.md](04-plugins-mcp/MCP-配置凭据传输与排障.md) 卡在插件与凭据两组的交叉口**：row 的覆盖 / `insert` 语义继承 [插件体系与安装.md](04-plugins-mcp/插件体系与安装.md)，凭据引用又依赖 [凭据体系与密钥打码.md](02-model-credentials/凭据体系与密钥打码.md) 的 provider；0.3.0 把 server 从 manager 字典拆成独立 row 后，这两处都要按「行」去看。

## 证据强弱：哪几篇要打折

不是所有篇目的证据强度一样，下面几篇**偏弱**，引用前先复核：

| 文件 | 为什么弱 |
|---|---|
| [插件生态-原生短板与包名核实.md](04-plugins-mcp/插件生态-原生短板与包名核实.md) | 写时本机未装 DSH，能力描述来自上游 README 与包元数据；只核实了「包存在」，不等于功能与描述一致。 |
| [run_code-双通道-工具化编排.md](06-session-capabilities/run_code-双通道-工具化编排.md) | 同上，方案本身**没有落地验证**，属源码/文档级设计建议。 |
| [统计页签-工具用时.md](06-session-capabilities/统计页签-工具用时.md) | 口径来自上游源码与 README，本机未拆包复核安装版本、未在界面重新计时。 |
| [累计token与上下文占用-MCP与Skill重放.md](06-session-capabilities/累计token与上下文占用-MCP与Skill重放.md) | 核心口径为安装版源码级；文内一组 5 步对照数据为外部转述未复核，界面读数未经独立脚本复算。 |
| [轨迹视图与run_code渲染.md](06-session-capabilities/轨迹视图与run_code渲染.md) | 界面细节（泳道配色、按钮、检查器页签）来自 11-09～11-11 一次会话，本轮未复跑 UI，且文末没有未核实项清单。 |
| [自动化任务-Schedule机制与归档边界.md](06-session-capabilities/自动化任务-Schedule机制与归档边界.md) | 以自带文档为主，未逐项实点 GUI。 |
| [子代理与团队模式-两层关系与开关.md](06-session-capabilities/子代理与团队模式-两层关系与开关.md) | 结论来自包内源码与 README，未做 A/B 实测；「模型可能对小任务也开板」是推断，「工具表里没有 `interrupt_agent`」的原因未查明。 |
| [MCP-配置凭据传输与排障.md](04-plugins-mcp/MCP-配置凭据传输与排障.md) | 0.3.0 的字段与机制经本机打包归档的源码/文档复核；但 9 server / 37 工具清单、paddleocr 的分辨率与印章噪声、连接器 GUI 文案来自前次会话转述，本轮未复跑，文末单列了未核实项。 |
| [Pi连接-DSH与Pi桥接方案.md](04-plugins-mcp/Pi连接-DSH与Pi桥接方案.md) | 全部结论来自外部调研报告（文档级）；本轮只用 `npm view` 复核了包版本与 peer/engines 兼容范围，未安装、未运行任何插件，星标/下载量/最近提交未逐项重查。 |
| [Desktop壳与社区重写版-资源占用与选型.md](05-runtime-process/Desktop壳与社区重写版-资源占用与选型.md) | 本机版本、进程数与内存为本轮实测；社区项目的架构、性能与兼容性来自各自 README 或作者自测，**均未安装运行**；"官方无 Rust/Tauri 桌面版"沿用前序调研结论，未遍历全部分发渠道。 |

其余各篇以行内标注证据等级；单列「未核实项」的只是其中一部分，引用前按篇内标注核对（**已验证** / **源码级** / **文档级** / **推测**）。

## 维护约定

- **本目录及六个三级子文件夹新增、重命名、删除任何文件，同一次提交里必须同步更新本 README**：文件总表、上面的「怎么用」表、以及需要时的关系图。这是本目录的硬性约定，不是建议。
- 新增文件时按上面六组放进对应的三级子文件夹；如果哪一组都装不下，说明分组本身该调整——改分组时一并重排本 README 并移动文件。
- 本 README 只做索引与衔接，**不复制各篇的事实**。同一事实只能有一个落点，这里最多留一行「见某篇」。
- 各篇之间发现重复时，按上一层 [knowledge/README.md](../../README.md) 的「建类判据」处理：合并到一篇，另一篇改成引用。
