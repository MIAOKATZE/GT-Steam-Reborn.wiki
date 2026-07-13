# Steam Base Machines (9 machines)

This page details the 9 multiblock machines of the **MTESteamMultiBlockBase** base class. These machines use steam as their primary energy source and support the 4x superheated steam speed acceleration mechanism (effective when `isHighPressure` is true and superheated steam is supplied).

Back to [Machines Overview](Machines-Overview_EN).

## Table of Contents

1. [Singularity Drilling Hub](#1-singularity-drilling-hub)
2. [Steam Fluid Drill](#2-steam-fluid-drill)
3. [Crust Steam Borer](#3-crust-steam-borer)
4. [Singularity Crust Steam Borer](#4-singularity-crust-steam-borer)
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

## 4. Singularity Crust Steam Borer (奇点地壳蒸汽掘进机, SCB)

<img src="images/MTEVoidCrustSteamBorer.png" width="400" alt="Singularity Crust Steam Borer">

| Parameter | Value |
|---|---|
| MetaTileEntityID | SINGULARITY_CRUST_STEAM_BORER (21) |
| Class Name | MTEVoidCrustSteamBorer |
| Structure Size | 9×12×9 |
| Tier | Steel only |
| Steam Consumption | lEUt=400, 8,000 L/s |
| Work Cycle | 100 ticks (5 seconds) |
| Dimension Selection | Place GTNEIOrePlugin dimension display item in controller slot (mInventory[1]) |
| Supported Dimension Abbreviations | Ow(0), Ne(-1), ED/EA(1), TF(7) |
| RecipeMap | None (void mining) |
| Superheated Acceleration | Supported, 4x speed (isHighPressure=true) |

### Working Mechanism

The Singularity Crust Steam Borer is an upgraded version of the Crust Steam Borer, supporting multi-dimensional void mining. Place the corresponding GTNEIOrePlugin display item in the controller slot to select the mining dimension.

**Dimension Selection**: Supports Ow (Overworld 0), Ne (Nether -1), ED/EA (End 1), TF (Twilight Forest 7). Different dimensions yield different mineral distributions.

**Work Cycle**: 100 ticks (5 seconds), much faster than the regular version. Supplying superheated steam can further accelerate to 4x speed.

**Steam Consumption**: 8,000 L/s, higher consumption but significantly improved efficiency.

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
| Tier | Steel only |
| lEUt | -4,000 |
| Steam Consumption | 80,000 L/s |
| Work Cycle | 20 ticks |
| Heat Increment per Recipe | +0.02% (0.0002) |
| Singularity Output Threshold | 100% (1.0) |
| Shutdown Decay Rate | 0.1%/tick (0.001), decays immediately on shutdown (no 1200 tick threshold) |
| Output | SteamEntangledSingularity |
| RecipeMap | GTSRRecipeMaps.steamSingularityCompressorRecipes (NEI display, does not query recipes) |
| isHighPressure | true |
| Superheated Acceleration | Supported, 4x speed (output time ÷ 4 ≈ 21 minutes) |
| Hatch | 1 Steam Input Hatch + 1 Output Bus; Cooling Hatch optional |

### Working Mechanism

The Steam Singularity Compressor continuously runs to accumulate heat; when heat reaches 100%, it produces a **SteamEntangledSingularity**. Steam consumption is extremely high (80,000 L/s), making it one of GTSR's ultimate machines.

**Heat Accumulation**: Each completed recipe adds 0.02% heat. After reaching 100% (1.0), it outputs a singularity and resets heat.

**Shutdown Decay**: Once operation stops (insufficient steam), heat immediately decays at 0.1%/tick, with no 1200 tick grace period. Continuous steam supply is required — no interruptions.

**Output Cycle**: Requires about 5000 recipes (about 83 minutes of uninterrupted operation). With superheated steam supply, 4x speed shortens output time to about 21 minutes.

**Cooling Hatch**: Optional configuration, used to reduce heat or change behavior (see source code for details).

> ⚠️ **Warning:** Heat decays immediately after shutdown, with no grace period. Continuous steam supply must be ensured; otherwise, previously accumulated heat will be lost quickly.

---

[Back to Machines Overview](Machines-Overview_EN)

