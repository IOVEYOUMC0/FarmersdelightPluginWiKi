
[English](../en/food.md)
# 食物

农夫乐事为游戏带来了整整一间厨房的新食物——上百种物品，从你种植或切割出的生食材，到亲手烹调的成品菜肴。本页讲解这些食物的运作方式，好让你知道该吃什么、为什么吃。它并不逐一罗列每样物品，而是把它们归成几大类，并给出经过核实的示例。

## 饱食度与饱和度如何运作

每样食物入口时都会恢复两样东西：

- **饱食度（Nutrition）**——补满你的饥饿条。每 1 点相当于半个鸡腿，所以饱食度为 `6` 的食物能填满三个完整鸡腿。
- **饱和度（Saturation）**——一份隐藏储备，它会在你可见的饥饿条之前被优先消耗。食物的饱和度越高，你在重新变饿之前能奔跑、跳跃、战斗的时间就越长。这正是一顿像样的熟食能让你保持饱腹远超其饥饿条数值所暗示时长的原因。

一份省事的小零食只补一点饥饿、几乎不补饱和度；一顿正经熟食则两者都补得足。举例：

| 食物 | 饱食度 | 饱和度 |
|------|--------|--------|
| `farmersdelight:tomato` | 1 | 1 |
| `farmersdelight:fried_egg` | 4 | 3.5 |
| `farmersdelight:hamburger` | 11 | 17.6 |
| `farmersdelight:beef_stew` | 12 | 16 |

表中数值来自内置食物配置，实际恢复量还受饥饿值和饱和度上限影响。可通过 `/fd info` 确认当前服务器的数据。

多数食物只有在饥饿条未满时才能食用，与原版完全一致。少数标注为「随时可食」的食物即使饥饿条已满也能吃下——例如 `farmersdelight:melon_popsicle` 和 `farmersdelight:glow_berry_custard`，以及所有饮料。

## 食物分类

### 生食材与原料

你种植或采集来的作物，可直接生吃，也可用于配方。单吃饱食度都不高——它们真正的价值要在烹调后才显现。示例：`farmersdelight:cabbage`（4 / 2）、`farmersdelight:tomato`（1 / 1）、`farmersdelight:onion`（2 / 1），以及 `rice`、`rice_panicle` 和各类种子物品。

### 小刀切件

在**切菜板**上用小刀处理肉类或农产品，会把它切成更小的份——你能从一份掉落物里多做几顿饭，代价是每块的数值更低。示例：`farmersdelight:minced_beef`（2 / 1.2）、`farmersdelight:chicken_cuts`（1 / 0.3）、`farmersdelight:bacon`（2 / 1.2）、`farmersdelight:cod_slice`（1 / 0.2）、`farmersdelight:salmon_slice`、`farmersdelight:mutton_chops`、`farmersdelight:cabbage_leaf`。

生鸡肉切件与生鸡肉本身风险相同：生吃 `farmersdelight:chicken_cuts` 有几率让你陷入饥饿效果。请先把切件煮熟。

### 熟制主食

把切件放进熔炉、烟熏炉、篝火或**煎锅**里烹熟，就成了顶饿的主食：`farmersdelight:cooked_bacon`（4 / 6.4）、`farmersdelight:beef_patty`（4 / 6.4）、`farmersdelight:cooked_chicken_cuts`（3 / 3.6）、`farmersdelight:cooked_cod_slice`、`farmersdelight:cooked_salmon_slice`、`farmersdelight:cooked_mutton_chops`、`farmersdelight:fried_egg`（4 / 3.5）。火腿是用小刀击杀猪和疣猪兽的掉落物：`farmersdelight:ham`（5 / 3）烹熟后变为 `farmersdelight:smoked_ham`（10 / 16）。

### 手持餐与三明治

在工作台上组装的快捷高价值餐点，是绝佳的旅行口粮。`farmersdelight:hamburger`（11 / 17.6）、`farmersdelight:chicken_sandwich`（10 / 16）、`farmersdelight:bacon_sandwich`（10 / 16）、`farmersdelight:egg_sandwich`（8 / 12.8）、`farmersdelight:mutton_wrap`（10 / 16）、`farmersdelight:dumplings`（8 / 12.8）、`farmersdelight:barbecue_stick`（8 / 14.4，吃完返还一根木棍）、`farmersdelight:kelp_roll`（12 / 12）。

