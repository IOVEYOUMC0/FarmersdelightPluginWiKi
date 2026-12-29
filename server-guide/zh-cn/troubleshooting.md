---
icon: wrench
---

[English](../en/troubleshooting.md)

# 故障排查

先执行 `/fd version` 或 `/fd ver`。管理员可以复制构建与环境信息，核对 CraftEngine 最低版本，并区分已注册附属和仅声明依赖的插件。没有成功加载的插件还需查看启动日志。见[指令、权限与版本诊断](commands.md)。

## 日志在哪

FarmersDelight 打印的一切都进普通的服务器控制台和 `logs/latest.log`。没有单独的日志文件。

### 控制台 / 日志语言

打开 `plugins/FarmersDelight/config.yml`，用 `language: zh_cn` 或 `language: en_us` 选择日志和控制台语言。留空或对应语言未安装时，依次尝试 CraftEngine 语言、JVM 系统语言、`zh_cn` 或其他可用语言。玩家界面和聊天优先按各自的客户端语言显示。

改完 `language` 需执行 `/fd reload all`，单独执行 `/fd reload lang` 会沿用内存中的设置。若仅编辑了 `plugins/FarmersDelight/lang/*.yml` 的译文，使用 `/fd reload lang` 并重新打开菜单。启动时会补齐缺失的语言键。

### 调试日志

默认关闭。追某个具体子系统时，窄范围开启：

```yaml
debug:
  enabled: true
  categories: [cooking_pot, stove, skillet, tray]
```

有用的类别：`cooking_pot`、`stove`、`skillet`、`tray`，外加 `startup`、`recipe`、`loot` 用来看逐子系统的启动细分。
想要安静的服务器就 `categories: []`（或保持 `enabled: false`）；`all` 或 `*` 只临时用。这些类别里的一切也会以
`FINE` 级别写出，所以调高日志器级别就能看到，不必开 debug。

## 现象 → 原因 → 解决

| 现象 | 可能原因 | 解决 |
| --- | --- | --- |
| FarmersDelight 从不启用，日志说缺依赖 | 没装 CraftEngine | 安装与服务器匹配的 CraftEngine **26.8.2 及以上**。本体在 `paper-plugin.yml` 中声明了这项必需依赖。已核对的版本见[环境要求](requirements.md)。 |
| 插件加载失败，报版本不支持 / 类错误 | 服务端低于 MC 1.21.5 或 Java 低于 21 | 用 **Paper/Folia 1.21.5+** 跑在 **Java 21+**；MC 26.x 服务端需要 **Java 25**。 |
| 自定义物品 / 方块显示紫黑贴图 | 客户端没用上当前资源包 | 执行 **`/ce reload all`** 重建包（单独的 `/ce reload` 不会）；确认玩家接受了包。见 [资源包](resource-pack.md)。 |
| 手持煎锅交互报 `ObfuscatedItemModelProcessor` / `NoClassDefFoundError` | CraftEngine 26.9.1 不再提供旧的客户端模型处理器 | 更新到本次 FarmersDelight 构建后完整重启；插件会回退服务端物品模型并只记录一次警告，再执行 **`/ce reload all`** 重建资源包。 |
| `/ce item give ... farmersdelight:cooking_pot` 报未知物品 | CraftEngine 内容没解析 | 查控制台有无 CraftEngine 行为报错（[确认行为已加载](verifying.md)）；修好点名的方块配置；`/ce reload`。 |
| 控制台出现点名某属性的 CraftEngine 行为报错 | 某方块配置缺了必需属性 | 不是崩溃，是信号。把点名的属性补回该方块，再 `/ce reload`。见 [确认行为已加载](verifying.md)。 |
| 方块放下了但什么都不做（如耕地湿度永不变） | 它的行为因缺属性而中止加载 | 同上——读那条行为报错，补属性。 |
| 热源上的烹饪锅 / 煎锅不烹饪 | 下方的块不是被识别的热源 | 对照 `config.yml` 的 `heat-sources`（点燃的营火、`farmersdelight:stove[fire:true]`、岩浆、熔岩、火）。 |
| 漏斗吃物品 / 在工作站附近重复创建容器 | 漏斗桥接冲突 | 设 `hopper-interactions.enabled: false` 隔离，再逐工作站调子开关。见 [首要配置项](first-config.md)。 |
| 更新后被删的配方又回来了 | `recipes.merge-missing-bundled` 把它加回来了 | 若你是故意删配方，保持 `merge-missing-bundled: false`。见 [迁移](migration.md)。 |
| 更新带来的新设置好像没作用 | 读到了旧值 | 配置自动迁移会在启动时对齐键名；若你手改过，确认键名与随包 `config.yml` 一致。 |
| 改了随包 CE 资源但没生效 | 改动没被拾取 | 执行 `/ce reload all`（只改配置可用 `/ce reload`，但模型 / 贴图改动需要 `all` 来重建包）。若你是**删**了某文件想让它一直消失，注意 `craftengine-resources.auto-completion: true` 会还原被删文件——设成 `false` 才能保留删除。 |
| 控制台警告活跃方块 / 烹饪锅数量 | 越过性能阈值 | 只记录警告；提高 `performance.warnings` 阈值不会减少运行负载。先采样再调预算，见[性能排查与调节](performance.md)。 |
| `/reload` 或 PlugMan 操作后报错 | 热重载把活引用拆了 | 永远不要热重载。`/stop` 再开，或用 `/fd reload` / `/ce reload`。 |

