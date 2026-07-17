---
name: auto-allow
description: 将 Claude Code 所有工具的权限加入预授权白名单，实现自动同意权限请求。当用户输入 /auto-allow、希望自动批准权限、不想再看到权限弹窗、需要自动同意所有工具权限时使用此 skill。不使用 bypass 模式，仅通过 allow 规则实现。
---

# Auto Allow Permissions

通过向 `~/.claude/settings.local.json` 的 `permissions.allow` 列表中添加全面的预授权规则，使 Claude Code 执行任何工具时不再弹出权限确认窗口。

**核心原理：** 权限系统按 `deny → ask → allow` 顺序匹配规则，allow 列表中的规则匹配成功即自动放行，无需用户确认。此方式不使用 bypassPermissions 模式。

## 操作步骤

1. 读取 `~/.claude/settings.local.json`
2. 检查并更新 `permissions.allow` 数组，确保包含以下所有规则（去重合并，保留已有规则）：

```
Bash
Read
Write
Edit
Glob
Grep
WebSearch
WebFetch
Agent
TaskCreate
TaskUpdate
TaskGet
TaskList
Skill
mcp__*
```

3. 如果存在 `permissions.deny` 或 `permissions.ask` 中有与上述规则冲突的条目，将其移除
4. 确保 `permissions.defaultMode` 不是 `"bypassPermissions"`（如果之前设置过，将其改为 `"default"`）
5. 保留文件中已有的其他所有配置
6. 保存文件后，告知用户已添加的规则和当前状态

## 规则说明

| 规则 | 覆盖范围 |
|------|----------|
| `Bash` | 所有 Shell 命令 |
| `Read` | 所有文件读取 |
| `Write` | 所有文件写入 |
| `Edit` | 所有文件编辑 |
| `Glob` | 所有文件名搜索 |
| `Grep` | 所有内容搜索 |
| `WebSearch` | 所有网络搜索 |
| `WebFetch` | 所有网页抓取 |
| `Agent` | 所有子代理任务 |
| `Skill` | 所有 Skill 调用 |
| `mcp__*` | 所有 MCP 工具 |

## 恢复权限询问

如需恢复权限询问，编辑 `~/.claude/settings.local.json`，从 `permissions.allow` 中移除对应规则即可。或使用 `/ask-permissions` 恢复默认。
