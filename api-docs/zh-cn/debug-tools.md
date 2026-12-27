---
icon: bug
---

[English](../en/debug-tools.md)

# 调试工具：DebugToolExtension 与 DebugToolRegistry

FarmersDelight 有一条管理员命令 `/fd debugtools`，用于压力测试：批量放置方块、批量激活让它们真的开始 tick、检查实时状态、校验已加载配方并撤销放置。`com.huidu.farmersdelight.api.util` 里的这两个类型让附属把自己的方块挂进这条命令，而不必自己再做一套调试 CLI。

对应的 feature id 是 `debug-tools`。

按功能测量耗时使用 `/fd stats profile 200 all`，也可把 `all` 换成 `handheld`、`handheld_display`、`cooking_pot`、`skillet` 或 `stove`。普通版也支持此命令。参数、计时范围及结果含义见[性能排查](../../server-guide/zh-cn/troubleshooting.md)。debug 构建输出带 `-debug.jar` 后缀，只与普通包二选一安装。

debug 构建可以在小范围手动制造测试负载：

```text
/fd debugtools test cooking_pot 64 200
/fd debugtools test skillet 64 200
/fd debugtools test stove 64 200
/fd debugtools test all 128 600
```

命令会在玩家附近分批放置测试工作站、填入测试内容、启动对应功能采样；每轮最多处理 16 个位置，避免命令本身长时间占用服务器线程。`count` 是测试位置数，`ticks` 是采样时长（20-12000）。完成后使用 `/fd debugtools undo` 清理最近一批，使用 `/fd debugtools stop` 停止尚未完成的放置、激活、采样或手持测试。`all` 按已加载扩展的能力展开，范围见下表；手持模拟需单独运行。

`scenario` 分批准备测试工作站，可在采样前先运行一段时间。

```text
/fd debugtools scenario cooking_pot 64 600 100
/fd debugtools scenario stove_blocked 32 1200
/fd debugtools scenario handheld 200 200
```

三个数字依次是请求数量、采样时长（20–12000 tick）和预热时长（0–12000 tick），默认值依次为 64、700、0。世界场景先报告实际放置和激活结果，再开始预热。预热期间工作站会正常运行。要测烹饪过程，预热时间应短于烹饪周期。

请在专用测试区域运行世界场景，避免向测试工作站放入玩家物品。采样结束或执行 `/fd debugtools stop` 后，可检查现场。开始下一批测试或重启前，由发起者执行 `/fd debugtools undo` 清理最近一批。撤销记录保存在内存中，无法确认仍属于该批次的位置会跳过。

手持模拟在预热期间推进会话进度，预热结束后才开始计时和计数。世界场景按选中的 FD 功能采样，会计入测试区域外同类操作。对比时保持工作量一致，测全服 MSPT 或附属自身的 tick 耗时可配合 spark。

填充与激活都会校验：填充后从控制器读回实际配方，激活必须真的改变工作站状态。未生效的填充/激活计入失败并写控制台，不会当作成功；`test` 结束时报告 `已激活 N 个，M 个失败`。

手持计算负载使用 `/fd debugtools test handheld 200 200`：按数量模拟独立会话，无需手持物品、持续右键或附近热源，不消耗玩家物品。输出更新、显示构建、完成次数和每模拟 tick 计算耗时；仅覆盖槽位匹配、进度、显示副本及配方完成核对，不包含网络、经验事件、真实背包或 Folia 多区域派发，不能当作 200 位真实玩家的 MSPT。模拟使用已加载的生牛肉营火配方原始时间；`stop` 在采样开始后输出当前结果并结束，预热阶段停止会丢弃预热，退出时清理。真实手持链路继续用 `/fd stats profile 200 handheld` 和 `handheld_display` 采样。
推荐层级指令：

```text
/fd debugtools recipe place cooking_pot farmersdelight:beef_stew 4
/fd debugtools recipe random all 16
```

