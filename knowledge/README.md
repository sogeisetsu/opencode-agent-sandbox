# knowledge —— 测试过程中攒下来的各种知识

这个文件夹放的是**搞明白了**的知识：踩过的坑、验证过的命令、搞清楚的机制。**不限于 Git / GitHub** —— 任何领域、任何工具、任何流程都往这里收，成不成类只看有没有第二个同类文件。
不是教程搬运。

证据来源有两路：本机实测（默认），和外部文档（资料库/云文档里的调研、上游文档与包元数据、上游源码）。后者允许收，但**按文件标证据等级**，不按类目划例外：**已验证** > **源码级** > **文档级** > **推测**，未验证项在文末单列。整类非实测的目前是 `domain-notes/reading-notes/`（用户要求归档的读书/史料笔记，按原文保留）、`domain-notes/screen-history/`（外部资料整理的动画史与传统工艺、《滑铁卢》查证，两轮检索复核）、`domain-notes/catholic/`（中国天主教人物/教区与拉丁文圣经的公开资料查证）、`domain-notes/food-safety/`（火锅丸子的含肉量标准、检测结果与选购，公开资料检索复核）、`domain-notes/home-cooking/`（松莪粉皮炖鸡的食材辨析、两份菜谱口径差异与定稿做法，公开菜谱全文复核 + 用户指定口径）、`domain-notes/consumer-products/`（永艺新沃克 Pro+/Max+ 参数与价格对比、2026 年度四平台平价好物参考榜及榜单路由器 OpenWrt 支持核对，用户材料口径，非本机实测）、`tooling-and-env/windows-desktop-apps/`（Windows 开源桌面工具选型，前序调研口径 + GitHub 元数据复核，未安装实测）、`domain-notes/python-internals/`（CPython 3.15 JIT 的分层执行与 Copy-and-Patch，上游 3.15 源码与官方文档核对，本机未构建 JIT 实测）、`domain-notes/frontend-ui/`（吸顶分组与滚动落点的滚轮钳位，另一仓库源码与文档核对，本机浏览器未复跑）。分级细则与复核要求见仓库根 `AGENTS.md` 的 `knowledge/` 一节。

## 怎么用

- **两级目录**：一级按领域分 5 个文件夹，二级是具体类目；`opencode/` 与 `deepseek-harness/` 下再按需要设三级子目录。先看目录表再往下钻。
- 文件名自解释：看名字就知道里面讲什么，不用逐个点开。
- 每条结论尽量带：结论 → 命令 → 现象/输出 → 为什么。

## 目录

一级是领域，二级是类目（链接直接指到对应类目的 `README.md` 或目录）。新知识按领域归入对应二级文件夹，跨领域才新建类目并同步这张表。先看下面的总览定位领域，再进各领域表查具体类目。

### 一级领域总览

| 一级文件夹 | 管什么 |
|---|---|
| [`git-github/`](git-github/) | 版本控制与代码托管：Git 操作（分支、远程、工作树）与 GitHub 生态（`gh` CLI、凭据轮换、公开代码搜索、agent 可安装物）的机制和排查 |
| [`agent-harnesses/`](agent-harnesses/) | 各 Agent Harness 与客户端（DSH、OpenCode、OMO slim、WorkBuddy、VS Code）的配置、插件、沙箱与会话机制，以及跨工具的指令注入、规划与审查能力 |
| [`eval-and-model/`](eval-and-model/) | 模型跑分口径、档位与路由选型、同一提示词下多模型产物的横向对比，以及浏览器动画性能测量 |
| [`tooling-and-env/`](tooling-and-env/) | 独立工具与本机环境：浏览器自动化、免 Key 搜索、图像 skill、Windows Shell / WSL、PDF 生成、加密数据库读取、Windows 开源桌面工具选型 |
| [`domain-notes/`](domain-notes/) | 特定领域的事实查证与笔记（天主教、影视动画史、食品安全、家常菜做法与食材辨析、电商商品与刷机选购、考试备考、读书笔记、中文改写提示词、CPython 运行时/JIT 内部机制、前端吸顶分组与滚动落点），以外部文档级为主 |

### 1. `git-github/` —— 版本控制与代码托管

