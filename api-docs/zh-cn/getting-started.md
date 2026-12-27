---
icon: circle-play
---

[English](../en/getting-started.md)

# 快速上手

FarmersDelight 是基于 CraftEngine 的 Paper / Folia 插件。本页以 FDAddonTemplate 为例。它是**独立的 Bukkit 插件**，硬依赖 FarmersDelight，在同一 JVM 内直接调用 FD 的 Java API。仅需可选联动的插件也可将 FD 声明为可选依赖。

本页讲的是构建配置、清单文件（`paper-plugin.yml`）的写法、`onEnable` 里该做什么，以及每个附属都应当装上的生命周期保护。

## 使用公开 API 构建

附属应使用 `com.huidu.farmersdelight.api.**`，其他包属于内部实现。高级兼容层 `api.compat.ce` 使用 CraftEngine 类型，编译时需要相应的 CE 类。模板目标为 Java 21，使用 `compileOnly` 引入 Paper 和 CraftEngine，并在 `settings.gradle.kts` 中加入 FD API。请勿把这些依赖打进附属 JAR。

### 选对构建产物

在 FD 仓库运行 `./gradlew build`，Windows 可用 `gradlew.bat build`。下表以 FD `1.1.0-beta.2` 为例，文件均位于 `build/libs/`。

| 产物 | 任务 | 用途 |
| --- | --- | --- |
| `farmersdelight-1.1.0-beta.2.jar` | `shadowJar` | 放入服务器 `plugins/` 的运行插件 |
| `farmersdelight-plugin-1.1.0-beta.2-api.jar` | `apiJar` | 只含 API，供手动编译使用 |
| `farmersdelight-plugin-1.1.0-beta.2.jar` | `pluginJar` | 只含 API，供 Gradle 依赖替换和 Maven 发布使用 |

模块坐标为 `com.huidu.farmersdelight:farmersdelight-plugin:1.1.0-beta.2`。服务器只安装运行插件。两个 API 包都不含内部实现。

### 构建 FDAddonTemplate

每个仓库独立维护 `gradle/version.properties`。其中 `version` 填附属自己的语义化版本。`paper-plugin.yml` 中保留 `version: '${version}'`。构建脚本统一写入版本、构建号、发布渠道和提交短码。本地可传 `-PbuildNumber=142` 指定构建号。未提供编号且无 CI 编号时显示 `local`，提交号不可用时显示 `unknown`。

1. **工作区开发**。将 FD 源码放在 `../FarmersDelight`，或传入 `-PfarmersDelightSource=../path/to/FarmersDelight`，然后在模板目录运行 `./gradlew build`。组合构建优先读取所选 FD 源码的 `gradle/version.properties`。验证当前 API 时选择 `1.1.0-beta.2` 源码。
2. **独立模板**。没有本体源码时，模板获取 `farmersDelightRevision` 锁定的公开提交，核对完整 SHA，再将其加入组合构建。当前提交前缀为 `fb4301db`，属于已包含交付回执的早期 `1.0.4` 开发版。旧源码没有版本文件时，`farmersDelightApiVersion` 提供坐标中的版本号。调整源码锁定时要同时核对这两项。`./gradlew addonCheck` 也会使用所选源码中的 `tools/addon_testkit.py`。
3. **离线或无 Git**。可解压 FD 源码后用 `-PfarmersDelightSource` 指定目录。使用 `--offline` 前需缓存 Gradle 发行包、插件及依赖。首次从远端获取源码需要 Git 与网络。

模板在 `onLoad` 和 `onEnable` 两处探测 [API 修订号与能力](farmersdelight-api.md)，要求修订号至少为 4，同时具有 `compat-ce`、`item-delivery-receipts` 和 `owned-addon-registrations` 三项能力。独立构建用来编译的 `fb4301db` 缺少 `owned-addon-registrations`，将该版本 FD 装到服务器上会导致当前模板自行停用。运行测试时请安装具备全部三项能力的 FD 构建。

