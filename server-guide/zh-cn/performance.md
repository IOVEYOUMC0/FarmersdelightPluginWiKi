---
icon: gauge
---

[English](../en/performance.md)

# 性能排查与调节

先确认成本来自哪个功能，再调整对应参数。`performance.warnings` 只控制告警，提高阈值不会减少计算量；默认预算也不是全服 MSPT 的保证。

## 做一次可比较的采样

1. 保存 [`/fd version` 诊断信息](commands.md)，记录玩家数、已加载工作站数和正在烹饪的数量。Folia 还要记录这些工作站集中在一个区域还是分散在多个区域。
2. 等区块恢复和配方注册完成，确认控制台出现 *Content ready*。分别观察空闲、正常烹饪和密集自动化；测试首次打开配方书时，区分第一次与之后的打开。
3. 持有 `farmersdelight.command` 和 `farmersdelight.admin` 的玩家或控制台执行 `/fd stats profile 600 all`，正常 TPS 下约 30 秒。用 `/fd stats` 查进度，`/fd stats details [页码]` 查结果。功能参数和统计上限见[按功能采样性能](troubleshooting.md#按功能采样性能)。
4. 用服务端的 spark 同时观察实际执行线程的调用栈、分配/GC 和 MSPT。Folia 应查看繁忙的区域线程，不能只看全局调度线程。
5. 相同负载重复三次，再只改一个参数，用同样步骤复测。比较每次的最大耗时与 P95，也检查出餐速度、漏斗节奏和显示是否正常。

插件采样的功能行包含下层调用，不能直接相加。它测的是经过时间；网络提交不等于实际发送，各区域计时也不等于全服 MSPT。零调用通常意味着该功能在窗口内没有执行。

## 食物与配方采样

普通和调试构建都支持以下六个功能 ID。例如，先执行 `/fd stats profile 600 recipe_plan`，再打开规划页并尝试几条路线，采样结束后查看 `/fd stats details`。默认采样为 `200 all`，时长限制在 20–12000 tick。采样不会替你启用模块或触发操作。

| 功能 ID | 如何触发 | 耗时范围 |
| --- | --- | --- |
| `food_index_build` | 启用任一食物入口，在采样期间更新食物注册或重新加载配置 | 每次推进索引构建的工作，包括最后发布前的整理。完整重建可能分多次 |
| `food_collection_load` | 开启图鉴与品尝记录，让玩家重新加入 | 单次异步批量读取的等待与执行时间。命中已加载快照时无需查询 |
| `recipe_plan` | 打开规划页、切换路线或刷新追踪清单 | 玩家线程采集配方、库存和匹配快照，后台计算与回填另计 |
| `recipe_tracking_refresh` | 设置目标，变更背包或等待兜底刷新 | 追踪刷新入口，包括同步完成的小型清单。异步回调在计时范围外 |
| `recipe_share` | 冷却结束后预览或定向分享 | 发送方处理与投递调度。接收方执行、网络耗时和到达确认需另查 |
| `crop_inspection` | 对可识别作物用空手查询或工具检查 | 识别作物后执行的保护检查与信息生成，不包含整段射线检测 |

这些行统计调用和耗时，无法据此直接算出缓存命中率、SQL 执行时间或连接数。检查异步队列时结合 `/fd stats` 和 `/fd stats doctor`。集中登录和重复浏览应分别采样。调节 `food-information.index-items-per-tick`、追踪合并间隔及规划上限时，参见[配置与占位符](first-config.md#食物信息图鉴和效果)。

## 工作站粒子与环境音预算

`config.yml` 顶层的 `station-effects` 默认关闭。开启后，在工作站原有显示距离、区块和观察者检查基础上，再对每个玩家单独限流。覆盖厨锅气泡、蒸汽与锅声，煎锅烟雾与煎炒声，以及炉灶烟火与噼啪声。它只减少粒子和环境音，烹饪进度、耗材和产出保持原有逻辑。

| `station-effects` 下的键 | 默认值 | 范围与行为 |
| --- | --- | --- |
| `enabled` | `false` | 关闭时沿用原来的工作站效果设置 |
| `max-distance` | `32` | 1–128 格，作为额外的距离上限 |
| `far-distance` | `16` | 0 到 `max-distance`，超过此距离开始降频 |
| `far-divisor` | `3` | 1–64，每组远处请求中每 N 次放行一次，1 表示不降频。粒子和三种环境音分别计数 |
| `particles-per-tick` | `48` | 0–4096，每玩家每 tick 的粒子个数。预算不足时整批跳过，0 仅关闭受管粒子 |
| `stations-per-tick` | `16` | 0–256，每玩家每 tick 的不同效果位置上限。0 会同时抑制受管粒子和声音 |
| `sound-interval` | `8` | 0–200 tick，每位玩家听到同类环境音的最小间隔，0 取消间隔限制 |

先在密集区比较近处与远处的声音、粒子和烹饪节奏。展示实体仍由 `performance.proxy-display` 控制，玩家自身的 Buff 粒子仍在 `buff-config.yml` 配置。这些限制只覆盖对应的 FD 发送路径。

## 保存和序列化采样

```text
/fd debugtools profile serialization 600
/fd debugtools stop
/fd stats details
```

需要 debug 构建和 `farmersdelight.admin`；普通构建可用 `/fd stats profile 600 serialization`。debug 入口默认 600 tick，允许 20-12000 tick。采样器全服只运行一个会话，记录各区域真实调用，不按发起玩家筛选。

四类结果是实时容器保存、物品 NBT 编码、已接入保存锁的获取耗时和关闭快照的 holder 查询；输出调用数、平均、P95、最大和累计耗时。保存入口覆盖 FD、BAC、CAB、BBQD；停放标签直接写回不进入实时保存计时。物品编码也可能发生在打包等其它已接入路径，锁获取不覆盖外层早已持有的锁。

正常操作并等待自动保存即可；打开 GUI 本身不保证触发持久化。详情会隐藏没有记录到调用的功能行，需要时延长采样。命令不主动保存、卸载或重载区块，不改库存。停止后可用 `/fd stats details` 查看上一轮结果。各行会嵌套，不能相加为 MSPT，也不包含 CE 整个区块编码、压缩及磁盘写入；配合 spark 定位调用栈和 GC。

## 预算的作用与取舍

以下是新安装的默认值，已有服务器以实际 `plugins/FarmersDelight/config.yml` 为准。修改这些 FD 参数后用 `/fd reload config`；替换插件 JAR 需要完整重启。

| 配置路径 | 默认值 | 调整时的取舍 |
| --- | --- | --- |
| `cooking-pot.tick-budget` | 512 / 每 4 tick | 限制每轮处理的活跃厨锅数；超出时轮转，响应及出餐可能延后 |
| `skillet.tick-budget` | 512 / 每 4 tick | 限制放置煎锅轮询数；超出时可能延缓烹饪 |
| `stove.tick-budget` | 512 / 每 4 tick | 限制炉灶烹饪轮询数；超出时处理和出餐延后 |
| `performance.budgets.reload-recipe-registrations-per-tick` | 32 | 重载完成更慢，每 tick 注册工作更少；0 按 1 处理 |
| `performance.budgets.reload-visual-refreshes-per-tick` | 32 | 重载后工作站外观恢复更慢 |
| `performance.budgets.startup-chunk-loads-per-tick` | 16 | 启动时 FD 已加载区块数据的恢复更慢；不控制所有附属 |
| `performance.budgets.chunk-effect-packet-budget` | 50 | 减少每区块每 tick 的粒子/音效广播；一次广播可发给多人，不能当作总网络包数上限 |
| `performance.budgets.effect-tick-interval-ticks` | 4 | 应调高以减少食物效果更新频率，代价是进度条不够平滑；持续时间仍按间隔扣减 |
| `performance.proxy-display.view-distance` | 64 | 远处工作站显示更早消失 |
| `performance.proxy-display.sync-interval-ticks` | 20 | 应调高以减少可见性检查，代价是接近/离开时显示更新更慢 |
| `performance.proxy-display.sync-batch-size` | 256 | 每轮检查更少的展示物，完整轮转更慢 |
| `skillet.handheld.progress-display.enabled` | true | 关闭后省去周期进度显示刷新，手持烹饪仍可使用 |

厨锅与炉灶按游戏 tick 推进计时，但预算不足仍可能推迟一次完成的处理；煎锅也可能变慢。调低预算后必须同时比较玩法吞吐，不能只看单 tick 耗时下降。

## CE 原生展示剔除

FD 和附属通过 FD API 创建的发包物品/文字展示会自动使用 CE 已启用的实体剔除。CE 的 `client-optimization.entity-culling.enable` 须在当前构建中可用并完整重启后生效；未启用时继续按 FD 距离显示。无需增加 FD 开关。

FD 的显示距离仍是发送范围上限；CE 的 `view-distance`、`ray-tracing`、玩家侧设置与限流负责范围内的距离/遮挡判断。关闭射线后不按墙遮挡；seeThrough 文字保持穿墙显示。支持 `update-display-view-range` 的 CE 版本可隐藏而保留实体，恢复最新外观；旧版使用删除/重生。不要为 26.8.2 添加新版独有配置。

复测墙遮挡、隐藏期间换食物/进度、移墙恢复、两玩家分别可见、隐藏时破坏/卸载和退出重进。使用 spark 观察 CE 剔除线程与实际网络/GC，同时检查显示正确性；FD 同步耗时下降不能单独证明全服性能提升。

## 按场景排查

| 场景 | 先观察 | 可尝试的调整 |
| --- | --- | --- |
| 密集厨锅、漏斗自动化 | `cooking_pot` 的 P95/最大值；配方匹配和漏斗事件调用栈 | 调整锅预算，降低粒子/音效概率与观察距离；漏斗数量和节奏还受服务端配置及其他插件影响 |
| 大量手持煎锅 | `handheld` 与 `handheld_display`；物品模型和发包分配 | 先关闭周期进度显示再复测；需要停用该玩法时用 `skillet.handheld.enabled` |
| 工作站展示物很多 | spark 中可见性同步的成本与实际网络负载 | 减小显示距离，增加同步间隔，适度减小同步批次 |
| 加入 NBT 精确配方后变慢 | 物品序列化、Base64 与 GC 的调用栈 | 不需要完整物品数据约束时，改用身份/标签食材；需要约束时保留 NBT，避免错误匹配 |
| 启动或重载卡顿 | 配方注册、区块恢复、附属恢复、资源包生成分别耗时 | 调低对应 FD 预算；CE 打包和附属自己的恢复需各自分析 |
| 只在区域集中时变慢 | Folia 上最忙区域的线程 | 分散密集机器并复测；锁与异步任务不能代替 Bukkit 对象的区域归属 |

外部物品应复用 CE 已注册的来源，只配置实际使用的来源，见[经验与外部物品来源](first-config.md)。缺失来源会保留重试以适应 CE 延迟注册；持续的未知来源需要纠正配置。

## 下一步

[迁移与升级 →](migration.md)
