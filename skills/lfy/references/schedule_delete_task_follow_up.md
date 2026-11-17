# delete_task_follow_up（删除任务跟进记录/评论）

对应 MCP / JSON-RPC：`schedule/delete_task_follow_up`。

## 命令

```bash
lfy-cli schedule delete_task_follow_up '{"note_id":245300000000001}'
```

## 参数

| 字段 | 类型 | 说明 | ID 来源 |
|------|------|------|---------|
| `note_id` | integer | 必填；要删除的跟进记录 ID | `add_task_follow_up` 返回的 `note_id`；CLI 暂不支持查询跟进列表，其他 `note_id` 需用户从 Web 任务详情页获取 |

## 行为说明

- **仅跟进记录创建者本人可删**，删别人的报 `您暂无权限删除该跟进记录（仅创建者可删）`
- 删除是**软删除**，同时清理关联关系；如有子级回复一并级联删除
- **跟进记录不支持修改**：用户想改跟进内容时，走「删除 + 重新添加」两步（删除拿不到正文回填，重建时内容需用户提供或从上文创建记录取）
- 删除后自动触发刷新同步（备注维度），不改动任务本身的更新时间
- **不可恢复**：删除前应与用户确认（展示跟进内容/`note_id`），用户明确同意后再执行

## 成功响应示例

```json
{
  "code": 200,
  "data": {
    "note_id": 245300000000001,
    "deleted_time": "2026-11-16 22:15:00"
  }
}
```

## 常见错误（CLI 为 `Error: ...`）

- `note_id` 缺失或非法：`missing note_id` / `invalid note_id`
- 记录不存在/已删除/跨企业：`跟进记录不存在或不属于当前企业`
- 非创建者：`您暂无权限删除该跟进记录（仅创建者可删）`

## Agent 工作流

| 用户表达 | Agent 行为 |
|----------|------------|
| "删掉刚才加的那条跟进" | 用上文 `add_task_follow_up` 返回的 `note_id`，与用户确认后调 `delete_task_follow_up` |
| "删除某条评论"但无 `note_id` 且不在本次会话中 | 说明 CLI 暂不支持查询跟进列表，引导用户在 Web 任务详情页查看后提供 `note_id` |
| 删除成功 | 展示 `note_id`、`deleted_time` |
| 无权限 / 不存在 | 原样转述 `error_message` |