| 类目 | 讲什么 |
|---|---|
| [`git-github/git/`](git-github/git/) | 工作树的原理、删除、被占用排查；分支删除、安全边界（什么时候会真的丢东西）；本地目录名与远程仓库名的关系、首次推送全流程 |
| [`git-github/github-agent-stack/`](git-github/github-agent-stack/) | GitHub agent 的四层可安装物（内置命令/扩展/skill/MCP）、`gh skill` 版本门槛、官方 MCP 的工具集与只读开关、CLI 与 MCP 的选型判据、gh-aw 的编译式工作流与 safe-outputs |
| [`git-github/github-cli/`](git-github/github-cli/) | `gh` 命令速查与排查 |
| [`git-github/github-code-search/`](git-github/github-code-search/) | 公开代码搜索（grep.app 类工具）能干什么、不能干什么 |
| [`git-github/github-credentials/`](git-github/github-credentials/) | 一份凭据扩散到哪几处、怎么只读地查（只比长度 + 哈希前缀，不打印明文）、轮换顺序；本沙箱真实踩过的掩码事故 |

### 2. `agent-harnesses/` —— Agent / Harness 生态与跨工具机制

| 类目 | 讲什么 |
|---|---|
| [`agent-harnesses/cross-cutting/`](agent-harnesses/cross-cutting/) | 指令的四种注入时机（常驻/条件/按需/角色）、Copilot 与 OpenCode 的路径对照、为什么「glob vs 目录」的说法不准确、叠加不等于覆盖；从想法到计划的 14 个能力：`/weigh`、`/plan-feature`、`/craft-goal` 三个 OpenChamber 命令，加上 config / OMO 的 skill，按"卡在哪一步"分流；另附上游的 `enhance-prompt` 三种形态（命令型 skill / 可安装 skill 包 / 插件）判据；三种审查命令的分工：`/review` 是引擎内置（模板在源码里，界面改不了），`/handoff-review`、`/workspace-review` 是宿主魔法提示词（可改）；附命令来源的核对方法；以及会话内让 agent 自查改动的三种提示词写法与四个必加约束；开源 Agent 工具的三层判据：自带运行时的 harness（ZCode/NorthCUA/localharness）、多引擎客户端（desktop-cc-gui）、纯前端（OpenCodeUI/官方 web）；未定位到仓库的名单单列，不写特性；代码审查工具按"审查发生在哪一层"分层（会话/PR/CI/审计），含实测星数与许可证：open-code-review、code-review-graph、PR-Agent、reviewdog、brooks-lint；以及那批"只听到名字"的项目的复检结果（可用 / 极小 / 仍未定位） |
| [`agent-harnesses/deepseek-harness/`](agent-harnesses/deepseek-harness/) | **类内索引见 [`agent-harnesses/deepseek-harness/README.md`](agent-harnesses/deepseek-harness/README.md)**（28 篇的文件总表、分组与阅读顺序、哪几篇证据偏弱；含子代理与团队模式的两层关系）。DSH（DeepSeek Harness）：**插件热加载的三条通道（Host apply / client bundle stat-poll / client graph SSE）与两个硬门槛（release 不匹配、SSE 断流），以及走正规安装、reload 页面等规避路径**；配置是 bundle 默认层 → profile/home patch → 命令行 overlay 的分层叠加，覆盖条目是**整段替换 `config`**；默认工作区是首启登记记录、「未分组」是兜底分组、三种「消失」语义、zstd 多帧会话日志与「考古」方法；`AGENTS.md` 两个全局根与注入/预算/刷新机制、压缩后由下一个 pre-step 重新注入；标题插件 64 token 静默失败与修复；Windows Low IL 沙箱（跨进程 IPC 断、Word COM 挂起、Edge 假成功）、danger-full-access/提权/环境过滤快照/pwsh 探测链；Windows workspace-write 已有子目录不可写（能力项+Low 标签缺失、供给只做根级幂等故不自愈，文件工具与 shell 走两套强制；含**整树补标签的两步修复配方**（先 `/grant (OI)(CI)F` 再 `/setintegritylevel /T`）、「文件成功、目录失败」= 缺 `WRITE_OWNER` 的现场判据、四条安全边界，以及内置诊断技能指根返回 `NOT_THIS_CLASS`、指 `.git` 返回 `PRECONDITION` 的路径依赖）；模型统一走 `llm-pi-ai`、内置模型目录是打包静态快照（`never refreshes`）、opencode-go 双 Base URL 四协议、子代理白名单；Desktop/浏览器 Web 的判定（`DSH_WEB_URL` 两边都有，以 `DSH_PROFILE` 为主、`ELECTRON_RUN_AS_NODE` 与 `app.asar` 路径佐证，进程祖先链在受限沙箱不可用；profile 还有 `headless`/`sdk` 等无 GUI 取值；Desktop 重载=禁用再启用插件或重启应用，Web 才能刷新；配套 `dsh-surface-check` skill）；设置 → 模型页行首状态圆点（绿=具名凭据引用已配置、红=确认缺失、无=没登记引用故无法判断，不代表不可用；含无引用 profile、首启配置卡片、变绿两法）；凭据解析优先级/明文存储/UI 三态与内置 `secret-mask`；插件 bundle/plugin/patch 三概念、三入口、安装生命周期与删除插件生态；**插件 ≠ bundle 的三重身份**（`dsh.bundle` 只有 patch/platforms/listedByDefault 三字段、合一/壳/纯插件三形态、纯插件最小构成与入口两种导出形态、cordis 必须写 peer）；**安装对账分流**（有 `dsh.bundle` 才自动进 bundles，纯插件只打警告不入列，对账只写 `package.json` 从不写 patch）；以及按「一分钟速览 → 术语记号 ①–⑤ → 心智模型 → 三份清单 → row → 选/装/挂 → 决策树 → 排查手册 → 管理面 → 本机快照 → 附录」重排的完整体系（三个 `package.json` 角色（profile／bundle／插件，合一时是一份文件、壳 bundle 时才是两份）与两份同名 `cordis.patch.yml` 的分工及实测状态对照、**「row」专节（= 配置条目 entry：id/name/config/disabled/group 五个键、insert 与覆盖两种写法、一个包可有多条 row、数 row 别数 `- id:`）**、**`dsh.profile.bundles` 字段专节：启动四道关与跳过语义、谁在改它、四个常见误判**、安装 × `bundles` 四象限、bundle 三形态与判定、row 住哪层、要加东西时的决策树、MCP 一服务一行不装包、别重复挂；0.3.0 的 server 行写法、凭据注入、两种传输与排障见类内索引）；插件安全评审的零执行扫描、26 条规则、判定表与「只给结论」输出契约；Web 搜索付费 vs fetch 边界；轨迹视图与 `run_code` 渲染；聊天输出里成对美元符号被当行内公式的坑与规避（价格写「美元」或转义）。另两篇：PTC 绑 preset 的问题与 `run_code` 双通道改法；插件生态四块原生短板与公共 npm 包名存废表（上游文档给的作用域约一半 404）；预设四模式的子插件挂载（persona 两个槽位与系统提示词分段顺序、部署级/预设级落点与「风格无设置项」、极简模式无指令行故不读 AGENTS.md）；**Profile 与预设的两层边界**（进程级宿主 vs 会话级 agent、预设是 profile 配置树里的一行、只有同一 `cordis:group` realm 内才能提供服务、`dependencies` 的四种 spec、会话头有 `agentPreset` 无 profile 字段而恢复依赖同名预设；**rc.5 注入链路**：包解析/配置合成/Cordis DI/scoped 注册/模型上下文/Client 六种注入、eager 共享 preset revision、`inject`/`scope`/`isolate` 分工、Host 与 preset 两棵树同 `id` 不互相禁用、服务泄漏拒绝与失败落点；**一句话比喻**：Profile 管「装不装、怎么配」、Preset 管「用不用」，Host 插件只认 Profile，Preset 只能从 Profile 备好的池子里挑，且只能挑已在解析表里的）；内置 plan mode（`/plan`、log-only `plan/mode`、`exit_plan_mode` 审批）；`asar.mjs` 头部填充致自检失败的绕法；**思考强度的默认值**（目录只列 `low/high/max` 且不声明默认档，未选档时插件不发 `reasoning_effort`，落到上游：DeepSeek 文档说默认开思考、effort=`high`，`medium` 会被折回 `high`）；**上下文压缩**（日志/surface/请求三层、只追加的 `compaction/*` 仅日志事件与 `surfaceOp: replace` 遮蔽、范围永远从第一个非 `system/message` 节点起、阈值 `0.8` 与保留比 `0.16`、三个入口的轮次边界——`/compact` 只认空闲、`compactRegion` 必须有 open turn、切点须过工具配对校验、缓存账：摘要调用复用热前缀而失效点是被替换的第一个 token、频繁压缩才是浪费）与「会话内不能换装、只有 `/plan`/切模型/`/permission` 三个旋钮」；2026-11-26 补：按挂载位置分的三类插件（Host/预设子插件/Client 模块）、两种「加插件」（装包 vs 加行）、`cordis.patch.yml` 的 `group`/`include`/`!!js` 语法速查；2026-11-27 补：`dsh web` 启动与带 token URL、前台常驻与任务计划自启、Desktop/Web 同时跑的代价与取舍；自动化任务（Schedule）：宿主级存储、四个模型工具与 RRULE 目标、投递/状态/归档边界；统计页签的「工具用时」（插件身份、逐次累加 vs 总用时条区间并集、计时边界与 Code-Mode 例外）；DSH × Pi 跨宿主桥接：T1–T8 八类关系、24 项（9 连接器/7 组件/8 数据面）的版本与兼容线、场景选型、命名陷阱与安全边界（`pi2dsh` / `dsh-pi-agent` / `dsh-pi-subagent` / `dsh-pi-bridge` / `pi-dsh` / `pi-dsh-tools` 等；文档级，本轮只复核版本与 peer）；Desktop 壳的 Electron 版本/进程内存快照，以及社区 Tauri/Bun/GPUI 重写版的许可证、星数与发布现状（未安装实测） |
| [`agent-harnesses/omo-slim/`](agent-harnesses/omo-slim/) | **类内索引见 [`agent-harnesses/omo-slim/README.md`](agent-harnesses/omo-slim/README.md)**。OMO slim 插件：角色名册、配置 schema、Council 多模型共识机制、生成的 preset 与 provider 来源、随包 11 个 skill 全表（含估工/防照抄/收手三个行为约束型） |
| [`agent-harnesses/opencode/console/`](agent-harnesses/opencode/console/) | opencode.ai/console 的对象模型与页面位置：Member 只含自然人、Service account 是机器身份、Credentials/Active 的读法、`Legacy:` 账号的由来、`Restricted · 1 scope` 与 `All` 两类 key 的风险差异、Activity 四个标签分工；含打码截图。Go 订阅：额度按模型分配（旗舰 15 美元、便宜主力 100 美元；Go Plus 40 美元/月，各模型额度为 2–4 倍）、额度到 token 的核算式、页面「×」是套餐内消耗倍率而非 API 价、旧口径与限时活动不能进预算 |
| [`agent-harnesses/opencode/host/`](agent-harnesses/opencode/host/) | 托管 OpenCode CLI 怎么定位、有哪些子命令、PATH 里同名 V1 的辨识、托管配置文件 |
| [`agent-harnesses/opencode/provider/`](agent-harnesses/opencode/provider/) | provider 从哪来（内置 catalog 三层来源）、凭据归谁（opencode-go 与 opencode 同身份）、端点（zen/inference 同网关）、配置块作为覆盖层删了会怎样、OpenChamber 怎么管 provider |
| [`agent-harnesses/opencode/session-provenance/`](agent-harnesses/opencode/session-provenance/) | 从 `opencode.db` 回溯某文件是哪个模型、哪次会话产出的（相似度比对、multi-run worktree 的过滤坑） |
| [`agent-harnesses/opencode/storage/`](agent-harnesses/opencode/storage/) | 本地库的存储机制与体积：`-wal`/`-shm` 是什么与为什么不能手删、删了为什么不缩（freelist/VACUUM/auto_vacuum）、收缩流程与风险、粘贴图片存文件还是 base64 落库 |
| [`agent-harnesses/opencode/v2/`](agent-harnesses/opencode/v2/) | **类内索引见 [`agent-harnesses/opencode/v2/README.md`](agent-harnesses/opencode/v2/README.md)**。OpenCode V2 的分发（CLI/Desktop 两条线、Windows 装 Desktop 不带终端命令）、三端一服务架构、web UI 认证与端口、V1/V2 源码对照纠错、插件注册工具的实际 API（无工具文件形态、`ctx.tool.transform`、schema 三选一、发现路径与单文件限制）、技能发现与 Skill Bundle（嵌套分组、单文件技能、frontmatter 真实约束、主从代理编排）、Desktop 代码评论的落点（composer/note）与"聊天绑定 session"的定位、内置工具的实际注册名（`shell` / `patch`）与 V1 清单的差异（`bash` 会被路由到 `shell`、`apply_patch` 权限并入 `edit`）、LSP 的官方口径（保留配置、不跑服务器、不暴露工具、不产诊断，改用 lint/typecheck）、`todowrite` 默认关闭需 `experimental.todo`、`browser` 是 Code Mode 命名空间而非单个工具，以及与 Pi 对照 |
| [`agent-harnesses/vscode/`](agent-harnesses/vscode/) | VS Code 1.143：harness（Copilot/本地）两套 agent 与指令来源、Copilot Chat 内置包与旧条目边界、关掉内置 chat 扩展的联动与界面变化、BYOK 覆盖范围与语义索引来源、OpenCode 模型接入；扩展禁用/卸载与更新残留、键位覆盖与组合键陷阱、补全折叠与语言服务边界、GitHub 集成边界、光标字体 Profile 等设置坑 |
| [`agent-harnesses/workbuddy/`](agent-harnesses/workbuddy/) | WorkBuddy 桌面与同源 CLI：两侧技能/记忆/连接器隔离、内置工具与技能的区别、场景路由与输出形态、自定义模型热加载与协议边界、专家包结构、会话目录编码与 JSONL 结构、`/compact` 与 `/总结` 三种触发路径；记忆机制三条互不同步的链路（云端画像 / 用户级 `~/.workbuddy/` / 项目级 `.workbuddy/memory/`）、谁才叫「自动」、设置面板三项各自的落点、注入优先级（指令→人设→记忆）的措辞依据、两套同名 `MEMORY.md` 的辨识 |

