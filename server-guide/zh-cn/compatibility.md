# 兼容性矩阵

[English](../en/compatibility.md)

本页写明当前构建经过哪些环境验证、与哪些插件集成、以及明确不支持什么。**已验证**表示该路径在记录的轮次里
实际跑过（记录在工作区 `verification-records/`）；**支持**表示代码路径存在、按预期可用，但最近没有重新验证。

## 核心环境

| 项目 | 版本 / 范围 | 状态 |
| --- | --- | --- |
| 服务端 | Paper 或 Folia 1.21.5+ | 支持；Folia 调度按区域归属 |
| Java | 1.21.5–1.21.11 用 21；26.1+ 用 25 | 支持 |
| CraftEngine | 默认编译目标 26.9.1，声明 26.8.2+ | 26.12 开发构建已在 Paper 26.4 和 26.4.1 启动，详见[运行要求](requirements.md) |
| Folia 区域工作（锅 tick、漏斗传输、GUI 写入） | 当前 Folia 构建 | **尚未在真实 Folia 服务端验证**；使用[故障排查](troubleshooting.md#folia-并发压力检查清单)中的手动清单 |
| 资源包 | 必需，由 CraftEngine 生成 | 支持；玩家无需客户端模组 |

## 可选插件集成

| 插件 | 方向 | 提供什么 | 状态 |
| --- | --- | --- | --- |
| PlaceholderAPI | FD → PAPI | `%farmersdelight_buff_*%`、`%farmersdelight_api_version%`、`%farmersdelight_discovery_enabled%`、`%farmersdelight_discovered_*%` | 支持 |
| UltimateAdvancementAPI | FD → 它 | 进度页。缺少自动布局接口时使用声明坐标，缺少组件显示构造器时使用英文文本 | [项目分支已联测](requirements.md)，上游原版的回退路径仅核对了源码 |
| AuraSkills | FD → 它 | 厨锅技能经验（可配置奖励） | 支持 |
| Leveler | FD → 它 | [厨锅与 CE 事件的职业经验](profession-xp.md) | 支持 |
| MMOItems、ItemsAdder、Nexo、Oraxen | FD ← 它们 | 经 CraftEngine `ItemSource` 的外部物品来源；把 provider 名加入 `external-item-sources` 即可识别手持物品 | 支持 |
| CustomFishing | FD ← CF | [按注册 ID 把指定鱼加入厨锅配方](first-config.md#用-customfishing-的鱼做炖鱼)，默认关闭 | 按 2.3.24 API 编译，核对 2.3.29 源码，待实服联测 |
| CustomCrops | FD ← CE 花盆方块 | [按干湿、加速肥花盆的不同 ID 调整自然生长](block-behaviors.md#用-customcrops-花盆控制浇水和生长速度)，逐种作物配置 | 间接兼容，参考 3.6.59 配置，待实服联测 |
| WorldGuard | FD → 它 | 总开关 `farmersdelight-use` 与每个工作站一个 flag；附属可注册自己的 flag | 支持 |
| 其他领地/圈地插件（GriefPrevention、Lands、Towny、Residence 等） | FD ← CE | 经 CraftEngine 自带 AntiGriefLib provider 检查，工作站使用与采收尊重领地 | 支持 |
| Kaleidoscope Cookery（森罗物语） | 双向 | 菜谱投料、标签导入、刀具互认、点燃炉灶供热、高汤锅配方回退 | [可分别配置](first-config.md#森罗物语菜谱自动投料)，高汤锅需要对方提供匹配事件 |
| Brewin' And Chewin'、End's Delight、Crabber's Delight、Barbeque's Delight | FD ← 附属 | 附属内容与工作站通过 FD API 接入 | 支持（各自是独立插件） |
| VillagersDelight | 独立插件 | 农民种植/收割 CE 作物与社交分食 | 支持（非必需） |

### CraftEngine 26.12.3 发包变化

FD 在启动时按 CE 接口选择发包方式。展示实体、手持物品同步和配方解锁提示共用这一适配。26.12.2 与 26.12.3 的离线测试覆盖了展示包顺序、移除和失败恢复。升级后请用客户端检查工作站物品的显示与消失、手持煎锅恢复和解锁提示。

## CraftEngine 26.12 联动实测

- **附属**　两版 Paper 均识别 7 份附属描述。村民背包占位槽与播种检查通过。WorldEdit 复制酒桶后，源与副本在重启后仍保留各自的库存。
- **客户端模组与 Jade**　开启 `resource-pack.generate-mod-assets` 可生成 CE 编号方块的名称。使用更新后的 RusticDelight 内容包目录，两版 Paper 上测试组合的 393 个方块均已注册，3,472 个状态编号都能匹配英文与简体中文名称。Jade 实际显示仍待客户端验证。
- **区块与厨具**　隔离服开启异步快照。在 Paper 26.4 和 26.4.1 使用 WorldEdit 7.4.7 Beta 1，在 Purpur 26.3 使用 FAWE 2.16.3。通过编辑器 API 将锅、砧板和煎锅复制到已加载区块后，重启前后均读到预期库存。FAWE 在 26.4 系列上的行为待验。
- **命令**　两版 Paper 均出现 CE 的 Brigadier 注册警告，控制台可以执行 `fd version`。玩家命令补全待验。

### 基岩版接入

1. **核对协议。** Geyser 2.12.2-b1351 使用 Java 26.3 协议。本轮使用 Purpur 26.3 作为后端。部署到 26.4 或 26.4.1 前，先核对[支持的协议](https://geysermc.org/wiki/geyser/supported-versions/)，确认后端接受网关使用的 Java 版本。
2. **配置连接。** 基岩版 26.60 起使用 [NetherNet](https://geysermc.org/blog/preparing-for-nethernet/)。使用内置信令时，基岩版入口需要可达的 TCP 信令端口和 UDP 游戏端口。两者可使用相同的端口号。分开配置时，客户端填 TCP 信令端口。局域网测试可将入口绑定到指定网卡的地址，避免只绑定回环地址。同机 Java 后端仍可仅监听回环地址。
3. **转换资源包。** 在 CE 的 `config.yml` 中开启 `bedrock.enable` 和 `bedrock.ui.convert-java-textures`。在 `resource-pack.workflows.default.steps` 的 `zip` 后加入 `generate_bedrock_pack`，将 `input` 设为上一步的 ZIP 路径，`output` 可设为 `./generated/craftengine.cedata`。配置生效后运行 `/ce workflow default`。
4. **同步到网关。** 给接收玩家连接的 Geyser 安装匹配的 CE 扩展，把生成的 `craftengine.cedata` 放入该实例的 `extensions/craftengine/data/`，重启 Geyser。更改布局或更新 CE 和扩展后，重新转换并同步。
5. **用基岩版客户端验收。** 进服后确认主资源包已应用。Java 资源包状态和 CE 扩展握手都无法证明这一点。使用口袋版界面时，`bedrock.container.pocket-layout` 设为 `classic` 可检查厨锅背景和槽位对齐，设为 `native` 则使用双栏布局并移除背景图。两种布局都要试放食材、重开厨锅核对数量并检查图鉴翻页。
6. **检查 Buff 显示。** 使用默认的 [`icon_hud`](first-config.md#buff-图标与药水粒子) 时，已与 CE 基岩版扩展握手的连接应显示纯文字和原生 BossBar。让两个效果同时生效，检查进度条是否反映同一行中最低的剩余时长比例。

**多道菜都显示成汤碗或牛排？** 先打开 `/ce` 查看自定义图标。如果这里显示正常，检查 FD 的 `food-information.icon-mode` 和 CE 扩展是否完成握手。Java 版和基岩版玩家同服时建议保留 `AUTO`。旧版 FD 的 `AUTO` 只检查 Java 资源包状态，可能把不同菜品显示成同一种原版物品。

**实机范围。** 基岩版 26.71 玩家通过 Geyser Standalone 2.12.2-b1351 登录了 Purpur 26.3 后端，CE 和网关扩展均为 26.12。`/ce` 显示了自定义背景和图标。测试服临时切换到 `PACK` 后，配方列表恢复了菜品图标。底栏改用透明装饰后，截图中不再有重叠的箭头和玻璃板。手动选择 `bossbar` 和 `stacked` 后，玩家同时看到了舒适和滋养的独立倒计时。原版药水效果仍显示在右侧。恢复默认 `icon_hud` 并重连后，玩家看到了「榴莲味」的文字计时和白色进度条。佩戴水果乐事的榴莲头盔时，这个效果每秒续至 2 秒。在默认设置下同时给予舒适和滋养各 90 秒后，玩家反馈显示正常。菜单 `AUTO`、厨锅布局和菜单点击仍需实机确认。

CE 26.12.4-SNAPSHOT 仅验证了转包结果和字形图集。部分资源路径较长，请留意客户端导入警告，并检查转换时缩小的煎锅模型和点击位置。

## 明确不集成及原因

| 领域 | 现状 |
| --- | --- |
| 客户端模组（JEI/EMI） | 不适用：配方查看器与编辑器是服务端 GUI。 |
| 地图渲染（Dynmap/BlueMap） | 自定义方块是 CraftEngine 状态，不是可渲染的原版方块。 |
| CoreProtect / Prism 日志 | FD 方块变更不经这些插件记录；需要时用其自定义方块支持。 |
| 经济（Vault） | 未实现经济挂点。 |
| 任务插件（BetonQuest/Quests） | 使用 `api.event` 事件；没有预置集成。 |
| MythicMobs / ModelEngine | 模型来自 CraftEngine，没有直接 hook。 |
| 权限插件 | 只使用 `farmersdelight.*` 权限；没有 LuckPerms 专用代码。 |

## 验证策略

* CI 对每个改动执行构建 + 十三项仓库检查（`tools/run_all_checks.py`）。
* 实机轮次记录在仓库外（`verification-records/`），这也是某行从“支持”变为“已验证”的依据。
* Folia 并发清单按设计是手动的；仓库检查无法证明区域归属。
* “支持”行代表按预期可用，但不保证每个版本都重跑。状态列是当前真实状态，不是宣传口径。
