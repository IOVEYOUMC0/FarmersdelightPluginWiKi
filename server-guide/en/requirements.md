---
icon: list-check
---

[简体中文](../zh-cn/requirements.md)

# Requirements & load order

## Server software

FarmersDelight runs on **Paper** and on **Folia**. The plugin declares `folia-supported: true` and uses Folia-aware scheduling helpers. Validate large loads and cross-region interactions on your actual server version.

| Requirement | Value |
| --- | --- |
| Server | Paper or Folia (or a Paper fork: Purpur, Pufferfish, Leaf) |
| Minecraft | **1.21.5 or newer** (the 1.21.x line) |
| `api-version` | `1.21.5` |
| Java | **21 or newer** — the plugin's own floor; a Minecraft 26.x server requires **Java 25** |

The build compiles against the Paper **1.21.5** API, and the plugin's declared `api-version` is `1.21.5`, so
1.21.5 is the minimum. Check the server, Java and CraftEngine versions together before upgrading.

Java 21 is a hard requirement for the plugin — the jar is compiled to the Java 21 bytecode level and will not
load on an older JRE. Use the same Java 21+ runtime CraftEngine and modern Paper already need. Keep in mind
that a Minecraft 26.x server requires **Java 25** under Paper and rejects Java 21, so run Java 25 there.

## CraftEngine is a hard dependency

FarmersDelight is a **CraftEngine port**. Every block, item, recipe and model it ships is defined as
CraftEngine content. CraftEngine is listed under `dependencies.server` in the plugin's `paper-plugin.yml`,
with `required: true`, `load: BEFORE` and `join-classpath: true` (FarmersDelight resolves CraftEngine's classes
itself), which means:

- CraftEngine **must** be installed, or FarmersDelight will not enable at all;
- the server loads CraftEngine **before** FarmersDelight automatically — you do not configure load order
  yourself;
- FarmersDelight registers its block and item behaviours during its own load phase, which runs after
  CraftEngine has loaded and before CraftEngine parses its packs in its enable phase, so the content resolves
  without a manual reload.

Install CraftEngine **26.8.2 or newer** and choose a build compatible with your server. FarmersDelight compiles against the official Maven **CraftEngine 26.9.1** API.

- The development build passed symbol checks for **26.8.2, 26.9, 26.9.1, 26.10, 26.11 and 26.12**. Isolated Paper 26.4 and 26.4.1 servers started with CE 26.12. Test your addons, data packs and cross-region interactions before upgrading.
- Loading the official addons and template together can exhaust CE's default 2,000 server-side block states. The test used `block.serverside-blocks: 8000` and excluded the `default_assets` example pack. Check your own usage and the upper limit reported by CE when using FAWE. Restart the server after changing the capacity.
- If CE reports a full sugar cane appearance group or an egg carton model conflict with the example palm slab, check the example pack and client appearance assignments. Increasing server-side capacity cannot resolve those conflicts. Back up existing worlds and mapping caches.

## Storage and runtime checks

With CE 26.12, Paper 1.21.5 #114, Paper 26.4.1 #81 and Folia 26.2 #7 passed recipe discovery database creation, write, full shutdown and restart checks. On Paper 26.4.1, CE logged an upstream Brigadier registration warning. FD commands and storage remained available.

The runnable jar does not bundle SQLite JDBC. Paper, Folia and their supported forks provide the driver used by
recipe discovery and gameplay statistics. Preserve the server runtime when validating first database creation,
full shutdown and restart. Unit tests provide a separate test driver and cannot prove that deployment path alone.

On the isolated Folia server, a Java 26.2 client using Simplified Chinese loaded the generated pack, found beef stew by searching for `胡萝卜`, opened its recipe, returned to the results and previewed the favorites clear prompt. Bedrock login and cross-region play under load still need testing.

## Optional integrations (soft dependencies)

These are **not required**. FarmersDelight detects them at runtime and lights up the matching feature only when
the plugin is present. Everything works without any of them.

- **PlaceholderAPI** — exposes the `%farmersdelight_buff_...%` placeholders plus `%farmersdelight_api_version%`,
  `%farmersdelight_discovery_enabled%` and the `%farmersdelight_discovered_*%` recipe-discovery counters (listed
  in [FarmersDelightApi](../../api-docs/en/farmersdelight-api.md)).
- **CE XP / item integrations** — reuse registered providers for AuraSkills, MMOCore, Jobs and external items such as ItemsAdder, Nexo and MMOItems. See [First config tweaks](first-config.md). Raw AuraSkills rewards retain their dedicated API path.
- **UltimateAdvancementAPI** — drives the advancement tab UI.
- **Land / claim plugins** — WorldGuard, GriefPrevention, Lands, Towny, Residence, and a long list of others
  are recognised through CraftEngine's AntiGriefLib protection layer (WorldGuard additionally honours this
  plugin's per-feature flags), so station use and harvesting respect claims. No setup is needed beyond
  installing the claim plugin.

UltimateAdvancementAPI remains optional. Without it, the core plugin and cooking features still load, while the
advancement tab integration stays unavailable.

For advancement tabs on **Minecraft 26.4 or 26.4.1**, install a separate UAAPI build that explicitly supports
your server version. The project fork's current development build reports `2.8.3` in the plugin descriptor,
API and Maven metadata. Its author list includes `HuiDu_OwO`. Older builds marked `2.8.1` vary in server support.
Check the build notes and JAR checksum. Stop the server before replacing the JAR and confirm that UAAPI
enables after a full restart.

Previous tests used FD `1.1.0-beta.1` with a build of the project fork that supported 26.4 on isolated
Paper 26.4, Paper 26.4.1, Purpur 26.3 and Folia 26.2 servers. Those results apply only to the tested builds.
The upstream build has yet to be tested with FD. See [First configuration](first-config.md) for layout and language fallbacks.

None of these change the install steps. If you have none of them, skip straight to
[Installation](install.md).

## Do not hot-reload the plugin

FarmersDelight, CraftEngine and any addon keep live references into their own class loaders (block behaviors,
per-chunk state, scheduled tasks). A `/reload` or a PlugMan-style unload tears those down mid-flight and leads
to errors. To apply changes, **stop and start the server** (`/stop`), or use the targeted
`/fd reload` / `/ce reload` commands described in [First config tweaks](first-config.md). The plugin
actively refuses hot management of itself to protect your world data.

## Next

[Installation →](install.md)

Spigot and CraftBukkit are **not** supported and never were: CraftEngine, which this plugin
hard-depends on, is itself a Paper-only plugin, and FarmersDelight uses Paper-exclusive APIs
(the data-component API, Adventure, the per-entity scheduler, Paper events). Since this
release the manifest is `paper-plugin.yml`, which makes that requirement explicit at load time
instead of failing later with a missing class.
