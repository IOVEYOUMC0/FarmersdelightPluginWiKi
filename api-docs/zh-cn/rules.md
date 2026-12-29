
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

规则在附属 `onEnable` 注册、`onDisable` 反注册。重复 id 默认拒绝；替换前先 `unregister(id)`。
匹配按注册顺序；规则抛异常时工作站/作物查询跳过该规则，配方条件按失败处理（fail closed）。
规则必须线程安全、不得改世界；回调在方块/工作站所属区域线程执行。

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