### 3. `eval-and-model/` —— 模型评测与浏览器性能测量

| 类目 | 讲什么 |
|---|---|
| [`eval-and-model/browser-devtools/`](eval-and-model/browser-devtools/) | Chrome DevTools MCP：抢前台与后台开页面、rAF 节流、用 trace 量动画每帧开销、SVG 局部/全局坐标互量 |
| [`eval-and-model/eval-comparison/`](eval-and-model/eval-comparison/) | **类内索引见 [`eval-and-model/eval-comparison/README.md`](eval-and-model/eval-comparison/README.md)**。同一任务下多个模型产物的横向对比（先例：两个鹈鹕骑自行车动画的实现与性能；追加：Iceman 版"轮子绕画布中心公转"等三处硬伤与验证方法；再追加：混元 4 版的传动系自洽性、三层视差无缝与四版横向对照；再追加：MiMo V2.6 Pro 版实测与五版对比，含「周期比==画出齿比」勘误、两骨 IK 腿与无缝回绕） |
| [`eval-and-model/model-eval/`](eval-and-model/model-eval/) | 跑分口径与模型路由（2026-11 快照）：同名基准不同 harness / 版本 / 推理档能差十几分（Terminal-Bench 4.0 从 26.8 到 42.3、AA Index 从 28 到 42），厂商自测与独立实验室分开看；按五个任务方向与 OMO Slim 角色、Office 五个工位选模型的分配表与避坑。档位判断（2026-12）：标价与参数量不等于档位（8.40× 的旗舰输给 0.28× 的 Flash）、「上位替代」的三条判据、把「未测」当「更强」的误判、1–3 分当平手。编排与执行分层：规划模型按判断力选而非按单价、成本倍率公式与压 token 占比的办法、跨厂商配对、计划模板五要素与四问自测 |

