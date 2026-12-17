---
icon: rectangle-api
---

[English](../en/farmersdelight-api.md)

# FarmersDelightApi：唯一入口

`com.huidu.farmersdelight.api.FarmersDelightApi` 是面向附属的唯一入口。它标了 `@ApiStatus.NonExtendable`，是 `final` 类、私有构造，通过静态方法取得：

```java
FarmersDelightApi api = FarmersDelightApi.get();
```

`get()` 返回一个进程级单例。它永远不会返回 `null`，在 FarmersDelight 尚未 enable 时调用也是安全的——这个 实例的存在与插件生命周期无关。**不**安全的是在那之前调用具体的服务方法，这正是 `isAvailable()` 的用途。

这个类里有两类成员：实例方法（`api.someCall(...)`）和两个静态方法 （`FarmersDelightApi.consoleMessage(...)`、`FarmersDelightApi.isDebugEnabled(...)`）。这个区分只是写法上的 差别，没有语义含义，照着你要调用的签名写即可。

## 可用性

### `boolean isAvailable()`

当 FarmersDelight 插件实例存在、且它内部的 enabled 标志为真时返回 true。附属对 api 的每一次调用都应该由它 把门。FDAddonTemplate 和 ExpandedDelight 的 `onEnable` 都在 `saveDefaultConfig()` 之后紧接着做这个检查：

```java
if (!FarmersDelightApi.get().isAvailable()) {
    getLogger().warning("FarmersDelight not available; addon features disabled.");
    return;
}
```

BrewinAndChewin 也这么做：它的 `onEnable` 先过自己的热重载守卫，然后立刻用 `isAvailable()` 把关，检查不过就 `disablePlugin(this)`——半启用的附属比直接禁用更糟。必需依赖只能保证 FarmersDelight **先被加载**，保证不了它 enable **成功**，这正是这道关卡存在的理由。依赖写在 `paper-plugin.yml` 的 `dependencies.server` 下（`CraftEngine` 与 `FarmersDelight`，都是 `required: true`），不使用 `depend` / `softdepend`。

有些 api 方法内部已经会在它为 false 时静默返回（`registerCookingPotRecipe`、`registerCuttingBoardRecipe`、 `createItemDisplay` 等自己就查），但这个检查很便宜，而静默失败比显式提前返回糟糕得多。调度入口是个例外：任务会被**静默丢弃**；只有 `enabled = true` 到适配层构建之间那个窗口会抛异常，见调度页。

### `boolean isFolia()`

当 FarmersDelight 的调度适配层判定当前是 Folia 服务端时返回 true。只有在你确实需要按线程模型分支时才用它 ——调度封装本身在两种服务端上都会做正确的事。

**它可能在 FarmersDelight 自己启动的过程中抛异常。** 实现是 `plugin != null && plugin.scheduler().isFolia()`，其中 `plugin` 取自 `PluginAccess.pluginOrNull()`。只要适配层字段是 `null`，`scheduler()` 就抛 `IllegalStateException("Scheduler is not available")`。`pluginOrNull()` 只在 FarmersDelight **已加载且已启用**时才返回实例：enabled 标志在 `onEnable` 靠前的位置置 `true`，比适配层的构建早几条语句，并在 `onDisable` 里被置回 `false`。所以 `isFolia()` 唯一会抛异常的窗口就在 `onEnable` **内部**、`enabled = true` 与适配层构建之间。`/reload` 守卫中止会在置 `true` 之前返回，`onDisable` 之后该标志已经是 `false`，这两种情况下它都返回 `false` 而不是抛异常。

`runAtLocation`、`runLaterAtLocation`、`runRepeating` 和 `awardCraftingExperience` 走同一个 `pluginOrNull()` 查找：在 FarmersDelight 不存在、尚未启用或已经禁用时都是软空操作（`runRepeating` 返回 `ApiTask.NOOP`）。只有 `enabled = true` 到适配层构建之间那个窗口会抛异常，而声明了必需依赖的附属在自己的 `onEnable` 里观察不到它。调用前仍然用 `isAvailable()` 把门。

## 给接口本身做版本

FarmersDelight 的插件版本号跟的是**内容**。**api 版本**跟的是你编译所依赖的**接口面**，两者独立演进—— 千万不要拿插件版本号来判断能不能用某个功能。

### `int apiVersion()`