### 其他硬依赖 FD 的附属

BrewinAndChewin、BarbequesDelight、CrabbersDelight、EndsDelight 和 FruitsDelight 也会优先使用指定的 FD 源码。没有本地源码时，按设定的 API 版本先查 Maven Local，再尝试对应的公开 Git 标签。可在匹配的 FD 源码目录执行 `./gradlew publishToMavenLocal`。独立构建兼容性测试可以用 `-PfarmersDelightApiVersion=<版本>` 指定目标。Git 路径要求已有匹配标签。测试尚未打标签的预发布版时请使用本地源码或本地发布。VillagersDelight 只在运行时可选依赖 FD，可以独立构建。

## paper-plugin.yml

模板将 CraftEngine 和 FarmersDelight 声明为服务端必需依赖，以安排加载顺序。解析 CE 自定义物品仍需等到预热事件。

```yaml
name: FDAddonTemplate
version: '${version}'
main: com.example.fdaddon.FDAddonTemplate
api-version: '1.21.5'
folia-supported: true
description: Example addon template for the FarmersDelight (CraftEngine) plugin.
authors:
  - YourName

dependencies:
  server:
    CraftEngine:
      load: BEFORE
      required: true
      join-classpath: true
    FarmersDelight:
      load: BEFORE
      required: true
      join-classpath: true
```

`join-classpath: true` 表示你的插件自己解析该依赖的类（直接 import、`Class.forName`，或某个内置桥接代你这么做）。可选联动写在同一段里，用 `required: false`——BrewinAndChewin 就是这样写 `BreweryX` 的。

只有确认附属各项操作都遵循区域归属和调度要求后，才应声明 `folia-supported: true`。FD 提供 `/fd reload all` 和 `/fd recipe book`。模板另有仅玩家可用的 `/fdaddon-discover`，在开启配方发现后可解锁示例配方。

## onLoad

在 CraftEngine 解析配置前检查 API、注册行为并释放资源。

```java
@Override
public void onLoad() {
    if (!TemplateApiProbe.supportsRequiredApi()) return;
    configBootstrap = new ExampleConfigBootstrap(this);
    Key id = Key.of(NS + ":example_block");
    if (!ContentRegistration.isRegistered(id)) {
        ContentRegistration.registerBlockBehavior(this, id, ExampleBlockBehavior.FACTORY);
    }

    // Copy bundled CraftEngine resources into plugins/CraftEngine/resources/<namespace>/.
    if (getConfig().getBoolean("craftengine-resources.auto-completion", true)) {
        CraftEngineResources.release(this, NS);
    }
}
```

模板在 CE 解析 `blocks.yml` 前通过 `api.compat.ce.ContentRegistration` 注册方块行为。传入附属实例，FD 就能识别注册归属，并在附属停用时撤销相关登记。内置资源须在 CE 扫描命名空间前释放。

两参数 `release(plugin, namespace)` 会安装新目录或现有目录中缺失的文件。三参数重载传入 `false` 时跳过已有目录，仍会初始化缺失的目录。部分旧构建传入 `false` 时会同时跳过这两种情况。附属配置关闭整个自动释放功能时，请按上例在调用前判断开关。

