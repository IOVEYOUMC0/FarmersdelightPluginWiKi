---
icon: sliders
---

[English](../en/first-config.md)

# 首要配置项

`plugins/FarmersDelight/config.yml` 的默认值是照着原模组调的，全新安装原样就能玩。本页只列**大多数服主第一天会改**的
那几项，每一项都指向把它讲全的那一页。它不重复整份配置——随包 `config.yml` 里的注释才是参考手册。

改完用 `/fd reload config` 应用（或重启）。**不要**对整个服务器执行 `/reload`。

## 控制台 / 日志语言

```yaml
language: ''
```

留空则跟随 JVM / 系统语言。用 `zh_cn` 或 `en_us` 强制指定。这一项影响的是**服务器日志、控制台文本，以及没有玩家上下文
的消息**——各个玩家的界面和聊天仍按各自的客户端语言显示。控制台语言的解析规则见 [故障排查](troubleshooting.md)。

## Buff 图标与药水粒子

编辑 `plugins/FarmersDelight/buff-config.yml`。总开关 `enabled`、`display` 和 `particles` 是三个平级的顶层配置项。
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

新服默认用一条 BossBar 显示最多 8 个图标，需要玩家加载新版 CraftEngine 资源包。超过 8 个时，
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
external-item-sources: [itemsadder, nexo, oraxen]
```

MMOItems 始终保留旧 `mmoitems:TYPE:ID` 识别。身份优先 CE ID、旧 MMOItems 数据，然后已绑定外部来源（按来源名排序），最后原版材质。外部物品不会匹配其载体的原版 ID 或原版标签。标签须由 CE 内容声明或 FD 标签 API 注册；CE 的 `recipe.ingredient-sources` 只管理 CE 自己的配方。

来源或模板缺失时构造返回 `null`，不会替换为同材质原版物品。编辑器输入/工具以真实身份匹配，结果及需要保留数据的容器保存完整快照；已有仅 ID 的 MMOItems 配方继续由 CE 构造。当前支持加载时生成的固定模板，不在每次制作时构造玩家专属或随机属性结果。修改来源配置后用 `/fd reload all`；CE 重载也会清除旧绑定和图标缓存。

## 森罗物语菜谱自动投料

服务器安装 **森罗物语（Kaleidoscope Cookery）** 后，手持记录过菜谱的菜谱物品右键炖锅，会把它记录的食材从玩家背包移进锅里。菜谱物品本身不消耗；只有全部记录食材都在身上、且锅里没有该菜谱未记录的食材时才会移动（创造模式同样要求背包里有材料）。

```yaml
compatibility:
  kaleidoscope:
    enabled: true
    recipe-auto-fill: true
```

两个开关默认开启，且只在对方插件存在时才生效，所以没装森罗的服务器不受影响。`enabled` 是总开关；把 `recipe-auto-fill` 设为 `false` 可以保留插件但停用这个交互。修改后 `/fd reload all` 生效。配方无需单独配置：记录跟着物品本身走。

## 配方搜索与收藏

两个模块相互独立，**默认都关闭**。旧配置缺少哪一个开关，升级时对应模块就保持关闭。以下两段放在 `plugins/FarmersDelight/config.yml` 顶层。按需将相应的 `enabled` 设为 `true` 后执行 `/fd reload config`。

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

默认关闭——每个配方在书里立刻可见。开启后，配方在 FarmersDelight 自己的烹饪锅 / 砧板查看器里以**锁定**状态起步，随玩家
解锁逐人揭示。锁定只影响书的显示，从不阻止在工作站实际制作。`locked-display`、`unlock-on-obtain`、`notify` 见管理员
Wiki（以及开发者文档的 *配方发现* 页）。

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

## 更深的开关在哪

性能预算（`performance.warnings` / `performance.budgets` / `performance.proxy-display`）、粒子 / 音效、显示偏移、热源和
自定义物品的 `container-returns` 位于 `config.yml`。砧板上每个物品 / 标签的显示覆盖表位于
`plugins/FarmersDelight/display-overrides.yml`（`items` / `tags`）。稻草掉落规则的启用白名单位于
`plugins/FarmersDelight/drops.yml`，而**生物的小刀额外掉落已经是包内数据**：写在 CraftEngine 资源包的
`vanilla_loots.yml` 里（条目名形如 `farmersdelight:ham_from_pig`），和包内其它掉落一起调整。
村民 / 流浪商人交易位于 `plugins/FarmersDelight/world-data.yml`，删掉其中一个条目即可禁用该交易。堆肥、熔炉燃料、宠物食物和食物 Buff
关联位于 CraftEngine 物品配置中。CE 配置有意保持无注释，字段说明见[方块行为配置](block-behaviors.md)。第一天基本用不到。

性能预算的默认值、调节步骤和取舍见[性能排查与调节](performance.md)。

## 下一步

[确认行为已加载 →](verifying.md)