返回当前运行构建的 api 接口修订号。文档化的递增策略是：单调递增；每一个**新增**面向附属接口（新的 api 类、方法、事件或 feature id）的版本 `+1`；从不回退，从不复用，纯内部重构不递增。这套方案下根本不做删除和 不兼容改动，所以按修订号 N 编译的附属，在任何大于 N 的修订上都能继续编译和链接。

当前值是 **4**。修订 4 由 FarmersDelight **1.0.2–1.0.4** 共用：1.0.2 增加了异步保存契约（`api.recipe.AsyncRecipeEditor`）；未发布的 1.0.4 开发树继续在修订 4 下追加接口面——feature id `tags`、`container-gui`、`recipe-editor`、`config-helpers`、`text` 与 `advancements`，`meal-consumed-event` 与 `station-events`，`isOwnedByCurrentRegion(Entity)` / `isOwnedByCurrentRegion(Location)` 判定，以及 `packed-storage`、`warning-throttle`、`key-locks`、`neutral-content`、`rule-registry`、`compat-ce` 六个 api 区域。修订 3 新增了 `api.visual.DisplayGroup`（分组持有封包展示实体并自动声明存活）与 `api.block.HeatSources`（按插件记录热源声明并在重载后自动重放）。修订 1 是第一个暴露 `apiVersion()` 本身的版本。比它更老的构建上这个方法不存在，调用会抛 `NoSuchMethodError`——捕获它并当作修订 0 处理：

已发布的修订序列：1.0.0 与 1.0.1 都是 **2**；1.0.2、1.0.3 与未发布的 1.0.4 开发树都是 **4**。1.0.1、1.0.3 与 1.0.4 开发树有 API 增补但未升修订号，因此不要从序列空档推断缺失的修订；只有这里列出的修订真正发布过。

```java
int version;
try {
    version = FarmersDelightApi.get().apiVersion();
} catch (NoSuchMethodError pre) {
    version = 0;
}
if (version >= 1) {
    // use revision-1 capabilities
}
```

和 `isAvailable()` 不同，它报告的是编译进去的接口面，所以在插件还在 enable 的过程中它依然有意义。

### `boolean hasFeature(String feature)`

当前构建具备指定能力时返回 true。id 一律小写、连字符分隔；参数在查表前会被 trim 并转小写，`null` 和未知 id 返回 `false`。id 一旦发布就永不移除，所以在旧构建上探测新构建才引入的 id 是安全的。

当前构建应答的完整集合：