### 汤、炖菜与熟制餐

这是整个整合包的核心，在**炖锅**中烹制、用碗盛装（吃完后碗会返还给你）。它们是游戏里最顶饿的食物，且大多数会授予**滋养（Nourishment）**效果——详见 [效果](effects.md) 页。示例：`farmersdelight:beef_stew`（12 / 16）、`farmersdelight:vegetable_soup`（12 / 16）、`farmersdelight:noodle_soup`（14 / 20）、`farmersdelight:mushroom_rice`、`farmersdelight:cooked_rice`（6 / 5）。

### 沙拉

`farmersdelight:mixed_salad` 和 `farmersdelight:fruit_salad`均恢复 8 点饥饿值和 10 点饱和度。`farmersdelight:nether_salad`（5 / 4）可食用，但有几率让你反胃（Nausea）。

### 甜点与烘焙

派、蛋糕和曲奇。`farmersdelight:sweet_berry_cookie` 和 `farmersdelight:honey_cookie`（均为 2 / 0.4，一次合成 8 个）、`farmersdelight:cake_slice`（3 / 3，给予短暂速度提升）、`farmersdelight:pie_crust`（2 / 1，各类派的基底）。

### 饮料

瓶装饮料，像喝药水一样饮用，可叠加至 16 个，且随时都能饮用：

- `farmersdelight:apple_cider`——给予伤害吸收。
- `farmersdelight:melon_juice`——立即恢复少量生命。
- `farmersdelight:hot_cocoa`——从当前负面效果中随机移除一个，保留其它效果。
- `farmersdelight:glow_berry_custard` 恢复 8 点饥饿值和 9 点饱和度，并给予短暂的发光效果。
- `farmersdelight:milk_bottle`——更轻量的牛奶。随机移除一个状态效果（见 [效果](effects.md)），饮后留下一个空玻璃瓶。

### 动物饲料

用在动物身上而非自己食用的特殊食物。`farmersdelight:dog_food` 喂给已驯服的狼，会给它速度和力量；`farmersdelight:horse_feed` 用在马、驴或骡身上，会给予速度和跳跃提升，并能吸引它们跟随你。

## 可放置的宴席食物

有些菜肴分量足够大，可以作为共享的**宴席**方块放到世界中，供多名玩家取用。对放置好的方块潜行右键或空手右键（盛炖菜时手持一个碗）即可取走一份；每份宴席在用尽前可供取用四次。

宴席方块包括：

- `farmersdelight:roast_chicken_block`
- `farmersdelight:stuffed_pumpkin_block`
- `farmersdelight:honey_glazed_ham_block`
- `farmersdelight:shepherds_pie_block`
- `farmersdelight:gleaming_salad_block`
- `farmersdelight:rice_roll_medley_block`

`farmersdelight:apple_pie`、`farmersdelight:sweet_berry_cheesecake`、`farmersdelight:chocolate_pie` 也可放置切块，原版的 `minecraft:pumpkin_pie` 可在潜行时放置。一整个派可切出四块。`farmersdelight:apple_pie_slice` 恢复 5 / 5，`farmersdelight:pumpkin_pie_slice` 恢复 3 / 2，两者都会给予短暂的速度提升。

可放置的物品会在其提示文本中显示 **Placeable** 标记。

## 食物从何而来

- **种出来**——卷心菜、番茄、洋葱和稻米都是新作物；种植与收获方式见本指南的作物章节。
- **切出来**——在切菜板上用[小刀](knives.md)把生肉和鱼切成切件。
- **煮出来**——炖锅（汤与炖菜）、煎锅（快速煎炒）和炉灶（一个可在其顶上烹饪的热源）把食材变成成品餐。
- **杀出来**——用小刀能让动物额外掉落食材，包括从猪身上得到的火腿。
- **换出来**——农民村民和流浪商人会交易新作物与种子。

## 查询食物和记录品尝进度

主手拿着物品执行 `/fd info`。将鼠标移到中间的图标上，可以查看已知的饥饿值、饱和度、食用时间、效果与返还容器。下方列出当前可查看的获取配方和用途。命名牌列出已知标签，收纳袋列出部分配方可接受的替代品。

