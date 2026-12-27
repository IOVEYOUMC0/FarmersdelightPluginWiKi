
[简体中文](../zh-cn/recipe-discovery.md)
# Recipe discovery

Recipe discovery is per-player lock/unlock state for the recipe books. When it is enabled, recipes start locked
and are revealed as a player unlocks them — by obtaining an ingredient or result, by an admin command, or
through this API. It is **disabled by default**, and disabling it makes every recipe visible and stops automatic discovery. Explicit API calls and admin commands still read and write progress.

Locking affects **display only**. A locked recipe can still be crafted at the station; the book just does not
show it.

## The storage key — read this before shipping ids

Unlock state is stored per player as a set of strings, each one a type id and a recipe id joined by a single
space:

```
farmersdelight:cooking_pot beef_stew
brewinandchewin:keg strong_ale
```

Progress lives in `plugins/FarmersDelight/recipe-discovery.db`. SQLite imports the legacy `recipe-discovery.yml` once on successful initialization. Use the registered recipe ID `beef_stew` for direct API calls. The result item has the separate ID `farmersdelight:beef_stew`.

Three consequences an addon author has to internalise:

1. **A recipe id is a save key. Renaming a recipe id orphans every player's unlock of it.** The old key stays in
   the file, matching nothing; the recipe reappears locked for everyone who had already discovered it. There is
   no migration path in the API. Choose ids you can live with, and if you must rename, expect to write your own
   fix-up pass over the file or to accept the loss.
2. **The same is true of a `RecipeType` id.** Renaming the type orphans every unlock of every recipe in it.
3. **Neither id may contain a space.** The key is split at the first space, and per-type lookups match on the
   `"<typeId> "` prefix. A space in a type id silently mangles every key it produces.

Keys of types that are not currently registered are **preserved**, not pruned — removing an addon
for one restart does not wipe its players' progress.

One more storage nuance for the cooking pot: the unlock key is id-only, so a cooking-pot recipe id declared by
several custom recipe groups shares a single unlock bit across all of them.

## The API

`com.huidu.farmersdelight.api.recipe.FarmersDelightRecipeDiscovery` — final, static-only.

```java
public static final String TYPE_COOKING_POT   = "farmersdelight:cooking_pot";
public static final String TYPE_CUTTING_BOARD = "farmersdelight:cutting_board";

public static boolean isEnabled();
public static boolean isUnlocked(Player player, String typeId, String recipeId);
public static boolean unlock(Player player, String typeId, String recipeId);
public static void lock(Player player, String typeId, String recipeId);
public static int unlockAll(Player player);
public static Set<String> unlockedOf(Player player, String typeId);
public static void triggerObtain(Player player, String itemId);
```

Address FarmersDelight's own recipes with the two `TYPE_` constants; address your own with your `RecipeType.id()`
plus a `ViewableRecipe.id()`.

```java
public void recipeDiscovery(Player player) {
    if (FarmersDelightRecipeDiscovery.isEnabled()) {
        FarmersDelightRecipeDiscovery.unlock(player, "fdaddon:example", "example");
        boolean known = FarmersDelightRecipeDiscovery.isUnlocked(player,
                FarmersDelightRecipeDiscovery.TYPE_COOKING_POT, "beef_stew");
        getLogger().fine("beef_stew unlocked=" + known);
    }
}
```

### Method semantics

`isEnabled()` — true when discovery is switched on in the config. `false` means every recipe reads as unlocked.

`isUnlocked(player, typeId, recipeId)` — returns `true` when discovery is disabled, and `true` for a `null`
player. It answers "may this player see it", not "is there a stored entry".

`unlock(...)` — returns `true` only when the recipe was **newly** unlocked. While the first read is pending, requests are queued and return `false`. Multiple edits to the same key are merged. Only a net change relative to storage fires an event.

`lock(...)` — re-locks. Returns `void` here; a redundant lock is likewise a no-op.

`unlockAll(player)` — unlocks every known recipe of every registered type, FarmersDelight's own included, and
counts immediately confirmed unlocks. This can be zero during the first load.

`unlockedOf(player, typeId)` — the recipe ids of that type the player has stored as unlocked. Careful: this
reads a possibly incomplete in-memory snapshot during the initial load and ignores `isEnabled()`. With discovery disabled, `isUnlocked`
returns `true` for everything while `unlockedOf` may return an empty set. Do not use `unlockedOf(...).contains(...)`
as a substitute for `isUnlocked`.

`triggerObtain(player, itemId)` — treats the item id as just obtained, unlocking any recipe keyed to it. Use it
for your own "you got this" flows. It is a no-op unless discovery is enabled *and* the config's obtain trigger
is on.

The default index includes results and exact ingredients. Recipes can set explicit `discover-on-tags` triggers, and upstream rules may supply different conditions. Addons provide `ViewableRecipe.result()` and `ViewableRecipe.inputs()`.

### Threading

Use the player’s owning region for player and inventory access. The initial read runs asynchronously in batches. Early queries may only see pending edits. With discovery enabled, open lists refresh when loading completes. Admin commands wait for the target to load.

## FarmersDelightRecipeDiscoveryEvent

```java
package com.huidu.farmersdelight.api.event;

public class FarmersDelightRecipeDiscoveryEvent extends Event {
    public enum Action { UNLOCK, LOCK }
    public enum Source { OBTAIN, API, COMMAND }

    public UUID getPlayerId();
    public String getTypeId();
    public String getRecipeId();
    public Action getAction();
    public Source getSource();
}
```

Fired when a player's discovery state **really** changes. Every real state change fires it — from this API, from
the obtain trigger, or from the admin command — so an addon can react to discoveries it did not itself request.

- **Not cancellable.** It extends `Event` and does not implement `Cancellable`; there is no `setCancelled` to
  call and no call site that would honour one. The state is already committed when listeners run. A veto belongs
  upstream, before the unlock is requested.
- **Exactly one event per transition.** Redundant unlocks and redundant locks fire nothing. Unlocking or locking
  a whole type at once fires one event per recipe that actually moved.
- **Threading.** Changes confirmed asynchronously are scheduled through the server. Schedule player and inventory access on the player’s owning region after checking that they are still online.
- **The player may be offline.** The event carries a `UUID`, not a `Player`, because the command path can change
  stored state for a player who is not on the server. Always null-check `Bukkit.getPlayer(uuid)`.

Every accessor returns an immutable value (`UUID`, `String`, enum), so there is no mutable state a listener can
reach through and change.

## How discovery shows up in the book

Server config decides the display mode, and your `RecipeType` sees the consequences:

- **placeholder mode** — a locked recipe keeps its slot in the list but shows a configured locked icon;
  clicking it sends the player a "still locked" message instead of opening the detail page.
- **hidden mode** — locked recipes are removed from the list entirely, which shifts pagination: with 40 of 45
  recipes locked, your six-row book collapses to one page.

Both are handled by FarmersDelight. Your `ViewableRecipe` does not need to know anything about lock state, and
should not try to filter on it itself.
