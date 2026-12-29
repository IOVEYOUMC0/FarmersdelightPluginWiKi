---
icon: wrench
---

[简体中文](../zh-cn/troubleshooting.md)

# Troubleshooting

Start with `/fd version` or `/fd ver`. Admins can copy the build and environment report, check the CraftEngine requirement and distinguish registered addons from plugins declaring only a dependency. Check startup logs for plugins that failed to load. See [Commands and permissions](commands.md).

## Where the logs are

Everything FarmersDelight prints goes to the normal server console and `logs/latest.log`. There is no separate
log file.

### Console / log language

Set `language: zh_cn` or `language: en_us` in `plugins/FarmersDelight/config.yml` for logs and the console. If empty or unavailable, FD tries the CraftEngine locale, the JVM locale, then `zh_cn` or another available language. Player menus and chat prefer the player's client language.

After editing `language`, use `/fd reload all`. Running `/fd reload lang` alone uses the setting already in memory. If you only changed translations in `plugins/FarmersDelight/lang/*.yml`, use `/fd reload lang` and reopen the menu. Startup fills missing translation keys.

### Debug logging

Off by default. When you are chasing a specific subsystem, enable it narrowly:

```yaml
debug:
  enabled: true
  categories: [cooking_pot, stove, skillet, tray]
```

Useful categories: `cooking_pot`, `stove`, `skillet`, `tray`, plus `startup`, `recipe`, `loot` for the
per-subsystem boot breakdown. Set `categories: []` (or leave `enabled: false`) for a quiet server; use `all`
or `*` only temporarily. Everything in these categories is also written at `FINE`, so raising the logger level
surfaces it without turning debug on.

