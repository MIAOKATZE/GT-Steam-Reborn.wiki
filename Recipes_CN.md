# 配方总览 / Recipes Overview

本页详细介绍 GTSR 模组的 **11 个 RecipeMap** 及其全部配方。GTSR 的配方系统由 `GTSRRecipeMaps`（RecipeMap 注册）和 `GTSRRecipeLoader`（配方加载）两个类构成，涵盖机器加工配方、NEI 显示用伪配方以及相关的催化剂与芯片合成配方。

> ℹ️ **数据声明：** 本页所有配方数据均基于源码 `GTSRRecipeMaps.java` 与 `GTSRRecipeLoader.java` 逐一核对，如与游戏内 NEI 显示不一致，请以源码为准并提交 issue。

## 目录

1. [配方系统概述](#1-配方系统概述)
2. [大型焦炉配方](#2-大型焦炉配方-large-coke-oven-lco)
3. [平炉配方](#3-平炉配方-siemens-martin-furnace-smf)
4. [制氨工厂配方](#4-制氨工厂配方-ammonia-plant-ap)
5. [空气压缩机配方](#5-空气压缩机配方-air-compressor-ac)
6. [大气离心机配方](#6-大气离心机配方-atmospheric-centrifuge-ac)
7. [蒸汽奇点纠缠装置配方](#7-蒸汽奇点纠缠装置配方-steam-singularity-entangler-sse)
8. [大型地热蒸汽锅炉配方](#8-大型地热蒸汽锅炉配方-large-geothermal-steam-boiler-lgsb)
9. [蒸汽流体钻井配方](#9-蒸汽流体钻井配方-steam-fluid-drill-sfd)
10. [自驱式机械蒸汽压缩机配方](#10-自驱式机械蒸汽压缩机配方-gear-steam-compressor-gsc)
11. [附录](#11-附录)

---

## 1. 配方系统概述

GTSR 共定义了 **11 个 RecipeMap**，每个 RecipeMap 绑定到一台或多台多方块机器。配方在 PostInit 阶段由 `GTSRRecipeLoader.run()` 统一注册。

### 1.1 RecipeMap 总览表

| # | RecipeMap 名称 | 所属机器 | 用途 | maxIO（物品入/出, 流体入/出） |
|---|---|---|---|---|
| 1 | `largeCokeOvenRecipes` | 大型焦炉 (LCO) | 煤炭 → 焦炭 + 杂酚油 | 1 / 1, 0 / 1 |
| 2 | `siemensMartinRecipes` | 平炉 (SMF) | 铁 + 碳源 → 钢 | 2 / 2, 0 / 0 |
| 3 | `ammoniaPlantRecipes` | 制氨工厂 (AP) | 炼油气 + 氮气 → 氨气 | 0 / 2, 2 / 1 |
| 4 | `airCompressorRecipes` | 空气压缩机 (AC) | 产出空气 / 下界空气 | 0 / 0, 1 / 1 |
| 5 | `atmosphericCentrifugeRecipes` | 大气离心机 (AC) | 空气分离为氮、氧及稀有气体 | 0 / 0, 1 / 9 |
| 6 | `steamSingularityEntanglerRecipes` | 蒸汽奇点纠缠装置 (SSE) | 蒸汽 / 过热蒸汽 / 超临界蒸汽 → 蒸汽纠缠奇点（NEI 显示 3 条） | 0 / 1, 1 / 0 |
| 7 | `criticalSingularityCompressorRecipes` | 临界纠缠奇点稳定装置 (CSC) | 致密蒸汽 / 致密过热 / 致密超临界 → 临界蒸汽纠缠奇点（NEI 显示 3 条） | 0 / 1, 1 / 0 |
| 8 | `denseStateManipulatorRecipes` | 致密态操纵装置 (DSM) | 蒸汽 ↔ 致密蒸汽，压缩 / 解压（NEI 显示 6 条） | 0 / 0, 1 / 1 |
| 9 | `geothermalSteamBoilerRecipes` | 大型地热蒸汽锅炉 (LGSB) | 岩浆副产物显示（NEI 显示） | 0 / 12, 1 / 0 |
| 10 | `steamFluidDrillRecipes` | 蒸汽流体钻井 (SFD) | 水 / 蒸馏水 / 盐水 / 岩浆产出显示 | 0 / 0, 0 / 1 |
| 11 | `gearSteamCompressorRecipes` | 自驱式机械蒸汽压缩机 (GSC) | 蒸汽 → 过热蒸汽 + 蒸馏水（NEI 显示） | 0 / 0, 1 / 2 |

> ℹ️ **计数口径：** 上表 11 个 RecipeMap 为 GTSR 自有注册。v1.11.26 的矿物处理集群 14 条配方与 v1.20.5 的 TCDS 两条组装配方（TcdsController / TcdsBoostChip）均为**组装机配方**，注册进 GT5U 的 `RecipeMaps.assemblerRecipes`（编程电路 24 号匹配且零消耗），不新增 GTSR 自有 RecipeMap，11 的计数不变。

### 1.2 配方查找与运行机制

GTSR 的 RecipeMap 分为两类：

- **实际加工配方**（#1~#3）：机器通过 `checkProcessing()` 查询 RecipeMap 并执行实际加工，有真实的输入消耗和产出。
- **NEI 显示配方**（#4~#11）：机器运行时不查询 RecipeMap，而是按内置逻辑直接产出。RecipeMap 中注册的配方仅用于 NEI 界面展示，方便玩家了解产出内容。

> ℹ️ **注意：** 空气压缩机和大气离心机虽然注册了 NEI 显示配方，但机器实际产出由 Tier（Bronze/Steel）和并行数决定，配方中的数值仅为基准值。

**自定义 Frontend**：`atmosphericCentrifugeRecipes` 使用 `FluidGridFrontend`，将最多 9 个流体输出以网格布局展示，适配稀有气体分离配方的多流体输出。

**自定义 NEI Formatter**：

- `AIR_COMPRESSOR_FORMATTER`：空气压缩机配方中，若产出含 `netherair`，追加下界配方提示。
- `GEOTHERMAL_CHIP_FORMATTER`：地热锅炉配方中，若产出超过 8 个物品（即有芯片配方），追加芯片需求提示。
- `STEAM_FLUID_DRILL_FORMATTER`：流体钻井配方中，根据产出流体类型追加效率提示（蒸馏水 20%、盐水 10%、岩浆 0.5%／下界 5%）。
- `STEAM_SINGULARITY_ENTANGLER_FORMATTER`：SSE 配方中追加蓝色提示文本，说明奇点获取方式。
- `CRITICAL_SINGULARITY_COMPRESSOR_FORMATTER`：CSC 配方中追加蓝色提示文本，说明临界奇点获取方式。

---

## 2. 大型焦炉配方 (Large Coke Oven, LCO)

大型焦炉 (LCO) 是原版焦炉的多方块强化版，将煤炭烧制为焦炭并副产杂酚油。

### 配方表

| 输入 | 输出 | 处理时间 | EU/t | 备注 |
|---|---|---|---|---|
| 煤炭 ×1 `gregtech:gemCoal` | 焦炭 ×1 `fuelCoke`<br>杂酚油 500 mB `gregtech:creosote` | 1800 tick（90 秒） | 0 | 基础配方；并行数 Bronze=24 / Steel=64 |

> ℹ️ **注意：** 配方基准时间为 90 秒（1800 tick）。大型焦炉具备热量系统与基础速度加成：青铜 tier 基础速度 120%（duration × 1/1.2），钢 tier 基础速度 200%（duration × 1/2.0，90 秒 → 45 秒）；满热量（mHeat=1.0）时处理时间再按 × 1/(1+mHeat) 缩短，最多再减半（如钢 tier 满热 45 秒 → 22.5 秒）。此为机器运行时行为，非配方属性。详见大型焦炉机器页。

---

## 3. 平炉配方 (Siemens-Martin Furnace, SMF)

平炉 (SMF) 将铁与碳源冶炼为钢，是蒸汽时代钢产量的核心机器。所有配方的铁与碳源比例均为 **2:2**（煤炭/煤粉）或 **2:1**（焦炭/碳粉），产出 2 个钢锭。

### 配方表

| # | 输入 | 输出 | 处理时间 | EU/t | 备注 |
|---|---|---|---|---|---|
| 1 | 铁锭 ×2 + 煤炭 ×2 | 钢锭 ×2 + 暗灰烬粉 ×1 | 1600 秒（32000 tick） | 0 | 灰烬 100% 概率 |
| 2 | 铁粉 ×2 + 煤炭 ×2 | 钢锭 ×2 + 暗灰烬粉 ×1 | 1600 秒 | 0 | 灰烬 100% 概率 |
| 3 | 铁锭 ×2 + 煤粉 ×2 | 钢锭 ×2 + 暗灰烬粉 ×1 | 1600 秒 | 0 | 灰烬 100% 概率 |
| 4 | 铁粉 ×2 + 煤粉 ×2 | 钢锭 ×2 + 暗灰烬粉 ×1 | 1600 秒 | 0 | 灰烬 100% 概率 |
| 5 | 铁锭 ×2 + 焦炭 ×1 | 钢锭 ×2 + 灰烬粉 ×1 | 1200 秒 | 0 | 灰烬 70% 概率（outputChances 10000, 7000） |
| 6 | 铁粉 ×2 + 焦炭 ×1 | 钢锭 ×2 + 灰烬粉 ×1 | 1200 秒 | 0 | 灰烬 70% 概率 |
| 7 | 铁锭 ×2 + 碳粉 ×1 | 钢锭 ×2 + 灰烬粉 ×1 | 800 秒 | 0 | 灰烬 30% 概率（outputChances 10000, 3000） |
| 8 | 铁粉 ×2 + 碳粉 ×1 | 钢锭 ×2 + 灰烬粉 ×1 | 800 秒 | 0 | 灰烬 30% 概率 |

> ⚠️ **关键比例：** 铁与煤炭/煤粉的输入比例为 **2:2**（即 2 个铁 + 2 个煤炭/煤粉），产出 2 个钢锭。使用焦炭或碳粉时为 2:1（2 个铁 + 1 个焦炭/碳粉），因焦炭和碳粉含碳量更高。

### 配方分组说明

- **煤炭/煤粉组**（配方 1-4）：1600 秒，最慢但材料易得，灰烬 100% 产出（暗灰烬 DarkAsh）。
- **焦炭组**（配方 5-6）：1200 秒，中等速度，灰烬 70% 概率产出。
- **碳粉组**（配方 7-8）：800 秒，最快，灰烬仅 30% 概率产出。

---

## 4. 制氨工厂配方 (Ammonia Plant, AP)

制氨工厂 (AP) 通过哈伯法合成氨气，是氮基化工的起点。反应需要炼油气和氮气作为输入，并可通过催化剂大幅提升并行数和反应速度。

### 4.1 基础配方表

| 输入（流体） | 输出（流体） | 输出（物品） | 处理时间 | EU/t | 备注 |
|---|---|---|---|---|---|
| 炼油气 1000 mB<br>氮气 1000 mB | 氨气 1000 mB | 灰烬粉 ×1（100%）<br>碳粉 ×1（10%） | 64 秒（1280 tick） | 0 | 基础配方；outputChances 10000, 1000 |

### 4.2 催化剂系统（7 级）

制氨工厂的控制器槽可放入催化剂以提升并行数和反应速度。催化剂通过组装机合成，等级从 HV 到 UV 共 7 级。

| # | 催化剂 | 合成输入（组装机） | 流体输入 | 合成时间 | Tier |
|---|---|---|---|---|---|
| 1 | 镍基催化剂 (Nickel) | 镍粉 ×48 + 铝粉 ×24 + 不锈钢板 ×32 | 氧气 24000 mB | 480 秒 | HV |
| 2 | 铂基催化剂 (Platinum) | 铂粉 ×16 + 铝粉 ×48 + 钛板 ×32 | 氢气 16000 mB | 640 秒 | EV |
| 3 | 铀基催化剂 (Uranium) | 铀粉 ×16 + 铁粉 ×32 + 铝粉 ×24 + 钨钢板 ×48 | 氮气 16000 mB | 800 秒 | IV |
| 4 | 锇基催化剂 (Osmium) | 锇粉 ×48 + 铝粉 ×40 + 硅粉 ×8 + 钨钢致密板 ×48 | 氮气 24000 mB | 800 秒 | IV |
| 5 | 铁钴催化剂 (FeCo) | 铁粉 ×64 + 钴粉 ×8 + 铝粉 ×16 + 锇铱致密板 ×32 | 氧气 32000 mB | 960 秒 | LuV |
| 6 | 钌基催化剂 (Ruthenium) | 钌粉 ×16 + 碳粉 ×40 + 铝粉 ×8 + 铱致密板 ×48 | 氢气 24000 mB | 1200 秒 | ZPM |
| 7 | 量子催化剂 (Quantum) | 宇宙中子粉 ×16 + 量子粉 ×64 + 锇致密板 ×48 | 氪气 32000 mB | 1440 秒 | UV |

> ✅ **升级阶梯：** HV → EV → IV → IV → LuV → ZPM → UV。高等级催化剂提供更高的并行数（最高 256）和更短的反应时间（最低 1 秒），是制氨工厂效率提升的关键。

---

## 5. 空气压缩机配方 (Air Compressor, AC)

空气压缩机 (AC) 消耗蒸汽压缩产生空气流体。根据所在维度自动产出不同气体：主世界产 Air，下界产 NetherAir。

### 配方表（NEI 显示配方）

| # | 输入 | 输出 | 处理时间 | EU/t | 备注 |
|---|---|---|---|---|---|
| 1 | （无） | 空气 800 mB `gregtech:air` | 20 tick（1 秒） | -60 | 主世界模式；Bronze 并行=1（800 L/周期），Steel 并行=4（3200 L/周期） |
| 2 | （无） | 下界空气 800 mB `gregtech:netherair` | 20 tick（1 秒） | -60 | 下界模式（dim=-1）；NEI 追加紫色提示文本 |

> ℹ️ **注意：** 此为 NEI 显示配方，机器实际不查询 RecipeMap，而是按 `800 × parallel` L/周期（20 tick）直接产出。EU/t 为负值表示逻辑上"发电"，但实际消耗蒸汽而非产出 EU。

---

## 6. 大气离心机配方 (Atmospheric Centrifuge, AC)

大气离心机 (AC) 将空气分离为多种气体组分，是获取稀有气体（氩、氖、氪、氦等）的关键机器。最多可同时输出 **9 种流体**。

### 配方表

| # | 输入 | 输出 | 处理时间 | EU/t | 备注 |
|---|---|---|---|---|---|
| 1 | 空气 10000 mB | 氮气 7800 mB<br>氧气 2100 mB | 1000 tick（50 秒） | -25 | 基础分离配方（2 输出）；无需芯片 |
| 2 | 空气 2000000 mB | 氮气 1560000 mB<br>氧气 420000 mB<br>氩气 3860 mB<br>二氧化碳 600 mB<br>氖气 40 mB<br>甲烷 4 mB<br>氪气 2 mB<br>氦气 1 mB | 40000 tick（2000 秒） | -250 | 稀有气体分离配方（8 输出）；**需稀有气体分离芯片** |
| 3 | 下界空气 10000 mB | 二氧化氮 1400 mB<br>二氧化硫 3800 mB<br>三氧化硫 2100 mB | 1000 tick（50 秒） | -25 | 下界空气基础分离（3 输出）；无需芯片 |
| 4 | 下界空气 100000 mB | 二氧化氮 14000 mB<br>二氧化硫 35000 mB<br>三氧化硫 20000 mB<br>氯气 2000 mB<br>氖气 1200 mB<br>蒽 2500 mB<br>氡气 1 mB | 20000 tick（1000 秒） | -250 | 下界空气稀有气体分离（7 输出）；**需稀有气体分离芯片** |

### 6.1 稀有气体分离芯片解锁机制

大气离心机的芯片机制由 `RareGasSeparationChip` 控制：

- **无芯片**：只运行基础配方（输出 ≤ 3 种流体），即配方 #1 和 #3。蒸汽消耗按并行数 × lEUt（效率 100% 基准）：青铜 4 并行 × 25 = 2,000 L/s。
- **有芯片**：只运行稀有气体配方（输出 > 3 种流体），即配方 #2 和 #4。蒸汽消耗按并行数 × lEUt（效率 100% 基准）：钢级 16 并行 × 250 = 80,000 L/s。
- **Bronze tier 装芯片无效**，始终运行基础配方。
- **仅 Steel tier**（`mSetTier >= 2`）芯片才生效。

> ⚠️ **警告：** 稀有气体分离芯片通过组装机合成，需要蒸汽纠缠奇点 ×16 + 不锈钢双板 ×32 + HV 电路 ×8 + 不锈钢螺丝 ×64 + HV 电机 ×32，焊料为锡焊合金 6 锭，耗时 40 秒（HV）。

---

## 7. 蒸汽奇点纠缠装置配方 (Steam Singularity Entangler, SSE)

蒸汽奇点纠缠装置 (SSE) 及其家族机器（临界纠缠奇点稳定装置 CSC、致密态操纵装置 DSM）注册了 NEI 显示用伪配方，机器本身不查询 RecipeMap 执行加工，而是通过吞噬蒸汽累积热量，热量达到 100% 时产出奇点。这是 GTSR 终极机器之一。

### 7.1 热量机制说明

- **热量增量**：每个周期（20 tick）吞噬输入仓中最高等级蒸汽的全部存量，热量增量 = 蒸汽系数 × y(x)。
- **热量公式**：等级1（SSE）y=0.005x/(x+200000)（上限 0.5%/s）；等级2（CSC）y=0.005x/(x+5000)（上限 0.5%/s）。
- **蒸汽系数**：蒸汽/致密蒸汽 0.5、过热/致密过热 1、超临界/致密超临界 2（SSE 仅接受普通蒸汽变体，CSC 额外接受致密变体）。
- **产出阈值**：热量达到 `100%`（1.0）时产出 1 个奇点（等级1 蒸汽纠缠奇点 / 等级2 临界蒸汽纠缠奇点）并重置热量。
- **热量衰减**：机器关机（含软锤关闭）或无蒸汽时每秒 `1%`（0.01）。
- **模式切换**：SSE/CSC 为固定聚合模式，无螺丝刀模式切换；致密态操纵装置 (DSM) 可用螺丝刀随时切换 蒸汽压缩 / 蒸汽解压（需等级2 结构，详见[强化加工机器](Enhanced-Machines_CN)）。

> ⚠️ **关键提醒：** 热量衰减无宽限期，停止供汽即开始衰减。需确保持续稳定供汽，否则之前的累积将迅速归零。

### 7.2 SSE NEI 显示配方（3 条）

蒸汽奇点纠缠装置 (SSE) 注册了 `steamSingularityEntanglerRecipes`，共 3 条 NEI 显示配方，仅用于 NEI 展示，实际产出由机器 `checkProcessing()` 按热量机制计算（流体输入不写量）：

| # | 输入（流体） | 输出（物品） | 处理时间 | EU/t | 备注 |
|---|---|---|---|---|---|
| 1 | 蒸汽 `gregtech:steam` | 蒸汽纠缠奇点 ×1 | 20 tick | 0 | NEI 显示配方；附蓝色提示文本 |
| 2 | 过热蒸汽 `ic2superheatedsteam` | 蒸汽纠缠奇点 ×1 | 20 tick | 0 | 同上 |
| 3 | 超临界蒸汽 `supercriticalsteam` | 蒸汽纠缠奇点 ×1 | 20 tick | 0 | 同上 |

### 7.3 CSC（临界纠缠奇点稳定装置）NEI 显示配方（3 条）

临界纠缠奇点稳定装置 (CSC) 为等级2 机器，注册了 `criticalSingularityCompressorRecipes`，共 3 条 NEI 显示配方，仅用于 NEI 展示。CSC 接受致密蒸汽变体（致密蒸汽/致密过热/致密超临界），热量公式 y=0.005x/(x+5000)（上限 0.5%/s），热量 100% 时产出 **临界蒸汽纠缠奇点**；结构需输出总线（输入总线 v1.11.19 起可选）：

| # | 输入（流体） | 输出（物品） | 处理时间 | EU/t | 备注 |
|---|---|---|---|---|---|
| 1 | 致密蒸汽 `densesteam` | 临界蒸汽纠缠奇点 ×1 | 20 tick | 0 | NEI 显示配方；附蓝色提示文本 |
| 2 | 致密过热蒸汽 `densesuperheatedsteam` | 临界蒸汽纠缠奇点 ×1 | 20 tick | 0 | 同上 |
| 3 | 致密超临界蒸汽 `densesupercriticalsteam` | 临界蒸汽纠缠奇点 ×1 | 20 tick | 0 | 同上 |

### 7.4 DSM（致密态操纵装置）NEI 显示配方（6 条）

致密态操纵装置 (DSM) 为等级2 机器，注册了 `denseStateManipulatorRecipes`，共 6 条 NEI 显示配方（3 压缩 + 3 解压），压缩/解压比例恒为 **1000:1**，用螺丝刀切换模式：

| # | 模式 | 输入（流体） | 输出（流体） | 处理时间 | EU/t | 备注 |
|---|---|---|---|---|---|---|
| 1 | 压缩 | 蒸汽 1000 mB | 致密蒸汽 1 mB | 20 tick | 0 | NEI 显示配方 |
| 2 | 压缩 | 过热蒸汽 1000 mB | 致密过热蒸汽 1 mB | 20 tick | 0 | NEI 显示配方 |
| 3 | 压缩 | 超临界蒸汽 1000 mB | 致密超临界蒸汽 1 mB | 20 tick | 0 | NEI 显示配方 |
| 4 | 解压 | 致密蒸汽 1 mB | 蒸汽 1000 mB | 20 tick | 0 | NEI 显示配方 |
| 5 | 解压 | 致密过热蒸汽 1 mB | 过热蒸汽 1000 mB | 20 tick | 0 | NEI 显示配方 |
| 6 | 解压 | 致密超临界蒸汽 1 mB | 超临界蒸汽 1000 mB | 20 tick | 0 | NEI 显示配方 |

---

## 8. 大型地热蒸汽锅炉配方 (Large Geothermal Steam Boiler, LGSB)

大型地热蒸汽锅炉 (LGSB) 消耗岩浆产出蒸汽，并副产多种矿物。NEI 显示配方用于展示副产物概率，实际蒸汽产出由热量系统决定。

### 8.1 无芯片配方（9 种副产物）

| 输入 | 输出 | 概率 | 备注 |
|---|---|---|---|
| 岩浆 1000 mB | 黑曜石 ×1 | 4500（45%） | minecraft:obsidian |
| | 灰烬粉 ×1 | 1500（15%） | gregtech:dustAsh |
| | 硫粉 ×1 | 1000（10%） | gregtech:dustSulfur |
| | 钽铁矿粉 ×1 | 800（8%） | gregtech:dustTantalite |
| | 氧化铝粉 ×1 | 600（6%） | gregtech:dustAluminiumoxide |
| | 铜锭 ×1 | 200（2%） | gregtech:ingotCopper |
| | 锡锭 ×1 | 100（1%） | gregtech:ingotTin |
| | 银锭 ×1 | 50（0.5%） | gregtech:ingotSilver |
| | 金锭 ×1 | 35（0.35%） | gregtech:ingotGold |

### 8.2 有芯片配方（12 种副产物）

在控制器槽放入 `GeothermalOverheatChip`（地热过热芯片）后，额外产出 3 种稀有矿物：

| 输入 | 输出 | 概率 | 备注 |
|---|---|---|---|
| 岩浆 1000 mB | 黑曜石 ×1 | 4500（45%） | 同无芯片 |
| | 灰烬粉 ×1 | 1500（15%） | 同无芯片 |
| | 硫粉 ×1 | 1000（10%） | 同无芯片 |
| | 钽铁矿粉 ×1 | 800（8%） | 同无芯片 |
| | 氧化铝粉 ×1 | 600（6%） | 同无芯片 |
| | 铜锭 ×1 | 200（2%） | 同无芯片 |
| | 锡锭 ×1 | 100（1%） | 同无芯片 |
| | 银锭 ×1 | 50（0.5%） | 同无芯片 |
| | 金锭 ×1 | 35（0.35%） | 同无芯片 |
| | **磷粉 ×1** | 10（0.1%） | **芯片追加** |
| | **金红石粉 ×1** | 5（0.05%） | **芯片追加** |
| | **白钨矿粉 ×1** | 2（0.02%） | **芯片追加** |

> ℹ️ **芯片判断逻辑：** NEI Formatter 通过 `mOutputs.length > 8` 判断是否为芯片配方（12 > 8），若为真则追加"需要芯片"提示文本。

---

## 9. 蒸汽流体钻井配方 (Steam Fluid Drill, SFD)

蒸汽流体钻井 (SFD) 用于抽取地下流体。NEI 显示配方展示 4 种产出模式，实际产出由效率系统决定。

### 配方表（NEI 显示配方）

| # | 输入 | 输出 | 处理时间 | EU/t | 备注 |
|---|---|---|---|---|---|
| 1 | （无） | 水 2000 mB `gregtech:water` | 0 | 0 | 水模式；Bronze/Steel 均可 |
| 2 | （无） | 蒸馏水 400 mB `ic2distilledwater` | 0 | 0 | 效率 20%；NEI 追加金色提示；需 Steel tier |
| 3 | （无） | 盐水 200 mB `gregtech:saltwater` | 0 | 0 | 效率 10%；NEI 追加金色提示；需 Steel tier |
| 4 | （无） | 岩浆 10 mB `minecraft:lava` | 0 | 0 | 效率 0.5%（下界 5%）；NEI 追加金色提示；需 Steel tier |

### 9.1 各维度/模式产出说明

- **水模式**（Bronze/Steel）：产出水，效率随工作时间累积增长。Bronze +33/tick，Steel +3/tick。
- **蒸馏水模式**（仅 Steel）：效率为水模式的 20%，螺丝刀右击切换。
- **盐水模式**（仅 Steel）：效率为水模式的 10%。
- **岩浆模式**（仅 Steel）：效率极低（0.5%，下界 5%），需大量蒸汽（4000 L/s）。

> ℹ️ **模式切换：** 仅 Steel tier 支持螺丝刀右击切换模式。Bronze 锁定为水模式。切换模式会重置效率累积。

---

## 10. 自驱式机械蒸汽压缩机配方 (Gear Steam Compressor, GSC)

自驱式机械蒸汽压缩机 (GSC) 将普通蒸汽压缩为过热蒸汽，是 GTSR 蒸汽体系的核心升级机器。压缩比例为 **4:1**（4 份蒸汽 → 1 份过热蒸汽），并副产蒸馏水。

### 配方表（NEI 显示配方）

| 输入 | 输出 | 处理时间 | EU/t | 备注 |
|---|---|---|---|---|
| 蒸汽 6400 mB `gregtech:steam` | 过热蒸汽 1600 mB `ic2superheatedsteam`<br>蒸馏水 30 mB `ic2distilledwater` | 0 | 0 | 4:1 压缩比；Bronze tier 基准值 |

> ✅ **4:1 压缩比：** 6400 mB 蒸汽 → 1600 mB 过热蒸汽，比例严格为 4:1。额外副产 30 mB 蒸馏水。过热蒸汽可用于所有支持超热加速的机器（4 倍速）。

---

## 11. 附录

### 11.1 源码文件位置

| 项 | 位置 |
|---|---|
| RecipeMap 注册 | `src/main/java/com/miaokatze/gtsr/api/recipe/GTSRRecipeMaps.java` |
| 配方加载（门面） | `src/main/java/com/miaokatze/gtsr/loader/GTSRRecipeLoader.java` |
| 配方实现入口 | `src/main/java/com/miaokatze/gtsr/loader/recipes/` 按域拆分类：ProcessingMachineRecipes（处理机/芯片/催化剂，含 v1.20.5 TcdsBoostChip）、MultiblockMachineRecipes（多方块工作台/组装机，含 v1.20.5 TcdsController）、ClusterRecipes（v1.11.26 集群 14 条）等 |
| 派发链 | CommonProxy.postInit → `GTSRRecipeLoader.run()` → `safeRegister`（逐注册项 try-catch 错误隔离，单点失败不拖垮其余配方）→ 各域类静态注册方法 |
| 注册时机 | PostInit 阶段（`GTSRRecipeLoader.run()`） |
| 注册顺序 | 焦炉 → 平炉 → 制氨 → 空压机 → 离心机 → 芯片（含 v1.20.5 TcdsBoostChip）→ 催化剂 → 缓存节点 → 魔力环绕器 → 枢纽终端 → 节点清 NBT → 节点 → 多方块工作台 → 多方块组装机（含 v1.20.5 TcdsController）→ 仓室 → 蒸馏水仓 → 地热锅炉显示 → 流体钻井显示 → GSC 显示 → SSE 显示 → CSC 显示 → 聚爆 → DSM 显示 → 加固砖高炉 → 集群（v1.11.26，14 条全组装机配方：2400t、EUt 30/32（LV 档）与 128（MV 档）、编程电路 24 零消耗） |

### 11.2 空值安全机制

GTSRRecipeLoader 实现了完善的空值防护，确保配方注册不会因依赖物品缺失而崩溃：

- `get()` 包装方法：所有物品获取调用均通过包装，null 时输出 warn 日志。
- `hasNull()` 检查：组装机配方输入在注册前检查是否含 null。
- `filterNulls()`：将 null 输入过滤掉，避免 GTRecipeBuilder 崩溃。
- 条件注册：关键物品为 null 时跳过整个配方（如 BC 储罐、IC2 钻管）。
- Tumbaga 回退：`MaterialsAlloy.TUMBAGA` 为 null 时回退到 `Materials.RoseGold`。
- BC 储罐双 modId：先尝试 `"BuildCraft|Factory"`，失败再尝试 `"BuildCraft:Factory"`。

> ℹ️ **提示：** 本页所有配方数据均基于源码 GTSRRecipeMaps.java 和 GTSRRecipeLoader.java 核对。如发现数据与游戏内 NEI 不一致，请优先以游戏内 NEI 显示为准，并提交 issue。

### 11.3 枢纽奇点芯片（工作台合成）

枢纽奇点芯片（Hub Singularity Chip）为**工作台合成**（非组装机），按代码 `GTSRRecipeLoader.registerChipRecipes()`：

| 配方模式 | 输入 |
|---------|------|
| 工作台 | 8× `gt.metaitem.01:19305`（外围）+ 2× 任意 LV 电路（OreDict，中列）+ 1× 蒸汽纠缠奇点（中心） |

布局：`AAA / BCB / AAA`（A=`gt.metaitem.01:19305`、B=任意 LV 电路、C=蒸汽纠缠奇点）。

> v1.10.64 按代码补全：原组装机配方（奇点×8 + 钢板×32 + LV电路×8 + 钢螺丝×64 + LV传感器×8 + LV发射器×8）已废弃，改工作台合成。

> ℹ️ **相关页面：** 有关 GTSR 的 Hub-Node 跨区块传输系统，参阅 [Hub-Node 系统](Hub-System_CN)；有关 Mixin 机制，参阅 [Mixin 机制](Mixin-Mechanics_CN)。

---

> ℹ️ **最后核对版本: v1.20.8 | 核对日期: 2026-09-07**

[返回首页](Home) | [English](Recipes_EN)
