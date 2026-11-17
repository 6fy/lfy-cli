# update_task（修改日程/任务）

对应 MCP / JSON-RPC：`schedule/update_task`。

## 命令

```bash
lfy-cli schedule update_task '{"task_id":123,"task_name":"新名称"}'
lfy-cli schedule update_task '{"task_id":123,"status_value":30}'
lfy-cli schedule update_task '{"task_id":123,"task_name":"新名称","status_value":20}'
lfy-cli schedule update_task '{"task_id":123,"start_time":"2026-11-26 17:00","end_time":"2026-11-26 17:30"}'
lfy-cli schedule update_task '{"task_id":123,"end_time":"2026-11-26"}'
```

## 参数

| 字段 | 类型 | 说明 |
|------|------|------|
| `task_id` | integer | 必填；任务 ID；来自 `create_task` 返回或 `get_recent_tasks` / `get_current_week` / `get_tasks_anytime` 的 `task_id` |
| `task_name` | string | 选填；新名称，trim 后 1～30 字符（Unicode） |
| `status_value` | integer | 选填；状态逻辑值：**10=待办，20=进行中，30=已完成（终态）**；服务端自动解析为本企业状态选项，**无需查 status_id**；状态显示名以企业配置为准 |
| `start_time` | string | 选填；开始时间，**格式与 create_task 完全一致**：`YYYY-MM-DD` 或 `YYYY-MM-DD HH:mm`（到分钟，**不支持秒**） |
| `end_time` | string | 选填（改时间时必填）；截止时间，格式同上 |

`task_name` / `status_value` / `start_time`+`end_time` 三组**至少提供一组**。

## 时间修改规则（与 create_task 严格一致）

- **两端粒度必须一致**：同带 `HH:mm` 或同为纯日期，不能一端带一端不带
- **带 `HH:mm` 时**：`start_time` **必填**（不能省略、不能只给日期），且 `end_time` 须比 `start_time` **至少晚 15 分钟**（不能相同）
- **纯日期时**：可省略 `start_time`（省略时等于 `end_time`），允许同一天
- **只改时间不带 `end_time`**：报 `修改时间必须同时提供 end_time（与 create_task 规则一致）`
- 时间按北京时区解释与落库

## 行为说明

- 改时间会**整体覆盖**起止时间（不是增量调整）；带时分/纯日期的形态由本次传入决定，与原任务形态无关
- 改负责人、描述等暂不支持，引导 Web 详情页 `https://app.6fenyi.com/tasks/{task_id}`
- **仅任务负责人（协作人）或创建者可改**，其他人改报 `您暂无权限修改该任务`
- 修改后自动触发刷新同步，无需额外操作
- 已删除（`isactive=false`）的任务报 `任务不存在或不属于当前企业`

## 成功响应示例

```json
{
  "code": 200,
  "data": {
    "task_id": 123,
    "updated_time": "2026-11-16 23:10:00"
  }
}
```

## 常见错误（CLI 为 `Error: ...`）

- `task_id` 缺失或非法：`missing task_id` / `invalid task_id`
- 三组参数都没传：`task_name、status_value、start_time/end_time 至少提供一个`
- 只传 `start_time` 没传 `end_time`：`修改时间必须同时提供 end_time（与 create_task 规则一致）`
- 时间格式非法（含秒、粒度不一致等）：`参数错误` 或 `start_time 与 end_time 时间格式必须一致（同为 YYYY-MM-DD 或同为 YYYY-MM-DD HH:mm）`
- 带时分但间隔不足：`结束时间需比开始时间至少晚15分钟`
- 名称超 30 字符或为空：`参数错误`
- 非法状态值：`不支持的状态值（可选：10=待办，20=进行中，30=已完成）`
- 企业未配置对应状态选项：`本企业未配置该状态选项，无法修改`
- 任务不存在/已删除/跨企业：`任务不存在或不属于当前企业`
- 非负责人非创建者：`您暂无权限修改该任务`
- 内部错误：`修改失败，请稍后重试`

## Agent 工作流

| 用户表达 | Agent 行为 |
|----------|------------|
| "把任务 123 改名为 XX" | 调 `update_task` 只传 `task_name` |
| "任务做完了 / 标记完成" | 调 `update_task` 传 `status_value:30` |
| "任务开始做了 / 进行中" | 调 `update_task` 传 `status_value:20` |
| "改到 11-26 17:00" / 改时间到某日某时 | 带 `HH:mm`：**起止都要传**；用户没给时长时先确认或按默认 30 分钟，禁止起止填同一时刻 |
| "推迟到 12-1" / 改到某天（无时分） | 纯日期：只传 `end_time:"2026-12-01"` 即可（start 自动等于 end） |
| 既要改名又要改状态 | 多参数一次传齐 |
| 只有任务名称没有 ID | 先用 `schedule get_recent_tasks` / `get_tasks_anytime` 按名称找到 `task_id` 再改 |
| 修改成功 | 展示 `task_id`、`updated_time` |
| 无权限 / 不存在 | 原样转述 `error_message` |
