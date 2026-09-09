# Multiblock Machines Overview

The GTSR mod includes a total of **23 multiblock machines**, belonging to **4 major base class systems**. This page provides an overview table, classification descriptions, a glossary, and general specifications. For detailed parameters of each machine, please refer to the corresponding detail page.

## 1. Overview

The 23 multiblock machines are divided into four major systems by base class:

- **MTESteamMultiBlockBase System (7 machines)**: Steam consumption machines that use steam as their primary energy source, supporting 4x speed acceleration with superheated steam. See [Steam Base Machines](Steam-Base-Machines_EN).
- **MTEEnhancedMultiBlockBase System (11 machines)**: Enhanced machines, most of which do not directly consume steam (unless specifically noted), featuring more complex operating mechanisms. See [Enhanced Machines](Enhanced-Machines_EN).
- **MTESingularityMachineBase System (4 machines)**: Singularity-mechanic machines that run on Steam Entangled Singularities, featuring heat accumulation/singularity production and cross-dimensional void mining. See the corresponding detail pages.
- **MTEGTSRMultiBlockBase System (1 machine + cluster)**: GTSR's in-house multiblock base class (`com.miaokatze.gtsr.common.machine.base.MTEGTSRMultiBlockBase`, derived from GT5U's `MTEEnhancedMultiBlockBase`), hosting machines that need custom structure/logistics paradigms — the 23rd regular multiblock, the TCDS Thermochemical Dense Steam Generator (introduced in v1.20.2), and the 14 modular units of the Mineral Processing Cluster are all implemented on this base class. For TCDS see [Dense Steam Generator](Dense-Steam-Generator_EN); the cluster has its own dedicated page.

> Note: The Crust Matter Aggregator (CMA) is documented on the Steam Base Machines page but belongs to the MTESingularityMachineBase system, not MTESteamMultiBlockBase.
>
> Note: The Mineral Processing Cluster (in development, rolling out progressively) is not counted per-machine in the regular machine count — the regular multiblocks are 22 steam machines + TCDS (the 23rd regular multiblock, introduced in v1.20.2, belonging to the MTEGTSRMultiBlockBase system); the cluster consists of 14 modular multiblock machines (1 controller + 7 work units + 5 amplifier units + 1 logistics unit) and, as a standalone structure/logistics system, has its own dedicated page. See [Mineral Processing Cluster](Mineral-Processing-Cluster_EN).

## 2. Overview Table

The table below lists the core parameters of all 23 multiblock machines. Click the class name to jump to the corresponding detail page.