### 4. `tooling-and-env/` —— 工具、MCP 与本机环境

| 类目 | 讲什么 |
|---|---|
| [`tooling-and-env/browser-skill/`](tooling-and-env/browser-skill/) | BrowserSkill（v1.0.7，`~/.workbuddy/skills/browser-skill/`）扩展的五个快捷功能：视频录制 / 网站调试 / 长截图均有 CLI、操作录制为 `bsk record`、操作审计仅面板入口且文档无章节；附各自的上限与前置（视频 24h 过期、抓包只记开抓之后、长截图不支持嵌套滚动与虚拟列表）；以及为什么 agent 总新开窗口（Agent Window 隔离 + 默认后台新建 + 借用页签三连，确认框不可绕过）；daemon 篇：`--foreground` 为何必须套宿主后台托管、`BSK_AUTO_START=0` 复用探测、扩展"未连接"的排查顺序与四个误区 |
| [`tooling-and-env/document-generation/`](tooling-and-env/document-generation/) | Windows 生成中文 PDF 的两条路：Pillow 纯用户态位图（无文字层，5 类排版 bug、A4@200dpi 常量、看图验收）vs Word COM 文字层（需 `danger-full-access`，Low IL 下挂起）；PDF 页码/`ToUnicode` 字节级验收与两种「假成功」 |
| [`tooling-and-env/encrypted-db-reading/`](tooling-and-env/encrypted-db-reading/) | 微信 PC 客户端本地加密库读取的宏观机制：官方三条导出边界为何都走不通、读取链路、SQLCipher 4 页格式与密钥派生（官方设计 + 源码复核）、密钥获取按客户端版本分两代、加密态先合并 WAL 再解密、`contact/session/message_N` 表结构与 zstd、工具生态分类与选型/风控风险；客户端版本相关部分本机未复现，标文档级 |
| [`tooling-and-env/sensenova-skills/`](tooling-and-env/sensenova-skills/) | SenseNova-Skills 图像能力速查（读源码得出，非实跑）：五个 skill 分层、三个生图后端的端点与响应形态、配置优先级与 `.env` 查找顺序、六条坑（21:9 / 4K / 改图锁模型 / 空转参数 / 配额 / 水印），以及"Windows 不必上 WSL2"的本机实测纠正 |
| [`tooling-and-env/web-search-mcp/`](tooling-and-env/web-search-mcp/) | 免 Key 搜索的真实形态（端点 + 请求头，三家已实测：Tavily 200 出结果、Exa MCP 返回 `web_search_exa`、TinyFish 带头 200 仅 1 个工具 / 不带头 401）、五个候选项目的覆盖与回退对比、fork `search-rotation-mcp` 补 TinyFish 后的改造清单与验收标准 |
| [`tooling-and-env/windows-shell-env/`](tooling-and-env/windows-shell-env/) | Windows 上的三层环境：PSReadLine 补全与预测的真实默认值（Tab 是逐项循环、Ctrl+Space 已是菜单补全）、Git Bash 是 MINGW64+MSYS2 而非 Linux、WSL 的 `ext4.vhdx` 与迁移三步、`wslc` 不是「WSL 3」 |
| [`tooling-and-env/windows-desktop-apps/`](tooling-and-env/windows-desktop-apps/) | Windows 开源桌面工具选型：文件管理器（Arke/Files/rustyfiles）、剪贴板（EcoPaste）、任务管理器（Argus）、PDF（PdfCraft）与系统级去广告（Zen）；含适用约束、淘汰记录与 2026-12-31 元数据快照；未安装实测 |

