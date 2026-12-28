# MCP：0.3.0 新行写法、凭据注入、两种传输与排障

> 核对：2026-12-13。有效窗口约一个 rc 周期（对应 `0.3.0-rc.1`），跨版本要重新核对。
>
> 依据两路：① 前次会话从 `0.2.2-rc.5` 排障到 `0.3.0-rc.1` 的转述总结（本机实测，但本轮未重跑）；② 本轮只读查本机打包归档里的 mcp-manager / connectors 的 README 与源码，以及本会话工具表的字段（**源码级 / 文档级 / 已验证**）。转述与复核结论分开标，差异写在对应小节。
>
> 与同目录的分工：row 的一般语义（覆盖 vs `insert`、`config` 整段替换）见[插件体系与安装](插件体系与安装.md)；通用凭据解析顺序见[凭据体系与密钥打码](../02-model-credentials/凭据体系与密钥打码.md)。本篇只回答 DSH 的 MCP 这一条线。

## 一、版本与几个包的职责

`0.2.2-rc.5` 时代出过一次「7 个 MCP 瘫痪 5 小时没人发现」的事故；`0.3.0-rc.1` 新增了 Connectors 页和 `dsh-mcp-manager/server` 这个**一个 server 一行**的模块（转述；**已验证**：本机归档内 `@deepseek-ai/dsh-client-ui-connectors` 的版本就是 `0.3.0-rc.1`）。

| 包 | 职责 |
|---|---|
| `dsh-mcp-client` | 单个 MCP 连接：协议握手、工具同步、重连（源码级） |
| `dsh-mcp-manager` | 管理一批连接，提供状态汇总、`restart`、`probe`、`watch`（源码级） |
| `dsh-mcp-manager/server` | **一个 server 一个 row**，注册给 manager（源码级） |
| `dsh-client-ui-connectors` | 插件页的「连接器」tab，实验性 bundle，随发行版默认关闭（文档级） |

```mermaid
flowchart TD
    A["profile patch<br/>cordis.patch.yml"] --> B["新：server 行<br/>mcp-server-&lt;name&gt;<br/>module = dsh-mcp-manager/server"]
    A --> C["旧：mcp-manager 的<br/>config.servers 字典"]
    B --> D["mcp-manager<br/>每个条目挂一个 client 实例"]
    C --> D
    D --> E["工具注册为<br/>mcp__&lt;serverName&gt;__&lt;tool&gt;"]
    E --> F["streamable-http：连 URL"]
    E --> G["stdio：spawn 本地子进程"]
```

## 二、配置：新旧两套都能跑，改一个 server 用新行

| | 旧写法（0.2.x） | 新写法（0.3.0） |
|---|---|---|
| 位置 | `mcp-manager` 行的 `config.servers` 字典 | 每个 server 一个独立 row |
| 模块 | `@deepseek-ai/dsh-mcp-client` 或 manager 字典 | `@deepseek-ai/dsh-mcp-manager/server` |
| 连接器页可见 | 否 | 是 |
| 单个出错的影响 | 字典整体校验 | **只有那一行失败**，其他 server 照常启动 |
| 改一个 server | 要重述整个字典 | 只动它那一行 |

新行示例（`url` 用占位符，真实值按各服务填）：

```yaml
- insert:
    - id: mcp-server-<name>
      name: '@deepseek-ai/dsh-mcp-manager/server'
      config:
        serverName: <name>
        transport: streamable-http
        url: '<MCP 服务地址>'
        startupTimeoutMs: 60000
```

**patch 方言最大的坑（转述实测，踩过两次）**：顶层 `- id: xxx` + `config` 是**覆盖已存在的行**；行不存在时报 `patch: entry "xxx" not found` 并**静默跳过**。要新增行必须写在 `- insert:` 下。第一次误用顶层写法，结果 9 个 MCP 一个都没挂上。通用的覆盖 vs `insert` 语义见[插件体系与安装](插件体系与安装.md)的 row 一节。

行级字段（源码级，来自 mcp-manager 的 README 与 schema）：

| 字段 | 规则 |
|---|---|
| `serverName` | 必填，匹配 `[A-Za-z0-9_-]{1,32}`，同一作用域唯一；工具名即 `mcp__<serverName>__<tool>` |
| `enabled` | **新行不接受这个字段**——新行的 config 是 `serverName` + 一个 `servers` 条目除 `enabled` 以外的字段；旧字典里的 `enabled: false` 仍以 `disabled` 状态留在列表里 |
| `disabled` | 行级 `disabled: true` 卸载该行：manager 卸载 server、撤回工具、不再列出它 |
| 冲突 | `serverName`（或 `oauth.credentialKey`）被别的 server 占用时，**坏的那一行单独失败**，宿主警告该行未激活，先声明的继续服务 |
| 改配置 | `config` 变化时**只重启这一台**，其他 server 不受影响 |

## 三、凭据机制：为什么必须走 manager

```yaml
headers:
  Authorization: 'Bearer ${credential:<REF>}'
```

