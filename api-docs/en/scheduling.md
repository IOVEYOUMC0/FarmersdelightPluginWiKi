
[简体中文](../zh-cn/scheduling.md)
# Scheduling and `ApiTask`

FarmersDelight supports both Paper and Folia. Its internal scheduler adapter detects which one it is running
on and picks the global, region or entity scheduler accordingly. Six methods on `FarmersDelightApi` expose
that adapter to addons — `runAtLocation`, `runLaterAtLocation`, `runRepeating`, `runForEntity`,
`runLaterForEntity` and `runLater` — and `com.huidu.farmersdelight.api.scheduler.ApiTask` is the handle you get
back for the repeating one.

Using these helpers is what lets an addon put `folia-supported: true` in its `paper-plugin.yml` without writing its
own Folia reflection. The feature id is `scheduler`.

## Gate these calls on `isAvailable()`

Every scheduling entry point resolves the plugin through `PluginAccess.pluginOrNull()` — which returns the
instance only while FarmersDelight is loaded **and** enabled — and then calls `plugin.scheduler()`. `scheduler()`
throws `IllegalStateException("Scheduler is not available")` whenever the `SchedulerAdapter` field is `null`.

Because of that lookup, `runAtLocation`, `runLaterAtLocation`, `runRepeating`, `isFolia()` and
`awardCraftingExperience` are soft no-ops (`runRepeating` returns `ApiTask.NOOP`) while FarmersDelight is
absent, before its enabled flag is set, and after `onDisable` clears it again — the `/reload`-guard abort and
the whole post-disable period included. The **one** window where they throw instead is inside FarmersDelight's
own `onEnable`: `enabled` is set `true` near the top, a few statements *before* the adapter is constructed, so
between those two points `pluginOrNull()` already hands you the instance while `scheduler()` still throws.

An addon that declares a required dependency cannot observe that window from its own `onEnable` — Bukkit
finishes FarmersDelight's `onEnable` first. It is reachable only from something that runs *during*
FarmersDelight's enable, such as a listener registered even earlier. If you are in that position, do the work
from `FarmersDelightWarmupEvent` or `FarmersDelightReloadEvent` instead of from your own enable.

`isAvailable()` tests the same enabled flag, so gating on it keeps your calls out of the throwing window. The
per-method notes below say "no-op when FarmersDelight is not loaded"; read that as *not loaded or not
enabled*.

## `ApiTask`

```java
package com.huidu.farmersdelight.api.scheduler;

@ApiStatus.NonExtendable
public interface ApiTask {

    ApiTask NOOP = new ApiTask() {
        @Override
        public void cancel() {
        }

        @Override
        public boolean isCancelled() {
            return true;
        }
    };

    void cancel();

    boolean isCancelled();
}
```

That is the entire type. It prevents the internal scheduler implementation from leaking across the API
boundary and gives addons a stable wrapper they can hold for the lifetime of the plugin.

`@ApiStatus.NonExtendable` on an interface means: use it, do not implement it. FarmersDelight supplies the
instances.

`ApiTask.NOOP` is the null object returned when a task could not be scheduled. Its `isCancelled()` returns
`true` and its `cancel()` does nothing, so the usual `if (task != null) task.cancel()` teardown works
uniformly and never NPEs.

## `void runAtLocation(Location location, Runnable task)`

Runs `task` on the thread that owns `location`.

- **Folia**: schedules onto the region scheduler for the chunk containing `location`.
- **Paper**: if the calling thread is already the primary thread the task runs **inline, synchronously,
  before `runAtLocation` returns**; otherwise it is scheduled onto the main thread for the next tick.
- If `location` is `null` **or its world is `null`**, the task is routed to the global path instead (Folia
  global region scheduler, or the Paper behaviour above). Both are checked: `runAt(Location, ...)` bails to
  the global path on a null location, and the world-taking overload it delegates to bails again on a null
  world.

The inline-on-Paper detail matters when you write code that assumes the callback is deferred: on Paper it may
have already run by the next statement.

The method is a no-op when FarmersDelight is not loaded or `task` is `null`; see the availability section
above for when it throws instead. It has no return value and no cancellation handle.

```java
/** Folia-safe: touch the block from the region that owns it. */
public void doAtBlock(Location loc, Runnable task) {
    FarmersDelightApi.get().runAtLocation(loc, task);
}
```

## `void runLaterAtLocation(Location location, Runnable task, long delayTicks)`

Same routing as `runAtLocation`, delayed by `delayTicks`. The fallback when there is no usable location is
**not** the main thread on Folia — `SchedulerAdapter.runLaterAt` falls through to `runLater`, which is
platform-split in its own right:

