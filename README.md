# claude-session-sync

简体中文 · [繁體中文](README_TW.md) · [English](README_EN.md) · [日本語](README_JA.md) · [Русский](README_RU.md)

[![CI](https://github.com/Boulea7/claude-session-sync/actions/workflows/ci.yml/badge.svg)](https://github.com/Boulea7/claude-session-sync/actions/workflows/ci.yml) [MIT](LICENSE) © 2026 Boulea7

在 [Claude Code](https://claude.ai/code) 里按任务分别记录 Codex 和 Gemini 的 `SESSION_ID`。每次调用匹配的工具前，`PreToolUse` 钩子会创建或读取当前目录下的 `.claude/sessions.json`，检查 JSON 语法并输出全文。**钩子不会替你选择任务、填写调用参数或保存返回值。**

## 安装

先配置 [Codex MCP](https://github.com/GuDaStudio/codexmcp) 或 [Gemini MCP](https://github.com/GuDaStudio/geminimcp)，二者可同时使用。macOS 和 Linux 的安装脚本需要 [jq](https://stedolan.github.io/jq/)（`brew install jq` 或 `apt install jq`）。Windows 需要 [Git for Windows](https://git-scm.com/downloads/win)，并确保 Git Bash 能找到 `jq` 或 `python3`。

可以直接告诉 Claude Code「请检查并安装 https://github.com/Boulea7/claude-session-sync 中的钩子」，也可手动克隆后按平台运行安装命令。

```sh
git clone https://github.com/Boulea7/claude-session-sync.git
cd claude-session-sync
```

| 平台 | 安装 | 卸载 |
| --- | --- | --- |
| macOS / Linux | `bash hook/install.sh` | `bash hook/uninstall.sh` |
| Windows PowerShell | `.\hook\install.ps1` | `.\hook\uninstall.ps1` |

安装脚本会备份已有的用户设置，合并到 `~/.claude/settings.json`（Windows 为 `%USERPROFILE%\.claude\settings.json`），并在同目录补建缺失的 `sessions.json` 模板。重启 Claude Code 后，到实际项目里验证。

## 用一个任务验证会话续接

1. 在项目中调用 `mcp__codex__codex` 或 `mcp__gemini__gemini`。检查项目的 `.claude/sessions.json`，新文件应有空的 `tasks` 对象。用户目录中的模板不能证明钩子已触发。
2. 把返回的 ID 手动记到 `feature-auth` 对应的字段，或安装 [session-sync](skill/README.md) 后请它保存。下例用的是占位值，只填实际用到的服务，保留其他任务。
3. 下次明确要求 Claude Code 读取该任务对应服务的 ID 并作为 `SESSION_ID` 传入。核对调用参数，再让它接着处理上次的问题。

```json
{
  "_schema_version": "1.0",
  "tasks": {
    "feature-auth": {
      "codex_session_id": "example-codex",
      "gemini_session_id": "example-gemini"
    }
  }
}
```

> [!WARNING]
> 钩子会输出所有任务。不要写入密码、令牌或 Cookie。将 `.claude/sessions.json` 加入项目的 `.gitignore`。

## 调整触发范围与排错

文件未生成时，先对照 [hook/settings.snippet.json](hook/settings.snippet.json) 中的 `matcher` 检查实际工具名。若需增加工具，可在表达式末尾加 `|mcp__other__tool` 后重新安装。钩子拒绝符号链接形式的 `.claude` 和 `sessions.json`。若提示 JSON 无效，请检查文件语法。

**卸载** · 运行上表命令前，检查是否有其他钩子共用相同的 `matcher`。卸载脚本会移除匹配的整组钩子，保留项目会话文件。设置备份在用户目录的 `.claude/backups/`。

## 延伸阅读

[使用指南](docs/USAGE.md) · [JSON](docs/sessions-example.json) · [故障排查](docs/TROUBLESHOOTING.md) · [参与贡献](CONTRIBUTING.md)
