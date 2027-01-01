---
icon: sliders
---

[简体中文](../zh-cn/first-config.md)

# First config tweaks

## First steps

1. Install CraftEngine and FarmersDelight and start the server. Try `/fd recipe` with the defaults. Hold a carrot and run `/fd info` to check its uses.
2. Open `plugins/FarmersDelight/` and back up the file you want to edit. Try one feature at a time.
3. To enable search, find `recipe-search:` in `config.yml` and change the indented `enabled: false` to `enabled: true`. An admin runs `/fd reload config`. Players can then try `/fd recipe search board carrot` to find the bundled wild carrots recipe.

Dots in the tables indicate nesting. In the file, `recipe-search.enabled` spans two lines. **Edit existing keys in place** to avoid duplicate sections. Indent with spaces, leave `true` and `false` unquoted and quote tag references like `"#c:vegetables"`.

## Common switches

All these paths are in `config.yml`. Apply with `/fd reload config` and reopen the menu. [Permissions and recipe discovery](commands.md) still apply.

| Goal | Setting | Default | Try it |
| --- | --- | --- | --- |
| Search by text or held item | `recipe-search.enabled` | Off | Hold an ingredient and run `/fd recipe hand pot` |
| Save favorites and recent views | `recipe-favorites.enabled` | Off | Right-click a pot or cutting board recipe |
| Reveal recipes per player | `recipes.discovery.enabled` | Off | Obtain a matching ingredient and reopen the book |
| Browse foods and record tastings | `food-collection.enabled` | Off | Run `/fd collection`. Tasting records are enabled by default within this module |
| Look up foods by effect | `food-effects-browser.enabled` | On | `/fd effects` |
| Plan several servings | `recipe-planner.enabled` | Off | `/fd recipe plan pot beef_stew 8` |
| Track missing materials | `recipe-tracking.enabled` | Off | `/fd track pot beef_stew` then `/fd track show` |
| Protect renamed or enchanted items | `ingredient-protection.enabled` | Off | Auto-fill skips a renamed ingredient. Manual placement still works |
| Inspect crops while sneaking | `crop-inspection.enabled` | Off | Sneak and right-click a supported crop with a stick in your main hand |
| Check pot status | `station-inspection.enabled` | On | Aim empty-handed at a pot and run `/fd info` |
| Show progress above a pot | `cooking-pot.progress-display.enabled` | Off | Stand near a cooking pot and look at it while it cooks |

The pot's floating progress display stays off if an older `config.yml` lacks `cooking-pot.progress-display.enabled`.
An explicit `true` or `false` in an existing configuration is still respected.

## Which file to edit

| Change | File | Apply with |
| --- | --- | --- |
| Gameplay, stations, heat and hoppers | `config.yml` | `/fd reload config` |
| Buffs, HUD icons and ambient particles | `buff-config.yml` | `/fd reload config` |
| Full gameplay statistics | `statistics.yml` | `/fd reload config` |
| Trades, straw advancement or board positions | `world-data.yml`, `drops.yml` or `display-overrides.yml` respectively | `/fd reload config` |
| Menu layouts and buttons | `gui.yml` | `/fd reload gui` |
| Player messages and translations | `lang/*.yml` | `/fd reload lang` |
| Console language | `language` in `config.yml` | `/fd reload all` |
| Pot and board recipes, special cards | `recipes/*.yml` | `/fd reload recipes` |
| Common tag membership | `common-tags.yml` | `/fd reload tags`, restart for vanilla registry changes |
| Advancement visibility rules | `advancements` in `config.yml` | `/fd reload config`, then `/fd reload advancements` after the cooldown |
| Vanilla tag export, enchantment definitions, damage types | `config.yml` and `damage-types.yml` | Full server restart |

`/fd reload` defaults to `config` and requires `farmersdelight.admin`. Wait for completion and the two-second default cooldown. Stop the server before replacing a JAR. Apply CraftEngine changes separately as described in [Troubleshooting](troubleshooting.md). Avoid the server-wide `/reload` command.

