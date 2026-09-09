# 多方块机器总览

GTSR 模组共包含 **23 台多方块机器**，分属 **4 大基类体系**。本页提供总览表、分类说明、术语表与通用规范，各机器的详细参数请参阅对应详情页。

## 1. 概述

23 台多方块机器按基类分为四大体系：

- **MTESteamMultiBlockBase 体系（7 台）**：蒸汽消耗型机器，以蒸汽为主要能源，支持过热蒸汽 4 倍速加速。详见 [蒸汽基座机器](Steam-Base-Machines_CN)。
- **MTEEnhancedMultiBlockBase 体系（11 台）**：增强型机器，大多不直接消耗蒸汽（除特殊说明外），具备更复杂的运行机制。详见 [强化加工机器](Enhanced-Machines_CN)。
- **MTESingularityMachineBase 体系（4 台）**：奇点机制机器，基于蒸汽纠缠奇点运行，含热量累积/奇点产出与跨维度虚空采矿等高级机制。详见对应详情页。
- **MTEGTSRMultiBlockBase 体系（1 台 + 集群）**：GTSR 自研多方块基类（`com.miaokatze.gtsr.common.machine.base.MTEGTSRMultiBlockBase`，派生自 GT5U 的 `MTEEnhancedMultiBlockBase`），承载需要自定义结构/物流范式的机器——第 23 台常规多方块 TCDS 热化学致密蒸汽发生系统（v1.20.2 引入）与矿物处理集群的 14 个模块化单元均实现于该基类。TCDS 详见[致密蒸汽发生系统](Dense-Steam-Generator_CN)，集群另行专页。

> 注：地壳物质聚合器（CMA）虽记录于蒸汽基座机器页，但属于 MTESingularityMachineBase 体系，而非 MTESteamMultiBlockBase 体系。
>
> 注：矿物处理集群（开发中，逐步实装）不按台计入常规机器计数——常规多方块为 22 台蒸汽机器 + TCDS（第 23 台常规多方块，v1.20.2 引入，属 MTEGTSRMultiBlockBase 体系）；集群由 14 个模块化多方块机器（总控 ×1 + 工作单元 ×7 + 增幅单元 ×5 + 物流单元 ×1）组成，作为一套结构/物流系统另行专页，详见[矿物处理集群](Mineral-Processing-Cluster_CN)。

## 2. 总览表

下表列出全部 23 台多方块机器的核心参数。点击类名可跳转到对应详情页。

