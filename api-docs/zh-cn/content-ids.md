
[简体中文](../zh-cn/content-ids.md)

# 内容 id 与中立内容查询

包：`com.huidu.farmersdelight.api.content`

这是不依赖 CraftEngine 类型的内容标识与查询层。附属可以用它读取/保存方块或物品 id、比较方块状态、
查询内容是否存在，而不用 import CraftEngine。高级 CE 访问仍在 `api.compat.ce`（见
[CraftEngine 兼容层](craftengine-compat.md)）。

本页类型：

| 类型 | 形态 | 说明 |
| --- | --- | --- |
| `ContentId` | final 值类 | `namespace:path`，小写、校验 |
| `BlockStateRef` | final 值类 | 方块 id + 可选 state 属性 |
| `FarmersDelightContent` | 静态门面 | 中立 item/block 存在性重载 |

## `ContentId`

`ContentId` **不是** Bukkit 的 `NamespacedKey`，也**不是** CraftEngine 的 `Key`。它是与 Minecraft
资源位置规则一致的小值对象：

```java
import com.huidu.farmersdelight.api.content.ContentId;

ContentId knives = ContentId.parse("farmersdelight:tools/knives");
ContentId apple = ContentId.of("minecraft", "apple");
String canonical = apple.value(); // "minecraft:apple"
```

- `parse` 对非法值抛 `IllegalArgumentException`。
- `parseOrNull` 对 null/空白/非法配置值返回 `null`。
- 相等、哈希、排序都基于规范化的 `namespace:path`。
- 大写命名空间/路径会被拒绝，不会静默转小写。

## `BlockStateRef`

```java
BlockStateRef state = BlockStateRef.parse("minecraft:oak_stairs[facing=north,half=bottom]");
ContentId block = state.blockId();
Map<String, String> properties = state.properties();
String canonical = state.value();
```

属性 key 大小写不敏感并会归一化；`value()` 输出稳定排序形式。没有属性的 state 就是方块 id。

## 现有门面的中立重载

现有门面保留 string/`Key` 方法，并增加 `ContentId` 重载：

| 门面 | 中立方法 |
| --- | --- |
| `FarmersDelightContent` | `isItemPresent(ContentId)`、`isBlockPresent(ContentId)`、`isItemOrBlockPresent(ContentId)` |
| `FarmersDelightItems` | `contentIdOf(ItemStack)` |
| `FarmersDelightBlocks` | `blockId(Block)`、`stationId(Block)`、`blockState(Block)` |
| `FarmersDelightCrops` | `isCropBlockId(ContentId)`、`resetsOnHarvest(ContentId)` |
| `HeatSources` | `addCustomBlock(ContentId)`、`addCustomTag(ContentId)` |

内容存在性重载把 null 中立 id 视为不存在；`contentIdOf` 在堆栈没有可解析的自定义/原版 id 时返回 `null`。
