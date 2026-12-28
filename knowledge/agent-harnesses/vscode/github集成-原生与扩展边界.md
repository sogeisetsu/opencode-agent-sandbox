# VS Code 里的 GitHub：原生只有登录和 Git 操作

> 来源：本机 VS Code 1.143 实测记录；未逐条标注证据等级，标 **推测** 的条目为未复核推断。

## 能力边界

原生只有 **登录 + 基本 Git 操作**。PR / Issue 相关功能要靠扩展，**GitHub Repositories**（远程浏览仓库）也是扩展。

## 内置 github 扩展的三条命令及其入口

- `Publish to GitHub` —— 命令面板可见
- `Open on GitHub` / `Copy vscode.dev Link` —— 命令面板入口被 `when: "false"` 关掉，只能从各自的菜单入口触达

`Create PR` 在它的 `package.json` 里是 `when=false`，**不会出现在命令面板**——不是坏了，是被关掉了。

精确位置（已查证内置 `extensions/github/package.json`）：`contributes.menus.commandPalette` 里，`github.publish` 的 `when` 是 `git-base.gitEnabled && workspaceFolderCount != 0 && remoteName != 'codespaces'`，其余八条（`github.createPullRequest`、`github.openPullRequest`、`github.graph.openOnGitHub`、三个 `copyVscodeDevLink*`、`github.openOnVscodeDev`、`github.timeline.openOnGitHub`）全是 `when: "false"`。所以命令面板里只剩 Publish to GitHub 一条。

## gh 的登录和 VS Code 的内置认证是两套

`gh auth` 和 VS Code 的 GitHub 认证各存各的，互不相认。想让 `git` 复用 `gh` 的凭据：

```powershell
git config --global credential.helper "!gh auth git-credential"
```

改的是全局 Git 配置；反悔就 `git config --global --unset credential.helper`（有多个 helper 时按值精确删）。
