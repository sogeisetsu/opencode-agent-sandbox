# DSH × Pi：跨宿主桥接方案全景与选型

> 检索日：2026-12-29（Asia/Shanghai）。**依据**：一份外部调研报告（文档级，来自公开 README、兼容矩阵、npm/GitHub 元数据与社区讨论）。**本轮只做了包元数据复核**（`npm view` 核对版本与 peer 范围，见文末「复核记录」），**没有安装、没有运行任何插件**。因此：包存在性与版本号为**已验证**，功能、星标、下载量、兼容性、安全边界为**文档级**；现在 DSH 为 `0.4.0-rc.1`、Pi 为 `1.12.0`，RC 线破坏性变更频繁，安装前按当次版本复核。**有效窗口**：一个 DSH rc 周期内。

## 一句话

"连接 DSH 和 Pi"不是只有 CLI 子代理一种，而是 **8 类运行时/组件/数据面关系**；其中 Pi 扩展兼容层（T4）项目最多、Pi 会话导入（T7）最成熟，而 `dsh-pi-agent`、`dsh-pi-subagent`、`pi2dsh` 分别站在当前兼容性的不同版本线上——**先看自己的 DSH 版本，再选类型**。

## 术语与方向

- "PI" 统一指 **Pi coding agent**（`@earendil-works/pi-coding-agent`），不是数学常数，也不是单指 `pi-ai` 模型库。
- **箭头 = 能力/代码流向，不是插件安装位置**。`pi2dsh` 装在 DSH 里，但把 Pi 扩展生态接进 DSH，记为 Pi→DSH。
- 针对 Pi 的连接器**没有官方项目**；官方与 Pi 有关的只有模型适配器 `@deepseek-ai/dsh-llm-pi-ai`（不是代理连接器）；官方子代理是 `dsh-subagent-codex` / `dsh-subagent-claude-code`，不是 Pi 连接器。

## T1–T8 分类（本次调研自建编号，非官方标准、非成熟度排名）

| 编号 | 类型 | 机制 | 代表 |
|---|---|---|---|
| T1 | 子代理进程桥 | DSH 把 Pi 当外部子代理，一次任务一个子进程 | `dsh-pi-subagent`、`dsh-pi-agent` 子代理模式 |
| T2 | 主循环替换 | 保留 DSH 前端/会话/预设，agent loop 换成 Pi，RPC/JSONL 通信 | `dsh-pi-agent` |
| T3 | Provider 桥 | Pi 把 DSH 注册成 provider，DSH 拥有提示词、记忆、技能与工具循环 | `pi-dsh` |
| T4 | Pi 扩展宿主兼容 | DSH 提供 Pi ExtensionAPI/runtime 仿真层，原版 Pi 扩展跑在 DSH 中 | `pi2dsh`、`dsh-pi-host`、`dsh-pi-adapter`、`dsh-pi-extension-bridge`、`@openma/dsh-agents-plugins-bridge` |
| T5 | 双向捕获/回放 | 同一包进两边宿主，抓取对方插件注册的工具/命令/技能 | `dsh-pi-bridge` |
| T6 | 组件/引擎嵌入 | 只复用模型库、TUI、工具、CodeMode 或嵌入独立引擎，不换主循环 | `dsh-llm-pi-ai`、`dsh-pi-preset`、`dsh-pi-mode`、`dsh-pi-tui`、`dsh-pi-durable` |
| T7 | 数据面迁移/同步 | 会话、模型目录、凭据、提示词；不执行对方 agent | `dsh-chat-import`、`agent-capsule`、`dsh-pi-models` 等 |
| T8 | 能力移植/重实现 | 把 DSH 的 goal/todo/job/subagent/PTC/沙箱等用 Pi 插件重做，不调用 DSH | `pi-dsh-tools`、`dispatch-pi` |

```mermaid
flowchart TB
  subgraph EXEC[执行面]
    A["Pi 扩展 / Pi 包"] -->|"T4 扩展宿主兼容"| C["DSH Agent Runtime"]
    C -->|"T1 子代理进程"| B["Pi Agent / CLI"]
    C -->|"T2 主循环替换"| B
    B -->|"T3 Provider 桥"| C
    C --> D["DSH 宿主：会话/工具/审批/UI"]
  end
  subgraph COMP[组件面]
    L["Pi AI / TUI / CodeMode / durable 引擎"] -.->|"T6 复用或嵌入"| C
  end
  subgraph DATA[数据面]
    S["会话历史 / 模型目录 / 凭据 / 提示词"] -.->|"T7 导入导出"| C
  end
```