### 5. `domain-notes/` —— 领域查证、读书与备考笔记

| 类目 | 讲什么 |
|---|---|
| [`domain-notes/catholic/`](domain-notes/catholic/) | 中国天主教的人物、教区与教会法查证：济南教区张宪旺主教的选举/批准/祝圣/继任、2004 年有无中梵协议、主教座堂与主教府的区别、韩承博神父履历与任职；来源冲突（断交 1951/1954）与未核实项单列；天主教与圣经的公开资料查证：拉丁文作为拉丁教会礼仪/法律/神学语言的定位、从《武加大译本》到梵二与 2025 年教廷新《总规章》的脉络（拉丁文不再作为教廷第一官方语言、文书可用其他语言、2025 年 34 个教区获旧礼弥撒堂区许可）；圣经原文三语（希伯来文/亚兰文/希腊文）、73 卷正典、耶稣未写圣经、作者的传统归属与现代争议、哪些作者接触过耶稣 |
| [`domain-notes/exam-prep/`](domain-notes/exam-prep/) | 考试备考的事实与真伪校验：山东省考行政执法专业科目的考情、回忆版真题发布节奏与入口、小红书笔记 ID 时间戳反推、AI 假真题三处硬特征；方法可迁移，日期/题量/渠道以当年度公告为准 |
| [`domain-notes/food-safety/`](domain-notes/food-safety/) | 火锅丸子的含肉量标准与选购：SB/T 10610 分级（总含肉量 65%/55%/45%）、SB/T 10379 的 8% 与 10% 下限、DBS44/005-2024 汕头牛肉丸（>90%）与 T/CZBXBZ 01-2025 潮州牛肉丸（≥80%）的差异；蟹棒、龙虾丸、墨鱼丸等品类的主料与「名不副实」情形；香港消委会 60 款肉丸检测（高钠、猪/鸡基因、龙虾丸无甲壳类基因）；看标准号、配料表、定量标示与营养成分表的选购清单 |
| [`domain-notes/home-cooking/`](domain-notes/home-cooking/) | 鲁中家常菜做法与食材/调料取舍：松莪（松蘑/松蛾）名称与地域口径；干松莪粉皮版与鲜松蘑版两份菜谱的葱、老抽、泡菇水、炖制时长差异对照；用户指定葱段＋老抽的合并定稿做法，以及「泡菇水留用、先煸后炖、粉皮最后 5 分钟」三条骨架与野生菌安全提醒 |
| [`domain-notes/python-internals/`](domain-notes/python-internals/) | CPython 3.15 的 JIT 分层执行：字节码与自适应特化（Tier 1）→ 回边/入口计数器（默认 4000/8190、backoff 6 与 8190 退避）→ trace 录制与 uops 优化 → Copy-and-Patch（构建期 LLVM 21 生成 stencil，运行时回填）→ executor、`ENTER_EXECUTOR` 与 deopt/side exit；含 configure 四值与 `PYTHON_JIT` 启用方式、3.15 官方性能口径、PEP 836 撤回与 main 分支现状（2027-01-01），标源码级/文档级 |
| [`domain-notes/reading-notes/`](domain-notes/reading-notes/) | 读书/史料笔记（非实测）：《卫国那些事儿》与《左传》引文核对 |
| [`domain-notes/screen-history/`](domain-notes/screen-history/) | 早期美国动画的放映与工艺：米老鼠短片作为正片前加映短片的首映与重映、黑白与三色 Technicolor 的时间线和成本口径、1928 年电视的真实状态、赛璐珞分层描线 / 背面涂色 / 定位钉 / 逐格曝光 / 一拍二的完整流程，以及「分层 vs 涂背面」的目的差异；另收《蒸汽船威利》「首部有声片」之争（Song Car-Tunes / 晚餐时光）、barsheet 与弹球同步、鹦鹉台词与三个榜单名次；以及感光胶片的冲洗链条（潜影→显影→停显→定影）、「正/负是影像极性而非胶片品种」、原底→中间正片→中间负片→发行拷贝的四代链路、反转片这条绕路与 Polavision 这个「拍完即播」的唯一例外；电影史查证：《滑铁卢》（1970）是意大利主导的意苏合拍片，不是纯苏联电影；邦达尔丘克是苏联体制内导演，参与者而非「自由艺术家」；出品国判定标准与苏联合拍制度，附 2026-12-27 对英/俄维基与 Mosfilm 官网的复核记录及未核实项（预算口径、奥斯卡年份差异、苏联观影人次未找到依据） |
| [`domain-notes/writing-prompts/`](domain-notes/writing-prompts/) | 中文改写提示词：降 AI 检测清单（用户实测约 40%→0.x%，未独立复现）、它实际改了什么、已知副作用 |
| [`domain-notes/consumer-products/`](domain-notes/consumer-products/) | 电商商品对比与选购：同系列不同渠道型号的参数差异、五星脚/脚轮/后仰等硬件对比、实时价与渠道售后核对；另收 2026 年度拼多多/抖音/酷安/闲鱼「十大平价好物」编辑参考榜（非官方榜、价格分活动/券后/二手口径）及榜单路由器 OpenWrt 支持核对（BE3600U 不能刷、AX3000T 官方支持仅 RD03/RD23、TYFZA1 社区移植风险、BE7200 Ultra 社区固件）；以用户核对口径为主，第三方横评滞后与冲突处单列 |
| [`domain-notes/frontend-ui/`](domain-notes/frontend-ui/) | 前端列表交互与布局机制：吸顶分组条带成立的 CSS 前提（确定高度滚动口、不透明条带、无缝顶部）、组名盖住首行的几何关系、为什么 `scroll-padding-top` 管不到原生滚轮、2.4.6–2.4.10「滚动前钳位」取代「滚完回拉」的迭代，以及滚轮控制器与键盘补偿的参数和取舍 |
## 建类判据

