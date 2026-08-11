# Steam Base Machines (8 active + 1 deprecated)

This page details the **8 active multiblock machines** of the steam base machine family (7 steam processing machines + the Singularity Drilling Hub, SDH), plus **1 deprecated machine** (Steam Singularity Compressor, SSC - its functionality was split; see Section 9). Most machines are based on **MTESteamMultiBlockBase**; the Crust Matter Aggregator (CMA) has left that base class and now extends **MTESingularityMachineBase**. These machines use steam as their primary energy source and support the 4x superheated steam speed acceleration mechanism (effective when `isHighPressure` is true and superheated steam is supplied).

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
9. [Steam Singularity Compressor (deprecated)](#9-steam-singularity-compressor)

---

## 1. Singularity Drilling Hub (奇点钻井枢纽, SDH)

<img src="images/MTESingularityDrillingHub.png" width="300" alt="Singularity Drilling Hub">

| Parameter | Value |
|---|---|
| MetaTileEntityID | SINGULARITY_DRILLING_HUB (14752) |
| Class Name | MTESingularityDrillingHub |
| Structure Size | 12×12×12 |
| Base Class | MTESteamMultiBlockBase |
| Tier | Steel only |
| Steam Type | Superheated Steam only (`ic2superheatedsteam`) |
| Superheated Acceleration | None (explicitly disabled, must be superheated but does not get 4x speed) |
| Base Steam Consumption | 8,000 L/s |
| Node Steam Consumption | Drilling node tier0=2000 / tier1=6000 / tier2=12000 / tier3=20000 L/s; Mining node tier0=5000 / tier1=10000 / tier2=20000 / tier3=80000 / tier4=240000 L/s |
| Steam Consumption Formula | 8,000 + Σ(each active working node's tier consumption) L/s |
| RecipeMap | None (checkProcessing returns NO_RECIPE) |
| Parallel Count | N/A |
| Controller Slot | Nothing required (the legacy HubSingularityChip check is dead code; binding is done by right-clicking node items / the Hub Terminal) |
| Work Cycle | 20 ticks |
| isHighPressure | true |

### Working Mechanism

The Singularity Drilling Hub is the core hub that drives remote mining/drilling nodes via remote worker nodes (MTERemoteWorkerNode) for cross-dimensional mining and drilling.

**Steam Consumption**: Handled in `onPostTick`. Base consumption is 8,000 L/s, plus each active working node's tier-based consumption. Must be supplied with superheated steam, but does **not enjoy 4x speed acceleration** (explicitly disabled).

**Output Routing**: Mining node output → Hub's OutputBus; Drilling node output → Hub's OutputHatch.

**Node Binding**: Right-click the hub with a remote node item (SingularityMinerNode / SingularityDrillingNode) to bind it - each binding consumes 1 Steam Entangled Singularity; right-clicking the same hub again unbinds. Right-click with the **Hub Terminal** (机器终端) to open the node status UI for remote start/stop, upgrade, rename, recycle, and teleporting to nodes (each teleport consumes 1 Steam Entangled Singularity). The legacy "put a HubSingularityChip in the controller slot to enable binding" check is dead code and no longer required.

> ⚠️ **Warning:** Although superheated steam must be supplied, this machine does not enjoy the 4x speed acceleration. This is an explicitly disabled design trade-off in the source code.

---

## 2. Steam Fluid Drill (蒸汽流体钻井, SFD)

<img src="images/MTESteamFluidDrill-T1.png" width="220" alt="Steam Fluid Drill T1"><img src="images/MTESteamFluidDrill-T2.png" width="220" alt="Steam Fluid Drill T2"><br>

| Parameter | Value |
|---|---|
| MetaTileEntityID | STEAM_FLUID_DRILL (14800) |
| Class Name | MTESteamFluidDrill |
| Structure Size | 5×6×5 |
| Tier | Bronze(1) / Steel(2) |
| Steam Consumption | Water/Distilled Water mode 1,000 L/s; Brine/Lava mode 4,000 L/s |
| Superheated Acceleration | Supported, 4x speed (isHighPressure = mSetTier >= 2) |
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

<img src="images/MTECrustSteamBorer.png" width="280" alt="Crust Steam Borer">

| Parameter | Value |
|---|---|
| MetaTileEntityID | CRUST_STEAM_BORER (14801) |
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

**Valid Dimensions**: Only available in Overworld and Nether (`isValidDimension` accepts dim 0 / -1).

**Drop Table**: The output table is the VoidMinerUtility DropMap of the current dimension (main + extra table merged and cached); each mining operation draws 1 ore block by weight.

**Steam Consumption**: Fixed at 2,000 L/s, based on lEUt=100 conversion.

---

## 4. Crust Matter Aggregator (地壳物质聚合器, CMA)

<img src="images/MTECrustMatterAggregator.png" width="340" alt="Crust Matter Aggregator">

| Parameter | Value |
|---|---|
| MetaTileEntityID | CRUST_MATTER_AGGREGATOR (14802) |
| Class Name | MTECrustMatterAggregator |
| Registration Name | gtsr.crust.matter.aggregator |
| Structure Size | 26×26×8 (26 rows × 26 columns × 8 layers) |
| Base Class | MTESingularityMachineBase |
| Tier | Single tier (steel structure, no tier concept) |
| Steam Grades | Steam/Superheated/Supercritical; Normal 24,000 L/s (1,200 L/tick), Dense variants 240 L/s (1/100) |
| Work Cycle | 20 seconds (5 seconds with dense steam) |
| Output Formula | 10 × grade coefficient (0.5/1/2) × singularity coefficient (none 0.5/entangled 2/critical 5), real-number accumulation (no heat since v1.10.50, output always full) |
| Ore Mode | Raw ore ×1 (no fortune) / Crude ore / Crushed ore; steam bonus +0% / +100% / +200% |
| Fortune | 7 tiers III~XV (default III); +50% steam per tier (III +0% → XV +300%); IX/XI require steam entangled singularity mode, XIII/XV require critical; over-limit tiers are clamped instantly (no singularity→VII, entangled→XI, critical→XV) |
| Steam Consumption Formula | Base 24,000 L/s × (1+ore mode+fortune bonus) × (1+0.2×extra dimension slots) × (1+filter cost increase/100); directional mode ×(3.0+0.2×extra slots) × directional factor |
| Filter Cost Increase | Filtered ore cross-dimension weight sum + 5×k×(k-1)/2 (k = filtered ore count) |
| Directional Factor | 1 + 2500% ÷ sum of the 3 lowest directional weights (stops when no directional target) |
| Dimension Bonus (directional) | Fixed +200% + 20% per extra dimension slot (since v1.10.55 all 25 slots count, no dimension restriction) |
| UU Matter | Consumed only in directional mode: 1 L/s × (1+ore mode+fortune) × directional factor (UU does NOT get the dimension bonus; `ic2uumatter` preferred, `uumatter` fallback; stops at 0 stored) |
| Singularity Mode | Auto-consumes singularity fuel from input buses (critical preferred), 200 s per singularity, seamless refill; consumed only while running, countdown continues while off |
| Dimension Selection | 25 slots (slot 1 = controller slot + 24 plugin slots), only GTNEIOrePlugin dimension display items; falls back to current dimension with no slot; pool = union of per-dimension DropMaps |
| Config Persistence | Ore mode/fortune/dimension slots/filter table/directional table NBT-persisted (filter and directional tables independent); "Clear Config" button in the terminal clears the current mode's table |
| Hatches | Input Hatch / Pressure Steam Hatch / Input Bus (singularity fuel, optional); Output Bus (required); ME input hatch compatible |
| Controller Overlay | OVERLAY_FRONT_ORE_DRILL |
| Terminal | Right-click with the Hub Terminal to open the config UI (ore browser/filter/directional/fortune) |

<img src="images/MTECrustMatterAggregatorUI.png" width="320" alt="Crust Matter Aggregator Terminal Config UI">

### Working Mechanism

The Crust Matter Aggregator (renamed from "Singularity Crust Steam Borer" in v1.10.33; the old machine is kept as `MTEVoidCrustSteamBorerOLD`, registered at `SINGULARITY_CRUST_STEAM_BORER.OLD_ID`) is the ultimate upgrade of the Crust Steam Borer. It leaves the `MTESteamMultiBlockBase` steam base class and now extends **MTESingularityMachineBase**. It is a giant 8-layer × 26 × 26 void-mining machine: A Solid Steel Casing (`casings2:0`, replaceable by hatches) / B Steel Gearbox (`casings2:3`) / C Steel Pipe (`casings2:13`) / D Steel Frame (`frames:305`) / E Reinforced Glass / F Cobblestone position ×1 (runaway singularity node, CheckOnly - not placed when building) / G Dirt positions ×54 (work particles) / H Grass positions ×36 (particle positions, air for structure purposes).

**Steam Grades and Cycle**: Normal/Superheated/Supercritical steam are each consumed at 24,000 L/s. When dense variants are supplied, consumption drops to 240 L/s (1/100) and the cycle shortens from 20 seconds to 5 seconds. **The heat mechanic was removed in v1.10.50** - output is always full, with no heat accumulation/decay.

**Output Formula**: Output = 10 × grade coefficient (Steam 0.5/Superheated 1/Supercritical 2) × singularity coefficient (none 0.5/entangled 2/critical 5), accumulated as real numbers (NBT-persisted); the integer part draws ore blocks from the weighted pool.

**Ore Modes and Fortune** (terminal config): Raw ore mode outputs the ore block ×1 (no fortune); crude ore mode uses GT ore mining drops (base 1 normal / 2 rich + vanilla fortune formula extra `max(0, nextInt(level+2)-1)`; non-GT ores use `block.getDrops(fortune)` directly); crushed ore mode = crude ore count × macerator recipe primary output count × 1.5 (queried at runtime, e.g. normal ores ×2→×3, redstone ×10→×15; fallback ×2 without a recipe; already-processed forms are skipped). Steam bonuses: raw +0% / crude +100% / crushed +200%. Fortune has 7 tiers (III~XV, default III) at +50% steam per tier (III +0% → XV +300%); IX/XI require the steam entangled singularity mode, XIII/XV require critical; over-limit tiers are clamped server-side every tick (since v1.10.57, onPostTick downgrade).

**Filter Mode** ("freed weight" semantics): filtered ores are **removed from the draw distribution and renormalized** (not "destroyed after appearing"); cost increase% = filtered ore cross-dimension weight sum + 5×k×(k-1)/2 (k = filtered ore count). Steam multiplier = (1+ore mode+fortune bonus) × (1+0.2×extra dimension slots) × (1+cost increase/100).

**Directional Mode** (toggle via screwdriver or the terminal button): since v1.10.55 there is **no dimension restriction** - all 25 dimension slots participate in the pool; only aimed ores are produced (stops with `no_direction` when the aimed weight sum ≤ 0); dimension bonus = fixed +200% + 20% per extra slot; steam multiplier = (1+ore mode+fortune) × (3.0+0.2×extra slots) × directional factor (directional factor = 1 + 2500% ÷ sum of the 3 lowest directional weights); simultaneously drains UU matter every tick (rate = 1 L/s × UU multiplier, (1+ore mode+fortune) × directional factor, **UU does NOT get the dimension bonus**; `ic2uumatter` preferred, `uumatter` fallback; stops with `no_uumatter` at 0 stored). In directional mode the runaway singularity node turns **purple** (black normally). Entering/leaving directional mode forces the machine to stop and clears the singularity mode.

**Singularity Mode** (mega steam turbine style): singularity fuel in input buses (incl. ME input buses/crafting input hatches) is consumed automatically - critical first; 200 seconds per singularity with seamless refill, **consumed only while running** (the countdown keeps going while off without consuming, v1.10.51); the runaway singularity is always rendered during this mode (parameters by mode: base (6,0,1) / entangled (8,0,2) / critical (12,0,4), onlypull, fx radius 10/15/20).

**Dimensions and Pool**: the 25 dimension slots (slot 1 = controller slot + 24 plugin slots) accept only GT NEI Ore Plugin dimension display items (stack limit 1); with no slot it falls back to the current dimension; the pool is the union of per-dimension DropMaps (extra merged), rebuilt on slot changes (the terminal "Refresh" button forces an immediate rebuild).

**Config Persistence and ME Compatibility**: ore mode/fortune/dimension slots/filter table/directional table are all NBT-persisted (filter and directional tables independent since v1.10.55; legacy save dual-format read); the "Clear Config" button clears only the current mode's table. Input hatches support ME input hatches (since v1.10.55 probing uses `getTankInfo`, fixing the beta-1 ME hatch steam-draining root cause).

**Hatch Rules**: Input Hatch / Pressure Steam Hatch / Item Input Bus are optional; Output Bus is required.

**Particles**: G positions (dirt) render 1 work particle/tick; H positions (grass) render 2 particles/tick (full concentration - no changes since the heat mechanic was removed).

---

## 5. Vein Steam Pyrolyzer (地脉蒸汽热解机, VSP)

<img src="images/MTEVeinSteamPyrolyzer-T1.png" width="220" alt="Vein Steam Pyrolyzer T1"><img src="images/MTEVeinSteamPyrolyzer-T2.png" width="220" alt="Vein Steam Pyrolyzer T2"><br>

| Parameter | Value |
|---|---|
| MetaTileEntityID | VEIN_STEAM_PYROLYZER (14803) |
| Class Name | MTEVeinSteamPyrolyzer |
| Structure Size | 7×7×7 |
| Tier | Bronze(1) / Steel(2) |
| Steam Consumption | lEUt Bronze=50 / Steel=200 (1,000 / 4,000 L/s) |
| Work Time | Bronze 7,200 ticks (360 seconds) / Steel 3,600 ticks (180 seconds) |
| Fluid Increment per Operation | Bronze 10,000 mB / Steel 25,000 mB |
| Chip Range Bonus | None 0 (base 1×1=1 chunk) / T1: +1 (2×2=4 chunks) / T2: +3 (4×4=16 chunks) / T3: +7 (8×8=64 chunks) |
| RecipeMap | None (operates on UndergroundOil system) |
| Superheated Acceleration | Supported, 4x speed (isHighPressure = mSetTier >= 2) |

### Working Mechanism

The Vein Steam Pyrolyzer uses steam as energy to reverse-inject into the ground, **increasing underground fluid reserves**, solving the issue of long-term archive fluid depletion. It directly operates on GTNH's UndergroundOil system.

**Working Mechanism**: Consumes steam to inject energy into underground oil veins, increasing underground fluid reserves with each operation (locks onto the fluid type detected at the controller chunk). Bronze adds 10,000 mB per operation, Steel adds 25,000 mB per operation.

**Chip Bonus**: Placing a chip in the controller slot expands the effective range (in chunks). T1 covers 2×2=4 chunks, T2 covers 4×4=16 chunks, T3 covers 8×8=64 chunks.

**Superheated Acceleration**: Only Steel tier (mSetTier >= 2) enables isHighPressure; 4x speed when supplied with superheated steam.

> **Tip:** This is the key machine for solving the underground fluid depletion issue in long-term GTNH archives. Recommended to deploy early.

---

## 6. Large Steam Furnace (大型蒸汽熔炉, LSF)

<img src="images/MTELargeSteamFurnace-T1.png" width="220" alt="Large Steam Furnace T1"><img src="images/MTELargeSteamFurnace-T2.png" width="220" alt="Large Steam Furnace T2"><br>

| Parameter | Value |
|---|---|
| MetaTileEntityID | LARGE_STEAM_FURNACE (14804) |
| Class Name | MTELargeSteamFurnace |
| Structure Size | 5×5×5 |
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

<img src="images/MTEAirCompressor-T1.png" width="220" alt="Air Compressor T1"><img src="images/MTEAirCompressor-T2.png" width="220" alt="Air Compressor T2"><br>

| Parameter | Value |
|---|---|
| MetaTileEntityID | AIR_COMPRESSOR (14805) |
| Class Name | MTEAirCompressor |
| Structure Size | 5×4×3 |
| Tier | Bronze(1) / Steel(2) |
| lEUt | Bronze=-20 / Steel=-60 |
| Steam Consumption | Bronze=400 L/s / Steel=1,200 L/s |
| Parallel Count | Bronze=1 / Steel=4 |
| Air Output | 800×parallel L/cycle (20 tick) |
| Output Type | Overworld produces Air, Nether (dim=-1) produces NetherAir |
| RecipeMap | GTSRRecipeMaps.airCompressorRecipes (does not query recipes, outputs directly) |
| Superheated Acceleration | Supported, 4x speed (isHighPressure = mSetTier >= 2) |

### Working Mechanism

The Air Compressor consumes steam to compress and produce air fluid. It automatically produces different gases based on the dimension: Air in the Overworld, NetherAir in the Nether.

**Output Formula**: Each cycle (20 ticks) produces 800×parallel L. Bronze parallel=1 (800 L/cycle), Steel parallel=4 (3,200 L/cycle).

**Negative lEUt**: Indicates that the machine logically generates power (lEUt=-20/-60), but actually consumes steam rather than producing EU.

**RecipeMap**: Used only for NEI display; the machine does not query recipes and outputs directly by formula.

---

## 8. Atmospheric Centrifuge (空气离心机, ATC)

<img src="images/MTEAtmosphericCentrifuge-T1.png" width="220" alt="Atmospheric Centrifuge T1"><img src="images/MTEAtmosphericCentrifuge-T2.png" width="220" alt="Atmospheric Centrifuge T2"><br>

| Parameter | Value |
|---|---|
| MetaTileEntityID | ATMOSPHERIC_CENTRIFUGE (14806) |
| Class Name | MTEAtmosphericCentrifuge |
| Structure Size | 7×4×7 |
| Tier | Bronze(1) / Steel(2) |
| Parallel Count | Bronze=4 / Steel=16 |
| Steam Consumption | 2,000 L/s (normal recipes, 4 parallel × 500) / 80,000 L/s (rare gas recipes, 16 parallel × 5,000) |
| RecipeMap | GTSRRecipeMaps.atmosphericCentrifugeRecipes (maxIO 9 fluid outputs) |
| Chip | RareGasSeparationChip (only effective for Steel tier) |
| Superheated Acceleration | Supported, 4x speed (isHighPressure = mSetTier >= 2) |

### Working Mechanism

The Atmospheric Centrifuge separates air into various gas components and is the key machine for obtaining rare gases. It can output up to 9 fluids simultaneously.

**Chip Mechanism** (RareGasSeparationChip, Steel only):

- **No Chip**: Only runs normal recipes (≤3 fluid outputs), 500 L/s per parallel (2,000 L/s total at 4 parallel).
- **With Chip**: Only runs rare gas recipes (>3 fluid outputs), 5,000 L/s per parallel (80,000 L/s total at 16 parallel).
- Installing a chip on Bronze tier has no effect; it always runs normal recipes.

**Superheated Acceleration**: Only enabled for Steel tier; 4x speed when supplied with superheated steam.

**Mega Air Input Hatch**: Can use the Mega Air Input Hatch to input large amounts of air and nether air (100M L capacity, accepts air/nether air only).

> ℹ️ **Note:** Installing a chip on Bronze tier has no effect; it always runs normal recipes. Steel tier is required to enable rare gas separation.

---

## 9. Steam Singularity Compressor (蒸汽奇点压缩机, SSC)

> 🚫 **Deprecated machine (since v1.10.28).** The Steam Singularity Compressor has been renamed and split into three new machines. Use the new machines; do not build this one anymore.

| Parameter | Value |
|---|---|
| Status | Deprecated (marked since v1.10.28, to be removed in the next major version) |
| Registration ID | `STEAM_SINGULARITY_ENTANGLER.OLD_ID` (old meta 5, absolute 14625 + `Config.metaIdOffset`) |
| Class Name | MTESteamSingularityCompressorOLD |
| Structure Size | 11×11×11 (Tier 1 structure: Solid Steel Casing x175, Steel Pipe x16, Steel Gearbox x73, Reinforced Glass x252, Steel Frame x144) |
| Tier | Permanently Tier 1 (aggregation only; the former Tier 2 was removed with the split) |
| Output | 1 Steam Entangled Singularity at 100% heat |
| Conversion | Shapeless crafting: old controller → new Steam Singularity Entangler (SSE) controller (conversion recipe since v1.10.30) |

**Reason and New Home**: During the v1.10.24~v1.10.28 machine family reorganization, singularity aggregation moved to the **Steam Singularity Entangler (SSE)**, critical singularity aggregation moved to the **Critical Entangled Singularity Stabilizer (CESS/CSC)**, and steam compression/decompression moved to the **Dense State Steam Manipulator (DSM)**. See the [Enhanced Machines](Enhanced-Machines_EN) page for the structures, hatches and mechanics of the three new machines.

**Legacy Saves**: The old SSC controller is still registered at `STEAM_SINGULARITY_ENTANGLER.OLD_ID` (class `MTESteamSingularityCompressorOLD`) and can still be placed and run (permanently Tier 1 aggregation); its tooltip says "This machine will be removed in the next major version. Replace it with the new structure." Legacy blocks can be upgraded to the new SSE controller via the shapeless conversion recipe.

**Historical Mechanics (kept for reference)**: Consumes 80,000 L/s of steam for +0.02%/s heat, or 320,000 L/s of superheated steam for +0.08%/s (superheated preferred); at 100% heat it resets and produces 1 Steam Entangled Singularity; heat drops 1%/s whenever the machine is off (incl. soft-hammer shutdown) or starved. The former "Tier 2 + three modes (entanglement/compression/decompression)" system was removed with the split.

---

[Back to Machines Overview](Machines-Overview_EN)

---

*Last verified: v1.10.57 | Date: 2026-08-11*

> Note: The MetaTileEntityID column lists current absolute IDs (`BASE 14700 + relative ID + Config.metaIdOffset`, default 0); the IDs in the previous revision (e.g. SDH 27) were legacy placeholder values from before the v1.10.3x meta migration.
