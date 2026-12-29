---
icon: gauge
---

[简体中文](../zh-cn/performance.md)

# Performance diagnosis & tuning

Identify the expensive feature before changing its settings. `performance.warnings` controls logging; raising a threshold saves no computation. Default budgets do not guarantee server MSPT.

## Run a comparable profile

1. Save the [`/fd version` report](commands.md) and record player counts, loaded stations and stations actually cooking. On Folia, also record whether stations share one region or span several regions.
2. Wait for chunk recovery, recipe registration and the *Content ready* message. Observe idle stations, normal cooking and dense automation separately. Distinguish the first recipe-book open from later opens.
3. Use a player or the console with `farmersdelight.command` and `farmersdelight.admin`. Run `/fd stats profile 600 all`, about 30 seconds at normal TPS. Check `/fd stats` for progress and `/fd stats details [page]` for results. Feature selectors and sample limits are documented in [Profile individual features](troubleshooting.md#profile-individual-features).
4. Use the server's spark profiler to inspect executing-thread call stacks, allocations/GC and MSPT. On Folia, inspect busy region threads as well as the global scheduler.
5. Repeat three times with the same load. Change one setting and repeat the measurements. Compare maximum time and P95, and check serving throughput, hopper pacing and displays.

Feature timings include callees and cannot simply be added together. They measure elapsed time. Network submission is not actual transmission, and region timings are not server-wide MSPT. Zero calls usually means the feature did not execute in that window.

## Food and recipe profiles

Both regular and debug builds accept the six feature IDs below. Run `/fd stats profile 600 recipe_plan`, open the planner, try several routes and check `/fd stats details` after the sample. The default is `200 all` with duration clamped to 20–12000 ticks. Profiling leaves modules and player actions under your control.

| Feature ID | Trigger | Timing scope |
| --- | --- | --- |
| `food_index_build` | Enable a food entry point, then update registrations or reload configuration during sampling | One step of the index build, including final assembly when due. A rebuild can span multiple calls |
| `food_collection_load` | Enable collection and tasting, then have a player rejoin | Elapsed wait and execution for one asynchronous batch read. An already loaded snapshot needs no query |
| `recipe_plan` | Open a plan, switch routes or refresh the tracking list | Player-thread recipe, inventory and matching capture. Background solving and UI completion run separately |
| `recipe_tracking_refresh` | Start tracking, change inventory or wait for the fallback refresh | Refresh entry point including small synchronous lists. Async completion falls outside this scope |
| `recipe_share` | Preview a recipe or send a targeted share after cooldown | Sender processing and dispatch. Check recipient execution, network timing and delivery separately |
| `crop_inspection` | Use empty-hand lookup or the inspection tool on a supported crop | Protection checks and display work after identifying the crop. Excludes the initial ray trace |

Rows report calls and timings. Cache hit rates, SQL execution time and connection counts need separate measurements. Use `/fd stats` and `/fd stats doctor` for async queues. Compare a login burst with repeat browsing separately. See [configuration and placeholders](first-config.md#food-information-collection-and-effects) for `food-information.index-items-per-tick`, inventory debounce and planning limits.

## Station particles and ambient sound budgets

The top-level `station-effects` section in `config.yml` defaults to off. When enabled it limits effects per viewer after the existing distance, chunk and viewer checks. It covers pot bubbles, steam and sounds, skillet smoke and sizzling, and stove smoke, flames and crackling. Cooking progress, ingredient processing and output counts are unchanged.

| Key under `station-effects` | Default | Range and behavior |
| --- | --- | --- |
| `enabled` | `false` | Keep the existing station effects settings when off |
| `max-distance` | `32` | 1–128 blocks, an additional distance cap |
| `far-distance` | `16` | 0 to `max-distance`. Thin out effects beyond this distance |
| `far-divisor` | `3` | 1–64, admit one in N distant requests. Use 1 for full frequency. Particles and each of three sound groups have separate counters |
| `particles-per-tick` | `48` | 0–4096 particles per player per tick. Skip the whole batch if it exceeds the remaining budget. Zero suppresses managed particles only |
| `stations-per-tick` | `16` | 0–256 distinct effect positions per player per tick. Zero suppresses managed particles and sounds |
| `sound-interval` | `8` | 0–200 ticks between sounds of the same group per viewer. Zero removes this interval |

Compare effects nearby and at a distance in a dense area, and check serving times. Display entities retain their `performance.proxy-display` settings. Player buff particles use `buff-config.yml`. Only the corresponding FD effect paths use these limits.

## Profile saves and serialization

```text
/fd debugtools profile serialization 600
/fd debugtools stop
/fd stats details
```

Requires a debug build and `farmersdelight.admin`; release builds can use `/fd stats profile 600 serialization`. The debug entry defaults to 600 ticks and accepts 20-12000. Only one server-wide session runs at a time, capturing executing calls across regions rather than filtering by the initiating player.

Results cover live container saves, item NBT encoding, instrumented save-lock acquisition and holder queries with snapshots disabled. Rows show calls, average, P95, maximum and total time. Save hooks cover FD, BAC, CAB and BBQD; parked-tag passthrough skips live-save timing. Encoding can also occur in other instrumented paths such as item packing; lock timings exclude an outer lock already held by the caller.

Operate normally and wait for autosave; opening a GUI does not guarantee persistence. The details panel hides rows with no recorded calls. Extend the sample if needed. No save, chunk unload or reload is forced, and inventory contents are unchanged. Use `/fd stats details` to review the last sample after stopping. Nested rows are not additive MSPT and exclude whole CE chunk encoding, compression and disk writes. Use spark alongside these measurements for call stacks and GC.

## Budget effects and tradeoffs

These are fresh-install defaults; existing servers use their actual `plugins/FarmersDelight/config.yml`. Apply FD setting changes with `/fd reload config`. Replacing a plugin JAR requires a full restart.

| Config path | Default | Tuning tradeoff |
| --- | --- | --- |
| `cooking-pot.tick-budget` | 512 / 4 ticks | Fewer active pots per pass; rotation above the budget can delay responses and serving |
| `skillet.tick-budget` | 512 / 4 ticks | Fewer placed pans polled; cooking may slow above the budget |
| `stove.tick-budget` | 512 / 4 ticks | Fewer cooking stoves polled; processing and serving may be delayed |
| `performance.budgets.reload-recipe-registrations-per-tick` | 32 | Slower reload completion with less registration work per tick; 0 is treated as 1 |
| `performance.budgets.reload-visual-refreshes-per-tick` | 32 | Slower station display recovery after reload |
| `performance.budgets.startup-chunk-loads-per-tick` | 16 | Slower FD recovery from already-loaded chunks at startup; does not control every addon |
| `performance.budgets.chunk-effect-packet-budget` | 50 | Fewer particle/sound broadcasts per chunk per tick; each broadcast may reach many players, so this is not a total packet cap |
| `performance.budgets.effect-tick-interval-ticks` | 4 | Raise this to update food effects less often; bars become less smooth, while durations still decrement by the interval |
| `performance.proxy-display.view-distance` | 64 | Distant station displays disappear sooner |
| `performance.proxy-display.sync-interval-ticks` | 20 | Raise this for fewer visibility checks; display changes when approaching/leaving take longer |
| `performance.proxy-display.sync-batch-size` | 256 | Fewer displays checked per pass; a complete rotation takes longer |
| `skillet.handheld.progress-display.enabled` | true | Disabling removes periodic progress refreshes while retaining handheld cooking |

Pots and stoves advance their timers in game ticks, but insufficient budgets can still delay completion processing. Skillet cooking can also slow. Compare gameplay throughput as well as per-tick time when lowering budgets.

## Native CE display culling

Packet item/text displays created through FD's API, including addon displays, automatically join CE's enabled entity culling. `client-optimization.entity-culling.enable` must be supported by the CE build and applied with a full restart. When disabled, FD keeps its distance-based display behavior. No extra FD switch is required.

FD view distance still limits the tracking range. CE's `view-distance`, `ray-tracing`, player settings and rate limiting control distance/occlusion inside that range. Disabling ray tracing stops wall occlusion; seeThrough text keeps its through-wall behavior. Versions supporting `update-display-view-range` can retain hidden entities and restore the latest appearance; older versions remove and respawn them. Do not add newer-only settings to CE 26.8.2.

Test wall occlusion, food/progress changes while hidden, uncovering, two viewers, destruction/unload while hidden and reconnecting. Profile CE's culling thread, actual network traffic and GC with spark while checking display correctness. Lower FD sync time alone does not establish a server-wide performance improvement.

## Diagnose by scenario

| Scenario | Observe first | Adjustments to try |
| --- | --- | --- |
| Dense pots and hopper automation | `cooking_pot` P95/max; matching and hopper-event stacks | Pot budget, effect probabilities and viewer distance; server settings and other plugins also affect hopper pacing |
| Many handheld pans | `handheld`, `handheld_display`; model and packet allocations | Disable periodic progress display and compare; use `skillet.handheld.enabled` to disable the mechanic |
| Many station displays | Visibility-sync stacks and actual network load | Reduce view distance, raise sync interval, moderately reduce batch size |
| Slowdown after adding exact NBT recipes | Serialization, Base64 and GC stacks | Use identity/tag ingredients when full item-data constraints are unnecessary; keep NBT when required for correct matching |
| Startup or reload spikes | Registration, chunk recovery, addon recovery and pack generation separately | Lower the relevant FD budget; CE pack generation and addon recovery need their own analysis |
| Slowdown only when stations share a region | The busiest Folia region thread | Spread dense machinery and compare; locks and async tasks cannot grant ownership of Bukkit objects |

Reuse CE's registered external item sources and configure only sources you use; see [Experience and external item sources](first-config.md). Missing sources stay retryable for CE's delayed registration. Correct persistently unknown source names.

## Next

[Migration & upgrades →](migration.md)
