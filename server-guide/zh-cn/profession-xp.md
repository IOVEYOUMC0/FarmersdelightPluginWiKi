# 职业经验与技能经验

[English](../en/profession-xp.md)

**想奖励取餐的玩家，就配 FD 工作站奖励。想奖励吃菜的玩家，就配 CE 食用事件。** 例如小明从厨锅输出槽取菜交给小红吃，若两处都配置了职业经验，取餐奖励会发给小明，食用奖励会发给小红。原版经验球则在工作站附近生成，其他玩家也能拾取。

| 想奖励的动作 | 配在哪里 | 关键字段 | 生效命令 |
| --- | --- | --- | --- |
| 玩家破坏成熟作物、食用指定食物 | CE 方块或物品的 `events` | `type: leveler_exp`、`plugin`、`leveler`、`count` | `/ce reload all` |
| 玩家从厨锅输出槽取餐、附属工作站调用 FD 结算 | `plugins/FarmersDelight/config.yml` 的 `experience-reward` | `mode`、`levelers` 列表中的 `plugin` 和 `target` | `/fd reload config` |

先安装所选技能插件，完整重启并确认 CraftEngine 已接入它。下方的 `Cook` 和 `cooking` 是示例 ID，请换成服内真实的职业 ID，保留大小写和分隔符。Folia 服还需确认目标插件支持所用版本。

## CE 职业经验函数

`leveler_exp` 是 CraftEngine 内置函数。以下片段放在 `plugins/CraftEngine/resources/<包名>/configuration/` 下**已有的单个定义内**。让 `events` 与该定义的 `settings` 同级。若已有相同事件，把函数追加到它的 `functions` 列表，保留原来的动作和模板。

### 破坏成熟洋葱时给农业经验

以 `crops.yml` 中 `blocks` 下的 `farmersdelight:onions` 为例。洋葱成熟时 `age` 为 3，破坏时向 AuraSkills 申请 5 点农业经验。

```yaml
events:
  - on: block_break
    functions:
      - type: leveler_exp
        plugin: auraskills
        leveler: farming
        count: 5
        conditions:
          - type: match_block_property
            properties:
              age: 3
```

先用普通工具分别破坏一株幼苗和一株成熟洋葱。只有成熟株应触发这条奖励。换作物时按该方块的实际成熟属性修改条件。右键采摘或村民收割可能绕过玩家破坏事件。

### 食用指定食物时给 Jobs 职业经验

以煎蛋为例，在 `items.yml` 的 `items` 下找到 `farmersdelight:fried_egg`，将以下事件与它的 `data` 对齐。测试玩家先加入 `Cook` 职业，在饥饿时吃一个煎蛋，检查 Jobs Reborn 中的职业经验是否增加了 2 点。换成其他食物时也要检查模板里的 `consume`，避免改动共享模板后给多种食物都加上奖励。

```yaml
events:
  - on: consume
    functions:
      - type: leveler_exp
        plugin: jobs
        leveler: Cook
        count: 2
```

要改成别的职业，修改函数中的 `plugin`、`leveler` 和 `count`。例如给 MMOCore 的烹饪职业发 3 点，就填 `plugin: mmocore`、`leveler: cooking`、`count: 3`。省略玩家选择器时，CE 使用事件中的玩家。`target` 在 CE 函数里用于选择玩家。没有玩家的事件不能靠这段配置给某位玩家发经验。

**注意事件时机。** CE 在事件处理过程中执行函数。后续监听器取消动作时，已经发出的经验不会自动撤回。缺少对应插件时，直接调用 CE 函数可能报错。停用插件前先移除相关函数并重载 CE。FD 的 `mode: none` 只控制工作站奖励。

## FD 工作站奖励

在 FD 的 `config.yml` 顶层修改已有的 `experience-reward`，下面三份示例选一份。覆盖原来的 `levelers: []`，同一层只保留一个 `levelers` 键。厨锅配方里的 `experience` 仍填数值。修改 FD 配方文件后另执行 `/fd reload recipes`。

### 只给 MMOCore 职业经验

```yaml
experience-reward:
  mode: levelers
  levelers:
    - plugin: mmocore
      target: cooking
      multiplier: 2.5
```

`cooking` 必须是 MMOCore 中已定义的 profession，经验记入该职业。以默认牛肉炖菜的 `experience: 1.0` 为例，连续完成两批再首次成功取餐，基数为 2，FD 向 MMOCore 申请 5 点职业经验，不生成原版经验球。

### 原版经验球加固定 Jobs 奖励

```yaml
experience-reward:
  mode: both
  auraskills:
    skill: farming
    chance: 0
  levelers:
    - plugin: jobs
      target: Cook
      amount: 4
      chance: 1
```

每次有正基数的结算，按基数生成经验球，并向 Jobs 申请固定 4 点经验。`chance: 0` 关闭默认的 AuraSkills 农业奖励。如果已有多条旧奖励，也要逐条检查。

### 原版经验球加概率型 AuraSkills 奖励

```yaml
experience-reward:
  mode: both
  levelers:
    - plugin: auraskills
      target: farming
      amount: 5
      chance: 0.25
```

每次有正基数的结算有 25% 概率额外申请 5 点农业经验。概率只作用于这条奖励。验证时先设 `chance: 1`，确认每次能收到，再改回 `0.25`。

## 模式和结算规则

| `mode` | FD 发放内容 |
| --- | --- |
| `vanilla`（默认） | 原版经验球，基数的小数部分按概率进位 |
| `levelers` | 仅按 `levelers` 列表发放 |
| `auraskills` | 仅使用旧的 `auraskills` 段。普通奖励经 CE，`raw: true` 走 AuraSkills 原始经验接口 |
| `both` | 原版经验球和已配置的技能奖励。列表含有效的 `plugin: auraskills` 项时，整段旧 AuraSkills 奖励停用 |
| `none` | 关闭 FD 工作站奖励，保留只读结算事件 |

- **经验计算**要求基数为有限正数。`multiplier` 须为有限非负数，默认为 1，用累计基数乘以此倍率。`amount` 是固定正数，优先于倍率。`chance` 默认 1，填 0 关闭该项，大于 1 时按百分数计算。`0.25` 和 `25` 都表示 25%，`1` 是必定触发。每行单独判定一次，重复行会重复发奖。实际到账还取决于目标插件。
- **玩家从厨锅输出槽成功取餐时**会结清所有未领批次，即使只取一份。没有新批次时再取不会重复给经验。手持容器直接盛取待装餐、装碗搬运和漏斗抽取都不领经验。未领批次随锅保存，缺少记录的旧存档无法从剩余份数推算。移除厨锅时仅在启用经验球的模式下释放未领原版经验。
- **酒桶等附属工作站**调用 [FD 结算 API](../../api-docs/zh-cn/events.md#professioncookingexperienceevent) 时也遵循这些设置。炉灶、煎锅、砧板的职业经验事件只提供通知，砧板基数为零。附属应在确认交付后调用一次 API，避免从事件监听器再发同一笔奖励。
- **可用插件**以服内实际注册为准。CE 26.9.2 的来源包括 `auraskills`、`aureliumskills`、`ecojobs`、`ecoskills`、`jobs`、`mmocore`、`mcmmo` 和 `minecraft`。FD 跳过缺失的来源，不会自动改发经验球。`minecraft` 直接给整数经验，在 `both` 下会和原版经验球叠加。
