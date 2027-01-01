---
icon: sliders
---

[English](../en/first-config.md)

# 首要配置项

## 第一次安装先试什么

1. 安装 CraftEngine 和 FarmersDelight，完整启动服务器。默认配置即可游玩。进服执行 `/fd recipe`，再手持一根胡萝卜执行 `/fd info` 查看用途。
2. 进入 `plugins/FarmersDelight/`，备份准备编辑的文件。先选一个功能试改，其他项保留默认值。
3. 例如要开配方搜索，找到 `config.yml` 里的 `recipe-search:`，把它下面的 `enabled: false` 改为 `enabled: true`。管理员执行 `/fd reload config`，玩家再试 `/fd recipe search board carrot`。随包砧板配方里可以找到野胡萝卜。

下表用点表示层级。例如 `recipe-search.enabled` 在文件里占两行。**直接修改已有键**，不要把整段示例再粘到文件末尾。缩进用空格，开关写成不带引号的 `true` 或 `false`，标签引用要加引号，如 `"#c:vegetables"`。

## 常用开关速查

以下路径都在 `config.yml`。修改后执行 `/fd reload config` 并重新打开菜单。开启模块后入口仍受[权限和配方解锁](commands.md)限制。

| 想让玩家做什么 | 配置路径 | 初始值 | 怎么试 |
| --- | --- | --- | --- |
| 搜名字或手里的食材 | `recipe-search.enabled` | 关 | 手持原料执行 `/fd recipe hand pot` |
| 收藏并记录最近浏览 | `recipe-favorites.enabled` | 关 | 右键厨锅或砧板配方 |
| 按玩家逐步解锁配方书 | `recipes.discovery.enabled` | 关 | 获取对应原料后再查看配方书 |
| 浏览图鉴、记录品尝 | `food-collection.enabled` | 关 | 执行 `/fd collection`，默认记录品尝次数 |
| 按效果查食物 | `food-effects-browser.enabled` | 开 | `/fd effects` |
| 规划多份成品 | `recipe-planner.enabled` | 关 | `/fd recipe plan pot beef_stew 8` |
| 追踪还缺哪些材料 | `recipe-tracking.enabled` | 关 | `/fd track pot beef_stew` 后执行 `/fd track show` |
| 保护改名或附魔物品 | `ingredient-protection.enabled` | 关 | 用改名原料测试自动填锅，手动放入不受影响 |
| 潜行检查作物 | `crop-inspection.enabled` | 关 | 主手持木棍，潜行右键支持的作物 |
| 查看厨锅状态 | `station-inspection.enabled` | 开 | 空手对准厨锅执行 `/fd info` |
| 让锅上方显示进度 | `cooking-pot.progress-display.enabled` | 关 | 靠近并对准正在烹饪的厨锅 |

旧配置缺少 `cooking-pot.progress-display.enabled` 时，厨锅上方的进度浮字保持关闭。已有配置中显式设置的 `true` 或 `false` 会继续生效。

## 该改哪份文件

| 要调整的内容 | 文件 | 如何应用 |
| --- | --- | --- |
| 玩法、工作站、热源、漏斗 | `config.yml` | `/fd reload config` |
| Buff 行为、顶部图标、周身粒子 | `buff-config.yml` | `/fd reload config` |
| 完整玩法统计 | `statistics.yml` | `/fd reload config` |
| 村民交易、草秆进度、砧板物品位置 | 分别使用 `world-data.yml`、`drops.yml`、`display-overrides.yml` | `/fd reload config` |
| 菜单布局与按钮 | `gui.yml` | `/fd reload gui` |
| 玩家提示和翻译 | `lang/*.yml` | `/fd reload lang` |
| 控制台语言 | `config.yml` 的 `language` | `/fd reload all` |
| 厨锅、砧板配方与特殊卡片 | `recipes/*.yml` | `/fd reload recipes` |
| 通用标签成员 | `common-tags.yml` | `/fd reload tags`，原版注册表需重启 |
| 进度页显示规则 | `config.yml` 的 `advancements` | 先 `/fd reload config`，冷却结束再用 `/fd reload advancements` |
| 原版标签导出、附魔定义、伤害类型 | `config.yml` 和 `damage-types.yml` | 完整重启 |

`/fd reload` 默认执行 `config`，管理员权限为 `farmersdelight.admin`。等本次完成再执行下一次，默认冷却 2 秒。换 JAR 必须先停服。CraftEngine 内容和资源包按[故障排查](troubleshooting.md)单独处理，避免使用服务器的 `/reload`。

