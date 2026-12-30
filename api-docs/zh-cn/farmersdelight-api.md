---
icon: rectangle-api
---

[English](../en/farmersdelight-api.md)

# FarmersDelightApi：唯一入口

`com.huidu.farmersdelight.api.FarmersDelightApi` 是面向附属的唯一入口。它是 `final` 类、私有构造，通过静态方法取得：

```java
FarmersDelightApi api = FarmersDelightApi.get();
```

`get()` 返回一个进程级单例。它永远不会返回 `null`，在 FarmersDelight 尚未 enable 时调用也是安全的——这个 实例的存在与插件生命周期无关。**不**安全的是在那之前调用具体的服务方法，这正是 `isAvailable()` 的用途。

这个类里有两类成员：实例方法（`api.someCall(...)`）和两个静态方法 （`FarmersDelightApi.consoleMessage(...)`、`FarmersDelightApi.isDebugEnabled(...)`）。这个区分只是写法上的 差别，没有语义含义，照着你要调用的签名写即可。

## 可用性

### `boolean isAvailable()`

当 FarmersDelight 插件实例存在且已启用时返回 `true`。`onLoad` 首次引用新接口前先检查所需能力。`onEnable` 再次检查能力，并在调用运行时服务前确认 `isAvailable()`。硬依赖缺失时应停用附属。

```java
if (!FarmersDelightApi.get().isAvailable()) {
    getServer().getPluginManager().disablePlugin(this);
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

插件版本遵循 SemVer，当前开发版为 **`1.1.0-beta.2`**。主版本用于破坏性变更，次版本用于向后兼容的功能与公共 API 扩展，修订版本用于兼容性修复。预发布后缀统一使用 `-alpha.N`、`-beta.N`、`-rc.N`。构建号和提交短码单独记录，管理员可以用 [`/fd version`](../../server-guide/zh-cn/commands.md) 查看。

### `int apiVersion()`

当前 FD API 修订号为 **4**。修订号只能确定接口的大致范围。同一修订号下，不同插件版本及不同提交支持的能力仍可能不同。对使用的每一项能力都应调用 `hasFeature`，这也适用于第三方分支。

| 插件版本 | API 修订号 | 状态 |
| --- | --- | --- |
| `1.0.0`、`1.0.1` | 2 | 已发布版本 |
| `1.0.2`、`1.0.3` | 4 | 已发布版本。`1.0.2` 引入 `AsyncRecipeEditor` |
| `1.0.4` | 4 | 较早的未发布开发版本，能力随提交变化 |
| `1.1.0-beta.1` | 4 | 较早的预发布开发版 |
| `1.1.0-beta.2` | 4 | 当前预发布版。HUD 元数据、粒子、交付回执及区域调度等能力需逐项探测 |

开发过程中的修订 3 引入 `DisplayGroup` 和 `HeatSources`，修订 1 引入 `apiVersion()`。修订号的间隔不代表缺失的正式发布版。更早的构建没有 `apiVersion()` 时，可捕获 `NoSuchMethodError` 并按修订 0 处理。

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
| `item-delivery-receipts` | `ItemDelivery.tryGiveOrDrop` 和 `tryDrop` 仅在返回 `false` 时允许全退。当前构建在部分合入遇到槽位冲突时保留现场，将未交付差额记入 `station-drop-recovery/`，返回 `true`。较早提供此能力的构建没有三态接口。 |
| `item-delivery-outcomes` | 先检查此能力，再在玩家和目标位置的属主线程调用 `ItemDelivery.giveOrDropWithReceipt(player, at, stack)`。仅 `ACCEPTED` 表示完整交付，可触发成功反馈。仅 `REFUSED` 可退款。`UNKNOWN` 由 FD 负责记录待核查内容，调用方不得再次归档或重发。旧构建的布尔回执仅供判断能否退款。 |
| `item-delivery-archive` | 在掉落位置的属主区域调用 `ItemDelivery.spawn(world, at, stack, velocity)` 可取得三态回执，速度为 null 时自然散落。调用方负责对 `UNKNOWN` 留档，不得重放。 `ItemDelivery.archive(Location at, UUID player, ItemStack item)` 记录待人工核查的物品，玩家可为 null。`ItemDelivery.settleHandheld(Player player, PlayerInventory source, int slot, ItemStack before, ItemStack output, boolean paid)` 结算一份手持产物。传入原槽位和扣料前快照，仅已预扣一份时将 `paid` 设为 true。只有完整交付返回 true，拒收按槽补偿，冲突内部留档。调用者不得再次退款或自动重放归档。 |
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
| `runtime-stats` | `FarmersDelightRuntimeStats` 提供运行概览、采样、各世界厨锅数和展示统计 |
| `gameplay-stats` | `FarmersDelightStatistics` 提供可选的玩家与全服计数、排行榜和附属注册 |
| `stats-batch` | 一次读取多项玩家或全服累计值 |
| `stats-catalog` | 查询指标说明、注册自定义指标和成组注册全服指标 |
| `stats-change-event` | 订阅已接受的统计增量 `StatisticChangeEvent` |
| `stats-cached-top` | 通过 `cachedTop` 读取供展示的排行榜快照 |
| `debug-tools`                 | `/fd debugtools` 的调试工具扩展挂点                                                                                                             |
| `addon-stats-snapshot` | 读取已注册附属调试扩展提供的、与玩家无关的全局计数 |
| `villager-trades`             | 运行时村民 / 流浪商人交易注册（`FarmersDelightVillagerTrades`）                                                                                      |
| `villager-trades-options`     | 双支付物交易与商人标记：通过 `TradeOptions` 配置 `experienceReward`、`ignoreDiscounts`、`demand`                                                   |
| `owned-addon-registrations` | 按插件实例注册村民交易（含 `TradeOptions` 重载）和刀具掉落。更新或在停用时撤销注册须传入同一插件实例。旧重载管理无所有者条目。撤销交易只影响后续报价选择。 |
| `addon-descriptions` | 向 `/fd version` 声明附属所需的最低 FD 修订号和能力。 |
| `font-components` | `FarmersDelightText` 支持小数偏移、偏移组件和按行列取图标。 |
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
| `food-information` | 按插件登记食物、类别与效果描述，按效果或工作站反查食物 |
| `ingredient-protection` | 附属可声明禁止自动选取的物品 ID |
| `recipe-planning` | 附属可声明适用于材料规划的确定性配方产出 |

### 食物信息与自动选料保护

各项能力应分别探测。只检查 API 修订号 4 无法确认这些新能力是否可用。下例描述 50% 概率的 1 级暖身效果，持续 30 秒。实际物品及其食用行为由附属实现。

```java
import com.huidu.farmersdelight.api.FarmersDelightApi;
import com.huidu.farmersdelight.api.food.FoodEffectInfo;
import com.huidu.farmersdelight.api.food.FoodProfile;
import com.huidu.farmersdelight.api.food.FoodRegistry;
import java.util.List;
import org.bukkit.plugin.java.JavaPlugin;

