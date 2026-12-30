
[简体中文](../zh-cn/advancements.md)
# Advancements

Package: `com.huidu.farmersdelight.api.advancement`

| Type | Kind | `@ApiStatus` |
| --- | --- | --- |
| `FarmersDelightAdvancements` | static facade, `final`, private constructor | none |
| `AdvancementAvailability` | availability enum | none |
| `AdvancementTree` | fluent builder, `final`, package-private constructor | none |

Stable, addon-facing access to FarmersDelight's UltimateAdvancementAPI (UAA) integration. Two distinct
uses:

1. Grant, revoke and check **FarmersDelight's own** built-in advancements by id.
2. Register **your own advancement tab** from plain data, then grant and check it with the
   `tabId`-prefixed overloads.

**No UAA types cross this boundary.** The builder and the definition objects reference only Bukkit and
`java` types, so your addon compiles and loads even when UAA is absent. FarmersDelight performs the
UAA-bound build later, and rebuilds it across `/fd reload`.

`AdvancementTree` has a package-private constructor — you obtain one only from
`FarmersDelightAdvancements.tree(String)`, never with `new`.

## Availability

```java
public static AdvancementAvailability availability();
public static boolean isAvailable();
```

`isAvailable()` is equivalent to `availability() == AdvancementAvailability.AVAILABLE`. FD must be running
with `advancements.enabled` turned on and UAAPI enabled. Other results are `PLUGIN_UNAVAILABLE`,
`DISABLED_BY_CONFIG` and `API_NOT_INSTALLED`. Missing automatic layout still allows registration.
The enum retains `API_PATCH_MISSING` for older addons. When unavailable, `has` and `register()` return
`false` and grant, revoke and display calls do nothing. Use `logName()` to report the reason.

```java
var state = FarmersDelightAdvancements.availability();
if (state != AdvancementAvailability.AVAILABLE) {
    log.info("Advancements unavailable (" + state.logName() + ")");
    return false;
}
```

### CE packs and layout

Declare a tree under the `farmersdelight_advancements` root key in a YAML file under `configuration/`.
Keep the `farmersdelight_` prefix. The namespace defaults to the pack's `namespace` in `pack.yml`.
Use `farmersdelight_advancements#<namespace>:` to define trees for multiple namespaces in one pack.
Each node can specify `experience: <amount>`. The default is zero.

Built-in tabs, CE packs and Java `AdvancementTree` definitions all use the layout supported by the installed UAAPI build.

* Automatic layout positions the entire tree using the parent relationships left after filtering, even if you supplied `x` and `y`.
* Without automatic layout, FD uses the declared coordinates. Missing CE coordinates default to `0`. Give each node a distinct position to prevent overlaps.
* For CE and Java addons, FD replaces negative values, `NaN` and either infinity with `0` independently on each axis. A valid value on the other axis is preserved.

## FarmersDelight's own tab

```java
public static void    award(Player player, String advancementId);
public static void    awardCriteria(Player player, String advancementId, String criterion);
public static void    revoke(Player player, String advancementId);
public static boolean has(Player player, String advancementId);
public static void    showFarmersDelightTab(Player player);
```

`advancementId` is the bare id, without a namespace or tab prefix. The built-in tab declares 21 nodes.
The visible set depends on configuration and loaded content.

* The root node is `root`.
* Cooking includes `place_campfire`, `use_skillet`, `place_skillet`, `place_cooking_pot`, `eat_nourishing_food`, `place_feast` and `master_chef`.
* Farming includes `get_fd_seed`, `get_mushroom_colony`, `plant_rice`, `plant_all_crops`, `harvest_ropelogged_tomato` and `hit_raider_with_rotten_tomato`.
* The knife and harvesting branch includes `craft_knife`, `get_ham`, `harvest_straw`, `use_cutting_board`, `obtain_netherite_knife`, `place_organic_compost` and `get_rich_soil`.

Two advancements have multiple tasks.

- `master_chef` — its criteria are the 27 FarmersDelight dish item names (`mixed_salad`, `cooked_rice`,
  `beef_stew`, … `gleaming_salad`), each granted by eating that dish.
- `plant_all_crops` — its criteria are the 19 crop names (`wheat`, `beetroot`, `carrot`, `potato`, `cabbage`,
  `tomato`, `onion`, `rice`, `melon`, `pumpkin`, `sweet_berries`, `sugar_cane`, `kelp`, `cocoa`,
  `nether_wart`, `chorus_flower`, `brown_mushroom`, `red_mushroom`, `glow_berries`), each granted by planting
  it. Its vanilla subtasks are what keep it obtainable regardless of what happens to the FarmersDelight
  crops.