只保留上述命令结构；旧 `placeRecipe`、`placeRecipeRandom`、`place recipe`、`place random`、`/fd debug` 及目标缩写已移除。`undo` 清理自己的最近测试批次和篮子测试残留实体，已领取或消耗的物品无法撤销。


`recipe validate` 会检查已加载的厨锅、砧板及已接入附属工作站配方是否为空、是否缺少成品/容器，以及标签是否解析不到任何原版物品、CraftEngine 物品或已注册的公共标签成员。解析阶段失败的配方仍会由常规 `recipe.load_failed` 日志报告。

结束时输出一行汇总 `配方配置校验：N 个，失败/跳过=M，<type> 已加载配方=K - PASS/FAIL`（英文语言下为 `Recipe setups verified: ...`）：任何未验证的填充都计为失败（`FAIL`），不会只埋在逐条列表里。

## 配方和队列采样

用 `/fd debugtools profile recipe_fill 600` 记录厨锅填充请求（含匹配、交付与失败返回）。另开一轮 `gui_refresh` 测配方页绘制，或用 `recipe_match` 测工作站匹配。玩家应在采样期间执行相应操作。用 `/fd debugtools stop` 提前结束并查看已采样结果。

报告区分调度与功能执行，显示分位数的实际样本量、窗口内异步提交、完成、拒绝和队列首尾值。完成数可能包含更早提交的任务。两个队列端点无法反映中间峰值。普通构建可用 `/fd stats profile 600 recipe_fill`。

## 保存和序列化采样

```text
/fd debugtools profile serialization 600
/fd debugtools stop
/fd stats details
```

需要 debug 构建和 `farmersdelight.admin`；普通构建可用 `/fd stats profile 600 serialization`。debug 入口默认 600 tick，允许 20-12000 tick。采样器全服只运行一个会话，记录各区域真实调用，不按发起玩家筛选。

四类结果是实时容器保存、物品 NBT 编码、已接入保存锁的获取耗时和关闭快照的 holder 查询；输出调用数、平均、P50、P95、P99、最大和累计耗时。保存入口覆盖 FD、BAC、CAB、BBQD；停放标签直接写回不进入实时保存计时。物品编码也可能发生在打包等其它已接入路径，锁获取不覆盖外层早已持有的锁。

正常操作并等待自动保存即可；打开 GUI 本身不保证触发持久化。详情会隐藏没有记录到调用的功能行，需要时延长采样。命令不主动保存、卸载或重载区块，不改库存。停止后可用 `/fd stats details` 查看上一轮结果。各行会嵌套，不能相加为 MSPT，也不包含 CE 整个区块编码、压缩及磁盘写入；配合 spark 定位调用栈和 GC。

## 前提：只有 debug 构建才会真的跑

`/fd debugtools` 只在 FarmersDelight 的 debug 构建中存在；在正常的发布构建上，命令类根本不在 jar 里，该命令也不会注册，所以请在 debug 构建上测试你的集成。在发布构建上，注册表大部分处于**休眠**状态：`register` 照常成功， 你的 `place`、`activate`、`cleanupBeforeUndo` 永远不会被调用。`status` 是例外——主插件常驻的 `/fd stats addon <name>`（见下文 `status` 小节）在普通构建里同样会调用它。

这就是为什么无条件注册是安全的，也是 FDAddonTemplate 和 BrewinAndChewin 都在 `onEnable` 里直接注册、不做 任何探测的原因。


| 命令中的 `all` | 实际范围 |
| --- | --- |
| `place all` | FD 厨锅、煎锅、炉灶、遮挡炉灶、砧板、篮子；已加载 BAC 酒桶、BBQD grill/basin/tray、CAB crab_trap/worm_bin |
| `activate all` / `test all` / `scenario all` | 有激活入口的目标。砧板用放置或配方准备，手持模拟单独指定 `handheld` |
| `recipe place all <id>` / `recipe random all` | 从厨锅、砧板、酒桶、烤架、配料盆的已加载配方中查找或随机选择；不会把每种工作站各复制一份 |

