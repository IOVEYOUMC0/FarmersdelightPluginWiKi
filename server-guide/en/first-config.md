---
icon: sliders
---

[简体中文](../zh-cn/first-config.md)

# First config tweaks

The defaults in `plugins/FarmersDelight/config.yml` are tuned to behave like the original mod, so a fresh
install is playable untouched. This page lists only the handful of settings **most owners change on day one**
and points at the page that covers each one in full. It does not re-document the config — the comments in the
shipped `config.yml` are the reference.

Apply changes with `/fd reload config` (or restart). Do **not** `/reload` the whole server.

## Console / log language

```yaml
language: ''
```

Empty follows the JVM/system language. Force it with `zh_cn` or `en_us`. This affects **server logs, console
text and messages with no player context** — individual players still see GUIs and chat in their own client
language. See [Troubleshooting](troubleshooting.md) for how the console language resolves.

## Buff HUD and potion particles

Edit `plugins/FarmersDelight/buff-config.yml`. The master switch `enabled`, `display` and `particles`
are top-level keys. FD migrates the old `config.yml` section `buff` on upgrade. Merge these settings
into the existing sections and run `/fd reload config`.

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

New installs show up to 8 icons on one BossBar. Players need the updated CraftEngine resource pack.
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
external-item-sources: [itemsadder, nexo, oraxen]
```

Legacy `mmoitems:TYPE:ID` recognition is always retained. Identity order is CE ID, legacy MMOItems data, bound external sources sorted by provider name, then vanilla material. External items cannot satisfy their base material's vanilla ID or tags. Tags come from CE declarations or the FD tag API; CE's `recipe.ingredient-sources` only controls CE recipes.

A missing source/template returns `null` and never creates a vanilla substitute. Editor inputs/tools match the real identity; results and data-bearing containers retain full snapshots. Existing ID-only MMOItems recipes rebuild through CE. Results are fixed templates built at recipe load, not fresh player-specific or random results for each craft. Apply source configuration with `/fd reload all`; CE reload also clears bindings and icon caches.

## Kaleidoscope Cookery recipe auto-fill

When **Kaleidoscope Cookery** is installed, right-clicking a cooking pot while holding one of its recipe items moves the ingredients recorded on that item from the player's inventory into the pot. The recipe item itself is never consumed, and nothing moves unless every recorded ingredient is carried and the pot holds no ingredients the recipe did not record (creative players must still carry the items).

```yaml
compatibility:
  kaleidoscope:
    enabled: true
    recipe-auto-fill: true
```

Both switches default to on and only do anything when the other plugin is present, so a server without it is unaffected. `enabled` is the master switch; set `recipe-auto-fill` to `false` to keep the plugin installed but disable this interaction. Apply changes with `/fd reload all`. No per-recipe configuration is needed: the recording travels on the item itself.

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

Off by default — every recipe is visible in the books immediately. Turn it on to make recipes start **locked**
in FarmersDelight's own cooking-pot / cutting-board viewers and reveal per-player as they unlock. Locking only
affects the book display; it never blocks crafting at a station. `locked-display`, `unlock-on-obtain` and
`notify` sit under the same section.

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

## Where the deeper knobs live

Performance budgets (`performance.warnings` / `performance.budgets` / `performance.proxy-display`),
particle/sound effects, display offsets, heat sources and custom-item `container-returns` are in `config.yml`.
The per-item and per-tag board display tables are in `plugins/FarmersDelight/display-overrides.yml`
(`items` / `tags`). The straw-drop whitelist is in `plugins/FarmersDelight/drops.yml`, while the knife mob
drops are **pack data**: they live in the CraftEngine pack file `vanilla_loots.yml` (entries named
`farmersdelight:ham_from_pig` and the like), tuned alongside the rest of the pack's loot. Villager and
wandering-trader offers are in
`plugins/FarmersDelight/world-data.yml`; deleting an offer there disables it. Composting, furnace-fuel values,
pet food and food-buff assignments are in the CraftEngine item configuration. CraftEngine files are
comment-free; their field reference is in [Block behavior configuration](block-behaviors.md). You will rarely
need them on day one.

See [Performance diagnosis & tuning](performance.md) for the current budget defaults and tuning tradeoffs.

## Next

[Verifying behaviours loaded →](verifying.md)
