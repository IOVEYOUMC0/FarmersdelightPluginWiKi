---
icon: download
---

[English](../en/install.md)

# 安装

五步就能从「下载好的 jar」到「手里拿着一口能用的烹饪锅」。

## 1. 放好 jar

把两个插件都丢进服务器的 `plugins/` 目录：

```
plugins/
  CraftEngine-<version>.jar
  farmersdelight-<version>.jar
```

不用设加载顺序——CraftEngine 是硬依赖，服务端始终会先启用它（见 [环境要求](requirements.md)）。

## 2. 首次启动

启动服务器。首次启动时 FarmersDelight 会做两件值得知道的事：

- **安装 CraftEngine 内容**。默认把方块、物品、配方和战利品等资源写入 `plugins/CraftEngine/resources/farmersdelight/`。后续启动会检查主包缺失的资源。将 `craftengine-resources.auto-completion` 设为 `false` 也会跳过首次释放。
- **生成 FD 配置**。从 `plugins/FarmersDelight/config.yml` 开始，默认无需改动。菜单在 `gui.yml`，Buff 在 `buff-config.yml`，玩法统计在 `statistics.yml`，配方在 `recipes/`。其他文件和对应命令见[首次配置](first-config.md)。旧服请先看[迁移与升级](migration.md)。

控制台会打印一段精简的启动摘要——大约两行，报告调度器、砧板模式、漏斗设置、进度状态，还有一行 *Content ready*，
数出加载了多少烹饪锅和砧板配方、附属注册的生物掉落规则、宠物食物和进度。看到那行 *Content ready*，就是内容解析成功的第一个确认。

### 可选的粗布告示牌