`place`、`test`、`scenario` 的数量是批次总数，在目标间轮流分配；`place` 再乘层数，上限默认 4096，达到上限会截断。`all` 数量小于目标种类时拒绝执行；受保护、已有内容、未加载或非当前归属的位置会跳过。Tab 和帮助按实际能力列出目标。配方网格固定高度，每格间距 3。

`activate` 填入测试材料，仍执行正常业务规则：蚯蚓箱投一份种子，捕蟹笼填鳕鱼诱饵但仍需周围有水并等待捕获间隔，篮子生成一份物品触发吸取。BBQD tray/basin 填材料触发展示；配方准备中的盆只填第一需求，第二需求仍需玩家放副手，主手使用木棍。烤架仍需翻面，酒桶仍需满足配方温度；重复激活不覆盖已有内容。

附属场景会创建真实负载，但 `test` 的耗时报告仍只覆盖 FD 已插桩指标；附属工作站 tick 的完整耗时用 spark，`/fd stats addon <name>` 查看功能计数。

## `DebugToolRegistry`

```java
package com.huidu.farmersdelight.api.util;

public final class DebugToolRegistry {

    public static void register(DebugToolExtension extension);
    public static boolean registerIfAbsent(DebugToolExtension extension);
    public static void unregister(String name);
    public static void unregister(String name, DebugToolExtension extension);
    @Nullable public static DebugToolExtension find(String name);
    public static Collection<String> registeredNames();
    public static Collection<DebugToolExtension> all();
}
```

扩展名不区分大小写。优先用 `registerIfAbsent` 防止替换已有扩展，注册成功后才保存实例。停用时用同一个实例调用 `unregister(name, extension)`，避免注销后来接管该 ID 的其他扩展。旧接口 `register` 会替换同名扩展，`unregister(name)` 会无条件移除同名项。

`find` 查不到时返回 `null`。`registeredNames()` 与 `all()` 返回只读视图。普通版统计指令会列出注册的扩展 ID，无需实现调试放置或激活。下例面向当前 API，兼容旧构建时可参考 [FDAddonTemplate](getting-started.md) 对这些可选重载的探测。

```java
private ExampleDebugExtension registered;

@Override
public void onEnable() {
    var extension = new ExampleDebugExtension();
    if (DebugToolRegistry.registerIfAbsent(extension)) {
        registered = extension;
    }
}

@Override
public void onDisable() {
    if (registered != null) {
        DebugToolRegistry.unregister(registered.name(), registered);
        registered = null;
    }
}
```

## `DebugToolExtension`

```java
package com.huidu.farmersdelight.api.util;

@ApiStatus.OverrideOnly
public interface DebugToolExtension {

    String name();
    default boolean supportsPlacement() { return false; }
    default boolean supportsActivation() { return false; }
    default List<String> recipeIds() { return List.of(); }
    default RecipeSetup recipe(String id, Function<String, ItemStack> resolver) { return null; }
    record RecipeSetup(List<ItemStack> ingredients, BiPredicate<Player, Location> fill, String hint) { }

    int place(Player player, Location origin, int count, int spacing, int layers, UndoSink undo);

    @FunctionalInterface
    interface UndoSink {
        void capture(Location loc);
    }

    default int activateAt(Player player, Location location) { return 0; }

    default List<String> status(Player player) { return List.of(); }

    default void cleanupBeforeUndo(Location location) { }
}
```

`@ApiStatus.OverrideOnly` 与 `NonExtendable` 正好相反：你**应该**实现这个接口，但不应该自己去调用它的方法 ——唯一的调用方是 FarmersDelight。把实现当成回调面来写。

### 能力与配方准备

放置扩展覆写 `supportsPlacement()` 返回 `true`；可填测试输入时再覆写 `supportsActivation()`。默认均为 `false`，仅提供状态的扩展不会出现在放置补全中。放置和激活只触碰给定位置，必须留在它的区域线程，不遍历世界。

