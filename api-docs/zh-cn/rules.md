
[简体中文](../zh-cn/rules.md)

# 可注册规则：工作站、作物与配方条件

包：`com.huidu.farmersdelight.api.rule`

这些是 FarmersDelight 会查询的只读语义规则。附属可以教 FD 识别自己的工作站、回答作物查询、给 FD
配方加条件。它们**不**把工作站的库存、GUI、方块实体持久化或执行逻辑搬进 FD。

| 类型 | 用途 |
| --- | --- |
| `StationRule` / `StationRules` | 识别自定义工作站 |
| `CropRule` / `CropRules` | 自定义作物成熟/年龄查询 |
| `RecipeCondition` / `RecipeConditions` | 可组合的 FD 配方条件 |
| `RecipeContext` | 传给条件的只读上下文 |

规则在附属 `onEnable` 注册，并在附属停用时移除。附属注册规则或条件时应优先使用带属主的重载。
`StationRules.register(plugin, rule)`、`CropRules.register(plugin, rule)` 和
`RecipeConditions.register(plugin, condition)` 会拒绝空属主、已停用属主和对应注册表内的重复 id，并在拒绝时返回
`false`。属主按 `Plugin` 实例身份记录。FarmersDelight 观察到该插件的 `PluginDisableEvent` 后，会自动移除
该插件登记的全部条目。`unregister(plugin)` 也可用于提前清理，重复调用安全，并返回实际移除的条目数。

旧的 `register(rule)` 与 `register(condition)` 重载仍然保留，用于无属主条目。无属主条目不会随插件停用自动
移除，调用方需要自行执行 `unregister(id)` 或 `clearAll()`。重复 id 默认拒绝，替换前先注销旧 id。匹配按注册
顺序。规则抛异常时，工作站/作物查询跳过该规则，配方条件按失败处理（fail closed）。规则必须线程安全且只读，
不得修改世界或库存。回调同步运行在方块或工作站所属的区域线程，附属不能直接访问其他区域拥有的状态。

## StationRule

```java
import com.huidu.farmersdelight.api.content.ContentId;
import com.huidu.farmersdelight.api.rule.StationRule;
import com.huidu.farmersdelight.api.rule.StationRules;

public final class GrillStationRule implements StationRule {
    public ContentId id() { return ContentId.parse("myaddon:grill"); }
    public boolean matches(Block block) { return /* 你的 CE 方块判断 */; }
    public String recipeTypeId() { return "myaddon:grill"; }
}

StationRules.register(new GrillStationRule());
```

`FarmersDelightBlocks.isStation`、`stationIdOf`、`stationId`、`stationRule` 会在四个内置站之后查询注册规则。
自定义站的库存、GUI 和执行仍归附属。

## CropRule

```java
public final class TomatoCropRule implements CropRule {
    public ContentId id() { return ContentId.parse("myaddon:tomato"); }
    public boolean matches(Block block) { return /* 方块 id 判断 */; }
    public boolean isHarvestReady(Block block) { return /* 你的 state 判断 */; }
    public int age(Block block) { return /* 你的 age，未知返回 -1 */; }
    public boolean resetsOnHarvest(Block block) { return true; }
}
```

`FarmersDelightCrops.isCrop`、`isHarvestReady`、`tallCropAge`、`resetsOnHarvest(Block)` 在内置作物行为之后查询规则。
生长、骨粉和方块行为仍由 CraftEngine/附属负责。

## RecipeCondition

条件在 FD 的厨锅/砧板配方匹配之后运行。`RecipeContext` 带玩家（自动工作站可能为 null）、工作站坐标、输入、
容器、砧板工具、匹配的 `recipeType` 和 `recipeId`；所有堆栈都是防御性副本。

```java
public final class NoSpectatorCondition implements RecipeCondition {
    public ContentId id() { return ContentId.parse("myaddon:no_spectator"); }
    public boolean test(RecipeContext context) {
        return context.player() == null
                || context.player().getGameMode() != GameMode.SPECTATOR;
    }
}

RecipeConditions.register(new NoSpectatorCondition());
```

砧板手动切割和发射器切割都检查配方条件，发射器上下文的玩家为 null。条件不通过不扣料。已抽中的产物全部拒收时退料，部分交付或结果未决时不得全退，人工补偿前先核对欠交物品。

全局条件可通过 `context.recipeType()` / `context.recipeId()` 或重写 `appliesTo(recipeType, recipeId)` 限定到自己的配方。本修订中条件是附加能力，
不替换 CraftEngine 匹配器，也不给第三方工作站加条件。