| Feature id                    | 含义                                                                                                                                     |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `recipes`                     | 运行时配方注册，以及通用配方书 / 编辑器：`registerRecipeType`、`registerCookingPotRecipe`、`registerCuttingBoardRecipe`、`openRecipeBook`、`openRecipeEditor` |
| `item-displays`               | 纯数据包物品展示：`createItemDisplay`、`updateItemDisplay`、`removeItemDisplay`                                                                   |
| `scheduler`                   | Folia 安全的调度封装：`runAtLocation`、`runLaterAtLocation`、`runForEntity`、`runLaterForEntity`、`runLater`、`runRepeating`，以及 `isOwnedByCurrentRegion` 判定                |
| `region-task-settlement`      | `tryRunLaterAtLocation` 在派发被拒绝或 FD 在任务执行前关闭时调用退役回调 |
| `item-delivery-receipts`      | `ItemDelivery.tryGiveOrDrop` 报告玩家背包/溢出交付并在拒绝时还原部分背包写入；`ItemDelivery.tryDrop` 报告世界掉落实体是否有效 |
| `buffs`                       | 自定义 buff 注册表与 buff boss 栏渲染通道                                                                                                          |
| `buff-display-metadata`       | 每个 buff 的图标、优先级、时长/等级显示、分类和可见性元数据，可供 FD 显示后端与 HUD 占位符使用 |
| `buff-particles` | 自定义 Buff 可为图标进度条指定颜色，并按等级声明周身药水粒子颜色和出现概率 |
| `station-query`               | `com.huidu.farmersdelight.api.block`：工作站识别与只读快照                                                                                        |
| `harvest-event`               | Java 侧采收处理的 `FarmersDelightHarvestEvent`                                                                                               |
| `cook-start-event`            | 厨锅从空闲转入烹饪时的 `FarmersDelightCookStartEvent`                                                                                             |
| `buff-change-event`           | 自定义 buff 真实等级变化时的 `FarmersDelightBuffChangeEvent`                                                                                      |
| `cooking-experience-location` | `ProfessionCookingExperienceEvent` 带工作站坐标                                                                                              |
| `knife-drop-rules`            | 小刀额外掉落规则注册（`FarmersDelightKnifeDrops`）                                                                                                 |
| `compat-util`                 | `com.huidu.farmersdelight.api.util` 跨版本兼容辅助                                                                                            |
| `debug-tools`                 | `/fd debugtools` 的调试工具扩展挂点                                                                                                             |
| `villager-trades`             | 运行时村民 / 流浪商人交易注册（`FarmersDelightVillagerTrades`）                                                                                      |
| `villager-trades-options`     | 双支付物交易与商人标记：通过 `TradeOptions` 配置 `experienceReward`、`ignoreDiscounts`、`demand`                                                   |
| `durable-items`               | 耐久能力与剑解耦：`farmersdelight:durable` 物品设置 + `FarmersDelightItems.damage(...)`                                                            |
| `special-recipes`             | 程序化特殊配方注册（`registerSpecialRecipe` / `unregisterSpecialRecipe` / `specialRecipes`），支持逐配方展示类型                                          |
| `content-check`               | CraftEngine 内容存在性检查（`FarmersDelightContent`）                                                                                         |
| `common-tags`                 | 中心标签注册表：附属注册自己的 标签→物品 映射，整个family解析同一套标签（`registerCommonTags` / `unregisterCommonTags`）                                      |
| `advancement-triggers`        | 统一处理物品获得/制作/产出与食用触发的成就映射                                                                  |
| `tags`                        | 本插件使用的标签 id 常量（`FarmersDelightTags`）与只读的小刀可破坏方块查询（`KnifeMineableBlocks`）                                                        |
| `container-gui`               | `api.gui` 容器 GUI 引擎：`GuiLayout` / `GuiLayouts`、`GuiSlotGroup`、`GuiWriteBack`、`ContainerGuiKernel`、`GuiItems`                                     |
| `recipe-editor`               | `api.recipe` 的编辑器契约：`RecipeEditor`、`EditableRecipe`、`AsyncRecipeEditor` 及配方文件辅助                                                       |
| `config-helpers`              | `api.config` 的配置段读取、文件更新/改名与更新提示                                                                                                  |
| `text`                        | `api.text` 的消息与时长格式化辅助                                                                                                          |
| `advancements`                | `api.advancement` 的成就树与可用性注册                                                                                                      |
| `meal-consumed-event`         | 玩家吃完农夫乐事的料理、零食、饮品或甜点后的 `FarmersDelightMealConsumedEvent`                                                                     |
| `station-events`              | 四种内置工作站的 `FarmersDelightStationPlacedEvent` / `FarmersDelightStationBrokenEvent`                                                     |
| `packed-storage`              | 物品 `custom_data` 里的 CE 中立打包方块数据（`api.storage.PackedData` / `api.storage.PackedStorageApi`）  |
| `warning-throttle`            | `api.util.WarningThrottle`：同一功能/世界在冷却期内只告警一次                                  |
| `key-locks`                  | `api.util.KeyLocks`：按方块/位置字符串取用的有界条带锁                        |
| `neutral-content`            | `api.content.ContentId` / `BlockStateRef` 以及 content/block/item 门面的中立重载 |
| `rule-registry`              | 可注册的工作站/作物规则与配方条件（`api.rule`）                                  |
| `compat-ce`                  | CraftEngine 固定的高级访问层（`api.compat.ce`）；不属于中立契约                    |

`neutral-content`、`rule-registry`、`compat-ce` 三个 id 已存在于未发布的 1.0.4 开发树中；
按业主 2026-11-15 决定，`apiVersion()` 保持 **4**，这些增补用 feature id 跟踪，不单独升修订号。

**单构建**：游戏内配方编辑器、配方关联跳转、手持煎锅烹饪都在同一份源码里。这三项功能仍受运维开关控制
（`config.yml: recipe-editor.enabled`、`recipe-navigation.jumps`、`skillet.handheld`）。

内容加载完成后注册或移除公共标签，会自动重建依赖标签的配方和 GUI 缓存。

