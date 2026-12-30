---
icon: arrows-rotate
---

[English](../en/migration.md)

# 迁移与升级

无论你是从原模组第一次过来，还是在升级现有的 FarmersDelight 安装，以下这些的行为都和「直接覆盖文件」不一样。本页
讲的是操作层面的规则；方块层面的细节（旧版 canvas_rug、`boost-chance` 默认值、番茄藤和炉灶灼烧的改动）见
[方块行为配置](block-behaviors.md)。

## 附属升级与交付核账

当前开发版 BrewinAndChewin 和 BarbequesDelight 要求 FD 提供 `item-delivery-archive` 能力。升级前查看[能力对照表](../../api-docs/zh-cn/farmersdelight-api.md)，备份世界与插件数据，停服后更换配套 JAR，再完整启动。

酒桶降容时保留已有液量及其经验份额，超容时先取出多余液体。固体发酵需要布局中的 `O` 输出槽。液罐数据损坏可能锁定原始记录，修复前先备份。旧液罐缺少 `xp_amount` 时按全部液体携带经验处理。

容器掉落被拒或部分交付后，检查 `plugins/FarmersDelight/station-drop-recovery/`。归档可能包含结果未决的物品，补偿前逐笔核对玩家库存、工作站与实际落物。不要自动重放归档或全额退还已经部分交付的批次。

建议搭配支持 `item-delivery-outcomes` 的 FD。酒桶 Shift 取物和水果附属的玩家交付可以区分完整交付、明确拒收和待核账。旧版布尔回执只能决定是否可退回原物。水果附属的 `state-recovery/` 中如有 `status=unconfirmed`，请同时检查 FD 记录和世界物品。

**升级 CrabbersDelight 前请先停服备份**。将 `bottled_notes.yml`、已存在的 `bottled_notes.yml.receipts` 和 `bottled-note-claims/` 作为一组保存。首次成功写入会把旧版已投递 ID 迁入增量日志，此后 YAML 保存已提交长度和校验值。请使用支持同目录原子替换的文件系统。日志损坏时保留现场，恢复同一时点的整组备份。旧版无法读取新日志，降级时请使用升级前的备份并核对期间的投递与领取。

## 从模组过来

这是一个**移植**，不是模组。预期玩法与 Farmer's Delight 一致，但你服务器上存在的只有这些 CraftEngine 配置实际提供的
内容。世界就是普通的 Paper/Folia 世界——没有模组存档导入这一步。装好插件、生成包，内容就出现了。作物、工作站、食物和配方
都在游戏内像玩家预期的那样放置和制作。

## 配方 id 就是存档键

配方解锁进度（当 `recipes.discovery.enabled: true` 时）以**配方 id** 存储。把配方 id 当成稳定的存档键：

- **重命名**一个配方 id，会让发现系统把它看作全新配方——玩家在旧 id 上的「已解锁」状态就丢了。
- 如果你用发现功能，自己编辑时请保持 id 稳定；否则就接受重命名会重置该配方的解锁状态。

### 备份配方进度

完整停服后备份 `plugins/FarmersDelight/recipe-discovery.db` 和同名的 `-wal`、`-shm` 文件（如存在）。旧 `recipe-discovery.yml` 仅在首次成功初始化时导入，随后修改旧文件不会恢复进度。升级前也要备份玩家数据，收藏和最近查看随玩家数据保存。重启后用 `/fd stats doctor` 和 `/fd recipe discovery status 玩家名` 核对。

### 恢复搜索和收藏入口

