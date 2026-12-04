# carkeeper-config

车辆保养与油耗备份 · carkeeper App 数据仓库

## 这个仓库是什么

个人车辆记录 App 的备份落盘点。App 通过 GitHub Contents API 写入，**每次备份一个 commit**，所以这个仓库的历史就是数据的版本链——想回到任何一天的记录，直接看提交记录。

不存代码，只存数据。

## 文件结构

```
data/carkeeper.json      当前快照（App 每次覆盖，历史在 commit 里）
```

## 数据格式

单文件 JSON，带显式版本号：

```json
{
  "schemaVersion": 1,
  "exportedAt": "2026-12-04T09:00:00Z",
  "deviceId": "pixel-8",
  "appVersion": "1.0.0",
  "vehicles": [
    { "id": 1, "name": "325Li", "baselineDate": "2025-10-01",
      "baselineOdometerKm": 8000, "tankCapacityLiters": 59,
      "plateMasked": "津A***5" }
  ],
  "rules": [
    { "itemId": "oil", "itemName": "机油机滤", "intervalMonths": 6, "intervalKm": 5000 }
  ],
  "maintRecords": [
    { "itemId": "oil", "date": "2026-06-01", "odometerKm": 12000 }
  ],
  "fuelRecords": [
    { "id": 1, "date": "2026-01-05", "odometerKm": 10000, "liters": 45,
      "isFullTank": true, "levelPercent": null, "station": null }
  ]
}

```

| 字段 | 说明 |
| --- | --- |
| `schemaVersion` | 格式版本。读到比 App 支持版本更高的值时会拒绝解析，不猜 |
| `exportedAt` | 导出时刻，ISO-8601 UTC |
| `vehicles` | 车辆档案。`baselineDate` / `baselineOdometerKm` 是保养计算的时间与里程起点 |
| `rules` | 每个保养项目的周期，`intervalMonths` 与 `intervalKm` 至少一个非空 |
| `maintRecords` | 保养历史 |
| `fuelRecords` | 加油历史。`isFullTank` 是满箱锚点，油耗区间靠它切分 |

## 关于隐私

**这个仓库是公开的。** 仓库里的加油日期、里程、保养时间都是行为轨迹，谁拿到地址都能看。所以：

- 车牌只存脱敏值（`津A***5`），原始车牌不落盘
- 油站名建议留空
- 文件名不用太显眼，但也不要指望它能挡住什么

如果哪天不想公开了，Settings → General → Danger Zone → Change visibility 改成 Private，App 那边不用改任何配置。

## 谁在写

只有本人在用的 App，通过 fine-grained PAT（仅这个仓库，Contents: Read and write）写入。别往这里提 PR，也不会有别人来写。