FD **只在首次释放[粗布告示牌](../../player-guide/zh-cn/storage.md#粗布告示牌)子包时**设置默认开关。已有设置或主包已关闭时，FD 保留原配置。主包开启且未设置该键时，若 CE 支持普通和悬挂式告示牌且方块状态容量足够，FD 写入 `true`，否则写入 `false`。

已有子包由服主管理。升级或降级 CE、调整容量都不会改变开关。删除开关键、文件或整个子包目录后，FD 也不会补回。

主包和告示牌至少需要 2553 个状态（649 + 1904）。CE 26.12.2 和 26.12.3 默认只有 2000 个。启用前请核对 `plugins/CraftEngine/config.yml` 的 `block.serverside-blocks`，为其他包和已缓存的状态编号预留空间。

停服后，在 `plugins/CraftEngine/resources/farmersdelight/pack.yml` 的 `subpacks` 下设置 `canvas_signs`。以下示例开启告示牌，改为 `false` 即可关闭。保留其他子包设置，重启后重新生成并分发资源包。

```yaml
subpacks:
  canvas_signs: true
```

## 3. 生成并托管资源包

资源包归 CraftEngine 管，不归 FarmersDelight。FarmersDelight 只提供 CraftEngine 打进包里的资源文件。按 CraftEngine
自己的文档去生成和发包即可，这里没有任何 FarmersDelight 专属的东西。

短版说明和你大概率会碰到的两种故障，见 [资源包](resource-pack.md)。

## 4. `/ce reload all`

资源在硬盘上、包也在发送之后，执行：

```
/ce reload all
```

`/ce reload all` 会一步完成两件事：重载 CraftEngine 配置**并**重新生成资源包——正是这次重建包，才让新释放出来的
FarmersDelight 模型和贴图送达客户端。单独的 `/ce reload` 只重新读取配置（方块、物品、配方），**不会**重建包；
`/ce reload pack` 则只重建包。每次你新增或改动 `plugins/CraftEngine/resources/farmersdelight/` 下的文件后，都执行一次
`/ce reload all`。

### 数据包里的 FarmersDelight 段落

除了 CE 自己的原生段落，FarmersDelight 还向 CraftEngine 注册了五个属于自己的段落。任何 CE 数据包——不只是
`plugins/CraftEngine/resources/farmersdelight/`，也包括你自己或第三方放进 `resources/` 的数据包——都可以在
`configuration/` 下的任意 YAML 里声明它们，CraftEngine 会把内容交给 FarmersDelight：

| 根键 | 作用 |
| --- | --- |
| `cooking_recipes` | 厨锅配方 |
| `cutting_recipes` | 砧板配方 |
| `special_recipes` | 配方查看界面里的特殊配方卡片 |
| `farmersdelight_advancements` | 附属进度树 |
| `advanced_tags` | 配方原料可以按名字引用的高级标签组 |

```yaml
# 例：plugins/CraftEngine/resources/corndelight/configuration/farmersdelight/cooking_pot_recipes.yml
cooking_recipes:
  corndelight_boiled_corn:
    ingredients:
      - '#c:crops/corn'
    result: corndelight:boiled_corn
    experience: 0.15
    cook-time: 100
    category: meals
```

- 段落里的字段写法和 `plugins/FarmersDelight/recipes/*.yml` 一模一样，只有根键名不同（见上表）。
- 数据包内容在插件自己的配方之后加载：同 id 时插件配方优先，并打印一条跳过提示。装在前面的数据包同样优先于装在后面的。
- 文件名随意，只认根键；同一个根键可以分散在多个文件里。
- 进度树的命名空间默认取数据包 `pack.yml` 里的 `namespace`。要让一个数据包发布多个命名空间的进度树，用 CraftEngine 的
  `farmersdelight_advancements#<命名空间>:` 写法。CraftEngine 自己已经占用了 `advancements` 和 `advancement`
  两个根键（它的实现是空的），所以进度树必须用 `farmersdelight_advancements`。
- 这些段落是 CraftEngine 在加载数据包时读取的，改完要执行 `/ce reload all`（或重启）。`/fd reload recipes` 只重读
  `plugins/FarmersDelight/recipes/*.yml`，不会重读数据包。
- 旧写法已经不再读取：数据包根目录的 `advancements.yml`，以及 `<数据包>/farmersdelight/*.yml`。把它们移到
  `<数据包>/configuration/` 下并改用上表的根键。
- 随包的四个附属已经用这套段落：`plugins/CraftEngine/resources/<附属>/configuration/farmersdelight/` 下的
  `cooking_recipes` / `cutting_recipes` / `special_recipes` 段（CrabbersDelight、BrewinAndChewin、BarbequesDelight、
  EndsDelight）。它们原先的 `plugins/<附属>/recipes/{cooking_pot_recipes,cutting_board_recipes,special_recipes}.yml`
  已不再被读取，见[迁移说明](migration.md)。

### 高级标签组（`advanced_tags`）

配方原料可以不写单个物品，而是按名字引用一组物品。`advanced_tags` 单独占用一次注册，所以数据包或插件已经占用该 id 时，
只损失标签组：上面的配方段落照常加载，控制台会打印冲突提示。数据包文件里的根键是 `advanced_tags`，一个组就是物品 ID 列表，
或者单个物品 ID：

```yaml
advanced_tags:
  meats:
    - minecraft:beef
    - minecraft:porkchop
  raw_proteins:
    - advtag:meats
    - minecraft:chicken
```

组成员是物品 ID，或者用 `advtag:<组>` 引入另一个组的成员；读取数据包时组会被展平一次。在原料的位置，像写物品 ID 一样写组名即可：

```yaml
cooking_recipes:
  myaddon:meat_stew:
    ingredients:
      - advtag:raw_proteins
    result: myaddon:meat_stew
```

- 只有原料会读取 `advtag:`——`tool:` / `tools:` 里的写法不当作组引用。
- 无法解析的组——成环、引用了没人声明的组、或嵌套超过 128 层——会被整组丢弃，并在一条控制台警告里列出；引用了被丢弃组的组也会一起被丢弃。
- 值既不是列表、也不是单个物品 ID 时，会被报告并跳过。两个数据包声明同一个组 id 时，先声明的那个生效。
- 只有一个成员的组等价于直接写那个成员。原料引用了未知、被丢弃或空的组时，该配方加载失败，失败会出现在控制台的配方问题报告里，
  而不是变成一个永远匹配不到任何东西的原料。
- 没有声明任何组的数据包行为完全不变。

## 5. 确认方块和物品都在

用 CraftEngine 的给予命令给自己来一个工作站物品：

```
/ce item give <你的名字> farmersdelight:cooking_pot
```

如果你拿到一口贴图和名字都正确的烹饪锅，说明物品解析和资源包两边都在正常工作。把它放在热源上（点燃的营火、
点燃的 `farmersdelight:stove`、岩浆块，或岩浆——完整列表是 `config.yml` 里的 `heat-sources`），右键打开它的界面。

再抽查几个 id：

```
/ce item give <你的名字> farmersdelight:cutting_board
/ce item give <你的名字> farmersdelight:skillet
/ce item give <你的名字> farmersdelight:stove
```

如果物品发出来了，但显示**紫黑色缺失贴图**，说明插件加载正常，只是资源包没送到客户端——这是包的问题，不是
FarmersDelight 的问题，去看 [资源包](resource-pack.md)。

如果命令报「未知物品」，说明 CraftEngine 内容没解析成功——去控制台找一条 CraftEngine 行为报错（见
[确认行为已加载](verifying.md)），再执行 `/ce reload`。

## 下一步

[资源包 →](resource-pack.md)