## 场景选型

| 目标 | 首选 | 类型 | 关键判断 | 主要代价 |
|---|---|---|---|---|
| 在 DSH 里跑已有 Pi 扩展 | `pi2dsh` | T4 | 工程上最成熟、生态最全（报告称 50 个 Pi 包探测 47 成功） | 稳定线 peer 只到 DSH `0.2.1-rc.2/3`，不支持当前 0.4 |
| 保留 DSH 前端，用 Pi 的 agent loop | `dsh-pi-agent` | T2/T1 | 月下载约 2.1k、维护最勤 | peer 为 DSH `>=0.3.0-rc.5 <0.4.0-0`；权限模型独立于 DSH 审批链 |
| 主循环仍用 DSH，只把任务派给 Pi | `dsh-pi-subagent` | T1 | 本轮唯一明确声明支持 DSH 0.4 的窄方案 | 无独立停止按钮；子会话重启后不可继续；Pi 内部工具不继承 DSH 审批 |
| 在 Pi 里调用 DSH | `pi-dsh` | T3 | 反向 provider 桥，设计清楚 | 0.1.x、旧 DSH 依赖、嵌入式 DSH 默认 `danger-full-access` + `approval: never` |
| 双向安装对方插件 | `dsh-pi-bridge` | T5 | 唯一双向候选 | 0.1.1、低采用，只跨工具/命令/技能 |
| Pi 会话历史迁入 DSH | `dsh-chat-import` | T7 | 数据面最成熟（约 20k/月、353★），支持 25+ 来源 | 只搬会话，不运行 Pi |
| 两边搬运完整会话与工作上下文 | `agent-capsule` | T7 | 通用迁移工具，约 4.1k/月、304★ | 不是连接器；导出文件未加密 |
| 只用 Pi 的模型库 | `@deepseek-ai/dsh-llm-pi-ai` | T6 | 官方、当前 `0.4.0-rc.1`、约 3.4M/月 | 不是 Pi 连接器，不会让 Pi 扩展或 agent 跑起来 |
| 想获得 Pi 风格体验 | `dsh-pi-mode` | 非连接器 | DSH 内部"仿 Pi"模式，约 8.7k/月 | 内核仍是 DSH，不跑 Pi agent loop |
| 在 Pi 里重建 DSH 控制面 | `pi-dsh-tools` | T8 | 语义重实现，文档细、2026-12 仍更新 | 不连接 DSH；Linux 优先、默认 full access |
| 想用真实 Pi 工具/提示词 | `@lyhue1991/dsh-pi-preset` | T6 | 更接近 Pi 工具行为 | README 明说绕过 DSH 沙箱与审批栈 |

## 24 项清单

### 运行时与扩展连接器（9 项）

| 名称（npm 包） | 方向 | 类型 | 版本 / 规模（检索日） | 限制 |
|---|---|---|---|---|
| `pi2dsh` | Pi→DSH | T4 | `0.27.1`（`0.28.0-next.1` 预览）；约 3.5k/月；227★；2026-11-20 | 稳定线只支持 DSH `0.2.1-rc.2/3`，next 线只支持 `0.2.2-alpha.3` |
| `dsh-pi-agent` | DSH→Pi | T2/T1 | `0.3.7`（2026-12-28）；约 2.1k/月 | peer 为 DSH `>=0.3.0-rc.5 <0.4.0-0`；旧 README：Pi 工具审批走 Pi 本地信任模型 |
| `dsh-pi-subagent` | DSH→Pi | T1 | `0.3.0`（2026-12-28）；约 971/月 | `engines.dsh >=0.4.0-rc.1 <0.5.0-0`；无独立停止；子会话跨重启不可续；Pi 内部工具不经 DSH 主循环 |
| `dsh-pi-bridge` | 双向 | T5 | `0.1.1`；约 150/月；3 个版本 | 早期；不支持模型/provider、宿主 UI、CLI flags |
| `pi-dsh` | Pi→DSH | T3 | `0.1.2`；约 185/月；4★ | 嵌入 DSH 默认 `danger-full-access` + `approval: never`；pins `@deepseek-ai/*` 到 `0.1.0-rc.6` |
| `@openma/dsh-agents-plugins-bridge` | Pi→DSH（另含 Codex/Claude） | T4 等 | `0.0.8`；约 502/月 | 覆盖面最广但 0.0.x，2026-08 后无新提交 |
| `dsh-pi-host` | Pi→DSH | T4 | `0.1.0-rc.2`；约 314/月 | 目标 Pi `0.80.x` / DSH `0.1.5-rc.2`，版本过旧 |
| `dsh-pi-adapter` | Pi→DSH | T4 | `0.1.0`；约 83/月 | 实验性；provider/model、部分交互、自定义 session 持久化未完成 |
| `dsh-pi-extension-bridge` | Pi→DSH | T4 + Pi 终端 UI | 无 npm；1★；2026-08 | 本地开发定位，无开源许可证 |

