# delete_task（删除日程/任务）

对应 MCP / JSON-RPC：`schedule/delete_task`。

## 命令

```bash
lfy-cli schedule delete_task '{"task_id":123}'
```

## 参数

| 字段 | 类型 | 说明 | ID 来源 |
|------|------|------|---------|
| `task_id` | integer | 必填；要删除的任务 ID | `create_task` 返回的 `task_id`；或 `schedule get_recent_tasks` / `get_current_week` / `get_tasks_anytime` 返回的 `task_id` |

## 行为说明

- **仅任务负责人（协作人）或创建者可删**，其他人删除报 `您暂无权限删除该任务`
- 删除是**软删除**（任务置为不可用），同时清理任务关联（客户/商机/阶段/行动关联一并移除）——与 Web 端删除行为一致
- 删除后自动触发刷新同步，无需额外操作
- **不可恢复**：删除前应与用户确认（展示任务名/日期/`task_id`），用户明确同意后再执行

## 成功响应示例

```json
{
  "code": 200,
  "data": {
    "task_id": 123,
    "deleted_time": "2026-11-16 21:30:00"
  }
}
```

## 常见错误（CLI 为 `Error: ...`）

- `task_id` 缺失或非法：`missing task_id` / `invalid task_id`
- 任务不存在/已删除/跨企业：`任务不存在或不属于当前企业`
- 非负责人非创建者：`您暂无权限删除该任务`
- 内部错误：`删除失败，请稍后重试`

## Agent 工作流

| 用户表达 | Agent 行为 |
|----------|------------|
| "删掉任务 123" / "把刚才建的任务删了" | 先按 `task_id` 查到任务信息（如来自上文创建结果），与用户确认后调 `delete_task` |
| "帮我删除XX任务"（只有名称） | 先用 `schedule get_recent_tasks` / `get_tasks_anytime` 按名称找到 `task_id`，确认后再删 |
| 删除成功 | 展示 `task_id`、`deleted_time`，告知任务及其关联已移除 |
| 无权限 / 不存在 | 原样转述 `error_message` |
