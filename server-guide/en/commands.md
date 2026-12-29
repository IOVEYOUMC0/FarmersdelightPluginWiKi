[简体中文](../zh-cn/commands.md)

# Commands, permissions and version diagnostics

These commands apply to the FarmersDelight `1.1.0-beta.2` development build. `/fd` is short for `/farmersdelight`. Use `/fd`, `/fd help` or `/fd ?` to see available commands grouped by purpose and filtered by permission. Hover for syntax, examples, aliases and permissions. Clicking a query opens its panel. Actions that change data or need arguments fill the input box for review. The console prints readable text and command paths.

## Permissions

Every FD command requires `farmersdelight.command`, granted to everyone by default. The table lists additional requirements. Everyone gets `farmersdelight.command.recipe` by default. Both `farmersdelight.admin` and `farmersdelight.command.recipe.discovery` default to operators. Keep the root permission when defining custom roles.

| Purpose | Command | Additional requirements |
| --- | --- | --- |
| Help and basic version | `/fd help`, `/fd version` or `/fd ver` | None |
| Full version and diagnostics | `/fd version [page]` | `farmersdelight.admin` |
| View recipes | `/fd recipe [type]`, alias `recipes` | `farmersdelight.command.recipe`, players only |
| Search and held item | `/fd recipe search [station] query`, `/fd recipe hand [station]` | Recipe permission, players only, `recipe-search.enabled` |
| Saved and recent recipes | `/fd recipe favorites [station]`, `/fd recipe recent [station]` | Recipe permission, players only, `recipe-favorites.enabled` |
| Clear saved recipes | `/fd recipe favorites clear <station> [confirm]` | Recipe permission, players only, `recipe-favorites.enabled`. Choose `pot` or `board` |
| Edit recipes | `/fd recipe edit <type> [id] [group]` | Recipe permission and `farmersdelight.admin`, players only, editor enabled |
| Recipe discovery | `/fd recipe discovery …` | Recipe permission plus either `farmersdelight.command.recipe.discovery` or `farmersdelight.admin` |
| Buffs | `/fd buff …`, alias `effect` | `farmersdelight.admin`, buff system enabled |
| Runtime stats and diagnostics | `/fd stats …` | `farmersdelight.admin` |
| Maintenance | `/fd reload [target]`, `/fd cleanup` | `farmersdelight.admin` |
| Test tools | `/fd debugtools …` | `farmersdelight.admin`, debug build only |

### Food, inspection and recipe shortcuts

These actions are for players in game. The new permissions default to everyone. **Direct access** in the table requires both `farmersdelight.command.recipe` and `farmersdelight.command.recipe.view`. All commands also require the root permission. Switching a module off hides its commands, help and tab completions.

| Action | Additional permission | Required switch and default |
| --- | --- | --- |
| `/fd info` | `farmersdelight.command.info` | Enable `food-information.enabled` or `station-inspection.enabled` |
| `/fd collection` | `farmersdelight.command.collection` | `food-collection.enabled` off |
| `/fd effects [effectId]` | `farmersdelight.command.effects` | `food-effects-browser.enabled` on |
| `/fd recipe effect <effectId>` | `farmersdelight.command.recipe` and `farmersdelight.command.effects` | `food-effects-browser.enabled` on |
| `/fd recipe view <type> <recipeId>` | Direct access | Independent of sharing |
| `/fd recipe share <type> <recipeId> [player]`, `/fd recipe share on`, `/fd recipe share off` | Direct access and `farmersdelight.command.recipe.share` | `recipe-sharing.enabled` on |
| `/fd recipe save <type> <recipeId>` | Direct access | `recipe-favorites.enabled` off, pot and board only |
| `/fd recipe plan <type> <recipeId> [amount]` | Direct access and `farmersdelight.command.recipe.plan` | `recipe-planner.enabled` off |
| `/fd track` and its subcommands | Direct access and `farmersdelight.command.track` | `recipe-tracking.enabled` off |
| Sneak and right-click a crop with the configured main-hand tool | `farmersdelight.use.crop_inspection`, no command permission required | `crop-inspection.enabled` off |

