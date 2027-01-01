
[简体中文](../zh-cn/buffs.md)
# Custom buffs

Package: `com.huidu.farmersdelight.api.buff`

A *custom buff* is per-player state an addon keeps outside of vanilla `PotionEffect` — FarmersDelight's own
Comfort and Nourishment, Brewin' And Chewin's Tipsy / Sweet Heart / Raging / Intoxication. Because that state
lives in the addon's own maps, nothing vanilla can see it: a `milk_bucket` does not clear it, a relog does not
carry it, and a HUD plugin cannot read it.

The three types in this package solve exactly that. You implement `CustomBuff` and hand it to
`CustomBuffRegistry`. FarmersDelight handles milk curing, join/quit persistence, the `/fd buff` commands,
PlaceholderAPI output, change events, the icon HUD and ambient particles. `BuffBossbar` is optional.
Use it for legacy display channels or to supply exact progress to the icon HUD.

| Type | Shape | You |
| --- | --- | --- |
| `CustomBuff` | interface, `@ApiStatus.OverrideOnly` | implement it |
| `CustomBuffRegistry` | final class, static methods, `@ApiStatus.NonExtendable` | call it |
| `BuffBossbar` | final class, static methods, `@ApiStatus.NonExtendable` | call it |

`@ApiStatus.OverrideOnly` on `CustomBuff` means: implement the interface, but do not call another addon's
`CustomBuff` methods directly — go through the registry, which isolates exceptions and keeps the change-event
diff cache honest. `@ApiStatus.NonExtendable` on the other two is mechanically enforced anyway (both are
`final` with a private constructor).

## Implementing CustomBuff

Only three methods are abstract. Everything else has a default that degrades gracefully.

```java
String id();                                       // stable, namespaced: "myaddon:example_buff"
boolean isActive(Player player);
void remove(Player player);

default boolean apply(Player player, int level, int durationSeconds) { return false; }
default boolean isLowPriority()                    { return false; }
default int level(Player player)                   { return isActive(player) ? 1 : 0; }
default int remainingSeconds(Player player)        { return 0; }
default String nameKey()                           { return ""; }
default BuffDisplaySettings display()              { return BuffDisplaySettings.DEFAULT; }
default int effectColor()                          { return -1; }
default int particleColor(int level)               { return -1; }
default double particleChance(int level)           { return 1.0; }
default void saveState(Player player)              { }
default void restoreState(Player player)           { }
```

Rules the implementation must hold to:

- **Levels usually start at 1.** A value of `1` corresponds to potion amplifier 0. Level transitions treat
  `0` as absence. A stack-based buff such as Raging can remain active at zero stacks. The particle emitter
  checks `isActive(player)` and can pass level `0` to its color and probability methods.
- **Everything is idempotent.** `remove()` on a player who does not have the buff is a no-op; `isActive()`
  is `false` both before the first grant and after removal.
- **`apply()` returns whether the grant happened.** The default `false` means "this buff cannot be granted
  programmatically", which is what `/fd buff give` reports back to the admin. Implement it if you want the
  admin command to work for your buff.
