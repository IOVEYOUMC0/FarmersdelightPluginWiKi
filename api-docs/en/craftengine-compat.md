
[简体中文](../zh-cn/craftengine-compat.md)
# CraftEngine compatibility (`api.compat.ce`)

Package: `com.huidu.farmersdelight.api.compat.ce`

This package is deliberately **not** CraftEngine-neutral. It exposes CraftEngine types and follows
the deployed CraftEngine version. Only addons that implement CE behaviours, pack sections or item
custom-data interop need it; ordinary recipe/event/item work should use the neutral API.

| Type | Purpose |
| --- | --- |
| `CraftEngineBlockAccess` | block state/controller/world helpers |
| `AddonPackSections` | claim addon-owned CE YAML root sections |
| `KnifeMineableBlocks` | knife-mineable query using a CE `Key` |
| `CeItemInterop` | CraftEngine `Item` ↔ Bukkit `ItemStack` conversion |
| `ContentRegistration` | block/item behaviour, function, condition and loot-function registration |
| `SlotPlaceholder` | invisible container-slot marker in CE custom data |
| `TooltipUtils` | CE-item tooltip helpers |

## Migrating from the old locations

The old classes are still present as deprecated delegates so existing addons keep compiling:

| Deprecated | Use |
| --- | --- |
| `api.block.CraftEngineBlockAccess` | `api.compat.ce.CraftEngineBlockAccess` |
| `api.registry.ContentRegistration` | `api.compat.ce.ContentRegistration` |
| `api.item.SlotPlaceholder` | `api.compat.ce.SlotPlaceholder` |
| `api.util.CeItemInterop` | `api.compat.ce.CeItemInterop` |
| `api.pack.AddonPackSections` | `api.compat.ce.AddonPackSections` |
| `api.tag.KnifeMineableBlocks` (`Key` overload) | `api.compat.ce.KnifeMineableBlocks` |
| `api.util.TooltipUtils` | `api.compat.ce.TooltipUtils` |

New code should import the compat classes directly. CraftEngine must be on the addon compile
classpath; this is an advanced compatibility surface, not part of the CE-neutral contract.

## Block access

```java
import com.huidu.farmersdelight.api.compat.ce.CraftEngineBlockAccess;

var world = CraftEngineBlockAccess.getCEWorld(player.getWorld());
var controller = CraftEngineBlockAccess.blockEntityController(location.getWorld(),
        location.getBlockX(), location.getBlockY(), location.getBlockZ());
if (controller != null) {
    CraftEngineBlockAccess.markDirty(controller.blockEntity());
}
```

Callers must own the block's region before reading live state or controllers.

## Behaviour/factory registration

```java
import com.huidu.farmersdelight.api.compat.ce.ContentRegistration;
import net.momirealms.craftengine.core.util.Key;

@Override
public void onLoad() {
    Key id = Key.of("myaddon:custom_keg");
    if (!ContentRegistration.isRegistered(id)) {
        ContentRegistration.registerBlockBehavior(this, id, MyKegBehavior.FACTORY);
    }
}

@Override
public void onDisable() {
    ContentRegistration.unregisterAll(this);
}
```

Pass the plugin instance during `onLoad` so CraftEngine can find the factory while parsing the pack. On disable, `unregisterAll(this)` clears only that instance’s registrations in FD. CraftEngine keeps loaded types until restart. Use a new ID when replacing a type.
