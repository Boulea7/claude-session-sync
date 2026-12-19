# 参与贡献 · Contributing

从 [钩子配置](hook/settings.snippet.json) 开始。两个平台共用这份配置，无需编译。改动前请区分安装和卸载的匹配方式。

Both platforms read the same [hook definition](hook/settings.snippet.json). There is no build step. Check which operation your change affects.

| Entry | What to verify |
| --- | --- |
| [Bash installer](hook/install.sh) · [PowerShell installer](hook/install.ps1) | Reinstall after a matcher change. Identical handlers should be deduplicated across groups while neighboring handlers and unrelated settings survive. |
| [Bash uninstall](hook/uninstall.sh) · [PowerShell uninstall](hook/uninstall.ps1) | Both scripts remove entire groups by matcher. Check shared matchers and project file preservation separately. |
| [Skill](skill/session-sync.md) · [Sample data](docs/sessions-example.json) | Keep per-task field names consistent. The hook prints state and the user or skill saves IDs. |

## 本地验证 · Local checks

从仓库根目录运行。测试会在临时用户目录中执行真实安装脚本。请勿用日常配置测试卸载。

Run from the repository root with Python 3, Bash, jq and ShellCheck. The [installer tests](tests/test_install.py) run real installers against temporary home directories and a private copy of the snippet.

```bash
jq empty hook/settings.snippet.json docs/sessions-example.json
shellcheck hook/install.sh hook/uninstall.sh
python3 tests/test_install.py -v
```

For the Windows branch of [CI](.github/workflows/ci.yml), run in PowerShell with Git Bash and pwsh installed.

```powershell
$env:SESSION_SYNC_TEST_POWERSHELL = "pwsh"
$env:PYTHONUTF8 = "1"
python tests/test_install.py -v
```

The installer suite does not cover uninstall or a live MCP call. Use a disposable profile and project for those checks. For hook changes, verify initial creation, a second read with a synthetic task, malformed JSON and symlink rejection.

## 提交说明 · [Pull requests](http://makeapullrequest.com)

请注明复现步骤、预期结果、已测平台和未测项。只用虚构数据，勿附真实设置或会话文件。

Describe the reproduction steps, expected result, platforms checked and remaining gaps. Add regression cases for changed merge behavior. Use synthetic data and keep real settings and session IDs private. Update the five README files together when usage changes.

[MIT](LICENSE) © 2026 Boulea7
