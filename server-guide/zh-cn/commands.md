[English](../en/commands.md)

# 指令、权限与版本诊断

本页适用于 FarmersDelight `1.1.0-beta.2` 开发版。`/fd` 是 `/farmersdelight` 的别名。直接输入 `/fd`、`/fd help` 或 `/fd ?` 可以按用途查看当前有权使用且已启用的指令。鼠标悬停查看参数、示例、别名及权限。点击查询项会直接打开面板，修改数据或需要补参数的操作会先填入聊天框。控制台可直接阅读文本和命令。

## 权限速查

所有 FD 指令都需要 `farmersdelight.command`，默认授予所有玩家。下表列出额外要求。`farmersdelight.command.recipe` 默认开放，`farmersdelight.admin` 和 `farmersdelight.command.recipe.discovery` 默认只授予管理员。自定义权限组要保留父级入口权限。

| 用途 | 指令 | 额外权限 |
| --- | --- | --- |
| 帮助与基础版本 | `/fd help`、`/fd version` 或 `/fd ver` | 无 |
| 版本详情与诊断 | `/fd version [页码]` | `farmersdelight.admin` |
| 查看配方 | `/fd recipe [类型]`，别名 `recipes` | `farmersdelight.command.recipe`，仅玩家 |
| 搜索与手持查询 | `/fd recipe search [类型] 关键词`、`/fd recipe hand [类型]` | 配方权限，仅玩家，需开启 `recipe-search.enabled` |
| 收藏与最近查看 | `/fd recipe favorites [工作站]`、`/fd recipe recent [工作站]` | 配方权限，仅玩家，需开启 `recipe-favorites.enabled` |
| 清理收藏 | `/fd recipe favorites clear <工作站> [confirm]` | 配方权限，仅玩家，需开启 `recipe-favorites.enabled`。工作站填 `pot` 或 `board` |
| 配方编辑器 | `/fd recipe edit <类型> [ID] [分组]` | 配方权限和 `farmersdelight.admin`，仅玩家，需启用编辑器 |
| 管理配方发现 | `/fd recipe discovery …` | 配方权限，另需 `farmersdelight.command.recipe.discovery` 或 `farmersdelight.admin` |
| 状态效果 | `/fd buff …`，别名 `effect` | `farmersdelight.admin`，需启用状态效果系统 |
| 运行统计与诊断 | `/fd stats …` | `farmersdelight.admin` |
| 维护 | `/fd reload [目标]`、`/fd cleanup` | `farmersdelight.admin` |
| 测试工具 | `/fd debugtools …` | `farmersdelight.admin`，仅调试构建 |

### 食物、检查和配方快捷操作

以下操作供游戏内玩家使用，新增权限默认对普通玩家开放。表中的「直接查看」指同时拥有 `farmersdelight.command.recipe` 和 `farmersdelight.command.recipe.view`。所有指令还要有根权限。模块关闭后，相应的指令、帮助和补全入口随之隐藏。

| 操作 | 额外权限 | 所需开关及默认值 |
| --- | --- | --- |
| `/fd info` | `farmersdelight.command.info` | 开启 `food-information.enabled` 或 `station-inspection.enabled` |
| `/fd collection` | `farmersdelight.command.collection` | `food-collection.enabled` 关闭 |
| `/fd effects [效果ID]` | `farmersdelight.command.effects` | `food-effects-browser.enabled` 开启 |
| `/fd recipe effect <效果ID>` | `farmersdelight.command.recipe` 和 `farmersdelight.command.effects` | `food-effects-browser.enabled` 开启 |
| `/fd recipe view <类型> <配方ID>` | 直接查看 | 独立于分享开关 |
| `/fd recipe share <类型> <配方ID> [玩家]`、`/fd recipe share on`、`/fd recipe share off` | 直接查看和 `farmersdelight.command.recipe.share` | `recipe-sharing.enabled` 开启 |
| `/fd recipe save <类型> <配方ID>` | 直接查看 | `recipe-favorites.enabled` 关闭，仅厨锅和砧板 |
| `/fd recipe plan <类型> <配方ID> [成品数]` | 直接查看和 `farmersdelight.command.recipe.plan` | `recipe-planner.enabled` 关闭 |
| `/fd track` 及其子命令 | 直接查看和 `farmersdelight.command.track` | `recipe-tracking.enabled` 关闭 |
| 主手拿指定工具潜行右键作物 | `farmersdelight.use.crop_inspection`，无需指令权限 | `crop-inspection.enabled` 关闭 |