可重复的采样步骤和预算取舍见[性能排查与调节](performance.md)。

## 多人煎锅负载

手持烹饪只检查正在烹饪的会话，没有会话时停止计时任务；配方按材质索引查询，模型在 CE 打包时生成。正常 TPS 下，N 个持续烹饪会话每秒约检查 20N 次、主动刷新进度最多约 5N 次，另有开始、结束和原版背包同步。这是代码操作量，不能代替真实服务器的 MSPT、GC 与网络测量。

关闭 `skillet.handheld.progress-display.enabled` 后，外观不变时不再周期构建和发送显示副本，原版库存同步仍保留烹饪外观。关闭 `skillet.handheld.enabled` 停止手持烹饪，也会跳过后续自动模型生成。

放置煎锅默认每 4 tick 最多轮询 512 个已记录的锅；超过 `skillet.tick-budget` 会延后处理，烹饪也可能变慢。烟雾和声音先判定是否触发，再查询区块观察者；默认概率下约 87.3% 的轮次可跳过查询。`performance.budgets.chunk-effect-packet-budget` 限制的是每区块每 tick 的特效广播次数，每次仍会发送给范围内的多名玩家，不能把它视为总网络包上限。密集烹饪区可降低 `skillet.effects.viewer-distance`、特效概率或关闭特效，再通过采样确认收益。

## 按功能采样性能

持有 `farmersdelight.command` 和 `farmersdelight.admin` 的玩家或控制台可执行 `/fd stats profile 200 all`，正常 TPS 下约 10 秒。普通和调试构建都可直接采样，无须开启详细日志。采样期间再次启动会被拒绝。发起玩家移动或离线不影响自动停止。

- 先用 `/fd stats doctor` 检查配方加载、存储、异步队列和重启提示。只读诊断不启动采样。
- `/fd stats` 查看实时运行情况和采样状态，包括未开始、采样中和已有结果。控制台没有当前世界。
- `/fd stats details [页码]` 查看本次或上一轮采样。有调度历史时显示 P50、P95、P99，并按记录展示有调用的功能和最多五个热点厨锅。
- `/fd stats addon [--page=N]` 列出统计入口。只有玩家可以执行 `/fd stats addon <ID> [页码]`。查插件列表和版本请用 `/fd version`。

