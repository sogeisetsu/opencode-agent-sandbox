# Windows 开源桌面工具选型：文件管理器、剪贴板、任务管理器、PDF 与系统级去广告

> 核对：2026-12-31。
> 依据：前序会话的选型调研（场景约束、推荐结论、淘汰记录）＋本轮只读复核（`gh api` 查仓库与发布元数据）。**本轮未安装、未运行任何候选**；功能与性能描述主要来自上游 README（文档级），"性能最强"等属项目自述，未独立压测。
> 快照会过期：星数、版本、签名与 alpha/beta 状态随时变化，引用前用文末命令重查。

## 适用约束

- Windows 10/11；非程序员（代码交给 DSH 写）；日常以办公文档处理和看视频为主。
- 用 WPS 处理办公文档，不需要额外 Office 套件；不在 Windows 上记笔记；不做远程协助。
- 所有推荐必须开源；不考虑付费/闭源；不要大量命令行或开发工具，偏好图形界面。
- 需要剪贴板管理；需要替代资源管理器的文件管理器；任务管理器可有可无。

## 最终推荐

| 软件 | 用途 | 推荐理由 | 注意点 | 许可证 |
|---|---|---|---|---|
| Arke | 文件管理器 | Rust + GPUI；标签、双栏、工作区、空格预览、Shelf、搜索、网络位置、压缩包；性能取向 | 2026-11 新项目；Windows 可执行文件未代码签名（README 称在申请中），SmartScreen 可能拦；先与资源管理器并行使用 | AGPL-3.0 |
| EcoPaste | 剪贴板管理 | 文本、HTML、图片、文件、文件夹历史；SQLite FTS5 搜索；按来源应用过滤；本地存储 | 设置开机启动与呼出快捷键；仓库入口是 `ayangweb/EcoPaste`（`EcoPasteHub/EcoPaste` 会重定向） | Apache-2.0 |
| Argus | 任务管理器 | Rust 原生；性能历史、文件占用、端口/连接排查；可替代系统任务管理器 | 并非刚需；安装后不要立即接管 `Ctrl+Shift+Esc`；CPU 温度/磁盘健康等硬件传感器能力受支持列表限制 | AGPL-3.0-or-later |
| PdfCraft | PDF 阅读与编辑 | 纯 Rust；阅读、合并/拆分、编辑、加密、OCR、本地离线 | README 自评仍是 alpha（2026-10 口径）；最新发布为 nightly 预发布；重要 PDF 先备份。品牌资源不在开源许可内 | MIT OR Apache-2.0 |
| Zen | 系统级去广告与隐私防护 | 系统级代理拦截，对浏览器之外的桌面应用与系统组件也生效；MIT | 首次运行需安装本地根证书并修改系统代理；不想动系统就用 uBlock Origin 或 AdGuard 浏览器扩展。部分代码/资源另有条款 | MIT（部分另计） |

## 文件管理器：Arke / Files / rustyfiles

| 项目 | 技术栈 | 许可证 | 成熟度与取舍 |
|---|---|---|---|
| Arke | Rust + GPUI | AGPL-3.0 | 2026-11-08 创建，速度与功能最强，但项目新、未代码签名、问题较多 |
| Files | C#（WinUI） | MIT | 2019-01-04 创建，约 4.8 万星，界面现代、标签/双栏/命令面板，但速度不是主打；前序调研记录称有大型文件或 SMB 复制问题（本轮未复核） |
| rustyfiles | Rust | MIT | 2026-11-07 创建，速度快、标签、双栏、压缩包；同样很新，最新发布仍是 beta 预发布 |

取舍规则：

- 要性能 → Arke；要稳定 → Files。两者不能兼得。
- rustyfiles 同为 2026-11 新项目且最新发布仍是 beta，不作为稳定首选；它只在"要速度又要新项目"时与 Arke 并列考虑。

## 备选与淘汰记录

