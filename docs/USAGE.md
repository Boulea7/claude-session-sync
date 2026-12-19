# Usage Guide / 使用指南

## Overview / 概述

claude-session-sync helps maintain SESSION_ID continuity across multi-model collaboration sessions with Codex and Gemini MCPs.

claude-session-sync 帮助在 Codex 和 Gemini MCP 的多模型协作会话中保持 SESSION_ID 的连续性。

---

## Hook Version Workflow / Hook 版本工作流程

### How It Works / 工作原理

1. **Before each matching MCP call** / 每次调用匹配的 MCP 工具前
   - The PreToolUse hook triggers
   - It auto-creates `.claude/sessions.json` if missing
   - It validates JSON syntax and prints the file to stdout

2. **After MCP returns** / MCP 返回后
   - Save the returned SESSION_ID manually or with the skill
   - This ensures the next call has the correct context

### Zero Configuration / 零配置

**No manual project setup required!** The hook automatically:
- Creates `.claude/` directory
- Initializes `sessions.json` with template structure
- All on first Codex/Gemini call in any project

**无需手动项目设置！** Hook 自动：
- 创建 `.claude/` 目录
- 用模板结构初始化 `sessions.json`
- 在任何项目的首次 Codex/Gemini 调用时完成

### Session File Structure / 会话文件结构

```json
{
  "_schema_version": "1.0",
  "tasks": {
    "feature-auth": {
      "description": "Implementing authentication system",
      "codex_session_id": "abc-123-def-456",
      "gemini_session_id": "xyz-789-uvw-012",
      "created_at": "2026-03-12T10:00:00Z",
      "updated_at": "2026-03-12T14:30:00Z"
    },
    "bugfix-login": {
      "description": "Fixing login redirect bug",
      "codex_session_id": "bug-fix-session-001",
      "updated_at": "2026-03-12T15:00:00Z"
    }
  }
}
```

> **Optional fields:** `description`, `created_at`, and `updated_at` are optional. Only `codex_session_id` and/or `gemini_session_id` are required for session continuity. The minimum valid entry is just `{ "codex_session_id": "<id>" }`.
>
> **可选字段：** `description`、`created_at`、`updated_at` 均为可选字段。仅 `codex_session_id` 和/或 `gemini_session_id` 是会话连续性所必需的。

---

## Best Practices / 最佳实践

### 1. One Task, One Session Entry / 一个任务一个会话条目

Keep related work in the same session entry:

```json
{
  "tasks": {
    "refactor-api": {
      "codex_session_id": "session-for-api-refactor"
    }
  }
}
```

### 2. Clean Up Completed Tasks / 清理已完成的任务

Remove old entries when tasks are done:

```bash
# Edit .claude/sessions.json
# Remove completed task entries
```

### 3. Don't Commit sessions.json / 不要提交 sessions.json

Add to your `.gitignore`:

```
.claude/sessions.json
```

Session IDs are ephemeral and project-specific.

---

## Troubleshooting / 故障排除

See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) for common issues.

---

## Examples / 示例

### Starting a New Task / 开始新任务

1. Create a task entry in sessions.json:
   ```json
   {
     "tasks": {
       "my-new-feature": {
         "description": "Building new feature X"
       }
     }
   }
   ```

2. Call Codex or Gemini. The hook prints the project file before the call.

3. After the call, update with the returned SESSION_ID

### Resuming Work / 恢复工作

1. Check sessions.json for your task's SESSION_ID
2. Choose the field for the service you are calling. The hook does not modify tool arguments.
3. Pass the SESSION_ID to your next MCP call to resume the prior conversation

---

## Integration with CLAUDE.md / 与 CLAUDE.md 集成

Add these instructions to your project's CLAUDE.md:

```markdown
## Session Management

- Always check .claude/sessions.json before MCP calls
- Save SESSION_ID after each Codex/Gemini call
- Use the same SESSION_ID for related follow-up calls
```