执行 `/fd effects` 可按效果类型浏览。用 `/fd effects farmersdelight:nourishment` 查找提供滋养的食物，例如牛肉炖。`/fd recipe effect farmersdelight:nourishment` 也能打开相同列表。用 `/fd effects minecraft:absorption` 可查看苹果酒等提供伤害吸收的食物。百分比表示每次食用的触发概率。条件效果还可能取决于脚本或玩家状态。获得和解除同一种效果会分开列出。

服主开启图鉴后，可从配方主菜单或 `/fd collection` 进入。当前在线期间会保留上次的筛选、排序和页码。左键点击食物可打开有权查看的制作配方，右键查看详情。点击漏斗切换排序，点击望远镜后按聊天提示输入搜索词。

| 目标 | 示例 |
| --- | --- |
| 清除筛选 | `/fd collection all` |
| 查找已品尝或未品尝的食物 | `/fd collection eaten` 或 `/fd collection uneaten` |
| 按汤类或命名空间筛选 | `/fd collection category soup` 或 `/fd collection addon farmersdelight` |
| 按效果筛选 | `/fd collection effect minecraft:speed` |
| 搜索 ID 或已收录的中文、英文名称 | `/fd collection search 牛肉炖` |

品尝记录、配方解锁和收藏互相独立。开启记录后才显示次数及品尝筛选。历史记录暂时不可用时，可稍后点击时钟重试。完成度只计算当前符合图鉴条件的食物。

## 查看和分享配方

空手对准工作站或作物执行 `/fd info`。厨锅会显示热源和容器状态，炉灶和煎锅只列出你放入的料理。没有资源包时可以使用原版图标预览。背包和锅内的真实物品、世界中的方块仍需要服务器资源包才能正确显示。

解锁牛肉炖后，使用 `/fd recipe view pot beef_stew` 打开配方。点详情中的分享按钮或运行 `/fd recipe share pot beef_stew` 可私下预览卡片并复制指令。点发送后填一位在线玩家的名字。双方都需有查看和分享权限，接收者仍要自行解锁。卡片可按服务器设置提供查看、追踪和收藏操作。`/fd recipe share off` 拒收分享，重进仍然有效。`/fd recipe share on` 恢复接收。

图鉴的品尝次数可以跨重启保留。筛选、重复填充和原料偏好只在本次在线期间保留。追踪目标能否跨重启恢复取决于服主设置。

## 规划材料与追踪配方

这两项功能由服主独立开启。进入已解锁的配方详情后，点击书本规划原料，点击指南针追踪一个目标。也可以用下面的指令，类型填 `pot`、`board` 或附属工作站的完整 ID。

| 操作 | 指令 |
| --- | --- |
| 按成品数量规划，省略数量时为 1 | `/fd recipe plan <类型> <配方ID> [数量]` |
| 设置或替换唯一的追踪目标 | `/fd track <类型> <配方ID>` |
| 修改成品数量 | `/fd track amount <数量>` |
| 查看清单 | `/fd track` 或 `/fd track show` |
| 停止并清除保存的目标 | `/fd track clear` |

在规划页选择 1、8、16、32 或 64 份，也可以逐份调整。一次能做 3 份的配方，目标为 4 份时需要做两次。界面显示预计多出的成品、可确定的返还物和工具使用次数。容器按盛装份数计算，返还物单独列出。

同一把刀可在符合条件的步骤间共用剩余耐久。清单按每次消耗一点耐久估算，不预支耐久附魔的随机收益。若现有工具耐久不足，缺口表示至少还需一把合适的工具，请按预计使用次数检查备用工具的耐久。

点击工作台切换直接原料与基础原料，左键某行展开或收起，右键切换可用路线。点击箱子选择是否扣除背包库存。材料行的数字表示实际分配量，多余的同种食材不会抵消别的缺口。追踪此路线后会按实际背包更新，第一次备齐时点击提示可回到目标配方。刷新按钮可重新读取清单。

只有可见且能保证产出的配方可用作子路线。遇到循环、未解锁配方、预算上限或无法继续加工的材料，先按直接材料准备。附属配方标为估算时，特殊条件和额外材料请以工作站为准。规划和追踪只负责计算，制作仍需你亲自操作。

## 手持烤串

在已点燃的热源旁手持生肉串或生蔬菜串，按住右键烧烤，主副手均可。烧烤时第一人称模型向前伸出，松手或中断后恢复普通外观。BBQD 的生烤串也支持；普通生牛肉、鸡肉和马铃薯仍用篝火等方式加工。