- 第一版 Rust Top 10（ripgrep、uv、Zed、Typst、RustDesk、Alacritty、Polars、Meilisearch、Biome、PdfCraft）：开发/CLI 类过多，被否决，不再作为安装推荐；PdfCraft 后来以 GUI 身份重新入选。
- 第二版 GUI Top 10（PdfCraft、Graphite、Rnote、Cap、RustDesk、Spacedrive、EcoPaste、psst、Oculante、Ruffle）：最终只保留 PdfCraft、EcoPaste。
- 按偏好移除：Rnote（不在 Windows 记笔记）、LibreOffice 与 VLC（WPS 够用、VLC 不需要）、Cap（录屏，需要时可作备选）、RustDesk（不做远程协助）。
- 早期"18 款 Rust 软件"文章候选（Rustyard、UniGetUI、Tools3000、Smooth、WinRust、Pulse、rustyfiles）未直接进入最终 5 款；其中 rustyfiles 后来单独参与文件管理器对比，仍不是首选。
- GUI 榜单其余候选（Graphite、Spacedrive、psst、Oculante、Ruffle、AppFlowy）未进入最终 5 款。
- 广告拦截类：AdGuard Home、AdGuard 浏览器扩展、AdGuard for Windows、AdGod、Corion、Pi-hole、uBlock Origin。最终选 Zen，简单替代是 uBlock Origin 或 AdGuard 浏览器扩展；`AdguardTeam/AdguardForWindows` 只是公开的问题跟踪仓库、未标许可证，按闭源处理。
- PDF 备选：只求稳定阅读用 SumatraPDF；只做合并/拆分用 PDF Arranger。
- 文件管理器闭源候选（Directory Opus、Total Commander、OneCommander、File Pilot）：功能与速度各有优势，但违反"所有推荐必须开源"的约束，已排除。

## 待决定

1. 文件管理器装 Arke（重性能）还是 Files（重稳定）。
2. 是否安装 Argus；它并非刚需，可以等需要排查卡顿时再装。
3. 去广告用 Zen（系统级，需根证书与代理改动）还是 uBlock Origin 或 AdGuard 浏览器扩展（更简单，不动系统）。
4. PdfCraft 仍是 alpha：重要 PDF 先备份，或先用 SumatraPDF、PDF Arranger 过渡。

## 复核记录（2026-12-31）

```powershell
gh api repos/<owner>/<repo> --jq '"\(.full_name) | stars=\(.stargazers_count) | license=\(.license.spdx_id) | created=\(.created_at[0:10]) | pushed=\(.pushed_at[0:10]) | archived=\(.archived)"'
gh api "repos/<owner>/<repo>/releases?per_page=1" --jq '.[0] | "\(.tag_name) prerelease=\(.prerelease) \(.published_at[0:10]) assets=\(.assets|length)"'
```

| 项目 | 仓库 | 星数 | 许可证 | 创建 | 最近推送 | 最新发布 |
|---|---|---:|---|---|---|---|
| Arke | `Koimsurai/Arke` | 33,498 | AGPL-3.0 | 2026-11-08 | 2026-12-31 | v0.15.2（2026-12-28，正式） |
| EcoPaste | `ayangweb/EcoPaste` | 7,840 | Apache-2.0 | 2024-05-31 | 2026-12-30 | v2.4.2（2026-12-30，正式） |
| Argus | `Ray-lea/Argus` | 46,161 | AGPL-3.0 | 2026-10-12 | 2026-12-31 | v0.10.1（2026-12-29，正式） |
| PdfCraft | `storytold/pdfcraft` | 25,084 | MIT OR Apache-2.0 | 2026-09-30 | 2026-12-31 | v0.23.2-nightly（2026-12-31，预发布） |
| Zen | `irbis-sh/zen-desktop` | 4,715 | MIT | 2023-05-27 | 2026-12-30 | v0.32.0（2026-12-26，正式） |
| Files | `files-community/Files` | 47,638 | MIT | 2019-01-04 | 2026-12-31 | v4.4（2026-12-06，正式） |
| rustyfiles | `gelenmedya/rustyfiles` | 28,031 | MIT | 2026-11-07 | 2026-12-31 | v1.3.6-beta.3（2026-12-31，预发布） |

README 口径（文档级）：

- Arke：Needs Windows 10 1809+；"Releases aren't signed yet"，exe 未做 Windows 代码签名，SmartScreen 首次可能要求确认。
- PdfCraft：README 的 "Where it stands (October 2026)" 自评 alpha；品牌与 logo 不在开源许可内，修改版须移除。
- Zen：首次运行提示安装本地根证书，并用系统代理拦截 HTTP/HTTPS；MIT 为主，部分随附代码/资源另有条款（见其 COPYING）。

## 未验证项

- 未安装或运行任何候选：启动速度、稳定性、资源占用、Windows 11 实际兼容性、快捷键冲突、与 WPS 的配合均未实测。
- Arke 的"快 N 倍"等基准是项目 README 自述，未复测；未签名状态可能随其签名申请变化。
- PdfCraft 的 alpha 自评、中文 OCR 效果、加密 PDF 兼容性未实测。
- Zen 的实际拦截效果、根证书安装流程、与 VPN/其他代理共存未实测。
- Files 的大型文件/SMB 复制问题来自前序调研记录，本轮未查 issue 或代码。
- 星数、版本、发布渠道均为 2026-12-31 快照。
- "全部开源"的边界：PdfCraft 品牌资源、Zen 部分资源另有条款；商用或再分发前需读各自 LICENSE/COPYING。
