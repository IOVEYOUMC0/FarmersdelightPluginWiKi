
[简体中文](../zh-cn/debug-tools.md)
# Debug tools — `DebugToolExtension` and `DebugToolRegistry`

FarmersDelight has an admin command, `/fd debugtools`, for stress-testing: mass-place blocks, mass-activate
them so they actually tick, inspect live state, validate loaded recipes, and undo the placement. The two types in
`com.huidu.farmersdelight.api.util` let an addon plug its own block into that command instead of shipping a
debug CLI of its own.

The feature id is `debug-tools`.

Use `/fd stats profile 200 all` to measure feature timings. Replace `all` with `handheld`,
`handheld_display`, `cooking_pot`, `skillet` or `stove` to select one feature. Release builds support
this command too. See [performance troubleshooting](../../server-guide/en/troubleshooting.md) for
timing boundaries and interpretation. Debug builds use the `-debug.jar` suffix; install either the
release or debug jar, never both.

Debug builds can create a small, local test load manually:

```text
/fd debugtools test cooking_pot 64 200
/fd debugtools test skillet 64 200
/fd debugtools test stove 64 200
/fd debugtools test all 128 600
```

The command places stations near the player, fills their test state, and starts a matching profile. It processes at most 16 positions per slice so the command does not occupy the server thread for one long operation. `count` is the number of positions and `ticks` is the profile duration (20-12000). Use `/fd debugtools undo` to remove the latest batch and `/fd debugtools stop` to stop an unfinished placement, activation, profile, or handheld test. `all` expands the loaded capabilities listed below; handheld simulation stays separate.

Use `scenario` to prepare a workload and optionally let it run before sampling:

```text
/fd debugtools scenario cooking_pot 64 600 100
/fd debugtools scenario stove_blocked 32 1200
/fd debugtools scenario handheld 200 200
```

The numbers are the requested count, sample length (20–12000 ticks) and optional warm-up (0–12000 ticks).
The defaults are 64, 700 and 0. World scenarios report how many stations were prepared and activated, then start
the warm-up. Keep the warm-up shorter than the cooking cycle to measure active cooking, as the stations keep
processing during it.

Run world scenarios in a dedicated test area. When sampling ends or you use `/fd debugtools stop`, the stations
are available for inspection. Run `/fd debugtools undo` as the same player to clean up the latest batch before
starting another or restarting the server. Undo only has access to in-memory batch history and skips locations
it no longer recognizes as part of the batch. Keep regular inventories and player items out of test stations.

Handheld warm-up advances the simulated sessions. Timing and counters start after warm-up. World profiles collect the selected FD timings across the
server, including any matching activity outside the test area. Compare runs with similar workloads and use spark
to measure server MSPT or an addon's own tick cost.

Every fill and activation is verified: a fill is read back through the controller and an activation has to change the station. Anything that did not take effect counts as failed and is logged instead of being reported as a success; `test` ends with `activated N, M failed`.

Use `/fd debugtools test handheld 200 200` for simulated computation load: count independent sessions, without held items, repeated right-clicking or nearby heat. It consumes no player items. The result reports updates, display builds, completions and computation time per simulated tick. It covers slot matching, progress, display copies and completion recipe checks; it excludes networking, experience events, live inventories and Folia region dispatch, and is not the MSPT of 200 real players. It uses the loaded beef campfire recipe time. `stop` reports the partial sample once sampling has started and ends it; stopping during warm-up discards the warm-up; logout cleans up. Use `/fd stats profile 200 handheld` and `handheld_display` for real handheld sessions.
Recommended nested commands:

```text
/fd debugtools recipe place cooking_pot farmersdelight:beef_stew 4
/fd debugtools recipe random all 16
```

Only canonical commands are accepted. Legacy `placeRecipe`, `placeRecipeRandom`, `place recipe`, `place random`, `/fd debug` and target abbreviations have been removed. Undo cleans your latest batch and leftover basket test entities. Players keep anything they collected during the run.


The `recipe validate` action checks loaded cooking-pot, cutting-board and integrated addon-station recipes for empty structure,
missing results/containers, and tags that resolve to no vanilla, CraftEngine, or registered common-tag
members. Parse failures are still reported by the normal `recipe.load_failed` logger.

It ends with one summary line, `Recipe setups verified: N, failed/skipped=M, loaded recipes for <type>=K - PASS/FAIL`:
any unverified fill counts as a failure instead of staying buried in the per-station list.

## Recipe and queue sampling

