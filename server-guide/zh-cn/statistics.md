[English](../en/statistics.md)

# 玩法统计与占位符

厨锅做好 4 份炖牛肉，玩家取走 2 份，漏斗抽走剩下的 2 份。全服制成量增加 4，玩家和全服的取餐量各增加 2。需要把这些数字放进计分板或 HUD 时，先开启玩法统计。

## 开启统计

玩法统计默认关闭。在 `plugins/FarmersDelight/statistics.yml` 中设置以下两项，保存后执行 `/fd reload config`。普通的 `/fd reload` 和 `/fd reload all` 也会读取此文件。

```yaml
enabled: true
flush-interval-seconds: 30
```

完整玩法统计从开启时开始累计。改回 `enabled: false` 并重载会暂停完整统计，保留旧数据。重新开启后不会补记暂停期间的操作。[运行统计与性能采样](commands.md)和 bStats 各自独立。

如果只想记录玩家吃过哪些食物，保持这里关闭，在 `config.yml` 打开 `food-collection.enabled` 并保留 `food-collection.track-consumption: true`。[食物图鉴](first-config.md#食物信息图鉴和效果)仍会使用同一个数据库记录品尝次数。

## 在计分板或 HUD 中使用

安装 PlaceholderAPI 后，FD 会在启动时注册占位符。下面四行依次显示全服厨锅制成份数、当前玩家取餐份数、当前玩家取走的炖牛肉份数和全服苹果果酱产量。

```text
%farmersdelight_stats_global_cooking_pot%
%farmersdelight_stats_player_cooking_pot_taken%
%farmersdelight_stats_player_cooking_pot_taken|farmersdelight:beef_stew%
%farmersdelight_stats_global_fruitsdelight:jam_made|fruitsdelight:apple_jelly%
```

- `player_` 查询展示插件传入的玩家，`global_` 查询本服累计值。个人操作也计入全服，自动化等没有玩家归属的操作只计全服。
- 本体统计键可以省略 `farmersdelight:`，附属键需写完整 ID。用 `|` 加明细 ID 筛选。总数已包含明细，无需相加。
- `%farmersdelight_stats_enabled%` 表示开关，`%farmersdelight_stats_ready%` 表示数据库是否就绪。两者均用 `1` 表示是、`0` 表示否。
- 首次查询某项时，FD 会异步读取，可能先显示 `-`。等计分板下次刷新再看，`0` 才表示已查到零。持续显示 `-` 时检查统计是否开启、数据库是否就绪、附属是否注册，以及查询是否需要玩家。仅全服的键用 `player_` 查询也会显示 `-`。

运维面板可以直接用 `%farmersdelight_runtime_active_blocks%` 查看活跃方块数，或用 `%farmersdelight_runtime_profile%` 查看采样状态（`idle`、`recording`、`complete`）。这两项无需开启玩法统计。

异步任务还可读 `%farmersdelight_runtime_async_running%`、`%farmersdelight_runtime_async_queued%` 和 `%farmersdelight_runtime_async_rejected%`，依次为正在运行的估算数量、排队数和累计拒绝数。它们同样不依赖玩法统计。

在 Paper 26.2-121 上已验证 PlaceholderAPI 2.12.3。2.11.6 在这个服务端加载失败。如果占位符原样显示，请先检查 PlaceholderAPI 是否成功启用。

## 排行榜

- `%farmersdelight_stats_top_1_name_cooking_pot_taken%` 显示取餐数第一名的玩家名。
- `%farmersdelight_stats_top_1_value_cooking_pot_taken%` 显示该玩家的取餐总数。
- `%farmersdelight_stats_top_2_value_cooking_pot_taken|farmersdelight:beef_stew%` 显示取牛肉炖菜第二名的份数。

名次为 1 到 100，只支持有玩家归属的指标。首次请求异步加载，变动后按需刷新，同一榜单至少间隔 5 秒。加载中、名次空缺或指标不可用时显示 `-`，刷新期间沿用上一份完整结果。玩家名只取本次运行中开启统计时最近加入的 4096 位玩家，未知时显示 `-`。插件不联网查名，也不把名字写入统计数据库。

## 本体统计键

除厨锅制成量外，以下各项都支持个人和全服查询。

| 统计键 | 计数方式 | 可选明细 |
| --- | --- | --- |
| `farmersdelight:cooking_pot` | **仅全服**。成品成功存入厨锅的份数，取出时不再计产量 | 成品 ID |
| `farmersdelight:cooking_pot_taken` | 玩家从界面或手持容器实际取到的份数，漏斗不计 | 成品 ID |
| `farmersdelight:cutting_board` | 每次切割消耗原料计 1 次。随机未出产物也计次，掉落被拒绝则整次不计。发射器只计全服 | 无 |
| `farmersdelight:skillet` | 手持煎锅成功交付、放置煎锅成功掉落的成品件数 | 成品 ID |
| `farmersdelight:stove` | 炉灶成功掉落的成品件数。退回的原料不计 | 成品 ID |
| `farmersdelight:crops_harvested` | 手动采收蘑菇群、收割成熟高杆作物上半株的次数。只覆盖 FD 处理的这两种采收 | 无 |
| `farmersdelight:food_consumed` | 食用 FD 物品或带有 FD 餐食、零食、饮品等标签的物品次数 | 食物 ID |
| `farmersdelight:buff_gained` | 状态效果从无到有计 1 次。续时、调整等级、恢复存档不计 | 效果 ID |
| `farmersdelight:cooking_xp_milli` | 烹饪经验事件中的基础经验，每次乘 1000 后四舍五入。读数 1500 表示 1.5 基础经验，实际经验球和[职业奖励](profession-xp.md)可能不同 | 来源，如 `stove` |
| `farmersdelight:recipes_unlocked` | 获得物品后每解锁一条配方计 1 次。指令和 API 解锁不计，重新锁定不会扣减 | 配方类型，如 `cutting_board` |

放置煎锅确认成品成功掉落后才计入产量和触发经验事件。掉落被取消会保留原料与进度。

## 附属统计键

以下五个附属在注册成功后提供全服累计值。查询时使用 `global_`。

| 统计键 | 计数方式 | 可选明细 |
| --- | --- | --- |
| `barbequesdelight:grilled` | 烤架槽内确认写入的熟制品件数。烤焦和取走时不重复计数 | 成品 ID |
| `brewinandchewin:fermented` | 酒桶发酵后输出槽实际增加的物品件数 | 成品 ID |
| `brewinandchewin:fermented_mb` | 酒桶发酵完成、自动装杯前的成品液体量，单位 mB。与物品件数分开统计 | 流体 ID |
| `crabbersdelight:fish_caught` | 捕蟹笼成功存入的渔获件数，含非鱼类产物。取出和漏斗搬运不计 | 渔获物品 ID |
| `crabbersdelight:worms_produced` | 蠕虫箱实际新增的蠕虫条数，超过容量的部分不计 | `crabbersdelight:worm` |
| `fruitsdelight:jam_made` | 炼药锅制成果酱时按份计，目前一锅 3 份。装瓶、倒回和制成果冻不重复计数 | 果酱 ID |
| `villagersdelight:crops_harvested` | 村民每收获一株计 1 次。覆盖已配置的 CE 作物、原版作物和采收后变为空气的 CustomCrops 方块作物。预览、外部 API 调用和种植不计 | 无 |

## 保存与隐私

数据保存在本服的 `plugins/FarmersDelight/statistics.db`，包括玩家 UUID、统计键、可选明细 ID 和累计值。请限制数据库、备份和展示插件的访问权限，反馈问题时避免公开这些文件。

默认每 30 秒异步写入 SQLite，间隔可设为 1 到 3600 的整数秒。正常停服会尝试写完待保存数据。强制结束进程会丢失上次成功写入后的增量，数据库故障可能延长这个窗口。发放有价值的奖励时请另行保留交易记录。
