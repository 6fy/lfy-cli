# 日程任务技能

> `lfy-cli` 是LFY提供的命令行程序，所有操作通过执行 `lfy-cli` 命令完成。

通过 `lfy-cli schedule <接口名> '{}'` 与日程系统交互（查询、创建、删除、修改名称/状态、任务跟进记录）。

## 注意事项

- **不支持周期任务**：`get_recent_tasks`、`get_current_week` 与 `get_tasks_anytime` 仅面向**非周期性**日程任务；不查询、不展开、不展示重复/周期任务规则下的子任务序列；若用户问「每周例会」「循环任务」等，需说明本命令行能力不包含周期任务
- 若 `errcode` 不为 `0` 或返回格式异常，需告知用户错误信息
- `get_recent_tasks` 返回的时间范围为：今天 + 前7天 + 后7天，共15天
- 任务按开始时间排序
- `task_type`、`status_value` 等技术字段默认不展示；`task_id` 仅用于拼任务详情链接，不在列表中单独列出
- 当前版本**支持创建**个人非周期任务，见 [create_task](schedule_create_task.md)；**支持删除**，见 [delete_task](schedule_delete_task.md)；**支持修改名称/状态/起止时间**，见 [update_task](schedule_update_task.md)（时间格式规则与 create_task 一致）；**支持任务跟进记录（评论）的添加与删除**，见 [add_task_follow_up](schedule_add_task_follow_up.md) / [delete_task_follow_up](schedule_delete_task_follow_up.md)；CLI 暂不支持查询任务的跟进列表（引导 Web 详情页）
- **任务详情页**：`https://app.6fenyi.com/tasks/{task_id}`（将 `{task_id}` 换为接口返回的 `task_id` 数值）

### 改/删/完成已有任务（Agent 路由）

| 用户意图 | Agent 行为 |
| -------- | ---------- |
| 新建、添加、创建一个任务/日程/提醒 | 走 `create_task` |
| **删除**已有任务（含提供了 `task_id`） | 走 [delete_task](schedule_delete_task.md)；删除前与用户确认，不可恢复 |
| **改名**已有任务 | 走 [update_task](schedule_update_task.md) 传 `task_name` |
| **标记完成/进行中/待办** | 走 [update_task](schedule_update_task.md) 传 `status_value`（10/20/30） |
| **改时间/改期**已有任务 | 走 [update_task](schedule_update_task.md) 传 `start_time`/`end_time`（规则与 create_task 一致，见上）；改到某日某时须起止都传，改到某天只传 `end_time` |
| 修改负责人、描述等其他字段 | 说明 CLI **暂不支持**；引导用户在 Web 打开 `https://app.6fenyi.com/tasks/{task_id}` |
| 误用「不支持任何修改」拒绝创建 | **禁止**；「创建」与「改已有」是不同能力 |
| 记跟进 / 写备注 / 记录沟通，且提到客户或商机 | **不要** `create_task`；改走 [customer.md](customer.md) / [pipeline.md](pipeline.md) 的 `add_follow_up` |
| 给**任务本身**加跟进/评论（不涉客户商机） | 走 [add_task_follow_up](schedule_add_task_follow_up.md)，需 `task_id` + 内容 |
| **修改**任务跟进/评论的内容 | **没有修改接口**；先 [delete_task_follow_up](schedule_delete_task_follow_up.md) 删除，再 [add_task_follow_up](schedule_add_task_follow_up.md) 重建 |
| **删除**任务跟进/评论 | 走 [delete_task_follow_up](schedule_delete_task_follow_up.md)；仅记录创建者本人可删，删除前与用户确认 |

## 展示格式约定（对话内 Markdown 表格）

