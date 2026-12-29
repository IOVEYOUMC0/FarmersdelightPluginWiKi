
[简体中文](../zh-cn/cooking-pot.md)
# The Cooking Pot

The **Cooking Pot** is the heart of Farmer's Delight. It simmers ingredients over a
heat source and turns them into hearty meals, stews and soups that restore far more
hunger than raw food — and many of them grant a helpful effect while you digest.

## Crafting a Cooking Pot

Shaped recipe (crafting table):

```
[ brick ] [ wooden shovel ] [ brick ]
[ iron  ] [ water bucket  ] [ iron  ]
[ iron  ] [ iron ingot    ] [ iron  ]
```

- `B` = `minecraft:brick` (the item, not the block)
- `S` = `minecraft:wooden_shovel`
- `W` = `minecraft:water_bucket`
- `I` = `minecraft:iron_ingot`

Result: `farmersdelight:cooking_pot` ×1. You get your **empty bucket back** — the
water bucket leaves a `minecraft:bucket` in the crafting grid when the pot is made.

## Placing and heating it

1. Place the pot on top of a **heat source**. The pot cooks only while a heat source
   sits directly beneath it.
2. Right-click the pot to open its cooking interface.

**What counts as a heat source** (the block directly below the pot):

- A lit **Stove** (`farmersdelight:stove` with its fire lit)
- A lit **Campfire** or **Soul Campfire** (must be lit)
- `minecraft:magma_block`
- `minecraft:lava` or a **Lava Cauldron**
- `minecraft:fire` / `minecraft:soul_fire`
- Any block a server admin has added to the `farmersdelight:heat_sources` tag or the
  heat-source list in `config.yml`

By default a **hopper** only conducts heat. If a hopper sits directly under the pot, the
heat source one block further down (below the hopper) still heats the pot. This lets
you extract finished meals below while heating from further down. Feed ingredients from above and containers such as bowls from the sides.

## The cooking interface

When you open the pot you get a grid of slots:

- **Ingredient slots (6)** — drop the items a recipe calls for here.
- **Meal slot** — the finished meal appears here once cooking completes.
- **Container slot** — place a stack of the container a recipe needs (usually a
  `minecraft:bowl`) here.
- **Output slot** — when a meal needs a container, the served meal is pushed here so
  you can pull it out with its bowl.

### How cooking works

1. Put a valid combination of ingredients into the ingredient slots.
2. Keep a heat source lit below the pot.
3. After the recipe's cook time the ingredients are consumed and the meal appears in
   the meal slot.

Some meals are served **in a container**. For example, most stews and soups are
served in a bowl. If the meal needs a bowl:

- Put bowls in the container slot, and the finished meal will be handed out with a
  bowl into the output slot, **or**
- Simply right-click the pot while **holding a bowl** — one bowl is consumed and the
  meal drops straight into your inventory.

Meals that don't need a container (for example a block of cooked food) can be taken
directly out of the meal slot.

If the server also installs **Kaleidoscope Cookery**, holding a recipe item that recorded a dish and
right-clicking the pot moves the recorded ingredients from your inventory into it; the recipe item itself is
never consumed. Nothing moves when an ingredient is missing or the pot already holds ingredients that recipe
did not record.

Default cook time is 200 ticks (10 seconds); individual recipes set their own time.

## Find, save and fill recipes