关心某一项能力时优先用 `hasFeature`，需要比较先后顺序时才用 `apiVersion()`。和 `apiVersion()` 一样，在 引入它之前的构建上调用 `hasFeature` 会抛 `NoSuchMethodError`，若你要兼容那种构建，第一次探测要包起来。

```java
if (FarmersDelightApi.get().hasFeature("knife-drop-rules")) {
    // register your knife drops
}
```

## 依赖 CraftEngine 的接口类型

有三个 api 类型刻意以 CraftEngine 为底层，只能被编译期带 CraftEngine 的插件使用（附属模板已经声明，并使用
`join-classpath: true`）：`api.block.CraftEngineBlockAccess`（世界/方块实体访问）、`api.util.CeItemInterop`
（CraftEngine 物品与 Bukkit stack 互转）与 `api.pack.AddonPackSections`（内容包段解析基类）。
`com.huidu.farmersdelight.api` 的其余类型公共签名都不含 CraftEngine 类型。

## PlaceholderAPI 占位符

安装 PlaceholderAPI 后，`farmersdelight` 扩展应答以下占位符：

| 占位符 | 值 |
| --- | --- |
| `%farmersdelight_buff_count%` | 玩家身上激活的自定义 buff 数量 |
| `%farmersdelight_buff_<命名空间>_<id>_<字段>%` | 单个 buff 的字段：`active`、`level`、`time`、`time_fmt`、`name`、`icon`、`priority`、`category`、`show_duration`、`show_amplifier`、`visible`（见[自定义 buff](buffs.md)） |
| `%farmersdelight_buff_hud%` | 当前页第一行纯文本 |
| `%farmersdelight_buff_hud_mini%` | 当前页第一行完整 MiniMessage 标题。先替换占位符，再解析 MiniMessage |
| `%farmersdelight_buff_hud_count%` | HUD 可见的激活 buff 总数，包含当前页未显示的项目 |
| `%farmersdelight_buff_hud_page%`、`%farmersdelight_buff_hud_pages%` | 当前页码（从 1 开始）、总页数 |
| `%farmersdelight_buff_hud_rows%` | 当前页行数 |
| `%farmersdelight_buff_hud_row_<N>%`、`%farmersdelight_buff_hud_row_<N>_mini%` | 当前页第 N 行纯文本和完整 MiniMessage 标题，行号从 1 开始 |
| `%farmersdelight_buff_hud_slot_<N>_<字段>%` | 第 N 个可见 buff，从 1 开始。可选 `id`、`icon`、`name`、`time`、`time_fmt`、`level`、`progress`、`show_duration`、`show_amplifier` |
| `%farmersdelight_api_version%` | 当前构建的 `apiVersion()` |
| `%farmersdelight_discovery_enabled%` | 配方发现开启时为 `1`，否则 `0` |
| `%farmersdelight_discovered_cooking_pot%` | 玩家已解锁的厨锅配方数 |
| `%farmersdelight_discovered_cutting_board%` | 玩家已解锁的砧板配方数 |
| `%farmersdelight_discovered_total%` | 两者之和 |

仅启用显示且 `buff-config.yml` 的 `display.backend` 为 `icon_hud`、`external` 或外部模式的别名（`betterhud`、`mythichud`、`custom-nameplates`）时发布 HUD 快照。
HUD 占位符按玩家 UUID 读取快照，适合异步求值。没有玩家、快照或对应行、槽位时，文本为空，数字为 `0`，`time_fmt` 为 `0:00`。
`slot_N` 按全部可见 buff 的优先级降序、ID 升序编号，翻页不改变编号。
例如 `%farmersdelight_buff_hud_slot_1_progress%` 返回第一个槽位的剩余进度（整数 0–100）。[自定义 buff](buffs.md) 介绍资源包和外部 BossBar 的接入方式。

原有 `buff_count` 及按 ID 读取的字段沿用原逻辑，可能在请求线程调用附属的玩家状态方法。按玩家读取这些字段时请遵循玩家线程归属。
没有在线玩家时，激活数量和已解锁配方数为 `0`，已注册 buff 的元数据仍可查询。`api_version` 与 `discovery_enabled` 无需玩家。

## `void registerAddonBlockNamespace(String namespace)`

FarmersDelight 会统计并报告 CraftEngine 方块状态的占用情况。默认这份报告只归因 FarmersDelight 自己的命名 空间；把你的命名空间注册进去，你的方块就会一并出现在报告里。BrewinAndChewin 在 `onEnable` 很早就调用了它：

