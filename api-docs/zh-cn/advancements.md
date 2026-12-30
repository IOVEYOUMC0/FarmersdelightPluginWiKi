---
description: 包名：com.huidu.farmersdelight.api.advancement
icon: calendar-check
---

[English](../en/advancements.md)

# 进度

| 类型                           | 形态                   | `@ApiStatus`     |
| ---------------------------- | -------------------- | ---------------- |
| `FarmersDelightAdvancements` | 静态门面，`final`，私有构造    | 无 |
| `AdvancementAvailability` | 可用性枚举 | 无 |
| `AdvancementTree`            | 流式构建器，`final`，包级私有构造 | 无                |

面向附属插件的稳定接口，封装 FarmersDelight 对 UltimateAdvancementAPI（UAA）的接入。两类用途：

1. 按 id 授予 / 撤销 / 查询 **FarmersDelight 自带**的进度。
2. 用纯数据注册**你自己的进度标签页**，然后用带 `tabId` 前缀的重载去授予和查询。

**没有任何 UAA 类型跨过这条边界。** 构建器和定义对象只引用 Bukkit 与 `java` 类型，所以即使服务器没装 UAA，你的 附属插件也能正常编译和加载。绑定 UAA 的构建由 FarmersDelight 在之后完成，并会在 `/fd reload` 时重建。

{% hint style="danger" %}
`AdvancementTree` 的构造是包级私有的 —— 只能通过 `FarmersDelightAdvancements.tree(String)` 获取，不能 `new`。
{% endhint %}

## 可用性

```java
public static AdvancementAvailability availability();
public static boolean isAvailable();
```

`isAvailable()` 等价于 `availability() == AdvancementAvailability.AVAILABLE`。FD 必须可用、`advancements.enabled` 已开启，且 UAAPI 已启用。
其他返回值为 `PLUGIN_UNAVAILABLE`、`DISABLED_BY_CONFIG` 或 `API_NOT_INSTALLED`。缺少自动布局时仍可注册进度页，`API_PATCH_MISSING` 仅为兼容旧附属保留。
不可用时，`has` 和 `register()` 返回 `false`，授予、撤销和展示操作会跳过。附属可以用 `logName()` 记录原因。

```java
var state = FarmersDelightAdvancements.availability();
if (state != AdvancementAvailability.AVAILABLE) {
    log.info("Advancements unavailable (" + state.logName() + ")");
    return false;
}
```

### CE 内容包与布局

在 `configuration/` 下的 YAML 中用 `farmersdelight_advancements` 根键声明进度树，保留 `farmersdelight_` 前缀。命名空间默认取 `pack.yml` 的 `namespace`。一个包提供多棵树时，用 `farmersdelight_advancements#<命名空间>:` 分别指定。节点可选填 `experience: <数值>`，默认不发经验。

内置页、CE 内容包和 Java `AdvancementTree` 都按当前 UAAPI 的能力选择布局。

* 支持自动布局时，FD 按筛选后保留的父子关系重新排列整棵树。手动填写 `x`、`y` 也会重新排版。
* 缺少自动布局接口时，FD 使用声明坐标。CE 未填的坐标默认为 `0`。为避免节点重叠，建议为每个节点提供一组不同的坐标。
* CE 和 Java 附属的两个坐标分别校验。负数、`NaN` 和正负无穷大都会转换为 `0`，另一轴的合法值保留。

## FarmersDelight 自带标签页

```java
public static void    award(Player player, String advancementId);
public static void    awardCriteria(Player player, String advancementId, String criterion);
public static void    revoke(Player player, String advancementId);
public static boolean has(Player player, String advancementId);
public static void    showFarmersDelightTab(Player player);
```

`advancementId` 使用裸 id，无需命名空间或标签页前缀。内置页共声明 21 个节点，实际显示的节点受配置和已加载内容影响。

