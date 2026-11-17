# add_task_follow_up（任务加跟进记录/评论）

对应 MCP / JSON-RPC：`schedule/add_task_follow_up`。

## 命令

```bash
lfy-cli schedule add_task_follow_up '{"task_id":123,"content":"已电话沟通，客户下周回复"}'
```

## 参数

| 字段 | 类型 | 说明 | ID 来源 |
|------|------|------|---------|
| `task_id` | integer | 必填；要加跟进的任务 ID | `create_task` 返回的 `task_id`；或 `schedule get_recent_tasks` / `get_current_week` / `get_tasks_anytime` 返回的 `task_id` |
| `content` | string | 必填；跟进内容，纯文本，非空且 ≤ 10000 字符 | — |

## 行为说明

- 任务必须存在且属于当前企业，否则报 `任务不存在或不属于当前企业`
- 跟进内容写入 MongoDB 并关联任务（与 Web 端任务详情的评论一致，`note_type=1` 普通备注）
- 添加后自动触发刷新同步，无需额外操作
- **跟进记录不支持修改**：内容写错时，先 `delete_task_follow_up` 删除原记录，再 `add_task_follow_up` 重新添加（没有 update 接口，Web 端编辑能力 CLI 不提供）
- 成功返回 `note_id`，**删除该跟进时要用它**（见 [schedule_delete_task_follow_up.md](schedule_delete_task_follow_up.md)）
- 任务下已有哪些跟进记录：目前 CLI 暂不支持查询跟进列表，可引导用户在 Web 任务详情页查看

## 成功响应示例

```json
{
  "code": 200,
  "data": {
    "task_id": 123,
    "note_id": 245300000000001,
    "create_time": "2026-11-16 22:10:00"
  }
}
```

## 常见错误（CLI 为 `Error: ...`）

- `task_id` 缺失或非法：`missing task_id` / `invalid task_id`
- `content` 缺失或为空：`missing content` / `content 不能为空`
- 内容超 10000 字符：`参数错误`
- 任务不存在/已删除/跨企业：`任务不存在或不属于当前企业`
- 内部错误：`跟进记录保存失败，请稍后重试`

## Agent 工作流

| 用户表达 | Agent 行为 |
|----------|------------|
| "给任务 123 加个跟进：已联系客户" | 确认内容后调 `add_task_follow_up`，成功后展示 `create_time` 并告知已记录 |
| "在刚才建的任务里记一笔：xxx" | 用上文创建任务返回的 `task_id` 直接调用 |
| 内容为空 / 只说"加个跟进"没说内容 | 先追问跟进内容，不要传空字符串试探 |
| "改一下刚才那条跟进" / 修改跟进内容 | **没有修改接口**：先 `delete_task_follow_up` 删掉原记录，与用户确认后用 `add_task_follow_up` 重建新内容 |
| 添加成功 | 提示 `note_id` 已保留（后续删除跟进要用） |
| 任务不存在 | 原样转述 `error_message` |