**Upgrading an existing server?** Keep your files. FD adds missing ordinary settings and their guidance. Existing sections may keep older comments and ordering, so search by key. Existing recipe files preserve intentional deletions by default. Enabling `recipes.merge-missing-bundled` restores all missing bundled IDs, including ones you removed on purpose.

## Console / log language

```yaml
language: ''
```

An empty value tries the CraftEngine locale, then the JVM locale, then `zh_cn` or another loaded language. Use `zh_cn` or `en_us` to select one explicitly. This covers logs, console output and messages without a player. Player menus and chat prefer the client language. Apply a change to this key with `/fd reload all`.

## Buff HUD and potion particles

Edit `plugins/FarmersDelight/buff-config.yml`. The master switch `enabled`, `display` and `particles`
are top-level keys. FD migrates the old `config.yml` section `buff` on upgrade. Merge these settings
into the existing sections and run `/fd reload config`.

Disabling the master switch stops Comfort, Nourishment, FD grants and persistence. Addons can still grant effects independently. BrewinAndChewin uses its own `booze-effects.enabled` for drinks.

```yaml
enabled: true
display:
  enabled: true
  backend: icon_hud
  hud-max-icons: 8
  background:
    icon-opacity: 100
    color: '#414144'
    border-color: '#29292C'
    rail: true
    bossbar-color: WHITE
  overflow:
    mode: rotating
    fixed-icons: 4
    rotation-interval-ticks: 80
    show-count: true
particles:
  enabled: true
  interval-ticks: 5
  hide-when-invisible: true
```

The default `icon_hud` chooses a display for each player. After a connection completes the CE Bedrock extension handshake, FD shows effects as plain text. The native BossBar shows the lowest percentage of duration remaining among effects on that row. Without a handshake, including on older CE versions that cannot report one, FD keeps the icons. An explicit `bossbar` setting keeps the legacy channels and layouts.

The icon display defaults to 8 icons per BossBar and requires the updated CraftEngine resource pack.
With more than 8 buffs, the first 4 stay in place and the remaining slots rotate every 80 ticks
(4 seconds at 20 TPS). `+N` counts buffs off the current page. Set `display.overflow.mode` to `compact`
to keep the first 8 on screen or `multiple_rows` to show all rows at once. Upgrades keep your backend
and row size. If you already have `hud-max-icons: 6`, change it to `8` for eight icons per row.

`display.background` controls the individual icon frames and the strip under each row separately.

| Goal | Settings |
| --- | --- |
| Fade or hide icon frames | Set `icon-opacity` to `0`, `25`, `50`, `75` or `100`. At `0` you can still see icons, progress, time and level |
| Distinguish harmful effects | Add `harmful-border-color: '#C95454'` under `background`. Other categories keep `border-color` |
| Let FD draw icons over a transparent BossBar | If players already use a pack that makes yellow BossBars transparent, set `rail: false` and `bossbar-color: YELLOW`. Substitute the actual colour reserved by your pack |