That matters for the two rules below: **both** of these expand to all their subtasks when awarded by id, and
`awardCriteria` is the way to grant a single one of either.

Awarding any non-root advancement auto-grants the tab root first, so a player who somehow lacks it does
not end up with an orphaned node.

Awarding a **multi-task** advancement by its id grants *every* one of its tasks. To grant a single
subtask, use `awardCriteria`.

An unknown `advancementId` is ignored; FarmersDelight logs it only when its debug mode is on.

## Building an addon tab

```java
public static AdvancementTree tree(String tabId);
public static void            unregister(String tabId);
```

`tree(tabId)` creates a builder. Choose a unique `tabId` for your addon. FD reserves `farmersdelight`.
The project fork supports replacing a tab managed by FD. Without automatic layout support, registering
an already loaded tab again returns `false` and leaves the existing tab in place. Call `unregister(tabId)`
from `onDisable` to remove your definitions and tab.

### The builder

```java
public AdvancementTree root(String id, ItemStack icon, String title, String description, String background);

public AdvancementTree advancement(String id, String parentId, ItemStack icon, String title,
                                   String description, String frame, float x, float y);

public AdvancementTree multiTask(String id, String parentId, ItemStack icon, String title,
                                 String description, String frame, float x, float y, List<String> criteria);

public AdvancementTree requires(String advancementId, String... craftEngineIds);
public AdvancementTree requiresCriterion(String advancementId, String criterion, String... craftEngineIds);

public AdvancementTree experience(String advancementId, int experience);

public boolean register();
```

* Declare one `root`. Its default coordinates are `(0, 0)` and its frame is `task`. Automatic layout
  also moves the root. Pass a texture path for `background` or `null` for the default.
* `frame` is one of `"task"`, `"goal"`, `"challenge"`.
* `x` / `y` are `float` grid coordinates — passing int literals is fine, they widen.
* `multiTask` completes when every named criterion has been granted.
* `experience` declares the experience given on completion, mirroring the original mod's `rewards.experience` (for
  example BAC's `cook_fiery_fondue` 50, `crafting_problem` 100 and `chef_of_the_ages` 100). It is given once when the
  advancement completes — a multi-task one when the last criterion is granted — so partial `awardCriteria` calls give
  nothing; zero or a negative value clears the declaration. A CE pack's advancement entry accepts
  `experience: <amount>` too.
  The experience belongs to the advancement definition: a Java addon calls `AdvancementTree#experience(id, amount)`,
  and a CE pack's advancement entry carries `experience: <amount>`. An advancement that declares none gives none
  (FarmersDelight's own `master_chef` 200, `obtain_netherite_knife` 200 and `plant_all_crops` 100 are written on
  their node declarations). FD grants it by overriding UAAPI's existing `Advancement#giveReward(Player)` hook and
  dispatching to the player's own thread, so no new UAAPI API is involved; a third-party plugin using UAAPI
  directly uses the same hook.
* `register()` returns `false` when there is no root, when FarmersDelight is unavailable, or when the
  build fails. It returns `true` when the tree was accepted — note that "accepted" includes the case
  where the advancement system is not up yet: the definitions are stored and the tab is built once the
  system becomes ready.

### Translation keys

Titles and descriptions are client translation keys resolved from the client's resource pack, or
literal text which clients render verbatim when the key is unknown. Both addons use the convention
`<tab-id>.advancement.<id>` and `<tab-id>.advancement.<id>.desc`. Add matching entries to your lang
file or the keys render as-is.

### Chat announcement

The project fork uses the vanilla announcement format. The client localizes `chat.type.advancement.task` / `.goal` /
`.challenge`, and the title is wrapped in brackets painted with the frame colour (`task` and `goal` green,
`challenge` dark purple). The hover box shows title, newline, description — the title appears once — and the
component-based displays' hover text carries the frame colour too.

A colour carried by the component or the translation wins over that default: `§` codes written into the resource
pack's translation survive, for example `"crabbersdelight.advancement.get_pearl": "§6Golden name"` — the advancement
screen renders the same name, so both show that colour.

### Component titles

