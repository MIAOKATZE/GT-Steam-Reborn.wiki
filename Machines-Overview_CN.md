# 机器总览

[首页](Home) · [English](Machines-Overview_EN)

本页列出蒸汽加工、强化加工、奇点设备、TCDS 与新增时空校准工程。机器详情按玩法分组；**玩家文档分组不等同于源码基类**。传统机器表的尺寸、并行与能耗沿用原 v1.20.8 资料，本轮复核目录与当前类继承，未逐机重算全部数值；具体结构提示与 NEI 优先。

当前入口覆盖原有23项及新增时空校准工程；矿物处理集群作为模块化系统独立说明。完整玩法还包括[繁荣维度](Prosperity-Dimension_CN)、[工业流体](Industrial-Fluids_CN)和[便携武器](Portable-Weapons_CN)。

## 机器速查

| # | 类名 | 中文名 | 英文名 | 尺寸 | 基类 | Tier | 蒸汽类型 | RecipeMap | 并行数 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [MTESteamHubArray](Enhanced-Machines_CN#1-蒸汽枢纽阵列-steam-hub-array) | 蒸汽枢纽阵列 | Steam Hub Array | 9×32×9（可变高 3~32） | MTEHubArrayBase | Bronze/Steel/TungstenSteel | 普通+致密+超临界 | 无（枢纽型） | N/A |
| 2 | [MTEWaterHubArray](Enhanced-Machines_CN#2-蓄水枢纽阵列-water-hub-array) | 蓄水枢纽阵列 | Water Hub Array | 7×7×2-31 | MTEHubArrayBase | Bronze/Steel/TungstenSteel | N/A（任意流体） | 无 | N/A |
| 3 | [MTESingularityDrillingHub](Steam-Base-Machines_CN#1-奇点钻井枢纽-singularity-drilling-hub) | 奇点钻井枢纽 | Singularity Drilling Hub | 12×12×12 | MTESteamMultiBlockBase | Steel | 仅过热蒸汽 | 无 | N/A |
| 4 | [MTELargeCokeOven](Enhanced-Machines_CN#3-大型焦炉-large-coke-oven) | 大型焦炉 | Large Coke Oven | 3×7×7 | MTEGTSRMultiBlockBase | Bronze/Steel | 无需供能 | largeCokeOvenRecipes | 24/64 |
| 5 | [MTESiemensMartinFurnace](Enhanced-Machines_CN#4-平炉-siemens-martin-furnace) | 平炉 | Siemens-Martin Furnace | 12×19×14 | MTEGTSRMultiBlockBase | Steel | 过热蒸汽 | siemensMartinRecipes | 64~128 |
| 6 | [MTELargeGeothermalSteamBoiler](Enhanced-Machines_CN#5-大型地热蒸汽锅炉-large-geothermal-steam-boiler) | 大型地热蒸汽锅炉 | Large Geothermal Steam Boiler | 7×8×7 | MTEGTSRMultiBlockBase | Bronze/Steel | 产出蒸汽 | geothermalSteamBoilerRecipes | N/A |
| 7 | [MTEMegaSteamTurbineArray](Enhanced-Machines_CN#6-巨型蒸汽轮机机组-mega-steam-turbine-array) | 巨型蒸汽轮机机组 | Mega Steam Turbine Array | 13×9-25×13 | MTESingularityModeMachineBase | 12-tier | 7 种 | 无 | N/A |
| 8 | [MTELargeSolarOverpressureArray](Enhanced-Machines_CN#7-大型太阳能超压阵列-large-solar-overpressure-array) | 大型太阳能超压阵列 | Large Solar Overpressure Array | 30×27×7 | MTEGTSRMultiBlockBase | Bronze/Steel/Silver | 产出蒸汽 | 无 | N/A |
| 9 | [MTEKineticProcessingArray](Enhanced-Machines_CN#8-动力加工阵列-kinetic-processing-array) | 动力加工阵列 | Kinetic Processing Array | 7×5×7 | MTEGTSRMultiBlockBase | 12-tier | 过热蒸汽 | 动态 | 公式 |
| 10 | [MTEGearSteamCompressor](Enhanced-Machines_CN#9-自驱式机械蒸汽压缩机-gear-steam-compressor) | 自驱式机械蒸汽压缩机 | Gear Steam Compressor | 9×5×7 | MTEGTSRMultiBlockBase | Bronze/Steel | 消耗普通/产出超热 | gearSteamCompressorRecipes | N/A |
| 11 | [MTEAmmoniaPlant](Enhanced-Machines_CN#10-制氨工厂-ammonia-plant) | 制氨工厂 | Ammonia Plant | 10×14×13 | MTEGTSRMultiBlockBase | Steel | 普通蒸汽 | ammoniaPlantRecipes | 7 级催化剂 |
| 12 | [MTESteamFluidDrill](Steam-Base-Machines_CN#2-蒸汽流体钻井-steam-fluid-drill) | 蒸汽流体钻井 | Steam Fluid Drill | 5×6×5 | MTESteamMultiBlockBase | Bronze/Steel | 普通蒸汽 | steamFluidDrillRecipes | N/A |
| 13 | [MTECrustSteamBorer](Steam-Base-Machines_CN#3-地壳蒸汽掘进机-crust-steam-borer) | 地壳蒸汽掘进机 | Crust Steam Borer | 9×11×9 | MTESteamMultiBlockBase | Bronze/Steel | 普通蒸汽 | 无 | N/A |
| 14 | [MTECrustMatterAggregator](Steam-Base-Machines_CN#4-地壳物质聚合器-crust-matter-aggregator) | 地壳物质聚合器 | Crust Matter Aggregator | 26×26×8 | MTESingularityMachineBase | Steel | 普通/过热/超临界/致密 | 无（跨维度虚空采矿） | N/A |
| 15 | [MTEVeinSteamPyrolyzer](Steam-Base-Machines_CN#5-地脉蒸汽热解机-vein-steam-pyrolyzer) | 地脉蒸汽热解机 | Vein Steam Pyrolyzer | 7×7×7 | MTESteamMultiBlockBase | Bronze/Steel | 普通蒸汽 | 无 | N/A |
| 16 | [MTELargeSteamFurnace](Steam-Base-Machines_CN#6-大型蒸汽熔炉-large-steam-furnace) | 大型蒸汽熔炉 | Large Steam Furnace | 5×5×5 | MTESteamMultiBlockBase | Bronze/Steel | 普通蒸汽 | furnaceRecipes | 24/48 |
| 17 | [MTEAirCompressor](Steam-Base-Machines_CN#7-空气压缩机-air-compressor) | 空气压缩机 | Air Compressor | 5×4×3 | MTESteamMultiBlockBase | Bronze/Steel | 普通蒸汽 | airCompressorRecipes | 1/4 |
| 18 | [MTEAtmosphericCentrifuge](Steam-Base-Machines_CN#8-大气离心机-atmospheric-centrifuge) | 大气离心机 | Atmospheric Centrifuge | 7×4×7 | MTESteamMultiBlockBase | Bronze/Steel | 普通蒸汽 | atmosphericCentrifugeRecipes | 4/16 |
| 19 | [MTESteamSingularityEntangler](Enhanced-Machines_CN#12-蒸汽奇点纠缠装置-steam-singularity-entangler) | 蒸汽奇点纠缠装置 | Steam Singularity Entangler | 24×30×23 | MTESingularityMachineBase | Steel | 蒸汽/过热/超临界 | steamSingularityEntanglerRecipes | N/A |
| 20 | [MTEReinforcedBrickBlastFurnace](Enhanced-Machines_CN#11-加固砖高炉-reinforced-brick-blast-furnace) | 加固砖高炉 | Reinforced Brick Blast Furnace | 3×3×5 | MTEGTSRMultiBlockBase | 单级 | 无需供能 | primitiveBlastRecipes | 1-4 |
| 21 | [MTECriticalSingularityCompressor](Enhanced-Machines_CN#13-临界纠缠奇点稳定装置-critical-entangled-singularity-stabilizer) | 临界纠缠奇点稳定装置 | Critical Entangled Singularity Stabilizer | 27×27×21 | MTESingularityMachineBase | Steel | 仅致密变体（等级2） | criticalSingularityCompressorRecipes | N/A |
| 22 | [MTEDenseStateManipulator](Enhanced-Machines_CN#14-致密态蒸汽操控装置-dense-state-steam-manipulator) | 致密态蒸汽操控装置 | Dense State Steam Manipulator | 21×30×11 | MTESingularityMachineBase | Steel | 蒸汽/致密 | denseStateManipulatorRecipes | N/A |
| 23 | [MTEThermoChemicalDenseSteamGenerator](Dense-Steam-Generator_CN) | 热化学致密蒸汽发生系统 | Thermochemical Dense Steam Generator | 12×11×28 | MTEGTSRMultiBlockBase | 单级（输出档位切换） | 产出普通/过热及致密变体 | 无（GT5U 燃料表驱动） | N/A |
| 24 | [MTESpacetimeCalibration](Spacetime-Calibration_CN) | 时空奇点校准工程 | Spacetime Singularity Calibration Engineering | 43×46×9 | MTEEnhancedMultiBlockBase | LuV+ | 电力，无蒸汽消耗 | 无（校准/传送） | N/A |

## 选型与详情

- [蒸汽基座机器](Steam-Base-Machines_CN)：蒸汽钻井、掘进、热解、熔炼、空气压缩、大气离心及地壳物质聚合器。后者属于奇点基类。
- [强化加工机器](Enhanced-Machines_CN)：枢纽阵列、焦炉、平炉、锅炉、轮机、太阳能阵列、动力加工、制氨与奇点加工设备。现行多台设备已迁入 GTSR 自研基类，不再按旧“11台 Enhanced”统计。
- [热化学致密蒸汽发生系统](Dense-Steam-Generator_CN)：供给驱动的连续流体供汽设备，输出由流量、燃料热值、效率和热量共同决定；旧版固定输出与协同矩阵已退役。
- [时空奇点校准工程](Spacetime-Calibration_CN)：LuV 电力辅助机器，预热600tick后维持繁荣维度入口。
- [矿物处理集群](Mineral-Processing-Cluster_CN)：主控、物流、工作与增幅单元构成的模块化加工系统，详见专页当前支持状态。

## 通用操作

按各控制器结构提示搭建，不能把历史“所有结构一律同种玻璃”当作材料清单；每台机器的材质、仓室限制与朝向以本机提示为准。

普通蒸汽、过热蒸汽、致密蒸汽及其高级变体的适用范围不同。过热蒸汽四倍速适用于支持加速的蒸汽机器；奇点钻井枢纽禁用该加速，奇点设备和时空校准设备按各自机制运行。

<img src="images/MTEAllHatches.png" width="320" alt="仓室类型一览">

[仓室与枢纽](Hub-System_CN) · [配方系统](Recipes_CN) · [奇点系统](Singularity-System_CN)

> 文档更新: v1.20.98 | 日期: 2026-10-07 | 本轮更新机器目录、基类与新增设备；传统参数沿用 v1.20.8 历史核对边界，未宣称全量现版重验。
