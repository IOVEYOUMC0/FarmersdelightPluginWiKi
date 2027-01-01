---
icon: download
---

[简体中文](../zh-cn/install.md)

# Installation

Five steps take you from a downloaded jar to a working cooking pot in your hand.

## 1. Place the jars

Drop both plugins into your server's `plugins/` folder:

```
plugins/
  CraftEngine-<version>.jar
  farmersdelight-<version>.jar
```

You do not set load order — CraftEngine is a hard dependency, so the server always enables it first (see
[Requirements](requirements.md)).

## 2. First server start

Start the server. On this first boot FarmersDelight does two things worth knowing about:

- **Installs CraftEngine content** under `plugins/CraftEngine/resources/farmersdelight/`. On later starts FD checks the base pack for missing resources. Setting `craftengine-resources.auto-completion` to `false` also skips the first extraction.
- **Creates FD configuration files**. Start with `plugins/FarmersDelight/config.yml` and keep the defaults for your first test. See `gui.yml` for menus, `buff-config.yml` for buffs, `statistics.yml` for gameplay counters and `recipes/` for recipes. See [First setup](first-config.md) for the full file list and reload commands or [Migration and upgrades](migration.md) for an existing server.

The console prints a compact startup summary — roughly two lines reporting the scheduler, cutting-board mode,
hopper setting, advancement state, and a *Content ready* line counting the cooking-pot and cutting-board
recipes, addon-registered mob drop rules, pet foods and advancements that loaded. Seeing that *Content ready* line is your
first confirmation the content parsed.

### Optional canvas signs

