# 强化加工机器（11 台）

本页详细介绍 **MTEEnhancedMultiBlockBase** 基类的 11 台多方块机器。该体系为增强型机器，大多不直接消耗蒸汽（除特殊说明外），具备热量系统、催化剂分级、枢纽-节点传输等复杂机制。

返回 [机器总览](Machines-Overview_CN)。

## 目录

1. [蒸汽枢纽阵列](#1-蒸汽枢纽阵列-steam-hub-array)
2. [蓄水枢纽阵列](#2-蓄水枢纽阵列-water-hub-array)
3. [大型焦炉](#3-大型焦炉-large-coke-oven)
4. [平炉](#4-平炉-siemens-martin-furnace)
5. [大型地热蒸汽锅炉](#5-大型地热蒸汽锅炉-large-geothermal-steam-boiler)
6. [巨型蒸汽轮机机组](#6-巨型蒸汽轮机机组-mega-steam-turbine-array)
7. [大型太阳能超压阵列](#7-大型太阳能超压阵列-large-solar-overpressure-array)
8. [动力加工阵列](#8-动力加工阵列-kinetic-processing-array)
9. [自驱式机械蒸汽压缩机](#9-自驱式机械蒸汽压缩机-gear-steam-compressor)
10. [制氨工厂](#10-制氨工厂-ammonia-plant)
11. [加固砖高炉](#11-加固砖高炉-reinforced-brick-blast-furnace)

---

## 1. 蒸汽枢纽阵列 (Steam Hub Array, SHA)

<img src="images/MTESteamHubArray.png" width="400" alt="蒸汽枢纽阵列">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | STEAM_HUB_ARRAY (6) |
| 类名 | MTESteamHubArray |
| 结构尺寸 | 9×9×3-5（CAP+BASE+1-3 个 STACK，可变高度） |
| Tier | 3-tier：Bronze(1) / Steel(2) / TungstenSteel(3) |
| 蒸汽类型 | 普通+致密+超临界（等级 3+强化芯片解锁任意蒸汽流体） |
| 自动输出速率 | 2,000,000 L/s |
| 节点传输速率 | 1,000,000 L/20tick |
| 存储单元容量 | 普通 16M L / 强化 64M L / 超压 512M L |
| 存储单元上限 | 25 × mStackCount（1-3 层 = 25-75 个） |
| RecipeMap | 无（枢纽型） |
| 并行数 | N/A |
| 控制器槽 | HubSingularityChip（启用节点绑定）/ ReinforcedHubSingularityChip（等级 3：容量×10+接受任意蒸汽+允许超压节点绑定） |
| 等级与存储单元强制对应 | Bronze 只能用普通单元 / Steel 只能用强化单元 / TungstenSteel 必须用超压单元（至少 1 个） |
| 特殊 | 不消耗蒸汽；每 20tick 与绑定节点传输；螺丝刀右键切换溢流输入模式；节点绑定消耗奇点（蒸汽 0/强化 1/超压 8 个） |

### 工作机制

蒸汽枢纽阵列是蒸汽存储与分发的核心枢纽，支持可变高度结构（1-3 层 STACK），容量随层数线性增长。

**存储单元**：必须与 Tier 严格对应。Bronze 只能用普通单元（16M L），Steel 只能用强化单元（64M L），TungstenSteel 必须用超压单元（512M L，至少 1 个）。

**节点绑定**：控制器槽放入芯片后启用。普通芯片绑定蒸汽节点（消耗 0 奇点），强化芯片绑定强化节点（消耗 1 奇点），超压节点绑定消耗 8 奇点。

**等级 3 特权**：ReinforcedHubSingularityChip 解锁容量×10、接受任意蒸汽流体、允许超压节点绑定。

**不消耗蒸汽**：枢纽本身不消耗蒸汽，仅作为存储与传输中枢。每 20tick 与绑定节点传输 1,000,000 L。

---

## 2. 蓄水枢纽阵列 (Water Hub Array, WHA)

<img src="images/MTEWaterHubArray.png" width="400" alt="蓄水枢纽阵列">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | WATER_HUB_ARRAY (7) |
| 类名 | MTEWaterHubArray |
| 结构尺寸 | 7×7×2-4（BASE+1-3 个 STACK） |
| Tier | 2-tier：Bronze(1) / Steel(2) |
| 自动输出速率 | 128,000 L/s |
| 节点传输速率 | 1,000,000 L/20tick（注：基础传输，但水节点自身速率 8,000 L/s） |
| 存储单元容量 | 普通 64,000 L / 强化 256,000 L |
| 存储单元上限 | 9 × mStackCount（1-3 层 = 9-27 个） |
| 接受流体 | water / ic2distilledwater |
| RecipeMap | 无 |
| 跨维度 | 仅同维度传输 |
| 特殊 | 水缓存节点绑定消耗 0 个奇点 |

### 工作机制

蓄水枢纽阵列是水/蒸馏水的存储与分发中枢，结构类似蒸汽枢纽阵列但规模较小。接受 `water` 和 `ic2distilledwater` 两种流体。

**存储单元**：普通单元 64,000 L，强化单元 256,000 L。每层最多 9 个单元，1-3 层可容纳 9-27 个。

**传输限制**：仅支持同维度传输，不可跨维度。枢纽与节点间传输速率为 1,000,000 L/20tick，但水节点自身的传输速率为 8,000 L/s。

**节点绑定**：水缓存节点绑定消耗 0 个奇点，成本极低。

---

## 3. 大型焦炉 (Large Coke Oven, LCO)

<img src="images/MTELargeCokeOven.png" width="400" alt="大型焦炉">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | LARGE_COKE_OVEN (30) |
| 类名 | MTELargeCokeOven |
| 结构尺寸 | 3×7×7 |
| Tier | Bronze(1) / Steel(2) |
| 并行数 | Bronze=24 / Steel=64 |
| 基础加工速度 | Bronze=120%（duration×1/1.2） / Steel=200%（duration×1/2.0） |
| 炉温加速 | 每1%炉温叠加1%工作速度（duration 再 ÷ (1+mHeat)） |
| 升温速率 | 0.01%/秒（HEAT_UP_PER_SECOND=0.0001） |
| 降温速率 | 0.1%/秒（HEAT_DOWN_PER_SECOND=0.001） |
| RecipeMap | RecipeMaps.cokeOvenRecipes（同 GT5U 原版焦炉） |
| 仓室 | InputBus≥1, OutputBus≥1, OutputHatch≥1 |
| 配方 | 同 GT5U 原版焦炉（煤炭→焦煤、煤块→焦煤块、原木→木炭、甘蔗/仙人掌等共8个配方，仅 Railcraft 加载时注册） |

### 工作机制

大型焦炉是无需供能的自发焦炉，使用 GT5U 原版焦炉配方表（`RecipeMaps.cokeOvenRecipes`），通过温度加速——工作速度随热量增加而提升。

**基础加工速度**：青铜等级 120%（duration 乘以 1/1.2 ≈ 0.833），钢等级 200%（duration 乘以 1/2.0 = 0.5）。

**温度机制**：热量从 0% 升至 100%，每 1% 炉温叠加 1% 工作速度（叠加在基础速度上）。最终 duration 乘数 = 基础倍率 ÷ (1 + mHeat)。升温速率 0.01%/秒，降温速率 0.1%/秒。

**并行处理**：Bronze 24 并行，Steel 64 并行，可同时处理多个配方输入。

**无需供能**：自发运行（焦炉配方 eut=0），只需供给配方输入即可产出对应产物（如煤炭→焦煤+杂酚油）。

> **提示：** 建议持续运行以维持温度，避免降温导致工作速度回落。

---

## 4. 平炉 (Siemens-Martin Furnace, SMF)

<img src="images/MTESiemensMartinFurnace.png" width="400" alt="平炉">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | SIEMENS_MARTIN_FURNACE (31) |
| 类名 | MTESiemensMartinFurnace |
| 结构尺寸 | 12×19×14（beginStructureBlock(12,19,14)） |
| Tier | 仅 Steel |
| 最大并行 | 64（100%炉温）~128（200%炉温），随炉温线性提升 |
| 配方基础时间 | ×0.75（过热削减前应用） |
| 空气消耗 | 运行时 1,000 L/s（预热不消耗；不足时停机） |
| 超热蒸汽消耗 | 基础 6,000 L/s / 过热 100%~200% 3,000 L/s / 满热 200% 1,500 L/s |
| 温度增量 | 0.025%/tick |
| 温度减量 | 0.1%/tick |
| 过热增量 | 0.01%/s（仅运行时） |
| 过热衰减 | 1%/s（停机时回落至 100%） |
| 最大炉温 | 200% |
| 配方时间削减 | 基础×0.75 后，每 1% 额外炉温降低 0.5%，最大 50% |
| 升温时间 | ~4,000 ticks (~200 秒) |
| RecipeMap | GTSRRecipeMaps.siemensMartinRecipes |
| 必须超热蒸汽 | 是（仅接受 ic2superheatedsteam） |
| 空气输入仓 | 巨型空气输入仓或普通输入仓（接受空气/下界空气） |
| 配方 | 2 铁+2 煤 → 2 钢+暗灰烬（2:2 比例，非 1:1） |

### 工作机制

平炉是炼钢的核心机器，必须供给过热蒸汽（`ic2superheatedsteam`）。具备双热量系统：炉温（0-200%）与过热度（100%+）。

**热量系统**：炉温每 tick +0.025%（运行时），停机时每 tick -0.1%。过热度每秒 +0.01%（运行时），停机时每秒 -1% 回落至 100%。

**配方基础时间**：所有配方时间×0.75（在过热削减之前应用）。

**配方加速**：每 1% 额外炉温（超过 100% 部分）降低 0.5% 配方时间，最大 50% 减免（在 0.75 基础系数之后应用）。满炉温 200% 时配方时间进一步减半。

**并行系统**：100% 炉温时 64 并行，炉温从 100% 提升至 200% 时并行数线性提升至 128。

**空气消耗**：运行配方时消耗 1,000 L/s 空气（从输入仓扣除，接受空气/下界空气）。预热阶段不消耗空气。空气不足时机器停止运行（类似蒸汽不足）。

**蒸汽消耗递减**：基础 6,000 L/s，过热度 100%~200% 时降至 3,000 L/s，满热 200% 时仅 1,500 L/s。鼓励持续运行升温。

**升温时间**：约 4,000 ticks（200 秒）达到满炉温。

**配方比例**：2 铁 + 2 煤 → 2 钢 + 暗灰烬（注意是 2:2 比例，非 1:1）。

> ℹ️ **注意：** 配方比例是 2:2 而非 1:1，即 2 铁 + 2 煤产出 2 钢。请勿混淆。

---

## 5. 大型地热蒸汽锅炉 (Large Geothermal Steam Boiler, LGB)

<img src="images/MTELargeGeothermalSteamBoiler.png" width="400" alt="大型地热蒸汽锅炉">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | LARGE_GEOTHERMAL_STEAM_BOILER (16) |
| 类名 | MTELargeGeothermalSteamBoiler |
| 结构尺寸 | 7×8×7 |
| Tier | Bronze(1) / Steel(2) |
| 最大蒸汽产出 | Bronze=60,000 L/s / Steel=150,000 L/s |
| 升温速率 | Bronze=0.006%/秒 / Steel=0.003%/秒 |
| 基础配方时间 | 60 ticks / 加热 200(Bronze)/100(Steel) ticks |
| 岩浆消耗/次 | 1,000 mB |
| 蒸汽/水比 | 160:1 |
| 结垢 | 延迟 1 小时（CALCIFICATION_DELAY_TICKS=72,000）；Bronze 12h / Steel 4h / Steel+过热芯片 2h 满垢；满垢后产出降至 1%，每 10 分钟向所有者发送提醒；蒸馏水不结垢 |
| RecipeMap | GTSRRecipeMaps.geothermalSteamBoilerRecipes |
| 副产物（无芯片 9 种） | 黑曜石 45% / 灰烬 15% / 硫 10% / 钽铁矿粉 8% / 氧化铝粉 6% / 铜 2% / 锡 1% / 银 0.5% / 金 0.35% |
| 副产物（有芯片 12 种） | 额外+磷 0.1% / 金红石粉 0.05% / 白钨矿粉 0.02% |
| 芯片 | GeothermalOverheatChip（仅 Steel）：产过热蒸汽，升温更慢（0.002%/tick，约 0.04%/s），配方时间 80 ticks |

### 工作机制

大型地热蒸汽锅炉消耗岩浆产蒸汽，是蒸汽时代的主力蒸汽源。蒸汽/水比为 160:1（1 单位水蒸发为 160 单位蒸汽）。

**产出**：Bronze 最高 60,000 L/s，Steel 最高 150,000 L/s。每次消耗 1,000 mB 岩浆，基础配方时间 60 ticks。

**结垢机制**：使用普通水会结垢，延迟 1 小时（CALCIFICATION_DELAY_TICKS=72,000）。Bronze 12 小时满垢，Steel 4 小时满垢，Steel 装入过热芯片 2 小时满垢。满垢后蒸汽产出降至 1%，并每 10 分钟向所有者发送聊天窗提醒。使用蒸馏水不结垢。

**副产物**：无芯片时产出 9 种副产物（黑曜石 45% 为主）。装入 GeothermalOverheatChip（仅 Steel）后额外产出 3 种稀有副产物（磷、金红石粉、白钨矿粉），共 12 种。

**过热芯片**：Steel 装入 GeothermalOverheatChip 后产出过热蒸汽，但升温更慢（0.002%/tick，约 0.04%/s），配方时间延长至 80 ticks。

> **提示：** 使用蒸馏水可避免结垢问题，建议优先配置蒸馏水供给。

---

## 6. 巨型蒸汽轮机机组 (Mega Steam Turbine Array, MSTA)

<img src="images/MTEMegaSteamTurbineArray.png" width="400" alt="巨型蒸汽轮机机组">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | MEGA_STEAM_TURBINE_ARRAY (17) |
| 类名 | MTEMegaSteamTurbineArray |
| 结构尺寸 | 13×9-25×13（BASE+0-4 STACK+CAP） |
| Tier | 12 级（Steel→UMV） |
| SteamType | 7 种：NONE/STEAM/DENSE_STEAM/SH_STEAM/DENSE_SH_STEAM/SC_STEAM/DENSE_SC_STEAM |
| 蒸汽效率系数 | STEAM=0.5, SH=1.0, SC=1.0；Dense 变体 euPerL=500/1000/1000 |
| 发电公式 | 基础 EU/t = V[tier] × 全局功率参数 × groupCount × steamEffFactor；实际 EU/t = 基础 EU/t × (当前效率 / 10000) |
| 全局功率参数 | 10/8/6/4/2（对应 100%/80%/60%/40%/20%），螺丝刀右击循环切换 |
| 最大效率 | STEAM=15000 / DENSE_STEAM=20000 / SH=20000 / DENSE_SH=25000 / SC=25000 / DENSE_SC=30000 |
| 效率上限加成 | 每额外组 +10%，高级 Gear +5%，钛管 +10%，钨钢管 +25%，每高 1 级 Tier +5%；奇点模式下额外 +100% |
| 基础蒸汽节省率 | 10→20% / 8→15% / 6→10% / 4→5% / 2→0% |
| 结构蒸汽节省加成 | 每额外组 +5%，高级 Gear +2.5%，钛管 +2.5%，钨钢管 +7.5% |
| 奇点模式蒸汽节省加成 | +15% |
| Tier 6+ 限制 | 才能使用 Dense/SC 变体 |
| 蒸汽优先级 | 致密超临界 > 超临界 > 致密过热 > 致密 > 超热 > 普通 |
| 奇点模式触发 | 输入总线中的蒸汽纠缠奇点，每颗提供 600s（含 5s 隐藏冗余） |
| 奇点模式效果 | 功率×2、效率上限 +100%、蒸汽节省率 +15% |
| Dynamo | 支持 MTEHatchDynamo 和 MTEHatchDynamoMulti |

### 工作机制

巨型蒸汽轮机机组是 GTSR 的主力发电机器，支持 12 级 Tier 和 7 种蒸汽类型。结构可变高度（0-4 个 STACK），组数越多发电越多。

**发电公式**：基础 EU/t = V[tier] × 全局功率参数 × groupCount × steamEffFactor。实际 EU/t = 基础 EU/t × (当前效率 / 10000)。Tier 越高、组数越多、蒸汽等级越高，发电量越大。

**全局功率参数**：默认 10（100%）。螺丝刀右击控制器循环切换 10→8→6→4→2→10。功率参数降低会减少基础输出，但也会影响基础蒸汽节省率：10→20%、8→15%、6→10%、4→5%、2→0%。

**蒸汽效率**：普通蒸汽系数 0.5，过热/超临界系数 1.0。致密变体每升含更多 EU（euPerL=500/1000/1000）。

**最大效率上限**：致密超临界蒸汽基础 30000，普通蒸汽基础 15000。每额外组 +1000（+10%），高级 Gear +500（+5%），钛管 +1000（+10%），钨钢管 +2500（+25%），每高 1 级 Tier +500（+5%）。

**Tier 6+ 解锁**：才能使用 Dense 和 SC（超临界）蒸汽变体。

**蒸汽节省率**：基础节省率由全局功率参数决定，叠加结构加成（每额外组 +5%，高级 Gear +2.5%，钛管 +2.5%，钨钢管 +7.5%）。奇点模式下额外 +15%。

**蒸汽优先级**：自动优先消耗高级蒸汽（致密超临界 > 超临界 > 致密过热 > 致密 > 超热 > 普通）。

**奇点模式**：输入总线中存在蒸汽纠缠奇点时，每秒检查一次。进入模式时消耗 1 颗，提供 600s 持续时间（内部保存为 605s，含 5s 隐藏冗余）。剩余时间 ≤5s 时会尝试再消耗 1 颗续杯；无节点可用时，倒计时到 0 后退出。奇点模式下：基础 EU/t ×2、效率上限额外 +100%、蒸汽节省率额外 +15%。

---

## 7. 大型太阳能超压阵列 (Large Solar Overpressure Array, LSOA)

<img src="images/MTELargeSolarOverpressureArray.png" width="400" alt="大型太阳能超压阵列">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | LARGE_SOLAR_OVERPRESSURE_ARRAY (15) |
| 类名 | MTELargeSolarOverpressureArray |
| 结构尺寸 | 13×4×13 |
| Tier | 3-tier：Bronze(1) / Steel(2) / Nickel(3) |
| 蒸汽产出类型 | Bronze/Steel=普通 / Nickel=超热蒸汽 |
| 基础产出 | T1=24,000 L/s / T2,T3=60,000 L/s（最大增幅产出 T1=72,000 / T2,T3=180,000 L/s） |
| 蒸汽/水比 | 160:1 |
| 结垢 | 延迟 1 小时；T1=12h, T2=4h, T3=2h（满）；满垢后产出降至 1%，每 10 分钟向所有者发送提醒；蒸馏水不结垢 |
| 太阳能锅炉增幅 | 控制器槽位放置单方块太阳能锅炉：高级太阳能锅炉（Advanced Solar Boiler）每满组 64 台 +2.0x，简单太阳能锅炉（Simple Solar Boiler）每满组 64 台 +1.0x（最多 3.0x） |
| 导体 tier | Electrum(Metal6:10) / Gold(金块) / Aluminium(Metal5:4) |
| 玻璃 tier | 普通玻璃 / GT5U 强化玻璃(sBlockGlass1:10) |
| 天气要求 | 需晴天+白天+见天 |
| 除钙 | GUI 内可手动除钙 |

### 工作机制

大型太阳能超压阵列利用太阳能蒸发水产出蒸汽，是环保的蒸汽源。需晴天、白天、见天（无遮挡）才能运行。

**产出**：T1 产出 24,000 L/s 普通蒸汽，T2/T3 产出 60,000 L/s。Nickel tier（T3）直接产出超热蒸汽。搭配太阳能锅炉增幅（最多 3.0x）时，最大产出可达 T1=72,000 L/s、T2/T3=180,000 L/s。

**太阳能锅炉增幅**：在 GUI 控制器槽位放置单方块太阳能锅炉即可增幅蒸汽产出——高级太阳能锅炉（Advanced Solar Boiler，即 HP Solar Boiler）每满组 64 台 +2.0x，简单太阳能锅炉（Simple Solar Boiler，即 Bronze Solar Boiler）每满组 64 台 +1.0x，最多叠加至 3.0x。

**结垢**：使用普通水会结垢，延迟 1 小时后开始沉积；T1 12 小时满垢，T2 4 小时，T3 2 小时。满垢后蒸汽产出降至 1%，并每 10 分钟向所有者发送聊天窗提醒。蒸馏水不结垢。可在 GUI 内手动除钙。

**导体与玻璃**：结构需配置导体方块（Electrum/Gold/Aluminium）和玻璃（普通或 GT5U 强化玻璃 sBlockGlass1:10）。

> ⚠️ **警告：** 必须晴天、白天且见天（无方块遮挡）才能运行，建议在露天区域部署。

---

## 8. 动力加工阵列 (Kinetic Processing Array, KPA)

<img src="images/MTEKineticProcessingArray.png" width="400" alt="动力加工阵列">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | KINETIC_PROCESSING_ARRAY (26) |
| 类名 | MTEKineticProcessingArray |
| 结构尺寸 | 7×5×7 |
| Tier | 12 级（同涡轮阵列，Casing+Pipe+Gear+Frame） |
| 蒸汽类型 | 仅过热蒸汽 |
| 并行公式 | maxParallel = (1 + 2×machineTier) + stackSize |
| 基础运行速度 | 200%（durationModifier=0.5） |
| 基础能耗减免 | 40%（EUtDiscount=0.6） |
| 管道方块加成 | Steel Pipe(0.5) / SS Pipe(0.4) / Ti Pipe(1/3) |
| 齿轮箱方块加成 | Steel Gear(0.6) / Ti Gear(0.4) |
| 蒸汽消耗率（按 mMachineTier 索引） | LV(1)=4.0× / MV(2)=2.0× / HV(3)=1.0× / EV(4)=0.5× / IV(5)=0.25× / LuV(6)=0.1× / ZPM(7)=0.1× |
| RecipeMap | 动态（由控制器槽放入的 MTEBasicMachineWithRecipe 决定） |
| 内置洁净室 | KineticCleanroom INSTANCE（cleanness=10000） |
| 仓室 | Energy Hatch + PressureSteamInput + PressureSteamCooling + InputBus/OutputBus/InputHatch/OutputHatch |

### 工作机制

动力加工阵列是通用配方处理机器，**动态继承控制器槽放入的 MTEBasicMachineWithRecipe 的 RecipeMap**。放入不同机器即处理不同配方。

**并行公式**：maxParallel = (1 + 2×machineTier) + stackSize。Tier 越高、结构层数越多，并行数越大。

**基础增益**：运行速度 200%（配方时间减半），能耗减免 40%。

**方块加成**：管道方块（Steel/SS/Ti Pipe）和齿轮箱方块（Steel/Ti Gear）进一步降低 durationModifier 和 EUtDiscount。

**蒸汽消耗**：按 mMachineTier 索引，LV 最贵（4.0×），LuV/ZPM 最便宜（0.1×）。鼓励高 Tier 运行。

**临时配方电压提升**：手持蒸汽纠缠节点右击控制器，可将配方电压上限提高一级，持续 1200 秒。

**内置洁净室**：KineticCleanroom（cleanness=10000），无需外接洁净室即可处理需洁净度的配方。

**Crafting/ME 输入兼容**：支持 Crafting Input Bus/Buffer/Proxy（ME），并将电解、离心、化学反应配方映射为多方块兼容配方表。

**仅过热蒸汽**：必须供给过热蒸汽，通过 PressureSteamInput 输入，PressureSteamCooling 冷却。

> **提示：** 蒸汽消耗率随 Tier 提升而降低（LV=4.0× → ZPM=0.1×），鼓励提升 Tier 运行以降低蒸汽成本。

---

## 9. 自驱式机械蒸汽压缩机 (Gear Steam Compressor, GSC)

<img src="images/MTEGearSteamCompressor.png" width="400" alt="自驱式机械蒸汽压缩机">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | GEAR_STEAM_COMPRESSOR (33) |
| 类名 | MTEGearSteamCompressor |
| 结构尺寸 | 9×5×7 |
| Tier | Bronze(1) / Steel(2) |
| 蒸汽消耗 | Bronze=6,400 L/s / Steel=25,600 L/s |
| 超热蒸汽产出 | Bronze=1,600 L/s / Steel=6,400 L/s |
| 蒸馏水产出 | Bronze=30 L/s / Steel=120 L/s |
| 转换比 | 4:1（蒸汽:超热蒸汽） |
| RecipeMap | GTSRRecipeMaps.gearSteamCompressorRecipes |
| 严格 tier 一致性 | Casing/Pipe/Gear/Frame 必须全部同一 tier（getEffectiveTier 检查） |
| 特殊 | 消耗普通蒸汽 → 产出超热蒸汽+蒸馏水；mMaxProgresstime=1（每 tick 执行） |

### 工作机制

自驱式机械蒸汽压缩机消耗普通蒸汽，产出超热蒸汽和蒸馏水，是过热蒸汽的生产机器。转换比为 4:1（4 单位普通蒸汽 → 1 单位超热蒸汽）。

**产出**：Bronze 消耗 6,400 L/s 普通蒸汽，产出 1,600 L/s 超热蒸汽 + 30 L/s 蒸馏水。Steel 消耗 25,600 L/s，产出 6,400 L/s 超热蒸汽 + 120 L/s 蒸馏水。

**每 tick 执行**：mMaxProgresstime=1，每个 tick 完成一次配方，运行极快。

**严格 tier 一致性**：Casing、Pipe、Gear、Frame 四种方块必须全部同一 tier，`getEffectiveTier` 会检查一致性。混用不同 tier 方块会导致结构无效。

> ⚠️ **警告：** Casing、Pipe、Gear、Frame 必须全部同一 tier，混用会导致结构无效。

---

## 10. 制氨工厂 (Ammonia Plant, AP)

<img src="images/MTEAmmoniaPlant.png" width="400" alt="制氨工厂">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | AMMONIA_PLANT (32) |
| 类名 | MTEAmmoniaPlant |
| 结构尺寸 | 13×14×10 |
| Tier | 仅 Steel |
| 预热蒸汽消耗 | 8,000 L/s |
| 预热炼油气消耗 | 200 L/s |
| 维持蒸汽消耗 | 12,000 L/s |
| 维持炼油气消耗 | 200 L/s |
| 额外蒸汽公式 | parallelCount × 16,000 / reactionTimeSec L/s |
| RecipeMap | GTSRRecipeMaps.ammoniaPlantRecipes |
| 热量上限 | HEAT_MAX=10000 (100%)，HEAT_INCREASE_PER_SEC=10，HEAT_DECREASE_PER_SEC=50 |
| 输出 | 氨气 + 超热蒸汽（副产） |
| 双输入 | 蒸汽 + 炼油气（refinery gas）必须同时供给 |

### 工作机制

制氨工厂通过哈伯法合成氨气，需**双输入**：蒸汽 + 炼油气（refinery gas）必须同时供给。产出氨气和超热蒸汽（副产）。

**预热阶段**：需消耗 8,000 L/s 蒸汽 + 200 L/s 炼油气预热。热量累积至工作温度后进入维持阶段。

**维持阶段**：消耗 12,000 L/s 蒸汽 + 200 L/s 炼油气维持运行。额外蒸汽消耗按公式：parallelCount × 16,000 / reactionTimeSec L/s。

**热量系统**：HEAT_MAX=10000（100%），升温 10/s，降温 50/s。停机时热量快速回落。

**催化剂 7 级**（catalystType / 并行 / 反应时间秒）：

| 催化剂 | catalystType | 并行数 | 反应时间(秒) |
|---|---|---|---|
| 无 | 0 | 64 | 64 |
| Nickel | 1 | 96 | 48 |
| Platinum | 2 | 128 | 64 |
| Uranium | 3 | 192 | 24 |
| Osmium | 4 | 256 | 16 |
| FeCo | 5 | 256 | 8 |
| Ruthenium | 6 | 256 | 4 |
| Quantum | 7 | 256 | 1 |

高级催化剂显著提升并行数并缩短反应时间。Quantum 催化剂（7 级）达到 256 并行、1 秒反应，但需稀有材料制作。

> ℹ️ **注意：** 必须同时供给蒸汽与炼油气，缺一不可。建议建立稳定的炼油气供给线。

---

## 11. 加固砖高炉 (Reinforced Brick Blast Furnace, RBBF)

<img src="images/MTEReinforcedBrickBlastFurnace.png" width="400" alt="加固砖高炉">

| 参数 | 数值 |
|---|---|
| 类名 | MTEReinforcedBrickBlastFurnace |
| 结构尺寸 | 3×3×5 |
| Tier | 单级（无青铜/钢分级） |
| 并行数 | 1-4（随炉温提升，每 25% 炉温 +1，上限 4） |
| 基础速度 | 1.0x-1.5x（配方时间 ÷ (1 + 0.5 × 炉温)，炉温 100% 时 1.5 倍速） |
| 炉温加速 | 炉温越高，配方时间越短（公式见上） |
| 升温速率 | +0.01%/s（运行时） |
| 降温速率 | -1%/s（闲置时） |
| 炉温范围 | 0-100% |
| 蒸汽消耗 | 无（无需供能） |
| 维护 | 无 |
| RecipeMap | RecipeMaps.primitiveBlastRecipes（GT5U 原始高炉配方） |
| 结构材料 | 固体钢外壳（Solid Steel Casing）×9、钢燃烧室（Steel Firebox Casing）×9、耐火砖（Firebricks）×24 |
| 控制器位置 | 中层正面中央 |
| 输入/输出 | 接受普通或蒸汽板输入/输出总线 |
| 特殊 | 内置炉温机制，不需要维护仓、消声仓、空气输入或耐压蒸汽输入 |

### 工作机制

加固砖高炉是单级原始高炉，使用 GT5U 原版原始高炉配方表（`RecipeMaps.primitiveBlastRecipes`），通过炉温机制驱动并行数和配方加速。无需蒸汽供能、无需维护仓、无需空气输入、无需耐压蒸汽输入，仅以钢加固砖结构自发运行。

**炉温机制**：炉温从 0% 升至 100%，运行时 +0.01%/s，闲置时 -1%/s（降温极快，建议持续运行以维持温度）。

**并行计算**：基础并行 1，每 25% 炉温额外提供 +1 并行，最高 4 并行。即 0% 炉温=1 并行，25% 炉温=2 并行，50% 炉温=3 并行，75%~100% 炉温=4 并行。

**速度计算**：配方时间 ÷ (1 + 0.5 × 炉温)，炉温 0% 时 1.0 倍速，炉温 100% 时 1.5 倍速（配方时间缩短至 1/1.5 ≈ 0.667）。

**结构材料**：固体钢外壳（Solid Steel Casing）×9、钢燃烧室（Steel Firebox Casing）×9、耐火砖（Firebricks）×24 构成 3×3×5 结构，控制器位于中层正面中央。

**输入/输出**：接受普通或蒸汽板输入/输出总线，无需任何特殊仓室。

> **提示：** 炉温降温极快（-1%/s），闲置会迅速丢失炉温导致并行数和速度回落，建议持续供料运行以维持高炉温状态。

---

[返回机器总览](Machines-Overview_CN)