Keep `rail: true` to cover the vanilla bar if you have no transparent texture. FD leaves vanilla textures intact.
A pack that replaces a particular colour affects all BossBars of that colour.
When you update the plugins together, modules with auto-completion enabled migrate matching default icons.
Opacity settings cannot change a frame baked into an older image. If you still see the old frames, check the
[icon upgrade guide](migration.md#upgrading-buff-icons), review the retained entries, then rebuild and distribute the pack.

To let another HUD plugin draw the bar, install PlaceholderAPI, keep both `enabled` switches on and set
`display.backend` to `external` (aliases include `betterhud`, `mythichud` and `custom-nameplates`). FD stops drawing its own bar. In the HUD plugin, use
`%farmersdelight_buff_hud%` for plain text and hide the bar when `%farmersdelight_buff_hud_count%` is zero.
Choose `bossbar` to use the legacy `display.channels` and `display.layout-mode` options. Setting `display.enabled: false`
hides the HUD and leaves particles on. Set `particles.enabled: false` to hide only FD's ambient particles.
Vanilla potion particles and addon ability cues have their own controls.

FD picks one eligible buff per player every `interval-ticks` (1–1200 whole ticks, default 5) and rolls
its chance once. More buffs do not increase the rate. Players who are dead, spectating or, by default,
invisible emit none. Comfort and Nourishment have no ambient particles by default. Brewin' And Chewin'
approximates Tipsy and Raging with gold and four shades of red using vanilla particles.

For example, to give Comfort a 50% chance when selected and hide Tipsy, add `buffs` under the existing
`particles` section. Use full IDs, quote the `#RRGGBB` color and set `chance` between 0 and 1.

```yaml
particles:
  buffs:
    farmersdelight:comfort:
      enabled: true
      color: '#DDF3F5'
      chance: 0.5
    brewinandchewin:tipsy:
      enabled: false
```

See [Custom buffs](../../api-docs/en/buffs.md) for icons, BetterHud, MythicHUD and Custom-Nameplates examples, and particle defaults.

## Effects: Nourishment / Comfort

```yaml
events:
  - on: consume
    functions:
      - type: farmersdelight:nourishment
        duration: 180
```

Food assignments now live in each item's CraftEngine configuration. Use `farmersdelight:nourishment` or
`farmersdelight:comfort` as an `on: consume` function; `duration` is in seconds. The built-in assignments are in
`plugins/CraftEngine/resources/farmersdelight/configuration/items.yml`. Global buff display, persistence and
Comfort healing settings live in `plugins/FarmersDelight/buff-config.yml`.

## Hopper interactions

```yaml
hopper-interactions:
  enabled: true
```

The master switch for the hopper ↔ station bridge (cooking pot, cutting board, skillet). If hoppers misbehave
with your other plugins, **turn this master switch off first** to isolate the problem, then re-enable and tune
each station's own `allow-hopper: true/false` in `config.yml`.

By default a hopper conducts heat from the block below it. A hopper alone cannot heat a station. An unchanged older `heat-sources.entries` table upgrades automatically. In a customized table, set `heat-source: false` and `conductor: true` on the hopper rule to get the same behavior.

CrabbersDelight crab traps and worm bins use native hopper containers independently of the FD station switch above. A hopper pointing down from above inserts bait/compost; a hopper below extracts products. Amount and cooldown follow server settings (defaults: one item per transfer and eight ticks), including redstone locking and inventory move events. Tackle box furniture has no hopper access.

## Cooking XP and CE levelers

The default `mode: vanilla` drops XP orbs when a player successfully takes a meal from the pot output slot. Edit the top-level `experience-reward` section of `config.yml` to award profession XP. To reward breaking a mature crop or eating a specific food, use the `leveler_exp` function on that CE definition.

See [Profession and skill XP](profession-xp.md) for AuraSkills, Jobs Reborn and MMOCore examples, all five modes, reload commands and ways to prevent duplicate payouts.

## External item sources

CE's registered `ItemSource` providers can supply FD ingredients, tools, containers and results: for example `itemsadder:myfoods:rice`, `nexo:rice_knife` and `mmoitems:AXE:TEST`. The first colon separates the provider name; the remainder is the original item ID. Keep its case and colons.

Sources referenced by recipes bind automatically. To recognize held items in the editor before any recipe references them, add this to FD `config.yml`:

```yaml
external-item-sources:
  - itemsadder
  - nexo
  - oraxen
```

Legacy `mmoitems:TYPE:ID` recognition is always retained. Identity order is CE ID, legacy MMOItems data, bound external sources sorted by provider name, then vanilla material. External items cannot satisfy their base material's vanilla ID or tags. Tags come from CE declarations or the FD tag API; CE's `recipe.ingredient-sources` only controls CE recipes.

A missing source/template returns `null` and never creates a vanilla substitute. Editor inputs/tools match the real identity; results and data-bearing containers retain full snapshots. Existing ID-only MMOItems recipes rebuild through CE. Results are fixed templates built at recipe load, not fresh player-specific or random results for each craft. Apply source configuration with `/fd reload all`; CE reload also clears bindings and icon caches.

### Cooking fish stew with CustomFishing

Restart the server after installing CustomFishing. Add `customfishing` to the list in FD's `config.yml` and keep any existing entries. This source is off by default and requires explicit opt-in even when a recipe references it.

```yaml
external-item-sources:
  - customfishing
```

Find `fish_stew` in `recipes/cooking_pot_recipes.yml` and replace only its `ingredients` list. The first slot uses `|` to add rainbow fish alongside the existing safe raw fish.

```yaml
ingredients:
  - "#c:foods/safe_raw_fish|customfishing:rainbow_fish"
  - "farmersdelight:tomato_sauce"
  - "#c:crops/onion"
```

Run `/fd reload all`. Try a rainbow fish with tomato sauce and an onion, then check that another unlisted custom fish fails to match. To require rainbow fish, use only `"customfishing:rainbow_fish"` in the first slot.

- Keep the registered item ID's case and internal colons. Leave `tag: true` enabled. FD reads `CustomFishing.id` and ignores fish size. Untagged fish can be indistinguishable from ordinary fish of the same material.
- For fish with CE or MMOItems identities, use their CE or MMOItems IDs. Other tagged fish do not automatically join raw fish tags. Even when the integration is off, the fish was removed or the plugin is disabled, FD will not match these tagged fish as plain cod.
- After editing CustomFishing items, finish reloading that plugin and run `/fd reload all` to refresh recipes, icons and results. Use only stable templates for outputs. Each craft reuses the template built at recipe load. Leave random sizes, unique IDs and player-specific generation to CustomFishing.

## Kaleidoscope Cookery recipe auto-fill

With **Kaleidoscope Cookery** installed, right-click an FD pot with a recorded recipe. Matching inputs already in the pot count toward the recipe. The player must carry all remaining ingredients, even in creative mode. Extra pot inputs or missing supplies cancel the transfer. The player keeps the recipe.

```yaml
compatibility:
  kaleidoscope:
    enabled: true
    recipe-auto-fill: true
```

These settings apply only when Kaleidoscope Cookery is available. `enabled` controls the integration and `recipe-auto-fill` controls just this interaction. The same section has switches for imported tags (`item-tags`), shared knives (`knives`), heat from lit stoves (`stove-heat-source`) and stockpot fallback (`stockpot-recipes`). All default to on. Stockpots require `StockpotMatchRecipeEvent` and try FD recipes only when their own recipes have no match. Apply changes with `/fd reload all`.

## Recipe search and favorites

These independent modules are **off by default**, including on upgrades where the keys are missing. Both sections belong at the top level of `plugins/FarmersDelight/config.yml`. Set either `enabled` value to `true` and run `/fd reload config`.

```yaml
recipe-search:
  enabled: false
recipe-favorites:
  enabled: false
```

- `recipe-search.enabled` enables keyword and held-item queries for the cooking pot, cutting board and registered addon recipe types. It also enables chat search in the pot and board lists and their editor.
- `recipe-favorites.enabled` enables right-click favorites, the recent history and the commands to view or clear favorites for the pot and board. While disabled, FD leaves both lists in player data untouched and stops recording views. Re-enable the module to use them again.

Players can still browse, filter by available ingredients, fill the pot and craft with both modules off. See [Recipe commands](commands.md#recipes-and-discovery) for examples.

## Recipe discovery (locked recipe books)

```yaml
recipes:
  discovery:
    enabled: false
```

Discovery is off by default. Enabling it reveals recipes per player while allowing manual crafting at stations. Set `locked-display` to `placeholder` for a locked icon or `hidden` to omit the recipe. Use `unlock-on-obtain` to unlock on receiving a matching item and `notify` for unlock alerts.

> Recipe unlock progress is keyed by **recipe id**. Renaming a recipe id resets discovery for it. See
> [Migration & upgrades](migration.md).

## Data packs shipped with the plugin

```yaml
datapacks:
  tags-enabled: true
enchantments:
  install-datapack: true
damage-type:
  install-datapack: true
```

Paper discovers the managed packs under `plugins/FarmersDelight/datapacks/` during startup. These three switches keep their meaning. Common tags come from `common-tags.yml`, backstabbing stays in `config.yml`, and stove damage definitions and tags come from `damage-types.yml`. BAC and CAB own their cardiac-arrest and falling-coconut definitions in their respective `damage-types.yml` files.

The backstab enchant is configured under `enchantments` in `config.yml`: `compatibility.auto-disable-on-conflict` (default true) stands down only when **another plugin takes over the enchanting table** (hooks `PrepareItemEnchantEvent`). Enchantments other plugins merely register (for example a maid plugin's `touhou_little_maid:impeding`) are reported but no longer disable backstab; set `compatibility.disable-on-custom-enchantments: true` for the old strict rule.

Existing world packs remain active during the migration boot. Their definitions are copied into the managed directory, and the old directory is removed only after copying succeeds. Migration no longer creates automatic backups. Legacy damage JSON is imported when no damage YAML exists; an existing YAML configuration takes precedence. The next full startup uses the plugin-managed packs. Registry IDs stay unchanged; keep IDs already used by your world.

JSON under `datapacks/` is generated output. Configuration changes require a full restart. `/fd reload enchant` and `/fd reload damage` regenerate files without making new registry entries live in the current run. FD and VD no longer request server data reloads. New addon contributions to vanilla tags still require the next startup. Existing backup directories are left untouched.

Loot injection remains part of the CE content pack: edit `vanilla_loots.yml` and run `/ce reload all`.

## Advancements

```yaml
advancements:
  enabled: true
```

Turn the whole advancement tree off with `enabled: false`. Left on, `auto-disable-missing: true` hides
advancements whose CraftEngine content you deleted so the tree stays completable. Background:
[Migration & upgrades](migration.md) and [Advancements](../../api-docs/en/advancements.md).

Once UltimateAdvancementAPI is enabled, FD checks layout and text display support independently.

- `advancement.layout_unsupported` means the build lacks automatic layout. Tabs still register using each node's
  declared coordinates. With automatic layout, FD positions nodes according to their parent relationships.
- `advancement.display_fallback` means the build lacks the component display constructor. FD reads English titles
  and descriptions from the resource pack's `en_us.json` and keeps the original key for missing entries.
  The installed UAAPI build generates the announcements. With component support, each client resolves translation
  keys in its own language.

## Stations, straw and trades

- **Hoppers and containers** need separate settings. Hoppers require both the master switch and the station's `allow-hopper`. Skillets accept input only and eject results. `container-returns` determines what a consumed ingredient leaves behind. `cooking-pot.container-inference` determines the serving container when the recipe omits it.
- **Display positions** for the whole board use `cutting-board.default-display-offset`. Edit `items` or `tags` in `display-overrides.yml` for individual board items. Skillets and stoves use `skillet.display` and `stove.display` in the main file.
- **Straw advancement** rules under `straw` in `drops.yml` determine which knife harvests trigger `harvest_straw`. Obtaining straw can also grant the advancement. Paper ignores keys with blank values in older files. Add `{}` only to the rules you want. Remove a line to disable it. A key set to `false` still counts as present.

```yaml
straw:
  short_grass: {}
  tall_grass: {}
  mature_wheat: {}
  mature_rice: {}
```

- **Item drops** come from CraftEngine's `resources/farmersdelight/configuration/`. Edit `vanilla_loots.yml` for grass, wheat and knife drops from mobs, or `crops.yml` for rice. `/fd reload loot` only cleans up the obsolete loot pack.
- **Trades** can be disabled by removing an offer from `world-data.yml`. For composting, fuel, pet food and food effects, see [CraftEngine content configuration](block-behaviors.md).

See [Performance diagnosis & tuning](performance.md) for the current budget defaults and tuning tradeoffs.

## Food information, collection and effects

The following sections are at the root of `config.yml`. Each command also requires `farmersdelight.command`. Opening recipes still requires `farmersdelight.command.recipe`, `farmersdelight.command.recipe.view` and discovery access.

| Setting | Default | Command and permission |
| --- | --- | --- |
| `food-information.enabled` | `true` | Main-hand lookup · `/fd info` · `farmersdelight.command.info` |
| `food-information.index-items-per-tick` | `32` | Process 1–128 items per tick when building the index |
| `food-information.icon-mode` | `AUTO` | Preview icons in the collection, food details, effect browser, planner and read-only recipe and pot slots |
| `food-effects-browser.enabled` | `true` | `/fd effects [id]` requires `farmersdelight.command.effects`. `/fd recipe effect <id>` also requires `farmersdelight.command.recipe` |
| `food-collection.enabled` | `false` | `/fd collection` · `farmersdelight.command.collection` |
| `food-collection.track-consumption` | `true` | Enables personal tasting history when the collection is on |
| `food-collection.locked` | `NO_RECIPE` | Controls the presentation of foods with no accessible production route |

Use `HIDDEN` to omit locked foods, `UNKNOWN` for placeholders, `NO_RECIPE` to show only food information or `FULL` to include a lock notice and accessible uses. These choices never unlock a recipe. Food lookup and both browsers share a single index. Disabling all three stops indexing.

On servers with both Java and Bedrock players, keep `food-information.icon-mode` set to `AUTO`. FD chooses a preview for each player's current connection.

- `AUTO` keeps the original icons and menu backgrounds when Paper reports that the server pack has loaded. It also keeps them for Geyser to convert when the current connection has completed the CE extension handshake. Without a handshake, or on older CE builds that cannot report one, FD follows Paper's result. Vanilla previews retain item names and lore.
- `VANILLA` always uses vanilla previews, even if the player has loaded the pack.
- `PACK` forces original icons and backgrounds for everyone. Use it when all players install the matching pack locally.

FD uses transparent Bedrock decorations in the recipe list footer and cooking pot only when the connection has completed the CE extension handshake and the preview uses original icons. The handshake cannot confirm that the client applied the main pack. See [Bedrock connections](compatibility.md#bedrock-connections) for checks. Preview settings leave inventories and pot outputs unchanged. Items and world models still need the matching pack to render correctly.

Both `categories` and `overrides` default to empty lists. Edit the existing section. This example describes an installed addon item and does not change gameplay.

```yaml
food-information:
  enabled: true
  index-items-per-tick: 32
  categories:
    - id: bakery:buns
      name: "Buns"
  overrides:
    - id: bakery:roll
      category: bakery:buns
      listed: true
      tracked: true
      effects:
        - id: minecraft:speed
          level: 1
          duration-ticks: 100
          probability: 0.25
          conditional: false
```

Optional fields include `addon`, `name`, `icon`, `nutrition`, `saturation` (restored points), `seconds`, `always-edible`, `remainder` and `description`. Use namespaced item IDs. Supplied fields override detected and addon data. An explicit `effects` list replaces all detected effects, including with `[]`. Levels start at 1, durations use ticks and probabilities range from 0 to 1. `listed` controls browsing and `tracked` controls inclusion in tasting progress.

The collection can record tastings even if full gameplay statistics are off. It reuses `statistics.db` and the `farmersdelight:food_consumed` metric, loading all food counts for a player in one asynchronous query. Disabling the module or removing an addon retains historical data. With PlaceholderAPI, use `%farmersdelight_collection_state%`, `%farmersdelight_collection_eaten%`, `%farmersdelight_collection_total%` and `%farmersdelight_collection_progress%` (integer percentage). Append `|namespace` to a count or progress, for example `%farmersdelight_collection_progress|farmersdelight%`. Until a current snapshot exists, numeric values show `-`. States are `disabled`, `not_loaded`, `loading`, `ready` and `unavailable`.

## Ingredient tracking and planning

Enable these modules separately in `config.yml`. They share the output count limit. Players receive `farmersdelight.command.track` and `farmersdelight.command.recipe.plan` by default. Both require `farmersdelight.command`, `farmersdelight.command.recipe`, `farmersdelight.command.recipe.view` and an unlocked recipe. The recipe view's `actions.track` and `actions.plan` slots in `gui.yml` use available background slots only.

| Setting | Default | Range or purpose |
| --- | --- | --- |
| `recipe-tracking.enabled` | `false` | Tracking and shopping lists |
| `recipe-tracking.max-amount` | `64` | 1–256 finished items |
| `recipe-tracking.display` | `GUI_ONLY` | Also accepts `CHAT`, `ACTION_BAR`, `BOSS_BAR` and `PLACEHOLDER`. Displays update on changes |
| `recipe-tracking.persist` | `false` | Save target IDs, count, expansion mode and up to 32 route selections in player PDC. Disabling retains stored data |
| `recipe-tracking.debounce-ticks` | `4` | Merge inventory changes over 1–20 ticks |
| `recipe-tracking.refresh-ticks` | `100` | Fallback every 20–1200 ticks for active trackers only |
| `recipe-planner.enabled` | `false` | Multi-step planning and route selection |
| `recipe-planner.max-depth` | `8` | 1–12 levels |
| `recipe-planner.max-nodes` | `256` | 16–512 demand nodes, also limits candidate lookups |
| `recipe-planner.budget-millis` | `15` | 1–40 ms for route lookups. A running addon callback cannot be interrupted |

With PlaceholderAPI, read `%farmersdelight_tracking_active%`, `%farmersdelight_tracking_recipe%`, `%farmersdelight_tracking_amount%`, `%farmersdelight_tracking_progress%` (integer percent), `%farmersdelight_tracking_missing%` and `%farmersdelight_tracking_ready%`. Values come from the player's last complete snapshot. Disabled tracking returns empty text. Estimated recipes keep `ready` false even at 100% of the visible inputs.

Each ingredient offers up to 12 routes. The planner does not guarantee a globally optimal path. A single carrot cannot cover both a carrot and a vegetable requirement. The planner reserves stock for requirements without a further crafting route and expands the remaining shortfall for craftable ingredients. When an item can serve as both a consumable and a reusable tool, the planner tries up to 64 assignments. Beyond the budget it may conservatively report a missing tool. Sample player-thread work with `/fd stats profile 600 recipe_plan` or `/fd stats profile 600 recipe_tracking_refresh`.

Collection and tracking placeholders read snapshots only. A scoreboard refresh never scans inventory, queries storage or initiates a player load. FD leaves collection placeholders unresolved when the collection is off. With the collection enabled and tasting off, its state is `disabled`. With tracking enabled and no current snapshot, `active` and `ready` are `false`, the recipe ID is empty and numbers are zero. `missing` counts outstanding units and `recipe` returns the recipe ID.

## Sharing and recipe buttons

At the root of `config.yml`, `recipe-sharing.enabled` defaults to `true` and `recipe-sharing.cooldown-seconds` defaults to `5` with a range of 1–600 seconds. Only targeted sends consume the cooldown. Both players need sharing permission. A player can receive at most one share per second. `/fd recipe share off` saves a mute preference in the player's PDC. `/fd recipe share on` allows incoming shares again. `/fd recipe view` works independently of sharing. Viewing, sharing, tracking and saving each check [command permissions](commands.md#food-inspection-and-recipe-shortcuts) and discovery.

Edit the existing `recipe-view-gui.actions` section in `gui.yml`. Slots start at zero and only valid `background` cells can hold these actions. Set an action to `-1` to hide just its button while keeping the command available to authorized players. Assign each button a distinct slot on its page.

| Page | Key | Default slot | Default icon |
| --- | --- | --- | --- |
| Main menu | `collection` | 20 | `BOOK` |
| Main menu | `effects` | 24 | `POTION` |
| Recipe details | `share` | 1 | `PAPER` |
| Recipe details | `track` | 2 | `COMPASS` |
| Recipe details | `plan` | 3 | `WRITABLE_BOOK` |

Buttons are hidden when a module is disabled or permission is missing. If the type and recipe ID cannot identify a custom pot group recipe unambiguously, open it through the bound pot. Its detail page hides actions that cannot safely link to the recipe.

## Station and crop inspection

| Setting in `config.yml` | Default | Purpose |
| --- | --- | --- |
| `station-inspection.enabled` | `true` | Use `/fd info` to inspect pots, stoves, skillets and boards. Empty your hand first if main-hand lookup is enabled |
| `station-inspection.max-distance` | `5` | 1–8 blocks. This limit applies to both empty-hand lookup and tool inspection |
| `crop-inspection.enabled` | `false` | Sneak and right-click a crop with the main-hand tool. Independent of empty-hand lookup |
| `crop-inspection.tool` | `minecraft:stick` | Tool item ID. Players need `farmersdelight.use.crop_inspection` |
| `station-effects.enabled` | `false` | Additional per-viewer particle and sound limits. See [effect budgets](performance.md#station-particles-and-ambient-sound-budgets) for distances, thinning, positions and sound intervals |

Inspections stay in the current world and loaded region and respect land protection. Station permissions default to `farmersdelight.use.cooking_pot`, `farmersdelight.use.stove`, `farmersdelight.use.skillet` or `farmersdelight.use.cutting_board`. Custom pots and skillets use their configured behavior permissions. Stoves and skillets show only the viewer's cooking progress. Pots show accessible active recipes and flag missing heat, containers or output space when known. Crops can show stages, maturity, soil, light, bone meal and seasonal rates where available. Random growth has no exact countdown.

## Repeating pot fills and protecting ingredients

These top-level settings in `config.yml` work independently. See the [pot controls](../../player-guide/en/cooking-pot.md#cook-again).

| Setting | Default | Effect |
| --- | --- | --- |
| `recipe-repeat.enabled` | `true` | Show the last complete fill in the pot and its recipe details. Players need `farmersdelight.command`, `farmersdelight.command.recipe` and `farmersdelight.command.recipe.view`, station and land access, and an unlocked recipe |
| `ingredient-preference.enabled` | `false` | Enable preferences and strict selection for tags and alternatives |
| `ingredient-protection.enabled` | `false` | Apply the following exclusions and item IDs protected by addons |
| `ingredient-protection.custom-name` | `true` | Protect custom names. A normal item name, model or CE data alone does not trigger protection |
| `ingredient-protection.enchanted` | `true` | Protect enchanted items |
| `ingredient-protection.pdc-keys` | `[]` | Protect items with any listed PDC key such as `example:bound` |
| `ingredient-protection.namespaces` | `[]` | Protect entire namespaces such as `example` |
| `ingredient-protection.items` | `[]` | Protect exact IDs such as `example:rare_fruit` |

Protection applies to automatic filling, serving container selection and automatic selection with a Kaleidoscope recipe item. A protected input or container already in a shared pot blocks automatic filling so another player cannot receive it as a refund. Manual placement, cooking and hoppers still work normally. Use land protection to control other players' access. Repeat targets and preferences are cleared at logout or when their module is disabled.

In `gui.yml` the repeat button uses an available background cell at slot 18 in the pot and slot 6 in pot details, counting from zero. To move it, map a legend character to `repeat` and use that character in the layout. Set `items.repeat` in each view to customize the icon. It defaults to `CLOCK`. Keep ingredient, container, output and other controls in separate cells.

## Upgrading an existing server

Stop the server and back up plugin files and player data before replacing the JAR. Restart fully. Check startup notices for missing configuration, GUI and language keys. FD fills missing keys while retaining custom values. If a backup or merge fails, compare the original against your backup before adding fields to existing sections. Avoid duplicate YAML keys. Check spare slots in custom layouts. Lookup, effect browsing, station inspection, sharing and repeat filling default to on. Enable collection, planning, tracking, tool inspection, ingredient preferences, protection and extra effect limits as needed.

For later changes use `/fd reload config`, `/fd reload gui` or `/fd reload lang` as appropriate. Reopen old menus after a recipe reload and confirm the target is still present and unlocked. Disabling collection, tracking or favorites keeps saved data. To remove your saved tracking goal, run `/fd track clear` while tracking is enabled.

## Next

[Verifying behaviours loaded →](verifying.md)