### 组件复用、引擎嵌入与能力移植（7 项）

| 名称（npm 包） | 方向 | 类型 | 版本 / 规模 | 判断 |
|---|---|---|---|---|
| `@deepseek-ai/dsh-llm-pi-ai` | Pi 模型库→DSH | 官方 LLM 适配器 | `0.4.0-rc.1`；约 3.4M/月 | 3.4M 是 monorepo 依赖拉动，不代表连接器用户量 |
| `@hy-sde-org/dsh-pi-durable` | Pi 引擎→DSH | 独立引擎嵌入 | `0.3.0-rc.1`；约 936/月 | peer DSH `0.2.0-rc.2`；独立 durable agent，不是主循环替代 |
| `@lyhue1991/dsh-pi-preset` | Pi 工具/提示词→DSH | Agent preset | `0.3.5`；约 612/月 | **绕过 DSH 沙箱与审批**，Pi session 默认 pinned full access |
| `dsh-pi-mode` | Pi CodeMode→DSH | DSH 内"仿 Pi"模式 | `2.0.2`；约 8.7k/月；2026-12-24 | 高采用度，但不运行 Pi agent loop |
| `dsh-pi-tui` | Pi TUI 库→DSH | 终端界面复用 | `0.5.4`；约 606/月 | 前端，不是连接器 |
| `pi-dsh-tools` | DSH 能力→Pi | T8 语义重实现 | `0.5.0`；约 245/月；2026-12 仍更新 | Pi 1.3+、Linux 优先、默认 `danger-full-access`；不调用 DSH 运行时 |
| `dispatch-pi` | DSH 能力→Pi | T8 能力移植 | `0.1.0`；约 48/月 | 未完成品：roadmap 停在占位后端，npm 仓库地址仍是占位 |

### 数据面（8 项）

| 名称（npm 包） | 方向 | 用途 | 版本 / 规模 | 判断 |
|---|---|---|---|---|
| `dsh-chat-import` | Pi→DSH | 会话历史导入/导出，25+ agent | `0.27.3`；约 20k/月；353★ | 数据面最成熟；声明 DSH `>=0.1.5-rc.1 <0.5.0` |
| `agent-capsule` | DSH↔Pi 等 | 跨宿主会话搬运（`.capsule`） | `1.3.1`；约 4.1k/月；304★ | 通用迁移工具，不是运行时连接器 |
| `dsh-import-agents` | Pi→DSH | 导入 Pi/OpenCode 会话 | 报告记 GitHub 直装；本轮查到 npm 同名包 `0.3.1` | 采用度低；npm 同名包是否同一项目未核实 |
| `dsh-pi-models` | Pi→DSH | `models.json` 投影到 DSH 模型选择器 | `0.2.0`；约 639/月 | 只同步模型目录 |
| `dsh-pi-agent-providers` | Pi→DSH | Pi provider catalog ← DSH LLM route | `0.1.2`；约 122/月 | 维护信号弱 |
| `@xnightsky/dsh-pi-auth-bridge` | Pi→DSH | 导入 Pi 认证配置到 DSH LLM route | `0.6.3`；约 256/月 | 涉凭据，使用前审查实现与存储行为 |
| `@qw457812/dsh-pi-prompts` | Pi→DSH | Pi prompt templates 暴露为 slash commands | `0.2.3`；约 213/月 | 资源导入，不是运行时连接 |
| `dsh-pi-ai-sync` | Pi 上游目录→DSH | 从 pi.dev 拉模型清单写 `node_modules` | 无 npm；0★ | 早期 `0.1.0`；会写 `node_modules`，需重启 |