public final class Bakery extends JavaPlugin {
    @Override public void onEnable() {
        if (!FarmersDelightApi.get().hasFeature("food-information")) return;
        FoodRegistry.registerCategory(this, new FoodRegistry.Category("bakery:buns", "面包"));
        FoodRegistry.registerEffect(this, new FoodRegistry.Effect("bakery:warm",
                FoodRegistry.Kind.BENEFICIAL, "暖身", "帮助保持体温", "minecraft:blaze_powder"));
        FoodRegistry.register(this, FoodProfile.describe("bakery:bun", "bakery:buns", null,
                List.of(new FoodEffectInfo("bakery:warm", 1, 600, 0.5, false))));
    }
}
```

请使用完整 ID。同一插件实例可替换自己的声明，其他插件占用同一 ID 时注册返回 `false`。`FoodRegistry.unregister(this)` 会移除该插件的三类声明，停用插件时 FD 也会自动清理。名称与说明按字面量处理，效果等级从 1 开始，持续时间以 tick 为单位，−1 表示无限。触发概率为 0 到 1，null 表示未知或继承。

只要物品信息、食物图鉴或效果浏览任一模块开启，FD 就会在登记或内容变化后分批重建。`FoodRegistry.ready()` 为 false 时请稍后重试，切勿阻塞服务端线程。可用 `find("bakery:bun")`、`foods()`、`categories()`、`effects()`、`byEffect("bakery:warm")` 或 `byStation("farmersdelight:cooking_pot")` 查询，后两项返回食物 ID。不可变快照不含玩家数据。显示配方前仍需检查该玩家的解锁状态和权限。

FD 优先读取成品组件，缺失时用 CE 静态食物定义补全。饱和度为饥饿值上限生效前的恢复点数，食用时间以秒计。FD 读取实际使用剩余物和已配置的效果映射。对于 CE 食用事件，FD 能识别直接声明或来自同一文件中一层静态模板的舒适、滋养和 `potion_effect`，包括 `random() < 0.3` 这样的单一概率条件。复杂脚本、跨文件模板或无法确认的效果会显示为条件效果。索引构建不会执行函数或对表达式求值。

食用后解除的状态使用单独的 ID。例如 `byEffect("farmersdelight:remove/minecraft/poison")` 返回能解除中毒的食物，`byEffect("minecraft:poison")` 返回会施加中毒的食物。`farmersdelight:clear_effects` 表示清除全部状态效果，`farmersdelight:teleport_randomly` 表示尝试随机传送。

附属可覆盖已知字段，同一效果 ID 的声明会替换自动识别结果，同一声明内的独立概率效果均保留。服主显式配置优先级最高，指定效果列表会整体替换原效果，空列表表示清空。

启用 `ingredient-protection.enabled` 时，附属可调用 `com.huidu.farmersdelight.api.recipe.IngredientProtection.register(this, "bakery:keepsake")` 保护指定物品。可通过 `unregister(this)` 提前移除，停用时 FD 也会释放声明。

### `FarmersDelightAddons` / `FarmersDelightText`

在 `onEnable` 确认运行条件后调用 `FarmersDelightAddons.register`。报告以插件实例为标识，从插件元数据读取名称和版本。同一实例重复注册会替换声明。用 `description(owner)` 查询、`unregister(owner)` 撤销，停用时 FD 也会清理。无声明的附属显示兼容性未知。注册只用于报告，附属仍需自行检查启动条件。

声明应与附属实际检查的条件一致。[管理员版本报告](../../server-guide/zh-cn/commands.md)先检查最低修订号，再检查所需能力。列表最多展示一项缺失的能力 ID，复制诊断信息时省略该 ID。`/fd stats doctor` 对已启用并注册的附属使用相同的统计口径。

```java
import com.huidu.farmersdelight.api.FarmersDelightApi;
import com.huidu.farmersdelight.api.addon.FarmersDelightAddons;
import java.util.Set;
import org.bukkit.plugin.java.JavaPlugin;

