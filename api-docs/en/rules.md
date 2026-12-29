
[简体中文](../zh-cn/rules.md)
# Registerable rules: stations, crops and recipe conditions

Package: `com.huidu.farmersdelight.api.rule`

These are read-only semantic rules that FarmersDelight consults. They let an addon teach FD how to
recognize its station, answer crop queries and gate FD recipe matches. They do **not** move ownership
of the station's inventory, GUI, block entity persistence or execution into FD.

| Type | Purpose |
| --- | --- |
| `StationRule` / `StationRules` | identify a custom working station |
| `CropRule` / `CropRules` | customize crop harvest/age queries |
| `RecipeCondition` / `RecipeConditions` | composable FD recipe conditions |
| `RecipeContext` | read-only context passed to conditions |

Rules are registered from the addon's `onEnable` and removed from `onDisable`. Prefer the owner-scoped
overloads when an addon registers a rule or condition. `StationRules.register(plugin, rule)`,
`CropRules.register(plugin, rule)` and `RecipeConditions.register(plugin, condition)` reject a null or
disabled plugin, reject a duplicate id in that registry and return `false` on rejection. The
same `Plugin` instance is used as the owner key. FarmersDelight removes all entries owned by a plugin
when its `PluginDisableEvent` is observed. `unregister(plugin)` is also available for early cleanup,
is idempotent and returns the number of removed entries.

The older `register(rule)` and `register(condition)` overloads remain available for unowned entries.
Those entries are not associated with a plugin and therefore require an explicit `unregister(id)` or
`clearAll()` call. Matching rules are tried in registration order. A rule that throws is skipped for
station/crop queries and rejects the recipe for conditions (fail closed). Rules must be thread-safe,
read-only and must not mutate the world or inventory. Callbacks run synchronously on the region thread
that owns the block or station, so an addon must not access state owned by another region directly.

## StationRule

```java
import com.huidu.farmersdelight.api.content.ContentId;
import com.huidu.farmersdelight.api.rule.StationRule;
import com.huidu.farmersdelight.api.rule.StationRules;

public final class GrillStationRule implements StationRule {
    public ContentId id() { return ContentId.parse("myaddon:grill"); }
    public boolean matches(Block block) { return /* your CE block check */; }
    public String recipeTypeId() { return "myaddon:grill"; }
}

StationRules.register(new GrillStationRule());
```

`FarmersDelightBlocks.isStation`, `stationIdOf`, `stationId` and `stationRule` consult registered
rules after the four built-in stations. A custom station still owns its inventory, GUI and execution.

## CropRule

```java
public final class TomatoCropRule implements CropRule {
    public ContentId id() { return ContentId.parse("myaddon:tomato"); }
    public boolean matches(Block block) { return /* block id check */; }
    public boolean isHarvestReady(Block block) { return /* your state check */; }
    public int age(Block block) { return /* your age, or -1 */; }
    public boolean resetsOnHarvest(Block block) { return true; }
}
```

`FarmersDelightCrops.isCrop`, `isHarvestReady`, `tallCropAge` and `resetsOnHarvest(Block)` consult
registered rules after the built-in crop behaviours. Growth, bonemeal and block behaviour stay in
CraftEngine/the addon.

## RecipeCondition

Conditions run after FD's cooking-pot/cutting-board recipe match. `RecipeContext` carries the player
(possibly null for automated stations), station location, inputs, container, cutting tool, matched
`recipeType` and `recipeId`; all stacks are defensive copies.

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

The cutting board checks conditions for manual cuts and dispenser cuts. Dispenser context has a null player. A failed condition leaves the input untouched. If every rolled output is refused, the input is restored. Partial delivery or an uncertain result precludes a full refund. Review outstanding items before manual compensation.

Scope a global condition to your own recipes with `context.recipeType()` / `context.recipeId()`.
Override `appliesTo(recipeType, recipeId)` to skip unrelated recipes; the default applies to every
FD recipe path. Conditions are additive in this revision; they do not replace CraftEngine matchers
or add conditions to third-party stations.
