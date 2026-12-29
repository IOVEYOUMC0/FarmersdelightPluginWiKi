[简体中文](../zh-cn/statistics.md)

# Gameplay statistics and placeholders

A cooking pot makes four servings of beef stew. A player takes two and a hopper extracts the rest. Server production goes up by four. The player's collection count and the server collection count each go up by two. Enable gameplay statistics to show these totals on a scoreboard or HUD.

## Enable collection

Full gameplay statistics are off by default. Set these values in `plugins/FarmersDelight/statistics.yml`, save the file and run `/fd reload config`. Both `/fd reload` and `/fd reload all` also read this file.

```yaml
enabled: true
flush-interval-seconds: 30
```

Full statistics start when enabled. Set `enabled: false` and reload to pause. Re-enabling resumes from the saved totals without backfilling missed actions. [Runtime stats and profiling](commands.md) and bStats work independently.

For tasting history alone, leave this file disabled. Enable `food-collection.enabled` in `config.yml` and keep `food-collection.track-consumption: true`. The [food collection](first-config.md#food-information-collection-and-effects) still records tastings in the same database.

## Scoreboards and HUDs

Install PlaceholderAPI and FD will register its placeholders on startup. The examples below show total servings made on the server, servings collected by the current player, beef stew collected by that player and apple jam made on the server.

```text
%farmersdelight_stats_global_cooking_pot%
%farmersdelight_stats_player_cooking_pot_taken%
%farmersdelight_stats_player_cooking_pot_taken|farmersdelight:beef_stew%
%farmersdelight_stats_global_fruitsdelight:jam_made|fruitsdelight:apple_jelly%
```

- `player_` uses the player supplied by the display plugin. `global_` gives this server's total. Player actions also count towards server totals. Actions without a player, including automation, count only towards server totals.
- You can omit `farmersdelight:` from built-in keys. Use full IDs for addons. Append `|` and a detail ID to filter the result. Totals already include the detail counts.
- `%farmersdelight_stats_enabled%` shows whether collection is on. `%farmersdelight_stats_ready%` shows whether the database is ready. Both return `1` for yes and `0` for no.
- The first request for a value can show `-` while FD loads it asynchronously. Wait for the next display refresh. A returned `0` means the value is known to be zero. If `-` persists, check collection, database readiness, addon registration and player context. A `player_` request for a server-only key also returns `-`.

For an admin panel, use `%farmersdelight_runtime_active_blocks%` for active blocks or `%farmersdelight_runtime_profile%` for profile state (`idle`, `recording`, `complete`). Both work while gameplay collection is off.

For asynchronous work, `%farmersdelight_runtime_async_running%`, `%farmersdelight_runtime_async_queued%` and `%farmersdelight_runtime_async_rejected%` report estimated running tasks, queue depth and total rejections. These work with gameplay collection off.

PlaceholderAPI 2.12.3 was verified on Paper 26.2-121. Version 2.11.6 failed to load on that build. If placeholders remain unexpanded, check that PlaceholderAPI enabled successfully.

## Leaderboards

- `%farmersdelight_stats_top_1_name_cooking_pot_taken%` shows the name of the player who took the most meals.
- `%farmersdelight_stats_top_1_value_cooking_pot_taken%` shows that player's total.
- `%farmersdelight_stats_top_2_value_cooking_pot_taken|farmersdelight:beef_stew%` shows the second highest number of beef stews taken.

Ranks range from 1 to 100 for player metrics. The first request loads asynchronously. Changed boards refresh on demand at most once every five seconds and retain the previous complete snapshot while loading. Missing ranks, unavailable metrics and cold results display `-`. Names come from the last 4096 distinct players who joined with statistics enabled during this run. Unknown names display `-`. FD performs no network lookups and keeps names out of the statistics database.

## Built-in keys

All entries except cooking pot production support both player and server totals.

| Key | What counts | Optional detail |
| --- | --- | --- |
| `farmersdelight:cooking_pot` | **Server only**. Servings stored in the pot when cooking finishes. Extraction adds nothing | Result item ID |
| `farmersdelight:cooking_pot_taken` | Servings delivered to a player through the menu or a held container. Hoppers are excluded | Result item ID |
| `farmersdelight:cutting_board` | One cut per ingredient consumed, even when the random roll yields nothing. A refused drop excludes the whole cut. Dispensers count only towards the server total | None |
| `farmersdelight:skillet` | Items delivered by a handheld skillet or successfully dropped by a placed skillet | Result item ID |
| `farmersdelight:stove` | Cooked items successfully dropped by a stove. Returned ingredients are excluded | Result item ID |
| `farmersdelight:crops_harvested` | Manual harvests handled by FD for mushroom colonies and mature upper halves of tall crops. Only these two interactions count | None |
| `farmersdelight:food_consumed` | Times a player consumed an FD item or an item carrying an FD food tag such as meals, snacks or drinks | Food ID |
| `farmersdelight:buff_gained` | Once when a buff becomes active. Refreshes, level changes and restoration from saved data are excluded | Buff ID |
| `farmersdelight:cooking_xp_milli` | Base XP from each cooking XP event, multiplied by 1000 and rounded per event. A value of 1500 means 1.5 base XP. Orb payouts and [skill rewards](profession-xp.md) can differ | Source such as `stove` |
| `farmersdelight:recipes_unlocked` | One per recipe unlocked by obtaining an item. Command and API grants are excluded. Locking a recipe again leaves the count unchanged | Recipe type such as `cutting_board` |

Placed skillets count output and send the XP event after a confirmed drop. A cancelled drop preserves the ingredient and cooking progress.

## Addon keys

These five addons provide server totals after registration. Query them with `global_`.

| Key | What counts | Optional detail |
| --- | --- | --- |
| `barbequesdelight:grilled` | Cooked items confirmed in a grill slot. Burning and collection add nothing | Result item ID |
| `brewinandchewin:fermented` | Items added to the keg output slot when fermentation finishes | Result item ID |
| `brewinandchewin:fermented_mb` | Finished fluid volume in mB before automatic pouring. Keep this separate from item counts | Fluid ID |
| `crabbersdelight:fish_caught` | Catch items stored in crab traps, including non-fish items. Collection and hopper transfers add nothing | Catch item ID |
| `crabbersdelight:worms_produced` | Worms added to the worm bin, limited to what fits | `crabbersdelight:worm` |
| `fruitsdelight:jam_made` | Portions made when a cauldron batch turns into jam, currently three per batch. Bottling, pouring back and making jello add nothing | Jam ID |
| `villagersdelight:crops_harvested` | One per crop harvested by a villager. Covers configured CE crops, vanilla crops and CustomCrops block stages cleared to air. Previews, external API calls and planting are excluded | None |

## Storage and privacy

FD stores player UUIDs, keys, optional detail IDs and totals locally in `plugins/FarmersDelight/statistics.db`. Restrict access to the database, backups and display plugins. Keep the files private when reporting an issue.

FD writes to SQLite asynchronously every 30 seconds by default. Choose a whole number from 1 to 3600 seconds. A normal shutdown attempts to save pending changes. A forced stop can lose increments since the last successful write. Database failures can extend that window. Keep a separate transaction log for valuable rewards.