如果旧配置中没有[配方模块开关](first-config.md#配方搜索与收藏)，升级后两个模块默认关闭。需要关键词搜索和手持查询时，把 `recipe-search.enabled` 设为 `true`。需要收藏和最近查看时，把 `recipe-favorites.enabled` 设为 `true`。保存后执行 `/fd reload config`。关闭收藏只会暂停记录，不会清空原有列表。

## 配置自动迁移改名的键

每次启动，FarmersDelight 都会拿你的 `config.yml` 与当前运行构建随包的那份对齐，而**不改动你设过的任何值**：

- 新构建**改名**的键会移到新名下，并带着你的值；
- 新构建**弃用**的键会被删除；
- 更新**新增**的设置会被合并进来，连同它们的解释性注释。

所以插件更新后你**不需要**手动迁移 `config.yml`——你调过的值都活着，新设置以默认值出现，死键被清掉。（这过程中若备份失败，
会记录到日志里，而不是中止更新。）

村民与流浪商人交易位于 `world-data.yml`，用刀收割触发草秆进度的规则位于 `drops.yml`，砧板的逐物品 / 逐标签显示表
现已放入 `display-overrides.yml`（`items` / `tags`）。只要旧版 `config.yml` 仍含有 `world-data:`、`drops:`、
`cutting-board.display-overrides` 或 `cutting-board.display-tag-overrides` 段，对应段就会自动移入对应文件。
`config.yml` 内被改名的设置（各工作站的 `hopper-interactions` 子开关改为 `allow-hopper`；`performance.*` 归入
`warnings` / `budgets` / `proxy-display` 三组）会就地重写。移动前相关文件都会备份；之后请编辑独立文件。

检查旧 `drops.yml` 的 `straw` 段。Paper 会忽略冒号后留空的规则。要启用的条目应保留空映射，如 `short_grass: {}`。已删条目无需恢复，禁用时请删除整行。保存后执行 `/fd reload config`。参见[草秆进度配置](first-config.md#工作站草秆与交易)。

**小刀的生物额外掉落已从 `drops.yml` 迁入 CraftEngine 资源包**（`vanilla_loots.yml` 里的
`farmersdelight:*_from_*` 条目），因为它在包里能和其余掉落一起被 CE 直接解析、也方便照格式增删。
`drops.yml` 里残留的 `mob-extra` / `mob-extra-tools` 段会被静默忽略——
想改这些掉落就编辑包内条目；附加插件经 `FarmersDelightKnifeDrops` 运行期注册的规则不受影响。

## 随包文件的补全与升级

### CraftEngine 资源

每个模块在自己的 `config.yml` 中控制资源补全。

```yaml
craftengine-resources:
  auto-completion: true
```

默认开启。启动时会补齐缺失的随包文件，包括被删除的文件。若希望自行管理资源，可设为 `false`。
已有方块和配方文件通常需要手工合并新版改动。Buff 图标有单独的升级规则。

### Buff 图标升级

1. 停服并备份自定义资源包。将 FarmersDelight 和已安装的 Brewin' And Chewin'、Fruits Delight 换成同一批新版 JAR。逐个检查模块的 `craftengine-resources.auto-completion` 开关。
2. 启动服务器。开启补全的模块会先安装缺失文件。随包提供迁移清单的模块随后逐项检查 `plugins/CraftEngine/resources/<命名空间>/configuration/buff_hud.yml`。
3. 检查下表中的保留项，按需手工合并。处理完后重新生成并分发 CraftEngine 资源包，让玩家加载新包。

| 检查结果 | 升级行为 |
| --- | --- |
| 旧配置字段与内置默认值一致，旧 PNG 的 SHA-256 也与默认图匹配，且新图路径无冲突 | 条目切换到无框图标，背景可在 `buff-config.yml` 中单独调整 |
| 改过条目或旧图，旧 PNG 缺失，或新路径已有不同图片 | 保留原条目和现有图片。请先确认要保留的定制内容，再手工合并所需条目 |
| 该模块关闭自动补全 | 手工合并该模块的图标配置、字体与贴图 |

写入前会在配置文件同目录保存 `*.bak` 备份。请保留备份。已迁移的条目在后续启动时不会重复迁移。

如需手工升级，按 [附属图标说明](../../api-docs/zh-cn/buffs.md) 核对 `textures/font/buff_effect/` 中的图片和对应字体。
旧图自带的边框仍会显示，`icon-opacity` 无法改变已画进图片的背景。仅执行 `/fd reload config` 无法更新玩家的资源包。

### 配方文件

```yaml
recipes:
  merge-missing-bundled: false
```

配方文件**仅当完全缺失时**才写出。更新新增的配方永远不会到达已经有 `recipes/*.yml` 的服务器。启动时，存在于 jar 里但
不在硬盘上的 id 会在控制台被列出一次。想把这些新 id 拉进来，设 `merge-missing-bundled: true`——但如果你是故意删了配方，
就保持 **false**，因为合并会把每个被删配方都带回来。任一设置下，硬盘上已有的 id 都不会被覆盖。同一个开关也管
`recipes/special_recipes.yml` 里的随包卡片：开关为 false 时，从文件里删掉一张卡片就是真的删掉（禁用）。

### 附属的厨锅 / 砧板 / 特殊配方搬进了数据包

CrabbersDelight、BrewinAndChewin、BarbequesDelight 与 EndsDelight 的厨锅、砧板与特殊配方不再放在
`plugins/<附属>/recipes/*.yml`，而是随各自的数据包发布，位于
`plugins/CraftEngine/resources/<附属>/configuration/farmersdelight/`，根键分别是 `cooking_recipes`、`cutting_recipes`、
`special_recipes`。配方 id 与内容都没变，只是摆放位置和生效方式变了：

- 旧文件 `plugins/<附属>/recipes/{cooking_pot_recipes,cutting_board_recipes,special_recipes}.yml` **不再被读取**，
  可以删掉。若你在里面改过配方，先把改动搬到上面那个数据包目录，再 `/ce reload all`（或重启）。
  升级时新文件会由插件自动释放；已存在的同名文件不会被覆盖。
- 改这些配方要 `/ce reload all`（或重启），不再是 `/fd reload`：数据包内容由 CraftEngine 在加载数据包时读取。
- 各附属自己的配方（Brewin' And Chewin 的酒桶发酵与倾倒、BarbequesDelight 的烧烤与串制）同样搬进了数据包，位置是
  `plugins/CraftEngine/resources/<附属>/configuration/recipes/`。它们多了一层：`plugins/<附属>/recipes/<同名文件>.yml`
  **仍会被叠加读取**，同 id 以插件文件为准——游戏内的酒桶配方编辑器写的就是这个文件。所以旧文件可以留着当覆盖层
  （内容与数据包默认值相同，不会改变结果），也可以删掉改用数据包版本；改动数据包里的配方同样要 `/ce reload all`。

### 战利品注入数据包

升级时会把旧的 FarmersDelight 战利品数据包从每个世界移除——其中的伤害类型文件会先迁移到伤害数据包，不会丢失。
战利品注入现在是 CraftEngine 资源包数据：编辑 FarmersDelight 包里的 `vanilla_loots.yml`，再执行 `/ce reload all`。
见 [首要配置项](first-config.md)。

## 升级清单

1. 停服（`/stop`）——不要热换 jar。
2. 替换 FarmersDelight 的 jar，以及（若有更新）资源包。
3. 启动服务器。让 `config.yml`、`world-data.yml` 和 `drops.yml` 自动迁移、CraftEngine 资源自动补全。
4. 读控制台：看 *Content ready* 行，以及那条一次性的「缺失随包配方」提示，决定你是否要这些配方（`merge-missing-bundled`）。
5. 如果这次更新改动了你曾编辑过的随包 CE 资源文件，手动合并这些改动。
6. 重新生成包（`/ce reload all`），在游戏内确认贴图。
7. 扫一眼[方块行为配置](block-behaviors.md)，看你的这次升级有没有需要执行的方块专属一次性迁移步骤。

## 回到指南

[服主指南首页 →](README.md)