- **`restoreState()` must be gap-filling.** FarmersDelight may retry it on join (see
  [Persistence](#persistence)), so it must return without touching anything when the buff is already active.
  The template's implementation opens with exactly that guard.
- Clear your own PDC keys on explicit removal and confirmed expiry. **Missing session state does not
  prove expiry.** Skip writes for unrestored or detached sessions.

Apply changes and report them on the thread that owns the player. Keep read-only callbacks cheap and
safe for concurrent use. External placeholder consumers can read per-ID values from other threads.

Persist **remaining seconds**, never an absolute tick or timestamp, so a restart cannot inflate or zero the
duration. This is the template's `ExampleCustomBuff`, trimmed:

```java
public final class ExampleCustomBuff implements CustomBuff, org.bukkit.event.Listener {

    public static final String ID = "myaddon:example_buff";

    private static final NamespacedKey PDC_LEVEL =
            Objects.requireNonNull(NamespacedKey.fromString("myaddon:example_buff_level"));
    private static final NamespacedKey PDC_REMAINING =
            Objects.requireNonNull(NamespacedKey.fromString("myaddon:example_buff_remaining"));

    private record State(java.lang.ref.WeakReference<Player> session, int level, long expiryEpochSeconds) {
    }

    private final Map<UUID, State> states = new ConcurrentHashMap<>();

    @Override
    public String id() {
        return ID;
    }

    @Override
    public boolean apply(Player player, int level, int durationSeconds) {
        if (player == null || level <= 0 || durationSeconds <= 0) {
            return false;
        }
        states.put(player.getUniqueId(), new State(new java.lang.ref.WeakReference<>(player), level, nowSeconds() + durationSeconds));
        return true;
    }

    @Override
    public boolean isActive(Player player) {
        return remainingSeconds(player) > 0;
    }

    @Override
    public void remove(Player player) {
        detach(player);
        player.getPersistentDataContainer().remove(PDC_LEVEL);
        player.getPersistentDataContainer().remove(PDC_REMAINING);
    }

    private State state(Player player) {
        State state = states.get(player.getUniqueId());
        return state != null && state.session().get() == player ? state : null;
    }

    private void detach(Player player) {
        State state = state(player);
        if (state != null) states.remove(player.getUniqueId(), state);
    }

    @org.bukkit.event.EventHandler(priority = org.bukkit.event.EventPriority.MONITOR)
    public void onQuit(org.bukkit.event.player.PlayerQuitEvent event) {
        detach(event.getPlayer());
    }

    @Override
    public int level(Player player) {
        State state = state(player);
        return state != null && state.expiryEpochSeconds() > nowSeconds() ? state.level() : 0;
    }

    @Override
    public int remainingSeconds(Player player) {
        State state = state(player);
        if (state == null) {
            return 0;
        }
        long remaining = state.expiryEpochSeconds() - nowSeconds();
        return remaining > 0 ? (int) remaining : 0;
    }

    @Override
    public String nameKey() {
        return "buff.myaddon.example";
    }

    @Override
    public void saveState(Player player) {
        if (state(player) == null) return;
        PersistentDataContainer pdc = player.getPersistentDataContainer();
        int remaining = remainingSeconds(player);
        if (remaining <= 0) {
            pdc.remove(PDC_LEVEL);
            pdc.remove(PDC_REMAINING);
            return;
        }
        pdc.set(PDC_LEVEL, PersistentDataType.INTEGER, level(player));
        pdc.set(PDC_REMAINING, PersistentDataType.INTEGER, remaining);
    }

    @Override
    public void restoreState(Player player) {
        if (isActive(player)) {
            return; // gap-filling: never overwrite a state already present (e.g. from a data-sync plugin)
        }
        PersistentDataContainer pdc = player.getPersistentDataContainer();
        Integer level = pdc.get(PDC_LEVEL, PersistentDataType.INTEGER);
        Integer remaining = pdc.get(PDC_REMAINING, PersistentDataType.INTEGER);
        if (level != null && remaining != null && level > 0 && remaining > 0) {
            apply(player, level, remaining);
        }
    }

    private static long nowSeconds() {
        return System.currentTimeMillis() / 1000L;
    }
}
```

Brewin' And Chewin' registers its four buffs as anonymous implementations that delegate straight into its
existing managers — a reasonable shape when the state already lives somewhere else:

```java
CustomBuffRegistry.register(new CustomBuff() {
    @Override public String id() { return "brewinandchewin:tipsy"; }
    @Override public int effectColor() { return 0xC98B0E; }
    @Override public int particleColor(int level) { return effectColor(); }
    @Override public boolean isActive(Player p) {
        return tipsyManager != null && tipsyManager.level(p.getUniqueId()) > 0;
    }
    @Override public void remove(Player p) {
        if (tipsyManager != null) tipsyManager.clearPlayer(p.getUniqueId());
    }
    @Override public boolean apply(Player p, int level, int durationSeconds) {
        return tipsyManager != null && tipsyManager.applyLevel(p, level, durationSeconds);
    }
    @Override public boolean isLowPriority() { return true; }
    @Override public int level(Player p) {
        return tipsyManager == null ? 0 : tipsyManager.level(p.getUniqueId());
    }
    @Override public int remainingSeconds(Player p) {
        return tipsyManager == null ? 0 : tipsyManager.remainingSeconds(p.getUniqueId());
    }
    @Override public String nameKey() { return "buff.brewinandchewin.tipsy"; }
    @Override public void saveState(Player p) {
        if (tipsyManager != null) tipsyManager.saveToPdc(p);
    }
    @Override public void restoreState(Player p) {
        if (tipsyManager != null) tipsyManager.restoreFromPdc(p);
    }
});
```

Note the null guards on the manager: the registry entry can outlive a manager that has already been stopped
during disable, and a buff method that throws is swallowed rather than reported.

## Registering and unregistering

```java
public final class MyAddon extends JavaPlugin {

    private final ExampleCustomBuff exampleBuff = new ExampleCustomBuff();

    @Override
    public void onEnable() {
        if (!FarmersDelightApi.get().isAvailable()) {
            getLogger().warning("FarmersDelight not available; addon features disabled.");
            return;
        }
        CustomBuffRegistry.register(exampleBuff);
        getServer().getPluginManager().registerEvents(exampleBuff, this);
    }

    @Override
    public void onDisable() {
        if (FarmersDelightApi.get().isAvailable()) {
            CustomBuffRegistry.unregister(exampleBuff);
        }
    }
}
```

Registration is keyed by `id()` and is idempotent: registering a second buff with an id already present
replaces the previous entry, which is what a live plugin reload naturally produces. `unregister` exists in two
forms — `unregister(CustomBuff)` removes only the exact registered instance (a stale instance cannot remove
its replacement) and `unregister(String id)` removes whatever is currently registered under the id. Keep the
registered instance and use the first form on disable, or use the string form when you only have the id.

Registration works even when the buff system is switched off in FarmersDelight's config; you simply get no
grants until an admin switches it back on. Never make registration conditional on `isSystemEnabled()`.

## The registry surface

All methods are static on `CustomBuffRegistry`.

| Method | Returns | Notes |
| --- | --- | --- |
| `register(CustomBuff buff)` | `void` | throws `NullPointerException` on a null buff or null `id()` |
| `unregister(CustomBuff buff)` | `void` | removes only when `buff` is the currently registered instance; no-op when absent, null, or replaced |
| `unregister(String id)` | `void` | removes the current entry for `id`; no-op when absent or null |
| `all()` | `List<CustomBuff>` | unmodifiable view over the live copy-on-write list; no allocation per call, safe to iterate during a concurrent register |
| `byId(String id)` | `CustomBuff` | `null` when not registered; O(1) |
| `isSystemEnabled()` | `boolean` | mirrors `enabled` in `buff-config.yml` |
| `apply(Player, String id, int level, int durationSeconds)` | `boolean` | `false` when the system is off, the id is unknown, the buff refused, or the buff threw |
| `clearAll(Player)` | `int` | count actually removed |
| `clearOne(Player)` | `CustomBuff` | removes exactly one, preferring non-low-priority; `null` when nothing was active |
| `activeBuffs(Player)` | `List<CustomBuff>` | fresh list, both priorities |
| `syncState(Player, String buffId)` | `boolean` | `true` when a level transition was detected |
| `syncState(Player, CustomBuff)` | `boolean` | same, for an instance you already hold |
| `syncAll(Player)` | `void` | syncs every registered buff |
| `saveAll(Player)` | `void` | calls every buff's `saveState`; no-op when the system is off |
| `restoreAll(Player)` | `void` | calls every buff's `restoreState`, then syncs; no-op when the system is off |
| `forget(Player)` | `void` | drops the player's level cache and stops the session's particle emitter |

Two members are annotated `@ApiStatus.Internal` and must not be called by an addon:
`setSystemEnabled(boolean)` (written by FarmersDelight's config load) and `syncTrackedPlayers()` (driven by
FarmersDelight's own 20-tick pass).

Every method that calls into a `CustomBuff` wraps the call and swallows `RuntimeException` per buff, so one
broken addon cannot abort a milk wipe, a save or a restore for the others. Nothing is logged when that
happens — a buff that silently does nothing is worth checking against this.

## What FarmersDelight drives for you

### Milk

FarmersDelight listens on `PlayerItemConsumeEvent` at `MONITOR` with `ignoreCancelled = true`, on the
consuming player's region thread:

- **`minecraft:milk_bucket`** calls `clearAll(player)` — vanilla "milk wipes everything" semantics extended
  to custom state. Each removal is followed by a `syncState`, so change events fire immediately.
- **any custom item carrying the CraftEngine tag `farmersdelight:milk`** (FarmersDelight's `milk_bottle`)
  removes exactly **one** curable thing, chosen uniformly at random from a pool of *every active vanilla
  potion effect plus every active non-low-priority custom buff*. Low-priority buffs form a fallback pool used
  only when that primary pool is empty.

Two details worth knowing, neither of which the javadoc spells out:

- The milk-bottle path does **not** call `CustomBuffRegistry.clearOne`. It builds its own pool through
  `activeBuffs(player)` so vanilla potion effects compete on equal weight with custom buffs — `clearOne`
  alone would never consider vanilla effects. `clearOne` is offered to addons but is not used anywhere inside
  FarmersDelight.
- Because that path calls `buff.remove(player)` directly, it does **not** sync the transition. The resulting
  `FarmersDelightBuffChangeEvent` therefore arrives from the periodic sync pass instead, up to 20 ticks
  later. Do not rely on a milk-bottle cure being reported in the same tick.

`isLowPriority()` returning `true` is what puts a buff in the fallback pool. Brewin' And Chewin' sets it on
Tipsy so a milk bottle cures a real debuff first and only sobers you up as a last resort, mirroring the
original mod's `brewinandchewin:low_priority/milk_bottle` effect tag.

### Persistence

Persistence is centralised, so you never register a join or quit listener for your buff.

| Moment | What runs |
| --- | --- |
| `PlayerJoinEvent` (`MONITOR`) | `restoreAll(player)` |
| after `buff-config.yml` `persistence.restore-retry-delay-ticks` | Retry only missing buffs for the same online player session on its entity scheduler |
| `PlayerQuitEvent` (`LOWEST`) | `saveAll(player)` |
| `PlayerQuitEvent` (`MONITOR`) | `forget(player)` |
| FarmersDelight disable | `saveAll` for every online player, before buffs are unregistered |

The retry exists for whole-profile sync plugins (HuskSync, MySQLPlayerDataBridge and friends) that apply the
synced PDC a moment *after* join. It defaults to 40 ticks and is disabled by setting the key to `0`. A buff restored on the first pass, currently active, explicitly cleared or applied through the registry is excluded.
Death, logout or a new login invalidates the pending retry.

The quit save runs at `LOWEST` so your PDC writes land before a sync plugin snapshots the
player. Because the state lives in the player's PDC, a buff persisted this way rides a whole-PDC sync across
a proxy network for free.

Runtime disable may skip quit events. Brewin' And Chewin' saves **its own buff instances** before
detaching their managers. Avoid calling `saveAll` in addon shutdown, as that also touches other addons.
On Folia, save directly only on the player's owner. Otherwise schedule on the entity with a still-enabled
dependency, accounting for rejection, retirement and timeout. Invalidate late callbacks and log incomplete
saves. Never wait for another region on a region thread. If the system is off, preserve unrestored PDC data.

### Change events

`com.huidu.farmersdelight.api.event.FarmersDelightBuffChangeEvent` fires when a registered buff's level on a
player *really* moves: gained (`0` to `N`), lost (`N` to `0`), or shifted between two non-zero levels. It does
**not** fire on a plain duration refresh, which is by far the most common update.

If your addon changes state directly, call `syncState` on the player's owning thread after the update,
even when the HUD is disabled. It can start ambient particles for an active zero-stack buff.
The return value reports a level transition. An unchanged level returns `false` and emits no change event.

```java
// after your own code mutates the buff's state
CustomBuffRegistry.syncState(player, ExampleCustomBuff.ID);
```

The registry already syncs successful `apply`, `clear`, `clearAll`, `clearOne` and `restoreAll` calls.

A buff that simply runs out of time expires inside whoever owns the timer, and none of those paths go through
the registry. FarmersDelight therefore runs an internal pass every **20 ticks** that re-syncs every player the
diff cache still holds a level for, each on that player's own scheduler. That pass is what reports the loss
half of the transition. It is only armed while the buff system is enabled, and it returns on the first read
when nobody is buffed.

The event is **not cancellable** (it extends `Event`, not `Cancellable`) — the change has already happened.
Dispatch thread: if the transition is detected on the primary thread the event is called inline there;
otherwise the finished event is handed to the global region scheduler and delivered from it, because Bukkit
rejects a synchronous event dispatched off a tick thread. So on Folia a listener may see this event on the
global region thread and must not assume it owns the player's region. Listener exceptions are swallowed.

Fields: `getPlayerId()`, `getPlayerName()` (may be `null`), `getBuffId()`, `getPreviousLevel()`,
`getNewLevel()`, `getRemainingSeconds()`, plus the convenience predicates `isGained()` and `isLost()`. Note
it carries a `UUID`, not a `Player`.

### Admin command and placeholders

`/fd buff give <player> <buffId> [seconds] [level]` calls `CustomBuffRegistry.apply`. Implement `apply()` to support grants. Full IDs take priority, and a unique short name is also accepted. Ambiguous short names are rejected instead of selecting the first registration, so use the full ID. Tab completion lists full namespaced IDs only, while a unique short name can still be typed manually. Use `/fd buff list [page]` to inspect exact IDs. `/fd buff clear <player> [buffId]` checks each selected active effect and reports actual removals, including partial success. See [Command permissions and examples](../../server-guide/en/commands.md).

When PlaceholderAPI is installed, every registered buff is exposed under the `farmersdelight` identifier:

```text
%farmersdelight_buff_<ns>_<id>_active%     1 / 0
%farmersdelight_buff_<ns>_<id>_level%      effective level, 0 when inactive
%farmersdelight_buff_<ns>_<id>_time%       remaining seconds
%farmersdelight_buff_<ns>_<id>_time_fmt%   m:ss, or h:mm:ss past an hour
%farmersdelight_buff_<ns>_<id>_name%       translated display name, server locale
%farmersdelight_buff_<ns>_<id>_icon%       CE image id, for example default:emoji_smiley
%farmersdelight_buff_<ns>_<id>_priority%   display order; higher values appear first
%farmersdelight_buff_<ns>_<id>_category%   beneficial, harmful or neutral
%farmersdelight_buff_<ns>_<id>_show_duration%      1 / 0
%farmersdelight_buff_<ns>_<id>_show_amplifier%     1 / 0
%farmersdelight_buff_<ns>_<id>_visible%    1 / 0
%farmersdelight_buff_count%                number of active buffs on the player
```

`<ns>_<id>` is your buff id with the colon replaced by an underscore, so `brewinandchewin:sweet_heart`
becomes `brewinandchewin_sweet_heart`. These read `level()`, `remainingSeconds()` and `nameKey()` — that is
what those three defaults are for, and leaving them unimplemented gives a HUD nothing but `0` and your raw
id. This is a hot path (HUD plugins evaluate placeholders per player per tick), so keep them cheap map reads.

### Icon-HUD metadata

`CustomBuff.display()` returns `BuffDisplaySettings`. The default keeps the buff visible, shows its duration, and
uses no icon. An addon can set a CraftEngine image ID, order, whether to show duration and amplifier, a category
(`beneficial`, `harmful`, `neutral`) and visibility:

```java
@Override
public BuffDisplaySettings display() {
    return new BuffDisplaySettings("myaddon:buff/example", 10, true, true, "beneficial", true);
}
```

Admins can override these fields by full buff ID under `display.buffs` in `buff-config.yml`. The original
`icon` uses an image ID from an installed CraftEngine pack for the legacy `combined` layout and PlaceholderAPI.
The icon HUD has a separate `hud-icon` with fixed dimensions.

### Meter color and ambient particles

These optional `CustomBuff` methods are available with `FarmersDelightApi.get().hasFeature("buff-particles")`.
Use a matching API jar to compile overrides. Older implementations inherit the defaults when run on updated
FD. API revision 4 alone does not guarantee that this feature is available.

| Method | Value | Default |
| --- | --- | --- |
| `effectColor()` | RGB integer from `0x000000` to `0xFFFFFF` for the icon HUD meter | `-1` uses the shared palette |
| `particleColor(int level)` | RGB at the current level for a vanilla `ENTITY_EFFECT` particle | `-1` hides ambient particles |
| `particleChance(int level)` | Probability from 0 to 1 after selection | `1.0` always emits when selected |

FD selects one eligible buff uniformly per player per interval and rolls its probability once. A failed
roll produces no particle. The emitter runs on the player scheduler and rechecks registration, activity and
level. The player and same-region tracking players are the potential recipients. Spectators and dead players
emit nothing. Invisible players are hidden by default. An addon needs no separate particle timer.

In `buff-config.yml`, `particles` and `display` are top-level sections. Particles are independent of
`display.enabled`, `display.backend` and HUD visibility. Under `particles.buffs.<namespace:id>`, `enabled: false`
disables that effect's particles. A quoted `color` overrides the particle color only. With `enabled: true`
and no explicit color, FD falls back to `effectColor()` when the addon returns `-1` for `particleColor`.
An explicit `chance` replaces the level-dependent probability. Zero excludes the buff from selection.
See [First config tweaks](../../server-guide/en/first-config.md) for YAML examples.

Brewin' And Chewin' uses vanilla particles to approximate the mod's custom sprites. Tipsy uses gold.
Raging uses four red shades for stacks 0–1, 2, 3 and 4 or more. At zero stacks it emits only 1 in 12
times when selected. Sweet Heart and Intoxication supply HUD colors and leave particles hidden.

### Choosing a display

New configurations default to `icon_hud`. Existing servers keep an explicit `bossbar` setting. To switch,
change `display.backend` in `buff-config.yml`, update FD's CraftEngine resources, regenerate the resource
pack and have players load it. Changing the YAML alone leaves the old client fonts in place.
Merge this example for `myaddon:example_buff` into your existing `display` section.

```yaml
display:
  enabled: true
  backend: icon_hud
  hud-max-icons: 8
  overflow:
    mode: rotating
    fixed-icons: 4
    rotation-interval-ticks: 80
    show-count: true
  buffs:
    'myaddon:example_buff':
      icon: myaddon:buff/example
      hud-icon: myaddon:buff_hud_example_buff
      priority: 10
      show-duration: true
      show-amplifier: true
      visible: true
```

| `display.backend` | Behaviour |
| --- | --- |
| `icon_hud` | FD draws one BossBar per row with icons or plain text, depending on the player's connection. No external HUD plugin or PlaceholderAPI required |
| `external` | FD publishes the HUD snapshot without sending a bar. `betterhud`, `mythichud` and `custom-nameplates` are aliases for this mode. Configure placeholders in the plugin that draws the bar |
| `bossbar` | Keeps legacy addon feeds and the `stacked`, `rotating` and `combined` layouts |
| `none` | Turns off the display while buffs remain active |

`icon_hud` normally shows icons, individual progress indicators and countdowns. Players whose connections complete the CE Bedrock extension handshake get plain text and a native progress bar. For example, if two effects on a row have 25% and 60% of their respective durations left, the bar shows 25%. Older CE versions that cannot report a handshake keep the icons. An explicit `bossbar` setting keeps the legacy channels and layouts.

`display.hud-max-icons` sets the number of icons per row (1–8, default 8). Upgrades keep your existing value.
Higher `priority` values appear first. On overflow, ties favour harmful effects, then effects with
1–10 seconds left and duration display enabled, then sort by ID. The numbers in this example refer to
positions in that display order.

| `display.overflow.mode` | Example with 10 visible buffs and 8 icons per row |
| --- | --- |
| `rotating` (default) | Page 1 shows 1–8. Page 2 shows 1–4, 9, 10, 5, 6. The last page wraps to the start of the rotating group to fill spare slots. Both pages show `+2` |
| `compact` | Always shows 1–8 and `+2` |
| `multiple_rows` | Shows 1–8 on the first row and 9, 10 on the second at the same time |

`display.overflow.fixed-icons` pins the first 4 icons by default, up to the row size minus one.
Set it to 0 to rotate whole pages. `display.overflow.rotation-interval-ticks` defaults to 80 ticks
(4 seconds at 20 TPS) with a minimum of 20 ticks. Both settings apply only to `rotating`.
The HUD checks the page every 20 ticks and on explicit updates. Pages change on the first refresh after the interval elapses.
Set `display.overflow.show-count` to `false` to hide `+N`. The count placeholder still reports the total.
The legacy `bossbar` backend uses its own timer, `display.rotation-interval-ticks`.

### Icon backgrounds and transparent BossBars

Each icon has a frame, each row has a strip under the icons, and the vanilla BossBar sits behind the strip.
This example gives icons a translucent frame and harmful effects a red border.

```yaml
display:
  background:
    icon-opacity: 50
    color: '#414144'
    border-color: '#29292C'
    harmful-border-color: '#C95454'
    rail: true
    bossbar-color: WHITE
```

* `icon-opacity` controls the fill and border. Choose `0`, `25`, `50`, `75` or `100` (default). At `0`, the icon and any enabled progress, time and level indicators remain visible.
* `color` sets the fill and `border-color` sets the default border. Use `beneficial-border-color`, `harmful-border-color` or `neutral-border-color` to override the border for a buff's `category`. Quote `#RRGGBB` values.
* `rail: true` covers the vanilla BossBar with FD's strip. If your pack already makes one vanilla bar colour transparent, set `rail: false` and choose that `bossbar-color`, for example `YELLOW`. Hiding the strip alone exposes the vanilla bar.
* FD leaves vanilla textures intact and cannot set the order of bars across plugins. A texture replacement affects all bars of that colour. If another plugin manages bar order, consider letting it draw the HUD through `external`.

To replace all icon frames, edit `fill.png` (112 × 22, with a 28 × 22 cell including the progress track) and
`border.png` (128 × 26, with a 32 × 26 cell) under `assets/farmersdelight/textures/font/buff_background/` in FD's pack.
The four cells in each image represent 25%, 50%, 75% and 100% opacity from left to right. Keep at least one pixel
with nonzero alpha in the last column of each cell to prevent subsequent icons from shifting.

### Addon icons and upgrades

For `myaddon:example_buff`, put a transparent 18 × 18 PNG without a frame at
`resourcepack/assets/myaddon/textures/font/buff_effect/example_buff.png` in the addon pack.
Register it in `configuration/buff_hud.yml`.

```yaml
images:
  myaddon:buff_hud_example_buff:
    file: myaddon:font/buff_effect/example_buff.png
    height: 9
    ascent: 9
    font: myaddon:buff_icons_9
```

The default image ID is `<ns>:buff_hud_<path>`. Set `display.buffs.<ns:id>.hud-icon` to select another image.
FD uses a generic icon if the image is missing. The font suffix tells FD how many pixels the client advances
after drawing the glyph. Let R be the rightmost column containing a pixel with nonzero alpha, counting from 1 on the left.
For these 18 × 18 images, use `floor(R / 2 + 0.5) + 1`. Choose `<ns>:buff_icons_9` for R = 15 or 16 and
`<ns>:buff_icons_10` for R = 17 or 18. Reposition narrower artwork on its canvas if necessary.

FD treats the original `<ns>:buff_icons` and other font names as 32 × 26 images with built-in frames,
`height: 13`, `ascent: 10` and an advance of 17. FD skips drawing a second frame.
`icon-opacity` cannot change a frame baked into the image.

Update FarmersDelight and any installed copies of Brewin' And Chewin' and Fruits Delight together.
With auto-completion enabled, each module installs missing files and migrates known default icons in `configuration/buff_hud.yml`.
Both the old fields and the old PNG's SHA-256 must match the defaults, with no conflict at the new image path.
The module saves a `*.bak` beside the file before writing. Later startups skip migrated entries.

If auto-completion is off, entries or images were customized, the old PNG is missing, or the new image conflicts, follow the [buff icon upgrade guide](../../server-guide/en/migration.md#upgrading-buff-icons) to review and merge the changes manually.
Rebuild and distribute the CE resource pack and have players load it. For later color or display changes in `buff-config.yml`, use `/fd reload config`.

### External BossBars and HUD placeholders

To let another plugin draw the bar, install PlaceholderAPI, keep `enabled: true` and `display.enabled: true`,
set `display.backend` to `external` or one of its aliases and run `/fd reload config`. Configure the title in the HUD plugin.
External mode and `icon_hud` publish HUD snapshots when display is enabled. The placeholders below
read the latest snapshot by UUID, published on the thread that owns the player.
Per-ID placeholders and `%farmersdelight_buff_count%` keep their existing behaviour. The latter also counts
hidden active buffs.

| Placeholder | Value |
| --- | --- |
| `%farmersdelight_buff_hud%` | First row of the current page as plain text |
| `%farmersdelight_buff_hud_mini%` | First row of the current page as a complete MiniMessage title with fonts and offsets |
| `%farmersdelight_buff_hud_count%` | All visible active buffs, including those off the current page |
| `%farmersdelight_buff_hud_page%`, `%farmersdelight_buff_hud_pages%` | Current page number (starting at 1) and total pages |
| `%farmersdelight_buff_hud_rows%` | Number of rows on the current page. Use this to hide unused bars in multi-row mode |
| `%farmersdelight_buff_hud_row_2%`, `%farmersdelight_buff_hud_row_2_mini%` | Second row as plain text and as a complete MiniMessage title. Row numbers start at 1 |
| `%farmersdelight_buff_hud_slot_1_id%` | First buff's full ID in the complete visible list. Slots start at 1, ordered by descending priority then ascending ID. Changing pages keeps the same slot numbers |
| `%farmersdelight_buff_hud_slot_1_icon%`, `%farmersdelight_buff_hud_slot_1_name%` | Icon ID and name |
| `%farmersdelight_buff_hud_slot_1_time%`, `%farmersdelight_buff_hud_slot_1_time_fmt%` | Remaining seconds and formatted time (`m:ss` or `h:mm:ss`) |
| `%farmersdelight_buff_hud_slot_1_level%`, `%farmersdelight_buff_hud_slot_1_progress%` | Level and remaining percentage (integer 0–100 without a percent sign) |
| `%farmersdelight_buff_hud_slot_1_show_duration%`, `%farmersdelight_buff_hud_slot_1_show_amplifier%` | Whether to show duration and level (`1` or `0`). Raw values remain available |

Use `slot_N` fields to build a custom layout, or row placeholders to follow FD's page and display order.
For example, use `[%farmersdelight_buff_hud_page%/%farmersdelight_buff_hud_pages%] %farmersdelight_buff_hud%`
for a plain-text title with a page indicator. Multi-row mode has one page. Use `%farmersdelight_buff_hud_row_2%`
for the second bar and hide it when the row count drops below 2.
With no player, snapshot, matching row or slot, text is empty, numbers return `0` and `time_fmt` returns `0:00`.
An external plugin can hide the whole bar when `%farmersdelight_buff_hud_count%` returns `0`.

For a graphical title, use **`%farmersdelight_buff_hud_mini%` as the entire title**. Expand PlaceholderAPI
before parsing MiniMessage. Prefixes and suffixes can shift the graphics. Clients need the updated CE pack.
The `_mini` title includes the frames and strip configured in `display.background`. Choose the native bar colour
in the external plugin. FD's `bossbar-color` only affects bars it sends itself. Use plain text or slot values
if a plugin cannot preserve fonts and spacing. The following examples are based on upstream documentation
and source. Their rendering has yet to be tested in game.

#### BetterHud text example

Enable PlaceholderAPI before BetterHud starts. Try this line in an existing BetterHud text layout.

```yaml
pattern: '[papi:farmersdelight_buff_hud]'
```

[BetterHud's Bukkit implementation](https://github.com/toxicity188/BetterHud/blob/8f4b11dc4ffb30aeb4fb35632bb6ec1734546d76/bootstrap/bukkit/src/main/kotlin/kr/toxicity/hud/bootstrap/bukkit/BukkitBootstrapImpl.kt#L236-L247)
adds the surrounding `%` characters. For a custom layout, combine `[papi:farmersdelight_buff_hud_slot_1_name]`
and `[papi:farmersdelight_buff_hud_slot_1_time_fmt]`.
BetterHud applies its own fonts and width calculations, so start with plain text or slot values.
Its [`shader.yml`](https://github.com/toxicity188/BetterHud/blob/8f4b11dc4ffb30aeb4fb35632bb6ec1734546d76/common-resources/shader.yml#L1)
defaults to a transparent yellow bar. `merge-boss-bar` controls how BetterHud incorporates bars from other plugins.
For CE pack generation, check [`merge-with-external-resources`](https://github.com/toxicity188/BetterHud/blob/8f4b11dc4ffb30aeb4fb35632bb6ec1734546d76/bootstrap/bukkit/src/main/kotlin/kr/toxicity/hud/bootstrap/bukkit/compatibility/craftengine/CraftEngineCompatibility.kt#L30-L45)
and both installed versions separately.

#### MythicHUD text example

Set the title in an existing [text layer](https://wiki.mythiccraft.io/mythichud/Components/Asset-Layers).

```yaml
text: '%farmersdelight_buff_hud%'
```

To draw progress for the first slot, set `value: '%farmersdelight_buff_hud_slot_1_progress%'` and
`max: '100'` in a [custom listener](https://wiki.mythiccraft.io/mythichud/Listeners).
[MythicHUD's configuration](https://wiki.mythiccraft.io/mythichud/Plugin-Configuration) describes
`boss-bar.color` as the passthrough bar colour. Check the actual client pack for transparent textures.

#### Custom-Nameplates graphical title example

Enable `modules.bossbars`. This example assumes the final pack makes yellow bars transparent
and FD uses `rail: false`. Add this entry to Custom-Nameplates' [`configs/bossbar.yml`](https://github.com/Xiao-MoMi/Custom-Nameplates/blob/cfef863636aac2521486c269a6180de3ad1de7b4/backend/src/main/resources/configs/bossbar.yml).

```yaml
fd_buffs:
  color: YELLOW
  overlay: PROGRESS
  progress: 0
  text: '%farmersdelight_buff_hud_mini%'
  conditions:
    '>':
      value1: '%farmersdelight_buff_hud_count%'
      value2: '0'
```

Match the entry's colour to [`resource-pack.transparent-bossbar.color`](https://github.com/Xiao-MoMi/Custom-Nameplates/blob/cfef863636aac2521486c269a6180de3ad1de7b4/backend/src/main/resources/config.yml#L68-L71).
For a second row, copy it under another key, change the text to `%farmersdelight_buff_hud_row_2_mini%`
and test whether `%farmersdelight_buff_hud_rows%` is greater than `1`.

### The master switch

Config key `enabled` in FarmersDelight's `buff-config.yml` mirrors into `CustomBuffRegistry.isSystemEnabled()`
on every load and reload. While it is `false`:

- `register` / `unregister` still work normally;
- `apply` returns `false`, `saveAll` and `restoreAll` are no-ops;
- FarmersDelight stops its effect ticker, 20-tick sync pass and ambient particles.
- every `BuffBossbar` call is a no-op.

`saveAll` is gated: switching the system off clears built-in live effects and skips addon restoration, and an ungated save would
write that emptiness over the player's stored buffs on their next quit and destroy them permanently. Skipping
the write leaves what is stored intact, ready for the switch being turned back on.

Read `isSystemEnabled()` to skip your own per-tick buff work entirely:

```java
if (!CustomBuffRegistry.isSystemEnabled()) {
    return;
}
```

## BuffBossbar

`BuffBossbar` accepts per-player buff updates. Addons push a title, progress and style with a stable
`NamespacedKey`. The admin chooses how FD displays them in `buff-config.yml`.

```java
public static boolean isEnabled();

public static void update(Plugin owner, Player player, NamespacedKey key,
                          Component title, float progress,
                          BossBar.Color color, BossBar.Overlay overlay);

public static void hide(Plugin owner, Player player, NamespacedKey key);

public static void hideAll(Plugin owner, Player player);

public static BossBar.Color parseColor(String raw, BossBar.Color fallback);
public static BossBar.Overlay parseOverlay(String raw, BossBar.Overlay fallback);
```

`isEnabled()` tells addons whether FD accepts updates. It stays `true` in `external` mode and its aliases
while the manager is running with both switches enabled, so addons can still supply accurate progress.
It returns `false` when the manager is stopped, `enabled: false`, `display.enabled: false` or
`display.backend: none`.

For the icon HUD and external modes, register a `CustomBuff` and use its `id()` as the key when pushing
`progress` (the remaining fraction from 0 to 1). FD uses the supplied fraction when available. Without a
feed, it estimates the full duration from the first remaining time it observes. It starts a new estimate
on reapplication after expiry, a duration extension or a level change. Switching backends mid-effect can
therefore show a full meter initially. `show-duration: false` hides both the countdown and the meter.

The legacy `bossbar` backend reuses the bar for each `(player, key)`, clamps progress to `[0,1]`, rounds
it to a 1/128 grid and skips unchanged updates. A `null` title becomes empty, a `null` color becomes
`WHITE` and a `null` overlay becomes `PROGRESS`.

Colors are `PINK, BLUE, RED, GREEN, YELLOW, PURPLE, WHITE`. Overlays are `PROGRESS, NOTCHED_6, NOTCHED_10,
NOTCHED_12, NOTCHED_20`. `parseColor` and `parseOverlay` accept those case-insensitively with hyphens or
underscores and return the specified fallback on invalid input.

Use `FarmersDelightText.translatable(key, args...)` for the legacy title so each viewer's client can render it
in its own language. Keep `nameKey()` as a plain name and use a separate title key with `%s` for the duration.

This example uses a 60-second buff and a translation of `Example [%s]` for `buff.myaddon.example_buff.title`.

```java
private static final NamespacedKey KEY =
        Objects.requireNonNull(NamespacedKey.fromString("myaddon:example_buff"));
private static final float FULL_SECONDS = 60f;

public void push(Player player) {
    if (!BuffBossbar.isEnabled()) return;
    int remaining = buff.remainingSeconds(player);
    if (remaining <= 0) {
        BuffBossbar.hide(plugin, player, KEY);
        return;
    }
    Component title = FarmersDelightText.translatable("buff.myaddon.example_buff.title",
            FarmersDelightText.formatDuration(remaining));
    float progress = Math.clamp(remaining / FULL_SECONDS, 0f, 1f);
    BuffBossbar.update(plugin, player, KEY, title, progress,
            BossBar.Color.YELLOW, BossBar.Overlay.PROGRESS);
}
```

Call `push(player)` on the thread that owns the player. From a global task, use
`FarmersDelightApi.get().runForEntity(player, () -> push(player))` before reading player state.
For example, update active players every 10 ticks and cancel the repeating task on addon disable.

- Use `hide(plugin, player, KEY)` to remove your own feed. `hideAll(owner, player)` clears every addon bar
  FD manages for this player, regardless of `owner`. Independently created BossBars remain untouched.
- Legacy manual feeds need an explicit `hide` when updates stop. In icon HUD and external modes, remove
  the expired state and call `CustomBuffRegistry.syncState(player, buff)` to reflect the change in the HUD.
- With `bossbar`, `display.channels` accepts any combination of `bossbar`, `actionbar` and `tab_footer`.
  Set `display.layout-mode` to `stacked` (all at once), `rotating` (one at a time, using
  `rotation-interval-ticks`) or `combined` (one shared title).

## Related pages

* [Text and messages](text-and-messages.md)
* [Scheduling](scheduling.md)
* [Events](events.md)
* [Config updates](config-updates.md)