日程结果在对话中**使用 Markdown 表格**展示（勿把整段回复包在代码块 ` ``` ` 里）：

- **按日期分组**：每天一个 `####` 标题，其下一张表格（避免单表过长）
- **任务列**：使用可点击链接 `[{task_name}](https://app.6fenyi.com/tasks/{task_id})`（`task_id` 取自 JSON）
- **状态列**：用 emoji 前缀——✅ 已完成（`status_value=30`）· ⚠️ 即将到期或需关注 · ❌ 已过期未完成 · ○ 待开始（`status_value=10`）
- 客户/商机为空时表格对应单元格写「—」；单日超过 15 条只展示前 15 行并注明「当日还有 N 项未列出」
- 单元格内容若含 `|` 字符，需转义或改写，避免破坏表格

---

## 接口列表

### 获取最近日程任务 (get_recent_tasks)

```bash
lfy-cli schedule get_recent_tasks '{}'
```

- 无业务参数，请求体固定为 `{}`（`org_id` / `user_id` 由 lfy-cli-server 从登录态注入）
- 获取最近15天的日程和任务列表（今天 + 前7天 + 后7天），**不含周期任务**（见上方注意事项）

参见 [API 详情](schedule_get_recent_tasks.md)。

### 获取本自然周任务 (get_current_week)

```bash
lfy-cli schedule get_current_week '{"gtm_id":0,"sales_ids":[],"customer_ids":[],"limit": 50}'
```

- 查询本自然周（周一~周日，北京时区）的任务列表，**不含周期任务**（见上方注意事项）
- 支持按 GTM / 销售 / 客户过滤。`sales_ids=[]` 表示查**所有人**（不走权限表）；非空时按 `c.user_id IN (sales_ids) AND user_type=2` 多人过滤；服务端会过滤 `<=0`、去重、截前 50。返回带 `name`、`start_date`、`end_date` 外壳，`tasks[]` 每条含 `date_key`、`status_color`、`tags`、`owners`、关联的客户和商机

参见 [API 详情](schedule_get_current_week.md)。

### 获取指定日期区间任务 (get_tasks_anytime)

> **调用前置（缺任一项不要调用，否则会报 `missing start_date` / `missing end_date`）：**
> 1. 已确定 `start_date`（`YYYY-MM-DD`）
> 2. 已确定 `end_date`（`YYYY-MM-DD`）
> 3. 二者间隔 ≤ 60 个自然日
> 缺日期时：先向用户追问，或改用 `get_recent_tasks`；**禁止**用 `{}` 试探。

```bash
lfy-cli schedule get_tasks_anytime '{"start_date":"2026-05-01","end_date":"2026-05-18","gtm_id":0,"sales_ids":[],"customer_ids":[],"limit":50}'
```

- 查询调用方指定的日期区间（`start_date` ~ `end_date`，含首尾，**最长 60 个自然日**）内的任务列表，**不含周期任务**（见上方注意事项）
- `start_date`、`end_date` 必填；支持按 GTM / 销售 / 客户过滤。`sales_ids=[]` 表示查**所有人**（不走权限表）；非空时按 `c.user_id IN (sales_ids) AND user_type=2` 多人过滤；服务端会过滤 `<=0`、去重、截前 50。返回带 `name`、`start_date`、`end_date` 外壳，`tasks[]` 每条含 `date_key`、`status_color`、`tags`、`owners`、关联的客户和商机

**把口语转成日期（`start_date` / `end_date`）：**

- 需要「今天」锚点时，先用 `lfy-cli ops get_current_week '{}'` 取当前日期，**不要**凭模型内部时钟猜。
- 「上个月」= 上月 1 日 ~ 上月最后一日；「本季度」= 季度首日 ~ 今日；「最近一个月」= 今日往前 30 天 ~ 今日。
- 跨度 > 60 天 → 截断为 60 天或分段多次调用，并告知用户。

参见 [API 详情](schedule_get_tasks_anytime.md)。

### 创建日程/任务 (create_task)

```bash
lfy-cli schedule create_task '{"task_name":"名称","end_time":"2026-06-07"}'
```

