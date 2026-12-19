# claude-session-sync

[简体中文](README.md) · [繁體中文](README_TW.md) · [English](README_EN.md) · [日本語](README_JA.md) · Русский

[![CI](https://github.com/Boulea7/claude-session-sync/actions/workflows/ci.yml/badge.svg)](https://github.com/Boulea7/claude-session-sync/actions/workflows/ci.yml) [MIT](LICENSE) © 2026 Boulea7

В [Claude Code](https://claude.ai/code) можно хранить идентификаторы сеансов Codex и Gemini отдельно для каждой задачи. Перед вызовом подходящего инструмента хук `PreToolUse` создаёт или читает файл `.claude/sessions.json` в рабочем каталоге, проверяет синтаксис JSON и выводит файл целиком. **Выбор задачи, передачу ID и сохранение нового ID нужно выполнить отдельно.**

## Установка

Настройте [Codex MCP](https://github.com/GuDaStudio/codexmcp), [Gemini MCP](https://github.com/GuDaStudio/geminimcp) или оба сервиса. Для установки в macOS и Linux нужен [jq](https://stedolan.github.io/jq/) (`brew install jq` или `apt install jq`). В Windows установите [Git for Windows](https://git-scm.com/downloads/win) и убедитесь, что в Git Bash доступна команда `jq` или `python3`.

Попросите Claude Code проверить и установить хук из https://github.com/Boulea7/claude-session-sync или клонируйте репозиторий и выполните команду установки для своей системы.

```sh
git clone https://github.com/Boulea7/claude-session-sync.git
cd claude-session-sync
```

| Платформа | Установка | Удаление |
| --- | --- | --- |
| macOS / Linux | `bash hook/install.sh` | `bash hook/uninstall.sh` |
| Windows PowerShell | `.\hook\install.ps1` | `.\hook\uninstall.ps1` |

Установщик создаёт резервную копию существующих настроек, добавляет хук в `~/.claude/settings.json` (в Windows — `%USERPROFILE%\.claude\settings.json`) и создаёт рядом шаблон `sessions.json`, если файла ещё нет. Перезапустите Claude Code и откройте свой проект.

## Как проверить возобновление сеанса

1. Вызовите `mcp__codex__codex` или `mcp__gemini__gemini`. В новом файле `.claude/sessions.json` внутри проекта должен появиться пустой объект `tasks`. Наличие шаблона в домашнем каталоге ещё не подтверждает запуск хука.
2. Запишите полученный ID в нужное поле задачи `feature-auth` вручную или поручите это дополнительно установленному навыку [session-sync](skill/README.md). Замените условные значения в примере реальными ID только для используемых сервисов. Сохраните остальные задачи.
3. В следующий раз попросите Claude Code прочитать ID нужного сервиса для этой задачи и передать его в параметре `SESSION_ID`. Проверьте аргументы вызова и задайте уточняющий вопрос о предыдущей работе.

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
> Хук выводит все задачи. Не храните в файле пароли, токены и cookie. Добавьте `.claude/sessions.json` в `.gitignore` проекта.

## Настройка и диагностика

Если файл не появился, сравните имя инструмента с полем `matcher` в [hook/settings.snippet.json](hook/settings.snippet.json). Чтобы добавить инструмент, допишите в конце выражения, например, `|mcp__other__tool` и повторите установку. Хук отклоняет символические ссылки для `.claude` и `sessions.json`. При ошибке проверки JSON проверьте синтаксис файла.

**Удаление** · Прежде чем выполнить команду из таблицы, проверьте, нет ли других хуков с тем же значением `matcher`. Скрипт удаляет совпадающие группы целиком. Файлы сеансов в проектах сохраняются. Резервные копии настроек находятся в `.claude/backups/` в домашнем каталоге.

## Дополнительные материалы

[Руководство](docs/USAGE.md) · [JSON](docs/sessions-example.json) · [Решение проблем](docs/TROUBLESHOOTING.md) · [Участие в разработке](CONTRIBUTING.md)
