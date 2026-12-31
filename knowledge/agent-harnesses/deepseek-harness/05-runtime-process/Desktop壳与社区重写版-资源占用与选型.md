# DSH Desktop 的资源占用与社区 Tauri/Rust 重写版现状

> 核对：2026-12-31。依据：前序会话的本机实测摘要（安装目录、进程内存、`dsh --help`、社区项目检索）＋本轮只读复核（`dsh --version`、安装目录 `version` 文件、`resources/runtime/versions.json`、Electron v44.11.5 的 DEPS、`Get-Process` 两次采样、`gh api` 查社区仓库/发布/README）。
> 社区项目**均未在本机安装或运行**；其架构、功能与性能数字来自各自 README（文档级），仅仓库元数据与发布包列表经本轮核实。DSH 为 nightly 预发布，版本与行为会漂移。

## 结论

- 官方 DSH Desktop 仍是 Electron 壳 + 内嵌 Web GUI。本轮复核时版本为 `0.4.0-rc.2`、Electron `44.11.5`，desktop profile 下 6 个 `DeepSeek Harness` 进程。
- 截至快照，官方桌面端未见 Rust/Tauri 版本；前序调研记录称官方另有 Rust SDK 客户端，但不是桌面替代品（本轮未复核官方全部发布渠道）。
- 官方能"去掉 Electron 壳"的路线是 `dsh web`（等价 `dsh --profile web`）：浏览器替代桌面壳，Node 宿主仍在，且使用独立 profile；启动、认证与常驻见 [Web 进程：启动、后台常驻与 Desktop 共存](Web进程-启动常驻与Desktop共存.md)，Desktop/Web 判定见 [运行环境-Desktop还是浏览器Web](运行环境-Desktop还是浏览器Web.md)。
- 社区 Tauri/Rust 重写版目前**不适合**作为 Windows 非程序员的日常主力：`dsh-tauri` 仍内置 Chromium 运行时且有"禁止商业性二次开发"附加条款；`dsh-bun` 体量小、基准来自作者自测；GPUI 重写版只在 Apple Silicon 上构建测试、无发布包、仍自称实验品。日常继续用官方 Desktop；在意资源占用先评估 `dsh web`；GPUI 版只保持关注。

## 本机快照（desktop profile）

| 项 | 值 | 证据 |
|---|---|---|
| DSH 版本 | `0.4.0-rc.2` | `dsh --version`；exe FileVersion（**已验证**） |
| Electron | `44.11.5` | 安装目录 `resources/version`（**已验证**） |
| Chromium | `152.0.7977.169` | Electron `v44.11.5` 标签的 `DEPS`（**已验证**） |
| Node | `v24.22.3` | Electron `DEPS`；DSH `resources/runtime/versions.json` 的 `node` 也是 `24.22.3`（**已验证**） |
| pnpm | `11.28.5` | DSH `resources/runtime/versions.json`（**已验证**） |
| 进程数 | 6 | `Get-Process`（**已验证**） |
| 工作集合计 | 约 1,126–1,136 MB | 两次采样；`WorkingSet64` 相加（**已验证**，随负载波动） |
| 私有内存合计 | 约 1,315–1,328 MB | 两次采样；`PrivateMemorySize64` 相加（**已验证**，随负载波动） |

测量命令：

```powershell
dsh --version
Get-Content -LiteralPath '<install>\resources\version' -Raw
Get-Content -LiteralPath '<install>\resources\runtime\versions.json' -Raw

$p = Get-Process | Where-Object { $_.ProcessName -eq 'DeepSeek Harness' }
"count=$($p.Count)"
"WS_sum_MB={0:N1}" -f (($p | Measure-Object WorkingSet64 -Sum).Sum / 1MB)
"Private_sum_MB={0:N1}" -f (($p | Measure-Object PrivateMemorySize64 -Sum).Sum / 1MB)
```

Chromium/Node 版本的核对方式：

```powershell
gh api 'repos/electron/electron/contents/DEPS?ref=v44.11.5' `
  -H 'Accept: application/vnd.github.raw' | Select-String 'chromium_version|node_version'