| # | Class Name | Chinese Name | English Name | Size | Base Class | Tier | Steam Type | RecipeMap | Parallel Count |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [MTESteamHubArray](Enhanced-Machines_EN#1-steam-hub-array) | 蒸汽枢纽阵列 | Steam Hub Array | 9×32×9 (variable height 3~32) | Enhanced | Bronze/Steel/TungstenSteel | Normal+Dense+Supercritical | None (Hub type) | N/A |
| 2 | [MTEWaterHubArray](Enhanced-Machines_EN#2-water-hub-array) | 蓄水枢纽阵列 | Water Hub Array | 7×7×2-31 | Enhanced | Bronze/Steel/TungstenSteel | N/A (any fluid) | None | N/A |
| 3 | [MTESingularityDrillingHub](Steam-Base-Machines_EN#1-singularity-drilling-hub) | 奇点钻井枢纽 | Singularity Drilling Hub | 12×12×12 | SteamMultiBase | Steel | Superheated Steam only | None | N/A |
| 4 | [MTELargeCokeOven](Enhanced-Machines_EN#3-large-coke-oven) | 大型焦炉 | Large Coke Oven | 3×7×7 | Enhanced | Bronze/Steel | No power required | largeCokeOvenRecipes | 24/64 |
| 5 | [MTESiemensMartinFurnace](Enhanced-Machines_EN#4-siemens-martin-furnace) | 平炉 | Siemens-Martin Furnace | 12×19×14 | Enhanced | Steel | Superheated Steam | siemensMartinRecipes | 64~128 |
| 6 | [MTELargeGeothermalSteamBoiler](Enhanced-Machines_EN#5-large-geothermal-steam-boiler) | 大型地热蒸汽锅炉 | Large Geothermal Steam Boiler | 7×8×7 | Enhanced | Bronze/Steel | Produces steam | geothermalSteamBoilerRecipes | N/A |
| 7 | [MTEMegaSteamTurbineArray](Enhanced-Machines_EN#6-mega-steam-turbine-array) | 巨型蒸汽轮机机组 | Mega Steam Turbine Array | 13×9-25×13 | Enhanced | 12-tier | 7 types | None | N/A |
| 8 | [MTELargeSolarOverpressureArray](Enhanced-Machines_EN#7-large-solar-overpressure-array) | 大型太阳能超压阵列 | Large Solar Overpressure Array | 30×27×7 | Enhanced | Bronze/Steel/Silver | Produces steam | None | N/A |
| 9 | [MTEKineticProcessingArray](Enhanced-Machines_EN#8-kinetic-processing-array) | 动力加工阵列 | Kinetic Processing Array | 7×5×7 | Enhanced | 12-tier | Superheated Steam | Dynamic | Formula |
| 10 | [MTEGearSteamCompressor](Enhanced-Machines_EN#9-gear-steam-compressor) | 自驱式机械蒸汽压缩机 | Gear Steam Compressor | 9×5×7 | Enhanced | Bronze/Steel | Consumes Normal/Produces Superheated | gearSteamCompressorRecipes | N/A |
| 11 | [MTEAmmoniaPlant](Enhanced-Machines_EN#10-ammonia-plant) | 制氨工厂 | Ammonia Plant | 10×14×13 | Enhanced | Steel | Normal Steam | ammoniaPlantRecipes | 7-level catalyst |
| 12 | [MTESteamFluidDrill](Steam-Base-Machines_EN#2-steam-fluid-drill) | 蒸汽流体钻井 | Steam Fluid Drill | 5×6×5 | SteamMultiBase | Bronze/Steel | Normal Steam | steamFluidDrillRecipes | N/A |
| 13 | [MTECrustSteamBorer](Steam-Base-Machines_EN#3-crust-steam-borer) | 地壳蒸汽掘进机 | Crust Steam Borer | 9×11×9 | SteamMultiBase | Bronze/Steel | Normal Steam | None | N/A |
| 14 | [MTECrustMatterAggregator](Steam-Base-Machines_EN#4-crust-matter-aggregator) | 地壳物质聚合器 | Crust Matter Aggregator | 26×26×8 | SingularityMachineBase | Steel | Normal/Superheated/Supercritical/Dense | None (cross-dim void mining) | N/A |
| 15 | [MTEVeinSteamPyrolyzer](Steam-Base-Machines_EN#5-vein-steam-pyrolyzer) | 地脉蒸汽热解机 | Vein Steam Pyrolyzer | 7×7×7 | SteamMultiBase | Bronze/Steel | Normal Steam | None | N/A |
| 16 | [MTELargeSteamFurnace](Steam-Base-Machines_EN#6-large-steam-furnace) | 大型蒸汽熔炉 | Large Steam Furnace | 5×5×5 | SteamMultiBase | Bronze/Steel | Normal Steam | furnaceRecipes | 24/48 |
| 17 | [MTEAirCompressor](Steam-Base-Machines_EN#7-air-compressor) | 空气压缩机 | Air Compressor | 5×4×3 | SteamMultiBase | Bronze/Steel | Normal Steam | airCompressorRecipes | 1/4 |
| 18 | [MTEAtmosphericCentrifuge](Steam-Base-Machines_EN#8-atmospheric-centrifuge) | 大气离心机 | Atmospheric Centrifuge | 7×4×7 | SteamMultiBase | Bronze/Steel | Normal Steam | atmosphericCentrifugeRecipes | 4/16 |
| 19 | [MTESteamSingularityEntangler](Enhanced-Machines_EN#12-steam-singularity-entangler) | 蒸汽奇点纠缠装置 | Steam Singularity Entangler | 24×30×23 | SingularityMachineBase | Steel | Steam/Superheated/Supercritical | steamSingularityEntanglerRecipes | N/A |
| 20 | [MTEReinforcedBrickBlastFurnace](Enhanced-Machines_EN#11-reinforced-brick-blast-furnace) | 加固砖高炉 | Reinforced Brick Blast Furnace | 3×3×5 | Enhanced | Single-tier | No power required | primitiveBlastRecipes | 1-4 |
| 21 | [MTECriticalSingularityCompressor](Enhanced-Machines_EN#13-critical-entangled-singularity-stabilizer) | 临界纠缠奇点稳定装置 | Critical Entangled Singularity Stabilizer | 27×27×21 | SingularityMachineBase | Steel | Dense variants only (Tier 2) | criticalSingularityCompressorRecipes | N/A |
| 22 | [MTEDenseStateManipulator](Enhanced-Machines_EN#14-dense-state-steam-manipulator) | 致密态蒸汽操控装置 | Dense State Steam Manipulator | 21×30×11 | SingularityMachineBase | Steel | Steam/Dense | denseStateManipulatorRecipes | N/A |
| 23 | [MTEThermoChemicalDenseSteamGenerator](Dense-Steam-Generator_EN) | 热化学致密蒸汽发生系统 | Thermochemical Dense Steam Generator | 12×11×28 | GTSRMultiBlockBase | Single-tier (output tier switching) | Produces Normal/Dense (superheated dense tier) | None (GT5U fuel-table driven) | N/A |

## 3. Classification Description

### MTESteamMultiBlockBase System (7 machines)

Steam consumption multiblock machines that use steam as their primary energy source. Core features:

- **Steam Consumption**: Steam is supplied through steam input hatches, with different machines having different steam consumption rates.
- **4x Superheated Steam Speed**: Available at all tiers (Bronze can also get 4x speed). When `isHighPressure` is true and superheated steam (`ic2superheatedsteam`) is supplied, work speed increases to 4x.
- **Tier Grading**: Most support Bronze(1) / Steel(2) tiers, with a few being Steel only.

Included machines: [Singularity Drilling Hub](Steam-Base-Machines_EN#1-singularity-drilling-hub), [Steam Fluid Drill](Steam-Base-Machines_EN#2-steam-fluid-drill), [Crust Steam Borer](Steam-Base-Machines_EN#3-crust-steam-borer), [Vein Steam Pyrolyzer](Steam-Base-Machines_EN#5-vein-steam-pyrolyzer), [Large Steam Furnace](Steam-Base-Machines_EN#6-large-steam-furnace), [Air Compressor](Steam-Base-Machines_EN#7-air-compressor), [Atmospheric Centrifuge](Steam-Base-Machines_EN#8-atmospheric-centrifuge).

### MTEEnhancedMultiBlockBase System (11 machines)

Enhanced multiblock machines, most of which do not directly consume steam (unless specifically noted), featuring more complex operating mechanisms. Core features:

- **No Steam Power Required**: Most machines run autonomously or use other energy mechanisms (such as geothermal, solar).
- **Complex Mechanisms**: Includes advanced features such as heat systems, catalyst grading, hub-node transmission, dynamic RecipeMap, etc.
- **Special Power Supply**: Siemens-Martin Furnace requires superheated steam, Ammonia Plant requires steam + refinery gas, Kinetic Processing Array requires superheated steam, Gear Steam Compressor consumes normal steam to produce superheated steam.

Included machines: [Steam Hub Array](Enhanced-Machines_EN#1-steam-hub-array), [Water Hub Array](Enhanced-Machines_EN#2-water-hub-array), [Large Coke Oven](Enhanced-Machines_EN#3-large-coke-oven), [Siemens-Martin Furnace](Enhanced-Machines_EN#4-siemens-martin-furnace), [Large Geothermal Steam Boiler](Enhanced-Machines_EN#5-large-geothermal-steam-boiler), [Mega Steam Turbine Array](Enhanced-Machines_EN#6-mega-steam-turbine-array), [Large Solar Overpressure Array](Enhanced-Machines_EN#7-large-solar-overpressure-array), [Kinetic Processing Array](Enhanced-Machines_EN#8-kinetic-processing-array), [Gear Steam Compressor](Enhanced-Machines_EN#9-gear-steam-compressor), [Ammonia Plant](Enhanced-Machines_EN#10-ammonia-plant), [Reinforced Brick Blast Furnace](Enhanced-Machines_EN#11-reinforced-brick-blast-furnace).

### MTESingularityMachineBase System (4 machines)

Singularity-mechanic multiblock machines that run on Steam Entangled Singularities. Core features:

- **Singularity Consumption/Production**: Consume singularity fuel or accumulate heat to produce singularities (Steam Entangled / Critical Steam Entangled).
- **Advanced Mechanisms**: Heat accumulation formulas, steam compression/decompression dual modes, cross-dimensional void mining, etc.
- **No 4x Speed**: This system does not enjoy the SteamMultiBlockBase superheated steam 4x speed acceleration.

Included machines: [Crust Matter Aggregator](Steam-Base-Machines_EN#4-crust-matter-aggregator) (see the Steam Base Machines page), [Steam Singularity Entangler](Enhanced-Machines_EN#12-steam-singularity-entangler), [Critical Entangled Singularity Stabilizer](Enhanced-Machines_EN#13-critical-entangled-singularity-stabilizer), [Dense State Steam Manipulator](Enhanced-Machines_EN#14-dense-state-steam-manipulator) (see the Enhanced Machines page).

### MTEGTSRMultiBlockBase System (1 regular machine + cluster)

GTSR's in-house multiblock base class (derived from GT5U's `MTEEnhancedMultiBlockBase`), hosting machines that need custom structure/logistics paradigms. Core features:

- **Custom structure paradigm**: Instead of directly following the other three base classes' power/recipe paths, structure definitions and runtime logic are customized per machine mechanism.
- **TCDS (23rd regular multiblock, introduced in v1.20.2)**: Thermochemical Dense Steam Generator — a multiblock steam powerhouse that devours any combustible fluid, accepting everything from GT5U's gas turbine / diesel / semi-fluid fuel tables, driving steam output through its heat system, with gas-oil synergy combustion and output tier switching. See [Dense Steam Generator](Dense-Steam-Generator_EN).
- **The 14 modular units of the Mineral Processing Cluster** also belong to this base class, but the cluster is a structure/logistics system not counted per-machine in the regular machine count (see below).

### Mineral Processing Cluster (14 modular MTEs, dedicated page)

Although the 14 modular multiblock machines of the Mineral Processing Cluster (in development, rolling out progressively) (1 controller + 7 work units + 5 amplifier units + 1 logistics unit) are implemented on the MTEGTSRMultiBlockBase base class, the cluster is a structure/logistics system rather than a single machine: a main segment plus extension segments form the frame, logistics units define processing chains, work units process along the chains, and amplifier units provide bonuses. The cluster is not counted per-machine in the regular machine count — **the regular multiblocks are 22 steam machines + TCDS (the 23rd, introduced in v1.20.2, see row #23 in the table); the cluster has its own dedicated page**. See [Mineral Processing Cluster](Mineral-Processing-Cluster_EN).

## 4. Glossary

| Term | Description |
|---|---|
| Tier System | The level grading of machines. Most machines support Bronze(1) / Steel(2) tiers, some support TungstenSteel(3) or Nickel(3), and a few are Steel only. Higher Tier means better parallel count, efficiency, and output, but also higher steam consumption. Some machines (such as turbine array, kinetic processing array) support 12 levels (Steel→UMV). |
| Steam Type | Steam types involved in GTSR: Normal Steam (`steam`), Superheated Steam (`ic2superheatedsteam`), Dense Steam (`dense_steam`), Dense Superheated Steam, Supercritical Steam (`sc_steam`), Dense Supercritical Steam. Different machines accept different types. |
| Parallel Count | The number of recipes a machine can process simultaneously in a single work cycle. Higher parallel count means more output per unit time. Some machines have parallel count that scales with Tier (such as Large Steam Furnace Bronze=24/Steel=48), while others are determined by formulas or catalysts. |
| Superheated Acceleration Mechanism | Core mechanism of the SteamMultiBlockBase system: When `isHighPressure` is true and superheated steam is supplied, work speed increases to 4x (work cycle ÷ 4). Not all machines enable this mechanism (for example, Singularity Drilling Hub explicitly disables it). |
| RecipeMap | The recipe mapping table that defines which recipes a machine can process. For some machines, the RecipeMap is only used for NEI display and does not actually query recipes (such as void mining machines). |
| lEUt | Logical EU/tick, representing the machine's energy consumption level. Negative values indicate power generation, positive values indicate power consumption. In steam machines, lEUt is mainly used to convert steam consumption. |

## 5. General Specifications

### Structure Construction

- **Casing-first Structure**: All multiblock machines use a casing-first verification mode, identifying the casing blocks first before validating the internal structure.
- **Reinforced Glass**: Uses GT5U `sBlockGlass1` meta 10 (reinforced glass) instead of vanilla glass to ensure multiblock structure recognition compatibility.
- **Controller Orientation**: The controller block must face a valid direction, and the structure is built based on the controller.

### Hatch Configuration

- Steam Input Hatch: `MTEHatchSteamInput` / `MTEHatchSteamInputMulti`
- Pressure Steam Input: `MTEHatchPressureSteamInput`
- Pressure Steam Cooling: `MTEHatchPressureSteamCooling`
- Input/Output Bus: `MTEHatchInputBus` / `MTEHatchOutputBus` (including Multi variants)
- Input/Output Hatch: `MTEHatchInput` / `MTEHatchOutput` (including Multi variants)
- Energy Hatch: `MTEHatchEnergy` (some Enhanced machines)
- Dynamo Hatch: `MTEHatchDynamo` / `MTEHatchDynamoMulti` (turbine array)

<img src="images/MTEAllHatches.png" width="320" alt="All Hatches">

### Superheated Steam Supply

Superheated steam must be input through the `ic2superheatedsteam` fluid. Common sources: IC2 steam boiler + heater, GTSR Siemens-Martin Furnace byproduct, GTSR Gear Steam Compressor output. Superheated steam cools down to normal steam and can be recycled.

> ℹ️ **Note:** Although the Singularity Drilling Hub requires superheated steam, it does **not** enjoy the 4x speed acceleration (explicitly disabled). This is a design trade-off: it must be superheated to operate, but the acceleration effect is turned off.

## 6. Detail Page Navigation

### SteamMultiBase System

See [Steam Base Machines (8 machines)](Steam-Base-Machines_EN), including:

- [Singularity Drilling Hub](Steam-Base-Machines_EN#1-singularity-drilling-hub)
- [Steam Fluid Drill](Steam-Base-Machines_EN#2-steam-fluid-drill)
- [Crust Steam Borer](Steam-Base-Machines_EN#3-crust-steam-borer)
- [Crust Matter Aggregator](Steam-Base-Machines_EN#4-crust-matter-aggregator)
- [Vein Steam Pyrolyzer](Steam-Base-Machines_EN#5-vein-steam-pyrolyzer)
- [Large Steam Furnace](Steam-Base-Machines_EN#6-large-steam-furnace)
- [Air Compressor](Steam-Base-Machines_EN#7-air-compressor)
- [Atmospheric Centrifuge](Steam-Base-Machines_EN#8-atmospheric-centrifuge)

### EnhancedMultiBlockBase System

See [Enhanced Machines (14 machines)](Enhanced-Machines_EN), including:

- [Steam Hub Array](Enhanced-Machines_EN#1-steam-hub-array)
- [Water Hub Array](Enhanced-Machines_EN#2-water-hub-array)
- [Large Coke Oven](Enhanced-Machines_EN#3-large-coke-oven)
- [Siemens-Martin Furnace](Enhanced-Machines_EN#4-siemens-martin-furnace)
- [Large Geothermal Steam Boiler](Enhanced-Machines_EN#5-large-geothermal-steam-boiler)
- [Mega Steam Turbine Array](Enhanced-Machines_EN#6-mega-steam-turbine-array)
- [Large Solar Overpressure Array](Enhanced-Machines_EN#7-large-solar-overpressure-array)
- [Kinetic Processing Array](Enhanced-Machines_EN#8-kinetic-processing-array)
- [Gear Steam Compressor](Enhanced-Machines_EN#9-gear-steam-compressor)
- [Ammonia Plant](Enhanced-Machines_EN#10-ammonia-plant)
- [Reinforced Brick Blast Furnace](Enhanced-Machines_EN#11-reinforced-brick-blast-furnace)
- [Steam Singularity Entangler](Enhanced-Machines_EN#12-steam-singularity-entangler)
- [Critical Entangled Singularity Stabilizer](Enhanced-Machines_EN#13-critical-entangled-singularity-stabilizer)
- [Dense State Steam Manipulator](Enhanced-Machines_EN#14-dense-state-steam-manipulator)

### GTSRMultiBlockBase System

See [Dense Steam Generator (TCDS, 1 machine)](Dense-Steam-Generator_EN), including:

- [Thermochemical Dense Steam Generator](Dense-Steam-Generator_EN) (23rd regular multiblock, introduced in v1.20.2)

Also: the 14 modular units of the [Mineral Processing Cluster](Mineral-Processing-Cluster_EN) (in development, rolling out progressively) belong to this base class and, as a structure/logistics system, have a dedicated page.

---

> Last verified: v1.20.8 | Date: 2026-09-07

