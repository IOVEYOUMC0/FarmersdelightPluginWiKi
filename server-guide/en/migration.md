---
icon: arrows-rotate
---

[简体中文](../zh-cn/migration.md)

# Migration & upgrades

Whether you are coming fresh from the original mod or upgrading an existing FarmersDelight install, these are
the things that behave differently from "just overwrite the files". This page covers the operational rules;
the block-level details (legacy canvas_rug, `boost-chance` defaults, tomato-vine and stove-burn changes) are
in [Block behavior configuration](block-behaviors.md).

## Addon upgrades and delivery recovery

For the current development builds, BrewinAndChewin and BarbequesDelight require FD's
`item-delivery-archive` feature. Check [the feature matrix](../../api-docs/en/farmersdelight-api.md)
before upgrading. Back up the world and plugin data, stop the server, replace the matching jars and restart.

A lower keg capacity preserves the existing liquid and its XP share. Drain excess liquid before adding more.
Solid fermentation needs the `O` output slot. A malformed tank can lock the original data. Back it up before repair.
Legacy tanks with no `xp_amount` treat the full volume as XP-bearing.

Check `plugins/FarmersDelight/station-drop-recovery/` after a refused container drop or a partial delivery.
Compare each record with the live inventory, station and dropped items before compensation. A recorded item
can represent an uncertain outcome. Do not replay records automatically or refund a whole batch already partly delivered.

With `item-delivery-outcomes`, keg Shift pickups and FruitsDelight player deliveries can distinguish a complete delivery, refusal and an uncertain outcome. Older Boolean receipts only indicate whether a refund is safe. If a FruitsDelight `state-recovery/` record says `status=unconfirmed`, check FD’s records and the dropped items as well.

**Stop the server before backing up CrabbersDelight.** Keep `bottled_notes.yml`, `bottled_notes.yml.receipts` (when present) and `bottled-note-claims/` together. The first successful save moves legacy delivery IDs into an append-only journal. YAML tracks the committed length and checksum. Use a filesystem that supports atomic replacement within the directory. Preserve damaged files and restore a matching backup. Older builds cannot read the journal. For a downgrade, restore a pre-upgrade backup and reconcile deliveries and claims made since then.

## Coming from the mod

This is a **port**, not the mod. Intended gameplay matches Farmer's Delight, but only what these CraftEngine
configs actually ship exists on your server. Worlds are ordinary Paper/Folia worlds — there is no mod-world
import step. Install the plugins, generate the pack, and the content appears. Crops, stations, foods and
recipes are placed and crafted in-game exactly as a player would expect.

## Recipe ids are save keys

Recipe unlock progress (when `recipes.discovery.enabled: true`) is stored **per recipe id**. Treat a recipe's
id as a stable save key:

- **Renaming** a recipe id makes discovery see it as a brand-new recipe — players lose the "unlocked" state on
  the old id.
- Keep ids stable across your own edits if you use discovery, or accept that a rename resets that recipe's
  unlock state.

### Back up discovery progress

Stop the server completely. Back up `plugins/FarmersDelight/recipe-discovery.db` with its `-wal` and `-shm` sidecars if present. Legacy `recipe-discovery.yml` is imported only on the first successful initialization. Later edits to it do not restore progress. Back up player data for favorites and recent recipes. After restarting, check `/fd stats doctor` and `/fd recipe discovery status playerName`.

### Restore access to search and favorites

