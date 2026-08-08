# Steam Base Machines (9 machines)

This page details the 9 multiblock machines of the **MTESteamMultiBlockBase** base class. These machines use steam as their primary energy source and support the 4x superheated steam speed acceleration mechanism (effective when `isHighPressure` is true and superheated steam is supplied).

Back to [Machines Overview](Machines-Overview_EN).

## Table of Contents

1. [Singularity Drilling Hub](#1-singularity-drilling-hub)
2. [Steam Fluid Drill](#2-steam-fluid-drill)
3. [Crust Steam Borer](#3-crust-steam-borer)
4. [Crust Matter Aggregator](#4-crust-matter-aggregator)
5. [Vein Steam Pyrolyzer](#5-vein-steam-pyrolyzer)
6. [Large Steam Furnace](#6-large-steam-furnace)
7. [Air Compressor](#7-air-compressor)
8. [Atmospheric Centrifuge](#8-atmospheric-centrifuge)
9. [Steam Singularity Compressor](#9-steam-singularity-compressor)

---

## 1. Singularity Drilling Hub (奇点钻井枢纽, SDH)

<img src="images/MTESingularityDrillingHub.png" width="400" alt="Singularity Drilling Hub">

| Parameter | Value |
|---|---|
| MetaTileEntityID | SINGULARITY_DRILLING_HUB (27) |
| Class Name | MTESingularityDrillingHub |
| Structure Size | 12×12×12 |
| Base Class | MTESteamMultiBlockBase |
| Tier | Steel only |
| Steam Type | Superheated Steam only (`ic2superheatedsteam`) |
| Superheated Acceleration | None (explicitly disabled, must be superheated but does not get 4x speed) |
| Base Steam Consumption | 8,000 L/s |
| Node Steam Consumption | Drilling node tier0=2000 / tier1=6000 / tier2=12000 / tier3=20000 L/s; Mining node tier0=2000 / tier1=5000 / tier2=12000 / tier3=20000 L/s |
| Steam Consumption Formula | 8,000 + Σ(each active working node's tier consumption) L/s |
| RecipeMap | None (checkProcessing returns NO_RECIPE) |
| Parallel Count | N/A |
| Controller Slot | HubSingularityChip (enables node binding) |
| Work Cycle | 20 ticks |
| isHighPressure | true |

### Working Mechanism

The Singularity Drilling Hub is the core hub that drives remote mining/drilling nodes. You must place a `HubSingularityChip` in the controller slot to enable the node binding function.

**Steam Consumption**: Handled in `onPostTick`. Base consumption is 8,000 L/s, plus each active working node's tier-based consumption. Must be supplied with superheated steam, but does **not enjoy 4x speed acceleration** (explicitly disabled).

**Output Routing**: Mining node output → Hub's OutputBus; Drilling node output → Hub's OutputHatch.

**Node Binding**: Establishes binding relationships with remote MiningNode / DrillingNode via the chip; the hub provides power to nodes and collects their output.

> ⚠️ **Warning:** Although superheated steam must be supplied, this machine does not enjoy the 4x speed acceleration. This is an explicitly disabled design trade-off in the source code.

---

## 2. Steam Fluid Drill (蒸汽流体钻井, SFD)

<img src="images/MTESteamFluidDrill.png" width="400" alt="Steam Fluid Drill">

| Parameter | Value |
|---|---|
| MetaTileEntityID | STEAM_FLUID_DRILL (19) |
| Class Name | MTESteamFluidDrill |
| Structure Size | 5×6×5 |
| Tier | Bronze(1) / Steel(2) |
| Steam Consumption | Water/Distilled Water mode 1,000 L/s; Brine/Lava mode 4,000 L/s |
| Superheated Acceleration | Supported, 4x speed |
| Output Mode | Water (200-2000/200-8000 L) / Distilled Water (×0.2) / Brine (×0.1) / Lava (×0.005, Nether ×0.05, Steel only) |
| Efficiency Growth | Bronze +33/tick / Steel +3/tick |
| RecipeMap | GTSRRecipeMaps.steamFluidDrillRecipes (for NEI display, does not query recipes) |
| Special | Screwdriver right-click switches mode (Steel only); Bronze locked to Water mode; switching resets efficiency |

### Working Mechanism

The Steam Fluid Drill is used to extract underground fluids (water, distilled water, brine, lava). Efficiency accumulates over working time — Bronze grows faster (+33/tick), Steel grows slower (+3/tick) but has a higher cap.

**Mode Switching**: Only Steel tier supports screwdriver right-click mode switching. Bronze is locked to Water mode. Switching modes resets efficiency accumulation.

**Output Coefficients**: Distilled Water mode yields 20% of Water rate, Brine mode yields 10%, Lava mode yields 0.5% in other dimensions and 5% in the Nether. Switching modes resets efficiency accumulation.

**Lava Mode**: Available only for Steel, with a very low output coefficient (×0.005 in other dimensions, ×0.05 in the Nether), requiring large amounts of steam (4,000 L/s).

**Superheated Acceleration**: When supplied with superheated steam, work efficiency increases to 4x.

---

## 3. Crust Steam Borer (地壳蒸汽掘进机, CSB)

<img src="images/MTECrustSteamBorer.png" width="400" alt="Crust Steam Borer">

| Parameter | Value |
|---|---|
| MetaTileEntityID | CRUST_STEAM_BORER (20) |
| Class Name | MTECrustSteamBorer |
| Structure Size | 9×11×9 |
| Tier | Bronze(1) / Steel(2) |
| Steam Consumption | lEUt=100, 2,000 L/s |
| Work Cycle | 500 ticks (25 seconds) |
| Valid Dimensions | Overworld(0), Nether(-1) |
| RecipeMap | None (void mining, DropMap random output) |
| Superheated Acceleration | Supported, 4x speed (125 ticks) |

### Working Mechanism

The Crust Steam Borer is a void mining machine that randomly produces minerals from the crust. No actual block mining is required — output is randomly generated via DropMap.

**Work Cycle**: Default 500 ticks (25 seconds) to complete one mining operation. When supplied with superheated steam, it shortens to 125 ticks (about 6.25 seconds).

**Valid Dimensions**: Only available in Overworld and Nether.

**Steam Consumption**: Fixed at 2,000 L/s, based on lEUt=100 conversion.

---

## 4. Crust Matter Aggregator (地壳物质聚合器, CMA)

<img src="images/MTEVoidCrustSteamBorer.png" width="400" alt="Crust Matter Aggregator">
(Picture pending update)

| Parameter | Value |
|---|---|
| MetaTileEntityID | CRUST_MATTER_AGGREGATOR (14802) |
| Class Name | MTECrustMatterAggregator |
| Registration Name | gtsr.crust.matter.aggregator |
| Structure Size | 26×26×8 (26 rows × 26 columns × 8 layers) |
| Base Class | MTESingularityMachineBase |
| Tier | Steel only |
| Steam Grades | Normal/Superheated/Supercritical, 24,000 L/s each; Dense variants 240 L/s (1/100) |
| Work Cycle | 20 seconds (5 seconds with dense steam) |
| Heat Gain | Dense steam ×2 |
| Heat Rate | 0.05%/0.1%/0.5% per second (by grade, cap 100%) |
| Heat Decay | 5% per 20 ticks when off |
| Output Formula | 10 × heat × steam coefficient (0.5/1/2) × singularity coefficient (none 0.5/entangled 2/critical 5), real-number accumulation |
| Singularity Mode | Auto-consume singularity fuel from input buses, 200 s per singularity, seamless refill, countdown continues while off |
| Dimension Selection | Defaults to current dimension; optional GTNEIOrePlugin dimension display item in controller slot |
| RecipeMap | None (heat-accumulation void mining) |
| Hatches | Input Hatch / Pressure Steam Hatch / Input Bus (optional); Output Bus (required) |
| Controller Overlay | OVERLAY_FRONT_ORE_DRILL |

### Working Mechanism

The Crust Matter Aggregator (renamed from "Singularity Crust Steam Borer" in v1.10.33; the old machine is kept as `MTEVoidCrustSteamBorerOLD`) is the ultimate upgrade of the Crust Steam Borer. It leaves the `MTESteamMultiBlockBase` steam base class and now extends **MTESingularityMachineBase**. It is a giant 8-layer × 26 × 26 void-mining machine (26 rows × 26 columns × 8 layers): A Solid Steel Casing (`casings2:0`, replaceable by hatches) / B Steel Gearbox (`casings2:3`) / C Steel Pipe (`casings2:13`) / D Steel Frame (`frames:305`) / E Reinforced Glass (`glass1:10`) / F Cobblestone position ×1 (runaway singularity node) / G Dirt positions ×54 (work particles) / H Grass positions ×36 (heat particles).

**Steam Grades and Heat**: Normal/Superheated/Supercritical steam are each consumed at 24,000 L/s. When dense variants are supplied, consumption drops to 240 L/s (1/100), heat gain ×2, and the cycle shortens from 20 seconds to 5 seconds. Heat rises at 0.05%/0.1%/0.5% per second by grade (cap 100%); it decays 5% per 20 ticks when the machine is off.

**Output Formula**: Output = 10 × heat × steam coefficient (Normal 0.5/Superheated 1/Supercritical 2) × singularity coefficient (none 0.5/entangled 2/critical 5), accumulated as real numbers (NBT-persisted).

**Singularity Mode** (mega steam turbine style): singularity fuel in input buses is consumed automatically — 200 seconds per singularity with seamless refill; the countdown continues while the machine is off; the runaway singularity is always rendered during this mode.

**Dimension Logic**: Defaults to the current dimension when no GT NEI Ore Plugin dimension display item is present.

**Hatch Rules**: Input Hatch / Pressure Steam Hatch / Input Bus are optional; Output Bus is required.

**Particles**: G positions (dirt) render work particles; H positions (grass) render heat particles.

---

## 5. Vein Steam Pyrolyzer (地脉蒸汽热解机, VSP)

<img src="images/MTEVeinSteamPyrolyzer.png" width="400" alt="Vein Steam Pyrolyzer">

| Parameter | Value |
|---|---|
| MetaTileEntityID | VEIN_STEAM_PYROLYZER (22) |
| Class Name | MTEVeinSteamPyrolyzer |
| Structure Size | 5×7×5 |
| Tier | Bronze(1) / Steel(2) |
| Steam Consumption | lEUt Bronze=50 / Steel=200 |
| Work Time | Bronze 7,200 ticks (360 seconds) / Steel 3,600 ticks (180 seconds) |
| Fluid Increment per Operation | Bronze 10,000 mB / Steel 25,000 mB |
| Chip Range Bonus | None 0 / T1: +1 (2×2=4 chunks) / T2: +3 (4×4=16 chunks) / T3: +7 (8×8=64 chunks) |
| RecipeMap | None (operates on UndergroundOil system) |
| Superheated Acceleration | Supported, 4x speed (isHighPressure = mSetTier >= 2) |

### Working Mechanism

The Vein Steam Pyrolyzer uses steam as energy to reverse-inject into the ground, **increasing underground fluid reserves**, solving the issue of long-term archive fluid depletion. It directly operates on GTNH's UndergroundOil system.

**Working Mechanism**: Consumes steam to inject energy into underground oil veins, increasing underground fluid reserves with each operation. Bronze adds 10,000 mB per operation, Steel adds 25,000 mB per operation.

**Chip Bonus**: Placing a chip in the controller slot expands the effective range (in chunks). T1 covers 2×2=4 chunks, T2 covers 4×4=16 chunks, T3 covers 8×8=64 chunks.

**Superheated Acceleration**: Only Steel tier (mSetTier >= 2) enables isHighPressure; 4x speed when supplied with superheated steam.

> **Tip:** This is the key machine for solving the underground fluid depletion issue in long-term GTNH archives. Recommended to deploy early.

---

## 6. Large Steam Furnace (大型蒸汽熔炉, LSF)

<img src="images/MTELargeSteamFurnace.png" width="400" alt="Large Steam Furnace">

| Parameter | Value |
|---|---|
| MetaTileEntityID | LARGE_STEAM_FURNACE (23) |
| Class Name | MTELargeSteamFurnace |
| Structure Size | 3×5×5 (note beginStructureBlock(3,3,5)) |
| Tier | Bronze(1) / Steel(2) |
| Parallel Count | Bronze=24 / Steel=48 |
| EU Discount | Bronze=0.6 (40% reduction) / Steel=0.4 (60% reduction) |
| Time Modifier | Bronze=1/2.5=0.4 (2.5x speed) / Steel=1/5=0.2 (5x speed) |
| RecipeMap | RecipeMaps.furnaceRecipes |
| Superheated Acceleration | Supported, 4x speed (isHighPressure = mSetTier >= 2) |

### Working Mechanism

The Large Steam Furnace is a multiblock enhanced version of the vanilla furnace, processing `furnaceRecipes`. It features high parallel count and significant energy reduction and time acceleration.

**Parallel Processing**: Bronze can process 24 furnace recipes simultaneously, Steel increases to 48, dramatically improving smelting efficiency.

**Energy and Time**: Bronze enjoys 40% EU reduction, 2.5x speed; Steel enjoys 60% EU reduction, 5x speed. Combined with superheated 4x speed, efficiency is extremely high.

**Superheated Acceleration**: Only enabled for Steel tier; 4x speed when supplied with superheated steam.

---

## 7. Air Compressor (空气压缩机, AC)

<img src="images/MTEAirCompressor.png" width="400" alt="Air Compressor">

| Parameter | Value |
|---|---|
| MetaTileEntityID | AIR_COMPRESSOR (24) |
| Class Name | MTEAirCompressor |
| Structure Size | 5×4×3 |
| Tier | Bronze(1) / Steel(2) |
| lEUt | Bronze=-20 / Steel=-60 |
| Steam Consumption | Bronze=400 L/s / Steel=1,200 L/s |
| Parallel Count | Bronze=1 / Steel=4 |
| Air Output | 800×parallel L/cycle (20 tick) |
| Output Type | Overworld produces Air, Nether (dim=-1) produces NetherAir |
| RecipeMap | GTSRRecipeMaps.airCompressorRecipes (does not query recipes, outputs directly) |
| Superheated Acceleration | Supported, 4x speed |

### Working Mechanism

The Air Compressor consumes steam to compress and produce air fluid. It automatically produces different gases based on the dimension: Air in the Overworld, NetherAir in the Nether.

**Output Formula**: Each cycle (20 ticks) produces 800×parallel L. Bronze parallel=1 (800 L/cycle), Steel parallel=4 (3,200 L/cycle).

**Negative lEUt**: Indicates that the machine logically generates power (lEUt=-20/-60), but actually consumes steam rather than producing EU.

**RecipeMap**: Used only for NEI display; the machine does not query recipes and outputs directly by formula.

---

## 8. Atmospheric Centrifuge (空气离心机, ATC)

<img src="images/MTEAtmosphericCentrifuge.png" width="400" alt="Atmospheric Centrifuge">

| Parameter | Value |
|---|---|
| MetaTileEntityID | ATMOSPHERIC_CENTRIFUGE (25) |
| Class Name | MTEAtmosphericCentrifuge |
| Structure Size | 7×4×7 |
| Tier | Bronze(1) / Steel(2) |
| Parallel Count | Bronze=4 / Steel=16 |
| Steam Consumption | 500 L/s (normal recipes) / 5,000 L/s (rare gas recipes) |
| RecipeMap | GTSRRecipeMaps.atmosphericCentrifugeRecipes (maxIO 9 fluid outputs) |
| Chip | RareGasSeparationChip (only effective for Steel tier) |
| Superheated Acceleration | Supported, 4x speed (isHighPressure = mSetTier >= 2) |

### Working Mechanism

The Atmospheric Centrifuge separates air into various gas components and is the key machine for obtaining rare gases. It can output up to 9 fluids simultaneously.

**Chip Mechanism** (RareGasSeparationChip, Steel only):

- **No Chip**: Only runs normal recipes (≤3 fluid outputs), steam consumption 500 L/s.
- **With Chip**: Only runs rare gas recipes (>3 fluid outputs), steam consumption 5,000 L/s.
- Installing a chip on Bronze tier has no effect; it always runs normal recipes.

**Superheated Acceleration**: Only enabled for Steel tier; 4x speed when supplied with superheated steam.

**Mega Air Input Hatch**: Can use the Mega Air Input Hatch to input large amounts of air and nether air (100M L capacity, accepts air/nether air only).

> ℹ️ **Note:** Installing a chip on Bronze tier has no effect; it always runs normal recipes. Steel tier is required to enable rare gas separation.

---

## 9. Steam Singularity Compressor (蒸汽奇点压缩机, SSC)

<img src="images/MTESteamSingularityCompressor.png" width="400" alt="Steam Singularity Compressor">

| Parameter | Value |
|---|---|
| MetaTileEntityID | STEAM_SINGULARITY_COMPRESSOR (5) |
| Class Name | MTESteamSingularityCompressor |
| Structure Size | 11×11×11 |
| Tier | 1/2 (Tier 2: Advanced Rhodium Plated Palladium blocks) |
| Power | None (no lEUt) |
| Work Cycle | One full cycle per recipe check (20-tick progress on success, immediately rechecked, continuous loop) |
| Tier 1 Blocks | Solid Steel Casing x175, Steel Pipe x16, Steel Gearbox x73, Reinforced Glass x252, Steel Frame x144 |
| Tier 2 Blocks | Advanced Rhodium Plated Palladium Casing x264, LuV+ Glass x252, Rhodium Plated Palladium Frame x144 |
| Tier 1 Heat Formula | y=0.005x/(x+200000), cap 0.5%/s |
| Tier 2 Heat Formula | y=0.002x/(x+1000), cap 0.2%/s |
| Steam Coefficients | Steam/DenseSteam 0.5, Superheated/DenseSuperheated 1, Supercritical/DenseSupercritical 2 |
| Heat Decay | 1%/s whenever the machine is off (incl. soft-hammer shutdown) or starved |
| Singularity Output Threshold | 100% (1.0) |
| Output | Steam Entangled Singularity (Tier 1) / Critical Steam Entangled Singularity (Tier 2) |
| Three Modes | Tier 2, screwdriver toggle (switchable while running), entering Compression/Decompression auto-clears heat; 1 singularity fuels 600s |
| Hatches | Input Hatch / Steam Input Hatch / Pressure Steam Hatch / Mega Overpressure Steam Input Hatch (ME OK); Output Bus / Steam Output Bus (ME OK); Output Hatch (ME OK) |

### Working Mechanism

The Steam Singularity Compressor devours the **highest-grade** steam in the input hatches (Tier 1: Steam/Superheated/Supercritical; Tier 2: also all dense variants) without any EU cost, raising heat via logarithmic equations. At 100% (1.0) heat it resets and produces 1 singularity (Steam Entangled Singularity on Tier 1, Critical Steam Entangled Singularity on Tier 2).

**Heat Accumulation**: Each cycle drains the full amount of the highest-grade steam present; heat gain = steam coefficient x y(x), where Tier 1 y=0.005x/(x+200000) (cap 0.5%/s) and Tier 2 y=0.002x/(x+1000) (cap 0.2%/s). When multiple steam types coexist, only the highest grade is recognized.

**Heat Decay**: Heat drops 1%/s whenever the machine is off (structure broken or soft-hammer/redstone shutdown) or no steam is present. Continuous steam supply is required.

**Three-Mode System (Tier 2)**: Use a screwdriver to cycle between three modes - Singularity Entanglement (devours steam to raise heat, produces a singularity at 100%) / Steam Compression (steam/superheated/supercritical compressed into the matching dense fluid at a 1000:1 ratio, output hatch) / Steam Decompression (dense steam/dense superheated/dense supercritical expanded into the matching normal steam at a 1:1000 ratio). Switching only requires Tier 2 and works while the machine is running; entering Compression/Decompression auto-clears heat, and switching any mode resets the Singularity Duration, with the GUI showing Singularity Duration instead of heat in Compression/Decompression modes. Each Steam Entangled Singularity in an input bus / ME bus / crafting input hatch fuels 600s - **the duration keeps burning even when the machine is off**, with seamless auto-refill when the countdown expires; when no singularity is present the GUI prompts "Insert a Steam Entangled Singularity". Both Compression and Decompression use floating-point accumulation (same mechanism as steam cooling): same-type steam accumulates, a different type resets it.

**ME Compatibility (v1.10.4)**: The steam input hatch slot accepts ME Input Hatches (MTEHatchInputME, configure the fluid in its slots), ME Output Hatches are supported for fluid output (into the ME network cache), and the singularity fuel works with ME Input Buses and Crafting Input Hatches.

**Hatch Compatibility**: Input side accepts Input Hatch / Steam Input Hatch / Pressure Steam Hatch / Mega Overpressure Steam Input Hatch (ME hatches OK); output side accepts Output Bus / Steam Output Bus / Output Hatch (ME hatches OK). The Pressure Steam Hatch only accepts steam and superheated steam.

> ⚠️ **Warning:** The singularity products (normal/critical) explode by themselves when dropped - do not drop them!

---

[Back to Machines Overview](Machines-Overview_EN)