## Symptom → cause → fix

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| FarmersDelight never enables; log says a dependency is missing | CraftEngine not installed | Install a compatible CraftEngine build **26.8.2 or newer**. FarmersDelight declares it as required in `paper-plugin.yml`. See [Requirements](requirements.md) for tested versions. |
| Plugin fails to load with an unsupported-version / class error | Server below MC 1.21.5 or Java below 21 | Run **Paper/Folia 1.21.5+** on **Java 21+**; a Minecraft 26.x server requires **Java 25**. |
| Custom items/blocks show purple-and-black textures | Client not using the current resource pack | Run **`/ce reload all`** to rebuild the pack (plain `/ce reload` won't); make sure the player accepted the pack. See [Resource pack](resource-pack.md). |
| Handheld skillet interaction reports `ObfuscatedItemModelProcessor` / `NoClassDefFoundError` | CraftEngine 26.9.1 no longer ships the old client model processor | Install this FarmersDelight build and fully restart; the plugin falls back to the server-side item model and logs one warning, then run **`/ce reload all`** to rebuild the resource pack. |
| `/ce item give ... farmersdelight:cooking_pot` says unknown item | CraftEngine content didn't parse | Check console for a CraftEngine behavior error ([Verifying](verifying.md)); fix the named block config; `/ce reload`. |
| Console shows a CraftEngine behavior error naming a property | A block's config is missing a required property | Not a crash — a signal. Restore the named property on that block, then `/ce reload`. See [Verifying](verifying.md). |
| A block places but does nothing (e.g. farmland never changes moisture) | Its behavior aborted its load on a missing property | Same as above — read the behavior error, fix the property. |
| Cooking pot / skillet on a heat source won't cook | Block below isn't a recognised heat source | Confirm it against `heat-sources` in `config.yml` (lit campfire, `farmersdelight:stove[fire:true]`, magma, lava, fire). |
| Hoppers eat items / duplicate containers around stations | Hopper bridge conflict | Set `hopper-interactions.enabled: false` to isolate, then re-tune per-station toggles. See [First config](first-config.md). |
| A recipe you deleted came back after an update | `recipes.merge-missing-bundled` re-added it | Keep `merge-missing-bundled: false` if you delete recipes on purpose. See [Migration](migration.md). |
| A new setting from an update seems to do nothing | Reading a stale value | Config auto-migration reconciles keys on startup; if you hand-edited, confirm the key name matches the shipped `config.yml`. |
| Edited a shipped CE resource but the change didn't apply | Edit not picked up | Run `/ce reload all` (config edits alone can use `/ce reload`, but model/texture changes need the `all` pack rebuild). If you *deleted* a file expecting it to stay gone, note that `craftengine-resources.auto-completion: true` restores deleted files — set it `false` to keep deletions. |
| Console warns about active block / cooking-pot counts | Performance thresholds crossed | Logging only; raising `performance.warnings` thresholds saves no runtime work. Profile before tuning budgets; see [Performance diagnosis & tuning](performance.md). |
| Errors after a `/reload` or PlugMan action | Hot-reload tore down live references | Never hot-reload. `/stop` and start again, or use `/fd reload` / `/ce reload`. |

For repeatable profiling steps and budget tradeoffs, see [Performance diagnosis & tuning](performance.md).

## Multiplayer skillet load

Handheld cooking checks only active cooking sessions and stops its timer when idle. Recipes use a material index; models are generated during CE pack builds. At normal TPS, N continuous sessions require about 20N checks and at most about 5N proactive progress updates per second, plus start/stop packets and ordinary inventory sync. These are code operation counts, not measured server MSPT, GC, or bandwidth results.

Disabling `skillet.handheld.progress-display.enabled` stops periodic display construction and packets while the model stays unchanged; ordinary inventory sync still preserves the cooking appearance. Disabling `skillet.handheld.enabled` stops handheld cooking and skips subsequent automatic model generation.

Placed skillets poll up to 512 tracked pans every 4 ticks by default. Exceeding `skillet.tick-budget` delays processing and may slow cooking. Smoke and sound are rolled before querying chunk viewers; the default probabilities skip this query on about 87.3% of polls. `performance.budgets.chunk-effect-packet-budget` caps effect broadcasts per chunk per tick; each broadcast still reaches multiple nearby players, so this is not a total network packet cap. For dense cooking areas, reduce `skillet.effects.viewer-distance`, lower effect probabilities, or disable effects, then measure the result with a profiler.

## Profile individual features

Players and console senders with `farmersdelight.command` and `farmersdelight.admin` can run `/fd stats profile 200 all`, about 10 seconds at normal TPS. Both regular and debug builds support sampling without verbose logging. A second profile is refused while one is running. The session still stops if the player moves or logs out.

- Start with `/fd stats doctor` to check recipe loading, storage, queues and restart notices. This read-only check leaves profiling unchanged.
- `/fd stats` shows current activity and whether sampling has started, is running or has finished. The console has no current world.
- `/fd stats details [page]` shows the current or last sample. Dispatch timings include P50, P95 and P99 when history exists. The panel lists features with recorded calls and up to five measured pot hotspots.
- `/fd stats addon [--page=N]` lists the available reports. Only a player can request `/fd stats addon <id> [page]`. Use `/fd version` for the plugin list.

| Feature argument | Timed work |
| --- | --- |
| `all` | All features below |
| `cooking_pot` | One cooking pot update on its owning region |
| `handheld` | One active handheld session check, progress update and completion |
| `handheld_display` | Display refresh including copy construction and submission, excluding network-thread sending |
| `skillet` | One placed skillet update including called effects and serving logic |
| `stove` | One stove cooking update, excluding entity burns |
| `serialization` | Live container saves plus the three timings below; parked-tag passthrough skips live saves |
| `item_serialization` | CE item NBT encoding in instrumented paths |
| `serialization_lock` | Instrumented save-lock acquisition, excluding outer locks already held |
| `inventory_holder` | Instrumented `getHolder(false)` queries |
| `recipe_match` | One cooking pot or cutting board recipe lookup |
| `recipe_fill` | One cooking pot fill request including ingredient selection, transfers and early returns |
| `station_tick` | One cooking pot tick pass for a registered pot |
| `gui_refresh` | One recipe-viewer list/detail screen refresh |

For example, use `/fd stats profile 600 handheld` for handheld load, then `/fd stats profile 600 handheld_display` for display refreshes. Duration is clamped to 20-12000 ticks; defaults are 200 ticks and `all`. Results include calls, calls per second, total/average/maximum time and P50, P95 and P99. Times are milliseconds; call rates use actual elapsed time. A missing feature row means no calls were recorded for that feature in this sample. Check the selected filter and workload.

Each feature retains the latest 4096 calls for percentiles; counts, totals and maxima cover the entire profile. Pot hotspots include world and coordinates, retain the first 4096 pots encountered, and report omitted calls. When sampling is off, no timer calls, sample recording, additional full-player scans or per-tick logs are added.

Feature timing runs on the executing thread and counts calls that start and finish within the profile. Timings include callees: `handheld_display` may already be included in `handheld`, so rows are not additive. Pot dispatch passes include synchronous updates on Paper but mainly task submission on Folia. Elapsed-time measurements include thread pauses and are not CPU usage, server MSPT or total network traffic. Use the server's existing spark profiler for call stacks, GC and server-wide bottlenecks.

Building with `-PdebugTools=true` produces `farmersdelight-<version>-debug.jar` with the `/fd debugtools` scene tools. Release builds produce `farmersdelight-<version>.jar`. These are the same plugin: install only one.

In a dedicated test area, use `/fd debugtools scenario cooking_pot 64 200 100` to prepare up to 64 pots, let them run for 100 ticks, then sample for 200 ticks. Check the number actually activated before comparing runs. `/fd debugtools stop` ends the current test. Use `/fd debugtools undo` as the same player to clean up the latest batch before creating another or restarting. See [scenario parameters](../../api-docs/en/debug-tools.md).

Use `/fd debugtools test handheld 200 200` for simulated computation load: count independent sessions, without held items, repeated right-clicking or nearby heat. It consumes no player items. The result reports updates, display builds, completions and computation time per simulated tick. It covers slot matching, progress, display copies and completion recipe checks; it excludes networking, experience events, live inventories and Folia region dispatch, and is not the MSPT of 200 real players. It uses the loaded beef campfire recipe time. `stop` reports the partial sample and ends it; logout cleans up. Use `/fd stats profile 200 handheld` and `handheld_display` for real handheld sessions.

## The right reload for the job

| You changed… | Run |
| --- | --- |
| Gameplay switches, buffs, trades, straw advancement or stats | `/fd reload config` |
| Layouts in `gui.yml` or translations in `lang/*.yml` | `/fd reload gui` or `/fd reload lang` respectively |
| `language` in `config.yml` | `/fd reload all` |
| Pot and board recipes or special recipe cards | `/fd reload recipes` |
| FD matching in `common-tags.yml` | `/fd reload tags` |
| Vanilla registry tags, enchantments or damage types | Full restart. See [configuration files](first-config.md#which-file-to-edit) |
| CraftEngine resources — models/textures (needs a pack rebuild) | `/ce reload all` (or `/ce reload pack`) |
| CraftEngine config only — blocks/items/recipes, no pack rebuild | `/ce reload` |
| Anything that needs a clean class load | `/stop`, then start the server |

`/fd cleanup` removes orphaned proxy displays and runs addon cleanup handlers. See [Command permissions](commands.md) before using it.

## Folia concurrency stress checklist

The region-owned work (cooking pot ticks, hopper transfers, GUI writes, display refreshes) cannot be verified by
the repository checks; it needs a live Folia server. Run this round after changes to `TickManager`, a station
manager, the container GUI or the scheduler adapter, and keep the console output and `/fd stats details` results with
the deployment notes.

**Setup.** Folia server with the current FD jar, the CraftEngine jar the build targets, Java per the version
table, and spark installed. Use a test world with a few players; `/fd stats profile 600` takes 30 seconds and
`/fd stats profile 600 station_tick` narrows it to the pot pass.

1. **Many regions.** Place 20–40 stations (pot, cutting board, skillet, stove) spread over at least three
   regions; start cooking in all of them, then teleport away until the chunks unload and back again. Expected:
   no `thread not owned by region` / `IllegalStateException` in the console, no stations frozen mid-batch, no
   duplicated meals.
2. **Concurrent GUI writes.** Two players in different regions open different stations and insert/move items at
   the same time. Expected: clicks are accepted atomically, no item loss or duplication, and a station whose
   region is busy still saves its state on the next tick.
3. **Hopper input/output.** Feed a pot/board from hoppers and drain the result while players interact. Expected:
   no `Inventory` resize races, no gaps in the progress bar, and the hopper paths stay inside the same region
   as the station.
4. **Reload under load.** Run `/fd reload all` and `/ce reload` while stations are cooking. Expected: stations
   resume from a consistent state, no flood of `advancement.award_failed` warnings, and the tag bridge
   (`CraftEngineTagBridge`) refreshes without touching another region's world state.
5. **Disable under load.** Stop the server (or disable the plugin) while several players are buffed and stations
   are active. Expected: buff flush respects the shutdown budget, no blocked main thread waiting on a task
   queued behind it, and no "scheduler refused" warnings on a normal stop.
6. **Measure.** Run `/fd stats profile 600 all` and open spark during the busiest station cluster. Record
   `station_tick` / `recipe_match` / `gui_refresh` call counts and P95, plus the Folia region count. A number is
   only meaningful next to the scenario; zero calls means the path did not run in the window.

Passing this checklist means the region boundaries were exercised, not that every third-party plugin or custom
world has been proven. Record the Folia build, Java version, CraftEngine build and results with the round.

## Next

[Migration & upgrades →](migration.md)

Debug activate processes only your latest placement batch. Undo holds eight batches per player and skips replaced containers. Stop also stops that test's profile. Recipe editing retains session drafts after Escape/cancel; reopen the same editor to resume, before logout or reload clears them. Accepted writes and runtime refresh continue independently of logout. Failed feedback may mean the file was written but publication was not confirmed; inspect the console.
