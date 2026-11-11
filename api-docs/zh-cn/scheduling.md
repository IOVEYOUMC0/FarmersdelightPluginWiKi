---
icon: square-kanban
---

[English](../en/scheduling.md)

# 调度与 ApiTask

FarmersDelight 同时支持 Paper 与 Folia。它内部的调度适配层会判断当前服务端，并相应选择全局、区域或实体 调度器。`FarmersDelightApi` 上有六个方法把这套适配暴露给附属——`runAtLocation`、`runLaterAtLocation`、`runRepeating`、`runForEntity`、`runLaterForEntity`、`runLater`——而 `com.huidu.farmersdelight.api.scheduler.ApiTask` 是重复任务返回给你的句柄。

用这些封装，附属才能在 `paper-plugin.yml` 里写 `folia-supported: true` 而不必自己写一套 Folia 反射。对应的 feature id 是 `scheduler`。

## 这几个调用要用 `isAvailable()` 把门

每个调度入口都通过 `PluginAccess.pluginOrNull()` 取插件实例——它只在 FarmersDelight **已加载且已启用**时才返回实例——然后调 `plugin.scheduler()`。只要 `SchedulerAdapter` 字段是 `null`，`scheduler()` 就抛 `IllegalStateException("Scheduler is not available")`。

正因为走的是这个查找，`runAtLocation`、`runLaterAtLocation`、`runRepeating`、`isFolia()` 和 `awardCraftingExperience` 在 FarmersDelight 不存在、enabled 标志尚未置位、以及 `onDisable` 把它清回 `false` 之后都是软空操作（`runRepeating` 返回 `ApiTask.NOOP`）——包括 `/reload` 守卫中止和整个禁用之后的时段。它们**唯一**会抛异常的窗口在 FarmersDelight 自己的 `onEnable` 内部：`enabled` 在靠前的位置置 `true`，比适配层的构建早几条语句，在这两点之间 `pluginOrNull()` 已经把实例交给你，而 `scheduler()` 仍然会抛。

声明了必需依赖的附属在自己的 `onEnable` 里观察不到这个窗口——Bukkit 会先把 FarmersDelight 的 `onEnable` 跑完。只有 FarmersDelight enable **过程中**就会执行的代码才够得着，比如更早注册的某个监听器。真处在这种位置的话，把活挪到 `FarmersDelightWarmupEvent` 或 `FarmersDelightReloadEvent` 里做，别放在自己的 enable 里。

`isAvailable()` 查的是同一个 enabled 标志，用它把门就能让调用避开那个窗口。下文各方法条目里写的「FarmersDelight 未加载时是空操作」请按字面理解为*未加载或未启用*。

## `ApiTask`

```java
package com.huidu.farmersdelight.api.scheduler;

@ApiStatus.NonExtendable
public interface ApiTask {

    ApiTask NOOP = new ApiTask() {
        @Override
        public void cancel() {
        }

        @Override
        public boolean isCancelled() {
            return true;
        }
    };

    void cancel();

    boolean isCancelled();
}
```

整个类型就这些。它避免内部调度实现泄漏到 API 边界之外，并为附属提供可在插件生命周期内持有的稳定包装。

接口上的 `@ApiStatus.NonExtendable` 意思是：可以用，但不要实现。实例由 FarmersDelight 提供。

`ApiTask.NOOP` 是任务未能被调度时返回的空对象。它的 `isCancelled()` 返回 `true`，`cancel()` 什么也不做， 所以惯用的 `if (task != null) task.cancel()` 收尾写法在任何情况下都成立，也不会 NPE。

## `void runAtLocation(Location location, Runnable task)`

在拥有 `location` 的线程上执行 `task`。

* **Folia**：投递到 `location` 所在区块的区域调度器。
* **Paper**：如果调用线程本身就是主线程，任务会**内联同步执行，在 `runAtLocation` 返回之前就跑完**；否则 排进主线程等下一 tick。
* 若 `location` 为 `null`**或它的世界为 `null`**，任务改走全局路径（Folia 的全局区域调度器，或 Paper 上如上 所述的行为）。两处都判：`runAt(Location, ...)` 在坐标为 null 时转全局，它委托到的那个接收 world 的重载在 world 为 null 时再转一次全局。

Paper 上的内联这一点很重要：如果你的代码假定回调是延后的，那么在 Paper 上它可能在下一行语句之前就已经跑 完了。

FarmersDelight 未加载或 `task` 为 `null` 时该方法是空操作；什么情况下它反而会抛异常，见上面的可用性一节。它 没有返回值，也没有取消句柄。

```java
/** Folia-safe: touch the block from the region that owns it. */
public void doAtBlock(Location loc, Runnable task) {
    FarmersDelightApi.get().runAtLocation(loc, task);
}
```

## `void runLaterAtLocation(Location location, Runnable task, long delayTicks)`