```java
FarmersDelightApi.get().registerAddonBlockNamespace("brewinandchewin");
```

该调用幂等，会把参数 trim 并转小写，容忍结尾的 `:`，`null` 或处理后为空则忽略。它**没有任何玩法影响**， 纯粹是诊断用的账本。

配套的读取方法 `Set<String> addonBlockNamespaces()` 返回已注册命名空间的不可变副本（不带结尾冒号）。它是 给方块状态占用监控用的，附属基本用不到。

## 控制台消息与共享语言系统

FarmersDelight 自带 `lang/en_us.yml` 和 `lang/zh_cn.yml`，释放到 `plugins/FarmersDelight/lang/`。控制台 文案位于顶层的 `console:` 段。

### `static String consoleMessage(String key, Object... args)`

从这些语言文件里取一条控制台文案，让附属的日志输出跟随服主配置的语言，而不是写死英文。注意它是**静态** 方法，而且是**返回**字符串——它不打日志。日志器和级别由调用方决定：

```java
getLogger().info(FarmersDelightApi.consoleMessage("bac.enabled"));
getLogger().info(FarmersDelightApi.consoleMessage("bac.keg_recipes_loaded", "count", recipes.size()));
getLogger().warning(FarmersDelightApi.consoleMessage("bac.resources_release_failed", "error", e.getMessage()));
```

实现层面的解析规则：

* 键会自动加上 `console.` 前缀（除非它已经以此开头）。`"bac.enabled"` 查的是 `console.bac.enabled`。
* 查找顺序：控制台 / 默认语言，然后当前语言，然后 FarmersDelight jar 内置的对应语言文件，最后 `en_us`。
* 未知键会原样返回键本身——**包括自动加上的前缀**，所以控制台上你会看到字面量 `console.bac.enabled`。 看到这个就说明键不存在。
* `args` 是**名值成对**的：`("count", 3, "file", name)` 会替换消息里的 `{count}` 和 `{file}`。参数两两 取用，末尾多出的单个参数被忽略。值经过 `String.valueOf`，所以任何类型都行。

FarmersDelight 的 `lang/en_us.yml` 中的一段：

```yaml
console:
  bac:
    enabled: "Brewin' And Chewin' (CraftEngine addon) enabled."
    config_keys_merged: "Added {count} new setting(s) to config.yml."
```

**动手之前需要知道的限制。** 目前没有任何 api 可以注册附属自带的语言文件。BrewinAndChewin 的 `console.bac.*` 键是直接放在 FarmersDelight 的语言文件里的。第三方附属有两条诚实的路：把自己的键加进已 部署的 `plugins/FarmersDelight/lang/<locale>.yml`（放在那里的键能正常解析）并把这件事写进给服主的说明； 或者自己维护一套文案，只对确定存在的键使用 `consoleMessage`。

### `String resolveTranslations(String text, Player player)`

实例方法。把 `text` 里的 `<l10n:key>`、`<lang:key>`、`<i18n:key>` 标签解析成该玩家语言的文本（依次回退到 默认语言、再回退到原始键），其余内容——包括 MiniMessage 标记——原样保留。键会同时经过 FarmersDelight 的 语言文件和 CraftEngine 的 translations，所以附属可以在自己的 GUI 配置字符串里放本地化占位符。`player` 可为 `null`，此时使用默认语言。更完整的渲染辅助见文本一章。

## `static boolean isDebugEnabled(String category)`

当 FarmersDelight 的共享调试开关打开**且**指定分类在列表里时返回 true。按求值顺序展开的完整条件，每一条都 必须成立：