Use `/fd recipe` to browse and left-click a recipe to see its details. Servers can enable [search and favorites](../../server-guide/en/first-config.md#recipe-search-and-favorites) separately. Both are off by default. Ingredient filters and filling work either way.

### Optional recipe tools

- **Search** lets you right-click the filter and type a query in chat. Type `cancel` to return unchanged.
- Hold beef and run `/fd recipe hand pot` to find its uses. Use `board` for cutting board recipes. Try `/fd recipe search pot beef_stew` or search by result name, ingredient name or tag. Tag name searches include the first four preview items. Use a held item to check all of its uses.
- **Favorites** lets you right-click a recipe to save or remove it. Open `/fd recipe favorites [pot|board]` or `/fd recipe recent [pot|board]`. Each station retains up to 64 favorites and 12 recently viewed recipes. Locked entries stay hidden in these lists. If all saved entries are hidden after a recipe set changed, use `/fd recipe favorites clear pot` or `/fd recipe favorites clear board` and confirm within 30 seconds. If the list changes, request confirmation again. The command only clears that station's favorites and leaves recent entries alone.
- Shift + right-click the filter to leave the search, favorites or recent view. Your lists stay intact.

### Ingredient filters and filling

- Left-click the filter to show recipes with enough ingredients. Shift + left-click in a pot list to toggle recipes one unit short. Filters check supplies. Opening the list from a pot also checks first-batch slots and space for returns. The pot checks which dish will cook when you click fill. Check heat and serving containers separately.
- Open a recipe from the pot. Left- or right-click the down arrow for one batch. **Shift + left-click** adds as many whole batches as possible. If you cannot make one batch, these clicks show what is missing and move nothing.
- **Shift + right-click** adds the ingredients you have for one batch, even when some are missing. Hover to check what you still need. An incomplete batch leaves your bowls alone. If you have nothing to add, the pot stays as it is.
- If the ingredients would cook another dish, nothing moves. Bulk filling also checks later servings and may stop at a smaller safe batch count. For example, you can add a lone brown mushroom for mushroom rice. If adding both a red and a brown mushroom would make mushroom stew, the pot cancels the transfer.
- Before filling, the pot returns entire stacks of unrelated ingredients to your inventory. Matching ingredients stay in the pot. Serving containers and cooked food stay out of the refund. Make room for all returns first or the entire transfer is canceled. Nothing drops on the ground. Chat reports missing serving containers once the ingredients are complete.

## Getting the meal out

- **Container meals (stews/soups):** right-click with a bowl in hand, or keep bowls in
  the container slot and collect from the output slot.
- **Other meals:** take them straight from the meal slot.

Leftover containers from some recipes (like a bowl or a bottle) are returned to you
rather than destroyed.

A successful player take from the **output slot** settles all accumulated recipe batches, rather than prorating XP by the servings taken. Later takes cannot claim those batches again. Hand serving from the pending meal, moving meals into bowls, and hopper extraction do not claim XP. The ledger is saved with the pot. Breaking the pot releases unclaimed orbs when the server's vanilla reward channel is enabled; it does not grant skill XP. The server owner chooses the [reward channels](../../server-guide/en/first-config.md).

## Comparator output

A cooking pot emits a **redstone comparator signal**. The strength scales with how
full the pot is across all its slots — an empty pot reads 0, and any content lifts the
signal, rising as the pot fills. This lets you automate a pot with hoppers and
comparators.

## Tips

- Keep the heat source lit — the pot pauses if the fire goes out.
- Hoppers above feed ingredients, hoppers at the sides feed containers, and a hopper below pulls finished output for a simple auto-kitchen.
- Use `/fd recipe` and the craftable filter to plan meals from what you already have.
- Meals restore much more hunger and saturation than raw ingredients, and many give a
  short buff — cooking is almost always worth the effort over eating raw.

## Cook again

Use the recipe screen at a pot to fill a complete batch. **Cook again** then appears in the pot and in recipe details opened from a pot in the same recipe group. Check the dish name on the button, especially when viewing a different recipe. Left-click to complete one batch or **Shift + left-click** for as many whole batches as fit. The count includes ingredients in the pot. Check serving containers and heat separately.

Each player remembers their own last complete fill until logout. A partial fill leaves the previous dish in place. If another player, a hopper or a recipe update changes the pot or its recipes, review the refreshed screen before trying again.

## Choosing alternatives

When the server enables ingredient preferences, click a tag or a choice in recipe details to see its alternatives. Left-click an option to see how to make it.

| Action | Result |
| --- | --- |
| Right-click an option | Prefer that item, allowing other valid ingredients when needed |
| Shift + right-click an option | Require that item ID without automatic substitution |
| Repeat the same selection | Return to automatic matching |
| Shift + left-click | Cycle through vanilla items first, items already in the pot first and automatic matching |
| Shift + right-click an ingredient in recipe details | Clear that ingredient's preference |

Recipes share your preference for the same tag and exclusions or the same set of alternatives. You can set up to 64 preferences per session. The server may prevent automatic filling with protected items. Remove protected items from the pot first or cook manually. Other players can still operate a shared pot by hand.

## Checking station status

Empty your main hand, look at a nearby station and run `/fd info`. The default reach is five blocks. Station permissions and land protection still apply. Move closer if the view is blocked, a chunk is unloaded or the station is in a different Folia region. Holding an item makes the command inspect that item first.

| Station | What you can check |
| --- | --- |
| Cooking pot | Heat, input slots, progress for a dish you can view, and any missing container or blocked output while serving. Open a pot with its own recipe group to browse those recipes |
| Stove | Whether it is lit, the slot count and progress for dishes recorded as yours. Keep the surface clear |
| Skillet | Heat and progress for a dish recorded as yours |
| Cutting board | Hopper directions and tool examples from unlocked recipes. Check each recipe for its exact requirements |

Remaining time counts active cooking ticks, rounded up to whole seconds. Loss of heat, cooling and blocked output can extend the wait. Inspecting a station never moves items or lists the inventory. With recipe access, you can also see the registered recipe count and follow a link to the regular pot or cutting board list.