# 相邻行输出：'152.0.7977.169' 与 'v24.22.3'
```

口径提醒：

- 前序会话记录为工作集约 1.19 GB、私有内存约 1.54 GB（日期未注明）；与本轮的 1.1/1.3 GB 不同，说明这类数字只能当量级参考，不能当固定占用。
- 进程间有共享内存，GPU 进程也计入；不要把工作集或私有内存相加当成真实物理占用。

## 官方 `dsh web`：去壳但不等于无运行时

- `dsh web` 省掉的是 Electron 自带的 Chromium 壳；Node 宿主仍在。
- 它是独立 profile，配置/插件与 `desktop` 分开；默认仍共享 `~/.dsh` 下的会话、凭据与存储（详见 [Web 进程：启动、后台常驻与 Desktop 共存](Web进程-启动常驻与Desktop共存.md)）。
- 相比 Desktop 实际能省多少内存/CPU，本轮未量化；尤其浏览器本身也要占内存。

## 社区与重写项目

| 项目 | 技术路线 | 现状（2026-12-31 仓库数据） | 限制与注意 |
|---|---|---|---|
| `dsh-tauri/deepseek-harness-desktop` | Rust + Tauri 2 桌面壳；README 写明窗口与界面由**安装包内置的 Chromium 运行时**呈现，复用或准备 npm/pnpm 与 Harness 内核 | 3,777 星；MIT + `LICENSE.details` 附加条款；最新 v0.40.0（2026-12-29）；有 Windows/macOS/Linux 安装包 | 仍带 Chromium，不是"去 Chromium"的轻量方案；附加条款禁止商业性二次开发或衍生（直接商用允许）；首次启动可能联网初始化；未本机验证 |
| `evinelias/dsh-bun` | Tauri v2 + Bun + Elysia，零 Node、零 Electron；提供 CLI 与桌面安装包 | 18 星；MIT；最新 v0.2.19（2026-12-06）；有 Windows x64 setup | 体积/启动/延迟基准为作者自测；用户基数小；插件兼容性与长期维护未独立验证；未本机验证 |
| `sloemo01/deepseek-harness-gpui` | Rust + GPUI 原生重写，自带窗口、Agent 循环、工具与存储 | 30 星；MIT；无发布包（需自行编译）；README（2026-12-31 自述）称作者自用 Mac，仅 Apple Silicon 构建测试，跟随上游 0.4.0-rc.2 | README 自称仍是实验品；Intel Mac/Windows/Linux 未测（Windows 版"正在尝试"）；不适合作为 Windows 日常 |
| 其他薄 Tauri 壳 / Rust 重写 | — | 前序调研：星标低、维护弱或已停更 | 未逐个复核；不建议用于日常 |

## 为什么暂不替换

1. **功能对齐**：官方版与官方插件、会话、更新节奏同步；社区版跟随上游有滞后（GPUI README 也说明部分功能未接手）。
2. **稳定性代价**：对非程序员的办公场景，崩溃、插件不兼容、断更的代价高；`dsh-tauri` 仍带 Chromium 且附加许可条款，`dsh-bun` 用户基数小，GPUI 版没有 Windows 构建。
3. **资源诉求**：先试 `dsh web`（省 Electron 壳），不要为了省 Electron 直接换到社区重写版。
4. **关注点**：GPUI 重写的 Windows 支持进展；`dsh-bun`/`dsh-tauri` 的独立验证与社区规模。

## 未验证项

- 社区版均未安装或运行：崩溃率、与官方会话/插件/配置的迁移成本、实际内存节省、Windows 兼容性均未测。
- `dsh web` 相比 Desktop 的实际内存/CPU 节省未量化。
- "官方未见 Rust/Tauri 桌面版、仅有 Rust SDK 客户端"沿用前序调研结论，本轮未遍历官方全部分发渠道。
- GPUI 版对 Windows 的支持状态以 README 自述为准，会变化。
- `dsh-tauri` 内置 Chromium 的实现方式、首次启动联网初始化细节按 README，未拆包验证。
- 星数、版本、发布包均为 2026-12-31 快照。