| 环节 | 规则 / 证据 |
|---|---|
| 前提 | `expandTemplates: true`，否则 `${...}` 原样发出去（**源码级**：默认 `false`，设为 true 才解析 `command` / `args` / `env` / `cwd` / `url` / `headers` 里的引用） |
| 谁能解析 | 加载阶段必须能看到 credentials provider；缺了报 `MCP credential templates require a credentials provider`（**源码级**：报错字符串在 mcp-client 源码里逐字命中） |
| 找不到时 | 该条目进入 `waiting-credentials`，不消耗重连次数；`failOnStartupError: true` 时才拒绝激活（文档级） |
| 值从哪来 | 本地 provider 会读凭据库的 `refs:`，也会读宿主继承的环境变量。通用解析顺序见[凭据体系与密钥打码](../02-model-credentials/凭据体系与密钥打码.md)，本篇不重复 |
| 日志打码 | `expandTemplates` 或 OAuth 打开时，诊断保留原因链但把每个已解析的值和 OAuth access token 换成 `[redacted]`（源码级） |

**复核补出的差异**：文档明确说「两者都关时诊断保留完整错误文本」，不是所有情况都打码；所以明文 token 配置在启动报错里是有可能被原样打印的，不能靠打码兜底。

**关键经验（转述，0.2.2 实测）**：独立的 `mcp-client` 行拿不到 credentials provider，用 `${credential:...}` 会失败；manager 加工的子实例能拿到，因为 manager 自己声明了依赖、子实例挂在它的上下文下。源码侧能看到 manager 为每个条目挂一个 client 实例、并在实例内部处理凭据轮换（源码级），这条支持「必须走 manager 路径」，但「独立行拿不到」的具体触发点本轮未复现。

## 四、两种传输的差异

| | `streamable-http` | `stdio` |
|---|---|---|
| 形态 | 连远端 URL，无本地进程 | 启动本地子进程（`command` / `args` / `env` / `cwd`，源码级） |
| 沙箱 | 不涉及 | 由 MCP SDK 直接 spawn，**不走 DSH 的 bash/pwsh/文件读写/终端四类沙箱调用**（转述；沙箱边界见[权限-沙箱与提权](../03-permissions-sandbox/权限-沙箱与提权.md)） |
| 环境变量 | 凭据放 `headers` | 父进程环境里的凭据被清洗（含 `KEY` / `TOKEN` / `SECRET` 的一律丢弃），必须在 `env:` 里显式写或用 `${credential:...}`（转述 + 文档级「ambient credentials are scrubbed」） |
| 需要完整权限吗 | 不需要 | **不需要**（转述：沙箱不覆盖这一路径） |
| 文档补充 | — | 环境变量模板只在 `expandTemplates: true` 时解析；不要把明文密钥拷进对话文本，用凭据引用（文档级） |

## 五、连接器页（0.3.0 新增，默认关）

| 项 | 内容 / 证据 |
|---|---|
| 入口 | 插件 → 实验性插件 → 开启 Connectors；也可在 profile 的 `package.json` 里加 `dsh.profile.bundles`（文档级） |
| 数据来源 | 只读**模块为 `@deepseek-ai/dsh-mcp-manager/server` 的行**，连同开关状态、是否运行、失败原因；bundle 关掉后自定义 server 仍在跑（文档级，源码里就是按这个模块名过滤） |
| 官方连接器 | 飞书、企业微信、钉钉、腾讯会议、Notion、腾讯文档、Linear；靠 OAuth 账户授权，不是自定义 server（文档级：包内带这七家的图标资源） |
| 能做什么 | 列出、添加、编辑、测试连接、开关、删除；从 Codex 的 `config.toml`、Claude Code 的 `../.claude.json` 导入（文档级） |
| 添加新 server | 写成 `mcp-server-<name>` 行、**开启状态**；bearer token 与标记为 secret 的 header/env 存进凭据服务，行里只留 `${credential:MCP_<NAME>_<FIELD>}`（文档级，源码里有同样的写入逻辑） |
| 本地命令提示 | 会先确认「以你的权限、在沙箱外运行」（转述，本轮未在 GUI 复核） |

**「Unrecognized entry」不止一种原因**（文档级复核补出的差异）：除了配置里含 `!!js` 表达式，还可能是**没有 `serverName`**、或者 `transport` 不是 `stdio` / `streamable-http`。这种行既打不开也切不动开关。

## 六、调试方法（实战有效）

| 需求 | 手段 / 证据 |
|---|---|
| 看每行真实加载状态 | Agent 工具 `plugin_manager` → `list_plugins`，看 `fiberPhase`（`active` / `failed`）和 `diagnostic`（**已验证**：本会话工具表确实返回这两个字段） |
| 验证配置组装结果 | 在隔离的 `DSH_HOME` 里建同构 profile，跑 `dsh --profile <name> --dump-config`；`desktop` 被 Electron 独占，不能直接 dump（转述 + 文档级：归档里说明 `--dump-config` 打印配置出的组合）。⚠️ `--dump-config-schema` 会导入每个组合模块读 schema，**只对自己信任的 profile 跑**（文档级） |
| 验证 stdio server 本体 | 手工发 JSON-RPC：`initialize` → `notifications/initialized` → `tools/list`（转述） |
| 强制重载某一行 | `plugin_manager` → `set_plugin` 关再开（已验证：本会话有该工具） |