* 根节点为 `root`。
* 烹饪分支包括 `place_campfire`、`use_skillet`、`place_skillet`、`place_cooking_pot`、`eat_nourishing_food`、`place_feast`、`master_chef`。
* 农耕分支包括 `get_fd_seed`、`get_mushroom_colony`、`plant_rice`、`plant_all_crops`、`harvest_ropelogged_tomato`、`hit_raider_with_rotten_tomato`。
* 小刀与收获分支包括 `craft_knife`、`get_ham`、`harvest_straw`、`use_cutting_board`、`obtain_netherite_knife`、`place_organic_compost`、`get_rich_soil`。

以下两个进度各自包含多个任务。

* `master_chef`——它的 criterion 是 27 个 FarmersDelight 菜品物品名（`mixed_salad`、`cooked_rice`、 `beef_stew`……`gleaming_salad`），吃掉对应菜品各授予一项。
* `plant_all_crops`——它的 criterion 是 19 个作物名（`wheat`、`beetroot`、`carrot`、`potato`、`cabbage`、 `tomato`、`onion`、`rice`、`melon`、`pumpkin`、`sweet_berries`、`sugar_cane`、`kelp`、`cocoa`、 `nether_wart`、`chorus_flower`、`brown_mushroom`、`red_mushroom`、`glow_berries`），种下对应作物各授予 一项。正是它那些原版子任务保证了：无论 FarmersDelight 的作物出什么事，它始终可获得。

这一点关系到下面两条规则：按 id 授予时，这**两个**都会展开成各自的全部子任务；要单独授予其中一项，都得用 `awardCriteria`。

授予任何非 root 进度时会先自动补授标签页的 root，避免玩家出现悬空节点。

按 id 授予**多任务**进度会把它的**所有**子任务一并授予。只想授予单个子任务时用 `awardCriteria`。

未知的 `advancementId` 会被忽略；只有在 FarmersDelight 开启调试模式时才会记录日志。

## 构建附属标签页

```java
public static AdvancementTree tree(String tabId);
public static void            unregister(String tabId);
```

`tree(tabId)` 创建构建器。请使用附属独有的 `tabId`，`farmersdelight` 已保留。项目分支支持替换 FD 管理的同名页。缺少自动布局接口时，重复注册已加载的同名页会返回 `false`，原页保持不变。附属停用时请在 `onDisable` 中调用 `unregister(tabId)` 移除自己的定义及页面。

### 构建器

```java
public AdvancementTree root(String id, ItemStack icon, String title, String description, String background);

public AdvancementTree advancement(String id, String parentId, ItemStack icon, String title,
                                   String description, String frame, float x, float y);

public AdvancementTree multiTask(String id, String parentId, ItemStack icon, String title,
                                 String description, String frame, float x, float y, List<String> criteria);

public AdvancementTree requires(String advancementId, String... craftEngineIds);
public AdvancementTree requiresCriterion(String advancementId, String criterion, String... craftEngineIds);

public AdvancementTree experience(String advancementId, int experience);

public boolean register();
```

* 每棵树声明一个 `root`，默认坐标为 `(0, 0)`，边框为 `task`。自动布局会重新计算根节点位置。`background` 是贴图路径，传 `null` 使用默认值。
* `frame` 取 `"task"`、`"goal"`、`"challenge"` 之一。
* `x` / `y` 是 `float` 网格坐标 —— 直接传 int 字面量没问题，会自动加宽。
* `multiTask` 在所有具名 criterion 都被授予后完成。
* `experience` 声明达成时发放的经验，对应原模组的 `rewards.experience`（例如 BAC 的 `cook_fiery_fondue` 50、
  `crafting_problem` 100、`chef_of_the_ages` 100）。进度完成时发一次；多任务进度在所有 criterion 集齐时发一次，
  用 `awardCriteria` 部分授予不发；传 0 或负数取消声明。CE 内容包的进度段里也可以写 `experience: <数值>`。
  经验是进度定义自己的属性：Java 附属用 `AdvancementTree#experience(id, amount)`，CE 内容包的进度条目写
  `experience: <数值>`。没有声明经验的进度不发经验（FD 自带页里 `master_chef` 200、`obtain_netherite_knife` 200、
  `plant_all_crops` 100 就是在各自的 node 声明上写的）。实现上 FD 是覆写 UAAPI 上游就有的
  `Advancement#giveReward(Player)` 来发经验（并通过调度器切到玩家自己的线程），没有给 UAAPI 增加新 API；直接用
  UAAPI 的第三方插件也用同一个钩子。
