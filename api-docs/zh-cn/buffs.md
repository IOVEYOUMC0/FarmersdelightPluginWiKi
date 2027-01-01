---
description: 包名：com.huidu.farmersdelight.api.buff
icon: droplet
---

[English](../en/buffs.md)

# 自定义 buff

所谓自定义 buff，指的是附属自己维护、不走原版 `PotionEffect` 的玩家状态——FarmersDelight 自带的 Comfort 与 Nourishment，Brewin' And Chewin' 的 Tipsy / Sweet Heart / Raging / Intoxication 都属于这类。这些状态存在附属自己 的 map 里，原版看不见：喝牛奶清不掉，重新登录带不回来，HUD 插件也读不到。

实现 `CustomBuff` 并交给 `CustomBuffRegistry` 注册。FarmersDelight 统一处理牛奶解除、进出服持久化、`/fd buff` 管理指令、PlaceholderAPI 输出、状态变化事件、图标 HUD 和周身粒子。可选的 `BuffBossbar` 用于传统显示通道，也可以向图标 HUD 提供精确进度。

| 类型                   | 形态                                      | 你的用法 |
| -------------------- | --------------------------------------- | ---- |
| `CustomBuff`         | 接口，`@ApiStatus.OverrideOnly`            | 实现它  |
| `CustomBuffRegistry` | final 类，静态方法，`@ApiStatus.NonExtendable` | 调用它  |
| `BuffBossbar`        | final 类，静态方法，`@ApiStatus.NonExtendable` | 调用它  |

`CustomBuff` 上的 `@ApiStatus.OverrideOnly` 的含义是：你可以实现这个接口，但不要直接去调别的附属的 `CustomBuff` 方法——统一走注册表，注册表会隔离异常，也会让变化事件的差分缓存保持正确。另外两个类的 `@ApiStatus.NonExtendable` 在语言层面已经强制了（都是 `final` 且构造器私有）。

## 实现 CustomBuff

只有三个方法是抽象的，其余都带有能安全降级的默认实现。

```java
String id();                                       // 稳定的带命名空间 id："myaddon:example_buff"
boolean isActive(Player player);
void remove(Player player);

default boolean apply(Player player, int level, int durationSeconds) { return false; }
default boolean isLowPriority()                    { return false; }
default int level(Player player)                   { return isActive(player) ? 1 : 0; }
default int remainingSeconds(Player player)        { return 0; }
default String nameKey()                           { return ""; }
default BuffDisplaySettings display()              { return BuffDisplaySettings.DEFAULT; }
default int effectColor()                          { return -1; }
default int particleColor(int level)               { return -1; }
default double particleChance(int level)           { return 1.0; }
default void saveState(Player player)              { }
default void restoreState(Player player)           { }
```

实现必须遵守的几条约定：