路由规则与 `runAtLocation` 相同，只是延后 `delayTicks`。但拿不到可用坐标时的兜底路径在 Folia 上**不是**主线程 ——`SchedulerAdapter.runLaterAt` 会落到 `runLater`，而后者自身又按平台分叉：

* **Folia，且 `location` 可用**：在拥有 `location` 的区域上排延时任务。`delayTicks <= 0` 会退化成该区域上的 普通 `run`（下一次区域 tick 执行，而不是内联执行）；否则按给定延迟走 `runDelayed`。
* **Folia，且 `location` 为 `null` 或其世界为 `null`**：任务进的是**全局区域调度器**，不是什么主线程。 `delayTicks <= 0` 会退化成全局 `run`——也就是下一次全局 tick 就跑，而不是等你要的延迟；否则按给定延迟走 `runDelayed`。Folia 上根本不存在可供兜底的主线程。
* **Paper**（`location` 是什么都一样，包括 `null`）：主线程延时任务，延迟值下限夹到 0 tick。**这个 0 tick 下限只属于 Paper 这条路径。**

实际会踩的坑是：在 Folia 上传一个 `null`／没有世界的坐标，同时 `delayTicks <= 0`，还指望延迟被兑现、并且跑在 拥有坐标的线程上。你拿到的是下一 tick 的全局区域任务，在里面碰方块或实体会抛异常。

FarmersDelight 未加载或 `task` 为 `null` 时是空操作；什么情况下它反而会抛异常，见上面的可用性一节。没有返回值——也就是说这个 api 无法取消一个延时任务。 需要取消能力的话，用 `runRepeating` 并在首次执行后取消，或者让任务自己检查一个标志位。

## `void runForEntity(Entity entity, Runnable task)`

把 `task` 排到拥有 `entity` 的线程上执行。

* **Folia**：走实体自己的调度器（`Entity#getScheduler().run`）。玩家、村民、展示实体的读写因此都落在它的区域线程上。已经退役的实体会拒绝这个任务且**不执行**；没有回调能感知，也没有日志（见「没有暴露的部分」）。
* **Paper**：调用线程就是主线程时**内联同步执行**，否则排到下一 tick 的主线程。`entity` 参数只用来在 Folia 上选调度器；Paper 上一切都是主线程。
* FarmersDelight 未加载、`entity` 为 `null` 或 `task` 为 `null` 时是空操作。

玩家相关的工作（背包写入、客户端物品更新、打开 GUI）用这个入口，而不是自己调 `player.getScheduler()`，两个平台才会走同一条路径。

```java
/** Folia 安全：在玩家自己的线程上读背包。 */
public void inspectHand(Player player) {
    if (!FarmersDelightApi.get().isAvailable()) return;
    FarmersDelightApi.get().runForEntity(player, () -> {
        ItemStack held = player.getInventory().getItemInMainHand();
        // ...
    });
}
```

## `void runLaterForEntity(Entity entity, Runnable task, long delayTicks)`

路由与 `runForEntity` 相同，只是延后 `delayTicks`。

* **Folia**：在实体调度器上 `runDelayed`；`delayTicks <= 0` 退化成该调度器上的普通 `run`（下一次实体 tick，不是内联）。
* **Paper**：`entity` 被忽略，走下面的全局路径——主线程任务，延迟夹到 `max(0, delayTicks)` tick。
* 实体在派发前退役时任务被丢弃；没有退役回调，也没有句柄可取消。

## `void runLater(Runnable task, long delayTicks)`

在**全局**路径上执行一次 `task`——只用于全局状态，绝不要在里面访问世界、方块或实体。

* **Folia**：全局区域调度器 `runDelayed`；`delayTicks <= 0` 退化成全局 `run`（下一次全局 tick）。没有主线程可兜底。
* **Paper**：`Bukkit.getScheduler().runTaskLater`，主线程，延迟下限 0 tick。
* FarmersDelight 未加载或 `task` 为 `null` 时是空操作；没有句柄，任务无法取消。

对 Folia 而言等价于 `runLaterAtLocation(null, task, delayTicks)`，但写法上把意图写清楚了。

## `ApiTask runRepeating(Runnable task, long delayTicks, long periodTicks)`

排一个重复任务并返回句柄。

* **Folia**：任务跑在**全局区域调度器**上——**不**绑定任何坐标的区域。
* **Paper**：主线程重复任务。
* `delayTicks` 与 `periodTicks` 各自的下限**在两个平台上都**被夹到 1 tick——Paper 是在 `runTaskTimer` 外面套 `Math.max(1L, ...)`，Folia 是在全局调度器的 `runAtFixedRate` 外面套同样的 `Math.max(1L, ...)`。周期传 0， 两边都等于周期 1。
* FarmersDelight 未加载或 `task` 为 `null` 时返回 `ApiTask.NOOP`（永不返回 `null`）；什么情况下它会抛异常而 不是返回 `NOOP`，见上面的可用性一节。