| # | 类名 | 中文名 | 英文名 | 尺寸 | 基类 | Tier | 蒸汽类型 | RecipeMap | 并行数 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [MTESteamHubArray](Enhanced-Machines_CN#1-蒸汽枢纽阵列-steam-hub-array) | 蒸汽枢纽阵列 | Steam Hub Array | 9×32×9（可变高 3~32） | Enhanced | Bronze/Steel/TungstenSteel | 普通+致密+超临界 | 无（枢纽型） | N/A |
| 2 | [MTEWaterHubArray](Enhanced-Machines_CN#2-蓄水枢纽阵列-water-hub-array) | 蓄水枢纽阵列 | Water Hub Array | 7×7×2-31 | Enhanced | Bronze/Steel/TungstenSteel | N/A（任意流体） | 无 | N/A |
| 3 | [MTESingularityDrillingHub](Steam-Base-Machines_CN#1-奇点钻井枢纽-singularity-drilling-hub) | 奇点钻井枢纽 | Singularity Drilling Hub | 12×12×12 | SteamMultiBase | Steel | 仅过热蒸汽 | 无 | N/A |
| 4 | [MTELargeCokeOven](Enhanced-Machines_CN#3-大型焦炉-large-coke-oven) | 大型焦炉 | Large Coke Oven | 3×7×7 | Enhanced | Bronze/Steel | 无需供能 | largeCokeOvenRecipes | 24/64 |
| 5 | [MTESiemensMartinFurnace](Enhanced-Machines_CN#4-平炉-siemens-martin-furnace) | 平炉 | Siemens-Martin Furnace | 12×19×14 | Enhanced | Steel | 过热蒸汽 | siemensMartinRecipes | 64~128 |
| 6 | [MTELargeGeothermalSteamBoiler](Enhanced-Machines_CN#5-大型地热蒸汽锅炉-large-geothermal-steam-boiler) | 大型地热蒸汽锅炉 | Large Geothermal Steam Boiler | 7×8×7 | Enhanced | Bronze/Steel | 产出蒸汽 | geothermalSteamBoilerRecipes | N/A |
| 7 | [MTEMegaSteamTurbineArray](Enhanced-Machines_CN#6-巨型蒸汽轮机机组-mega-steam-turbine-array) | 巨型蒸汽轮机机组 | Mega Steam Turbine Array | 13×9-25×13 | Enhanced | 12-tier | 7 种 | 无 | N/A |
| 8 | [MTELargeSolarOverpressureArray](Enhanced-Machines_CN#7-大型太阳能超压阵列-large-solar-overpressure-array) | 大型太阳能超压阵列 | Large Solar Overpressure Array | 30×27×7 | Enhanced | Bronze/Steel/Silver | 产出蒸汽 | 无 | N/A |
| 9 | [MTEKineticProcessingArray](Enhanced-Machines_CN#8-动力加工阵列-kinetic-processing-array) | 动力加工阵列 | Kinetic Processing Array | 7×5×7 | Enhanced | 12-tier | 过热蒸汽 | 动态 | 公式 |
| 10 | [MTEGearSteamCompressor](Enhanced-Machines_CN#9-自驱式机械蒸汽压缩机-gear-steam-compressor) | 自驱式机械蒸汽压缩机 | Gear Steam Compressor | 9×5×7 | Enhanced | Bronze/Steel | 消耗普通/产出超热 | gearSteamCompressorRecipes | N/A |
| 11 | [MTEAmmoniaPlant](Enhanced-Machines_CN#10-制氨工厂-ammonia-plant) | 制氨工厂 | Ammonia Plant | 10×14×13 | Enhanced | Steel | 普通蒸汽 | ammoniaPlantRecipes | 7 级催化剂 |
| 12 | [MTESteamFluidDrill](Steam-Base-Machines_CN#2-蒸汽流体钻井-steam-fluid-drill) | 蒸汽流体钻井 | Steam Fluid Drill | 5×6×5 | SteamMultiBase | Bronze/Steel | 普通蒸汽 | steamFluidDrillRecipes | N/A |
| 13 | [MTECrustSteamBorer](Steam-Base-Machines_CN#3-地壳蒸汽掘进机-crust-steam-borer) | 地壳蒸汽掘进机 | Crust Steam Borer | 9×11×9 | SteamMultiBase | Bronze/Steel | 普通蒸汽 | 无 | N/A |
| 14 | [MTECrustMatterAggregator](Steam-Base-Machines_CN#4-地壳物质聚合器-crust-matter-aggregator) | 地壳物质聚合器 | Crust Matter Aggregator | 26×26×8 | SingularityMachineBase | Steel | 普通/过热/超临界/致密 | 无（跨维度虚空采矿） | N/A |
| 15 | [MTEVeinSteamPyrolyzer](Steam-Base-Machines_CN#5-地脉蒸汽热解机-vein-steam-pyrolyzer) | 地脉蒸汽热解机 | Vein Steam Pyrolyzer | 7×7×7 | SteamMultiBase | Bronze/Steel | 普通蒸汽 | 无 | N/A |
| 16 | [MTELargeSteamFurnace](Steam-Base-Machines_CN#6-大型蒸汽熔炉-large-steam-furnace) | 大型蒸汽熔炉 | Large Steam Furnace | 5×5×5 | SteamMultiBase | Bronze/Steel | 普通蒸汽 | furnaceRecipes | 24/48 |
| 17 | [MTEAirCompressor](Steam-Base-Machines_CN#7-空气压缩机-air-compressor) | 空气压缩机 | Air Compressor | 5×4×3 | SteamMultiBase | Bronze/Steel | 普通蒸汽 | airCompressorRecipes | 1/4 |
| 18 | [MTEAtmosphericCentrifuge](Steam-Base-Machines_CN#8-大气离心机-atmospheric-centrifuge) | 大气离心机 | Atmospheric Centrifuge | 7×4×7 | SteamMultiBase | Bronze/Steel | 普通蒸汽 | atmosphericCentrifugeRecipes | 4/16 |
| 19 | [MTESteamSingularityEntangler](Enhanced-Machines_CN#12-蒸汽奇点纠缠装置-steam-singularity-entangler) | 蒸汽奇点纠缠装置 | Steam Singularity Entangler | 24×30×23 | SingularityMachineBase | Steel | 蒸汽/过热/超临界 | steamSingularityEntanglerRecipes | N/A |
| 20 | [MTEReinforcedBrickBlastFurnace](Enhanced-Machines_CN#11-加固砖高炉-reinforced-brick-blast-furnace) | 加固砖高炉 | Reinforced Brick Blast Furnace | 3×3×5 | Enhanced | 单级 | 无需供能 | primitiveBlastRecipes | 1-4 |
| 21 | [MTECriticalSingularityCompressor](Enhanced-Machines_CN#13-临界纠缠奇点稳定装置-critical-entangled-singularity-stabilizer) | 临界纠缠奇点稳定装置 | Critical Entangled Singularity Stabilizer | 27×27×21 | SingularityMachineBase | Steel | 仅致密变体（等级2） | criticalSingularityCompressorRecipes | N/A |
| 22 | [MTEDenseStateManipulator](Enhanced-Machines_CN#14-致密态蒸汽操控装置-dense-state-steam-manipulator) | 致密态蒸汽操控装置 | Dense State Steam Manipulator | 21×30×11 | SingularityMachineBase | Steel | 蒸汽/致密 | denseStateManipulatorRecipes | N/A |
| 23 | [MTEThermoChemicalDenseSteamGenerator](Dense-Steam-Generator_CN) | 热化学致密蒸汽发生系统 | Thermochemical Dense Steam Generator | 12×11×28 | GTSRMultiBlockBase | 单级（输出档位切换） | 产出普通/致密（致密过热档） | 无（GT5U 燃料表驱动） | N/A |

## 3. 分类说明

### MTESteamMultiBlockBase 体系（7 台）

蒸汽消耗型多方块机器，以蒸汽为主要能源。核心特性：

- **蒸汽消耗**：通过蒸汽输入仓供给蒸汽，不同机器有不同的蒸汽消耗速率。
- **过热蒸汽 4 倍速**：全等级可用（青铜级也可过热 4 倍速）。当 `isHighPressure` 为 true 且供给过热蒸汽（`ic2superheatedsteam`）时，工作速度提升至 4 倍。
- **Tier 分级**：多数支持 Bronze(1) / Steel(2) 两档，少数仅 Steel。

包含机器：[奇点钻井枢纽](Steam-Base-Machines_CN#1-奇点钻井枢纽-singularity-drilling-hub)、[蒸汽流体钻井](Steam-Base-Machines_CN#2-蒸汽流体钻井-steam-fluid-drill)、[地壳蒸汽掘进机](Steam-Base-Machines_CN#3-地壳蒸汽掘进机-crust-steam-borer)、[地脉蒸汽热解机](Steam-Base-Machines_CN#5-地脉蒸汽热解机-vein-steam-pyrolyzer)、[大型蒸汽熔炉](Steam-Base-Machines_CN#6-大型蒸汽熔炉-large-steam-furnace)、[空气压缩机](Steam-Base-Machines_CN#7-空气压缩机-air-compressor)、[大气离心机](Steam-Base-Machines_CN#8-大气离心机-atmospheric-centrifuge)。

### MTEEnhancedMultiBlockBase 体系（11 台）

增强型多方块机器，大多不直接消耗蒸汽（除特殊说明外），具备更复杂的运行机制。核心特性：

- **无需蒸汽供能**：多数机器自发运行或采用其他能源机制（如地热、太阳能）。
- **复杂机制**：包含热量系统、催化剂分级、枢纽-节点传输、动态 RecipeMap 等高级功能。
- **特殊供能**：平炉需过热蒸汽、制氨工厂需蒸汽+炼油气、动力加工阵列需过热蒸汽、机械蒸汽压缩机消耗普通蒸汽产出超热蒸汽。

包含机器：[蒸汽枢纽阵列](Enhanced-Machines_CN#1-蒸汽枢纽阵列-steam-hub-array)、[蓄水枢纽阵列](Enhanced-Machines_CN#2-蓄水枢纽阵列-water-hub-array)、[大型焦炉](Enhanced-Machines_CN#3-大型焦炉-large-coke-oven)、[平炉](Enhanced-Machines_CN#4-平炉-siemens-martin-furnace)、[大型地热蒸汽锅炉](Enhanced-Machines_CN#5-大型地热蒸汽锅炉-large-geothermal-steam-boiler)、[巨型蒸汽轮机机组](Enhanced-Machines_CN#6-巨型蒸汽轮机机组-mega-steam-turbine-array)、[大型太阳能超压阵列](Enhanced-Machines_CN#7-大型太阳能超压阵列-large-solar-overpressure-array)、[动力加工阵列](Enhanced-Machines_CN#8-动力加工阵列-kinetic-processing-array)、[自驱式机械蒸汽压缩机](Enhanced-Machines_CN#9-自驱式机械蒸汽压缩机-gear-steam-compressor)、[制氨工厂](Enhanced-Machines_CN#10-制氨工厂-ammonia-plant)、[加固砖高炉](Enhanced-Machines_CN#11-加固砖高炉-reinforced-brick-blast-furnace)。

### MTESingularityMachineBase 体系（4 台）

奇点机制多方块机器，基于蒸汽纠缠奇点运行。核心特性：

- **奇点消耗/产出**：消耗奇点燃料或累积热量产出奇点（蒸汽纠缠奇点/临界蒸汽纠缠奇点）。
- **高级机制**：热量累积公式、蒸汽压缩/解压双模式、跨维度虚空采矿等。
- **无 4 倍速**：本体系不享受 SteamMultiBlockBase 的过热蒸汽 4 倍速加速。

包含机器：[地壳物质聚合器](Steam-Base-Machines_CN#4-地壳物质聚合器-crust-matter-aggregator)（详见蒸汽基座机器页）、[蒸汽奇点纠缠装置](Enhanced-Machines_CN#12-蒸汽奇点纠缠装置-steam-singularity-entangler)、[临界纠缠奇点稳定装置](Enhanced-Machines_CN#13-临界纠缠奇点稳定装置-critical-entangled-singularity-stabilizer)、[致密态蒸汽操控装置](Enhanced-Machines_CN#14-致密态蒸汽操控装置-dense-state-steam-manipulator)（详见强化加工机器页）。

### MTEGTSRMultiBlockBase 体系（1 台常规机器 + 集群）

GTSR 自研多方块基类（派生自 GT5U `MTEEnhancedMultiBlockBase`），承载需要自定义结构/物流范式的机器。核心特性：

- **自研结构范式**：不直接套用其余三大基类的供能/配方路径，而是按机器各自机制自定义结构定义与运行逻辑。
- **TCDS（第 23 台常规多方块，v1.20.2 引入）**：热化学致密蒸汽发生系统——吞噬一切可燃流体的多方块蒸汽巨兽，接受 GT5U 燃气轮机/柴油/半流体燃料表全部流体，以热量系统驱动蒸汽产出，支持油气协同燃烧与输出档位切换。详见[致密蒸汽发生系统](Dense-Steam-Generator_CN)。
- **矿物处理集群的 14 个模块化单元**同属本基类，但集群作为结构/物流系统不按台计入常规机器计数（见下节）。

### 矿物处理集群（14 个模块化 MTE，独立专页）

矿物处理集群（开发中，逐步实装）的 14 个模块化多方块机器（总控 ×1 + 工作单元 ×7 + 增幅单元 ×5 + 物流单元 ×1）虽实现于 MTEGTSRMultiBlockBase 基类，但它是一套结构/物流系统而非单台机器：主段加延伸段搭出框架，物流单元定义处理链，工作单元按链执行加工，增幅单元提供增益。集群不按台计入常规机器计数——**常规多方块为 22 台蒸汽机器 + TCDS（第 23 台，v1.20.2 引入，见总表 #23），集群另行专页**。详见[矿物处理集群](Mineral-Processing-Cluster_CN)。

## 4. 术语表

| 术语 | 说明 |
|---|---|
| Tier 系统 | 机器的等级分级。多数机器支持 Bronze(1) / Steel(2) 两档，部分支持 TungstenSteel(3) 或 Nickel(3)，少数仅 Steel。Tier 越高，并行数、效率、产出越好，但蒸汽消耗也更高。部分机器（如涡轮阵列、动力加工阵列）支持 12 级（Steel→UMV）。 |
| 蒸汽类型 | GTSR 涉及的蒸汽类型：普通蒸汽（`steam`）、过热蒸汽（`ic2superheatedsteam`）、致密蒸汽（`dense_steam`）、致密过热蒸汽、超临界蒸汽（`sc_steam`）、致密超临界蒸汽。不同机器接受不同类型。 |
| 并行数 | 机器单次工作周期内可同时处理的配方数量。并行数越高，单位时间产出越多。部分机器并行数随 Tier 提升（如大型蒸汽熔炉 Bronze=24/Steel=48），部分由公式或催化剂决定。 |
| 超热加速机制 | SteamMultiBlockBase 体系的核心机制：当 `isHighPressure` 为 true 且供给过热蒸汽时，工作速度提升至 4 倍（工作周期 ÷ 4）。并非所有机器都启用此机制（如奇点钻井枢纽显式禁用）。 |
| RecipeMap | 配方映射表，定义机器可处理的配方。部分机器的 RecipeMap 仅用于 NEI 显示，实际不查询配方（如虚空采矿类机器）。 |
| lEUt | 逻辑 EU/tick，表示机器的能耗等级。负值表示发电，正值表示耗电。蒸汽机器中 lEUt 主要用于换算蒸汽消耗量。 |

## 5. 通用规范

### 结构搭建

- **Casing-first 结构**：所有多方块机器采用 casing-first 校验模式，先识别外壳方块再校验内部结构。
- **防爆玻璃**：使用 GT5U `sBlockGlass1` meta 10（强化玻璃）替代原版玻璃，确保多方块结构识别兼容性。
- **控制器朝向**：控制器方块需面向有效方向，结构以控制器为基准构建。

### 仓室配置

- 蒸汽输入仓：`MTEHatchSteamInput` / `MTEHatchSteamInputMulti`
- 压力蒸汽输入：`MTEHatchPressureSteamInput`
- 压力蒸汽冷却：`MTEHatchPressureSteamCooling`
- 输入/输出总线：`MTEHatchInputBus` / `MTEHatchOutputBus`（含 Multi 变体）
- 输入/输出仓：`MTEHatchInput` / `MTEHatchOutput`（含 Multi 变体）
- 能源仓：`MTEHatchEnergy`（部分 Enhanced 机器）
- Dynamo 仓：`MTEHatchDynamo` / `MTEHatchDynamoMulti`（涡轮阵列）

<img src="images/MTEAllHatches.png" width="320" alt="仓室类型一览 / All Hatches">

### 超热蒸汽供给

过热蒸汽需通过 `ic2superheatedsteam` 流体输入。常见来源：IC2 蒸汽锅炉+加热器、GTSR 平炉副产、GTSR 机械蒸汽压缩机产出。过热蒸汽冷却后变为普通蒸汽，可循环利用。

> ℹ️ **注意：** 奇点钻井枢纽虽要求过热蒸汽，但**不**享受 4 倍速加速（显式禁用）。这是设计取舍：它必须过热才能运行，但加速效果被关闭。

## 6. 详情页导航

### SteamMultiBase 体系

详见 [蒸汽基座机器（8 台）](Steam-Base-Machines_CN)，包含：

- [奇点钻井枢纽](Steam-Base-Machines_CN#1-奇点钻井枢纽-singularity-drilling-hub)
- [蒸汽流体钻井](Steam-Base-Machines_CN#2-蒸汽流体钻井-steam-fluid-drill)
- [地壳蒸汽掘进机](Steam-Base-Machines_CN#3-地壳蒸汽掘进机-crust-steam-borer)
- [地壳物质聚合器](Steam-Base-Machines_CN#4-地壳物质聚合器-crust-matter-aggregator)
- [地脉蒸汽热解机](Steam-Base-Machines_CN#5-地脉蒸汽热解机-vein-steam-pyrolyzer)
- [大型蒸汽熔炉](Steam-Base-Machines_CN#6-大型蒸汽熔炉-large-steam-furnace)
- [空气压缩机](Steam-Base-Machines_CN#7-空气压缩机-air-compressor)
- [大气离心机](Steam-Base-Machines_CN#8-大气离心机-atmospheric-centrifuge)

### EnhancedMultiBlockBase 体系

详见 [强化加工机器（14 台）](Enhanced-Machines_CN)，包含：

- [蒸汽枢纽阵列](Enhanced-Machines_CN#1-蒸汽枢纽阵列-steam-hub-array)
- [蓄水枢纽阵列](Enhanced-Machines_CN#2-蓄水枢纽阵列-water-hub-array)
- [大型焦炉](Enhanced-Machines_CN#3-大型焦炉-large-coke-oven)
- [平炉](Enhanced-Machines_CN#4-平炉-siemens-martin-furnace)
- [大型地热蒸汽锅炉](Enhanced-Machines_CN#5-大型地热蒸汽锅炉-large-geothermal-steam-boiler)
- [巨型蒸汽轮机机组](Enhanced-Machines_CN#6-巨型蒸汽轮机机组-mega-steam-turbine-array)
- [大型太阳能超压阵列](Enhanced-Machines_CN#7-大型太阳能超压阵列-large-solar-overpressure-array)
- [动力加工阵列](Enhanced-Machines_CN#8-动力加工阵列-kinetic-processing-array)
- [自驱式机械蒸汽压缩机](Enhanced-Machines_CN#9-自驱式机械蒸汽压缩机-gear-steam-compressor)
- [制氨工厂](Enhanced-Machines_CN#10-制氨工厂-ammonia-plant)
- [加固砖高炉](Enhanced-Machines_CN#11-加固砖高炉-reinforced-brick-blast-furnace)
- [蒸汽奇点纠缠装置](Enhanced-Machines_CN#12-蒸汽奇点纠缠装置-steam-singularity-entangler)
- [临界纠缠奇点稳定装置](Enhanced-Machines_CN#13-临界纠缠奇点稳定装置-critical-entangled-singularity-stabilizer)
- [致密态蒸汽操控装置](Enhanced-Machines_CN#14-致密态蒸汽操控装置-dense-state-steam-manipulator)

### GTSRMultiBlockBase 体系

详见 [致密蒸汽发生系统（TCDS，1 台）](Dense-Steam-Generator_CN)，包含：

- [热化学致密蒸汽发生系统](Dense-Steam-Generator_CN)（第 23 台常规多方块，v1.20.2 引入）

另：[矿物处理集群](Mineral-Processing-Cluster_CN)（开发中，逐步实装）的 14 个模块化单元同属本基类，作为结构/物流系统独立专页。

---

> 最后核对版本: v1.20.8 | 核对日期: 2026-09-07