FD sets the default **only when it first installs the [canvas signs](../../player-guide/en/storage.md#canvas-signs) subpack**. It leaves existing settings and disabled base packs alone. With the base pack enabled and the key absent, FD writes `true` when CE supports both regular and hanging signs and has enough block states. Otherwise it writes `false`.

You manage the installed subpack. Changing CE versions or capacity leaves the switch unchanged. FD will not restore a deleted key, missing files or a removed subpack directory.

The base pack and signs need at least 2,553 states (649 + 1,904). CE 26.12.2 and 26.12.3 default to 2,000. Before enabling signs, check `block.serverside-blocks` in `plugins/CraftEngine/config.yml` and allow room for other packs and cached state IDs.

Stop the server and edit `canvas_signs` under `subpacks` in `plugins/CraftEngine/resources/farmersdelight/pack.yml`. This example enables signs. Use `false` to disable them. Keep other subpack settings intact. Restart the server, then rebuild and distribute the resource pack.

```yaml
subpacks:
  canvas_signs: true
```

## 3. Build and host the resource pack

CraftEngine — not FarmersDelight — owns the resource pack. FarmersDelight only supplies the resource files
that CraftEngine bundles into the pack. Follow CraftEngine's own documentation to generate and serve the pack;
there is nothing FarmersDelight-specific about it.

See the [Resource pack](resource-pack.md) page for the short version and the two failure modes you are likely
to hit.

## 4. `/ce reload all`

After the resources are on disk and the pack is being served, run:

```
/ce reload all
```

`/ce reload all` reloads CraftEngine's configuration **and** regenerates the resource pack in one step — that
pack rebuild is what makes the newly extracted FarmersDelight models and textures reach clients. Plain
`/ce reload` only re-reads configuration (blocks, items, recipes) and does **not** rebuild the pack;
`/ce reload pack` rebuilds only the pack. Run `/ce reload all` any time you add or edit files under
`plugins/CraftEngine/resources/farmersdelight/`.

### FarmersDelight sections inside a CraftEngine pack

Besides CraftEngine's own sections, FarmersDelight registers five sections of its own. Any CraftEngine pack —
not just `plugins/CraftEngine/resources/farmersdelight/`, but also packs you or a third party drop into
`resources/` — can declare them in any YAML under `configuration/`, and CraftEngine hands the content to
FarmersDelight:

| Root key | Purpose |
| --- | --- |
| `cooking_recipes` | Cooking-pot recipes |
| `cutting_recipes` | Cutting-board recipes |
| `special_recipes` | Special-recipe cards in the recipe view |
| `farmersdelight_advancements` | Addon advancement trees |
| `advanced_tags` | Advanced tag groups a recipe ingredient can name |

```yaml
# Example: plugins/CraftEngine/resources/corndelight/configuration/farmersdelight/cooking_pot_recipes.yml
cooking_recipes:
  corndelight_boiled_corn:
    ingredients:
      - '#c:crops/corn'
    result: corndelight:boiled_corn
    experience: 0.15
    cook-time: 100
    category: meals
```

- Entry fields are written exactly like in `plugins/FarmersDelight/recipes/*.yml`; only the root key differs
  (table above).
- Pack content loads after the plugin's own recipes: on an id clash the plugin's entry wins and a skip line is
  logged. A pack loaded earlier likewise wins over a pack loaded later.
- File names are free — only root keys matter, and one root key may be split across several files.
- An advancement tree's namespace is the pack's `namespace` from its `pack.yml`. To publish trees for several
  namespaces from one pack, use CraftEngine's `farmersdelight_advancements#<namespace>:` form. CraftEngine
  already claims the `advancements` and `advancement` root keys (its parser is an empty stub), so advancement
  trees have to use `farmersdelight_advancements`.
- CraftEngine reads these sections while it loads packs, so run `/ce reload all` (or restart) after editing.
  `/fd reload recipes` only re-reads `plugins/FarmersDelight/recipes/*.yml`, not the packs.
- The old layouts are no longer read: an `advancements.yml` at the pack root, and `<pack>/farmersdelight/*.yml`.
  Move them under `<pack>/configuration/` and switch to the root keys above.
- The four bundled addons already use these sections: the `cooking_recipes` / `cutting_recipes` /
  `special_recipes` sections under `plugins/CraftEngine/resources/<addon>/configuration/farmersdelight/`
  (CrabbersDelight, BrewinAndChewin, BarbequesDelight, EndsDelight). Their former
  `plugins/<addon>/recipes/{cooking_pot_recipes,cutting_board_recipes,special_recipes}.yml` files are no longer
  read — see the [migration notes](migration.md).

### Advanced tag groups (`advanced_tags`)

A recipe ingredient may name a group of items instead of one item. `advanced_tags` is claimed in a
registration of its own, so a pack or plugin that already owns that id costs you tag groups and nothing else:
the recipe sections above keep loading and the conflict is logged. In a pack file the root key is
`advanced_tags`, and a group is a list of item ids, or a single item id:

```yaml
advanced_tags:
  meats:
    - minecraft:beef
    - minecraft:porkchop
  raw_proteins:
    - advtag:meats
    - minecraft:chicken
```

A member is an item id, or `advtag:<group>` to pull in another group's members; groups are flattened once
while the packs are read. Name a group in an ingredient exactly where an item id would go:

```yaml
cooking_recipes:
  myaddon:meat_stew:
    ingredients:
      - advtag:raw_proteins
    result: myaddon:meat_stew
```

- Only ingredients read `advtag:` — a `tool:` / `tools:` entry is not a group reference.
- A group that cannot be resolved — a cycle, a reference to a group nobody declared, or nesting deeper than
  128 — is dropped whole and listed in one console warning; a group that referenced a dropped group is
  dropped with it.
- A value that is neither a list nor a single item id is reported and skipped. When two packs declare the
  same group id, the first declaration wins.
- A single-member group is equivalent to writing that member. An ingredient naming an unknown, dropped or
  empty group fails that recipe to load, and the failure is listed in the recipe-issue report in the console
  rather than becoming an ingredient that silently matches nothing.
- Packs that declare no groups behave exactly as before.

## 5. Verify blocks and items exist

Give yourself a station item using CraftEngine's give command:

```
/ce item give <your-name> farmersdelight:cooking_pot
```

If you receive a cooking pot with the correct texture and name, item resolution and the resource pack are both
working. Place it on top of a heat source (a lit campfire, a lit `farmersdelight:stove`, magma, or lava —
the list is `heat-sources` in `config.yml`) and right-click to open its GUI.

A few more ids worth spot-checking:

```
/ce item give <your-name> farmersdelight:cutting_board
/ce item give <your-name> farmersdelight:skillet
/ce item give <your-name> farmersdelight:stove
```

If the item is delivered but shows a **purple-and-black missing texture**, the plugin loaded correctly but the
resource pack did not reach your client — that is a pack problem, not a FarmersDelight problem. Go to
[Resource pack](resource-pack.md).

If the command reports an unknown item, the CraftEngine content did not parse — check the console for a
CraftEngine behavior error (see [Verifying behaviours loaded](verifying.md)) and run `/ce reload`.

## Next

[Resource pack →](resource-pack.md)