Pass strings to `AdvancementTree`. FD checks for UAAPI's component display constructor. If it is missing,
FD reads English titles and descriptions from the resource pack's `en_us.json`, keeping the original key
when a translation is missing. The installed UAAPI build generates announcements. The project fork accepts
`new AdvancementDisplay(icon, BaseComponent title, BaseComponent description, frame, showToast, announceChat, x, y)`.
In component mode the advancement screen, the toast and the chat announcement are all rendered by the client in its
own language, and a style carried by the component is kept (the announcement's brackets still take the frame
colour). A component without a colour of its own gets the frame colour — the same default the text constructors use
as `defaultColor` — so the advancement screen title follows `task` / `goal` / `challenge`; a colour carried by the
component, or a `§` code in the translation text, wins. FarmersDelight works exactly this way, so no custom display
subclass is involved.

### A real tree

Trimmed from BrewinAndChewin's `BrewinAdvancements`:

```java
import com.huidu.farmersdelight.api.advancement.AdvancementTree;
import com.huidu.farmersdelight.api.advancement.FarmersDelightAdvancements;

public static final String TAB_ID = "brewinandchewin";

AdvancementTree tree = FarmersDelightAdvancements.tree(TAB_ID)
        .root(ROOT, icon("brewinandchewin:beer", Material.HONEY_BOTTLE),
                prefix(ROOT), prefix(ROOT) + ".desc",
                "minecraft:textures/block/spruce_planks.png")
        .advancement(PLACE_KEG, ROOT,
                icon("brewinandchewin:keg", Material.BARREL),
                prefix(PLACE_KEG), prefix(PLACE_KEG) + ".desc", "task", 1, 0)
        .advancement(BREW_DRINK, PLACE_KEG,
                icon("brewinandchewin:vodka", Material.POTION),
                prefix(BREW_DRINK), prefix(BREW_DRINK) + ".desc", "task", 2, 0)
        .multiTask(CRAFTING_PROBLEM, BREW_DRINK,
                icon("brewinandchewin:steel_toe_stout", Material.POTION),
                prefix(CRAFTING_PROBLEM), prefix(CRAFTING_PROBLEM) + ".desc",
                "challenge", 3, 0, CRAFTING_PROBLEM_DRINKS)
        // Optional: the experience given on completion, the original mod's rewards.experience.
        // It can be declared anywhere in the chain; it applies when register() runs, and the id must be declared
        // in this tree.
        .experience(CRAFTING_PROBLEM, 100);

boolean ok = tree.register();

private static String prefix(String key) {
    return "brewinandchewin.advancement." + key;
}
```

The icon helper both addons use falls back to a vanilla `Material` when the CraftEngine id will not
resolve — worth copying, since a server may have deleted the item from its pack:

```java
import com.huidu.farmersdelight.api.item.FarmersDelightItems;

private static ItemStack icon(String ceId, Material fallback) {
    ItemStack stack = ceId == null ? null : FarmersDelightItems.create(ceId);
    return stack != null && !stack.getType().isAir() ? stack : new ItemStack(fallback);
}
```

## Content requirements

The problem: a server owner deletes an item from the CraftEngine pack, and an advancement that could
only be earned with that item sits in the tab forever, unobtainable.

```java
public AdvancementTree requires(String advancementId, String... craftEngineIds);
public AdvancementTree requiresCriterion(String advancementId, String criterion, String... craftEngineIds);
```

`requires` declares which CraftEngine content an advancement depends on. When **every** listed id is
gone from the CraftEngine configuration, the advancement is left out of the built tab and its children
are re-attached to the nearest surviving ancestor. Any id still loaded as either an item **or** a block
satisfies the requirement.

`requiresCriterion` does the same for one criterion of a multi-task advancement: when its ids are all
gone, that criterion is dropped so the remaining ones can still complete the advancement. Without it, a
single deleted item leaves the advancement permanently one subtask short.

How the two declarations behave:

* Both are optional and additive. An advancement or criterion with no declared requirement is always
  shown, which is how everything behaves if you never call these.
* An id belongs in the list only when its absence genuinely makes the advancement impossible; over-declaring hides
  content that still works.
* Calling `requires` again for the same advancement **replaces** the previous list.
* FD always keeps the root. A nonempty `requires` list on the root disables its automatic grant.
  Your addon can award it explicitly when the player meets its requirements.
* If every criterion of an advancement would be dropped, the full list is kept instead — an advancement
  with no criteria at all cannot be registered — and a warning is logged.
* A stray `null` or blank in the varargs is filtered out and cannot break registration.
* Server owners have the final say: `auto-disable-missing` in FarmersDelight's `config.yml` turns the
  whole mechanism off, and its `force-enable` / `force-disable` lists (entries written either as the
  advancement id or as `tabId:id`) override individual decisions.