**`failOnStartupError: false` 的副作用，文档口径与现场观察要分开看**（这是事故的关键）：

- 源码/文档（源码级）：默认 `false`；初始连接或工具同步失败时 harness 仍启动，但该 server 的工具不出现，错误会写日志（`expandTemplates` / OAuth 都关时走 `logger.warn`；设 `true` 才拒绝插件激活，且 app-boot 的启动策略仍允许可选 MCP 失败而不中止宿主）。
- 前次会话现场（转述）：**界面上什么都看不到**，7 个 MCP 瘫了 5 小时才被发现。
- 合起来的判断：错误进了日志不等于浮到了 UI。排查时别等界面提示，直接看 `fiberPhase` / `diagnostic`。

## 七、现有服务器清单与上下文成本

下表是**前次会话的转述清单，本轮未逐项复核**：

| serverName | 传输 | 凭据 |
|---|---|---|
| `deepwiki` / `grep_app` | http | 无需 |
| `context7` | http | `CONTEXT7_API_KEY`（引用名，环境变量） |
| `exa` / `tavily` / `parallel` / `perplexity` / `qcc-company` | http | 各自 refs |
| `paddleocr` | **stdio** | refs，且必须显式写 `env` |

本会话的工具表能看到 8 个带工具的 server（`context7`、`deepwiki`、`exa`、`grep_app`、`paddleocr`、`parallel`、`qcc-company`、`tavily`），`perplexity` 只出现在资源服务名单里；清单与工具表对不上时以当次 `list_plugins` 为准。

共 37 个工具、**每轮都注入上下文**，这是持续成本；前次会话据此判断重叠的 `exa` / `perplexity` 值得关掉（判断属转述，不是工具返回值）。

## 八、paddleocr 专项

| 项 | 内容 / 证据 |
|---|---|
| 工具 | 只有 `paddleocr_vl`（已验证：本会话工具表） |
| `input_data` | 绝对文件路径、HTTP(S) URL、Base64、data URL；**相对路径被拒**（已验证：工具定义逐字写了） |
| `file_type` | `image` 或 `pdf`，**PDF 要显式传 `pdf`**（已验证） |
| PDF 优势 | 直接传 PDF 比先转图好：版面结构、条款层级、表格能整页理解（转述，本轮未做 A/B） |
| 已知噪声 | 印章文字会被当正文吐出来，可用 `runtime_params: { use_seal_recognition: false }` 关掉（已验证参数名；具体噪声是转述） |
| 图像分辨率 | 太小的图会识别错（转述的两组尺寸，本轮未复跑） |
| 云端 | 内容发给第三方识别服务，私有文档要注意（文档级 + 转述） |

## 九、一句话速查

> **新增 server 用 `- insert:`，模块用 `dsh-mcp-manager/server`，凭据用 `${credential:...}` 并开 `expandTemplates`，别开 `failOnStartupError: false` 就以为万事大吉；出问题先看 `fiberPhase` 和 `diagnostic`。**

## 本轮怎么复核的（只读）

在本机打包归档（`<安装目录>/resources/app.asar`）里用 rg 模式检索，关键命中：

- `@deepseek-ai/dsh-client-ui-connectors": "0.3.0-rc.1"` —— 版本。
- `MCP credential templates require a credentials provider` —— 源码里的确切报错字符串。
- `expandTemplates` / `failOnStartupError` 默认值均为 `false`；`mcp__<serverName>__<tool>` 的工具名规则。
- `every row whose module is @deepseek-ai/dsh-mcp-manager/server`、`mcp-server-<name>`、`${credential:MCP_<NAME>_<FIELD>}` —— 连接器页读行与写行的口径。
- `VALID_SERVER_NAME = /^[A-Za-z0-9_-]{1,32}$/`、`disabled: true` 卸载行、坏行单独失败 —— server 行的字段规则。
- `Unrecognized entry` 的三种成因、`ambient credentials are scrubbed` —— 连接器页与 stdio 的文档口径。

本会话工具表另提供了 `fiberPhase` / `diagnostic`、`paddleocr_vl` 的 `input_data` / `file_type` 字段，属**已验证**。

## 未核实项

1. 「独立 `mcp-client` 行拿不到 credentials provider」的具体触发点未在本轮复现。
2. 9 个 server / 37 个工具的清单来自前次会话转述，本轮只核了工具表可见部分；两份不一致时以 `list_plugins` 为准。
3. paddleocr 的印章噪声与两组分辨率阈值是前次会话观察，本轮未跑图。
4. 连接器页「本地命令在沙箱外运行」的提示文案、以及 GUI 上的 `Unrecognized entry` 显示，未在本轮实点。
5. stdio 被丢弃的环境变量清单（`KEY` / `TOKEN` / `SECRET`）未逐项复核；归档只能确认「ambient credentials are scrubbed」。
