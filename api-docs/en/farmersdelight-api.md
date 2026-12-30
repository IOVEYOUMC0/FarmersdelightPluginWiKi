
[简体中文](../zh-cn/farmersdelight-api.md)
# FarmersDelightApi — the entry point

`com.huidu.farmersdelight.api.FarmersDelightApi` is the single addon-facing entry point. It is
`final`, has a private constructor, and is obtained through a static accessor:

```java
FarmersDelightApi api = FarmersDelightApi.get();
```

`get()` returns a process-wide singleton. It never returns `null`, and it is safe to call before
FarmersDelight has enabled — the instance exists independently of the plugin's lifecycle. What is *not* safe
before enable is calling the service methods, which is what `isAvailable()` is for.

The class holds two kinds of members: instance methods (`api.someCall(...)`) and two statics
(`FarmersDelightApi.consoleMessage(...)`, `FarmersDelightApi.isDebugEnabled(...)`). The distinction is
mechanical, not semantic — just match the signature you are calling.

## Availability

### `boolean isAvailable()`

Returns true when FarmersDelight has an enabled plugin instance. Probe required API features before referencing their classes in `onLoad`. In `onEnable`, check again and verify `isAvailable()` before calling runtime services. For a required integration, disable your plugin if the check fails.

```java
if (!FarmersDelightApi.get().isAvailable()) {
    getServer().getPluginManager().disablePlugin(this);
    return;
}
```

BrewinAndChewin does the same: its `onEnable` opens with its own hot-reload guard and then gates on
`isAvailable()` before anything else, calling `disablePlugin(this)` when the check fails — a half-enabled
addon is worse than a disabled one. A required dependency only guarantees that FarmersDelight was loaded
first, not that its enable *succeeded*, which is exactly why the gate is there. Dependencies are declared in
`paper-plugin.yml` under `dependencies.server` (`CraftEngine` and `FarmersDelight`, both `required: true`);
`depend` and `softdepend` are not used.

Several api methods already no-op internally when this is false (`registerCookingPotRecipe`,
`registerCuttingBoardRecipe`, `createItemDisplay` and friends check it themselves), but the check is cheap and
silent failure is worse than an explicit early return. The scheduling entry points are the exception to the
"no-op" rule: they drop the task silently, and only the window between `enabled = true` and the adapter being
built throws (see the scheduling page).

### `boolean isFolia()`

True when FarmersDelight's scheduler adapter detected a Folia server. Use it only when you need to branch on
threading model; the scheduling helpers already do the right thing on both.

**It can throw during FarmersDelight's own startup.** The implementation resolves the plugin through
`PluginAccess.pluginOrNull()` and is `plugin != null && plugin.scheduler().isFolia()`. `scheduler()` throws
`IllegalStateException("Scheduler is not available")` whenever the adapter field is `null`. `pluginOrNull()`
returns the instance only while FarmersDelight is loaded **and** enabled: the enabled flag is set `true` near
the top of `onEnable`, a few statements before the adapter is constructed, and cleared again in `onDisable`.
So the one window where `isFolia()` throws is *inside* `onEnable`, between `enabled = true` and the adapter's
construction. A `/reload`-guard abort returns before `enabled` is set, and after `onDisable` the flag is
already `false`, so both of those make it return `false` instead of throwing.

`runAtLocation`, `runLaterAtLocation`, `runRepeating` and `awardCraftingExperience` resolve the plugin through
the same `pluginOrNull()` lookup: they are soft no-ops (`runRepeating` returns `ApiTask.NOOP`) whenever
FarmersDelight is absent, not yet enabled, or already disabled. Only the `enabled = true` →
adapter-construction gap can throw, and an addon that declares a required dependency cannot observe it from its
own `onEnable`. Gate on `isAvailable()` before calling any of them.

## Versioning the surface

The plugin version follows SemVer. The development build is **`1.1.0-beta.2`**. The major number covers breaking changes, the minor number covers compatible features and public API additions, and the patch number covers compatible fixes. A prerelease uses `-alpha.N`, `-beta.N` or `-rc.N`. Build number and commit are separate metadata. Admins can inspect them with [`/fd version`](../../server-guide/en/commands.md).

### `int apiVersion()`

The current FD API revision is **4**. A revision is a broad compatibility check. Several plugin versions can share a revision while exposing different features. Call `hasFeature` for each capability you rely on, including when running against a fork.

| Plugin version | API revision | Status |
| --- | --- | --- |
| `1.0.0` and `1.0.1` | 2 | Published versions |
| `1.0.2` and `1.0.3` | 4 | Published versions. `1.0.2` introduced `AsyncRecipeEditor` |
| `1.0.4` | 4 | Earlier unreleased development line. Its feature set varies by commit |
| `1.1.0-beta.1` | 4 | Earlier prerelease development build |
| `1.1.0-beta.2` | 4 | Current prerelease. Check features for HUD metadata, particles, delivery receipts and region scheduling |