* `register()` 在没有 root、FarmersDelight 不可用、或构建失败时返回 `false`；被接受时返回 `true` —— 注意"被接受" 包含进度系统尚未就绪的情况：此时定义会被保存下来，等系统就绪后再构建标签页。

### 翻译键

标题和描述是客户端翻译键，由客户端资源包解析；也可以直接写字面文本，客户端在键未知时会原样渲染。两个附属插件都 采用 `<tab-id>.advancement.<id>` 与 `<tab-id>.advancement.<id>.desc` 的约定。记得往你的 lang 文件里加上对应条目， 否则键名会被原样显示。

### 聊天公告

项目的 UAAPI 分支按原版格式发送达成公告。客户端本地化 `chat.type.advancement.task` / `.goal` / `.challenge`，标题放在方括号里，
方括号取边框色（`task`、`goal` 绿，`challenge` 深紫）。悬停框是「标题 + 换行 + 描述」，标题只出现一次；组件式显示的
悬停文字同样带边框色。

颜色优先取组件或文本自带的颜色：资源包语言文件里写的 `§` 颜色会覆盖默认边框色，例如
`"crabbersdelight.advancement.get_pearl": "§6金色的名字"`——同一条名称也是进度界面渲染的内容，两处显示同一个颜色。

### 组件标题

附属向 `AdvancementTree` 传入字符串即可。FD 会检测 UAAPI 的组件构造器。缺少该构造器时，FD 从资源包的 `en_us.json` 读取英文标题和描述，未找到时保留原键。公告由已安装的 UAAPI 构建生成。项目分支支持
`new AdvancementDisplay(icon, BaseComponent title, BaseComponent description, frame, showToast, announceChat, x, y)`。
组件显示模式下进度界面、弹框与聊天公告都由客户端按自己的语言渲染，组件自带的样式会保留（公告的方括号仍取边框色）。
组件自身没有颜色时由 API 补上边框色（与文本构造器的 `defaultColor` 一致），所以进度界面标题会随
`task` / `goal` / `challenge` 上色；组件自带的颜色或翻译文本里的 `§` 优先。FarmersDelight 本体就是这样用的，
不需要自定义显示子类。

### 一棵真实的树

摘自 BrewinAndChewin 的 `BrewinAdvancements`：

```java
import com.huidu.farmersdelight.api.advancement.AdvancementTree;
import com.huidu.farmersdelight.api.advancement.FarmersDelightAdvancements;

public static final String TAB_ID = "brewinandchewin";

AdvancementTree tree = FarmersDelightAdvancements.tree(TAB_ID)
        .root(ROOT, icon("brewinandchewin:beer", Material.HONEY_BOTTLE),
                prefix(ROOT), prefix(ROOT) + ".desc",
                "minecraft:textures/block/spruce_planks.png")
        .advancement(PLACE_KEG, ROOT,
                icon("brewinandchewin:keg", Material.BARREL),
                prefix(PLACE_KEG), prefix(PLACE_KEG) + ".desc", "task", 1, 0)
        .advancement(BREW_DRINK, PLACE_KEG,
                icon("brewinandchewin:vodka", Material.POTION),
                prefix(BREW_DRINK), prefix(BREW_DRINK) + ".desc", "task", 2, 0)
        .multiTask(CRAFTING_PROBLEM, BREW_DRINK,
                icon("brewinandchewin:steel_toe_stout", Material.POTION),
                prefix(CRAFTING_PROBLEM), prefix(CRAFTING_PROBLEM) + ".desc",
                "challenge", 3, 0, CRAFTING_PROBLEM_DRINKS)
        // 可选：达成时发放的经验，对应原模组的 rewards.experience。
        // 可以写在链式调用的任何位置，register() 时才生效；id 必须是这棵树里声明过的。
        .experience(CRAFTING_PROBLEM, 100);

boolean ok = tree.register();

private static String prefix(String key) {
    return "brewinandchewin.advancement." + key;
}
```

