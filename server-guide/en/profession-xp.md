# Profession and skill XP

[简体中文](../zh-cn/profession-xp.md)

**Use FD station rewards for pickup and CE item events for eating.** If a cook takes a meal from the output slot and gives it to a friend, the cook gets the pickup skill XP and the friend gets the consumption skill XP when both are configured. Vanilla orbs spawn near the station and anyone nearby can collect them.

| Action | Where to configure it | Key fields | Apply with |
| --- | --- | --- | --- |
| Breaking a mature crop or eating a specific food | `events` on a CE block or item | `type: leveler_exp`, `plugin`, `leveler`, `count` | `/ce reload all` |
| Taking a meal from the pot output slot or claiming an addon station reward through FD | `experience-reward` in `plugins/FarmersDelight/config.yml` | `mode` and the `plugin` and `target` fields in `levelers` | `/fd reload config` |

Install your skill plugin, restart the server and confirm that CraftEngine has hooked it. Replace `Cook` and `cooking` with real job or profession IDs on your server. Preserve case and separators. On Folia, also check the target plugin's version support.

## CE skill XP function

CraftEngine provides `leveler_exp`. Place each snippet inside **one existing definition** under `plugins/CraftEngine/resources/<pack>/configuration/`. Indent `events` at the same level as the definition's `settings`. If the trigger already exists, append the function to its `functions` list. Keep the existing actions and templates.

### Award farming XP for breaking a mature onion

In `crops.yml`, find `farmersdelight:onions` under `blocks`. Onions mature at `age: 3`. This requests 5 farming XP from AuraSkills when a player breaks one at that age.

```yaml
events:
  - on: block_break
    functions:
      - type: leveler_exp
        plugin: auraskills
        leveler: farming
        count: 5
        conditions:
          - type: match_block_property
            properties:
              age: 3
```

Break one seedling and one mature onion with an ordinary tool. Only the mature onion should trigger this reward. Use the actual maturity property of each crop. Right-click harvesting and villager farming may bypass the player block break event.

### Award Jobs XP for eating a specific food

In `items.yml`, find `farmersdelight:fried_egg` under `items`. Add this event at the same indentation as `data`. Have a test player join the `Cook` job, eat one fried egg while hungry and check for a gain of 2 XP in Jobs Reborn. For other foods, check inherited `consume` events. Editing a shared template can reward every food that uses it.

```yaml
events:
  - on: consume
    functions:
      - type: leveler_exp
        plugin: jobs
        leveler: Cook
        count: 2
```

To switch jobs, change `plugin`, `leveler` and `count`. For 3 XP in the MMOCore cooking profession, use `plugin: mmocore`, `leveler: cooking` and `count: 3`. CE uses the event player when the player selector is omitted. The CE function reserves `target` for selecting players. These snippets require an event with a player.

**Check event timing.** CE runs functions during event processing. A later cancellation cannot automatically undo XP already paid. Calling a CE function with a missing provider can raise an error. Remove its functions and reload CE before disabling the provider. FD's `mode: none` controls station rewards only.

## FD station rewards

Edit the existing top-level `experience-reward` section in FD's `config.yml`. Choose one example and replace the original `levelers: []` entry. Keep a single `levelers` key. The `experience` field in a cooking pot recipe takes a number. Run `/fd reload recipes` separately after editing FD recipe files.

### MMOCore profession XP only

```yaml
experience-reward:
  mode: levelers
  levelers:
    - plugin: mmocore
      target: cooking
      multiplier: 2.5
```

Define `cooking` as a profession in MMOCore. This adds XP to that profession. The default beef stew recipe has `experience: 1.0`. Complete two batches before the first successful pickup. FD uses a base of 2 and requests 5 profession XP with no vanilla orbs.

### Vanilla orbs and a fixed Jobs reward

```yaml
experience-reward:
  mode: both
  auraskills:
    skill: farming
    chance: 0
  levelers:
    - plugin: jobs
      target: Cook
      amount: 4
      chance: 1
```

Each settlement with a positive base spawns orbs based on that amount and requests a fixed 4 Jobs XP. Setting `chance: 0` disables the default AuraSkills farming reward. Check each existing legacy entry if you have several.

### Vanilla orbs and a chance of AuraSkills XP

```yaml
experience-reward:
  mode: both
  levelers:
    - plugin: auraskills
      target: farming
      amount: 5
      chance: 0.25
```

Each settlement with a positive base has a 25% chance to request 5 extra farming XP. The chance applies to this entry alone. Test with `chance: 1` first, then restore `0.25`.

## Modes and settlement rules

| `mode` | FD rewards |
| --- | --- |
| `vanilla` (default) | Vanilla XP orbs, with fractional XP rounded up by chance |
| `levelers` | Only the entries in `levelers` |
| `auraskills` | Only the legacy `auraskills` section. Regular rewards use CE and `raw: true` uses AuraSkills' raw XP API |
| `both` | Orbs plus configured skill rewards. A valid `plugin: auraskills` list entry suppresses the entire legacy AuraSkills section |
| `none` | No FD station rewards. The read-only event still fires |

- **Amounts and chance.** Skill rewards require a finite positive base. `multiplier` scales the accumulated base. It must be finite and nonnegative and defaults to 1. A fixed positive `amount` takes precedence. `chance` defaults to 1. Set it to 0 to disable the entry. Values above 1 are percentages. Use `0.25` or `25` for 25% and `1` for 100%. Each entry rolls separately per settlement. Duplicate entries pay separately. The target plugin determines the final credit.
- **Pickup and automation.** The first successful player take from the pot output slot settles all unclaimed batches, even if the player takes only one serving. Further takes pay nothing until a new batch finishes. Hand serving a pending meal, bowl transfers and hoppers do not claim XP. The pot saves its ledger. Older saves without it cannot reconstruct batches from the remaining meals. Removal releases unclaimed vanilla XP only in modes with orbs.
- **Stations.** Addons using the [FD reward API](../../api-docs/en/events.md#professioncookingexperienceevent), including kegs, share these settings. Stove, skillet and cutting board XP events only notify listeners. The board reports zero base XP. Addons should call the API once after successful delivery and avoid paying the same reward again in an event listener.
- **Providers and troubleshooting.** CE 26.9.2 includes `auraskills`, `aureliumskills`, `ecojobs`, `ecoskills`, `jobs`, `mmocore`, `mcmmo` and `minecraft`. Check which providers CE registered on your server. FD skips missing providers without substituting orbs. The `minecraft` provider grants integer XP directly and stacks with vanilla orbs in `both` mode.
