# get_sales_stage — 获取商机阶段

## 接口信息

**命令：**
```bash
lfy-cli pipeline get_sales_stage '{"gtm_id": <gtm_id>}'
```

**参数：**

| 参数名   | 类型    | 必填 | 说明       |
| -------- | ------- | ---- | ---------- |
| `gtm_id` | integer | 是   | GTM 业务 ID |

## 返回数据

```json
[
  {
    "stage_id": 123,
    "stage_name": "20% 需求确认",
    "milestone_goal": "申请“企业体检”",
    "value_proposition": "价值主张",
    "suggested_stage_days": 21,
    "type_value": 10,
    "type_name": "线索阶段",
    "recommended_actions": [
      {
        "action_id": 1001,
        "action_name": "输出需求痛点清单，量化的",
        "type": 1,
        "is_key_activity": false,
        "is_milestone": false,
        "sort_no": 100,
        "checklist": ["聊最佳实践，就能挖掘痛点。顺着L2C挖"]
      },
      {
        "action_id": 1002,
        "action_name": "申请“企业体检”",
        "type": 2,
        "is_key_activity": true,
        "is_milestone": true,
        "sort_no": 200,
        "checklist": []
      }
    ]
  }
]
```

| 字段                   | 类型    | 说明             |
| ---------------------- | ------- | ---------------- |
| `stage_id`             | integer | 阶段唯一 ID      |
| `stage_name`           | string  | 阶段名称         |
| `milestone_goal`       | string  | 里程碑目标       |
| `value_proposition`    | string  | 价值主张         |
| `suggested_stage_days` | integer | 建议阶段天数     |
| `type_value`           | integer | 阶段类型值：10 线索阶段，20 机会阶段，30 交付阶段，40 回款阶段；无类型配置时为 `0` |
| `type_name`            | string  | 阶段类型名称；无类型配置时为 `""` |
| `recommended_actions`  | array   | 该阶段配置的推荐行动清单（含关键活动），按 `sort_no` 升序；无则 `[]` |

### recommended_actions 元素字段

| 字段               | 类型           | 说明                                       |
| ------------------ | -------------- | ------------------------------------------ |
| `action_id`        | integer        | 行动唯一 ID                                |
| `action_name`      | string         | 行动名称                                   |
| `type`             | integer        | 行动类型值：2=关键活动                     |
| `is_key_activity`  | boolean        | 是否关键活动（`type==2` 的便捷布尔，筛选关键活动直接用它） |
| `is_milestone`     | boolean        | 是否里程碑行动（与 `is_key_activity` 相互独立） |
| `sort_no`          | integer        | 展示顺序号，升序                           |
| `checklist`        | array[string]  | 行动执行清单：该行动落地时的具体动作/检查点；用户不知道怎么推进阶段时，按清单逐条引导（见 `pipeline.md` 的「推进商机（阶段引导）」工作流）；无则 `[]` |

## 错误处理

- `gtm_id` 为空或格式错误：返回错误或不完整结果
- 无匹配结果：返回空数组 `[]`
- 接口异常：返回错误信息
