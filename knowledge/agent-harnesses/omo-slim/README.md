# oh-my-opencode-slim/ —— 类内索引

OMO slim 插件（oh-my-opencode-slim）的七篇：它是什么、配置怎么写、preset 从哪来、Council 怎么跑、随包有哪些 skill。**多数结论是源码级**（读包内源码/README，未逐项实跑）。

## 阅读顺序

1. [OMO-slim-定位与角色名册.md](OMO-slim-定位与角色名册.md) —— 先搞清它是什么、内置哪些角色、哪些角色已被合并。
2. [OMO-slim-配置项与schema.md](OMO-slim-配置项与schema.md) —— 配置项与 schema 全表。
3. [OMO-slim-生成的preset与provider来源.md](OMO-slim-生成的preset与provider来源.md) —— 它会生成 provider 的 preset，但不定义 provider。
4. [OMO-slim-Council多模型共识.md](OMO-slim-Council多模型共识.md) —— Council 的多模型共识怎么跑（council 配置的权威落点）。
5. [OMO-slim-随包skill全表.md](OMO-slim-随包skill全表.md) —— 随包的 11 个 skill 全表。
6. [OMO-slim-三个行为约束skill-估工防照抄与收手.md](OMO-slim-三个行为约束skill-估工防照抄与收手.md) —— 三个行为约束型 skill 的细节。
7. [OMO-slim-安装器停用explore与general.md](OMO-slim-安装器停用explore与general.md) —— 为什么装完 `explore` / `general` 被停用。

## 文件表

| 文件 | 讲什么 |
|---|---|
| [定位与角色名册](OMO-slim-定位与角色名册.md) | 插件定位、角色名册、`librarian` 已并入 `explorer` |
| [配置项与schema](OMO-slim-配置项与schema.md) | 配置 schema、弃用项（如 `multiplexer.zellij_pane_mode`） |
| [生成的preset与provider来源](OMO-slim-生成的preset与provider来源.md) | `GENERATED_PRESETS`、bundle 端点串、`generateLiteConfig()` |
| [Council多模型共识](OMO-slim-Council多模型共识.md) | Council 派发流程、`master` 键语义（council 配置权威） |
| [随包skill全表](OMO-slim-随包skill全表.md) | 11 个随包 skill、`CUSTOM_SKILLS` 与 `PROTECTED_AGENTS` 的判定 |
| [三个行为约束skill](OMO-slim-三个行为约束skill-估工防照抄与收手.md) | `ai-estimates` / `deanchors` / 手三类约束的行为与边界 |
| [安装器停用explore与general](OMO-slim-安装器停用explore与general.md) | 安装器改 routing block 的行为与原因 |

## 证据强弱

- **最弱**：[生成的preset与provider来源](OMO-slim-生成的preset与provider来源.md) —— 自述「他次会话实测、本文件未复验」，属**源码级**而非已验证；`GENERATED_PRESETS` 取值、bundle 内端点串计数都未复验。
- **中等**：[配置项与schema](OMO-slim-配置项与schema.md)、[Council多模型共识](OMO-slim-Council多模型共识.md) —— 读包内源码得出，未跑起来验证。
- **较强**：[定位与角色名册](OMO-slim-定位与角色名册.md)、[随包skill全表](OMO-slim-随包skill全表.md)、[安装器停用explore与general](OMO-slim-安装器停用explore与general.md) —— 包内容可逐项核对。
- 冲突提示：[Council多模型共识](OMO-slim-Council多模型共识.md) 与 [随包skill全表](OMO-slim-随包skill全表.md) 是两条独立的包内机制，不要互相推导。

证据等级定义见仓库根 `AGENTS.md`。