线程模型在这里才真正暴露出来。**Folia 的全局区域任务不能直接碰方块、方块实体或实体**——那些属于区域线程。 正确的写法是重复 tick 里按坐标跳线程：

```java
heartbeat = FarmersDelightApi.get().runRepeating(() -> {
    for (Location loc : trackedStations()) {
        FarmersDelightApi.get().runAtLocation(loc, () -> tickStation(loc));
    }
}, 20L, 20L);
```

在 Paper 上这会退化成一个普通的主线程循环，因为那里 `runAtLocation` 是内联执行的。

`runRepeating` 要在 `onEnable` 里、过了 `isAvailable()` 这道门之后再调用。FarmersDelight 的调度器访问器在 适配层尚未建立时会抛 `IllegalStateException("Scheduler is not available")`，这也是不要在 FarmersDelight enable 之前碰 api 的又一个理由。

### 保存并取消句柄

把 `ApiTask` 存进字段，在 `onDisable` 里取消。FDAddonTemplate 存了两个：

```java
private ApiTask heartbeat;
private ApiTask buffBossbarTask;

@Override
public void onEnable() {
    // ...
    heartbeat = FarmersDelightApi.get().runRepeating(this::onHeartbeat, 20L, 20L * 60L);
    buffBossbarTask = FarmersDelightApi.get().runRepeating(buffBossbar::tick, 20L, 10L);
}

@Override
public void onDisable() {
    if (heartbeat != null) {
        heartbeat.cancel();
    }
    if (buffBossbarTask != null) {
        buffBossbarTask.cancel();
    }
}
```

`isCancelled()` 反映底层任务的状态，因此插件关闭导致任务被取消后它同样会变成 `true`。

## 一个真实的封装

BrewinAndChewin 的重复任务和区域绑定任务没有在每个调用点直接用 api，而是走一个小工具类——如果你希望将来能在 一个地方换实现，这是个值得抄的模式。三个 public static 方法，外加一个私有构造：

```java
/** Folia-friendly scheduling, routed through FarmersDelight's addon API (works on Paper and Folia). */
public final class Schedulers {

    private Schedulers() {
    }

    public static ApiTask runRepeating(Plugin plugin, long periodTicks, Runnable task) {
        return FarmersDelightApi.get().runRepeating(task, 1L, periodTicks);
    }

    /** Runs on the region owning location (immediately on Paper's main thread). */
    public static void runAt(Plugin plugin, Location location, Runnable task) {
        FarmersDelightApi.get().runAtLocation(location, task);
    }

    public static void cancel(ApiTask task) {
        if (task != null) {
            task.cancel();
        }
    }
}
```

注意它**不是**该附属唯一的调度出口，别当成「一切都走这里」来抄。它覆盖的就是它包住的那两个 api 调用。 **延时**的坐标绑定任务是直接调 `FarmersDelightApi.get().runLaterAtLocation(...)` 的——`KegManager`、 `KegListener`、`BrewinAdvancementListener` 各有一处——因为这个工具类里根本没有延时方法。按实体调度的部分现在可以直接用 `runForEntity` / `runLaterForEntity`，不必再自己摸 Folia 的 `Entity#getScheduler()`。

抄这个形状时还有一个细节：两个封装方法上的 `plugin` 参数收下之后并没有被用到。api 自己会去取 FarmersDelight 的插件实例，任务的归属方是 FarmersDelight 而不是你的插件——这也正是必须在你自己的 `onDisable` 里取消它的原因。

## 没有暴露的部分

内部调度适配层还有更多能力：**带 retired 回调**的实体调度与异步执行（`tryRunAsync`）。**当前修订下这些不在 api 接口面上。** api 已暴露 `runForEntity`、`runLaterForEntity` 与 `isOwnedByCurrentRegion(Entity)` / `isOwnedByCurrentRegion(Location)` 判定（用它们决定内联执行还是切到实体调度器），但没有 retired 回调。需要异步写文件就用 Bukkit 自己的异步调度器；需要 retired 回调那种形状，直接用 Folia 的 `Entity#getScheduler()`。

## api 调用的线程要求，总览

* 任何读写方块、方块实体或容器的操作，在 Folia 上都必须发生在拥有它的区域线程上。用 `runAtLocation` 包起来。
* `awardCraftingExperience(...)` 已经替你处理好了：它内部会先切到传入坐标所属的区域，再掉经验球并触发事件。
* 数据包物品展示相关调用（`createItemDisplay`、`updateItemDisplay`、`removeItemDisplay`）在 Folia 上要求从 拥有该坐标的区域调用。
* 注册类调用——`registerRecipeType`、`registerCookingPotRecipe`、`registerAddonBlockNamespace`、 `DebugToolRegistry.register`、`hasFeature`、`apiVersion`——只碰并发集合，没有区域线程要求。

## 相关页面

* [FarmersDelightApi 入口](farmersdelight-api.md)
* [自定义 buff 与 Bossbar](buffs.md)
* [快速上手](getting-started.md)