Revision 3 introduced `DisplayGroup` and `HeatSources` during development. Revision 1 introduced `apiVersion()`. Neither gap implies a missing published plugin version. For older builds without `apiVersion()`, handle `NoSuchMethodError` as revision 0.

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

Unlike `isAvailable()`, this reports the compiled-in surface, so it stays meaningful while the plugin is still
enabling.

### `boolean hasFeature(String feature)`

True when the running build exposes the named capability. Ids are lowercase and hyphenated; the argument is
trimmed and lowercased before lookup, and `null` or unknown ids return `false`. Ids are never removed once
published, so probing an id that a newer build introduces is safe on an older one.

The complete set answered by the current build:

| Feature id | Covers |
| --- | --- |
| `recipes` | Runtime recipe registration plus the generic recipe book and editor: `registerRecipeType`, `registerCookingPotRecipe`, `registerCuttingBoardRecipe`, `openRecipeBook`, `openRecipeEditor` |
| `item-displays` | Packet-only item displays: `createItemDisplay`, `updateItemDisplay`, `removeItemDisplay` |
| `scheduler` | Folia-safe scheduling helpers: `runAtLocation`, `runLaterAtLocation`, `runForEntity`, `runLaterForEntity`, `runLater`, `runRepeating`, plus the `isOwnedByCurrentRegion` predicates |
| `region-task-settlement` | `tryRunLaterAtLocation` accepts a retirement callback for rejected dispatch or FD shutdown before execution |
| `item-delivery-receipts` | Only `false` from `ItemDelivery.tryGiveOrDrop` or `tryDrop` permits a full refund. Current builds preserve conflicting slots after a partial insertion, record the undelivered remainder in `station-drop-recovery/` and return `true`. Early builds with this feature lack the three-way receipts. |
| `item-delivery-outcomes` | Check this feature before calling `ItemDelivery.giveOrDropWithReceipt(player, at, stack)` on the owner thread. Only `ACCEPTED` confirms a full delivery and allows success feedback. Only `REFUSED` allows a refund. On `UNKNOWN`, FD already handles recovery logging. Never archive or replay the same stack again. Older builds only expose the Boolean refund decision. |
| `item-delivery-archive` | Call `ItemDelivery.spawn(world, at, stack, velocity)` on the owning region. Null velocity uses natural scatter. The caller handles `ACCEPTED`, `REFUSED` and `UNKNOWN` and must archive `UNKNOWN` without replay. `ItemDelivery.archive(Location at, UUID player, ItemStack item)` records an outstanding stack for manual review. The player may be null. `ItemDelivery.settleHandheld(Player player, PlayerInventory source, int slot, ItemStack before, ItemStack output, boolean paid)` settles one serving. Pass the original slot and a pre-debit snapshot. Set `paid` only if one ingredient was reserved. Only complete delivery returns true. It handles refusal and records conflicts internally. Never refund again or automatically replay a recovery entry. |
| `buffs` | The custom buff registry and the buff bossbar render channels |
| `buff-display-metadata` | Per-buff icon, priority, duration/amplifier visibility, category and visibility metadata for FD display backends and HUD placeholders |
| `buff-particles` | Custom buffs can set the icon HUD meter color and provide an ambient particle color and probability per level |
| `station-query` | `com.huidu.farmersdelight.api.block`: station identification and read-only snapshots |
| `harvest-event` | `FarmersDelightHarvestEvent` for the Java-side harvest handlers |
| `cook-start-event` | `FarmersDelightCookStartEvent` on the cooking pot's idle-to-cooking transition |
| `buff-change-event` | `FarmersDelightBuffChangeEvent` on real custom-buff level transitions |
| `cooking-experience-location` | `ProfessionCookingExperienceEvent` carries the station location |
| `knife-drop-rules` | Knife extra-drop rule registration (`FarmersDelightKnifeDrops`) |
| `compat-util` | `com.huidu.farmersdelight.api.util` cross-version compatibility helpers |
| `runtime-stats` | `FarmersDelightRuntimeStats` provides runtime metrics, profiling, per-world pot counts and displays |
| `gameplay-stats` | `FarmersDelightStatistics` provides optional player and global counters, rankings and addon registration |
| `stats-batch` | Read multiple player or global totals in one snapshot |
| `stats-catalog` | Inspect metric descriptions, register custom metrics and register global counters together |
| `stats-change-event` | Listen for accepted increments via `StatisticChangeEvent` |
| `stats-cached-top` | Poll a leaderboard snapshot with `cachedTop` |
| `debug-tools` | Debug tool extension hooks for `/fd debugtools` |
| `addon-stats-snapshot` | Read player-independent global counters from registered addon debug extensions |
| `villager-trades` | Runtime villager / wandering-trader trade registration (`FarmersDelightVillagerTrades`) |
| `villager-trades-options` | Two-ingredient trades and merchant flags through `TradeOptions` (`experienceReward`, `ignoreDiscounts`, `demand`) |
| `owned-addon-registrations` | Plugin-owned villager trades (including `TradeOptions` overloads) and knife drop rules. Pass the same plugin instance to update a registration or withdraw it during disable. Legacy overloads manage unowned entries. Trade withdrawal only affects future offer selection. |
| `addon-descriptions` | Declare the minimum FD revision and the capabilities your addon requires for `/fd version`. |
| `font-components` | Fractional offsets, offset components and zero-based image cells in `FarmersDelightText`. |
| `durable-items` | Durability decoupled from the sword: the `farmersdelight:durable` item setting plus `FarmersDelightItems.damage(...)` |
| `special-recipes` | Programmatic special-recipe registration (`registerSpecialRecipe` / `unregisterSpecialRecipe` / `specialRecipes`) with per-recipe display types |
| `content-check` | CraftEngine content existence checks (`FarmersDelightContent`) |
| `common-tags` | Central tag registry: addons register their tag→item mappings so the whole family resolves the same tags (`registerCommonTags` / `unregisterCommonTags`) |
| `advancement-triggers` | Shared obtain/craft/produce and consume advancement item triggers |
| `tags` | Tag id constants (`FarmersDelightTags`) and the read-only knife-mineable block query (`KnifeMineableBlocks`) |
| `container-gui` | The `api.gui` container GUI engine: `GuiLayout` / `GuiLayouts`, `GuiSlotGroup`, `GuiWriteBack`, `ContainerGuiKernel`, `GuiItems` |
| `recipe-editor` | The editor contract in `api.recipe`: `RecipeEditor`, `EditableRecipe`, `AsyncRecipeEditor` and the recipe file helpers |
| `config-helpers` | `api.config` section reading, file update/rename and update notices |
| `text` | `api.text` message and duration formatting helpers |
| `advancements` | `api.advancement` advancement tree and availability registration |
| `meal-consumed-event` | `FarmersDelightMealConsumedEvent` after a player finishes a FarmersDelight meal, snack, drink or sweet |
| `station-events` | `FarmersDelightStationPlacedEvent` / `FarmersDelightStationBrokenEvent` for the four built-in stations |
| `packed-storage` | CE-neutral packed block data in an item's `custom_data` (`api.storage.PackedData`, `api.storage.PackedStorageApi`) |
| `warning-throttle` | `api.util.WarningThrottle` for one console warning per feature and world inside a cooldown |
| `key-locks` | `api.util.KeyLocks`: bounded striped monitors keyed by a block/position string |
| `neutral-content` | `api.content.ContentId` / `BlockStateRef` and the neutral overloads on content/block/item facades |
| `rule-registry` | Registerable station/crop rules and recipe conditions (`api.rule`) |
| `compat-ce` | CraftEngine-pinned advanced access (`api.compat.ce`); not part of the neutral contract |
| `food-information` | Owner-scoped food, category and effect metadata with reverse lookup by effect or station |
| `ingredient-protection` | Addons can protect item IDs against automatic ingredient selection |
| `recipe-planning` | Addons can explicitly declare deterministic production for planning |