* **等级通常从 1 开始。** `1` 对应药水 amplifier 0。变化事件把 `0` 视为未生效。狂醉等叠层效果在零层时仍可处于激活状态。周身粒子会检查 `isActive(player)`，并可能把等级 `0` 传给颜色和概率方法。
* **所有操作必须幂等。** 对没有该 buff 的玩家调 `remove()` 是空操作；`isActive()` 在首次授予前和移除后都返回 `false`。
* **`apply()` 的返回值表示是否真的授予成功。** 默认的 `false` 意味着"这个 buff 无法通过程序授予"， `/fd buff give` 会据此回报给管理员。想让管理指令对你的 buff 生效，就实现它。
* **`restoreState()` 必须是补空式的。** FarmersDelight 在玩家进服后可能重试（见[持久化](buffs.md#持久化)），所以当 buff 已经生效时它必须原样返回、什么都不动。模板的实现第一行就是这个守卫。
* 主动清除或确认过期时清理自己的 PDC 键。**缺少会话状态不能证明效果已过期**，尚未恢复或已解绑时跳过保存。

在玩家所属线程上修改并同步状态。外部占位符插件可能在其他线程读取单个 Buff 的数据，因此读取方法要轻量且支持并发。

持久化时请存**剩余秒数**，绝不要存绝对 tick 或时间戳，这样重启才不会把时长凭空拉长或清零。下面是模板中 `ExampleCustomBuff` 的精简版：

```java
public final class ExampleCustomBuff implements CustomBuff, org.bukkit.event.Listener {

    public static final String ID = "myaddon:example_buff";

    private static final NamespacedKey PDC_LEVEL =
            Objects.requireNonNull(NamespacedKey.fromString("myaddon:example_buff_level"));
    private static final NamespacedKey PDC_REMAINING =
            Objects.requireNonNull(NamespacedKey.fromString("myaddon:example_buff_remaining"));

    private record State(java.lang.ref.WeakReference<Player> session, int level, long expiryEpochSeconds) {
    }

    private final Map<UUID, State> states = new ConcurrentHashMap<>();

    @Override
    public String id() {
        return ID;
    }

    @Override
    public boolean apply(Player player, int level, int durationSeconds) {
        if (player == null || level <= 0 || durationSeconds <= 0) {
            return false;
        }
        states.put(player.getUniqueId(), new State(new java.lang.ref.WeakReference<>(player), level, nowSeconds() + durationSeconds));
        return true;
    }

    @Override
    public boolean isActive(Player player) {
        return remainingSeconds(player) > 0;
    }

    @Override
    public void remove(Player player) {
        detach(player);
        player.getPersistentDataContainer().remove(PDC_LEVEL);
        player.getPersistentDataContainer().remove(PDC_REMAINING);
    }

    private State state(Player player) {
        State state = states.get(player.getUniqueId());
        return state != null && state.session().get() == player ? state : null;
    }

    private void detach(Player player) {
        State state = state(player);
        if (state != null) states.remove(player.getUniqueId(), state);
    }

    @org.bukkit.event.EventHandler(priority = org.bukkit.event.EventPriority.MONITOR)
    public void onQuit(org.bukkit.event.player.PlayerQuitEvent event) {
        detach(event.getPlayer());
    }

    @Override
    public int level(Player player) {
        State state = state(player);
        return state != null && state.expiryEpochSeconds() > nowSeconds() ? state.level() : 0;
    }

    @Override
    public int remainingSeconds(Player player) {
        State state = state(player);
        if (state == null) {
            return 0;
        }
        long remaining = state.expiryEpochSeconds() - nowSeconds();
        return remaining > 0 ? (int) remaining : 0;
    }

    @Override
    public String nameKey() {
        return "buff.myaddon.example";
    }

    @Override
    public void saveState(Player player) {
        if (state(player) == null) return;
        PersistentDataContainer pdc = player.getPersistentDataContainer();
        int remaining = remainingSeconds(player);
        if (remaining <= 0) {
            pdc.remove(PDC_LEVEL);
            pdc.remove(PDC_REMAINING);
            return;
        }
        pdc.set(PDC_LEVEL, PersistentDataType.INTEGER, level(player));
        pdc.set(PDC_REMAINING, PersistentDataType.INTEGER, remaining);
    }

    @Override
    public void restoreState(Player player) {
        if (isActive(player)) {
            return; // gap-filling: never overwrite a state already present (e.g. from a data-sync plugin)
        }
        PersistentDataContainer pdc = player.getPersistentDataContainer();
        Integer level = pdc.get(PDC_LEVEL, PersistentDataType.INTEGER);
        Integer remaining = pdc.get(PDC_REMAINING, PersistentDataType.INTEGER);
        if (level != null && remaining != null && level > 0 && remaining > 0) {
            apply(player, level, remaining);
        }
    }

    private static long nowSeconds() {
        return System.currentTimeMillis() / 1000L;
    }
}
```

Brewin' And Chewin' 则把四个 buff 写成匿名实现，直接转发到自己已有的 manager——当状态本来就存在别处时，这是 更合适的写法：

```java
CustomBuffRegistry.register(new CustomBuff() {
    @Override public String id() { return "brewinandchewin:tipsy"; }
    @Override public int effectColor() { return 0xC98B0E; }
    @Override public int particleColor(int level) { return effectColor(); }
    @Override public boolean isActive(Player p) {
        return tipsyManager != null && tipsyManager.level(p.getUniqueId()) > 0;
    }
    @Override public void remove(Player p) {
        if (tipsyManager != null) tipsyManager.clearPlayer(p.getUniqueId());
    }
    @Override public boolean apply(Player p, int level, int durationSeconds) {
        return tipsyManager != null && tipsyManager.applyLevel(p, level, durationSeconds);
    }
    @Override public boolean isLowPriority() { return true; }
    @Override public int level(Player p) {
        return tipsyManager == null ? 0 : tipsyManager.level(p.getUniqueId());
    }
    @Override public int remainingSeconds(Player p) {
        return tipsyManager == null ? 0 : tipsyManager.remainingSeconds(p.getUniqueId());
    }
    @Override public String nameKey() { return "buff.brewinandchewin.tipsy"; }
    @Override public void saveState(Player p) {
        if (tipsyManager != null) tipsyManager.saveToPdc(p);
    }
    @Override public void restoreState(Player p) {
        if (tipsyManager != null) tipsyManager.restoreFromPdc(p);
    }
});
```

{% hint style="warning" %}
注意对 manager 的判空：注册项的生命周期可能长于 manager（关服流程里 manager 先被停掉），而 buff 方法抛出的异常 会被吞掉、不会有任何报错。
{% endhint %}

## 注册与注销

```java
public final class MyAddon extends JavaPlugin {

    private final ExampleCustomBuff exampleBuff = new ExampleCustomBuff();

    @Override
    public void onEnable() {
        if (!FarmersDelightApi.get().isAvailable()) {
            getLogger().warning("FarmersDelight not available; addon features disabled.");
            return;
        }
        CustomBuffRegistry.register(exampleBuff);
        getServer().getPluginManager().registerEvents(exampleBuff, this);
    }

    @Override
    public void onDisable() {
        if (FarmersDelightApi.get().isAvailable()) {
            CustomBuffRegistry.unregister(exampleBuff);
        }
    }
}
```

注册以 `id()` 为键且幂等：用已存在的 id 再注册一次会替换掉旧条目，这正是热重载插件时自然会发生的行为。 注销有两个重载——`unregister(CustomBuff)` 只移除当前注册的那个实例（旧的残留实例不会误删继任者），`unregister(String id)` 按 id 移除当前条目。关闭时保留注册实例就用前一个，只有 id 时用字符串形式。

{% hint style="warning" %}
即使 FarmersDelight 配置里把 buff 系统整体关掉，注册照样成功，只是在管理员重新打开之前不会有任何授予发生。 不要把注册这一步用 `isSystemEnabled()` 包起来。
{% endhint %}

## 注册表的完整接口

以下方法都是 `CustomBuffRegistry` 上的静态方法。

| 方法                                                         | 返回                 | 说明                                                    |
| ---------------------------------------------------------- | ------------------ | ----------------------------------------------------- |
| `register(CustomBuff buff)`                                | `void`             | buff 为 null 或 `id()` 为 null 时抛 `NullPointerException` |
| `unregister(CustomBuff buff)`                              | `void`             | 仅当 `buff` 是当前注册实例时移除；不存在、为 null 或已被替换时空操作 |
| `unregister(String id)`                                    | `void`             | 移除该 id 的当前条目；不存在或为 null 时空操作 |
| `all()`                                                    | `List<CustomBuff>` | 底层写时复制列表的不可变视图；每次调用不分配对象，可在并发注册时安全遍历                  |
| `byId(String id)`                                          | `CustomBuff`       | 未注册返回 `null`；O(1)                                     |
| `isSystemEnabled()`                                        | `boolean`          | 对应 `buff-config.yml` 中的 `enabled`                       |
| `apply(Player, String id, int level, int durationSeconds)` | `boolean`          | 系统关闭、id 未知、buff 拒绝授予或 buff 抛异常时都返回 `false`            |
| `clearAll(Player)`                                         | `int`              | 实际移除的数量                                               |
| `clearOne(Player)`                                         | `CustomBuff`       | 只移除一个，优先非低优先级；没有任何生效项时返回 `null`                       |
| `activeBuffs(Player)`                                      | `List<CustomBuff>` | 新建列表，两种优先级都包含                                         |
| `syncState(Player, String buffId)`                         | `boolean`          | 检测到等级变化时返回 `true` |
| `syncState(Player, CustomBuff)`                            | `boolean`          | 同上，用于你手上已有实例的情况                                       |
| `syncAll(Player)`                                          | `void`             | 同步所有已注册 buff                                          |
| `saveAll(Player)`                                          | `void`             | 逐个调用 `saveState`；系统关闭时空操作                             |
| `restoreAll(Player)`                                       | `void`             | 逐个调用 `restoreState` 并同步；系统关闭时空操作                      |
| `forget(Player)`                                           | `void`             | 清除该玩家的等级缓存并停止本次会话的粒子任务 |

有两个成员标注了 `@ApiStatus.Internal`，附属不得调用：`setSystemEnabled(boolean)`（由 FarmersDelight 的配置加载 写入）和 `syncTrackedPlayers()`（由 FarmersDelight 自己的 20 tick 巡回任务驱动）。

所有会回调 `CustomBuff` 的方法都做了逐 buff 的异常包裹并吞掉 `RuntimeException`，这样一个坏掉的附属不会连累 其他附属的牛奶清除、保存或还原。发生这种情况时**不会有任何日志**——如果某个 buff 莫名其妙毫无反应，先往这里查。

## FarmersDelight 替你驱动的部分

### 牛奶

FarmersDelight 以 `MONITOR` 优先级、`ignoreCancelled = true` 监听 `PlayerItemConsumeEvent`，运行在饮用玩家的 区域线程上：

* **`minecraft:milk_bucket`** 调用 `clearAll(player)`——把原版"牛奶清空一切"的语义扩展到自定义状态。每次移除 后都会跟一次 `syncState`，所以变化事件会立即触发。
* **任何带有 CraftEngine 标签 `farmersdelight:milk` 的自定义物品**（即 FarmersDelight 的 `milk_bottle`）只解除 **一项**，从"该玩家全部生效中的原版药水效果 + 全部生效中的非低优先级自定义 buff"这个池子里等概率随机抽取。 低优先级 buff 组成后备池，只有在主池为空时才动用。

有两点值得注意，类文档并没有写明：

* milk\_bottle 这条路径**并不**调用 `CustomBuffRegistry.clearOne`。它通过 `activeBuffs(player)` 自建池子，好让 原版药水效果与自定义 buff 等权重竞争——单靠 `clearOne` 是永远不会考虑原版效果的。`clearOne` 提供给附属使用， 但 FarmersDelight 内部没有任何地方在用它。
* 由于该路径是直接调 `buff.remove(player)`，它**不会**同步这次跃迁。对应的 `FarmersDelightBuffChangeEvent` 要 等下一次周期同步才会送达，最多晚 20 tick。不要指望牛奶瓶解除能在同一 tick 内被上报。

`isLowPriority()` 返回 `true` 就是把 buff 放进后备池的开关。Brewin' And Chewin' 给 Tipsy 设了这个标志，让牛奶瓶 优先解除真正的负面效果、把"醒酒"留到最后，对应原模组的 `brewinandchewin:low_priority/milk_bottle` 效果标签。

### 持久化

持久化是集中管理的，你完全不需要为 buff 自己注册进服/退服监听器。

| 时机                                              | 执行内容                                      |
| ----------------------------------------------- | ----------------------------------------- |
| `PlayerJoinEvent`（`MONITOR`）                    | `restoreAll(player)`                      |
| `buff-config.yml` 的 `persistence.restore-retry-delay-ticks` 之后 | 同一在线会话在玩家实体调度器上仅补仍缺失的效果 |
| `PlayerQuitEvent`（`LOWEST`）                     | `saveAll(player)`                         |
| `PlayerQuitEvent`（`MONITOR`）                    | `forget(player)`                          |
| FarmersDelight 关闭时                              | 在注销 buff 之前对所有在线玩家执行 `saveAll`            |

重试是为整档同步类插件（HuskSync、MySQLPlayerDataBridge 等）准备的：它们会在玩家进服**之后**一小会儿才把 同步来的 PDC 写上去。默认 40 tick，设为 `0` 即关闭重试。首次已恢复、当前已生效或经注册表主动清除、施加的效果不会再补。死亡、退出或重新登录会使旧重试失效。

退服保存放在 `LOWEST`，好让你的 PDC 写入发生在同步插件给玩家做快照之前。由于状态就存在玩家 PDC 里，这样 持久化的 buff 能免费搭上整档同步、跨群组服务器带走。

运行期停用未必触发退出事件。Brewin' And Chewin' 在释放管理器之前只保存本附属的效果实例。附属停用时调用 `saveAll` 会连带保存其他附属的状态。Folia 上只在玩家属主线程直接保存，否则用仍启用的依赖向玩家实体调度，处理拒派、退役和超时，阻止迟到回调并记录未完成的保存。不要在区域线程等待其他区域。总开关关闭时保留未恢复的 PDC 数据。

### 变化事件

当某个已注册 buff 在玩家身上的等级**真的**发生变化时——获得（`0` 到 `N`）、失去（`N` 到 `0`）、或在两个非零 等级之间移动——会触发 `com.huidu.farmersdelight.api.event.FarmersDelightBuffChangeEvent`。单纯的续时间**不会** 触发，而续时间恰恰是最频繁的更新。

附属直接修改状态后，请在玩家所属线程调用 `syncState`，即使关闭了 HUD 也要同步。它能让零层但仍激活的 Buff 开始显示粒子。
返回值只表示等级是否发生变化。等级未变时返回 `false`，不触发变化事件。

```java
// 在你自己的代码改动 buff 状态之后
CustomBuffRegistry.syncState(player, ExampleCustomBuff.ID);
```

通过注册表成功执行 `apply`、`clear`、`clearAll`、`clearOne` 或 `restoreAll` 时，FD 会自动同步。

而 buff 自然到期是在持有计时器的那一方内部发生的，这些路径都不经过注册表。为此 FarmersDelight 内部有一个每 **20 tick** 跑一次的巡回任务，把差分缓存里还留有等级的玩家逐个重新同步，每个玩家都在自己的调度器上执行。跃迁 的"失去"那一半就是靠它上报的。该任务只在 buff 系统开启时才会启动，且在无人有 buff 时读第一下就返回。

事件**不可取消**（它继承 `Event` 而非 `Cancellable`）——事件触发时变化早已发生。派发线程：如果跃迁是在主线程上 检测到的，事件就地同步派发；否则会把构造好的事件交给全局区域调度器再派发，因为 Bukkit 会拒绝在非 tick 线程上 派发同步事件。因此在 Folia 上，监听器可能是在全局区域线程上收到这个事件的，不能假定自己持有该玩家的区域。监听 器抛出的异常会被吞掉。

{% hint style="info" %}
字段：`getPlayerId()`、`getPlayerName()`（可能为 `null`）、`getBuffId()`、`getPreviousLevel()`、`getNewLevel()`、 `getRemainingSeconds()`，外加两个便捷判断 `isGained()` 与 `isLost()`。注意它携带的是 `UUID` 而不是 `Player`。
{% endhint %}

### 管理指令与占位符

`/fd buff give <玩家> <效果ID> [秒数] [等级]` 调用 `CustomBuffRegistry.apply`，需要附属实现 `apply()`。完整 ID 优先匹配，唯一短名也可以使用。短名有歧义时不会自动选择，必须指定完整 ID。Tab 补全只列出完整命名空间 ID，唯一短名仍可手动输入。`/fd buff clear <玩家> [效果ID]` 会逐项检查目标的生效状态并反馈实际清除数，包括部分成功的情况。权限及示例见[指令指南](../../server-guide/zh-cn/commands.md)。

装了 PlaceholderAPI 时，所有已注册 buff 都会暴露在 `farmersdelight` 标识符下：

```
%farmersdelight_buff_<ns>_<id>_active%     1 / 0
%farmersdelight_buff_<ns>_<id>_level%      当前等级，未生效为 0
%farmersdelight_buff_<ns>_<id>_time%       剩余秒数
%farmersdelight_buff_<ns>_<id>_time_fmt%   m:ss，超过一小时为 h:mm:ss
%farmersdelight_buff_<ns>_<id>_name%       翻译后的显示名（服务端语言）
%farmersdelight_buff_<ns>_<id>_icon%       CE image id，例如 default:emoji_smiley
%farmersdelight_buff_<ns>_<id>_priority%   显示优先级，值越大越靠前
%farmersdelight_buff_<ns>_<id>_category%   beneficial、harmful 或 neutral
%farmersdelight_buff_<ns>_<id>_show_duration%      1 / 0
%farmersdelight_buff_<ns>_<id>_show_amplifier%     1 / 0
%farmersdelight_buff_<ns>_<id>_visible%    1 / 0
%farmersdelight_buff_count%                该玩家身上生效中的 buff 数量
```

`<ns>_<id>` 就是把你的 buff id 里的冒号换成下划线，所以 `brewinandchewin:sweet_heart` 写作 `brewinandchewin_sweet_heart`。这些占位符读的是 `level()`、`remainingSeconds()` 和 `nameKey()`——这三个默认实现 存在的意义就在这里，不实现的话 HUD 只能拿到 `0` 和你的原始 id。这里是热路径（HUD 插件按玩家按 tick 求值），所以 这三个方法要保持在"一次 map 读取"的量级。

### 图标 HUD 元数据

`CustomBuff.display()` 返回 `BuffDisplaySettings`。默认 buff 可见、显示时长且不指定图标。附属可设置 CraftEngine
image ID、优先级、时长和等级显示、分类（`beneficial`、`harmful`、`neutral`）及可见性：

```java
@Override
public BuffDisplaySettings display() {
    return new BuffDisplaySettings("myaddon:buff/example", 10, true, true, "beneficial", true);
}
```

服主可以在 `buff-config.yml` 的 `display.buffs` 下按完整 ID 覆写这些字段。原有的 `icon` 使用已安装的
CraftEngine 图片 ID，供旧版 `combined` 布局和 PlaceholderAPI 使用。图标 HUD 使用独立的固定尺寸图片 `hud-icon`。

### 进度条颜色与周身粒子

通过 `FarmersDelightApi.get().hasFeature("buff-particles")` 检查支持情况。以下三个 `CustomBuff` 方法都可选，
覆写时需使用包含它们的 API 制品编译。旧附属在新版 FD 上自动使用默认实现。仅检查 API 修订号 4 无法确定是否支持此功能。

| 方法 | 返回值 | 默认行为 |
| --- | --- | --- |
| `effectColor()` | 图标 HUD 进度条的 RGB 整数，范围 `0x000000` 到 `0xFFFFFF` | `-1` 使用公共调色板 |
| `particleColor(int level)` | 当前等级的原版 `ENTITY_EFFECT` 粒子 RGB 颜色 | `-1` 隐藏周身粒子 |
| `particleChance(int level)` | 被抽中后生成粒子的概率，取值 0 到 1 | `1.0` 表示被抽中时必定生成 |

每个间隔内，FD 给每名玩家从符合条件的 Buff 中等概率抽取一个，再判定一次生成概率。判定失败时不补抽。
玩家实体调度器会重新检查注册状态、生效状态和等级。发送对象限于玩家本人及同区域内正在追踪该玩家的观察者。
死亡、旁观时不发粒子，隐身时默认也不发。附属无需为每个 Buff 再建粒子定时任务。

`buff-config.yml` 顶层的 `particles` 与 `display` 平级。HUD 的开关、显示方式和单项可见性都不控制粒子。
在 `particles.buffs.<命名空间:ID>` 下，`enabled: false` 会关闭该项粒子。带引号的 `color` 仅覆盖粒子颜色。
若设置 `enabled: true` 且未指定颜色，附属的 `particleColor` 返回 `-1` 时会尝试使用 `effectColor()`。
显式配置的 `chance` 会替代附属按等级给出的概率，设为 0 的 Buff 不参与抽取。YAML 示例见[首要配置项](../../server-guide/zh-cn/first-config.md)。

饮酒作乐用原版彩色药水粒子模拟模组专属纹理。微醺为金色，狂醉按 0–1 层、2 层、3 层、4 层及以上切换四档红色。
零层狂醉被抽中后只有 1/12 的概率生成粒子。甜心和酩酊提供 HUD 颜色，默认隐藏粒子。

### 选择显示方式

新配置默认使用 `icon_hud`。已有服务器显式设置的 `bossbar` 会保留。若要切换，请在 `buff-config.yml` 中修改
`display.backend`，同步新版 FD 的 CraftEngine 资源，重新生成资源包并让玩家加载。仅修改 YAML 无法更新客户端字体。
下例展示 `myaddon:example_buff` 的配置，合并到现有 `display` 节即可。

```yaml
display:
  enabled: true
  backend: icon_hud
  hud-max-icons: 8
  overflow:
    mode: rotating
    fixed-icons: 4
    rotation-interval-ticks: 80
    show-count: true
  buffs:
    'myaddon:example_buff':
      icon: myaddon:buff/example
      hud-icon: myaddon:buff_hud_example_buff
      priority: 10
      show-duration: true
      show-amplifier: true
      visible: true
```

| `display.backend` | 行为 |
| --- | --- |
| `icon_hud` | FD 每行绘制一条 BossBar，按玩家连接显示图标或纯文字。无需外部 HUD 插件或 PlaceholderAPI |
| `external` | 发布 HUD 快照供外部插件读取，FD 不发送显示条。`betterhud`、`mythichud` 和 `custom-nameplates` 都是这个模式的别名，仍需在对应插件中配置占位符 |
| `bossbar` | 保留旧版附属推送和 `stacked`、`rotating`、`combined` 布局 |
| `none` | 关闭显示，buff 继续生效 |

`icon_hud` 默认显示图标、各自的进度和倒计时。与 CE 基岩版扩展完成握手的玩家看到纯文字和原生进度条。例如，同一行两个效果的剩余时长分别为总时长的 25% 和 60%，该行进度条显示 25%。旧版 CE 无法报告握手时沿用图标。显式配置的 `bossbar` 仍使用原有通道和布局。

`display.hud-max-icons` 控制每行图标上限，范围 1–8，默认 8。升级时保留已有设置。
优先级 `priority` 高的图标排在前面。超过一行时，同优先级下先排有害效果，再优先显示
开启时长显示且剩余 1–10 秒的效果，最后按 ID 排序。下表数字表示排序后的显示顺位。

| `display.overflow.mode` | 10 个可见 buff、每行 8 个时的显示方式 |
| --- | --- |
| `rotating`（默认） | 第 1 页显示 1–8，第 2 页显示 1–4、9、10、5、6。末页从轮换区开头补齐，两页均显示 `+2` |
| `compact` | 始终只显示 1–8 和 `+2` |
| `multiple_rows` | 同时显示两行，第一行 1–8，第二行 9、10 |

`display.overflow.fixed-icons` 默认固定前 4 个，最多为每行上限减 1。设为 0 可整页轮换。
`display.overflow.rotation-interval-ticks` 默认 80 tick（20 TPS 下 4 秒），最小 20 tick。
HUD 每 20 tick 采样一次，状态主动更新时也会检查页码。实际换页发生在到期后的首次刷新。
这两项只影响 `rotating`。将 `display.overflow.show-count` 设为 `false` 可隐藏 `+N`，不影响总数占位符。
旧版 `bossbar` 的计时仍由 `display.rotation-interval-ticks` 控制。

### 图标背景与透明 BossBar

图标底框、整行底带和原版 BossBar 是三层。以下示例将图标底框设为半透明，并为有害效果加红边。

```yaml
display:
  background:
    icon-opacity: 50
    color: '#414144'
    border-color: '#29292C'
    harmful-border-color: '#C95454'
    rail: true
    bossbar-color: WHITE
```

* `icon-opacity` 同时控制底色和边框，可选 `0`、`25`、`50`、`75`、`100`，默认 `100`。设为 `0` 时仍保留图标，以及已启用的进度、时间和等级。
* `color` 是底色，`border-color` 是默认边框色。可按 buff 的 `category` 设置 `beneficial-border-color`、`harmful-border-color` 或 `neutral-border-color`。颜色用引号包住 `#RRGGBB`。
* `rail: true` 用 FD 的底带盖住原版 BossBar。若现有资源包已将某种原版条设为透明，可用 `rail: false` 并把 `bossbar-color` 改成那个颜色，例如 `YELLOW`。关闭底带本身不会让原版条透明。
* FD 不改原版 BossBar 材质，也不能指定跨插件的条目顺序。替换原版某种颜色的贴图会影响所有同色条。如果已有 HUD 管理条目顺序，建议让它通过 `external` 负责绘制。

换整套图标底框时，在 FD 资源包的 `assets/farmersdelight/textures/font/buff_background/` 下改
`fill.png`（112 × 22，单格 28 × 22，含进度槽）和 `border.png`（128 × 26，单格 32 × 26）。
每张从左到右分别是 25%、50%、75%、100% 四档。每格最右列至少保留一个 Alpha 大于零的像素，以免后续图标移位。

### 附属图标与旧服升级

为 `myaddon:example_buff` 提供一张透明背景、无边框的 18 × 18 PNG，放在附属包的
`resourcepack/assets/myaddon/textures/font/buff_effect/example_buff.png`。在 `configuration/buff_hud.yml` 注册图片。

```yaml
images:
  myaddon:buff_hud_example_buff:
    file: myaddon:font/buff_effect/example_buff.png
    height: 9
    ascent: 9
    font: myaddon:buff_icons_9
```

图片 ID 默认为 `<ns>:buff_hud_<path>`，也可通过 `display.buffs.<ns:id>.hud-icon` 指定。找不到图片时显示通用图标。
字体名末尾的数字代表客户端画完字符后向右移动的像素数。令 R 为从左往右数、最后一个含非透明像素的列号，第一列计为 1。
对上述 18 × 18 的图，按 `floor(R / 2 + 0.5) + 1` 选字体。R 为 15 或 16 时使用 `<ns>:buff_icons_9`，为 17 或 18 时用 `<ns>:buff_icons_10`。更窄的作品可先调整画布内的位置。

旧版 `<ns>:buff_icons` 和其他字体仍按自带框的 32 × 26 图处理，`height: 13`、`ascent: 10`，进位 17。
FD 会跳过额外底框，旧图片中已有的背景不会随 `icon-opacity` 改变。

升级 FarmersDelight、Brewin' And Chewin' 和 Fruits Delight 时，请将已安装的模块一起更新。
开启自动补全的模块先安装缺失文件，再迁移 `configuration/buff_hud.yml` 中可确认的旧默认图标。
旧字段和旧 PNG 的 SHA-256 都必须匹配，且新图路径不能有冲突。写入前在同目录保存 `*.bak`。已迁移的条目不会重复处理。

如关闭了自动补全、定制过条目或图片、旧图缺失或新图片冲突，请按[旧服图标升级说明](../../server-guide/zh-cn/migration.md#buff-图标升级)核对并手工合并。
重新生成并分发 CE 资源包，让玩家加载新包。之后只改 `buff-config.yml` 中的颜色或显示设置可用 `/fd reload config`。

### 外部 BossBar 与 HUD 占位符

要交给其他插件绘制，请安装 PlaceholderAPI，保持 `enabled: true` 和 `display.enabled: true`，
将 `display.backend` 设为 `external` 或对应别名，执行 `/fd reload config`，再在外部插件中设置标题。
外部模式和 `icon_hud` 在启用显示时发布 HUD 快照。下表占位符按 UUID 读取玩家所属线程发布的最近一帧。
原有按 ID 查询和 `%farmersdelight_buff_count%` 行为不变，后者也计入被隐藏的激活 buff。

| 占位符 | 返回值 |
| --- | --- |
| `%farmersdelight_buff_hud%` | 当前页第一行纯文本 |
| `%farmersdelight_buff_hud_mini%` | 当前页第一行完整 MiniMessage 标题，含字体和偏移 |
| `%farmersdelight_buff_hud_count%` | 全部可见的激活 buff 数量，包含当前页未显示的项目 |
| `%farmersdelight_buff_hud_page%`、`%farmersdelight_buff_hud_pages%` | 当前页码（从 1 开始）、总页数 |
| `%farmersdelight_buff_hud_rows%` | 当前页行数。多行模式下可据此隐藏多余的条 |
| `%farmersdelight_buff_hud_row_2%`、`%farmersdelight_buff_hud_row_2_mini%` | 第二行纯文本、完整 MiniMessage 标题。行号从 1 开始 |
| `%farmersdelight_buff_hud_slot_1_id%` | 全部可见 buff 中第一个 buff 的完整 ID。槽位从 1 开始，按优先级降序、ID 升序排列，翻页不改变编号 |
| `%farmersdelight_buff_hud_slot_1_icon%`、`%farmersdelight_buff_hud_slot_1_name%` | 图标 ID、名称 |
| `%farmersdelight_buff_hud_slot_1_time%`、`%farmersdelight_buff_hud_slot_1_time_fmt%` | 剩余秒数、格式化时间（`m:ss` 或 `h:mm:ss`） |
| `%farmersdelight_buff_hud_slot_1_level%`、`%farmersdelight_buff_hud_slot_1_progress%` | 等级、剩余进度（整数 0–100，不含百分号） |
| `%farmersdelight_buff_hud_slot_1_show_duration%`、`%farmersdelight_buff_hud_slot_1_show_amplifier%` | 是否显示时长、等级（`1` 或 `0`）。原始数值仍可读取 |

`slot_N` 适合让 HUD 插件自行排版。若要跟随 FD 的分页和排序，使用行占位符。
例如，在支持纯文本的插件中可用 `[%farmersdelight_buff_hud_page%/%farmersdelight_buff_hud_pages%] %farmersdelight_buff_hud%` 显示页码和当前行。
多行模式只有一页，第二条可直接使用 `%farmersdelight_buff_hud_row_2%`，行数低于 2 时将其隐藏。
没有玩家、快照或对应行、槽位时，文本为空，数值为 `0`，`time_fmt` 为 `0:00`。外部插件可以在
`%farmersdelight_buff_hud_count%` 为 `0` 时隐藏整条 BossBar。

使用图形标题时，将 **`%farmersdelight_buff_hud_mini%` 单独作为完整标题**，先替换 PlaceholderAPI 占位符，
再解析 MiniMessage。给标题加前后缀可能打乱字体偏移。客户端需要新版 CE 资源包。
`_mini` 标题包含 FD 按 `display.background` 绘制的底框和底带。外部插件自行选择原版条颜色，FD 的 `bossbar-color` 只控制 FD 自己发出的条。
插件无法保留字体和偏移时，选纯文本或逐槽字段。以下接入示例依据各插件的公开文档和源码整理，尚未实机验证第三方渲染。

#### BetterHud 文本示例

在 BetterHud 的文本布局里可先试这一行。请在 BetterHud 启动前启用 PlaceholderAPI。

```yaml
pattern: '[papi:farmersdelight_buff_hud]'
```

[BetterHud 的 Bukkit 实现](https://github.com/toxicity188/BetterHud/blob/8f4b11dc4ffb30aeb4fb35632bb6ec1734546d76/bootstrap/bukkit/src/main/kotlin/kr/toxicity/hud/bootstrap/bukkit/BukkitBootstrapImpl.kt#L236-L247)会自动补齐两侧的 `%`。
要自行排版，可以组合 `[papi:farmersdelight_buff_hud_slot_1_name]` 和 `[papi:farmersdelight_buff_hud_slot_1_time_fmt]`。
BetterHud 有自己的字体和宽度计算，建议优先用纯文本或逐槽字段。
其 [`shader.yml`](https://github.com/toxicity188/BetterHud/blob/8f4b11dc4ffb30aeb4fb35632bb6ec1734546d76/common-resources/shader.yml#L1) 预设黄色透明条。
`merge-boss-bar` 控制其他插件的条如何并入显示。要由 CE 打包，请另外核对 [`merge-with-external-resources`](https://github.com/toxicity188/BetterHud/blob/8f4b11dc4ffb30aeb4fb35632bb6ec1734546d76/bootstrap/bukkit/src/main/kotlin/kr/toxicity/hud/bootstrap/bukkit/compatibility/craftengine/CraftEngineCompatibility.kt#L30-L45) 和两边版本。

#### MythicHUD 文本示例

在已有的[文本图层](https://wiki.mythiccraft.io/mythichud/Components/Asset-Layers)中设置标题。

```yaml
text: '%farmersdelight_buff_hud%'
```

想自行绘制第一项进度时，可在[自定义监听器](https://wiki.mythiccraft.io/mythichud/Listeners)中设置
`value: '%farmersdelight_buff_hud_slot_1_progress%'` 与 `max: '100'`。
[MythicHUD 配置](https://wiki.mythiccraft.io/mythichud/Plugin-Configuration)中的 `boss-bar.color` 用于透传条，不能单凭该值判断客户端哪些贴图透明。

#### Custom-Nameplates 图形标题示例

启用 `modules.bossbars`。下例假设最终资源包已将黄色条设为透明，并在 FD 设置了 `rail: false`。
将以下条目加入 Custom-Nameplates 的 [`configs/bossbar.yml`](https://github.com/Xiao-MoMi/Custom-Nameplates/blob/cfef863636aac2521486c269a6180de3ad1de7b4/backend/src/main/resources/configs/bossbar.yml)。

```yaml
fd_buffs:
  color: YELLOW
  overlay: PROGRESS
  progress: 0
  text: '%farmersdelight_buff_hud_mini%'
  conditions:
    '>':
      value1: '%farmersdelight_buff_hud_count%'
      value2: '0'
```

条目颜色与 [`resource-pack.transparent-bossbar.color`](https://github.com/Xiao-MoMi/Custom-Nameplates/blob/cfef863636aac2521486c269a6180de3ad1de7b4/backend/src/main/resources/config.yml#L68-L71) 保持一致。多行模式可复制为另一条，改用 `%farmersdelight_buff_hud_row_2_mini%`，条件改成 `%farmersdelight_buff_hud_rows%` 大于 `1`。

### 总开关

FarmersDelight `buff-config.yml` 里的 `enabled` 会在每次加载和重载时镜像进 `CustomBuffRegistry.isSystemEnabled()`。当它为 `false` 时：

* `register` / `unregister` 一切照常；
* `apply` 返回 `false`，`saveAll` 与 `restoreAll` 变成空操作；
* FarmersDelight 停止效果计时、20 tick 同步任务和周身粒子。
* 所有 `BuffBossbar` 调用都是空操作。

`saveAll` 被拦是因为：关掉系统会清除内置实时效果并跳过附属恢复，若不拦截，玩家下次退服时就会把这份"空"写进存档、永久毁掉他 原有的 buff。跳过这次写入，已存档的数据原样保留，等系统重新打开即可复用。

用 `isSystemEnabled()` 可以整段跳过你自己的每 tick 开销：

```java
if (!CustomBuffRegistry.isSystemEnabled()) {
    return;
}
```

## BuffBossbar

`BuffBossbar` 接收每位玩家的 buff 状态。附属用稳定的 `NamespacedKey` 推送标题、进度和样式，服主在 FarmersDelight 的 `buff-config.yml` 中选择显示方式。

```java
public static boolean isEnabled();

public static void update(Plugin owner, Player player, NamespacedKey key,
                          Component title, float progress,
                          BossBar.Color color, BossBar.Overlay overlay);

public static void hide(Plugin owner, Player player, NamespacedKey key);

public static void hideAll(Plugin owner, Player player);

public static BossBar.Color parseColor(String raw, BossBar.Color fallback);
public static BossBar.Overlay parseOverlay(String raw, BossBar.Overlay fallback);
```

`isEnabled()` 表示 FD 是否接收推送。只要总开关和显示开关都开启、管理器已运行，`external` 及其别名下也返回 `true`，这样附属仍可提供准确进度。管理器停止、`enabled: false`、`display.enabled: false` 或 `display.backend: none` 时返回 `false`。

在图标 HUD 和外部模式下，请注册 `CustomBuff`，并用与 `id()` 相同的键推送 `progress`（0 到 1 的剩余比例）。FD 优先使用推送的比例。没有推送时，会用本轮首次观测到的剩余秒数估算总时长，过期后重新获得、续时或等级变化会重新计算。因此在效果中途切换后端时，估算进度可能从满格开始。`show-duration: false` 同时隐藏倒计时和进度条。

旧版 `bossbar` 后端对同一组 `(player, key)` 复用已有条，将进度限制在 `[0,1]` 并量化到 1/128，跳过未变化的更新。`null` 标题、颜色和样式分别按空标题、`WHITE` 和 `PROGRESS` 处理。

颜色可选 `PINK, BLUE, RED, GREEN, YELLOW, PURPLE, WHITE`。样式可选 `PROGRESS, NOTCHED_6, NOTCHED_10, NOTCHED_12, NOTCHED_20`。`parseColor` 和 `parseOverlay` 忽略大小写，支持连字符和下划线，输入无效时返回指定的默认值。

用 `FarmersDelightText.translatable(key, args...)` 构造旧版标题，客户端可按玩家语言显示。建议让 `nameKey()` 指向不带参数的纯名称，另用一个带 `%s` 的标题键插入时长。

下面以总时长 60 秒的 buff 为例，标题翻译键 `buff.myaddon.example_buff.title` 的内容为 `示例 [%s]`。

```java
private static final NamespacedKey KEY =
        Objects.requireNonNull(NamespacedKey.fromString("myaddon:example_buff"));
private static final float FULL_SECONDS = 60f;

public void push(Player player) {
    if (!BuffBossbar.isEnabled()) return;
    int remaining = buff.remainingSeconds(player);
    if (remaining <= 0) {
        BuffBossbar.hide(plugin, player, KEY);
        return;
    }
    Component title = FarmersDelightText.translatable("buff.myaddon.example_buff.title",
            FarmersDelightText.formatDuration(remaining));
    float progress = Math.clamp(remaining / FULL_SECONDS, 0f, 1f);
    BuffBossbar.update(plugin, player, KEY, title, progress,
            BossBar.Color.YELLOW, BossBar.Overlay.PROGRESS);
}
```

在玩家所属线程调用 `push(player)`。从全局任务发起时，先用 `FarmersDelightApi.get().runForEntity(player, () -> push(player))` 调度，再读取玩家状态。可按需每 10 tick 更新活跃玩家，附属停用时取消自己的定时任务。

* 仅移除自己的推送时，使用 `hide(plugin, player, KEY)`。`hideAll(owner, player)` 会清理 FD 为该玩家维护的所有附属条，不按 `owner` 过滤，其他插件独立创建的 BossBar 不受影响。
* 旧版手动推送停止后，需要显式调用 `hide`。在图标 HUD 和外部模式下，应同步移除已过期的状态，调用 `CustomBuffRegistry.syncState(player, buff)`，让下一帧反映实际状态。
* 使用 `bossbar` 时，`display.channels` 可组合 `bossbar`、`actionbar` 和 `tab_footer`。`display.layout-mode` 可设为 `stacked`（同时显示）、`rotating`（按 `rotation-interval-ticks` 轮换）或 `combined`（合并标题）。

## 相关页面

* [文本与消息](text-and-messages.md)
* [调度](scheduling.md)
* [事件](events.md)
* [配置更新](config-updates.md)