Use `/fd debugtools profile recipe_fill 600` to measure pot filling including matching, transfers and early failures. Run separate `gui_refresh` and `recipe_match` profiles for viewer drawing and station matching. Perform the actions during sampling. Use `/fd debugtools stop` for a partial report.

Dispatch and feature timings are separate. Reports include the percentile sample size, async submissions, completions and refusals during the window, and starting and ending queue depths. Completions may include older work. Endpoints do not reveal a peak between them. Regular builds support `/fd stats profile 600 recipe_fill`.

## Profile saves and serialization

```text
/fd debugtools profile serialization 600
/fd debugtools stop
/fd stats details
```

Requires a debug build and `farmersdelight.admin`; release builds can use `/fd stats profile 600 serialization`. The debug entry defaults to 600 ticks and accepts 20-12000. Only one server-wide session runs at a time, capturing executing calls across regions rather than filtering by the initiating player.

Results cover live container saves, item NBT encoding, instrumented save-lock acquisition and holder queries with snapshots disabled. Rows show calls, average, P50, P95, P99, maximum and total time. Save hooks cover FD, BAC, CAB and BBQD; parked-tag passthrough skips live-save timing. Encoding can also occur in other instrumented paths such as item packing; lock timings exclude an outer lock already held by the caller.

Operate normally and wait for autosave; opening a GUI does not guarantee persistence. The details panel hides rows with no recorded calls. Extend the sample if needed. No save, chunk unload or reload is forced, and inventory contents are unchanged. Use `/fd stats details` to review the last sample after stopping. Nested rows are not additive MSPT and exclude whole CE chunk encoding, compression and disk writes. Use spark alongside these measurements for call stacks and GC.

## Availability: this only runs on a debug build

`/fd debugtools` exists only in the debug build of FarmersDelight; on a normal release build the command class
is absent from the jar and the command is never registered. Test your integration on a debug build. On a
release build the registry is mostly **dormant**: `register` still works and nothing ever calls your `place`,
`activate` or `cleanupBeforeUndo`. `status` is the exception — it is invoked by the always-resident
`/fd stats addon` subcommand, which works even on a release build.

That is why registering unconditionally is safe, and why both FDAddonTemplate and BrewinAndChewin do exactly
that in `onEnable` without probing anything.


| `all` operation | Actual scope |
| --- | --- |
| `place all` | FD pot, skillet, stove, blocked stove, board and basket; loaded BAC keg, BBQD grill/basin/tray and CAB crab_trap/worm_bin |
| `activate all` / `test all` / `scenario all` | Targets with activation support. Use `place` or a recipe setup for cutting boards and select `handheld` explicitly for simulation |
| `recipe place all <id>` / `recipe random all` | Search or sample loaded pot, board, keg, grill and basin recipes; each selected recipe retains its own station |

The placement, test or scenario count is the total shared across targets; place multiplies it by layers, capped at 4096 by default. `all` refuses counts smaller than the number of target types. Protected, occupied, unloaded and non-owned positions are skipped. Help and completion show actual capabilities. Recipe grids remain horizontal with spacing 3.

Activation supplies test inputs without bypassing gameplay: worm bins receive one seed; crab traps receive cod bait and still need water and their normal interval; baskets receive one dropped test stack. BBQD tray/basin inputs exercise display work. Basin recipe setup fills its first requirement only: the second belongs in the player's offhand, with a stick in the main hand. Grills still require flipping and kegs require the recipe temperature. Repeated activation does not overwrite occupied storage.

Addon scenes create real workload, but test timing still covers FD instrumented metrics only. Use spark for complete addon station tick costs and `/fd stats addon <name>` for functional counters.

## `DebugToolRegistry`

```java
package com.huidu.farmersdelight.api.util;

public final class DebugToolRegistry {

    public static void register(DebugToolExtension extension);
    public static boolean registerIfAbsent(DebugToolExtension extension);
    public static void unregister(String name);
    public static void unregister(String name, DebugToolExtension extension);
    @Nullable public static DebugToolExtension find(String name);
    public static Collection<String> registeredNames();
    public static Collection<DebugToolExtension> all();
}
```

Names are case-insensitive. `registerIfAbsent` prevents a second provider from replacing the first. Retain the instance only on success. In `onDisable`, pass the same instance to `unregister(name, extension)` so a newer owner of that ID remains registered. The older `register` replaces the current entry and `unregister(name)` removes it unconditionally.

`find` returns `null` for an unknown ID. `registeredNames()` and `all()` return read-only views. The regular stats command lists registered IDs even without debug placement or activation support. The following sample targets the current API. [FDAddonTemplate](getting-started.md) probes the optional registration overloads before calling them on older builds.