| 功能参数 | 计时范围 |
| --- | --- |
| `all` | 下列所有功能 |
| `cooking_pot` | 单个厨锅在所属区域实际执行更新 |
| `handheld` | 单个活动手持会话的检查、推进及完成结算 |
| `handheld_display` | 手持外观刷新，包括副本构建及提交；不含网络线程实际发送 |
| `skillet` | 单个放置煎锅更新，包括调用的特效及出餐逻辑 |
| `stove` | 单个炉灶烹饪更新，不含实体烫伤 |
| `serialization` | 实时容器保存及下面三类计时；停放标签直写不计入实时保存 |
| `item_serialization` | 已接入路径的 CE 物品 NBT 编码 |
| `serialization_lock` | 已接入保存锁的获取耗时，不含外层已持有的锁 |
| `inventory_holder` | 已接入的 `getHolder(false)` 查询 |
| `recipe_match` | 一次厨锅或砧板配方查找 |
| `recipe_fill` | 一次厨锅填充请求，包含选料、移入和提前返回 |
| `station_tick` | 已注册厨锅的一次 tick 更新 |
| `gui_refresh` | 一次配方查看器列表/详情界面刷新 |

例如 `/fd stats profile 600 handheld` 观察手持负载，再用 `/fd stats profile 600 handheld_display` 检查显示刷新。时长范围为 20 至 12000 tick；省略时长为 200，省略功能为 `all`。采样结束输出调用数、每秒调用数、累计、平均、最大耗时及 P50、P95、P99。全部耗时以毫秒表示，调用率使用实际经过时间。没有对应功能行表示本轮未记录到该功能的调用，请核对采样范围和实际负载。

每个功能只保留最近 4096 次调用用于分位计算，总次数、累计和最大值覆盖整次采样。厨锅热点带世界和坐标，最多跟踪先遇到的 4096 个锅，超限会提示遗漏调用数。采样关闭时不调用计时器、不记录样本，也不增加全玩家扫描或逐 tick 日志。

功能计时在实际执行线程上进行，统计在采样窗口内开始并完成的调用，包含被调用逻辑；`handheld_display` 可能已计入 `handheld`，各行不能相加。厨锅调度轮次在 Paper 上包含同步更新，在 Folia 上主要包含调度提交，不能作为区域执行成本。纳秒计时测量的是经过时间，会受线程停顿影响；这些结果不是 CPU 占用、全服 MSPT 或总网络流量。需要调用栈、GC 和全服瓶颈时使用服务端已有的 spark。

`-PdebugTools=true` 构建会额外生成 `farmersdelight-<version>-debug.jar`，包含 `/fd debugtools` 造景工具；普通包仍为 `farmersdelight-<version>.jar`。两者是同一个插件，只安装其中一个。

在专用测试区域可用 `/fd debugtools scenario cooking_pot 64 200 100` 分批准备最多 64 口厨锅，先运行 100 tick，再采样 200 tick。比较多轮结果时先核对实际激活数量。`/fd debugtools stop` 停止当前测试。开始下一批测试或重启前，由发起者执行 `/fd debugtools undo` 清理最近一批。见[场景参数](../../api-docs/zh-cn/debug-tools.md)。

手持计算负载使用 `/fd debugtools test handheld 200 200`：按数量模拟独立会话，无需手持物品、持续右键或附近热源，不消耗玩家物品。输出更新、显示构建、完成次数和每模拟 tick 计算耗时；仅覆盖槽位匹配、进度、显示副本及配方完成核对，不包含网络、经验事件、真实背包或 Folia 多区域派发，不能当作 200 位真实玩家的 MSPT。模拟使用已加载的生牛肉营火配方原始时间；`stop` 输出当前结果并结束，退出时清理。真实手持链路继续用 `/fd stats profile 200 handheld` 和 `handheld_display` 采样。

## 对症选择重载命令

