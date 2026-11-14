
[简体中文](../zh-cn/content-ids.md)
# Content ids and neutral content queries

Package: `com.huidu.farmersdelight.api.content`

This package is the CraftEngine-neutral way to name and inspect content. It exists so an addon can
read or store a block/item id, compare block states and query content availability without importing
CraftEngine types. Advanced CE access remains in `api.compat.ce` (see
[CraftEngine compatibility](craftengine-compat.md)).

Types covered here:

| Type | Kind | Notes |
| --- | --- | --- |
| `ContentId` | final value class | `namespace:path`, lowercase, validated |
| `BlockStateRef` | final value class | block id + optional state properties |
| `FarmersDelightContent` | static facade | neutral item/block presence overloads |

## `ContentId`

`ContentId` is **not** Bukkit's `NamespacedKey` and **not** CraftEngine's `Key`. It is a small value
object with the same namespace/path rules as a Minecraft resource location:

```java
import com.huidu.farmersdelight.api.content.ContentId;

ContentId knives = ContentId.parse("farmersdelight:tools/knives");
ContentId apple = ContentId.of("minecraft", "apple");
String canonical = apple.value(); // "minecraft:apple"
```

- `parse` throws `IllegalArgumentException` for malformed values.
- `parseOrNull` returns `null` for null/blank/invalid config values.
- equality, hash and ordering use the canonical `namespace:path` string.
- uppercase namespaces/paths are rejected, not silently lowercased.

## `BlockStateRef`

```java
BlockStateRef state = BlockStateRef.parse("minecraft:oak_stairs[facing=north,half=bottom]");
ContentId block = state.blockId();
Map<String, String> properties = state.properties();
String canonical = state.value();
```

Property keys are case-insensitive and normalized; `value()` emits a stable sorted form. A state
without properties is just the block id.

## Neutral overloads on existing facades

The existing facades keep their string/`Key` methods for compatibility and add `ContentId` overloads:

| Facade | Neutral method |
| --- | --- |
| `FarmersDelightContent` | `isItemPresent(ContentId)`, `isBlockPresent(ContentId)`, `isItemOrBlockPresent(ContentId)` |
| `FarmersDelightItems` | `contentIdOf(ItemStack)` |
| `FarmersDelightBlocks` | `blockId(Block)`, `stationId(Block)`, `blockState(Block)` |
| `FarmersDelightCrops` | `isCropBlockId(ContentId)`, `resetsOnHarvest(ContentId)` |
| `HeatSources` | `addCustomBlock(ContentId)`, `addCustomTag(ContentId)` |

Null neutral ids are treated as absent by the content-presence overloads. `contentIdOf` returns
`null` when the stack has no resolvable custom/vanilla id.
