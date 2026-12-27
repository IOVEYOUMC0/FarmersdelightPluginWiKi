[简体中文](../zh-cn/commands.md)

# Commands, permissions and version diagnostics

These commands apply to the FarmersDelight `1.1.0-beta.1` development build. `/fd` is short for `/farmersdelight`. Use `/fd`, `/fd help` or `/fd ?` to see available commands grouped by purpose and filtered by permission. Hover for syntax, examples, aliases and permissions. Clicking a query opens its panel. Actions that change data or need arguments fill the input box for review. The console prints readable text and command paths.

## Permissions

Every FD command requires `farmersdelight.command`, granted to everyone by default. The table lists additional requirements. Everyone gets `farmersdelight.command.recipe` by default. Both `farmersdelight.admin` and `farmersdelight.command.recipe.discovery` default to operators. Keep the root permission when defining custom roles.

| Purpose | Command | Additional requirements |
| --- | --- | --- |
| Help and basic version | `/fd help`, `/fd version` or `/fd ver` | None |
| Full version and diagnostics | `/fd version [page]` | `farmersdelight.admin` |
| View recipes | `/fd recipe [type]`, alias `recipes` | `farmersdelight.command.recipe`, players only |
| Search and held item | `/fd recipe search [station] query`, `/fd recipe hand [station]` | Recipe permission, players only |
| Saved and recent recipes | `/fd recipe favorites [station]`, `/fd recipe recent [station]` | Recipe permission, players only |
| Edit recipes | `/fd recipe edit <type> [id] [group]` | Recipe permission and `farmersdelight.admin`, players only, editor enabled |
| Recipe discovery | `/fd recipe discovery …` | Recipe permission plus either `farmersdelight.command.recipe.discovery` or `farmersdelight.admin` |
| Buffs | `/fd buff …`, alias `effect` | `farmersdelight.admin`, buff system enabled |
| Runtime stats and diagnostics | `/fd stats …` | `farmersdelight.admin` |
| Maintenance | `/fd reload [target]`, `/fd cleanup` | `farmersdelight.admin` |
| Test tools | `/fd debugtools …` | `farmersdelight.admin`, debug build only |

## Reporting a problem

1. Run `/fd version`. Players see the plugin version and channel. Admins also see the build number, short commit, API revision, Minecraft, server software, Java, installed CraftEngine version and minimum CraftEngine requirement (`26.8.2` for this build).
2. Hover over a plugin to see **Compatibility**. Missing APIs appear directly in the list. The console prints compatibility next to each plugin. Pages start at 1, for example `/fd ver 2`. The console lists all rows when no page is given.
3. In game, click **Copy report** and paste the plain text alongside the reproduction steps and expected outcome. Console admins can copy the version output directly. `local` indicates no assigned build number. `unknown` means a field was unavailable or unsuitable for copying. The clipboard summary uses a fixed set of build, environment and plugin fields. Review any separate log attachments for addresses, player information and credentials before sharing.

**Reading addon states**

- **Enabled addons** counts an active plugin once if it registered a description, content, recipe types, buffs, debug tools or statistics. VillagersDelight can register its description independently of harvest statistics.
- **Related plugin** means the plugin declares an FD dependency and FD found no registration.
- **Disabled** covers plugins the server can still identify. Check the startup logs for missing plugins.
- **Compatibility** checks the minimum FD revision and features declared by the addon. **OK** means all requirements are met. **Missing API** flags an unmet requirement. **Unknown** means no declaration is available. Server and resource pack compatibility require separate checks.
- Addons have independent version numbers. Compare the [addon API requirements](../../api-docs/en/farmersdelight-api.md) with the available features. An addon can work without a stats entry.

## First checks

Click **Diagnostics** in `/fd stats` or run `/fd stats doctor` (`fd stats doctor` in the console) to inspect default recipe counts, discovery storage, queued reads, unsaved players, async tasks and pending data pack restarts. Addon counts reflect enabled plugins with matching API declarations. Rejections are cumulative since startup. FD station archives are checked asynchronously for up to 256 directory entries. A plus sign denotes a lower bound and `?` means unavailable. Review delivery manually. The command never replays archives.

Search defaults to `pot` and accepts `board` or a fully qualified addon type. Addon hand searches compare displayed inputs and may miss alternatives. Favorites and recent lists support pot and board.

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