- 创建**非周期**任务；负责人固定为当前登录用户
- `task_name` 必填；`end_time` 必填；`start_time` 可省略（省略时等于 `end_time`）
- `start_time`/`end_time` 支持 `YYYY-MM-DD` 或 `YYYY-MM-DD HH:mm`（到分钟，**不支持秒**）；两端**必须同粒度**，不能一个带时分一个不带
- 带 `HH:mm` 时：`start_time` **必填**（不能省略、不能只给日期），且 `end_time` 须比 `start_time` **至少晚 15 分钟**（不能相同）；纯日期则可省略 `start_time`、可同一天
- `content` 可选；HTML 详情，≤ 10000 字符；非空时写入 MongoDB 并关联任务
- 选填 `customer_id`/`pipeline_id`/`stage_id`/`action_id` 关联客户/商机/销售阶段/推荐行动；**依赖链：行动→阶段→商机→客户**，归属不符直接报错；各 ID 来源命令见 [schedule_create_task.md](schedule_create_task.md) 的「取数顺序」

参见 [API 详情](schedule_create_task.md)。

### 删除日程/任务 (delete_task)

```bash
lfy-cli schedule delete_task '{"task_id":123}'
```

- `task_id` 必填；仅任务**负责人或创建者**可删
- 删除为软删除并清理任务关联（客户/商机/阶段/行动关联一并移除），**不可恢复**；删除前必须与用户确认
- 删除后自动触发刷新同步
- 成功返回 `task_id`、`deleted_time`

参见 [API 详情](schedule_delete_task.md)。

### 修改日程/任务 (update_task)

```bash
lfy-cli schedule update_task '{"task_id":123,"task_name":"新名称","status_value":30}'
lfy-cli schedule update_task '{"task_id":123,"start_time":"2026-11-26 17:00","end_time":"2026-11-26 17:30"}'
```

- 支持**名称**（`task_name`）、**状态**（`status_value`：10=待办，20=进行中，30=已完成）、**起止时间**（`start_time`/`end_time`）三组，至少提供一组
- 时间格式**与 create_task 严格一致**：`YYYY-MM-DD` 或 `YYYY-MM-DD HH:mm`（不支持秒）；两端同粒度；带时分时 start_time 必填且 end_time 至少晚 15 分钟；纯日期可省略 start_time、可同天；改时间必须带 `end_time`
- 改时间是**整体覆盖**起止时间；改负责人、描述等暂不支持
- 仅任务**负责人或创建者**可改；修改后自动触发刷新同步
- 成功返回 `task_id`、`updated_time`

参见 [API 详情](schedule_update_task.md)。

### 任务加跟进记录 (add_task_follow_up)

```bash
lfy-cli schedule add_task_follow_up '{"task_id":123,"content":"已电话沟通"}'
```

- `task_id`、`content` 均必填；内容为纯文本，非空且 ≤ 10000 字符
- 与 Web 端任务详情评论一致；添加后自动触发刷新同步
- **跟进记录不支持修改**：改内容 = `delete_task_follow_up` 删除 + `add_task_follow_up` 重建
- 成功返回 `task_id`、`note_id`（**删除该跟进时要用**）、`create_time`

参见 [API 详情](schedule_add_task_follow_up.md)。

### 删除任务跟进记录 (delete_task_follow_up)

```bash
lfy-cli schedule delete_task_follow_up '{"note_id":245300000000001}'
```

- `note_id` 必填，来自 `add_task_follow_up` 返回的 `note_id`
- **仅跟进记录创建者本人可删**；软删除并级联清理子级回复，不可恢复，删除前必须与用户确认
- 删除后自动触发刷新同步
- 成功返回 `note_id`、`deleted_time`

参见 [API 详情](schedule_delete_task_follow_up.md)。

---

## 典型工作流

### 获取最近任务

**经典 query 示例：**
- "最近有什么任务？"
- "帮我看一下这周的日程"
- "查一下最近的日程安排"
- "有哪些任务要完成？"