`/fd info` 优先查询主手物品。空手或关闭 `food-information.enabled` 时，准星可检查受支持的作物和已开启 `station-inspection.enabled` 的工作站。工作站另查交互权限和领地保护。作物工具、距离和可见范围见[首要配置项](first-config.md#工作站与作物检查)。

`/fd effects farmersdelight:comfort` 查询提供舒适效果的食物。`/fd effects` 是玩家图鉴，管理员发放效果使用 `/fd buff give`。食物图鉴可用以下筛选。

```text
/fd collection all
/fd collection eaten
/fd collection uneaten
/fd collection category <分类ID>
/fd collection addon <命名空间>
/fd collection effect <效果ID>
/fd collection search <名称或物品ID>
```

省略筛选会恢复本次在线期间的浏览状态。`eaten` 与 `uneaten` 需要 `food-collection.track-consumption`。分类短名默认使用 `farmersdelight:` 前缀。`addon` 使用物品命名空间。搜索匹配 ID、登记名称和可解析的中英文显示名，支持空格，最多 96 个字符。此搜索独立于 `recipe-search.enabled`。

使用 `pot`、`board` 或附属的完整工作站类型 ID，通过 Tab 选择已解锁的配方。省略分享对象只向自己显示预览，可复制直接查看指令。指定玩家只发给一位可见的在线玩家。`share off` 拒收，`share on` 恢复接收。接收及点击时重新检查权限和解锁，分享不会授予配方。`save` 对已收藏的配方保留收藏状态。

```text
/fd track <类型> <配方ID>
/fd track amount <成品数>
/fd track show
/fd track clear
```

每人追踪一个配方。`/fd track` 与 `show` 都打开清单，`clear` 清除目标。规划和追踪按成品数量计算，默认 1 份，上限默认 64。追踪展开路线还需开启规划并保留规划权限。详见[规划操作](../../player-guide/zh-cn/food.md#规划材料与追踪配方)和[占位符及设置](first-config.md#材料追踪与多级规划)。

## 反馈问题时先查版本

1. 输入 `/fd version`。普通玩家能看到插件版本和发布渠道。管理员还能看到构建编号、提交短码、API 修订号、Minecraft、服务端、Java、实际 CraftEngine 版本和最低要求（本构建为 `26.8.2`）。
2. 将鼠标移到插件名上查看「兼容性」。列表会直接标出「缺少接口」，并注明所需的最低修订号或一项可安全显示的缺失能力 ID。控制台会在每个插件后面列出兼容性。页码从 1 开始，例如 `/fd ver 2`。控制台省略页码时列出所有行。
3. 玩家管理员点击「复制诊断信息」后，把纯文本、复现步骤和预期结果粘贴到反馈中。控制台管理员可直接复制版本输出。`local` 表示没有指定构建号，`unknown` 表示字段不可用或不适合复制。诊断按钮只汇总固定的构建、环境和插件字段。请单独检查准备附加的日志，去掉地址、玩家信息和凭据。

**如何理解附属状态**

- **已启用附属** 包括注册了附属描述、内容、配方类型、状态效果、调试工具或统计功能的插件。多项注册只计一次。VillagersDelight 可独立声明附属身份，无需开启收割统计。
- **关联插件** 声明了 FD 依赖，尚未检测到注册。
- **未启用** 只列出服务端仍可识别的插件。若找不到某个插件，先查看启动日志。
- **兼容性** 只按已注册附属声明的最低 FD 修订号和所需功能判断。「正常」表示要求均满足，「缺少接口」表示至少一项缺失。没有声明时显示「未知」。仅依赖 FD 但未注册的关联插件单独统计，不直接判为不兼容。该结果不检查服务端版本或资源包是否正常加载。
- 附属可独立选择版本号。判断兼容性请查看[各附属的 API 要求](../../api-docs/zh-cn/farmersdelight-api.md)和实际能力。没有统计入口的附属仍可正常运行。

## 快速排查

管理员可以在 `/fd stats` 里点击「诊断」，也可直接执行 `/fd stats doctor`（控制台输入 `fd stats doctor`）。可查看默认配方数量、配方发现、读取队列、待保存玩家、异步任务和数据包重启提示。即使关闭配方发现，存储错误仍会显示。异步拒绝数从启动开始累计。

`/fd version` 和 `/fd stats doctor` 使用相同的附属统计口径。「满足声明」「缺少 API」「未验证声明」三项之和等于已启用且已注册的附属数。停用插件和仅声明依赖的关联插件单独计数。

FD 异步检查工作站恢复目录中的前 256 项。`+` 表示下限，`?` 表示未知。请人工核对物品是否已发放，命令不会重放存档。

## 运行统计

`/fd stats` 用于排查运行状态和性能。要在计分板上显示玩家取餐份数、全服果酱产量等累计数据，见[玩法统计与占位符](statistics.md)。

`/fd stats` 显示活跃方块、当前世界厨锅、待加入和待移除数量、异步任务与采样状态。控制台的当前世界一项显示不适用。采样分为未启动、进行中和已有结果。玩家默认每页 7 行，控制台不指定页码时输出全部。

| 指令 | 用途 |
| --- | --- |
| `/fd stats doctor` | 采样期间也可执行只读检查。点击「运行统计」返回概览，点击「刷新」重新诊断 |
| `/fd stats details [页码]` | 查看调度、异步任务、已采样功能和厨锅热点等数据 |
| `/fd stats profile [tick数] [功能]` | 玩家或控制台启动全服采样。默认 `200 all`，一次只能运行一轮 |
| `/fd stats addon [--page=N]` | 列出已注册的统计扩展 ID，玩家可点击查看 |
| `/fd stats addon <ID> [页码]` | 控制台读取全局计数，游戏内读取扩展状态和全局计数。例如安装 BAC 并注册酒桶扩展后可用 `/fd stats addon keg` |

功能耗时可能重叠，不能直接相加得到 MSPT。见[性能采样与调节](performance.md)。

## 配方与解锁

`/fd recipe` 打开配方界面。可以指定 `cooking_pot`、`cutting_board`、`special`、`book` 或附属配方类型。短名冲突时用包含命名空间的完整 ID。`pot`、`cookingpot` 对应厨锅，`board`、`cuttingboard` 对应砧板，`special_recipes` 对应特殊配方。`addon`、`addons`、`recipebook` 也可打开附属配方书。

搜索和收藏是[两个独立模块](first-config.md#配方搜索与收藏)，**默认都关闭**。关闭的模块不提供对应指令和 Tab 补全。

### 搜索与手持查询

开启 `recipe-search.enabled` 后，搜索默认查厨锅，也接受 `board` 和已注册附属的完整类型 ID。附属手持查询比对展示输入物品，可能无法覆盖全部替代材料。

输入 `/fd recipe search pot 胡萝卜` 可以按原料名查到蔬菜汤等料理。厨锅和砧板会检查配方 ID、成品名、直接原料、可选原料及标签 ID。每个标签只检索预览中的前四个物品名。查特定替代材料时，可手持它运行 `/fd recipe hand pot` 或 `/fd recipe hand board`。

### 收藏与最近查看

开启 `recipe-favorites.enabled` 后，`/fd recipe favorites` 和 `/fd recipe recent` 默认查看厨锅，末尾加 `board` 可查看砧板。每名玩家在每种工作站最多保存 64 条收藏和 12 条最近记录。暂时不可见的配方仍占用收藏额度。右键可见的已收藏配方即可逐条取消。

要清空本人某个工作站的**全部收藏**（含隐藏条目），执行 `/fd recipe favorites clear pot` 或 `/fd recipe favorites clear board`。核对工作站和数量，在 30 秒内点击「确认清除」，也可在原命令末尾加 `confirm` 再执行。收藏列表变化、FD 配置重载或确认过期后需重新发起。清空不会影响最近查看、另一工作站或其他玩家的收藏。

### 配方发现

```text
/fd recipe discovery status [玩家] [--page=N]
/fd recipe discovery list [类型] [玩家] [--page=N]
/fd recipe discovery unlock <类型> <配方ID或all> [玩家]
/fd recipe discovery lock <类型> <配方ID或all> [玩家]
/fd recipe discovery unlock all [玩家]
/fd recipe discovery lock all [玩家]
```

`status` 按类型汇总，玩家可点击一行查看已解锁列表。`list` 默认查厨锅。目标可用在线玩家名、已有缓存的玩家名或 UUID。玩家省略目标时查自己，控制台须指定目标。`unlock` 和 `lock` 分别解锁和重新锁定，回执区分实际变更和跳过。关闭配方发现后命令仍会写入进度，重新启用后才影响玩家。

## 状态效果

```text
/fd buff list [页码]
/fd buff give <玩家> <效果ID> [秒数] [等级]
/fd buff clear <玩家> [效果ID]
```

例如 `/fd buff give @s farmersdelight:comfort 100 1` 给自己 1 分 40 秒的舒适 I。默认 30 秒、I 级。效果可使用完整 ID 或唯一短名，短名冲突时必须使用完整 ID。Tab 补全只列出完整命名空间 ID，唯一短名仍可手动输入。`add` 和 `grant` 等同于 `give`，`remove` 等同于 `clear`。省略清除目标的效果 ID 会清除该玩家的所有 FD 注册效果。

目标可以是在线玩家、`@a`（所有在线玩家）或 `@s`、`@p`（均为执行命令的玩家）。悬停查看完整 ID，点击列表项可预填给予指令。批量回执区分成功、失败和跳过的玩家，清除时另计实际移除的效果数。

## 调整颜色与升级语言文件

在 `plugins/FarmersDelight/lang/zh_cn.yml` 或 `en_us.yml` 中编辑 `general.prefix` 和 `command.*`，执行 `/fd reload lang` 应用。保留 `{prefix}`、`{player}` 等占位符。MiniMessage 颜色写在语言模板里，命令参数按普通文本填入。升级时 FD 对需要改写的语言文件做备份，补充缺失键并更新能识别的旧默认值，保留已编辑的译文。自定义消息缺少新字段时，可对照随包语言文件补上。

## 重载与清理

`/fd reload` 默认只重载 `config`。目标还有 `gui`、`lang`、`recipes`、`advancements`、`loot`、`enchant`、`damage`、`tags` 和 `all`。`recipes` 与 `all` 会等待配方发布结果。悬停查看耗时详情，控制台直接显示。若提示正在重载或冷却，请等本轮结束后再试。CE 资源包更新和替换 JAR 的操作见[故障排查](troubleshooting.md)。

`/fd cleanup` 会清除失去归属的代理展示，并通知附属执行清理。执行前确认确实需要清理，完成后查看本体和附属各自报告的数量。

VillagersDelight 独立提供 `/vd`（`/villagersdelight`）和 `/vd help`。`/vd reload` 需要 `villagersdelight.reload`，`/vd inv [村民UUID]` 需要 `villagersdelight.inventory` 且仅玩家可用。两项权限默认授予管理员。省略 UUID 时选取面向的村民。