补全现有命名空间时，只有在 JAR 内提供 `META-INF/farmersdelight/buff-hud/<namespace>.properties` 哈希清单的包才会尝试[旧版 Buff 图标迁移](../../server-guide/zh-cn/migration.md#buff-图标升级)。清单按图标名记录旧默认 PNG 的 SHA-256。FD 仅更新 `configuration/buff_hud.yml` 中旧字段和旧图都匹配、且新图与 JAR 内文件一致的条目。返回值会把这份配置文件的一次更新计为 1，和补齐的文件数相加。未提供清单的附属沿用补缺行为。

## onEnable

下面是 FDAddonTemplate 的 `onEnable`，只保留与生命周期相关的部分。

```java
@Override
public void onEnable() {
    if (configBootstrap == null || !TemplateApiProbe.supportsRequiredApi()) {
        getServer().getPluginManager().disablePlugin(this);
        return;
    }
    saveDefaultConfig();

    // ALWAYS guard api use with isAvailable(): true only when FarmersDelight is present AND enabled.
    if (!FarmersDelightApi.get().isAvailable()) {
        getServer().getPluginManager().disablePlugin(this);
        return;
    }

    if (FarmersDelightApi.get().hasFeature("addon-descriptions")) {
        TemplateApiProbe.describe(this);
    }
    // Count this addon's CraftEngine blocks in FarmersDelight's block-state usage report.
    FarmersDelightApi.get().registerAddonBlockNamespace("fdaddon");

    // Recipe types, buffs, listeners ... (see the other pages). Recipes that must be resolved at runtime
    // are registered from a FarmersDelightWarmupEvent handler, not here.
    FarmersDelightApi.get().registerRecipeType(new ExampleRecipeType());
    getServer().getPluginManager().registerEvents(new ExampleReloadListener(this), this);

    // Folia-safe repeating task; keep the handle so onDisable can cancel it.
    heartbeat = FarmersDelightApi.get().runRepeating(this::onHeartbeat, 20L, 20L * 60L);

    // /fd debugtools integration. Safe even on a non-debug FarmersDelight build.
    var extension = new ExampleDebugExtension();
    if (TemplateApiProbe.registerDebugExtension(extension)) {
        debugExtension = extension;
    }

    // Refuse PlugMan-style runtime management of this addon.
    getServer().getPluginManager().registerEvents(new PluginManagerGuard(getName()), this);
}
```

### 配方要等 CraftEngine 的物品就绪

CraftEngine 的物品是延迟加载的，在那一轮加载跑完之前，`FarmersDelightItems.create(...)` 会返回 `null`，所以运行时注册的配方不能在 enable 时跑。改由监听 FarmersDelight 的 `FarmersDelightWarmupEvent` 来注册：它在 CraftEngine 建好物品后触发一次，首次启动与每次 `/ce reload` 之后都会再触发。**不要**用 CraftEngine 自己的重载事件——它在 CE 物品建好之前就触发，引用自定义物品的配方会被静默丢弃。同一个监听器也顺手接上 FarmersDelight 的 `FarmersDelightReloadEvent`，这样一条 `/fd reload all` 就能把附属一起同步：

```java
public final class ExampleReloadListener implements Listener {

    private final FDAddonTemplate plugin;

    public ExampleReloadListener(FDAddonTemplate plugin) {
        this.plugin = plugin;
    }

    @EventHandler
    public void onFarmersDelightReload(FarmersDelightReloadEvent event) {
        plugin.reloadAddon(event.getReason());
    }

    @EventHandler
    public void onFarmersDelightWarmup(FarmersDelightWarmupEvent event) {
        // CraftEngine items are built now: register runtime recipes and anything else that resolves them.
    }
}
```

通过 api 注册的配方能扛过 `/fd reload`：FarmersDelight 重载自己的配方文件时会保留外部注册的配方。

## onDisable

把注册过的东西撤掉，api 调用同样用 `isAvailable()` 把门，并取消所有任务句柄：

```java
@Override
public void onDisable() {
    if (configBootstrap == null) return;
    if (heartbeat != null) {
        heartbeat.cancel();
    }
    if (TemplateApiProbe.supportsRequiredApi() && FarmersDelightApi.get().isAvailable()) {
        ContentRegistration.unregisterAll(this);
        FarmersDelightApi.get().unregisterAddonBlockNamespace(NS);
        FarmersDelightApi.get().unregisterRecipeType(NS + ":example");
        FarmersDelightApi.get().unregisterCookingPotRecipe(NS + ":example_stew");
        FarmersDelightApi.get().unregisterCuttingBoardRecipe(NS + ":example_cut");
        CustomBuffRegistry.unregister(exampleBuff);
    }
    TemplateApiProbe.unregisterDebugExtension(debugExtension);
    debugExtension = null;
}
```

`DebugToolRegistry` 是静态注册表，活得比你的插件类加载器久，所以反注册不是可选项——留一条陈旧条目，就等于 让一个已经拆掉的 manager 一直可达。

## 重载与热卸载的三道防线

FarmersDelight、CraftEngine 以及建立在它们之上的附属，都会在自己的插件类加载器里留下大量后期绑定的引用： CraftEngine 方块行为、逐区块的方块实体、调度任务、事件 lambda。一旦 `/reload` 或者插件管理器关掉了类加载 器，这些引用就会在无法预测的时间点抛 `NoClassDefFoundError`。这件事没有办法做安全，所以项目的答案是**大声 拒绝**。一共三道机制，附属三道都应该装上。

### 1. JVM 级别的重载守卫

系统属性能挺过插件类加载器的重建，所以同一个 JVM 里的第二次 `onEnable` 是可以被识别并拒绝的。 FarmersDelight 用的是 `farmersdelight.enabled.in.this.jvm`，BrewinAndChewin 照抄了同样的做法：

```java
private static final String RELOAD_GUARD_PROPERTY = "brewinandchewin.enabled.in.this.jvm";

@Override
public void onEnable() {
    if (System.getProperty(RELOAD_GUARD_PROPERTY) != null) {
        getLogger().severe("PLEASE DO NOT /reload OR HOT-DISABLE Brewin' and Chewin'.");
        getLogger().severe("To apply config changes: /stop then start the server again.");
        getServer().getPluginManager().disablePlugin(this);
        return;
    }
    System.setProperty(RELOAD_GUARD_PROPERTY, "1");
    // ... real startup
}
```

属性名自己起。原版 `/reload` 是核心命令，监听器拦不住——这正是除了下面那道守卫之外还需要这一道的原因。

### 2. `PluginManagerGuard`：拒绝 PlugMan 一类的命令

`com.huidu.farmersdelight.api.util.PluginManagerGuard` 是一个开箱即用的 `Listener`，用你自己的插件名 （写在 `paper-plugin.yml` 里的那个）构造。它的公开接口面就这些：

```java
public final class PluginManagerGuard implements Listener {

    public PluginManagerGuard(String pluginName);

    @EventHandler(priority = EventPriority.LOWEST, ignoreCancelled = true)
    public void onPlayerCommand(PlayerCommandPreprocessEvent event);

    @EventHandler(priority = EventPriority.LOWEST, ignoreCancelled = true)
    public void onServerCommand(ServerCommandEvent event);
}
```

你唯一会碰的成员是构造器——那两个 handler 之所以是 public，是 Bukkit 事件系统的要求，不是让你去调的。其余 一切（命令名集合、动作词集合、匹配逻辑、拒绝提示）都是 private。类是 `final`，并且**不带任何** `@ApiStatus` 注解——这点和 `FarmersDelightApi`、`DebugToolRegistry` 相同；反正它既没有可继承的东西，也没有可 实现的东西。

`pluginName` 原样存一份用于拒绝提示，另外用 `Locale.ROOT` 转一次小写用于匹配。它没有判空——传 `null` 会在 构造器里抛 `NullPointerException`。老实用 `getName()`。

```java
getServer().getPluginManager().registerEvents(new PluginManagerGuard(getName()), this);
```

FDAddonTemplate 和 BrewinAndChewin 都装了它（ExpandedDelight 没装）。它以 `EventPriority.LOWEST` 且 `ignoreCancelled = true` 监听 `PlayerCommandPreprocessEvent` 和 `ServerCommandEvent`，当下面三条同时成立时 取消命令：

* 命令名（剥掉可能存在的 `namespace:` 前缀之后）属于 `plugman`、`plm`、`pluginmanager`、`plugmanx`、 `plmx`、`pluginsmanager`、`pl`；
* 第一个参数属于 `unload`、`reload`、`disable`、`enable`、`load`、`restart`、`stop`、`start`；
* 后面某个参数与你的插件名大小写不敏感地相等。

`info`、`list` 这类只读动作会被放行。命令发起者会收到一条提示，告诉他改用 `/stop` 重启。原版 `/reload` 不在覆盖范围内——那是上一道守卫的活。

### 3. `RequiredPluginWatchdog`：让运行时禁用逐级传导

FarmersDelight 自己装了 `CraftEngineWatchdogListener`：服务器还在跑的时候 CraftEngine 被禁用，它就把自己也关掉，而不是让每一个绑在 CraftEngine 上的任务狂抛异常。你的附属应该在下一层做同样的事，实现已经共享，不要自己再写一份：

```java
getServer().getPluginManager().registerEvents(new RequiredPluginWatchdog(this), this);
```

`new RequiredPluginWatchdog(this)` 监听模板的两个硬依赖 `FarmersDelight` 和 `CraftEngine`。若硬依赖不同，请显式传入完整的必需插件名称列表。可选联动插件应排除在外。

```java
new RequiredPluginWatchdog(this, "FarmersDelight", "CraftEngine", "YourOtherDependency");
```

依赖名与运行时插件名精确匹配。它有意忽略两种情况：正常关服（`isStopping()`），以及自身已经在禁用中。没有这两个判断，正常关服时它会误触发，而那时候所有插件本来就在关。它用 `MONITOR` 优先级，只观察和响应，从不修改事件。

### 4. 用 `AddonConfigBootstrap` 引导配置

把随包 `config.yml` 合并进服主已有文件，是每个附属都要重复的另一半。共享 helper 已经包好这层，你只需要提供策略：

```java
private final AddonConfigBootstrap config = new AddonConfigBootstrap(this);

// 在 saveDefaultConfig() 之后、读取任何配置值之前。
config.updateMainConfig(CONFIG_POLICY);

// 可编辑的 YAML 资源：缺失时安装随包副本，读不出来时返回 null。
YamlConfiguration coaster = config.loadYamlResource("coaster.yml");
```

`updateMainConfig` 在合并失败时返回 false，附属据此保留当前文件。控制台文案来自家族共享的 notices，所以你的附属读起来和别的插件一致。策略本身仍然归你：重命名、废弃项、注册表段都在构造策略的地方声明，自定义迁移（比如把某个段搬进独立文件）留在你自己的类里。

### 关于持久化状态的顺序问题

你的附属依赖 FarmersDelight，所以它**先于** FarmersDelight 和 CraftEngine 被禁用。如果你的附属要持久化 方块实体状态，就得在 `onDisable` 的最开头、类加载器还开着的时候把它冲刷或预序列化掉。BrewinAndChewin 的 `onDisable` 第一件事就是调用 `KegChunkListener.passivateLoadedChunks()`，原因正是 CraftEngine 序列化区块 发生在 BAC 已经消失之后，那时再进入酒桶的保存代码会以 "zip file closed" 失败。

## 接下来

* 入口类本身（`apiVersion`、`hasFeature`、`isAvailable`、`isFolia`、`consoleMessage`、`isDebugEnabled`、 `registerAddonBlockNamespace`）见 FarmersDelightApi 一页。
* 调度（`runAtLocation`、`runLaterAtLocation`、`runRepeating`、`ApiTask`）单独成页，包含 Folia 下每个回调 落在哪个线程。
* `/fd debugtools` 接入见调试工具一页。
* 配方、物品、方块、buff、事件、文本、配置辅助各有自己的章节。

## 相关页面

* [FarmersDelightApi 入口](farmersdelight-api.md)
* [事件](events.md)
* [配方包总览](recipes-overview.md)
* [调度](scheduling.md)