**流程：**
1. 调用 `get_recent_tasks` 命令获取最近任务
2. 按照截止时间依次展示
3. 通过⚠️提醒用户，截止时间即将到来的任务
4. 通过✅提醒用户，已完成的任务
5. 通过❌提醒用户，已经过期的任务
6. 结合目前记忆中的上下文信息，给出下一步建议


**展示结果：**

按 `due_time` 的日期分组（升序），每天一个四级标题；`{日期标签}` 可用「今天 / 明天 / 昨天」或星期。

📋 最近日程任务（共 {count} 项）

#### {日期标签} {YYYY-MM-DD}

| 状态 | 任务 | 编号 | 类型 | 开始时间 | 截止时间 | 负责人 | 优先级 |
| ---- | ---- | ---- | ---- | -------- | -------- | ------ | ------ |
| {emoji} | [{task_name}](https://app.6fenyi.com/tasks/{task_id}) | #{task_no} | {type_name} | {start_time 或 —} | {due_time} | {owner_name} | {priority_name} |

示例：

#### 今天 2026-06-02

| 状态 | 任务 | 编号 | 类型 | 开始时间 | 截止时间 | 负责人 | 优先级 |
| ---- | ---- | ---- | ---- | -------- | -------- | ------ | ------ |
| ⚠️ | [完成官方文档翻译](https://app.6fenyi.com/tasks/1001) | #001 | 任务 | 2024-03-01 09:00 | 2024-03-05 18:00 | 张三 | 高 |
| ⚠️ | [用户权限优化](https://app.6fenyi.com/tasks/1002) | #002 | 需求 | 2024-03-03 09:00 | 2024-03-10 18:00 | 李四 | 中 |

找不到时（普通段落，勿用代码块）：

目前您没有安排任何任务。您可以访问 LFY 平台创建未来 3 天的工作计划，或让我帮您梳理近期安排。

### 查看本周任务

**经典 query 示例：**
- "本周有哪些任务？"
- "这周我的工作安排"
- "本周销售张三的任务"
- "本周跟 XX 客户相关的任务"

**流程：**
1. 未指定销售时 `sales_ids=[]`（所有人）；指定若干人时先用 `lfy-cli user get_sales` 找到 id 列表，再传给 `sales_ids`
2. 未指定客户时 `customer_ids=[]`；指定时先用 `lfy-cli customer search` 找到 id 列表
3. 调用 `get_current_week`
4. 若 `tasks` 为空，明确告知 "本周暂无任务"
5. 按 `date_key` 分组展示（周一到周日），同一天内按 `due_time` 顺序展示
6. 已完成（`status_value=30`）用 ✅；过期（`due_time < now` 且未完成）用 ❌ 提醒
7. 有 `pipeline_name`/`customer_name` 的任务一并展示关联商机/客户

**展示结果：**

按 `date_key` 从周一到周日分组；同一天内按 `due_time` 升序，每天一张表。

📅 本周任务（{start_date} ~ {end_date}，共 {count} 项）

#### {星期} {date_key}

| 状态 | 任务 | 编号 | 客户 | 商机 | 截止时间 | 负责人 | 优先级 |
| ---- | ---- | ---- | ---- | ---- | -------- | ------ | ------ |
| {emoji} | [{task_name}](https://app.6fenyi.com/tasks/{task_id}) | #{task_no} | {customer_name 或 —} | {pipeline_name 或 —} | {due_time} | {owners 姓名逗号连接} | {priority_name} |

示例：

#### 周三 2026-04-22

| 状态 | 任务 | 编号 | 客户 | 商机 | 截止时间 | 负责人 | 优先级 |
| ---- | ---- | ---- | ---- | ---- | -------- | ------ | ------ |
| ⚠️ | [完成官方文档翻译](https://app.6fenyi.com/tasks/1001) | #1234 | 示例客户 | 示例商机 | 2024-03-05 18:00 | 张三 | 高 |

找不到时（普通段落，勿用代码块）：

本周暂无任务。可以让我帮您规划一下本周的工作重点？

### 指定日期区间任务

**经典 query 示例：**
- "5 月 1 日到 5 月 18 日有哪些任务？"
- "查一下上个月张三的任务安排"
- "这个季度跟 XX 客户相关的任务"

**流程：**
1. 从用户表述中解析 `start_date`、`end_date`（`YYYY-MM-DD`）；若未给出则追问；确认区间不超过 60 个自然日
2. 未指定销售时 `sales_ids=[]`（所有人）；指定若干人时先用 `lfy-cli user get_sales` 找到 id 列表，再传给 `sales_ids`
3. 未指定客户时 `customer_ids=[]`；指定时先用 `lfy-cli customer search` 找到 id 列表
4. 调用 `get_tasks_anytime`
5. 若 `tasks` 为空，明确告知该区间内暂无任务
6. 按 `date_key` 分组展示（从 `start_date` 到 `end_date` 升序），同一天内按 `due_time` 顺序展示
7. 已完成（`status_value=30`）用 ✅；过期（`due_time < now` 且未完成）用 ❌ 提醒
8. 有 `pipeline_name`/`customer_name` 的任务一并展示关联商机/客户

**展示结果：**

按 `date_key` 从 `start_date` 到 `end_date` 分组；同一天内按 `due_time` 升序，每天一张表。

📅 指定区间任务（{start_date} ~ {end_date}，共 {count} 项）

#### {星期或日期标签} {date_key}

| 状态 | 任务 | 编号 | 客户 | 商机 | 截止时间 | 负责人 | 优先级 |
| ---- | ---- | ---- | ---- | ---- | -------- | ------ | ------ |
| {emoji} | [{task_name}](https://app.6fenyi.com/tasks/{task_id}) | #{task_no} | {customer_name 或 —} | {pipeline_name 或 —} | {due_time} | {owners 姓名逗号连接} | {priority_name} |

示例：

#### 2026-05-10

| 状态 | 任务 | 编号 | 客户 | 商机 | 截止时间 | 负责人 | 优先级 |
| ---- | ---- | ---- | ---- | ---- | -------- | ------ | ------ |
| ⚠️ | [完成官方文档翻译](https://app.6fenyi.com/tasks/1001) | #1234 | 示例客户 | 示例商机 | 2024-03-05 18:00 | 张三 | 高 |

找不到时（普通段落，勿用代码块）：

该日期区间内暂无任务。可以换一个区间，或让我帮您查本周/最近任务？

### 创建任务

**经典 query 示例：**
- "帮我创建一个下周三的任务"
- "6 月 10 号提醒我跟进客户"
- "创建一个任务叫 XXX"

**流程：**
1. 从用户表述解析任务名称；若未给出则追问
2. 用户只给**某一天**（无时分）→ `start_time` = `end_time` = 该日（`YYYY-MM-DD`）
3. 用户给**区间** → 分别填 `start_time`、`end_time`（两端同粒度）
4. 用户提到**几点几分** → 用 `YYYY-MM-DD HH:mm`；`start_time`、`end_time` **都必须带时分且都要填**（不能省略 start_time、不能一端带一端不带），且 `end_time` 比 `start_time` 至少晚 15 分钟
5. 用户只说一个时间点、没给时长 → 先确认时长或按默认（如 30 分钟）设 `end_time`；**禁止**把起止填成同一时刻
6. 调用 `create_task`；成功展示任务名、日期、`task_id`、`detail_saved` 与详情链接
7. 若用户提供了详情，填入 `content`；若响应 `detail_saved=false`，转述 `warning_message`

**展示结果（普通段落）：**

已为您创建任务「{task_name}」，时间 {start_time} ~ {end_time}。  
详情页：[{task_name}](https://app.6fenyi.com/tasks/{task_id})
