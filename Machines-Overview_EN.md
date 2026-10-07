# Machines overview

[Home](Home) · [中文](Machines-Overview_CN)

This directory covers steam processing, enhanced processing, singularity devices, TCDS and the new spacetime calibration engineering. **Player-facing guide groups are not source inheritance groups.** Dimensions, parallel counts and consumption in the traditional table retain their v1.20.8 review boundary. This update checks the directory and current inheritance, without recalculating every historical value; use current structure hints and NEI for exact requirements.

The directory includes the original 23 entries plus spacetime calibration. The mineral processing cluster has its own modular-system guide. Further gameplay includes [Prosperity](Prosperity-Dimension_EN), [industrial fluids](Industrial-Fluids_EN) and [portable weapons](Portable-Weapons_EN).

## Machine reference

| # | Class Name | Chinese Name | English Name | Size | Base Class | Tier | Steam Type | RecipeMap | Parallel Count |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [MTESteamHubArray](Enhanced-Machines_EN#1-steam-hub-array) | 蒸汽枢纽阵列 | Steam Hub Array | 9×32×9 (variable height 3~32) | MTEHubArrayBase | Bronze/Steel/TungstenSteel | Normal+Dense+Supercritical | None (Hub type) | N/A |
| 2 | [MTEWaterHubArray](Enhanced-Machines_EN#2-water-hub-array) | 蓄水枢纽阵列 | Water Hub Array | 7×7×2-31 | MTEHubArrayBase | Bronze/Steel/TungstenSteel | N/A (any fluid) | None | N/A |
| 3 | [MTESingularityDrillingHub](Steam-Base-Machines_EN#1-singularity-drilling-hub) | 奇点钻井枢纽 | Singularity Drilling Hub | 12×12×12 | MTESteamMultiBlockBase | Steel | Superheated Steam only | None | N/A |
| 4 | [MTELargeCokeOven](Enhanced-Machines_EN#3-large-coke-oven) | 大型焦炉 | Large Coke Oven | 3×7×7 | MTEGTSRMultiBlockBase | Bronze/Steel | No power required | largeCokeOvenRecipes | 24/64 |
| 5 | [MTESiemensMartinFurnace](Enhanced-Machines_EN#4-siemens-martin-furnace) | 平炉 | Siemens-Martin Furnace | 12×19×14 | MTEGTSRMultiBlockBase | Steel | Superheated Steam | siemensMartinRecipes | 64~128 |
| 6 | [MTELargeGeothermalSteamBoiler](Enhanced-Machines_EN#5-large-geothermal-steam-boiler) | 大型地热蒸汽锅炉 | Large Geothermal Steam Boiler | 7×8×7 | MTEGTSRMultiBlockBase | Bronze/Steel | Produces steam | geothermalSteamBoilerRecipes | N/A |
| 7 | [MTEMegaSteamTurbineArray](Enhanced-Machines_EN#6-mega-steam-turbine-array) | 巨型蒸汽轮机机组 | Mega Steam Turbine Array | 13×9-25×13 | MTESingularityModeMachineBase | 12-tier | 7 types | None | N/A |
| 8 | [MTELargeSolarOverpressureArray](Enhanced-Machines_EN#7-large-solar-overpressure-array) | 大型太阳能超压阵列 | Large Solar Overpressure Array | 30×27×7 | MTEGTSRMultiBlockBase | Bronze/Steel/Silver | Produces steam | None | N/A |
| 9 | [MTEKineticProcessingArray](Enhanced-Machines_EN#8-kinetic-processing-array) | 动力加工阵列 | Kinetic Processing Array | 7×5×7 | MTEGTSRMultiBlockBase | 12-tier | Superheated Steam | Dynamic | Formula |
| 10 | [MTEGearSteamCompressor](Enhanced-Machines_EN#9-gear-steam-compressor) | 自驱式机械蒸汽压缩机 | Gear Steam Compressor | 9×5×7 | MTEGTSRMultiBlockBase | Bronze/Steel | Consumes Normal/Produces Superheated | gearSteamCompressorRecipes | N/A |
| 11 | [MTEAmmoniaPlant](Enhanced-Machines_EN#10-ammonia-plant) | 制氨工厂 | Ammonia Plant | 10×14×13 | MTEGTSRMultiBlockBase | Steel | Normal Steam | ammoniaPlantRecipes | 7-level catalyst |
| 12 | [MTESteamFluidDrill](Steam-Base-Machines_EN#2-steam-fluid-drill) | 蒸汽流体钻井 | Steam Fluid Drill | 5×6×5 | MTESteamMultiBlockBase | Bronze/Steel | Normal Steam | steamFluidDrillRecipes | N/A |
| 13 | [MTECrustSteamBorer](Steam-Base-Machines_EN#3-crust-steam-borer) | 地壳蒸汽掘进机 | Crust Steam Borer | 9×11×9 | MTESteamMultiBlockBase | Bronze/Steel | Normal Steam | None | N/A |
| 14 | [MTECrustMatterAggregator](Steam-Base-Machines_EN#4-crust-matter-aggregator) | 地壳物质聚合器 | Crust Matter Aggregator | 26×26×8 | MTESingularityMachineBase | Steel | Normal/Superheated/Supercritical/Dense | None (cross-dim void mining) | N/A |
| 15 | [MTEVeinSteamPyrolyzer](Steam-Base-Machines_EN#5-vein-steam-pyrolyzer) | 地脉蒸汽热解机 | Vein Steam Pyrolyzer | 7×7×7 | MTESteamMultiBlockBase | Bronze/Steel | Normal Steam | None | N/A |
| 16 | [MTELargeSteamFurnace](Steam-Base-Machines_EN#6-large-steam-furnace) | 大型蒸汽熔炉 | Large Steam Furnace | 5×5×5 | MTESteamMultiBlockBase | Bronze/Steel | Normal Steam | furnaceRecipes | 24/48 |
| 17 | [MTEAirCompressor](Steam-Base-Machines_EN#7-air-compressor) | 空气压缩机 | Air Compressor | 5×4×3 | MTESteamMultiBlockBase | Bronze/Steel | Normal Steam | airCompressorRecipes | 1/4 |
| 18 | [MTEAtmosphericCentrifuge](Steam-Base-Machines_EN#8-atmospheric-centrifuge) | 大气离心机 | Atmospheric Centrifuge | 7×4×7 | MTESteamMultiBlockBase | Bronze/Steel | Normal Steam | atmosphericCentrifugeRecipes | 4/16 |
| 19 | [MTESteamSingularityEntangler](Enhanced-Machines_EN#12-steam-singularity-entangler) | 蒸汽奇点纠缠装置 | Steam Singularity Entangler | 24×30×23 | MTESingularityMachineBase | Steel | Steam/Superheated/Supercritical | steamSingularityEntanglerRecipes | N/A |
| 20 | [MTEReinforcedBrickBlastFurnace](Enhanced-Machines_EN#11-reinforced-brick-blast-furnace) | 加固砖高炉 | Reinforced Brick Blast Furnace | 3×3×5 | MTEGTSRMultiBlockBase | Single-tier | No power required | primitiveBlastRecipes | 1-4 |
| 21 | [MTECriticalSingularityCompressor](Enhanced-Machines_EN#13-critical-entangled-singularity-stabilizer) | 临界纠缠奇点稳定装置 | Critical Entangled Singularity Stabilizer | 27×27×21 | MTESingularityMachineBase | Steel | Dense variants only (Tier 2) | criticalSingularityCompressorRecipes | N/A |
| 22 | [MTEDenseStateManipulator](Enhanced-Machines_EN#14-dense-state-steam-manipulator) | 致密态蒸汽操控装置 | Dense State Steam Manipulator | 21×30×11 | MTESingularityMachineBase | Steel | Steam/Dense | denseStateManipulatorRecipes | N/A |
| 23 | [MTEThermoChemicalDenseSteamGenerator](Dense-Steam-Generator_EN) | 热化学致密蒸汽发生系统 | Thermochemical Dense Steam Generator | 12×11×28 | MTEGTSRMultiBlockBase | Single-tier (output tier switching) | Produces Normal/Dense (superheated dense tier) | None (GT5U fuel-table driven) | N/A |
| 24 | [MTESpacetimeCalibration](Spacetime-Calibration_EN) | 时空奇点校准工程 | Spacetime Singularity Calibration Engineering | 43×46×9 | MTEEnhancedMultiBlockBase | LuV+ | Electrical, no steam consumption | None (calibration/travel) | N/A |

## Selection and details

- [Steam base machines](Steam-Base-Machines_EN): drilling, boring, pyrolysis, smelting, air compression, atmospheric centrifuging and the crust matter aggregator. The aggregator belongs to the singularity base.
- [Enhanced machines](Enhanced-Machines_EN): hub arrays, coke ovens, furnaces, boilers, turbines, solar arrays, kinetic processing, ammonia and singularity processing. Several machines now use the custom GTSR base, so the old “11 Enhanced machines” inheritance count is obsolete.
- [Thermochemical dense steam generator](Dense-Steam-Generator_EN): continuous, supply-driven steam production determined by flow, fuel value, efficiency and heat. Fixed output and synergy matrices are retired.
- [Spacetime calibration engineering](Spacetime-Calibration_EN): LuV electrical utility maintaining the Prosperity entrance after 600 ticks of warmup.
- [Mineral processing cluster](Mineral-Processing-Cluster_EN): modular controller, logistics, work and amplifier units; consult its guide for current support status.

## Common operation

Follow each controller's structure hints. Historical claims that all structures use the same glass are not material lists; each machine defines its own materials, hatch limits and facing.

Ordinary, superheated and dense steam variants have different applications. Fourfold superheated acceleration applies only where supported. The singularity drilling hub disables it; singularity and spacetime utilities follow their own operating rules.

<img src="images/MTEAllHatches.png" width="320" alt="Hatch overview">

[Hatches and hubs](Hub-System_EN) · [Recipes](Recipes_EN) · [Singularities](Singularity-System_EN)

> Documentation update: v1.20.98 | Date: 2026-10-07 | Directory, inheritance and new utility updated; traditional numeric data retains its v1.20.8 review boundary and is not claimed to be fully reverified.