一次全库结构巡检（23 个分类逐个读完、再互相评边界）暴露出来的问题几乎都是同一类：**同一个事实在两个分类里各写了一遍，靠文末互链硬撑**。判断"该不该新建文件夹、该不该并"用这几条：

1. **一个答案只能有一个落点。** 先问"读者想查这件事，会翻哪一篇"，那篇就是权威，别处最多留一行引用。互链不算划界——两篇各写一遍、结尾各指对方一次，读者还是得读两遍。
2. **按"目的"分界，不按"提到了什么"分界。** 三篇都提到 `opencode.db` 不算重叠（一篇回溯产出、一篇讲体积收缩、一篇讲凭据残留，关切不同）；两篇都在回答"凭据在哪"才是重叠。
3. **说得出这个类收的第二篇长什么样，才建文件夹。** 说得出来就成类，单文件也行（`git-github/git`、`sensenova-skills`、`session-provenance` 都是这么立的）；说不出来（一次性对照、一次性纠错记录）就写成某个分类里的一节。
4. **横切类只做索引，不复制事实。** 按概念或用途切的分类（`agent-harnesses/cross-cutting`、`agent-harnesses/cross-cutting`、`agent-harnesses/cross-cutting`）负责"卡在哪一步、该看谁"；具体路径和命令留在工具类里。
5. **目录名的宽窄要对得上内容。** 比内容宽（只写"删分支"却叫"分支"）会被误读，比内容窄（装进通用手段却只叫某个厂商）迟早放错东西。对不上时优先移篇或改名，别靠索引描述长期兜。