两个附属插件用的图标辅助方法都会在 CraftEngine id 解析不出来时回落到原版 `Material`，值得照抄，因为服主可能已经 把那件物品从资源包里删掉了：

```java
import com.huidu.farmersdelight.api.item.FarmersDelightItems;

private static ItemStack icon(String ceId, Material fallback) {
    ItemStack stack = ceId == null ? null : FarmersDelightItems.create(ceId);
    return stack != null && !stack.getType().isAir() ? stack : new ItemStack(fallback);
}
```

## 内容依赖声明

要解决的问题是：服主把某件物品从 CraftEngine 资源包里删掉后，只能靠这件物品达成的进度就永远挂在标签页上、再也拿 不到。

```java
public AdvancementTree requires(String advancementId, String... craftEngineIds);
public AdvancementTree requiresCriterion(String advancementId, String criterion, String... craftEngineIds);
```

`requires` 声明某个进度依赖哪些 CraftEngine 内容。当列出的 id **全部**从 CraftEngine 配置中消失时，该进度不会被 构建进标签页，它的子节点会被重新挂到最近的存活祖先上。列表中任意一个 id 仍以物品**或**方块的形式加载着，依赖即 满足。

`requiresCriterion` 对多任务进度的单个 criterion 做同样的事：当它的 id 全部消失时，这个 criterion 会被丢弃，剩下 的仍能完成该进度。没有这层声明的话，删掉一件物品就会让该进度永远差一个子任务。

这两个声明的行为：

* 两者都是可选、叠加式的。没有声明依赖的进度或 criterion 始终展示，这也是你完全不调用这两个方法时的行为。
* 只有当某个 id 缺失就真的不可能达成时，它才属于这份列表；声明过头会把仍然能玩的内容藏起来。
* 对同一个进度再次调用 `requires` 是**替换**上一份列表。
* 根节点始终保留。为它声明非空的 `requires` 后，FD 不再自动授予根节点。附属可以在满足条件时主动授予。
* 如果某个进度的所有 criterion 都会被丢弃，则改为保留完整列表（一个 criterion 都没有的进度无法注册），并记录一条 警告。
* 变长参数里混进 `null` 或空白会被过滤掉，不会破坏注册。
* 最终决定权在服主：FarmersDelight `config.yml` 里的 `auto-disable-missing` 可以整体关闭该机制，`force-enable` / `force-disable` 列表（条目写成进度 id 或 `tabId:id` 均可）可以覆盖单条决策。

BrewinAndChewin 的声明同时演示了"整类"和"criterion 一对一"两种写法：

```java
tree.requires(PLACE_KEG, BrewinConstants.BLOCK_KEG)
        .requires(BREW_DRINK, FERMENTED_DRINKS.toArray(new String[0]))
        .requires(CRAFTING_PROBLEM, namespaced(CRAFTING_PROBLEM_DRINKS));

for (String drink : CRAFTING_PROBLEM_DRINKS) {
    tree.requiresCriterion(CRAFTING_PROBLEM, drink, NAMESPACE + drink);
}
```

代表整类的列表只有在这一类全没了时才消失，而每个 criterion 只绑定它自己那一件物品。

## 在附属标签页上授予

```java
public static void    award(String tabId, Player player, String advancementId);
public static void    awardCriteria(String tabId, Player player, String advancementId, String criterion);
public static void    revoke(String tabId, Player player, String advancementId);
public static boolean has(String tabId, Player player, String advancementId);
public static void    showTab(String tabId, Player player);
```

