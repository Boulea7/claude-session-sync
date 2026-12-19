# claude-session-sync

[简体中文](README.md) · [繁體中文](README_TW.md) · English · [日本語](README_JA.md) · [Русский](README_RU.md)

[![CI](https://github.com/Boulea7/claude-session-sync/actions/workflows/ci.yml/badge.svg)](https://github.com/Boulea7/claude-session-sync/actions/workflows/ci.yml) [MIT](LICENSE) © 2026 Boulea7

Keep separate Codex and Gemini session IDs for each task in [Claude Code](https://claude.ai/code). Before a matching tool call, a `PreToolUse` hook creates or reads `.claude/sessions.json` in the working directory, checks JSON syntax and prints the entire file. **You still need to select a task, pass its ID and save any new ID.**

## Install

Configure [Codex MCP](https://github.com/GuDaStudio/codexmcp), [Gemini MCP](https://github.com/GuDaStudio/geminimcp) or both. The macOS and Linux installer requires [jq](https://stedolan.github.io/jq/) (`brew install jq` or `apt install jq`). On Windows, install [Git for Windows](https://git-scm.com/downloads/win) and make sure Git Bash can find `jq` or `python3`.

Ask Claude Code to “Review and install the hook from https://github.com/Boulea7/claude-session-sync” or clone the repository and run the install command for your platform.

```sh
git clone https://github.com/Boulea7/claude-session-sync.git
cd claude-session-sync
```

| Platform | Install | Uninstall |
| --- | --- | --- |
| macOS / Linux | `bash hook/install.sh` | `bash hook/uninstall.sh` |
| Windows PowerShell | `.\hook\install.ps1` | `.\hook\uninstall.ps1` |

The installer backs up existing settings, merges the hook into `~/.claude/settings.json` (`%USERPROFILE%\.claude\settings.json` on Windows) and creates a `sessions.json` template alongside it if missing. Restart Claude Code and switch to your project.

## Verify that you can resume a task

1. Call `mcp__codex__codex` or `mcp__gemini__gemini`. Check your **project's** `.claude/sessions.json` for an empty `tasks` object on first creation. The template in your home directory alone doesn't confirm the hook ran.
2. Save the returned ID under `feature-auth` by hand or ask the optional [session-sync](skill/README.md) skill to save it. Replace the sample values below, keeping other tasks intact. Include only the services you use.
3. Next time, ask Claude Code to read the ID for that task and service and pass it as `SESSION_ID`. Check the tool arguments and ask a follow-up about the previous work.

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
> The hook prints every task. Keep passwords, tokens and cookies out of the file. Add `.claude/sessions.json` to your project's `.gitignore`.

## Adjust the matcher and troubleshoot

If the file is missing, compare the actual tool name with `matcher` in [hook/settings.snippet.json](hook/settings.snippet.json). To add a tool, append a pattern such as `|mcp__other__tool` and reinstall. The hook rejects symlinks at `.claude` and `sessions.json`. Check the file's syntax if JSON validation fails.

**Uninstall** · Before running the command above, check whether other hooks share the same `matcher`. The uninstaller removes whole matching groups and leaves project session files intact. Settings backups are in `.claude/backups/` under your home directory.

## Further reading

[Usage](docs/USAGE.md) · [JSON](docs/sessions-example.json) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Contributing](CONTRIBUTING.md)