### Food information and ingredient protection

Check each feature independently. Revision 4 alone cannot guarantee these additions. The following registration describes a 50% chance of level 1 for 30 seconds. The addon supplies the actual item and behavior.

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
        FoodRegistry.registerCategory(this, new FoodRegistry.Category("bakery:buns", "Buns"));
        FoodRegistry.registerEffect(this, new FoodRegistry.Effect("bakery:warm",
                FoodRegistry.Kind.BENEFICIAL, "Warm", "Keeps you warm", "minecraft:blaze_powder"));
        FoodRegistry.register(this, FoodProfile.describe("bakery:bun", "bakery:buns", null,
                List.of(new FoodEffectInfo("bakery:warm", 1, 600, 0.5, false))));
    }
}
```

Use full IDs. The same plugin instance can replace its own declarations. Another owner gets `false` on collision. `FoodRegistry.unregister(this)` removes all three kinds. FD also clears them on disable. Names and descriptions are literal. Levels start at one. Durations use ticks (−1 means infinite), probabilities range from 0 to 1. Null means unknown or inherited.

When at least one information or browser module is enabled, FD rebuilds in batches after registration or content changes. When `FoodRegistry.ready()` is false, retry later without blocking a tick. Query `find("bakery:bun")`, `foods()`, `categories()`, `effects()`, `byEffect("bakery:warm")` or `byStation("farmersdelight:cooking_pot")`. The last two methods return food IDs. Immutable snapshots contain no player data. Always check discovery and permissions before showing recipes.

FD reads actual item components, falling back to static CE food data. Saturation is measured in points before the hunger cap. Eating time uses seconds. FD reads use remainders and configured food mappings. For CE consumption events, FD recognizes Comfort, Nourishment and `potion_effect` declared directly or via one level of static templates in the same file, including single probability conditions like `random() < 0.3`. Complex scripts, cross-file templates and unconfirmed effects remain conditional. Indexing never executes functions or evaluates expressions.

Removing an effect has its own ID. For example, `byEffect("farmersdelight:remove/minecraft/poison")` finds foods that cure poison, while `byEffect("minecraft:poison")` finds foods that inflict it. Use `farmersdelight:clear_effects` for clearing all status effects and `farmersdelight:teleport_randomly` for attempted random teleportation.

Addon values override known fields and replace effects by ID, preserving independent rolls within a declaration. Server overrides take priority. An explicit server effects list replaces all detected effects, including when empty.

With `ingredient-protection.enabled`, use `com.huidu.farmersdelight.api.recipe.IngredientProtection.register(this, "bakery:keepsake")` to protect an item from automatic use. Call `unregister(this)` for early removal. FD also clears the declaration on disable.

### `FarmersDelightAddons` / `FarmersDelightText`

Call `FarmersDelightAddons.register` from `onEnable` after checking the APIs your addon requires. The report uses the plugin instance for identity and its metadata for the name and version. Re-registering the same instance replaces the declaration. `description(owner)` reads it and `unregister(owner)` withdraws it. FD also removes it on disable. Without a declaration compatibility remains unknown. Registration does not enforce dependencies or grant access.

Declare the requirements your addon actually checks. The [admin version report](../../server-guide/en/commands.md) checks the minimum revision first, then the required features. It shows at most one missing feature ID and omits that ID from the copied report. `/fd stats doctor` uses the same counts for enabled, registered addons.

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

`FarmersDelightText.shift(-1.25)` returns MiniMessage. `offset(-1.25)` returns a component. CE modern shift fonts support hundredths of a pixel. Integer fonts use the nearest pixel. `glyph("myaddon:panel", 1, 2)` selects row 1 and column 2, starting at zero. Missing cells resolve to empty text. `resolveGlyphs` accepts `<shift:-1.25>` and `<offset:-1.25>`, plus `<image:myaddon:panel:1:2>` and `<glyph:myaddon:panel:1:2>`. Check `font-components` before using these overloads.

### Current addon requirements

The five addons that require FD target the `1.1.0-beta.2` API artifact. At runtime they and FDAddonTemplate require **API revision 4 or higher** and all three features `compat-ce`, `item-delivery-receipts` and `owned-addon-registrations`. The table lists any extra requirements for these development versions.

| Addon | Version | Runtime FD requirement |
| --- | --- | --- |
| BrewinAndChewin | `1.1.0-beta.2` | Shared minimum plus `item-delivery-archive` |
| CrabbersDelight | `1.0.3-beta.2` | Shared minimum |
| FruitsDelight | `0.1.0-beta.2` | Shared minimum |
| BarbequesDelight | `1.0.3-beta.2` | Shared minimum plus `region-task-settlement` and `item-delivery-archive` |
| EndsDelight | `1.0.5-beta.2` | Shared minimum plus `region-task-settlement` |
| VillagersDelight | `0.2.0-beta.2` | Requires CraftEngine. FD is optional. When available, the declaration uses revision 0 with no required features |
| FDAddonTemplate | `1.2.0` | Shared minimum. See [source pin and local builds](getting-started.md) |

A successful feature probe confirms the required FD API surface. Operators still need compatible CraftEngine, server and Java builds. An addon can expose zero or several stats providers. Use `/fd stats addon` to inspect their IDs.

**Single build.** The recipe editor, the recipe-to-recipe jumps and handheld skillet cooking are all part of
the same source tree. Each of the three still obeys its operator switch (`config.yml: recipe-editor.enabled`,
`recipe-navigation.jumps`, `skillet.handheld`).

Common-tag registration after content load rebuilds tag-dependent recipes and GUI caches automatically.

Prefer `hasFeature` when you care about one capability, and `apiVersion()` when you need an ordering. Like
`apiVersion()`, calling `hasFeature` on a build older than the one that introduced it throws
`NoSuchMethodError`, so guard the first probe if you support such builds.

```java
if (FarmersDelightApi.get().hasFeature("knife-drop-rules")) {
    // register your knife drops
}
```

## CraftEngine integration types

Three api types are deliberately backed by CraftEngine and are only usable from a plugin that has
CraftEngine on its compile classpath (the addon templates already declare it, with
`join-classpath: true`): `api.block.CraftEngineBlockAccess` (world/block-entity access),
`api.util.CeItemInterop` (CraftEngine item to Bukkit stack) and `api.pack.AddonPackSections`
(pack-section parser base class). Everything else in `com.huidu.farmersdelight.api` avoids CraftEngine
types in its public signatures.

## Runtime and gameplay statistics

Both classes are in `com.huidu.farmersdelight.api.statistics`. Check each feature after FD enables. Older revision 4 builds may lack both classes. If supporting them, isolate references to new types in a class loaded after the feature check.

### Runtime snapshots

```java
if (FarmersDelightApi.get().hasFeature("runtime-stats")) {
    FarmersDelightRuntimeStats.overview().ifPresent(snapshot ->
        getLogger().info("Active blocks " + snapshot.activeBlocks()
                + ", queued tasks " + snapshot.async().queued()));
}
```

Use `overview()` for polling. Queue depth and active counts are observed independently. Running tasks are an estimate. `cookingPots(worldId)` counts tracked pots only, so an unloaded world can report zero. `displays()` gives virtual display and packet counters. Unavailable providers return empty optionals.

Request `profile()` on demand to read the current or last sample. It never starts profiling. States are `IDLE`, `RECORDING` and `COMPLETE`. Timings are in nanoseconds. P50, P95 and P99 cover up to the last 4,096 calls. Dispatch and feature timings can overlap. Adding them does not give MSPT.

### Cumulative counts and leaderboards

```java
var stats = FarmersDelightStatistics.get();
if (stats.enabled()) {
    String taken = "farmersdelight:cooking_pot_taken";
    stats.getAsync(playerId, taken).thenAccept(total -> getLogger().info("Meals taken " + total));
    stats.getGlobalAsync("farmersdelight:cooking_pot").thenAccept(total ->
        getLogger().info("Total produced " + total));
    stats.top(taken, 10).thenAccept(rows -> rows.forEach((id, amount) ->
        getLogger().info(id + " " + amount)));
}
```

Use a UUID for `playerId`, including offline players. Synchronous `get(playerId, key)` and `getGlobal(key)` return `OptionalLong`. Cache misses request loading and can return empty. Disabled statistics, invalid keys and unsupported scopes return empty too. Use asynchronous queries for a definite answer and handle exceptional completion. Avoid `join()` on game or storage threads. Hot reads may complete inline. Cold query callbacks run separately from the SQLite writer. Schedule player and world access on the corresponding owner.

`keys()` lists built-in and registered metrics. `supportsPlayers(key)` checks attribution. `ready()` indicates storage initialization. Individual values can still be cold. Add an optional detail after the key, e.g. `getAsync(playerId, taken, "farmersdelight:beef_stew")` or `top(taken, "farmersdelight:beef_stew", 10)`. Rankings return up to 100 players by descending count with ties ordered by UUID text. Requests for the same metric and detail share a ranking. After a relevant player increment, the next `top` flushes pending changes and queries again. See [Gameplay statistics and placeholders](../../server-guide/en/statistics.md) for scopes and units.

### Batch reads and metric descriptions

Check each feature with `hasFeature`. Use `stats-batch` for a group of totals and `stats-cached-top` for a display snapshot.

```java
var stats = FarmersDelightStatistics.get();
var keys = java.util.List.of("farmersdelight:cooking_pot_taken", "farmersdelight:food_consumed");
stats.getManyAsync(playerId, keys).thenAccept(values -> getLogger().info(values.toString()));
stats.getGlobalManyAsync(keys).thenAccept(values -> getLogger().info(values.toString()));
var ranking = stats.cachedTop(keys.getFirst(), "");
```

Pass up to 64 keys including duplicates. The immutable map preserves first occurrence order and contains totals only. Unknown keys, global-only keys in player requests and oversized batches fail the whole request. On a miss, FD issues one SQL query and merges pending increments under one lock. A display snapshot can be empty at first. Changed rankings refresh on demand at most once every five seconds. Use `top` for current results.

With `stats-catalog`, inspect `catalog()` or `info(key)` for category, unit, detail kind and player support. Resolve `nameKey()` in the provider's language files and fall back to the metric ID. `MILLI_XP` counts thousandths of base XP and `MILLIBUCKET` counts mB. Register custom metadata with `registerMetric(owner, info)`. To register global counters together, use `FarmersDelightStatistics.registerGlobals(this, java.util.List.of("baker:bread", "baker:cakes"))`. A conflict rejects the entire group.

### Subscribe to increments

Check `stats-change-event` before loading a listener for `com.huidu.farmersdelight.api.event.StatisticChangeEvent`.

```java
@EventHandler
public void onChange(StatisticChangeEvent event) {
    if (!"farmersdelight:cooking_pot_taken".equals(event.getKey())) return;
    getLogger().info(event.getDetail() + " +" + event.getIncrement());
}
```

An accepted increment sends at most one notification including all implicit totals. `getPlayerId()` can be null and missing details use an empty string. The event is non-cancellable and runs next tick on the Paper main or Folia global thread. Schedule entity access on its owner. Avoid writing to the same metric from its listener. Shutdown or scheduling failure can discard a notification. The event confirms acceptance in memory only. Use a separate transaction record for rewards.

### Recording addon production

```java
// In onEnable of a plugin named Baker, register once and retain the handle.
var bread = FarmersDelightStatistics.get().register(this, "baker:bread");
// After successfully delivering two loaves, report the delivery once.
boolean accepted = bread.record(playerId, "minecraft:bread", 2);
```

Use the lower-case plugin name as the namespace. Duplicate registrations fail. Player increments also contribute to the global value. Increments with a detail contribute to the total. Report once, passing a null UUID for automation. Global-only addons can use `registerGlobal(plugin, key)` to obtain a `BiConsumer<String, Long>`. Use an empty string for no detail. This shortcut does not report acceptance.

Registration works with collection disabled. Existing handles resume after re-enabling. A true result from `record` means a positive increment was buffered in memory. New keys can be rejected when prolonged storage failure fills the buffer. Call `close()` for early removal. FD unregisters handles on plugin disable and retains historical data.

## PlaceholderAPI placeholders

When PlaceholderAPI is installed, the `farmersdelight` expansion answers these placeholders:

| Placeholder | Value |
| --- | --- |
| `%farmersdelight_collection_state%` | Tasting history state while the collection is enabled. Only `ready` confirms a successful load |
| `%farmersdelight_collection_eaten%`, `%farmersdelight_collection_total%`, `%farmersdelight_collection_progress%` | Distinct foods tasted, eligible total and integer percentage. Unavailable snapshots return `-`. Append a namespace to filter, e.g. `%farmersdelight_collection_progress\|farmersdelight%` |
| `%farmersdelight_tracking_active%`, `%farmersdelight_tracking_recipe%`, `%farmersdelight_tracking_amount%` | Whether a valid tracking snapshot exists, recipe ID and target output count |
| `%farmersdelight_tracking_progress%`, `%farmersdelight_tracking_missing%`, `%farmersdelight_tracking_ready%` | Allocated percentage, shortfall and readiness from the published snapshot. Estimated routes cannot confirm readiness |
| `%farmersdelight_buff_count%` | How many custom buffs are active on the player |
| `%farmersdelight_buff_<namespace>_<id>_<field>%` | One field of one buff: `active`, `level`, `time`, `time_fmt`, `name`, `icon`, `priority`, `category`, `show_duration`, `show_amplifier` or `visible` (see [Custom buffs](buffs.md)) |
| `%farmersdelight_buff_hud%` | First row of the current page as plain text |
| `%farmersdelight_buff_hud_mini%` | First row as a complete MiniMessage title. Expand the placeholder before parsing MiniMessage |
| `%farmersdelight_buff_hud_count%` | All visible active buffs, including those off the current page |
| `%farmersdelight_buff_hud_page%`, `%farmersdelight_buff_hud_pages%` | Current page number (starting at 1) and total pages |
| `%farmersdelight_buff_hud_rows%` | Number of rows on the current page |
| `%farmersdelight_buff_hud_row_<N>%`, `%farmersdelight_buff_hud_row_<N>_mini%` | Row N of the current page as plain text and as a complete MiniMessage title. Row numbers start at 1 |
| `%farmersdelight_buff_hud_slot_<N>_<field>%` | The Nth visible buff, starting at 1. Fields include `id`, `icon`, `name`, `time`, `time_fmt`, `level`, `progress`, `show_duration` and `show_amplifier` |
| `%farmersdelight_api_version%` | The `apiVersion()` of the running build |
| `%farmersdelight_discovery_enabled%` | `1` when recipe discovery is on, otherwise `0` |
| `%farmersdelight_discovered_cooking_pot%` | Cooking pot recipes the player has unlocked |
| `%farmersdelight_discovered_cutting_board%` | Cutting board recipes the player has unlocked |
| `%farmersdelight_discovered_total%` | The sum of the two discovery counts |

FD publishes HUD snapshots only with display enabled and `display.backend` set to `icon_hud`, `external`
or an alias for external mode (`betterhud`, `mythichud`, `custom-nameplates`) in `buff-config.yml`.
The HUD placeholders read by UUID and support asynchronous polling.
With no player, snapshot, matching row or slot, text is empty, numbers return `0` and `time_fmt` returns `0:00`.
`slot_N` covers all visible buffs by descending priority then ascending ID. Page changes keep these numbers stable.
For example, `%farmersdelight_buff_hud_slot_1_progress%` gives the first slot's remaining percentage
as an integer from 0 to 100. See [Custom buffs](buffs.md) for resource pack and external BossBar setup.

The original `buff_count` and per-ID fields still use the existing lookup and can call addon methods on
the requesting thread. Query player state on the thread that owns the player. Without an online player,
active and discovered counts return `0`. Registered buff metadata remains available. `api_version` and
`discovery_enabled` work without a player.

## `void registerAddonBlockNamespace(String namespace)`

FarmersDelight monitors CraftEngine block-state consumption and reports it. By default the report only
attributes FarmersDelight's own namespace; registering yours makes your addon's blocks show up alongside it.
BrewinAndChewin does this early in `onEnable`:

```java
FarmersDelightApi.get().registerAddonBlockNamespace("brewinandchewin");
```

The call is idempotent, lowercases and trims the argument, tolerates a trailing `:`, and ignores `null` or an
empty result. It has no gameplay effect — it is purely diagnostic bookkeeping.

The companion reader `Set<String> addonBlockNamespaces()` returns an immutable copy of the registered
namespaces, without trailing colons. It exists for the block-state usage monitor; addons rarely need it.

## Console messages and the shared lang system

FarmersDelight ships `lang/en_us.yml` and `lang/zh_cn.yml` and deploys them to
`plugins/FarmersDelight/lang/`. Console strings live under the top-level `console:` section.

### `static String consoleMessage(String key, Object... args)`

Formats a console line from those lang files, so an addon's log output follows the operator's configured
language instead of hardcoded English. Note it is **static** and it *returns* a string — it does not log.
The caller picks the logger and the level:

```java
getLogger().info(FarmersDelightApi.consoleMessage("bac.enabled"));
getLogger().info(FarmersDelightApi.consoleMessage("bac.keg_recipes_loaded", "count", recipes.size()));
getLogger().warning(FarmersDelightApi.consoleMessage("bac.resources_release_failed", "error", e.getMessage()));
```

Resolution rules, as implemented:

- The key is prefixed with `console.` unless it already starts with it. `"bac.enabled"` looks up
  `console.bac.enabled`.
- Lookup uses the console/default locale, then the current locale, then the language file bundled inside the
  FarmersDelight jar for that locale, then `en_us`.
- An unknown key resolves to the key itself — including the added prefix, so you will see the literal string
  `console.bac.enabled` on the console. That is the signal your key is missing.
- `args` are name/value **pairs**: `("count", 3, "file", name)` substitutes `{count}` and `{file}` in the
  message. Pairs are read two at a time; a trailing odd argument is ignored. Values go through
  `String.valueOf`, so any type works.

An example entry from FarmersDelight's `lang/en_us.yml`:

```yaml
console:
  bac:
    enabled: "Brewin' And Chewin' (CraftEngine addon) enabled."
    config_keys_merged: "Added {count} new setting(s) to config.yml."