根节点没有声明内容依赖时，授予其他节点会先补授根节点。按 id 授予多任务进度会授予它的全部子任务，未知 id 会被忽略。对多任务 id 调用 `revoke` 会撤销全部子任务，根节点保持不变。

这五个方法都会先解析出已构建的标签页，标签页当前未加载时全部空操作 —— 包括 `register()` 已返回 `true` 但进度系统 尚未就绪的那段窗口，以及系统处于下线状态的那段窗口。在这些窗口里发出的授予会被静默丢弃，所以请让授予由玩法事件 驱动，而不是写在启动流程里。

两个附属插件都做了包装，免得调用处到处重复标签页 id：

```java
public static void award(Player player, String advancementId) {
    FarmersDelightAdvancements.award(TAB_ID, player, advancementId);
}

public static void awardCriterion(Player player, String advancementId, String criterion) {
    FarmersDelightAdvancements.awardCriteria(TAB_ID, player, advancementId, criterion);
}

public static boolean has(Player player, String advancementId) {
    return FarmersDelightAdvancements.has(TAB_ID, player, advancementId);
}
```

## 生命周期与重载

你注册的定义会一直保留。真正的 UAA 标签页只在进度系统就绪期间构建 —— 即 CraftEngine 物品加载完成且 UAA 已启用之后 —— 系统下线时销毁，回来时重建。

重建后，FD 会向进度数据已加载的在线玩家重新展示标签页。其他玩家等数据加载完成后再同步。只有未声明内容依赖的根节点会在同步时自动授予。

对附属插件而言，实践上就是：

* 在 `onEnable` 里、FarmersDelight 就绪之后调用一次 `register()`。`/fd reload` 时不需要重新注册。
* 在 `onDisable` 里调用 `unregister(tabId)`。

## 线程模型

授予、撤销和查询会在调用线程上执行。Folia 上的 `showFarmersDelightTab` 和 `showTab` 会将展示操作调度到目标玩家所属区域。

{% hint style="warning" %}
涉及玩家状态的调用请在 Paper 主线程或 Folia 目标玩家所属区域线程执行。请等玩家数据加载完成后再授予进度。底层授予失败时，调用方可能收不到异常。
{% endhint %}

## 相关页面

* [物品](items.md)
* [配方发现](recipe-discovery.md)
* [快速上手](getting-started.md)

## 直接接入 UAAPI 核销奖励

Folia 分支的 `UltimateAdvancementAPI.claimReward(advancement, uuid, callback)` 供直接接入 UAAPI 的附属使用，FD 门面不提供此方法。旧 `unsetUnredeemed` 成功只表示核销。付款前须满足 `result.hasResult() && result.getResult().giveRewards()`。Folia 回调在全局调度器执行，转到接收者属主后还须按 `teamId()` 重验当前队伍和完成状态。`claimId()` 只标识本次核销，数据库核销无法保证外部副作用恰好执行一次。

迁队与新建队伍按玩家排队执行。事件监听器应异步处理后续请求，避免在回调里同步等待同一玩家的下一次迁队。自动领取时，连接或队伍已变更会让奖励留在原队。

多任务进度以使父项完成的那次子任务更新为准。重复写入相同进度不会改变父项的奖励许可。覆写 `reloadTasks` 时，调用 `super.reloadTasks(team, player, false)` 可让父项静默完成，子项仍按自己的许可结算。传入 `true` 不能为静默的子项开启父项奖励。若覆写方法不调用父类实现，默认父项发放流程不会执行。

使用该分支的 SQLite 后端时，建队需要 SQLite 3.35 或更新版本。迁队更新影响零行时，只有用同一连接查到玩家已在目标队伍，才会确认迁队成功。

停用时会拒绝新的数据库请求。等待已接收请求的预算为一秒，超时后仍由最后一个操作在读写与重试完成后关闭连接。取消返回的异步结果不会取消底层 SQL 操作。