- **Folia, with a usable `location`**: a delayed task on the region owning `location`. `delayTicks <= 0`
  becomes a plain `run` on that region (next region tick, not inline); otherwise `runDelayed` with the delay
  as given.
- **Folia, with `location` null or its world null**: the task goes to the **global region scheduler**, not to
  a main thread. `delayTicks <= 0` becomes a plain global `run` — i.e. it fires on the next global tick
  rather than after your delay; otherwise `runDelayed` with the delay as given. There is no main thread to
  fall back to on Folia at all.
- **Paper** (any `location`, including `null`): a delayed task on the main thread, with the delay clamped to
  a minimum of 0 ticks. **This 0-tick clamp is the Paper path only.**

The practical trap is passing a `null`/world-less location together with `delayTicks <= 0` on Folia and
expecting your delay to be honoured on a location-owning thread: you get a global-region task on the next
tick, and touching blocks or entities from it will throw.

No-op when FarmersDelight is not loaded or `task` is `null`; see the availability section above for when it
throws instead. Returns nothing — there is no handle, so a
delayed task cannot be cancelled through this api. If you need cancellation, use `runRepeating` and cancel
after the first run, or track a flag your task checks.

## `void runForEntity(Entity entity, Runnable task)`

Runs `task` on the thread that owns `entity`.

- **Folia**: the entity's own scheduler (`Entity#getScheduler().run`). A player, villager or item display is
  therefore touched on its region thread. An entity that is already retired rejects the task without running
  it; nothing is logged, and there is no callback to detect that (see "What is not exposed").
- **Paper**: inline when the calling thread is the primary thread, otherwise scheduled for the next tick. The
  entity argument only selects the Folia scheduler; on Paper everything is main-thread anyway.
- No-op when FarmersDelight is not loaded, `entity` is `null` or `task` is `null`.

Use this for player-bound work — inventory writes, client-bound item updates, GUI opens — instead of calling
`player.getScheduler()` yourself, so both platforms take the same path.

```java
/** Folia-safe: read the player's inventory on the player's own thread. */
public void inspectHand(Player player) {
    if (!FarmersDelightApi.get().isAvailable()) return;
    FarmersDelightApi.get().runForEntity(player, () -> {
        ItemStack held = player.getInventory().getItemInMainHand();
        // ...
    });
}
```

## `void runLaterForEntity(Entity entity, Runnable task, long delayTicks)`

Same routing as `runForEntity`, delayed by `delayTicks`.

- **Folia**: `runDelayed` on the entity's scheduler; `delayTicks <= 0` becomes a plain `run` on that scheduler
  (next entity tick, not inline).
- **Paper**: the entity is ignored and the task goes through the global path below — a main-thread task after
  `max(0, delayTicks)` ticks.
- A retired entity drops the task when it is dispatched; there is no retired callback and no handle to cancel.

## `void runLater(Runnable task, long delayTicks)`

Runs `task` once on the **global** path — for global state only, never for world, block or entity access.

- **Folia**: the global region scheduler, `runDelayed`; `delayTicks <= 0` becomes a plain global `run` (next
  global tick). There is no main thread to fall back to.
- **Paper**: `Bukkit.getScheduler().runTaskLater` on the main thread with the delay clamped to a minimum of 0.
- No-op when FarmersDelight is not loaded or `task` is `null`; no handle, so the task cannot be cancelled.

Equivalent to `runLaterAtLocation(null, task, delayTicks)` on Folia, but states the intent.

## `ApiTask runRepeating(Runnable task, long delayTicks, long periodTicks)`

Schedules a repeating task and returns the handle.

- **Folia**: the task runs on the **global region scheduler** — *not* bound to any location's region.
- **Paper**: a main-thread repeating task.
- `delayTicks` and `periodTicks` are each clamped to a minimum of 1 tick **on both platforms** — Paper via
  `Math.max(1L, ...)` around `runTaskTimer`, Folia via the same `Math.max(1L, ...)` around the global
  scheduler's `runAtFixedRate`. A period of `0` is a period of `1` either way.
- Returns `ApiTask.NOOP` (never `null`) when FarmersDelight is not loaded or `task` is `null`; see the
  availability section above for when it throws instead of returning `NOOP`.

This is the one place where the threading model really shows through. **A Folia global-region task must not
touch blocks, block entities or entities directly** — those belong to a region thread. The correct shape is a
repeating tick that hops per location:

```java
heartbeat = FarmersDelightApi.get().runRepeating(() -> {
    for (Location loc : trackedStations()) {
        FarmersDelightApi.get().runAtLocation(loc, () -> tickStation(loc));
    }
}, 20L, 20L);
```

On Paper this collapses to a plain main-thread loop, since `runAtLocation` executes inline there.

Call `runRepeating` from your `onEnable` after the `isAvailable()` gate. FarmersDelight's scheduler accessor
throws `IllegalStateException("Scheduler is not available")` if the adapter has not been built yet, which is
one more reason not to call the api before FarmersDelight is enabled.

### Holding and cancelling the handle

Store the `ApiTask` in a field and cancel it in `onDisable`. FDAddonTemplate keeps two:

```java
private ApiTask heartbeat;
private ApiTask buffBossbarTask;

@Override
public void onEnable() {
    // ...
    heartbeat = FarmersDelightApi.get().runRepeating(this::onHeartbeat, 20L, 20L * 60L);
    buffBossbarTask = FarmersDelightApi.get().runRepeating(buffBossbar::tick, 20L, 10L);
}

@Override
public void onDisable() {
    if (heartbeat != null) {
        heartbeat.cancel();
    }
    if (buffBossbarTask != null) {
        buffBossbarTask.cancel();
    }
}
```

`isCancelled()` reports the underlying task's state, so it also flips to `true` once the task has been
cancelled by a plugin shutdown.

## A real wrapper

BrewinAndChewin routes its repeating and its region-bound tasks through a small helper rather than calling the
api at each site — a useful pattern if you want a single place to swap implementations later. Three public
static methods, plus a private constructor:

```java
/** Folia-friendly scheduling, routed through FarmersDelight's addon API (works on Paper and Folia). */
public final class Schedulers {

    private Schedulers() {
    }

    public static ApiTask runRepeating(Plugin plugin, long periodTicks, Runnable task) {
        return FarmersDelightApi.get().runRepeating(task, 1L, periodTicks);
    }

    /** Runs on the region owning location (immediately on Paper's main thread). */
    public static void runAt(Plugin plugin, Location location, Runnable task) {
        FarmersDelightApi.get().runAtLocation(location, task);
    }

    public static void cancel(ApiTask task) {
        if (task != null) {
            task.cancel();
        }
    }
}
```

Note it is *not* the addon's only scheduling route, and do not copy it as if it were. It covers exactly the
two api calls it wraps. **Delayed** location-bound work calls `FarmersDelightApi.get().runLaterAtLocation(...)`
directly — `KegManager`, `KegListener` and `BrewinAdvancementListener` each do — because the helper has no
delayed method. Per-entity work goes through the api's own `runForEntity` / `runLaterForEntity` instead of
touching Folia's `Entity#getScheduler()` (see the two sections above).

One detail if you copy the shape: the `plugin` parameter on both wrapper methods is accepted and then unused.
The api resolves FarmersDelight's plugin instance itself, and the task is owned by FarmersDelight rather than
by your plugin — which is also why cancelling in your `onDisable` matters.

## What is not exposed

The internal scheduler adapter has more: entity scheduling with an explicit **retired callback**, async
execution (`tryRunAsync`) and region-bound repeating tasks.
**None of these are on the api surface** at the current revision. The api does expose `runForEntity`,
`runLaterForEntity` and the `isOwnedByCurrentRegion(Entity)` / `isOwnedByCurrentRegion(Location)` predicates
(use them to decide between running inline and hopping to the entity's scheduler), but without the retired
callback. If you need an async file write, use Bukkit's own async scheduler; if you need the
retired-callback shape, use Folia's `Entity#getScheduler()` directly.

## Threading of api calls generally

- Anything that reads or mutates a block, block entity or inventory must happen on the owning region thread
  under Folia. Wrap it in `runAtLocation`.
- `awardCraftingExperience(...)` handles this for you: it internally schedules onto the region that owns the
  supplied location before dropping orbs and firing its event.
- The packet item display calls (`createItemDisplay`, `updateItemDisplay`, `removeItemDisplay`) are
  documented as needing to be called on the region that owns the location under Folia.
- Registry-style calls — `registerRecipeType`, `registerCookingPotRecipe`, `registerAddonBlockNamespace`,
  `DebugToolRegistry.register`, `hasFeature`, `apiVersion` — touch concurrent collections only and carry no
  region requirement.

## Related pages

* [FarmersDelightApi entry point](farmersdelight-api.md)
* [Custom buffs and bossbars](buffs.md)
* [Getting started](getting-started.md)
