
[简体中文](../zh-cn/craftengine-compat.md)

# CraftEngine 兼容层（`api.compat.ce`）

包：`com.huidu.farmersdelight.api.compat.ce`

这个包**不是** CraftEngine 中立的；它暴露 CraftEngine 类型，并跟随实际部署的 CE 版本。只有实现 CE
behavior、pack section 或物品自定义数据互操作的附属需要它；普通配方/事件/物品逻辑应使用中立 API。

| 类型 | 用途 |
| --- | --- |
| `CraftEngineBlockAccess` | 方块 state/controller/world 辅助 |
| `AddonPackSections` | 认领附属自己的 CE YAML 根 section |
| `KnifeMineableBlocks` | 使用 CE `Key` 的小刀可挖掘查询 |
| `CeItemInterop` | CraftEngine `Item` ↔ Bukkit `ItemStack` 转换 |
| `ContentRegistration` | block/item behavior、function、condition、loot-function 注册 |
| `SlotPlaceholder` | CE 自定义数据里的隐藏容器槽标记 |
| `TooltipUtils` | CE 物品 tooltip 辅助 |

## 从旧位置迁移

旧类仍作为 deprecated 委托保留，已有附属可继续编译：

| 旧入口 | 新入口 |
| --- | --- |
| `api.block.CraftEngineBlockAccess` | `api.compat.ce.CraftEngineBlockAccess` |
| `api.registry.ContentRegistration` | `api.compat.ce.ContentRegistration` |
| `api.item.SlotPlaceholder` | `api.compat.ce.SlotPlaceholder` |
| `api.util.CeItemInterop` | `api.compat.ce.CeItemInterop` |
| `api.pack.AddonPackSections` | `api.compat.ce.AddonPackSections` |
| `api.tag.KnifeMineableBlocks` (`Key` overload) | `api.compat.ce.KnifeMineableBlocks` |
| `api.util.TooltipUtils` | `api.compat.ce.TooltipUtils` |

新代码直接 import compat 类。附属编译 classpath 必须有 CraftEngine；这是高级兼容面，不是 CE 中立契约。

## 方块访问

```java
import com.huidu.farmersdelight.api.compat.ce.CraftEngineBlockAccess;

var world = CraftEngineBlockAccess.getCEWorld(player.getWorld());
var controller = CraftEngineBlockAccess.blockEntityController(location.getWorld(),
        location.getBlockX(), location.getBlockY(), location.getBlockZ());
if (controller != null) {
    CraftEngineBlockAccess.markDirty(controller.blockEntity());
}
```

读取 live state/controller 前，调用方必须拥有方块所属区域。

## Behavior/工厂注册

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

在插件的 `onLoad` 中用当前实例注册，确保 CraftEngine 解析内容时能找到工厂。停用时调用 `unregisterAll(this)`，只清理该实例在 FD 的登记。CE 已载入的类型会保留到重启。替换类型时请使用新 ID。
