
[简体中文](../zh-cn/getting-started.md)
# Getting Started

FarmersDelight is a Paper/Folia plugin built on CraftEngine. This guide uses FDAddonTemplate, a **separate Bukkit plugin** that requires FarmersDelight and calls its Java API in the same JVM. Plugins that only use FD for optional integrations can declare it as an optional dependency.

This page covers the build wiring, the manifest contract, what belongs in `onEnable`, and the lifecycle
guards every addon is expected to install.

## Building against the public API

Use `com.huidu.farmersdelight.api.**`. Other packages are internal. The advanced `api.compat.ce` integration references CraftEngine types and needs compatible CE classes on the compile classpath. The template targets Java 21, declares Paper and CraftEngine as `compileOnly`, and adds the FD API from `settings.gradle.kts`. Keep these dependencies out of your addon JAR.

### Choose the correct artifact

Run `./gradlew build` in the FD repository (`gradlew.bat build` on Windows). The following `build/libs/` names are examples for FD `1.1.0-beta.2`.

| Artifact | Task | Use |
| --- | --- | --- |
| `farmersdelight-1.1.0-beta.2.jar` | `shadowJar` | Install in the server's `plugins/` directory |
| `farmersdelight-plugin-1.1.0-beta.2-api.jar` | `apiJar` | API-only JAR for manual compilation |
| `farmersdelight-plugin-1.1.0-beta.2.jar` | `pluginJar` | API-only module used for Gradle substitution and Maven publication |

The module coordinate is `com.huidu.farmersdelight:farmersdelight-plugin:1.1.0-beta.2`. Install the runtime plugin only. Both API artifacts omit internal implementations.

### Build FDAddonTemplate

Each repository owns its `gradle/version.properties`. Set `version` to your addon's SemVer, independent of FD. Keep `version: '${version}'` in `paper-plugin.yml`. The script generates the version, build number, channel and short commit at build time. For a local numbered build, pass `-PbuildNumber=142`. Without a CI or explicit number the build reads `local`. Unavailable Git data reads `unknown`.

1. **Current workspace.** Place the FD source at `../FarmersDelight` or specify `-PfarmersDelightSource=../path/to/FarmersDelight`. Run `./gradlew build` in the template. The composite build takes the API version from the selected FD checkout when it has `gradle/version.properties`. Use the `1.1.0-beta.2` source tree to test that API.
2. **Standalone template.** Without a checkout, the template fetches the public commit in `farmersDelightRevision`, verifies the full SHA and includes that checkout. The current pin starts with `fb4301db`, an earlier `1.0.4` development build that already includes delivery receipts. `farmersDelightApiVersion` supplies the coordinate version for sources predating the version file. Keep these properties paired when changing the pin. This path also uses the selected checkout's `tools/addon_testkit.py` for `./gradlew addonCheck`.
3. **Offline or without Git.** Provide an extracted FD source tree using `-PfarmersDelightSource`. For `--offline`, cache the Gradle distribution, plugins and dependencies first. A new remote source fetch requires Git and network access.

The template checks [API revision and features](farmersdelight-api.md) during both `onLoad` and `onEnable`. It requires revision 4 or later and all three features `compat-ce`, `item-delivery-receipts` and `owned-addon-registrations`. The standalone build uses `fb4301db` for compilation. That revision lacks `owned-addon-registrations`, so the current template disables itself if that FD build is installed on the server. For runtime testing use an FD build that supplies all three features.

### Other FD-dependent addons

BrewinAndChewin, BarbequesDelight, CrabbersDelight, EndsDelight and FruitsDelight also prefer the selected FD source. Without a checkout, their scripts resolve the configured API version through Maven Local first, then a matching public Git source tag. Publish locally with `./gradlew publishToMavenLocal` from the matching FD sources. Override the target for a standalone compatibility check with `-PfarmersDelightApiVersion=<version>`. The Git path requires an existing tag. Use local sources or a local publication when testing an untagged prerelease. VillagersDelight has an optional runtime FD dependency and builds independently.

## paper-plugin.yml

Declare CraftEngine and FarmersDelight as required server dependencies in the template. This orders plugin loading. Wait for the warmup event before resolving CE items.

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

`join-classpath: true` means your plugin resolves the dependency's classes itself (direct imports,
`Class.forName`, or a bundled bridge doing so on its behalf). Optional integrations use the same section with
`required: false` — BrewinAndChewin lists `BreweryX` that way.