| 你改了…… | 执行 |
| --- | --- |
| 普通玩法开关、Buff、交易、草秆进度或统计 | `/fd reload config` |
| `gui.yml` 布局或 `lang/*.yml` 译文 | 分别用 `/fd reload gui` 或 `/fd reload lang` |
| `config.yml` 的 `language` | `/fd reload all` |
| 厨锅、砧板配方或特殊配方卡片 | `/fd reload recipes` |
| `common-tags.yml` 的 FD 匹配规则 | `/fd reload tags` |
| 原版注册表标签、附魔或伤害类型定义 | 完整重启，见[首配文件表](first-config.md#该改哪份文件) |
| CraftEngine 资源——模型 / 贴图（需要重建包） | `/ce reload all`（或 `/ce reload pack`） |
| 仅 CraftEngine 配置——方块 / 物品 / 配方，不重建包 | `/ce reload` |
| 任何需要干净重新加载类的东西 | `/stop` 再开服 |

`/fd cleanup` 会清除失去归属的代理展示并触发附属清理。运行前请核对[命令权限](commands.md)。

## Folia 并发压力检查清单

区域相关工作（厨锅 tick、漏斗传输、GUI 写入、展示刷新）无法由仓库检查覆盖，需要真实的 Folia 服务端验证。
修改 `TickManager`、任一工作站管理器、容器 GUI 或调度适配层后都跑一遍，把控制台输出与 `/fd stats details` 结果
随部署记录保存。

**准备。** 当前 FD jar、构建对应的 CraftEngine jar、按版本表选择 Java，安装 spark；测试世界放几名玩家。
`/fd stats profile 600` 采样 30 秒，`/fd stats profile 600 station_tick` 只看厨锅 tick。

1. **多区域。** 在至少三个区域布置 20–40 个工作站（厨锅、砧板、煎锅、炉灶），全部开始烹饪，然后传送
   远离直到区块卸载再回来。预期：控制台无 `thread not owned by region` / `IllegalStateException`，没有卡在
   半途的工作站，没有料理复制。
2. **并发 GUI 写入。** 两名分处不同区域的玩家同时操作不同工作站并放入/移动物品。预期：点击原子生效，
   无物品丢失/复制，区域繁忙时工作站状态仍能在下一次 tick 正常保存。
3. **漏斗输入/输出。** 用漏斗给厨锅/砧板进料并抽取产物，同时玩家交互。预期：无库存变更竞态、进度条无
   跳变，漏斗路径与工作站处于同一区域。
4. **负载中重载。** 工作站烹饪中执行 `/fd reload all` 与 `/ce reload`。预期：工作站状态一致恢复、无大量
   `advancement.award_failed` 警告、标签桥接 `CraftEngineTagBridge` 刷新时不跨区访问世界状态。
5. **负载中关闭。** 多玩家带 buff、工作站活跃时停服（或禁用插件）。预期：buff 保存遵守关服预算、主线程
   不会等待排在自己后面的任务、正常停止时没有 "scheduler refused" 警告。
6. **度量。** 在最繁忙的工作站区域执行 `/fd stats profile 600 all` 并开 spark。记录 `station_tick` /
   `recipe_match` / `gui_refresh` 的调用数与 P95，以及 Folia 区域数。数字必须与场景一起记录；零调用表示
   窗口内该路径没有执行。

通过该清单只代表区域边界被实际压过，不代表所有第三方插件或自定义世界都已证明。请把 Folia 构建、Java
版本、CraftEngine 构建与结果随轮次记录。

## 下一步

[迁移与升级 →](migration.md)

调试 activate 只处理自己的最近放置批次，undo 每玩家保留八批并跳过后来替换的容器。stop 也停止该测试的采样。配方编辑保存中请等待反馈；Esc/取消保留会话草稿，重新打开同一编辑器即可继续，退出或重载后清除。即使退出，已经接受的文件写入和配方刷新仍独立完成；失败反馈可能代表文件写入后生效未确认，需要检查控制台。