## 写作纪律（重要）

- **不写隐私**：不写账号名、邮箱、仓库 URL、本机绝对路径、token 或它的任何派生物（哈希、前缀）。
- 需要举例时用占位符：`<owner>/<repo>`、`<path>`、`~/.config/<app>`。
- **图按性质选画法，别自己拼 ASCII 框图或渲染图片**：
  - **Mermaid**（md 里直接写 ` ```mermaid ` 代码块）：时序（谁先谁后、谁并行）、判定分流（if/else 树）、状态流转、分层依赖、流程步骤。好处是 GitHub 直接渲染、能 diff、能复制。
  - **`.excalidraw`**（任何支持该格式的编辑器都能打开，带 Excalidraw 扩展的 VS Code 即可）：需要自由布局、手绘标注、并排对比的草图。文件名带"草图"语义，并在对应 md 里用相对链接指过去。
- 纯目录树、命令、表格、清单这类**不是图**的内容照常写文本 —— 给它们套一张图只会多一层阅读成本。
- Mermaid 图里同样不写隐私：路径用 `<owner>/<repo>`、`<path>` 这类占位符。
- Mermaid 坑（实测，mermaid 11）：尖括号按图类型处理不同 —— **flowchart** 里裸写 `<name>` 会被当 HTML 标签整段吃掉，必须用 `&lt;` `&gt;`；**sequenceDiagram** 里反过来，`&lt;` 直接 Parse error，尖括号裸写即可；**stateDiagram** 的迁移标签（`s1 --> s2: …`）两种写法都会被搅乱（`&lt;` 错位、裸 `<` 连后半句一起吃），干脆别在这种标签上放尖括号。`#` 同理：sequenceDiagram 的消息和 Note 里会**截断后文**（`a ## b` 只剩 `a`），flowchart 里裸 `#` 无害，只有 `#35;` 这类实体码会被解码。长标签用 `<br/>` 手动折行，不然宽图在 GitHub 上会被缩到看不清。
- 既有的 `.excalidraw` 保持原样，不按新划分去迁移 —— 那批图本来就是按当时的口径画的。
- 命令优先给"只读"版本；破坏性命令必须同时写清风险和前置检查。
- 每条结论标证据等级：**已验证**（本机实跑或本机文件核对）> **源码级**（读上游源码/包内容，没跑）> **文档级**（官方文档、README、元数据口径）> **推测**。非实测为主的文件开头写清依据哪几路，文末单列未验证项；时效性强的补一句有效窗口。
- 外部文档入库前至少复核一条关键结论（`curl` 探端点、`npm view` 查包、在安装目录 grep），把实测与文档口径的差异写进文件——差异比原文更有用。