public final class ExampleAddon extends JavaPlugin {
    @Override
    public void onEnable() {
        var api = FarmersDelightApi.get();
        int minimumRevision = 4;
        var required = Set.of("compat-ce", "item-delivery-receipts", "owned-addon-registrations");
        if (!api.isAvailable() || api.apiVersion() < minimumRevision || !required.stream().allMatch(api::hasFeature)) {
            getServer().getPluginManager().disablePlugin(this);
            return;
        }
        if (api.hasFeature("addon-descriptions")) {
            FarmersDelightAddons.register(this, minimumRevision, required);
        }
    }
}
```

`FarmersDelightText.shift(-1.25)` 返回 MiniMessage，`offset(-1.25)` 返回组件。CE 现代偏移字体支持百分之一像素，整数模式取最近的像素。`glyph("myaddon:panel", 1, 2)` 按从零开始的行列取图标，缺失时返回空组件。`resolveGlyphs` 接受 `<shift:-1.25>`、`<offset:-1.25>`、`<image:myaddon:panel:1:2>` 和 `<glyph:myaddon:panel:1:2>`。使用新重载前探测 `font-components`。

### 当前附属依赖

五个硬依赖 FD 的附属以 `1.1.0-beta.2` 的 API 制品为编译目标。它们与 FDAddonTemplate 在运行时都要求 **API 修订号至少为 4**，且同时具有 `compat-ce`、`item-delivery-receipts` 和 `owned-addon-registrations` 三项能力。下表列出各开发版本的额外要求。

| 附属 | 版本 | 运行时 FD 要求 |
| --- | --- | --- |
| BrewinAndChewin | `1.1.0-beta.2` | 共同最低要求，另需 `item-delivery-archive` |
| CrabbersDelight | `1.0.3-beta.2` | 共同最低要求 |
| FruitsDelight | `0.1.0-beta.2` | 共同最低要求 |
| BarbequesDelight | `1.0.3-beta.2` | 共同最低要求，另需 `region-task-settlement` 和 `item-delivery-archive` |
| EndsDelight | `1.0.5-beta.2` | 共同最低要求，另需 `region-task-settlement` |
| VillagersDelight | `0.2.0-beta.2` | 必需 CraftEngine，FD 为可选依赖。可注册声明时填修订号 0，所需能力为空 |
| FDAddonTemplate | `1.2.0` | 共同最低要求，见[源码锁定与本地构建](getting-started.md) |

能力探测只确认所需的 FD API 可用。服主仍需核对 CraftEngine、服务端及 Java 版本。一个附属可以提供零个或多个统计入口，具体 ID 可用 `/fd stats addon` 查看。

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

## 运行状态与玩法统计

两个入口都在 `com.huidu.farmersdelight.api.statistics`。先在 FD 启用后用 `hasFeature` 分别检查能力。同为 API 4 的旧构建未必有这些类。要兼容旧构建，请把引用新类型的代码放在能力检查通过后才加载的类中。

### 读运行状态

```java
if (FarmersDelightApi.get().hasFeature("runtime-stats")) {
    FarmersDelightRuntimeStats.overview().ifPresent(snapshot ->
        getLogger().info("活跃方块 " + snapshot.activeBlocks()
                + "，等待任务 " + snapshot.async().queued()));
}
```

`overview()` 可定期读取。队列与活跃数分别采样，异步运行数是估算值。`cookingPots(worldId)` 只统计已追踪的厨锅，世界卸载后可为零。`displays()` 返回虚拟展示数量和发包计数。服务不可用时返回空值。

`profile()` 按需取得当前或最近一次采样，不会启动采样。`IDLE` 表示尚未开始，`RECORDING` 表示采样中，`COMPLETE` 表示已有结果。耗时单位为纳秒，P50、P95、P99 覆盖最近最多 4,096 次调用。调度与不同功能的计时可能重叠，不能相加估算 MSPT。

### 读累计值和排行榜

```java
var stats = FarmersDelightStatistics.get();
if (stats.enabled()) {
    String taken = "farmersdelight:cooking_pot_taken";
    stats.getAsync(playerId, taken).thenAccept(total -> getLogger().info("已取餐 " + total));
    stats.getGlobalAsync("farmersdelight:cooking_pot").thenAccept(total ->
        getLogger().info("全服制成 " + total));
    stats.top(taken, 10).thenAccept(rows -> rows.forEach((id, amount) ->
        getLogger().info(id + " " + amount)));
}
```

示例中的 `playerId` 是 UUID，可查离线玩家。同步 `get(playerId, key)` 和 `getGlobal(key)` 返回 `OptionalLong`。缓存未命中时会请求加载，首次可能为空。停用、无效指标和不支持的范围也返回空。需要确定结果时用异步接口，处理异常完成，避免在游戏线程或统计线程调用 `join()`。命中缓存时回调可能在调用线程直接执行。异步查询会把回调与 SQLite 写线程隔离，访问玩家或世界前请切回归属线程。

`keys()` 列出内置及已注册指标，`supportsPlayers(key)` 检查是否有玩家归属。`ready()` 表示存储已初始化，单条数据仍可能需要加载。可把明细 ID 放在键之后，如 `getAsync(playerId, taken, "farmersdelight:beef_stew")` 或 `top(taken, "farmersdelight:beef_stew", 10)`。排行榜按数量降序、同分按 UUID 文本排序，最多 100 条。同一指标和明细会共享榜单。玩家计数变化后，再次调用 `top` 会先写入增量再查榜。累计数据的范围和占位符见[玩法统计与占位符](../../server-guide/zh-cn/statistics.md)。

### 批量查询和指标说明

先用 `hasFeature` 检查对应能力。计分板可用 `stats-batch` 一次读取多项总数，`stats-cached-top` 提供最近一次完整榜单。

```java
var stats = FarmersDelightStatistics.get();
var keys = java.util.List.of("farmersdelight:cooking_pot_taken", "farmersdelight:food_consumed");
stats.getManyAsync(playerId, keys).thenAccept(values -> getLogger().info(values.toString()));
stats.getGlobalManyAsync(keys).thenAccept(values -> getLogger().info(values.toString()));
var ranking = stats.cachedTop(keys.getFirst(), "");
```

每批最多传 64 个键，重复键按首次出现去重，返回不可变有序映射。只读累计总数。未知键、玩家查询中含全服专用键或超限会使整批异常完成。缓存未命中时一条 SQL 读取同一批数据，再合并待写入增量。展示榜首次读取可能为空，数据变化后按需刷新，间隔至少 5 秒。需要最新结果时用 `top`。

`stats-catalog` 提供 `catalog()` 和 `info(key)`，可查看指标分类、计量单位、明细类型和玩家归属。名称用提供者的 `nameKey()` 解析，缺少翻译时用指标 ID。经验单位 `MILLI_XP` 是基础经验的千分之一，`MILLIBUCKET` 是 mB。使用 `registerMetric(owner, info)` 自定义指标说明。多个全服计数可用 `FarmersDelightStatistics.registerGlobals(this, java.util.List.of("baker:bread", "baker:cakes"))` 一次注册，任意键冲突整组失败。

### 订阅统计变更

检查 `stats-change-event` 后，在独立监听器中处理 `com.huidu.farmersdelight.api.event.StatisticChangeEvent`。

```java
@EventHandler
public void onChange(StatisticChangeEvent event) {
    if (!"farmersdelight:cooking_pot_taken".equals(event.getKey())) return;
    getLogger().info(event.getDetail() + " +" + event.getIncrement());
}
```

每次接受增量最多通知一次。个人与全服、总数与明细不会重复通知。`getPlayerId()` 可为空，缺少明细时返回空字符串。通知不可取消，在下一刻由 Paper 主线程或 Folia 全局线程派发。访问实体前切回归属线程，避免监听器写回同一指标。停用或调度失败时可能跳过通知。事件只表示内存收到了增量，不能用于确认落盘或发奖。

### 上报附属产量

```java
// 插件名为 Baker。在 onEnable 中注册一次，保存返回的句柄。
var bread = FarmersDelightStatistics.get().register(this, "baker:bread");
// 成功交付两块面包后调用一次。
boolean accepted = bread.record(playerId, "minecraft:bread", 2);
```

键的命名空间必须是插件名的小写形式。同名注册会失败。玩家增量同时计入全服，带明细的增量也会计入总量，避免再报一遍。无玩家时传 `null`。只需要全服的附属也可用 `registerGlobal(plugin, key)` 获取 `BiConsumer<String, Long>`，无明细传空串。这种便捷写法不提供接收回执。

统计关闭时仍可注册，重新开启后原句柄可用。`record` 返回 true 表示正数增量进入内存。数据库长期不可用且缓冲已满时会拒绝新键。需要提前注销时调用 `close()`，插件停用时 FD 也会自动注销。注销不删除历史数据。

## PlaceholderAPI 占位符

安装 PlaceholderAPI 后，`farmersdelight` 扩展应答以下占位符：

| 占位符 | 值 |
| --- | --- |
| `%farmersdelight_collection_state%` | 图鉴开启时返回品尝记录状态。只有 `ready` 表示载入成功 |
| `%farmersdelight_collection_eaten%`、`%farmersdelight_collection_total%`、`%farmersdelight_collection_progress%` | 个人已品尝种类、有效总数和整数百分比。无可用快照时返回 `-`。可按命名空间限定，例如 `%farmersdelight_collection_progress\|farmersdelight%` |
| `%farmersdelight_tracking_active%`、`%farmersdelight_tracking_recipe%`、`%farmersdelight_tracking_amount%` | 最近有效的追踪快照是否存在、配方 ID 和成品目标数量 |
| `%farmersdelight_tracking_progress%`、`%farmersdelight_tracking_missing%`、`%farmersdelight_tracking_ready%` | 材料分配百分比、缺口和是否备齐。估算路线不能确认备齐。仅访问已发布快照 |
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