`recipeIds()` 返回当前已加载的真实配方 ID。`recipe(id, resolver)` 在改世界之前解析所有输入；`resolver` 接受物品 ID 或 `#tag`，统一复用 FD 的 CE/原版/公共标签解析。未解析完整则返回 `null`；成功返回 `RecipeSetup(ingredients, fill, hint)`。`fill` 在归属、保护和测试对象身份检查后运行，附属仍须校验使用权限和槽位空闲；失败返回 `false`，不会报已填充。材料、流体、工具或环境说明写入 `hint`。

需要同一解析器的激活扩展覆写 `activateAt(Player, Location, Function<String, ItemStack>)`；默认转发给两个参数的 `activateAt`。

### `String name()`

小写的目标关键词，也就是管理员输入的那个词：

```
/fd debugtools place keg 64 2 3
```

它同时用于 Tab 补全，以及作为 `/fd stats addon <name>` 里的扩展名。`DebugToolRegistry` 注册时会转为小写。使用符合 `[a-z0-9_.:-]+` 的 ID，统计命令才能安全调用。

### `int place(Player player, Location origin, int count, int spacing, int layers, UndoSink undo)`

当 `/fd debugtools place <name> [count] [spacing] [layers]` 中的 `<name>` 不是 FarmersDelight 的内置目标时 被调用。返回实际放进世界的方块数。

网格由命令自己铺好，每个备好的单元调用一次 `place(...)`，所以每次调用收到的是：

* `count`、`spacing`、`layers` 都是 `1`；
* `origin` 在该单元**下方**一格——请填充 `origin` 在 Y 轴上加一的那一格；
* 撤销批次已经开启，你之后每次 `undo.capture(...)` 都会并入这一批。

网格来自管理员输入的 `count` / `spacing` / `layers`，而备好的单元总数由 `max-place-count` 限制，所以一次命令
最多只会要你放这么多方块。该单元是空的、可编辑的，指向别处的 `undo.capture(...)` 会被拒绝。填充该单元并返回
实际放进世界的方块数即可，单元内部的排布方式由你决定。

在改动每个目标方块**之前**调用 `undo.capture(loc)`。`UndoSink` 是只有一个 `capture(Location)` 的函数式 接口；FarmersDelight 会把该坐标的方块状态快照进当前撤销批次，供 `/fd debugtools undo` 还原。最终没有改变 状态的快照，在撤销时会被静默跳过。

BrewinAndChewin 酒桶实现的精简版：

```java
@Override
public int place(Player player, Location origin, int count, int spacing, int layers, UndoSink undo) {
    if (player == null || origin == null || origin.getWorld() == null) return 0;
    BlockDefinition kegBlock = CraftEngineBlocks.byId(KEG_BLOCK);
    if (kegBlock == null) {
        player.sendMessage(MiniMessage.miniMessage().deserialize(BrewinLang.get("brewinandchewin.debug.keg_unavailable")));
        return 0;
    }

    int grid = Math.max(1, (int) Math.ceil(Math.sqrt(count)));
    int total = count * Math.max(1, layers);
    int placed = 0;
    for (int i = 0; i < total; i++) {
        int layer = i / count;
        int layerIndex = i % count;
        Location loc = new Location(
                origin.getWorld(),
                origin.getBlockX() + (layerIndex % grid) * spacing,
                origin.getBlockY() + 1 + layer,
                origin.getBlockZ() + (layerIndex / grid) * spacing);
        Block target = loc.getBlock();
        if (target.getType() != Material.AIR
                && !BlockStateUtils.isReplaceable(BlockStateUtils.getBlockState(target))) {
            continue;
        }
        if (undo != null) undo.capture(loc);
        if (CraftEngineBlocks.place(loc, kegBlock.defaultState(), false)) {
            placed++;
        }
    }
    return placed;
}
```

注意那句 `undo != null` 的防御性判断——目前命令总是会传入 sink。

### `int activateAt(Player player, Location location)`