Set `folia-supported: true` only after checking region ownership and scheduling throughout your addon. FD provides `/fd reload all` and `/fd recipe book`. The template also includes `/fdaddon-discover`, a player-only example that can unlock its example recipe when discovery is enabled.

## onLoad

Probe the API, register behaviours and release resources before CraftEngine parses its configuration.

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

The template uses `api.compat.ce.ContentRegistration` before CE parses `blocks.yml`. Passing the owner lets FD identify and withdraw its registrations during shutdown. Release bundled resources before CE scans the namespace.

The two-argument `release(plugin, namespace)` installs missing files in a new or existing namespace. The
three-argument overload accepts `false` to skip an existing namespace while still installing a missing
namespace. Some earlier builds skipped both when passed `false`. Gate the call as above when the addon
setting disables automatic resource release entirely.

For an existing namespace, packs opt into [legacy buff icon migration](../../server-guide/en/migration.md#upgrading-buff-icons)
by bundling `META-INF/farmersdelight/buff-hud/<namespace>.properties` in the JAR. The manifest maps each icon name to the
SHA-256 of its old default PNG. FD updates an entry in `configuration/buff_hud.yml` only when the old fields and artwork
match and the installed new image matches the bundled file. Updating the configuration adds one to the returned file count.
Packs without a manifest only receive missing files.

## onEnable

The shape below is FDAddonTemplate's `onEnable`, trimmed to the lifecycle-relevant parts.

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

### Recipes must wait for CraftEngine items

`FarmersDelightItems.create(...)` returns `null` while CraftEngine has not finished its deferred item-load
pass, so runtime recipe registration cannot run at enable. Register it from a listener on FarmersDelight's
`FarmersDelightWarmupEvent`, which fires once CraftEngine has built its items — on the first boot and again
after every `/ce reload`. Do **not** use CraftEngine's own reload event: it fires before CE's items are built,
so any recipe naming a custom item is silently dropped. The same listener handles FarmersDelight's
`FarmersDelightReloadEvent` so `/fd reload all` re-syncs the addon:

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

Recipes registered through the api survive `/fd reload` — FarmersDelight keeps externally registered recipes
across a reload of its own recipe files.

## onDisable

Undo what you registered, guarding the api calls with `isAvailable()` again, and cancel every task handle:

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

`DebugToolRegistry` is a static registry that outlives your plugin classloader, so unregistering is not
optional — a stale entry keeps a torn-down manager reachable.

## Reload and unload guards

FarmersDelight, CraftEngine and any addon built on them all keep late-bound references into their own plugin
classloader: CraftEngine block behaviors, per-chunk block entities, scheduler tasks, event lambdas. When a
classloader is closed by `/reload` or a plugin manager, those references start throwing
`NoClassDefFoundError` at unpredictable times. There is no way to make that safe, so the project's answer is
to refuse the operation loudly. Three mechanisms exist, and an addon should adopt all three.

### 1. The JVM-lifetime reload guard

A system property survives plugin classloader recreation, so a second `onEnable` in the same JVM can be
detected and refused. FarmersDelight uses `farmersdelight.enabled.in.this.jvm`; BrewinAndChewin mirrors it:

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

Pick your own property name. Vanilla `/reload` is a core command and cannot be cancelled by a listener, which
is exactly why this guard is needed in addition to the next one.

### 2. `PluginManagerGuard` — refuse PlugMan-style commands

`com.huidu.farmersdelight.api.util.PluginManagerGuard` is a ready-made `Listener` you register with your own
plugin name (as it appears in `paper-plugin.yml`). The whole public surface:

```java
public final class PluginManagerGuard implements Listener {

    public PluginManagerGuard(String pluginName);

    @EventHandler(priority = EventPriority.LOWEST, ignoreCancelled = true)
    public void onPlayerCommand(PlayerCommandPreprocessEvent event);

    @EventHandler(priority = EventPriority.LOWEST, ignoreCancelled = true)
    public void onServerCommand(ServerCommandEvent event);
}
```

The constructor is the only member you touch — the two handlers are public because Bukkit's event system
requires it, not because you call them. Everything else (the command-name set, the verb set, the matcher, the
refusal message) is private. The class is `final` and carries **no** `@ApiStatus` annotation of any kind,
like `FarmersDelightApi` and `DebugToolRegistry`; there is nothing to extend anyway, and nothing
to implement.

`pluginName` is stored as given for the refusal message and lowercased once with `Locale.ROOT` for matching.
It is not null-checked — passing `null` throws `NullPointerException` from the constructor. Use `getName()`.

```java
getServer().getPluginManager().registerEvents(new PluginManagerGuard(getName()), this);
```

Both FDAddonTemplate and BrewinAndChewin install it (ExpandedDelight does not). It listens on
`PlayerCommandPreprocessEvent` and `ServerCommandEvent` at `EventPriority.LOWEST` with
`ignoreCancelled = true`, and cancels the command when all three of these hold:

- the command name (after stripping any `namespace:` prefix) is one of `plugman`, `plm`, `pluginmanager`,
  `plugmanx`, `plmx`, `pluginsmanager`, `pl`;
- the first argument is one of `unload`, `reload`, `disable`, `enable`, `load`, `restart`, `stop`, `start`;
- some later argument equals your plugin name, case-insensitively.

Read-only verbs such as `info` and `list` pass through. The sender gets a message telling them to `/stop` and
restart instead. Vanilla `/reload` is not covered — that is the previous guard's job.

### 3. `RequiredPluginWatchdog` — cascade a runtime disable

FarmersDelight itself installs a `CraftEngineWatchdogListener`: if CraftEngine is disabled while the server
keeps running, FarmersDelight disables itself rather than throwing from every CraftEngine-bound task. Your
addon should do the same one level down, and the shared implementation already does it — do not write your own
copy:

```java
getServer().getPluginManager().registerEvents(new RequiredPluginWatchdog(this), this);
```

`new RequiredPluginWatchdog(this)` watches the template's two required dependencies, `FarmersDelight` and `CraftEngine`. Pass the full list of required plugin names if it differs. Leave optional integrations out of this list.

```java
new RequiredPluginWatchdog(this, "FarmersDelight", "CraftEngine", "YourOtherDependency");
```

The dependency's name is matched exactly against the runtime plugin name. The watchdog ignores two cases on
purpose: a normal server stop (`isStopping()`), and an addon that is already being disabled. Without those
guards it would fire during every shutdown, where all plugins are going down anyway. It observes and reacts at
`MONITOR` priority and never modifies the event.

### 4. Bootstrap your config with `AddonConfigBootstrap`

Merging the bundled `config.yml` into an operator's existing file is the other piece every addon repeats. The
shared helper wraps it, so you supply only the policy:

```java
private final AddonConfigBootstrap config = new AddonConfigBootstrap(this);

// After saveDefaultConfig(), before reading any config value.
config.updateMainConfig(CONFIG_POLICY);

// An editable YAML resource: installs the bundled copy when absent, returns null when unreadable.
YamlConfiguration coaster = config.loadYamlResource("coaster.yml");
```

`updateMainConfig` returns false when the merge failed, so the addon can keep its current file. The console
lines come from the family's shared notices, which means your addon reads like every other one. The policy
itself is still yours: renames, retirements and registry sections are declared where you build it, and a custom
migration (such as moving a section into its own file) stays in your class.

### Ordering note for state you persist

Your addon disables **before** FarmersDelight and CraftEngine, because it depends on them. If your addon
persists block-entity state, flush or pre-serialize it at the top of `onDisable`, while your classloader is
still open. BrewinAndChewin calls `KegChunkListener.passivateLoadedChunks()` first thing in `onDisable`
precisely because CraftEngine serializes chunks after BAC is already gone, and re-entering keg code at that
point fails with "zip file closed".

## Where to go next

- The entry point itself — `apiVersion`, `hasFeature`, `isAvailable`, `isFolia`, `consoleMessage`,
  `isDebugEnabled`, `registerAddonBlockNamespace` — is documented in the FarmersDelightApi page.
- Scheduling (`runAtLocation`, `runLaterAtLocation`, `runRepeating`, `ApiTask`) has its own page, including
  which thread each callback arrives on under Folia.
- `/fd debugtools` integration is documented in the Debug Tools page.
- Recipes, items, blocks, buffs, events, text and config helpers are covered by their own sections.

## Related pages

* [FarmersDelightApi entry point](farmersdelight-api.md)
* [Events](events.md)
* [The recipe package](recipes-overview.md)
* [Scheduling](scheduling.md)
