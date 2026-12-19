# claude-session-sync

[简体中文](README.md) · [繁體中文](README_TW.md) · [English](README_EN.md) · 日本語 · [Русский](README_RU.md)

[![CI](https://github.com/Boulea7/claude-session-sync/actions/workflows/ci.yml/badge.svg)](https://github.com/Boulea7/claude-session-sync/actions/workflows/ci.yml) [MIT](LICENSE) © 2026 Boulea7

[Claude Code](https://claude.ai/code) でタスクごとに Codex と Gemini の `SESSION_ID` を分けて記録できます。対象ツールを呼び出す前に、`PreToolUse` フックが作業ディレクトリの `.claude/sessions.json` を作成または読み込み、JSON の構文を確認して全文を出力します。**タスクの選択、引数の指定、返された ID の保存は自動では行われません。**

## インストール

[Codex MCP](https://github.com/GuDaStudio/codexmcp) と [Gemini MCP](https://github.com/GuDaStudio/geminimcp) の少なくとも一方を設定します。macOS と Linux のインストーラーには [jq](https://stedolan.github.io/jq/)（`brew install jq` または `apt install jq`）が必要です。Windows では [Git for Windows](https://git-scm.com/downloads/win) をインストールし、Git Bash から `jq` または `python3` を実行できるようにします。

Claude Code に「https://github.com/Boulea7/claude-session-sync のフックを確認してインストールして」と依頼するか、リポジトリをクローンしてお使いの環境に合うコマンドを実行します。

```sh
git clone https://github.com/Boulea7/claude-session-sync.git
cd claude-session-sync
```

| 環境 | インストール | アンインストール |
| --- | --- | --- |
| macOS / Linux | `bash hook/install.sh` | `bash hook/uninstall.sh` |
| Windows PowerShell | `.\hook\install.ps1` | `.\hook\uninstall.ps1` |

インストーラーは既存の設定をバックアップし、`~/.claude/settings.json`（Windows では `%USERPROFILE%\.claude\settings.json`）にフックを追加します。同じ場所に `sessions.json` がなければひな形も作成します。Claude Code を再起動して作業対象のプロジェクトを開きます。

## タスクを再開できるか確認する

1. `mcp__codex__codex` または `mcp__gemini__gemini` を呼び出します。プロジェクト内に新しく作成された `.claude/sessions.json` には空の `tasks` オブジェクトが入ります。ホームディレクトリのひな形だけではフックの動作を確認できません。
2. 返された ID を `feature-auth` の該当欄に記入するか、別途導入した [session-sync](skill/README.md) スキルに保存を依頼します。下の例の値を実際の ID に置き換えます。使用したサービスの項目だけを記入し、他のタスクは残してください。
3. 次回は Claude Code に、同じタスクとサービスの ID を読み取って `SESSION_ID` に指定するよう依頼します。呼び出しの引数を確認し、前回の作業について追加で質問します。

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
> フックはすべてのタスクを出力します。パスワード、トークン、Cookie は保存せず、プロジェクトの `.gitignore` に `.claude/sessions.json` を追加してください。

## 対象ツールの変更とトラブル対処

ファイルが作成されない場合は、実際のツール名と [hook/settings.snippet.json](hook/settings.snippet.json) の `matcher` を照合します。対象を追加するには式の末尾に `|mcp__other__tool` などを加えて再インストールします。`.claude` と `sessions.json` にシンボリックリンクは使えません。JSON エラーが出たら構文を確認してください。

**アンインストール** · 上のコマンドを実行する前に、同じ `matcher` を使う他のフックがないか確認してください。一致するグループ全体が削除されます。プロジェクトのセッションファイルは残ります。設定のバックアップはホームディレクトリ内の `.claude/backups/` にあります。

## 関連資料

[使い方](docs/USAGE.md) · [JSON](docs/sessions-example.json) · [トラブルシューティング](docs/TROUBLESHOOTING.md) · [開発への参加](CONTRIBUTING.md)