可选，默认返回 0。主插件只向该方法传入管理员最近一批测试放置的坐标，按 16 项 / 2ms 预算切片，先验证加载状态、区域归属、建造权限和操作后的方块身份。只修改该坐标，另行检查附属自己的使用权限；不要遍历全世界 manager。

旧 `activate(Player)` 保留二进制兼容并标记弃用，调试命令不再调用它。`activate all` 也只处理自己的最近批次。附属放置和激活按单个归属位置执行；Folia 非当前归属的位置会跳过。

### `List<String> status(Player player)`

可选，默认返回空列表。玩家管理员和控制台都可用 `/fd stats addon [--page=N]` 列出已注册的扩展 ID。只有玩家执行 `/fd stats addon <name> [页码]` 时才会调用 `status(player)`，普通构建也可用。每条结果占一行，每页 7 行。翻页时可能再次调用，请保持查询轻量、只读。没有统计入口不代表附属不兼容。见[版本诊断](../../server-guide/zh-cn/commands.md)。

```java
@Override
public List<String> status(Player player) {
    return List.of(AddonLang.get("fdaddon.debug.placed", "count", placed.size()));
}
```

FD 会先解析 `command.stats_addon_line` 语言模板，再把状态行当作普通文本填入 `{line}`。模板还可以用 `{name}` 显示扩展 ID。颜色请放在语言模板里。扩展应按玩家语言返回文本，并避免包含凭据、玩家隐私或服务器路径。

返回 `null` 是被容忍的（等同于"没有行"），但文档化的退出方式是返回空列表。

### `Map<String, Long> metrics()`

需要 feature id `addon-stats-snapshot`。可选，默认返回空映射。这里返回不依赖玩家、世界或区域线程的全局计数。`/fd stats addon <name>` 会把这些
计数显示给控制台，玩家则会在本地化状态行后看到它们。外部插件可以直接从已注册的扩展读取该方法。键应使用
附属命名空间并保持稳定，例如 `brewinandchewin.tracked_kegs`。返回新的不可变映射或其他只读视图。

### `void cleanupBeforeUndo(Location location)`

可选，默认空实现。在 `/fd debugtools undo` 期间对**每一个被还原的坐标**调用，且发生在方块数据被还原 **之前**。用它释放属于本扩展的内存跟踪、清掉方块实体 NBT，免得被撤销的放置留下幽灵状态。

调用点有两个性质值得知道：

* 它会对**所有已注册扩展**调用，而不只是放下这个方块的那一个。所以坐标不属于你时，你的实现必须以很低的 代价直接返回。
* RuntimeException / LinkageError 会记录并中止当前撤销批次，保留尚未清理的记录供重试；不会在附属清理失败后继续删除方块。

```java
@Override
public void cleanupBeforeUndo(Location location) {
    if (location == null) return;
    Iterator<Location> it = placed.iterator();
    while (it.hasNext()) {
        Location loc = it.next();
        if (loc.getBlockX() == location.getBlockX()
                && loc.getBlockY() == location.getBlockY()
                && loc.getBlockZ() == location.getBlockZ()
                && loc.getWorld() != null && loc.getWorld().equals(location.getWorld())) {
            it.remove();
            return;
        }
    }
}
```

## 线程与撤销范围

内置工作在玩家所属调度器分片运行，只处理当前线程拥有的已加载坐标；远处或保护拒绝的坐标会跳过。Paper 扩展回调必须同步完成，不要从回调内安排延迟世界修改，否则它不会进入已捕获的计数、身份检查和撤销批次。

撤销历史每位玩家最多八批。undo 核对操作后的 ID / 方块数据及容器 controller 身份，跳过后来替换的对象。它清理测试造景，不回收已经领取的食物、物品或插件外部事件副作用；直接通过其它插件替换为完全相同、无 controller 的方块，无法仅凭状态判断身份。stop 停止后续批次、模拟任务和该测试的采样，不停止已经开始的正常生产。

## 相关页面

* [版本兼容工具](compat-utilities.md)
* [快速上手](getting-started.md)
* [FarmersDelightApi 入口](farmersdelight-api.md)