1. `FarmersDelightPlugin.getInstance() != null`。FarmersDelight 未加载时返回 `false`；与调度类调用不同，它 不会抛异常，因为它委托到的是一次普通字段读取。
2. FarmersDelight 的调试总开关是开的。它读的是 `debug` **或** `debug.enabled`——无论是老式的布尔标量 `debug: true`，还是小节写法 `debug: {enabled: true}`，任一为真即开启，两者默认都是 `false`。总开关关着 时调用会立刻返回 `false`，**根本走不到看分类那一步**——所以 `debug.categories` 里写 `*` 或 `all` 也救不 回一个关掉的总开关。
3. `category` 既不是 `null` 也不是空白串。这道检查排在总开关**之后**，且是无条件的：即使 `debug.enabled` 开着、`debug.categories` 里有 `*`，传 `null` 或纯空白的分类照样返回 `false`。不存在「不给分类就等于全部」 这种兜底。
4. 分类匹配上。`category` 先 trim 再转小写，然后 `debug.categories` 里必须含有 `*`、`all` 或这个规范化后的 串。服主那份列表在加载时也做了同样的规范化（trim、转小写、丢掉空项），所以两边的大小写和多余空格都无所谓 ——只有一个边角：列表用 `Locale.ROOT` 转小写，而你的入参用的是 JVM 默认 locale 转小写。在土耳其语默认 locale 下，含 `I` 的分类名会匹配不上。传本来就是小写的 id 就永远碰不到这个问题。

它的用意是让附属采用与 FarmersDelight 一致的控制台策略：健康启动只留一行汇总，各子系统的计数只在服主明确 要了那个分类时以 `INFO` 打出，否则走 `FINE`。两种路径都不会丢东西——把日志级别调高照样能看到。

```java
String line = FarmersDelightApi.consoleMessage("myaddon.recipes_loaded", "count", loaded);
if (FarmersDelightApi.isDebugEnabled("startup")) {
    getLogger().info(line);
} else {
    getLogger().fine(line);
}
```

启动期的普查行统一用 `startup` 分类，与 FarmersDelight 自身用法一致。分类名就是服主写在 `debug.categories` 里的字符串；FarmersDelight 内部用到的有 `startup`、`config`、`recipe` 等。

FarmersDelight 自己用到的分类有 `startup`、`reload`、`config`、`recipe`、`tags`、`resource`、`gui`、`enchant`、`interact`、`cooking_pot`、`stove`、`skillet`、`handheld`；其中 `handheld` 是手持烹饪（煎锅/烤串）的逐次诊断。写 `*` 或 `all` 打开全部分类。这些诊断行本身也遵守总开关：关闭时连消息串都不生成（`logDetail` 只在INFO 可打或 FINE 可记录时才格式化），所以默认配置下它们既不出现在控制台、也不产生格式化开销。

## 热源查询

两个实例方法让自定义的烹饪方块直接复用 FarmersDelight 配置好的热源规则，而不是自己写死方块清单：

* `boolean isHeatSource(Block block)`：该方块是否是配置中的热源（能加热厨锅的东西）。
* `boolean isConductor(Block block)`：该方块是否是配置中的导热方块，即能把下方热源的热量往上传。

FarmersDelight 未加载或 `block` 为 `null` 时都返回 `false`。

```java
public boolean isHeated(Block below) {
    FarmersDelightApi api = FarmersDelightApi.get();
    return api.isHeatSource(below) || api.isConductor(below);
}
```

读方块就是在碰世界，所以 Folia 上要从拥有该方块的区域线程调用——见调度一页。

## 其余接口面

`FarmersDelightApi` 上还有一些成员由其它章节负责，这里列出以便定位：

* 配方：`registerRecipeType`、`unregisterRecipeType`、`recipeTypes`、`recipeType`、 `registerCookingPotRecipe`、`unregisterCookingPotRecipe`、`registerCuttingBoardRecipe`、 `unregisterCuttingBoardRecipe`、`openRecipeBook`（三个重载）、`openRecipeEditor`。
* 数据包物品展示：`createItemDisplay`、`updateItemDisplay`、`removeItemDisplay`。
* 经验：`awardCraftingExperience`。
* 调度：`runAtLocation`、`runLaterAtLocation`、`runRepeating`——见调度一页。

## `@ApiStatus.NonExtendable` 在这里意味着什么

`FarmersDelightApi` 标了 `@ApiStatus.NonExtendable`，同时又是 `final` 加私有构造，所以这个注解更多是意图 声明而不是唯一屏障：不要继承，不要代理，不要自行构造，用 `get()` 拿单例。同样的注解也出现在 `ApiTask` 和 `DebugToolRegistry` 上；当它标在接口上（如 `ApiTask`）时，意思是你可以**使用**这个类型但不要去实现它—— 实现由 FarmersDelight 提供。

## 相关页面

* [快速上手](getting-started.md)
* [事件](events.md)
* [配方包总览](recipes-overview.md)
* [调度](scheduling.md)