**从旧版升级**时保留原文件。插件会补充缺失的普通设置和相关说明，已有键的排列和备注可能与新模板不同。用键名查找即可，无需为了更新注释删除旧文件。已有配方文件默认保留删除过的条目。`recipes.merge-missing-bundled: true` 会把缺失的内置 ID 一并补回，包含服主主动删除的条目。

## 控制台 / 日志语言

```yaml
language: ''
```

留空会先匹配 CraftEngine 的语言，再尝试 JVM 系统语言，最后回退到 `zh_cn` 或其他已加载语言。也可直接填 `zh_cn` 或 `en_us`。它用于日志、控制台和没有玩家上下文的消息。玩家界面与聊天优先使用各自客户端语言。修改这个键后用 `/fd reload all`。

## Buff 图标与药水粒子

编辑 `plugins/FarmersDelight/buff-config.yml`。总开关 `enabled`、`display` 和 `particles` 是三个平级的顶层配置项。
关闭总开关会停用舒适、滋养、FD 公共授予和存取。附属仍可独立施加效果，例如饮酒作乐的饮用效果由其自身的 `booze-effects.enabled` 控制。

升级时 FD 会迁移旧 `config.yml` 里的 `buff` 段。把下面的设置合并到现有配置，执行 `/fd reload config` 即可生效。

```yaml
enabled: true
display:
  enabled: true
  backend: icon_hud
  hud-max-icons: 8
  background:
    icon-opacity: 100
    color: '#414144'
    border-color: '#29292C'
    rail: true
    bossbar-color: WHITE
  overflow:
    mode: rotating
    fixed-icons: 4
    rotation-interval-ticks: 80
    show-count: true
particles:
  enabled: true
  interval-ticks: 5
  hide-when-invisible: true
```

默认的 `icon_hud` 按玩家选择显示方式。当前连接已与 CE 的基岩版扩展完成握手时，FD 用纯文字显示效果，原生 BossBar 显示同一行中最低的剩余时长比例。未握手或旧版 CE 无法报告握手时，仍显示图标。显式选择 `bossbar` 会沿用原有通道和布局。

图标模式默认每条 BossBar 最多显示 8 个图标，需要玩家加载新版 CraftEngine 资源包。超过 8 个时，
前 4 个固定，其余每 80 tick（正常服速下 4 秒）换一页。`+N` 表示当前页没显示的数量。
想固定显示前 8 个可选 `display.overflow.mode: compact`，想多行同时显示可选 `multiple_rows`。
旧服保留已有的后端和每行上限。已有 `hud-max-icons: 6` 的服务器若想每行显示 8 个，请手动改为 `8`。

`display.background` 分开控制图标底框和整行底带。根据谁负责绘制来选择设置。

| 需求 | 设置 |
| --- | --- |
| 淡化或隐藏图标底框 | `icon-opacity` 可选 `0`、`25`、`50`、`75`、`100`。设为 `0` 时仍可显示图标、进度、时间和等级 |
| 区分有害效果 | 在 `background` 下加 `harmful-border-color: '#C95454'`。其余类别沿用 `border-color` |
| 让 FD 绘制图标，复用透明 BossBar | 如果玩家加载的资源包已经把黄色 BossBar 设为透明，设 `rail: false` 和 `bossbar-color: YELLOW`。换成服主实际预留的颜色 |

