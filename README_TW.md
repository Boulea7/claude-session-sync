# claude-session-sync

[简体中文](README.md) · 繁體中文 · [English](README_EN.md) · [日本語](README_JA.md) · [Русский](README_RU.md)

[![CI](https://github.com/Boulea7/claude-session-sync/actions/workflows/ci.yml/badge.svg)](https://github.com/Boulea7/claude-session-sync/actions/workflows/ci.yml) [MIT](LICENSE) © 2026 Boulea7

在 [Claude Code](https://claude.ai/code) 中，依任務分別記錄 Codex 和 Gemini 的 `SESSION_ID`。每次呼叫符合條件的工具前，`PreToolUse` 掛鉤會建立或讀取目前目錄下的 `.claude/sessions.json`，檢查 JSON 語法並輸出完整內容。**掛鉤不會替你選擇任務、填入參數或儲存回傳的 ID。**

## 安裝

先設定 [Codex MCP](https://github.com/GuDaStudio/codexmcp) 或 [Gemini MCP](https://github.com/GuDaStudio/geminimcp)，也可以兩者都用。macOS 和 Linux 的安裝指令碼需要 [jq](https://stedolan.github.io/jq/)（`brew install jq` 或 `apt install jq`）。Windows 需要 [Git for Windows](https://git-scm.com/downloads/win)，並請確認 Git Bash 能找到 `jq` 或 `python3`。

可以直接告訴 Claude Code「請檢查並安裝 https://github.com/Boulea7/claude-session-sync 裡的掛鉤」，也可以自行下載原始碼，再依平台執行安裝指令。

```sh
git clone https://github.com/Boulea7/claude-session-sync.git
cd claude-session-sync
```

| 平台 | 安裝 | 解除安裝 |
| --- | --- | --- |
| macOS / Linux | `bash hook/install.sh` | `bash hook/uninstall.sh` |
| Windows PowerShell | `.\hook\install.ps1` | `.\hook\uninstall.ps1` |

安裝時會備份現有的使用者設定，將掛鉤合併到 `~/.claude/settings.json`（Windows 為 `%USERPROFILE%\.claude\settings.json`）。若同一目錄下沒有 `sessions.json`，也會建立範本。重新啟動 Claude Code，再到實際的專案中驗證。

## 用一項任務測試能否接續對話

1. 在專案中呼叫 `mcp__codex__codex` 或 `mcp__gemini__gemini`。確認專案的 `.claude/sessions.json` 已建立，新檔案的 `tasks` 應為空物件。光看使用者目錄的範本無法確認掛鉤是否執行。
2. 將回傳的 ID 手動填入 `feature-auth` 的對應欄位，或安裝 [session-sync](skill/README.md) 後請它儲存。下例為示意值，只需填寫用到的服務，請保留其他任務。
3. 下次請 Claude Code 讀取該任務中對應服務的 ID，以 `SESSION_ID` 參數傳入。核對呼叫參數，再請它繼續處理上次的問題。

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
> 掛鉤會輸出所有任務。請勿存放密碼、權杖或 Cookie。將 `.claude/sessions.json` 加入專案的 `.gitignore`。

## 調整觸發條件與疑難排解

若未建立檔案，請先比對實際工具名稱與 [hook/settings.snippet.json](hook/settings.snippet.json) 的 `matcher`。若要新增工具，可在運算式末尾加上 `|mcp__other__tool` 再重新安裝。`.claude` 和 `sessions.json` 都不能是符號連結。若出現 JSON 格式錯誤，請檢查檔案語法。

**解除安裝** · 執行上表指令前，請檢查其他掛鉤是否共用相同的 `matcher`。解除安裝時會移除符合條件的整組掛鉤，專案的對話紀錄檔會保留。設定備份位於使用者目錄的 `.claude/backups/`。

## 延伸閱讀

[使用指南](docs/USAGE.md) · [JSON](docs/sessions-example.json) · [疑難排解](docs/TROUBLESHOOTING.md) · [參與貢獻](CONTRIBUTING.md)