If your previous config had no [recipe module switches](first-config.md#recipe-search-and-favorites), both modules start disabled. Set `recipe-search.enabled` to `true` for keyword and held-item searches. Set `recipe-favorites.enabled` to `true` for favorites and recent recipes. Save and run `/fd reload config`. Disabling favorites preserves existing lists and pauses history recording.

## Config auto-migrates renamed keys

On every startup FarmersDelight reconciles your `config.yml` against the one the running build ships, **without
changing any value you set**:

- keys the new build **renamed** are moved to their new name, carrying your value;
- keys the new build **retired** are removed;
- settings **added** by the update are merged in, with their explanatory comments.

So after a plugin update you do **not** need to hand-migrate `config.yml` — your tuned values survive, new
settings appear at their defaults, and dead keys are cleaned up. (A backup failure during this process is
reported in the log rather than aborting the update.)

Villager and wandering-trader offers live in `world-data.yml`. Knife harvest rules for the straw advancement live in
`drops.yml`. The cutting board's per-item and per-tag display tables now live in `display-overrides.yml`
(`items` / `tags`). When a legacy `config.yml` still contains `world-data:`, `drops:`,
`cutting-board.display-overrides` or `cutting-board.display-tag-overrides`, that section is moved to the matching
file automatically. Renamed settings inside `config.yml` (`hopper-interactions` per station became `allow-hopper`;
the `performance.*` knobs grouped under `warnings` / `budgets` / `proxy-display`) are rewritten in place. The
affected files are backed up before the move; edit the standalone files after that point.

Check `straw` in older `drops.yml` files. Paper ignores rules with blank values. Use an empty map for each enabled rule, e.g. `short_grass: {}`. Keep intentional deletions and remove the entire line to disable a rule. Save and run `/fd reload config`. See [straw advancement settings](first-config.md#stations-straw-and-trades).

**The knife mob drops moved out of `drops.yml` and into the CraftEngine pack** (the `farmersdelight:*_from_*`
entries in `vanilla_loots.yml`), where CraftEngine parses them with the rest of the pack's loot and they are
edited the same way. A `mob-extra` / `mob-extra-tools` section left in `drops.yml` is ignored silently —
change those drops in the pack instead. Rules an addon registers at
runtime through `FarmersDelightKnifeDrops` are unaffected.

## Installing and updating bundled files

### CraftEngine resources

Each module controls resource installation in its own `config.yml`.

```yaml
craftengine-resources:
  auto-completion: true
```

This setting defaults to `true`. At startup it restores missing bundled files, including files you deleted.
Set it to `false` to manage the pack yourself. Existing block and recipe files generally need a manual merge.
Buff icons have their own upgrade rules.

### Upgrading buff icons

1. Stop the server and back up your custom packs. Update FarmersDelight and any installed copies of Brewin' And Chewin' and Fruits Delight together using JARs from the same build set. Check `craftengine-resources.auto-completion` in each module.
2. Start the server. Each module with auto-completion enabled installs missing files. Modules that ship a migration manifest then check individual entries in `plugins/CraftEngine/resources/<namespace>/configuration/buff_hud.yml`.
3. Review the entries kept under the rules below and merge any changes you need. Rebuild and distribute the CraftEngine resource pack and have players load it.

| Check | Upgrade behavior |
| --- | --- |
| The old fields match the bundled defaults, the old PNG matches the default SHA-256, and the new image path has no conflict | The entry switches to a frameless icon. You can change the background separately in `buff-config.yml` |
| The entry or old image was edited, the old PNG is missing, or the new path already contains a different image | The original entry and existing images stay in place. Review your customizations before merging the entries you want to update |
| Auto-completion is disabled for the module | Merge that module's icon definitions, fonts and textures manually |

Before writing changes, the module saves a `*.bak` file beside the configuration. Keep this backup.
Later startups skip entries that have already migrated.

For manual upgrades, check the images in `textures/font/buff_effect/` and their fonts against the [addon icon instructions](../../api-docs/en/buffs.md).
Older images still display their built-in frames. `icon-opacity` cannot change a background baked into a PNG.
Running `/fd reload config` alone cannot update the resource pack on players' clients.

### Recipe files

```yaml
recipes:
  merge-missing-bundled: false
```

A recipe file is written **only when it is entirely missing**. Recipes added by an update never reach a server
that already has `recipes/*.yml`. On startup the ids that exist in the jar but not on disk are listed once in
the console. To pull those new ids in, set `merge-missing-bundled: true` — but leave it **false** if you
deleted recipes on purpose, because merging brings every deleted recipe back. An id already on disk is never
overwritten under either setting. The same switch covers the bundled cards in `recipes/special_recipes.yml`,
and deleting a card from that file disables it while the switch stays off.

### Addon cooking-pot, cutting-board and special recipes moved into the packs

CrabbersDelight, BrewinAndChewin, BarbequesDelight and EndsDelight no longer ship their cooking-pot,
cutting-board and special recipes as `plugins/<addon>/recipes/*.yml`. The recipes now travel with each addon's
CraftEngine pack, at `plugins/CraftEngine/resources/<addon>/configuration/farmersdelight/`, under the
`cooking_recipes`, `cutting_recipes` and `special_recipes` root keys. Ids and entry fields are unchanged; what
changed is where they live and how they take effect:

- The old `plugins/<addon>/recipes/{cooking_pot_recipes,cutting_board_recipes,special_recipes}.yml` files are
  **no longer read** and can be deleted. If you edited one, move those edits into the pack directory above and
  run `/ce reload all` (or restart). Upgrading releases the new pack files automatically; an existing file of
  the same name is never overwritten.
- Editing these recipes takes `/ce reload all` (or a restart) instead of `/fd reload`: CraftEngine reads pack
  content while it loads packs.
- Each addon's own recipes (Brewin' And Chewin's keg fermenting and pouring, BarbequesDelight's grilling and
  skewering) moved into its pack too, at
  `plugins/CraftEngine/resources/<addon>/configuration/recipes/`. They keep one extra layer:
  `plugins/<addon>/recipes/<same file>.yml` is **still read on top** and wins for the ids it defines — that is
  the file Brewin' And Chewin's in-game keg recipe editor writes. So the old file may stay as an override layer
  (identical to the shipped defaults, so nothing changes) or be deleted in favour of the pack copy; editing the
  pack copy takes `/ce reload all` as well.

### Loot injection data pack

Upgrading removes the old FarmersDelight loot data pack from each world — its damage-type files are carried
over to the damage data pack first, so nothing is lost. Loot injection is now CraftEngine pack data: edit
`vanilla_loots.yml` in the FarmersDelight pack and run `/ce reload all`. See [First config](first-config.md).

## Upgrade checklist

1. Stop the server (`/stop`) — do not hot-swap the jar.
2. Replace both the FarmersDelight jar and, if updated, the resource pack.
3. Start the server. Let `config.yml`, `world-data.yml` and `drops.yml` auto-migrate and CraftEngine resources auto-complete.
4. Read the console: check the *Content ready* line and the one-time "missing bundled recipe" notice; decide
   whether you want those recipes (`merge-missing-bundled`).
5. If the update changed shipped CE resource files you had edited, merge those changes by hand.
6. Regenerate the pack (`/ce reload all`) and confirm textures in-game.
7. Skim [Block behavior configuration](block-behaviors.md) for any block-specific one-time migration steps
   your upgrade calls for.

## Back to the guide

[Server Owner Guide home →](README.md)