没有透明材质时请保留 `rail: true` 遮住原版底条。FD 不替换原版材质。资源包对特定颜色的替换会影响所有同色 BossBar。
更新同批插件后，开启自动补全的模块会迁移匹配的旧默认图标。旧图自带的底框不受透明度设置影响。
若仍看到旧框，请按[图标升级说明](migration.md#buff-图标升级)核对保留项，重新生成并分发资源包。

让其他 HUD 插件接管时，安装 PlaceholderAPI，保持两个 `enabled` 开关开启，将 `display.backend` 改为
`external`（别名有 `betterhud`、`mythichud` 和 `custom-nameplates`）。FD 会停止绘制自己的条。先在外部插件中用 `%farmersdelight_buff_hud%` 显示纯文本，
用 `%farmersdelight_buff_hud_count%` 判断总数为零时隐藏。使用原有的 `display.channels` 和 `display.layout-mode` 时选 `bossbar`。
设置 `display.enabled: false` 可以隐藏 HUD 并保留粒子。设置 `particles.enabled: false` 只关闭 FD 的周身粒子，
不影响原版药水粒子和附属技能自身的提示。

每位玩家每隔 `interval-ticks`（整数 1–1200，默认 5）从可显示粒子的 Buff 中抽取一个，再按该效果的概率决定是否生成。
每次最多生成一个粒子，多个 Buff 共用这个上限。死亡和旁观玩家不发粒子，隐身玩家默认也不发。
舒适与滋养默认隐藏粒子。饮酒作乐用金色与四档红色的原版药水粒子分别模拟微醺与狂醉。

例如，想让舒适被抽中后有 50% 的概率显示粒子，同时隐藏微醺粒子，就把下面的 `buffs` 合并到已有的
`particles` 段。使用完整 ID，`#RRGGBB` 颜色要加引号，`chance` 取值为 0 到 1。

```yaml
particles:
  buffs:
    farmersdelight:comfort:
      enabled: true
      color: '#DDF3F5'
      chance: 0.5
    brewinandchewin:tipsy:
      enabled: false
```

图标、BetterHud、MythicHUD、Custom-Nameplates 接入示例和粒子默认值详见[自定义 Buff](../../api-docs/zh-cn/buffs.md)。

## 滋养与舒适的触发方式

```yaml
events:
  - on: consume
    functions:
      - type: farmersdelight:nourishment
        duration: 180
```

食物与 Buff 的关联现在写在对应物品的 CraftEngine 配置中。使用 `farmersdelight:nourishment` 或
`farmersdelight:comfort` 作为 `on: consume` 函数，`duration` 单位为秒。内置关联位于
`plugins/CraftEngine/resources/farmersdelight/configuration/items.yml`。全局 Buff 显示、持久化和舒适回血参数位于
`plugins/FarmersDelight/buff-config.yml`。

## 漏斗交互

```yaml
hopper-interactions:
  enabled: true
```

漏斗 ↔ 工作站桥接的总开关（烹饪锅、砧板、煎锅）。如果漏斗和你别的插件打架，**先把这个总开关关掉**隔离问题，再重新开启
并调各工作站自己的 `allow-hopper: true/false`（在 `config.yml` 里）。

默认漏斗只传递下方热源的热量，单放漏斗无法加热。旧版 `heat-sources.entries` 保持整表默认时会自动迁移。自定义过规则表的服主如需相同行为，请在漏斗规则内同时写明 `heat-source: false` 和 `conductor: true`。

CrabbersDelight 的蟹笼和蚯蚓箱使用原生漏斗容器，不受上面的 FD 工作站开关控制。上方朝下的漏斗输入鱼饵/堆肥，下方漏斗抽取产物；数量与冷却遵循服务端配置（默认每次 1 个、8 tick），红石锁定和库存移动事件生效。钓具箱家具不支持漏斗。

## 烹饪经验与 CE 技能来源

默认 `mode: vanilla` 在玩家从厨锅成品输出槽成功取餐后放出原版经验球。要改发职业经验，在 `config.yml` 顶层编辑 `experience-reward`。要奖励破坏成熟作物或食用指定食物，在对应的 CE 定义中使用 `leveler_exp` 函数。

[职业经验与技能经验](profession-xp.md) 提供 AuraSkills、Jobs Reborn 和 MMOCore 的完整配置片段、五种模式、重载命令及防止重复发放的方法。

## 外部物品来源

CE 已注册的 `ItemSource` 可直接用于 FD 配方输入、工具、容器和结果：例如 `itemsadder:myfoods:rice`、`nexo:rice_knife`、`mmoitems:AXE:TEST`。第一个冒号前是来源名，余下是原始物品 ID；不要把冒号改为下划线，或把原始 ID 全转小写。

配方引用的来源会自动绑定。要在尚无相关配方时识别编辑器中的手持物品，可在 FD `config.yml` 添加：

```yaml
external-item-sources:
  - itemsadder
  - nexo
  - oraxen
```

MMOItems 始终保留旧 `mmoitems:TYPE:ID` 识别。身份优先 CE ID、旧 MMOItems 数据，然后已绑定外部来源（按来源名排序），最后原版材质。外部物品不会匹配其载体的原版 ID 或原版标签。标签须由 CE 内容声明或 FD 标签 API 注册；CE 的 `recipe.ingredient-sources` 只管理 CE 自己的配方。

来源或模板缺失时构造返回 `null`，不会替换为同材质原版物品。编辑器输入/工具以真实身份匹配，结果及需要保留数据的容器保存完整快照；已有仅 ID 的 MMOItems 配方继续由 CE 构造。当前支持加载时生成的固定模板，不在每次制作时构造玩家专属或随机属性结果。修改来源配置后用 `/fd reload all`；CE 重载也会清除旧绑定和图标缓存。

### 用 CustomFishing 的鱼做炖鱼

安装 CustomFishing 后完整重启服务器。把 `customfishing` 加到 FD 的 `config.yml` 中，已有来源请保留。这个来源默认关闭，单独在配方里引用不会开启它。

```yaml
external-item-sources:
  - customfishing
```

在 `recipes/cooking_pot_recipes.yml` 中找到 `fish_stew`，仅替换其 `ingredients` 列表。第一格用 `|` 加一种选择，保留原有可食用生鱼。

```yaml
ingredients:
  - "#c:foods/safe_raw_fish|customfishing:rainbow_fish"
  - "farmersdelight:tomato_sauce"
  - "#c:crops/onion"
```

执行 `/fd reload all`。用一条彩虹鱼、番茄酱和洋葱做一次炖鱼，再换另一种未列出的自定义鱼检查配方。只接受彩虹鱼时，第一格改成 `"customfishing:rainbow_fish"`。

- 用 CustomFishing 已注册的原始物品 ID，保留大小写和内部冒号。保留默认的 `tag: true`。FD 按 `CustomFishing.id` 识别，不区分鱼的大小。关闭标记后无法区分同底材的普通鱼。
- 同时带 CE 或 MMOItems 身份的鱼请用对应的 CE 或 MMOItems ID。其余带标记的鱼不会自动加入生鱼标签。即使联动关闭、鱼被移除或插件停用，FD 也不会将这类鱼按普通鳕鱼匹配。
- 更新 CustomFishing 物品后，等该插件重载完成再执行 `/fd reload all`，刷新配方、图标和结果。作为产物时只适合固定模板，每次制作都沿用加载时的模板。随机尺寸、唯一编号和依赖玩家的生成规则请留给 CustomFishing。

## 森罗物语菜谱自动投料

安装 **森罗物语（Kaleidoscope Cookery）** 后，手持已记录的菜谱右键 FD 厨锅。锅里已有的相符食材会抵扣需求，其余从玩家背包补齐。若有多余原料，或背包不能一次补齐，就不会移动物品。创造模式也要备料，菜谱本身不消耗。

```yaml
compatibility:
  kaleidoscope:
    enabled: true
    recipe-auto-fill: true
```

这些开关仅在森罗物语可用时生效。`enabled` 是总开关，`recipe-auto-fill` 只管菜谱投料。同一节还有标签导入 `item-tags`、刀具互认 `knives`、点燃炉灶供热 `stove-heat-source` 和高汤锅配方回退 `stockpot-recipes`。各项默认开启。高汤锅需要对方提供 `StockpotMatchRecipeEvent`，只在其自身没有匹配时尝试 FD 配方。修改后执行 `/fd reload all`。

## 配方搜索与收藏

两个模块相互独立，**默认都关闭**。旧配置缺少哪一个开关，升级时对应模块就保持关闭。找到 `config.yml` 顶层的以下两个段落，按需将相应的 `enabled` 设为 `true` 后执行 `/fd reload config`。

```yaml
recipe-search:
  enabled: false
recipe-favorites:
  enabled: false
```

- `recipe-search.enabled` 控制厨锅、砧板和已注册附属配方类型的关键词搜索及手持查询，也控制厨锅、砧板列表和编辑器里的聊天搜索。
- `recipe-favorites.enabled` 控制厨锅和砧板的右键收藏、最近查看、列表查询与清空收藏。关闭后，FD 停止记录浏览，不再读写玩家数据中的这两份列表。重新开启即可继续使用原有记录。

两个模块都关闭时，玩家仍可浏览配方、按备料情况筛选、填充厨锅和制作物品。用法见[配方指令](commands.md#配方与解锁)。

## 配方发现（锁定配方书）

```yaml
recipes:
  discovery:
    enabled: false
```

默认关闭。启用后玩家逐人解锁配方书，仍可直接在工作站制作。`locked-display` 可设为 `placeholder` 显示锁定图标或 `hidden` 隐藏条目。`unlock-on-obtain` 控制获得相关物品时解锁，`notify` 控制解锁提醒。

> 配方的解锁进度以**配方 id** 为键。重命名配方 id 会重置它的发现进度。见 [迁移与升级](migration.md)。

## 随包安装的数据包

```yaml
datapacks:
  tags-enabled: true
enchantments:
  install-datapack: true
damage-type:
  install-datapack: true
```

Paper 启动时发现并加载 `plugins/FarmersDelight/datapacks/` 内的受管数据包；这三个开关保持原义。标签来源是 `common-tags.yml`，背刺设置仍在 `config.yml`，炉灶伤害与伤害标签在 `damage-types.yml`。BAC 的心脏骤停、CAB 的落椰伤害分别由所属插件自己的 `damage-types.yml` 管理。

背刺附魔的开关在 `config.yml` 的 `enchantments` 段：`compatibility.auto-disable-on-conflict`（默认 true）只在检测到**其它插件接管附魔台**（监听 `PrepareItemEnchantEvent`）时停用背刺；其它插件注册的自定义附魔（例如女仆插件的 `touhou_little_maid:impeding`）默认只记录、不再停用。需要旧行为时把 `compatibility.disable-on-custom-enchantments` 设为 true。

旧世界目录中的受管包在迁移这次启动仍正常加载，随后迁入插件受管目录，复制成功后清理旧目录，不再自动生成备份。没有伤害 YAML 时会导入旧 JSON；已有 YAML 时以 YAML 为准。下次完整启动切换到插件目录。注册 ID 保持不变，不要改名已有世界使用的附魔或伤害类型。

`datapacks/` 内的 JSON 是生成产物，修改配置后需完整重启。`/fd reload enchant`、`/fd reload damage` 可重新生成文件，但不会使新注册内容在本次运行生效。FD 与 VD 不再主动调用服务器数据重载；新增附属原版标签成员仍需下一次启动。此前已有的备份目录不会自动清理。

战利品注入仍属于 CE 资源包，编辑 `vanilla_loots.yml` 后执行 `/ce reload all`。

## 进度

```yaml
advancements:
  enabled: true
```

设 `enabled: false` 关掉整棵进度树。保持开启时，`auto-disable-missing: true` 会隐藏那些你删掉了 CraftEngine 内容的
进度，让进度树仍可完成。背景见[迁移与升级](migration.md)与[进度](../../api-docs/zh-cn/advancements.md)。

UltimateAdvancementAPI 启用后，FD 会分别检查进度布局和文本显示能力。两项检查互相独立。

- `advancement.layout_unsupported` 表示当前构建缺少自动布局接口。进度页仍会注册，使用各节点声明的坐标。支持自动布局时，FD 按父子关系排列节点。
- `advancement.display_fallback` 表示当前构建缺少组件显示构造器。FD 从资源包的 `en_us.json` 读取英文标题和描述，找不到对应条目时保留原键。达成公告由当前 UAAPI 构建生成。支持组件显示时，客户端按自己的语言解析翻译键。

## 工作站、草秆与交易

- **漏斗与容器**。总开关和各站的 `allow-hopper` 都开启才允许漏斗交互。煎锅只进料，成品向上弹出。`container-returns` 决定原料用完返还什么，`cooking-pot.container-inference` 决定配方省略容器时成品用什么盛。
- **展示位置**。砧板整体调整用 `cutting-board.default-display-offset`，某种物品或标签单独调 `display-overrides.yml` 的 `items` 或 `tags`。煎锅和炉灶分别用 `skillet.display`、`stove.display`。
- **草秆进度**。`drops.yml` 的 `straw` 仅决定用刀收割哪些方块能触发 `harvest_straw`。获得草秆也可单独达成进度。旧配置中若冒号后留空，Paper 会忽略该行。只将想保留的键改成下面的写法。禁用请删除整行，写 `false` 仍会被识别为存在。

```yaml
straw:
  short_grass: {}
  tall_grass: {}
  mature_wheat: {}
  mature_rice: {}
```

- **实际掉落**。在 CraftEngine 的 `resources/farmersdelight/configuration/` 下，草、小麦与生物刀具掉落见 `vanilla_loots.yml`，水稻见 `crops.yml`。`/fd reload loot` 只清理旧版战利品数据包。
- **交易**。从 `world-data.yml` 删除对应条目可停用该交易。堆肥、燃料、宠物食物和食物效果关联见 [CraftEngine 方块行为与内容配置](block-behaviors.md)。

性能预算的默认值、调节步骤和取舍见[性能排查与调节](performance.md)。

## 食物信息、图鉴和效果

以下配置均位于 `config.yml` 根节点。各指令还需 `farmersdelight.command`。查看制作配方仍需 `farmersdelight.command.recipe`、`farmersdelight.command.recipe.view` 和相应的解锁资格。

| 配置 | 默认值 | 指令与权限 |
| --- | --- | --- |
| `food-information.enabled` | `true` | 查询主手物品 · `/fd info` · `farmersdelight.command.info` |
| `food-information.index-items-per-tick` | `32` | 每 tick 构建索引时处理 1–128 件物品 |
| `food-information.icon-mode` | `AUTO` | 控制图鉴、食物详情、效果浏览、规划、配方与厨锅只读槽位的预览图标 |
| `food-effects-browser.enabled` | `true` | `/fd effects [id]` 需要 `farmersdelight.command.effects`，`/fd recipe effect <id>` 还需 `farmersdelight.command.recipe` |
| `food-collection.enabled` | `false` | `/fd collection` · `farmersdelight.command.collection` |
| `food-collection.track-consumption` | `true` | 开启图鉴后记录个人品尝历史 |
| `food-collection.locked` | `NO_RECIPE` | 控制玩家不能查看任何制作配方时的食物展示方式 |

`HIDDEN` 完全隐藏，`UNKNOWN` 用未知图标占位，`NO_RECIPE` 只展示食物信息，`FULL` 另显示锁定提示和有权查看的原料用途。任何模式都不能绕过配方解锁。物品查询和两个图鉴共用一份索引，三项全部关闭时停止构建。

Java 版和基岩版玩家同服时，建议将 `food-information.icon-mode` 保持为 `AUTO`。FD 按玩家当前的连接选择预览方式。

- `AUTO` 在 Paper 报告服务器资源包已加载时保留原始图标和菜单背景。当前连接已与 CE 的 Geyser 扩展完成握手时，FD 也会保留这些内容，交给网关转换。未握手或旧版 CE 无法报告握手状态时，仍按 Paper 的结果判断。回退到原版图标时会保留名称和说明。
- `VANILLA` 始终使用原版预览，即使玩家已加载资源包。
- `PACK` 为所有玩家强制保留原始图标和背景，适用于全员自行安装配套包的服务器。

只有已与 CE 扩展握手且使用原始图标的连接，才会在配方列表底栏和厨锅里使用基岩版透明装饰。握手无法确认客户端已应用主资源包，请按[基岩版接入说明](compatibility.md#基岩版接入)检查。预览设置不会改动玩家库存或锅内成品。物品和世界模型仍需配套资源包才能正确显示。

`categories` 和 `overrides` 默认均为空列表。请在已有节点内修改。以下示例描述已安装的附属物品，配置本身不会改变食用效果。

```yaml
food-information:
  enabled: true
  index-items-per-tick: 32
  categories:
    - id: bakery:buns
      name: "面包卷"
  overrides:
    - id: bakery:roll
      category: bakery:buns
      listed: true
      tracked: true
      effects:
        - id: minecraft:speed
          level: 1
          duration-ticks: 100
          probability: 0.25
          conditional: false
```

还可指定 `addon`、`name`、`icon`、`nutrition`、`saturation`（实际恢复点数）、`seconds`、`always-edible`、`remainder` 和 `description`。物品 ID 需带命名空间。仅填写的字段覆盖自动识别和附属声明。显式提供 `effects` 会替换完整效果列表，`[]` 可清空。效果等级从 1 开始，时长单位为 tick，概率范围是 0 至 1。`listed` 控制是否进入图鉴，`tracked` 控制是否计入品尝进度。

关闭完整玩法统计也能独立记录品尝。图鉴复用 `statistics.db` 中的 `farmersdelight:food_consumed` 指标，每位玩家只需一次异步查询即可读取全部食物次数。关闭图鉴或移除附属都会保留历史。安装 PlaceholderAPI 后可用 `%farmersdelight_collection_state%`、`%farmersdelight_collection_eaten%`、`%farmersdelight_collection_total%` 和 `%farmersdelight_collection_progress%`（整数百分比）。数量和进度可追加 `|命名空间`，例如 `%farmersdelight_collection_progress|farmersdelight%`。当前快照不可用时数值显示 `-`。状态包括 `disabled`、`not_loaded`、`loading`、`ready`、`unavailable`。

## 材料追踪与多级规划

在 `config.yml` 中分别启用。两个模块共用成品数量上限。普通玩家默认拥有 `farmersdelight.command.track` 和 `farmersdelight.command.recipe.plan`。查看和追踪均需 `farmersdelight.command`、`farmersdelight.command.recipe`、`farmersdelight.command.recipe.view` 和已解锁的配方。GUI 入口位置取自 `gui.yml` 的配方视图 `actions.track` 和 `actions.plan`，只占空白槽。

| 配置 | 默认值 | 范围或用途 |
| --- | --- | --- |
| `recipe-tracking.enabled` | `false` | 追踪和清单 |
| `recipe-tracking.max-amount` | `64` | 1–256 份成品 |
| `recipe-tracking.display` | `GUI_ONLY` | 也可选 `CHAT`、`ACTION_BAR`、`BOSS_BAR`、`PLACEHOLDER`。状态变化时更新显示 |
| `recipe-tracking.persist` | `false` | 将目标 ID、数量、展开选项及最多 32 个路线选择保存到玩家 PDC。关闭模块保留旧数据 |
| `recipe-tracking.debounce-ticks` | `4` | 1–20 tick 合并库存变化 |
| `recipe-tracking.refresh-ticks` | `100` | 20–1200 tick，仅为追踪玩家兜底刷新 |
| `recipe-planner.enabled` | `false` | 启用多级规划与路线选择 |
| `recipe-planner.max-depth` | `8` | 1–12 层 |
| `recipe-planner.max-nodes` | `256` | 16–512 个需求节点，限制候选查找次数 |
| `recipe-planner.budget-millis` | `15` | 1–40 毫秒，限制路线查找。单次第三方回调不能中途打断 |

按需安装 PlaceholderAPI 后，可读取 `%farmersdelight_tracking_active%`、`%farmersdelight_tracking_recipe%`、`%farmersdelight_tracking_amount%`、`%farmersdelight_tracking_progress%`（整数百分比）、`%farmersdelight_tracking_missing%` 和 `%farmersdelight_tracking_ready%`。这些值来自最近完成的个人快照，模块关闭时返回空文本。估算配方即使表面材料达到 100%，`ready` 仍为 `false`。

允许玩家选择替代路线时，每行最多列出 12 条候选。规划器不保证全局最优。例如同时需要一个胡萝卜和一份任意蔬菜，若只有一个胡萝卜，不能同时抵扣两项。已有材料优先留给不能继续展开的需求，可制作的中间产物再按剩余缺口展开。若同种物品同时能充当耗材和可重复使用的工具，规划器最多尝试 64 种用途分配。超过预算时可能保守地提示还缺工具。用 `/fd stats profile 600 recipe_plan` 或 `/fd stats profile 600 recipe_tracking_refresh` 分别采样规划与追踪的玩家线程工作。

图鉴与追踪占位符都只读取快照，刷新计分板不会触发背包扫描、数据库查询或玩家数据加载。关闭整个图鉴后，FD 不再解析图鉴占位符。图鉴开启且品尝记录关闭时，状态为 `disabled`。追踪开启但没有有效快照时，`active` 和 `ready` 为 `false`，配方 ID 为空，数字为 0。`missing` 是未备齐的数量，`recipe` 返回配方 ID。

## 配方分享与按钮

`config.yml` 顶层的 `recipe-sharing.enabled` 默认为 `true`，`recipe-sharing.cooldown-seconds` 默认为 `5`，范围 1–600 秒。仅定向发送占用发送冷却，预览后可立即发送。收发双方都需要分享权限。接收方每秒最多收到一条分享。玩家可用 `/fd recipe share off` 拒收，选择保存在个人 PDC，`/fd recipe share on` 恢复接收。分享开关不影响 `/fd recipe view`。查看、发送、追踪与收藏分别检查[指令权限](commands.md#食物检查和配方快捷操作)和配方解锁。

编辑现有 `gui.yml` 的 `recipe-view-gui.actions`，槽位从 0 开始。只有布局中标为 `background` 的有效槽位可用。设为 `-1` 可单独隐藏按钮，指令仍可按权限使用。同一页面请给各按钮分配不同槽位。

| 页面 | 键 | 默认槽位 | 默认图标 |
| --- | --- | --- | --- |
| 主菜单 | `collection` | 20 | `BOOK` |
| 主菜单 | `effects` | 24 | `POTION` |
| 配方详情 | `share` | 1 | `PAPER` |
| 配方详情 | `track` | 2 | `COMPASS` |
| 配方详情 | `plan` | 3 | `WRITABLE_BOOK` |

关闭模块或缺少权限时，按钮隐藏。自定义厨锅分组的配方若无法由类型和配方 ID 唯一定位，请在绑定的厨锅中查看。该详情页会隐藏无法安全跳转的操作。

## 工作站与作物检查

| `config.yml` 配置 | 默认值 | 作用 |
| --- | --- | --- |
| `station-inspection.enabled` | `true` | 允许 `/fd info` 查看厨锅、炉灶、煎锅和砧板。开启主手物品查询时请先空手 |
| `station-inspection.max-distance` | `5` | 1–8 格。空手查询及工具检查共用这个上限 |
| `crop-inspection.enabled` | `false` | 开启主手拿工具潜行右键作物。此开关独立于空手查询 |
| `crop-inspection.tool` | `minecraft:stick` | 工具物品 ID，配合 `farmersdelight.use.crop_inspection` 使用 |
| `station-effects.enabled` | `false` | 可选的每玩家粒子和环境音限流。距离、远处降频、位置个数和声音间隔见[效果预算](performance.md#工作站粒子与环境音预算) |

检查仅访问当前世界、本区域已加载的方块，受领地保护限制。工作站还要通过交互权限，默认使用 `farmersdelight.use.cooking_pot`、`farmersdelight.use.stove`、`farmersdelight.use.skillet` 或 `farmersdelight.use.cutting_board`。自定义厨锅和煎锅按实际行为权限判断。炉灶与煎锅只列出属于查询者的烹饪进度。厨锅只列出可查看的当前配方，并在能确定时提示缺少热源、容器或产出空间。作物按可获取数据展示阶段、成熟度、土壤、光照、骨粉和季节倍率。随机生长没有精确倒计时。

## 厨锅重复填充与食材保护

以下开关位于 `config.yml` 顶层，可以分别启用。操作方式见[厨锅指南](../../player-guide/zh-cn/cooking-pot.md#再做一次)。

| 配置 | 默认值 | 作用 |
| --- | --- | --- |
| `recipe-repeat.enabled` | `true` | 在厨锅和绑定厨锅的详情页显示上一次完整填充。玩家须拥有 `farmersdelight.command`、`farmersdelight.command.recipe` 和 `farmersdelight.command.recipe.view`，并通过工作站权限、领地保护和配方解锁检查 |
| `ingredient-preference.enabled` | `false` | 允许为标签和备选原料设置偏好及严格限制 |
| `ingredient-protection.enabled` | `false` | 排除下列保护规则和附属声明命中的物品 |
| `ingredient-protection.custom-name` | `true` | 保护带自定义名称的物品。普通物品名称、模型或 CE 数据本身不会触发 |
| `ingredient-protection.enchanted` | `true` | 保护带附魔的物品 |
| `ingredient-protection.pdc-keys` | `[]` | 保护含任一指定 PDC 键的物品，例如 `example:bound` |
| `ingredient-protection.namespaces` | `[]` | 保护整个命名空间，例如 `example` |
| `ingredient-protection.items` | `[]` | 保护完整物品 ID，例如 `example:rare_fruit` |

保护覆盖自动填充和容器选取，也覆盖森罗菜谱物品自动选取。已有受保护原料或容器时，自动填充会停止，避免将别人放入的受保护物品退到操作人的背包。手动放入、正常烹饪和漏斗保持原有行为，仍须用领地插件限制其他人操作。重复填充和偏好只保留到退出，关闭对应模块也会清除会话记录。

`gui.yml` 默认在厨锅第 18 格和厨锅详情第 6 格使用空闲背景位，格号从 0 算起。自定义布局可给一个字符设置图例 `repeat`，再把它放到指定位置。通过各自的 `items.repeat` 设置图标，默认使用 `CLOCK`。请保留输入、容器、产出和其他按钮的位置。

## 升级已有服务器

停服并备份插件目录与玩家数据后替换 JAR，完整重启。启动时检查缺失配置、GUI 和语言键的补全提示，保留已有自定义值。若日志报告备份或合并失败，请先核对原文件与备份，再将缺失字段合并到已有节点下，避免重复 YAML 键。既有自定义布局要核对空闲槽位。新增查询、效果浏览、工作站检查、分享和厨锅重复填充默认开启。图鉴、规划、追踪、工具检查、偏好、保护和额外音画限流默认关闭。

后续修改单项设置可用 `/fd reload config`、`/fd reload gui` 或 `/fd reload lang`。配方重载后请重新打开旧界面，确认目标仍存在且已解锁。关闭图鉴、追踪或收藏会保留已存数据。要删除个人追踪目标，请先在模块启用时执行 `/fd track clear`。

## 下一步

[确认行为已加载 →](verifying.md)