## 名称陷阱

- "带 `dsh-pi` 前缀"不等于连接器：`dsh-pi-mode` 是 DSH 内仿 Pi 模式，`dsh-pi-tui` 是 TUI 前端，`dsh-pi-host` 的仓库名却叫 `dsh-pi`；npm 上的 `dsh-pi` 是另一套"仿 Pi"插件套件（依赖 `pi-tui` 而非 `pi-coding-agent`），不是 Pi agent 连接器。
- 仓库名与 npm 包名错位：仓库 `pi-dsh` 发布为 `pi-dsh-tools`（T8 重实现）；npm `pi-dsh` 是反向 provider 桥（T3）。
- 名称相近的组件包（`@deepseek-harness-pi/dsh-pi`、`@xmoon76/dsh-pi-tui`、`dsh-pi-tui`）主要是 TUI，需逐个读 README 判断是否真的连接 Pi runtime。

## 安全边界（安装前必读）

- `pi-dsh`：嵌入式 DSH 默认 `danger-full-access` + `approval: never`，只剩 Pi 的权限面。
- `@lyhue1991/dsh-pi-preset`：Pi 工具绕过 DSH 沙箱与审批，Pi session 默认 full access。
- `dsh-pi-agent`：旧 README 明说 Pi 工具审批是 Pi 本地信任模型，新版文档未展开权限说明。
- `dsh-pi-subagent`：Pi 子进程内部工具不在 DSH 主循环，不能假设每次 Pi 工具调用都过 DSH 审批。
- `pi-dsh-tools`：默认 `danger-full-access`。

## 复核记录（2026-12-29，本轮实跑）

方法：`npm view <pkg> version`（只读查询；沙箱里 npm 默认缓存目录不可写会报 EPERM，用 `--cache <工作区内临时目录>` 绕过）。不安装、不下载包体。

- 21 个连接器/组件/数据面包全部在 npm 存在，版本号与调研报告一致。
- `@deepseek-ai/dsh` = `0.4.0-rc.1`，`@earendil-works/pi-coding-agent` = `1.12.0`，与报告口径一致。
- `pi2dsh` 的 `peerDependencies` 逐项锁死 `@deepseek-ai/dsh-*` 为 `0.2.1-rc.2 || 0.2.1-rc.3`（报告称只声明到 0.2.1-rc.x，实测更窄）。
- `dsh-pi-agent` 的 peer 为 `>=0.3.0-rc.5 <0.4.0-0`。
- `dsh-pi-subagent` 的 DSH 兼容范围不在 `peerDependencies`，在 `engines.dsh`（`>=0.4.0-rc.1 <0.5.0-0`）与 `dsh.compatibility.dshReleases`（`0.4.0-rc.1+`）——只看 peer 会误判为"未声明支持"。
- `dsh-pi-extension-bridge`、`dsh-pi-ai-sync` 在 npm 上不存在（无 npm 发布，与报告一致）。
- 差异：报告把 `dsh-import-agents` 记为 GitHub 直装，本轮 npm 上存在同名包 `0.3.1`，是否为同一项目未核实。

## 未核实项

- 未安装、未运行任何插件；所有"可用/限制/兼容"未经运行时验证。
- 星标数、月下载量、最近提交日期为报告口径，本轮未逐项重查。
- "整体用 Pi 替换 DSH Cordis 宿主/会话/审批栈"的项目公开检索未发现，不等于不存在。
- `dsh-chat-import` 等导入工具的格式完整性、`agent-capsule` 导出文件加密情况未实测。

## 相关

- 插件安装与 row 机制：[插件体系与安装.md](插件体系与安装.md)
- 该不该装、怎么审：[插件安全评审方法论.md](插件安全评审方法论.md)
- 生态短板与包名核实：[插件生态-原生短板与包名核实.md](插件生态-原生短板与包名核实.md)
- 子代理与团队模式：[子代理与团队模式-两层关系与开关.md](../06-session-capabilities/子代理与团队模式-两层关系与开关.md)