```

**Limitation worth knowing before you build on this.** There is no api call that registers an addon's own
language file. BrewinAndChewin's `console.bac.*` keys are shipped inside FarmersDelight's lang files. A
third-party addon has two honest options: add your keys to the deployed
`plugins/FarmersDelight/lang/<locale>.yml` (keys present there resolve normally) and document that for server
owners, or keep your own message catalogue and use `consoleMessage` only for keys you know exist.

### `String resolveTranslations(String text, Player player)`

Instance method. Resolves `<l10n:key>`, `<lang:key>` and `<i18n:key>` tags inside `text` to the player's
locale, falling back to the default locale and then to the raw key, and leaves everything else — including
MiniMessage markup — untouched. Keys resolve through both FarmersDelight's lang files and CraftEngine's
translations, so an addon can put localized placeholders in its own GUI config strings. `player` may be
`null`, which uses the default locale. The text section of this documentation covers the wider rendering
helpers.

## `static boolean isDebugEnabled(String category)`

True when FarmersDelight's shared debug switch is on **and** the given category is listed. The full condition,
in evaluation order — every clause must hold:

1. `FarmersDelightPlugin.getInstance() != null`. The static returns `false` when FarmersDelight is not
   loaded; unlike the scheduling calls it cannot throw, because it delegates to a plain field read.
2. FarmersDelight's master debug switch is on. It is read as `debug` **or** `debug.enabled` — either the
   legacy boolean scalar `debug: true` or the section form `debug: {enabled: true}` turns it on, both
   defaulting to `false`. When the switch is off the call returns `false` immediately, **before the category
   is looked at at all** — so `*` or `all` in `debug.categories` does not rescue a disabled switch.
3. `category` is neither `null` nor blank. This check comes *after* the master switch and is unconditional:
   a `null` or whitespace-only category returns `false` even when `debug.enabled` is on and
   `debug.categories` contains `*`. There is no "no category means everything" fallback.
4. The category matches. `category` is trimmed and lowercased, then `debug.categories` must contain `*`, or
   `all`, or that normalized string. The operator's list is normalized the same way when it is loaded
   (trimmed, lowercased, empty entries dropped), so case and stray spacing on either side are irrelevant —
   with one edge: the list is lowercased with `Locale.ROOT` while your argument is lowercased with the
   JVM default locale. Under a Turkish default locale a category containing `I` will not match. Pass
   already-lowercase ids and it never comes up.

The intent is that an addon applies the same console policy as FarmersDelight itself: keep a healthy boot to a
single summary line, and emit per-subsystem counts through your own logger at `INFO` only when the operator
asked for that category, at `FINE` otherwise. Nothing is dropped either way — raising the logger level still
surfaces it.

```java
String line = FarmersDelightApi.consoleMessage("myaddon.recipes_loaded", "count", loaded);
if (FarmersDelightApi.isDebugEnabled("startup")) {
    getLogger().info(line);
} else {
    getLogger().fine(line);
}
```

Use the `startup` category for boot census lines, matching FarmersDelight's own usage. Category names are
whatever the operator writes in `debug.categories`; FarmersDelight's internals use ids such as `startup`,
`config` and `recipe`.

The full set FarmersDelight uses is `startup`, `reload`, `config`, `recipe`, `tags`, `resource`, `gui`,
`enchant`, `interact`, `cooking_pot`, `stove`, `skillet` and `handheld` (the per-click handheld-cooking
diagnostics); `*` or `all` enables every category. Those diagnostic lines respect the master switch too:
with it off the message is not even formatted (`logDetail` formats only when INFO can be printed or FINE
is loggable), so the default configuration neither prints them nor pays for building them.

## Heat source queries

Two instance methods let a custom cooking block reuse FarmersDelight's configured heat rules instead of
hardcoding a block list:

- `boolean isHeatSource(Block block)` — true if the block is a configured heat source (what heats a cooking
  pot).
- `boolean isConductor(Block block)` — true if the block is a configured heat conductor, i.e. it passes heat
  up from a source below it.

Both return `false` when FarmersDelight is not loaded or the block is `null`.

```java
public boolean isHeated(Block below) {
    FarmersDelightApi api = FarmersDelightApi.get();
    return api.isHeatSource(below) || api.isConductor(below);
}
```

Reading a block means touching the world, so on Folia call these from the region that owns the block — see
the scheduling page.

## The rest of the surface

`FarmersDelightApi` also carries members documented in other sections, listed here so you know where they
live:

- Recipes: `registerRecipeType`, `unregisterRecipeType`, `recipeTypes`, `recipeType`,
  `registerCookingPotRecipe`, `unregisterCookingPotRecipe`, `registerCuttingBoardRecipe`,
  `unregisterCuttingBoardRecipe`, `openRecipeBook` (three overloads), `openRecipeEditor`.
- Packet item displays: `createItemDisplay`, `updateItemDisplay`, `removeItemDisplay`.
- Experience: `awardCraftingExperience`.
- Scheduling: `runAtLocation`, `runLaterAtLocation`, `runRepeating` — see the scheduling page.

## What `@ApiStatus.NonExtendable` means here

`FarmersDelightApi` is annotated `@ApiStatus.NonExtendable` and is also `final` with a private constructor, so
the annotation is documentation of intent rather than the only barrier: do not subclass, do not proxy, do not
construct. Obtain the singleton with `get()`. The same annotation appears on `ApiTask` and
`DebugToolRegistry`; where it sits on an interface (`ApiTask`) it means you may *use* the type but must not
implement it — FarmersDelight hands you the implementations.

## Related pages

* [Getting started](getting-started.md)
* [Events](events.md)
* [The recipe package](recipes-overview.md)
* [Scheduling](scheduling.md)