```java
private ExampleDebugExtension registered;

@Override
public void onEnable() {
    var extension = new ExampleDebugExtension();
    if (DebugToolRegistry.registerIfAbsent(extension)) {
        registered = extension;
    }
}

@Override
public void onDisable() {
    if (registered != null) {
        DebugToolRegistry.unregister(registered.name(), registered);
        registered = null;
    }
}
```

## `DebugToolExtension`

```java
package com.huidu.farmersdelight.api.util;

@ApiStatus.OverrideOnly
public interface DebugToolExtension {

    String name();
    default boolean supportsPlacement() { return false; }
    default boolean supportsActivation() { return false; }
    default List<String> recipeIds() { return List.of(); }
    default RecipeSetup recipe(String id, Function<String, ItemStack> resolver) { return null; }
    record RecipeSetup(List<ItemStack> ingredients, BiPredicate<Player, Location> fill, String hint) { }

    int place(Player player, Location origin, int count, int spacing, int layers, UndoSink undo);

    @FunctionalInterface
    interface UndoSink {
        void capture(Location loc);
    }

    default int activateAt(Player player, Location location) { return 0; }

    default List<String> status(Player player) { return List.of(); }

    default void cleanupBeforeUndo(Location location) { }
}
```

`@ApiStatus.OverrideOnly` means the opposite of `NonExtendable`: you are expected to implement this interface,
but you must not call its methods yourself — FarmersDelight is the only caller. Treat the implementation as a
callback surface.

### Capabilities and recipe preparation

Override `supportsPlacement()` and, when available, `supportsActivation()` to return `true`. Both default to `false`, keeping status-only extensions out of placement completion. Callbacks must stay on the supplied position's owning region and must not scan world managers.

`recipeIds()` returns currently loaded real recipe IDs. `recipe(id, resolver)` resolves every input before any world change. The resolver accepts an item ID or `#tag` and reuses FD's CE, vanilla and family-tag lookup. Return `null` if resolution is incomplete; otherwise return `RecipeSetup(ingredients, fill, hint)`. The fill callback runs after ownership, protection and operation-object checks; verify use permission and empty storage inside your addon. Return `false` on failure so it is not reported as filled. Hints describe tools, fluid and environment requirements.

Override `activateAt(Player, Location, Function<String, ItemStack>)` when activation needs the same resolver. Its default forwards to the two-argument callback.

### `String name()`

The lowercase target keyword. It becomes the word an admin types:

```
/fd debugtools place keg 64 2 3
```

It is also used for tab-completion and as the extension name in `/fd stats addon <name>`. `DebugToolRegistry`
lowercases it on registration. Use `[a-z0-9_.:-]+` so the status command can safely address it.

### `int place(Player player, Location origin, int count, int spacing, int layers, UndoSink undo)`

Called for `/fd debugtools place <name> [count] [spacing] [layers]` when `<name>` is not one of
FarmersDelight's built-in targets. Return how many blocks actually went into the world.

The command lays out the grid itself and calls `place(...)` once per prepared cell, so every call receives:

- `count`, `spacing` and `layers` all equal to `1` for that cell;
- `origin` one block **below** the prepared cell — fill `origin` raised by one on Y;
- an undo batch already open, so every `undo.capture(...)` you make joins it.

The grid comes from the admin's `count` / `spacing` / `layers` arguments, and the number of prepared cells is
capped by `max-place-count`, so one command can never ask you for more blocks than that. The cell is empty and
editable, and a capture aimed at anything else is rejected. Fill the cell, return how many blocks actually went
into the world, and the placement pattern inside it is yours to decide.

Call `undo.capture(loc)` **before** mutating each target block. `UndoSink` is a functional interface with a
single `capture(Location)`; FarmersDelight snapshots the block state at that location into the current undo
batch, so `/fd debugtools undo` can restore it. Captures that turn out not to change state are silently
no-op'd on undo.

BrewinAndChewin's keg implementation, trimmed:

```java
@Override
public int place(Player player, Location origin, int count, int spacing, int layers, UndoSink undo) {
    if (player == null || origin == null || origin.getWorld() == null) return 0;
    BlockDefinition kegBlock = CraftEngineBlocks.byId(KEG_BLOCK);
    if (kegBlock == null) {
        player.sendMessage(MiniMessage.miniMessage().deserialize(BrewinLang.get("brewinandchewin.debug.keg_unavailable")));
        return 0;
    }

    int grid = Math.max(1, (int) Math.ceil(Math.sqrt(count)));
    int total = count * Math.max(1, layers);
    int placed = 0;
    for (int i = 0; i < total; i++) {
        int layer = i / count;
        int layerIndex = i % count;
        Location loc = new Location(
                origin.getWorld(),
                origin.getBlockX() + (layerIndex % grid) * spacing,
                origin.getBlockY() + 1 + layer,
                origin.getBlockZ() + (layerIndex / grid) * spacing);
        Block target = loc.getBlock();
        if (target.getType() != Material.AIR
                && !BlockStateUtils.isReplaceable(BlockStateUtils.getBlockState(target))) {
            continue;
        }
        if (undo != null) undo.capture(loc);
        if (CraftEngineBlocks.place(loc, kegBlock.defaultState(), false)) {
            placed++;
        }
    }
    return placed;
}
```

Note the `undo != null` guard — defensive, since the command always supplies a sink today.

### `int activateAt(Player player, Location location)`

Optional; default returns 0. The command passes only a position captured by the admin's latest test-placement batch. Work is sliced at 16 entries / 2ms after checking chunk residency, region ownership, build permission and the identity left by the operation. Modify that position only and check your own use permission; do not scan a world manager.

The deprecated `activate(Player)` remains for binary compatibility and is no longer called by the command. `activate all` also stays within the latest owned batch. Addon placement and activation use one owned position; positions outside the current Folia region are skipped.

### `List<String> status(Player player)`

Optional, with an empty list by default. Both players and console admins can list registered IDs with `/fd stats addon [--page=N]`. Only the player command `/fd stats addon <name> [page]` calls `status(player)`. This works in regular builds. Each list entry becomes one row, with seven rows per page. Each request can call the extension again, so keep status generation short and read-only. Missing stats support does not indicate incompatibility. See [Version diagnostics](../../server-guide/en/commands.md).

```java
@Override
public List<String> status(Player player) {
    return List.of(AddonLang.get("fdaddon.debug.placed", "count", placed.size()));
}
```

FD inserts each status string as literal text into `{line}` after parsing `command.stats_addon_line`. The optional `{name}` placeholder holds the extension ID. Put colours in the language template. Return localised text for the player and omit credentials, private player information and server paths.

Returning `null` is tolerated (treated as "no lines"), but an empty list is the documented way to opt out.

### `Map<String, Long> metrics()`

Requires feature id `addon-stats-snapshot`. Optional, with an empty map by default. Return global counters that do not depend on a player, world or region
thread. `/fd stats addon <name>` shows these counters to the console, and players see them after the localized
status lines. External plugins can call the method directly through the registered extension. Keys should use the
extension namespace and remain stable, for example `brewinandchewin.tracked_kegs`. Return a new immutable map or
an otherwise read-only view.

### `void cleanupBeforeUndo(Location location)`

Optional; default no-op. Called during `/fd debugtools undo` for **every restored location**, before the block
data is reverted. Use it to release in-memory tracking and remove block-entity NBT belonging to your
extension, so an undone placement does not leak ghost state.

Two properties of the call site are worth knowing:

- It is invoked on **every registered extension**, not just the one that placed the block. Your
  implementation must no-op cheaply when the location is not one of yours.
- RuntimeException / LinkageError is logged and stops the undo batch, leaving unfinished entries for retry. The command does not delete a block after addon cleanup fails.

```java
@Override
public void cleanupBeforeUndo(Location location) {
    if (location == null) return;
    Iterator<Location> it = placed.iterator();
    while (it.hasNext()) {
        Location loc = it.next();
        if (loc.getBlockX() == location.getBlockX()
                && loc.getBlockY() == location.getBlockY()
                && loc.getBlockZ() == location.getBlockZ()
                && loc.getWorld() != null && loc.getWorld().equals(location.getWorld())) {
            it.remove();
            return;
        }
    }
}
```

## Threading and undo scope

Built-in work runs in slices on the player's scheduler and touches only loaded positions owned by that thread. Distant or protected positions are skipped. Paper extension callbacks must finish synchronously; deferred world edits are outside the captured count, identity checks and undo batch.

History holds at most eight batches per player. Undo checks the resulting ID / block data and container-controller identity, preserving later replacements. It cleans up test scenery and cannot recover food already collected or undo external event effects. A programmatic replacement with identical data and no controller cannot be distinguished by state alone. Stop cancels future batch work, simulation and this test's profile; already-running production continues.

## Related pages

* [Version compatibility helpers](compat-utilities.md)
* [Getting started](getting-started.md)
* [FarmersDelightApi entry point](farmersdelight-api.md)