BrewinAndChewin's declaration, showing both the "whole category" and the "one-to-one criterion" shapes:

```java
tree.requires(PLACE_KEG, BrewinConstants.BLOCK_KEG)
        .requires(BREW_DRINK, FERMENTED_DRINKS.toArray(new String[0]))
        .requires(CRAFTING_PROBLEM, namespaced(CRAFTING_PROBLEM_DRINKS));

for (String drink : CRAFTING_PROBLEM_DRINKS) {
    tree.requiresCriterion(CRAFTING_PROBLEM, drink, NAMESPACE + drink);
}
```

The category lists only disappear when the entire category is gone, while each criterion is tied to its
own single item.

## Granting on an addon tab

```java
public static void    award(String tabId, Player player, String advancementId);
public static void    awardCriteria(String tabId, Player player, String advancementId, String criterion);
public static void    revoke(String tabId, Player player, String advancementId);
public static boolean has(String tabId, Player player, String advancementId);
public static void    showTab(String tabId, Player player);
```

Awarding another node grants the root first if the root has no declared content requirements.
Awarding a multi-task id grants all of its tasks. Unknown ids are ignored. Calling `revoke` on
a multi-task id revokes all of its tasks and leaves the root unchanged.

All five resolve the built tab and no-op when it is not currently loaded — which includes the window
after `register()` returned `true` but before the advancement system became ready, and the window while
the system is down. A grant issued in that window is silently lost, so drive awards from gameplay
events rather than from startup code.

Both addons wrap these so callers never repeat the tab id:

```java
public static void award(Player player, String advancementId) {
    FarmersDelightAdvancements.award(TAB_ID, player, advancementId);
}

public static void awardCriterion(Player player, String advancementId, String criterion) {
    FarmersDelightAdvancements.awardCriteria(TAB_ID, player, advancementId, criterion);
}

public static boolean has(Player player, String advancementId) {
    return FarmersDelightAdvancements.has(TAB_ID, player, advancementId);
}
```

## Lifecycle and reload

Definitions you register persist. The actual UAA tabs are built only while the advancement system is
ready — after CraftEngine items load and UAA is enabled — and are disposed and rebuilt when it goes down
and comes back.

After a rebuild, FD shows the rebuilt tabs to online players whose progress data has loaded.
Other players receive the tabs when loading completes. Only roots without content requirements
are automatically granted during this sync.

Practically, for an addon:

* Call `register()` once from `onEnable`, after FarmersDelight is ready. You do not need to re-register
  on `/fd reload`.
* Call `unregister(tabId)` from `onDisable`.

## Threading

Award, revoke and check operations run on the calling thread. On Folia, `showFarmersDelightTab`
and `showTab` schedule display work on the target player's region.

Access player state on Paper's main thread or on the target player's region thread on Folia.
Wait until the player's progress data has loaded before awarding advancements. A failed grant
can return without throwing an exception to your addon.

## Related pages

* [Items](items.md)
* [Recipe discovery](recipe-discovery.md)
* [Getting started](getting-started.md)

## Direct UAAPI reward claims

The Folia fork exposes `UltimateAdvancementAPI.claimReward(advancement, uuid, callback)` for direct integrations. This method is outside the FD facade. Legacy `unsetUnredeemed` success only confirms consumption. Require `result.hasResult() && result.getResult().giveRewards()` before paying. The Folia callback runs globally. Schedule on the recipient, then recheck team membership against `teamId()` and current completion. The receipt’s `claimId()` identifies this claim only. Database consumption cannot guarantee exactly-once external effects.

Team moves and new-team requests run in order for each player. Handle follow-up requests asynchronously to avoid waiting on the same player’s queue inside a listener. Automatic delivery leaves the reward with its original team if the player reconnects or moves first.

The task update that completes the parent sets the upper limit on its reward permission. Repeating the same value cannot change that decision. An override can call `super.reloadTasks(team, player, false)` to grant the parent silently. The child keeps its own reward flag. Passing `true` cannot enable a parent reward for a silent child. Omitting the call to the superclass skips the default parent grant.

The SQLite backend in this fork requires SQLite 3.35 or later to create teams. If a team update affects zero rows, the same connection must confirm that the player already belongs to the destination team before the move can succeed.

Shutdown rejects new database requests and waits up to one second for existing requests. If they take longer, the last operation closes the connection after all reads, writes and retries finish. Cancelling a returned future does not cancel the underlying SQL operation.