`/fd info` checks the main hand first. With an empty hand or with `food-information.enabled` off, aim at a supported crop or a station with `station-inspection.enabled` on. Stations also check interaction permissions and land protection. See [station and crop inspection](first-config.md#station-and-crop-inspection) for tool, range and visibility settings.

Run `/fd effects farmersdelight:comfort` to find foods that provide Comfort. Players can browse `/fd effects`. Administrators grant buffs using `/fd buff give`. The collection supports the following filters.

```text
/fd collection all
/fd collection eaten
/fd collection uneaten
/fd collection category <categoryId>
/fd collection addon <namespace>
/fd collection effect <effectId>
/fd collection search <name or item ID>
```

Omit the filter to resume browsing during the same login session. `eaten` and `uneaten` require `food-collection.track-consumption`. A short category ID uses the `farmersdelight:` namespace. The addon filter uses the item namespace. Search matches IDs, registered names and available Chinese and English display names. It accepts spaces and up to 96 characters and works independently of `recipe-search.enabled`.

Use `pot`, `board` or a full addon type ID and press Tab for available unlocked recipes. Omit the recipient to preview your card privately and copy the direct command. Specifying a visible online player sends the card to just that player. Use `share off` to mute incoming shares and `share on` to resume. Delivery and clicks recheck access and discovery. Sharing grants no unlocks. Running `save` again keeps a recipe in favorites.

```text
/fd track <type> <recipeId>
/fd track amount <count>
/fd track show
/fd track clear
```

Each player tracks one recipe. Both `/fd track` and `show` open the list. Use `clear` to remove the goal. Planning and tracking use the number of finished items, starting at one with a default maximum of 64. Tracking an expanded route also requires the planner and its permission. See [player controls](../../player-guide/en/food.md) and [placeholders and settings](first-config.md#ingredient-tracking-and-planning).

## Reporting a problem

1. Run `/fd version`. Players see the plugin version and channel. Admins also see the build number, short commit, API revision, Minecraft, server software, Java, installed CraftEngine version and minimum CraftEngine requirement (`26.8.2` for this build).
2. Hover over a plugin to see **Compatibility**. A **Missing API** warning appears directly in the list with the required minimum revision or one missing feature ID when safe to display. The console prints compatibility next to each plugin. Pages start at 1, for example `/fd ver 2`. The console lists all rows when no page is given.
3. In game, click **Copy report** and paste the plain text alongside the reproduction steps and expected outcome. Console admins can copy the version output directly. `local` indicates no assigned build number. `unknown` means a field was unavailable or unsuitable for copying. The clipboard summary uses a fixed set of build, environment and plugin fields. Review any separate log attachments for addresses, player information and credentials before sharing.

**Reading addon states**

- **Enabled addons** counts an active plugin once if it registered a description, content, recipe types, buffs, debug tools or statistics. VillagersDelight can register its description independently of harvest statistics.
- **Related plugin** means the plugin declares an FD dependency and FD found no registration.
- **Disabled** covers plugins the server can still identify. Check the startup logs for missing plugins.
- **Compatibility** checks the minimum FD revision and features declared by a registered addon. **OK** means all requirements are met. **Missing API** flags an unmet requirement. **Unknown** means no declaration is available. Related dependency-only plugins are kept in their own count and are not treated as incompatible. Server and resource pack compatibility require separate checks.
- Addons have independent version numbers. Compare the [addon API requirements](../../api-docs/en/farmersdelight-api.md) with the available features. An addon can work without a stats entry.

## First checks

Click **Diagnostics** in `/fd stats` or run `/fd stats doctor` (`fd stats doctor` in the console) to inspect default recipe counts, discovery storage, queued reads, unsaved players, async tasks and pending data pack restarts. A storage error remains visible even if discovery is off. Rejections are cumulative since startup.

Both `/fd version` and `/fd stats doctor` group enabled, registered addons by declaration status. The three counts for met requirements, missing API and unverified declarations add up to the enabled addon count. Disabled plugins and dependency-only plugins are counted separately.

FD checks up to 256 entries in the station recovery directory asynchronously. A plus sign denotes a lower bound and `?` means unavailable. Review delivery manually. The command never replays archives.

## Runtime stats

Use `/fd stats` for runtime status and performance. To show a player's servings collected or the server's total jam production on a scoreboard, see [Gameplay statistics and placeholders](statistics.md).

`/fd stats` shows active blocks, cooking pots in the current world, pending additions and removals, asynchronous work and profile state. The world-specific count is inapplicable in the console. The profile can be idle, recording or finished. Players see seven rows per page. The console prints all rows unless you specify a page.

| Command | Purpose |
| --- | --- |
| `/fd stats doctor` | Run read-only checks even during profiling. In game, return to the overview or refresh the report |
| `/fd stats details [page]` | Inspect dispatch, async work, measured features and pot hotspots |
| `/fd stats profile [ticks] [feature]` | Start a server-wide sample as a player or from the console. Defaults to `200 all`. One session can run at a time |
| `/fd stats addon [--page=N]` | List registered extension IDs. Players can click an entry to inspect it |
| `/fd stats addon <id> [page]` | Read global counters in console and the extension's status plus global counters in game. Try `/fd stats addon keg` when BAC has registered its keg extension |

Feature timings can overlap, so adding them together cannot give server MSPT. See [Performance diagnosis and tuning](performance.md).

## Recipes and discovery

`/fd recipe` opens the recipe viewer. Specify `cooking_pot`, `cutting_board`, `special`, `book` or an addon recipe type. Use a full namespaced ID if short names collide. `pot` and `cookingpot` open the cooking pot, `board` and `cuttingboard` open the cutting board, and `special_recipes` opens special recipes. `addon`, `addons` and `recipebook` also open the addon book.

Search and favorites are [separate modules](first-config.md#recipe-search-and-favorites), both **off by default**. Commands for a disabled module are unavailable and do not appear in tab completion.

### Search and held items

With `recipe-search.enabled` on, search defaults to `pot` and accepts `board` or a fully qualified addon type. Addon hand searches compare displayed inputs and may miss alternatives.

Use `/fd recipe search pot carrot` to find dishes such as vegetable soup by ingredient. Pot and board searches check recipe IDs, result names, ingredients, alternatives and tag IDs. Only the first four preview names per tag are searched. For a specific substitute, hold it and run `/fd recipe hand pot` or `/fd recipe hand board`.

### Favorites and recent recipes

With `recipe-favorites.enabled` on, run `/fd recipe favorites` or `/fd recipe recent` for the cooking pot. Add `board` for the cutting board. Each station keeps up to 64 favorites and 12 recent recipes per player. Hidden recipes still count towards the limit. Right-click a visible favorite to remove it individually.

To clear **all** your favorites for one station, including hidden entries, run `/fd recipe favorites clear pot` or `/fd recipe favorites clear board`. Check the station and count, then click **Confirm** within 30 seconds or repeat the command with `confirm` at the end. If the list changes, the server reloads the FD config or the prompt expires, start again. The command leaves recent recipes, your other station and other players' lists unchanged.

### Recipe discovery

```text
/fd recipe discovery status [player] [--page=N]
/fd recipe discovery list [type] [player] [--page=N]
/fd recipe discovery unlock <type> <recipeId|all> [player]
/fd recipe discovery lock <type> <recipeId|all> [player]
/fd recipe discovery unlock all [player]
/fd recipe discovery lock all [player]
```

`status` summarises progress by type. Players can click a row for the unlocked list. `list` defaults to cooking pot recipes. Target an online player, a cached player name or a UUID. Players default to themselves. The console requires a target. `unlock` and `lock` report changed and skipped recipes. While discovery is disabled, these commands still save progress. It takes effect when discovery is enabled again.

## Buffs

```text
/fd buff list [page]
/fd buff give <player> <buffId> [seconds] [level]
/fd buff clear <player> [buffId]
```

For example, `/fd buff give @s farmersdelight:comfort 100 1` grants you Comfort I for 1:40. Defaults are 30 seconds and level I. Effects accept a full ID or a unique short name. Use the full ID when a short name conflicts. Tab completion lists full namespaced IDs only, while a unique short name can still be typed manually. `add` and `grant` alias `give`. `remove` aliases `clear`. Omitting the ID when clearing removes every active FD-registered buff from the target.

Use an online name, `@a` for all online players, or `@s` and `@p` for the issuing player. Hover for a full ID and click a list entry to prepare a grant. Batch replies count successful, failed and skipped players separately. Clear operations also report the number of effects removed.

## Message colours and language upgrades

Change `general.prefix` and `command.*` in `plugins/FarmersDelight/lang/en_us.yml` or `zh_cn.yml` and apply with `/fd reload lang`. Keep placeholders such as `{prefix}` and `{player}`. MiniMessage colours belong in the template. FD inserts command arguments as literal text. On upgrade, FD backs up changed language files, fills missing keys and refreshes recognised old defaults. Edited translations are preserved. Compare customised messages against the bundled files if new details are missing.

## Reload and cleanup

`/fd reload` defaults to `config`. Other targets are `gui`, `lang`, `recipes`, `advancements`, `loot`, `enchant`, `damage`, `tags` and `all`. Both `recipes` and `all` wait for recipe publication. Hover over the reply for timings or read them directly in the console. Respect busy and cooldown messages. See [Troubleshooting](troubleshooting.md) when updating CE assets or replacing a plugin JAR.

`/fd cleanup` removes orphaned proxy displays and calls addon cleanup handlers. Check that you need the cleanup before sending the command. The result separates FD and addon counts.

VillagersDelight provides `/vd` (short for `/villagersdelight`) and `/vd help`. `/vd reload` requires `villagersdelight.reload`. `/vd inv [villagerUUID]` requires `villagersdelight.inventory` and a player. Both permissions default to operators. Omit the UUID to select the villager in your line of sight.
