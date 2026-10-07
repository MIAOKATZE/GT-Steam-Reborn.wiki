# Recipes Overview

This page retains processing and NEI display recipes for GTSR's **11 custom RecipeMaps**. Current content also registers cluster, spacetime engineering, portable weapon, and Prosperity industrial recipes in native GT maps. The custom maps do not cover every recipe.

> Existing tables retain their previous review scope. The v1.20.98 update adds route navigation; it does not claim a new verification of every older value. Check ingredients, quantities, voltage, and circuits in NEI.

## Current additional routes

| Route | Where to look |
|---|---|
| [Portable weapons](Portable-Weapons_EN) | Assembler: LV LM12, MV T20, HV QLZ04, EV 107, ordinary ammunition, and LuV mimic upgrades |
| [Prosperity and spacetime engineering](Prosperity-Dimension_EN) | Calibration-machine and anchor-beacon crafting; portal operation uses preheating and power |
| [Industrial fluids](Industrial-Fluids_EN) | Native distillation, centrifuge, large chemical reactor, chemical bath, sifter, and other maps |
| [Mineral processing cluster](Mineral-Processing-Cluster_EN) | Assembler crafting for controller and units; logistics units schedule processing chains at runtime |

Thick Grease refining uses large chemical reactors rather than oil cracking units. See the industrial page for Sanzu organics, grit indium/boric acid recovery, and depleted-breath indium/borax processing.

## Table of Contents

1. [Recipe System Overview](#1-recipe-system-overview)
2. [Large Coke Oven Recipes](#2-large-coke-oven-recipes-lco)
3. [Siemens-Martin Furnace Recipes](#3-siemens-martin-furnace-recipes-smf)
4. [Ammonia Plant Recipes](#4-ammonia-plant-recipes-ap)
5. [Air Compressor Recipes](#5-air-compressor-recipes-ac)
6. [Atmospheric Centrifuge Recipes](#6-atmospheric-centrifuge-recipes-ac)
7. [Steam Singularity Entangler Recipes](#7-steam-singularity-entangler-recipes-sse)
8. [Large Geothermal Steam Boiler Recipes](#8-large-geothermal-steam-boiler-recipes-lgsb)
9. [Steam Fluid Drill Recipes](#9-steam-fluid-drill-recipes-sfd)
10. [Gear Steam Compressor Recipes](#10-gear-steam-compressor-recipes-gsc)
11. [Appendix](#11-appendix)

---

## 1. Recipe System Overview

GTSR defines a total of **11 RecipeMaps**, each bound to one or more multiblock machines. Recipes are registered uniformly during the PostInit phase via `GTSRRecipeLoader.run()`.

### 1.1 RecipeMap Overview Table

| # | RecipeMap Name | Machine | Purpose | maxIO (Item In/Out, Fluid In/Out) |
|---|---|---|---|---|
| 1 | `largeCokeOvenRecipes` | Large Coke Oven (大型焦炉, LCO) | Coal → Coke + Creosote | 1 / 1, 0 / 1 |
| 2 | `siemensMartinRecipes` | Siemens-Martin Furnace (平炉, SMF) | Iron + Carbon source → Steel | 2 / 2, 0 / 0 |
| 3 | `ammoniaPlantRecipes` | Ammonia Plant (制氨工厂, AP) | Refinery Gas + Nitrogen → Ammonia | 0 / 2, 2 / 1 |
| 4 | `airCompressorRecipes` | Air Compressor (空气压缩机, AC) | Produces Air / Nether Air | 0 / 0, 1 / 1 |
| 5 | `atmosphericCentrifugeRecipes` | Atmospheric Centrifuge (大气离心机, AC) | Separates air into Nitrogen, Oxygen and rare gases | 0 / 0, 1 / 9 |
| 6 | `steamSingularityEntanglerRecipes` | Steam Singularity Entangler (蒸汽奇点纠缠装置, SSE) | Steam / Superheated / Supercritical → Steam Entangled Singularity (3 NEI display recipes) | 0 / 1, 1 / 0 |
| 7 | `criticalSingularityCompressorRecipes` | Critical Singularity Compressor (临界纠缠奇点稳定装置, CSC) | Dense Steam / Dense Superheated / Dense Supercritical → Critical Steam Entangled Singularity (3 NEI display recipes) | 0 / 1, 1 / 0 |
| 8 | `denseStateManipulatorRecipes` | Dense State Manipulator (致密态操纵装置, DSM) | Steam ↔ Dense Steam, compress / decompress (6 NEI display recipes) | 0 / 0, 1 / 1 |
| 9 | `geothermalSteamBoilerRecipes` | Large Geothermal Steam Boiler (大型地热蒸汽锅炉, LGSB) | Lava byproduct display (NEI display) | 0 / 12, 1 / 0 |
| 10 | `steamFluidDrillRecipes` | Steam Fluid Drill (蒸汽流体钻井, SFD) | Water / Distilled Water / Saltwater / Lava output display | 0 / 0, 0 / 1 |
| 11 | `gearSteamCompressorRecipes` | Gear Steam Compressor (自驱式机械蒸汽压缩机, GSC) | Steam → Superheated Steam + Distilled Water (NEI display) | 0 / 0, 1 / 2 |

> ℹ️ **Counting Scope:** The 11 RecipeMaps above are GTSR's own registrations. The Mineral Processing Cluster's 14 recipes (v1.11.26) and the two TCDS assembler recipes (v1.20.5: TcdsController / TcdsBoostChip) are **assembler recipes** registered into GT5U's `RecipeMaps.assemblerRecipes` (programming circuit 24 matches and is never consumed); they add no new GTSR-owned RecipeMap, so the count of 11 is unchanged.

### 1.2 Recipe Lookup and Execution Mechanism

GTSR RecipeMaps fall into two categories:

- **Actual processing recipes** (#1~#3): Machines query the RecipeMap via `checkProcessing()` and execute actual processing with real input consumption and output production.
- **NEI display recipes** (#4~#11): Machines do not query the RecipeMap at runtime; instead, they produce output based on built-in logic. Recipes registered in the RecipeMap are only used for NEI interface display to help players understand output content.

> ℹ️ **Note:** Although the Air Compressor and Atmospheric Centrifuge register NEI display recipes, the actual machine output is determined by Tier (Bronze/Steel) and parallel count. The values in the recipes are baseline values only.

**Custom Frontend**: `atmosphericCentrifugeRecipes` uses `FluidGridFrontend`, which displays up to 9 fluid outputs in a grid layout, suitable for the multi-fluid output of rare gas separation recipes.

**Custom NEI Formatters**:

- `AIR_COMPRESSOR_FORMATTER`: In Air Compressor recipes, if output contains `netherair`, appends a Nether recipe tooltip.
- `GEOTHERMAL_CHIP_FORMATTER`: In Geothermal Boiler recipes, if output exceeds 8 items (i.e., chip recipe), appends a chip requirement tooltip.
- `STEAM_FLUID_DRILL_FORMATTER`: In Fluid Drill recipes, appends efficiency tooltips based on output fluid type (Distilled Water 20%, Saltwater 10%, Lava 0.5% / 5% in Nether).
- `STEAM_SINGULARITY_ENTANGLER_FORMATTER`: In SSE recipes, appends a blue tooltip explaining how the singularity is obtained.
- `CRITICAL_SINGULARITY_COMPRESSOR_FORMATTER`: In CSC recipes, appends a blue tooltip explaining how the critical singularity is obtained.

---

## 2. Large Coke Oven Recipes (LCO)

The Large Coke Oven (LCO, 大型焦炉) is the multiblock-enhanced version of the vanilla coke oven, converting coal into coke with creosote as a byproduct.

### Recipe Table

| Input | Output | Processing Time | EU/t | Notes |
|---|---|---|---|---|
| Coal ×1 `gregtech:gemCoal` | Coke ×1 `fuelCoke`<br>Creosote 500 mB `gregtech:creosote` | 1800 ticks (90 sec) | 0 | Base recipe; parallel Bronze=24 / Steel=64 |

> ℹ️ **Note:** The base recipe time is 90 seconds (1800 ticks). The Large Coke Oven features a heat system and base speed bonus: Bronze tier base speed 120% (duration × 1/1.2), Steel tier base speed 200% (duration × 1/2.0, 90 sec → 45 sec); at full heat (mHeat=1.0) processing time is further reduced by × 1/(1+mHeat), at most halved again (e.g., Steel at full heat 45 sec → 22.5 sec). This is a machine runtime behavior, not a recipe attribute. See the Large Coke Oven machine page for details.

---

## 3. Siemens-Martin Furnace Recipes (SMF)

The Siemens-Martin Furnace (SMF, 平炉) smelts iron with a carbon source to produce steel, and is the core machine for steel production in the steam age. All recipes use an iron-to-carbon ratio of **2:2** (coal/dust) or **2:1** (coke/carbon dust), producing 2 steel ingots.

### Recipe Table

| # | Input | Output | Processing Time | EU/t | Notes |
|---|---|---|---|---|---|
| 1 | Iron Ingot ×2 + Coal ×2 | Steel Ingot ×2 + Dark Ash Dust ×1 | 1600 sec (32000 ticks) | 0 | Ash 100% chance |
| 2 | Iron Dust ×2 + Coal ×2 | Steel Ingot ×2 + Dark Ash Dust ×1 | 1600 sec | 0 | Ash 100% chance |
| 3 | Iron Ingot ×2 + Coal Dust ×2 | Steel Ingot ×2 + Dark Ash Dust ×1 | 1600 sec | 0 | Ash 100% chance |
| 4 | Iron Dust ×2 + Coal Dust ×2 | Steel Ingot ×2 + Dark Ash Dust ×1 | 1600 sec | 0 | Ash 100% chance |
| 5 | Iron Ingot ×2 + Coke ×1 | Steel Ingot ×2 + Ash Dust ×1 | 1200 sec | 0 | Ash 70% chance (outputChances 10000, 7000) |
| 6 | Iron Dust ×2 + Coke ×1 | Steel Ingot ×2 + Ash Dust ×1 | 1200 sec | 0 | Ash 70% chance |
| 7 | Iron Ingot ×2 + Carbon Dust ×1 | Steel Ingot ×2 + Ash Dust ×1 | 800 sec | 0 | Ash 30% chance (outputChances 10000, 3000) |
| 8 | Iron Dust ×2 + Carbon Dust ×1 | Steel Ingot ×2 + Ash Dust ×1 | 800 sec | 0 | Ash 30% chance |

> ⚠️ **Key Ratio:** The input ratio of iron to coal/coal dust is **2:2** (i.e., 2 iron + 2 coal/coal dust), producing 2 steel ingots. When using coke or carbon dust, the ratio is 2:1 (2 iron + 1 coke/carbon dust) because coke and carbon dust have higher carbon content.

### Recipe Group Descriptions

- **Coal/Coal Dust group** (recipes 1-4): 1600 sec, slowest but materials are readily available, ash 100% output (Dark Ash).
- **Coke group** (recipes 5-6): 1200 sec, medium speed, ash 70% chance output.
- **Carbon Dust group** (recipes 7-8): 800 sec, fastest, ash only 30% chance output.

---

## 4. Ammonia Plant Recipes (AP)

The Ammonia Plant (AP, 制氨工厂) synthesizes ammonia gas via the Haber process, and is the starting point for nitrogen-based chemistry. The reaction requires refinery gas and nitrogen as inputs, and catalysts can significantly boost parallel count and reaction speed.

### 4.1 Base Recipe Table

| Input (Fluid) | Output (Fluid) | Output (Item) | Processing Time | EU/t | Notes |
|---|---|---|---|---|---|
| Refinery Gas 1000 mB<br>Nitrogen 1000 mB | Ammonia 1000 mB | Ash Dust ×1 (100%)<br>Carbon Dust ×1 (10%) | 64 sec (1280 ticks) | 0 | Base recipe; outputChances 10000, 1000 |

### 4.2 Catalyst System (7 Tiers)

The Ammonia Plant's controller slot accepts catalysts to boost parallel count and reaction speed. Catalysts are crafted via the Assembler, with 7 tiers from HV to UV.

| # | Catalyst | Crafting Input (Assembler) | Fluid Input | Crafting Time | Tier |
|---|---|---|---|---|---|
| 1 | Nickel Catalyst | Nickel Dust ×48 + Aluminium Dust ×24 + Stainless Steel Plate ×32 | Oxygen 24000 mB | 480 sec | HV |
| 2 | Platinum Catalyst | Platinum Dust ×16 + Aluminium Dust ×48 + Titanium Plate ×32 | Hydrogen 16000 mB | 640 sec | EV |
| 3 | Uranium Catalyst | Uranium Dust ×16 + Iron Dust ×32 + Aluminium Dust ×24 + Tungstensteel Plate ×48 | Nitrogen 16000 mB | 800 sec | IV |
| 4 | Osmium Catalyst | Osmium Dust ×48 + Aluminium Dust ×40 + Silicon Dust ×8 + Tungstensteel Dense Plate ×48 | Nitrogen 24000 mB | 800 sec | IV |
| 5 | FeCo Catalyst | Iron Dust ×64 + Cobalt Dust ×8 + Aluminium Dust ×16 + Osmiridium Dense Plate ×32 | Oxygen 32000 mB | 960 sec | LuV |
| 6 | Ruthenium Catalyst | Ruthenium Dust ×16 + Carbon Dust ×40 + Aluminium Dust ×8 + Iridium Dense Plate ×48 | Hydrogen 24000 mB | 1200 sec | ZPM |
| 7 | Quantum Catalyst | Cosmic Neutronium Dust ×16 + Quantium Dust ×64 + Osmium Dense Plate ×48 | Krypton 32000 mB | 1440 sec | UV |

> ✅ **Upgrade Path:** HV → EV → IV → IV → LuV → ZPM → UV. Higher-tier catalysts provide greater parallel counts (up to 256) and shorter reaction times (down to 1 sec), and are key to boosting Ammonia Plant efficiency.

---

## 5. Air Compressor Recipes (AC)

The Air Compressor (AC, 空气压缩机) consumes steam to compress and produce air fluid. It automatically produces different gases based on dimension: Air in the Overworld, Nether Air in the Nether.

### Recipe Table (NEI Display Recipes)

| # | Input | Output | Processing Time | EU/t | Notes |
|---|---|---|---|---|---|
| 1 | (none) | Air 800 mB `gregtech:air` | 20 ticks (1 sec) | -60 | Overworld mode; Bronze parallel=1 (800 L/cycle), Steel parallel=4 (3200 L/cycle) |
| 2 | (none) | Nether Air 800 mB `gregtech:netherair` | 20 ticks (1 sec) | -60 | Nether mode (dim=-1); NEI appends purple tooltip text |

> ℹ️ **Note:** These are NEI display recipes. The machine does not actually query the RecipeMap; it directly produces output based on `800 × parallel` L/cycle (20 ticks). The negative EU/t value indicates logical "power generation," but the machine actually consumes steam rather than producing EU.

---

## 6. Atmospheric Centrifuge Recipes (AC)

The Atmospheric Centrifuge (AC, 大气离心机) separates air into various gas components, and is the key machine for obtaining rare gases (Argon, Neon, Krypton, Helium, etc.). It can output up to **9 fluids** simultaneously.

### Recipe Table

| # | Input | Output | Processing Time | EU/t | Notes |
|---|---|---|---|---|---|
| 1 | Air 10000 mB | Nitrogen 7800 mB<br>Oxygen 2100 mB | 1000 ticks (50 sec) | -25 | Basic separation recipe (2 outputs); no chip required |
| 2 | Air 2000000 mB | Nitrogen 1560000 mB<br>Oxygen 420000 mB<br>Argon 3860 mB<br>Carbon Dioxide 600 mB<br>Neon 40 mB<br>Methane 4 mB<br>Krypton 2 mB<br>Helium 1 mB | 40000 ticks (2000 sec) | -250 | Rare gas separation recipe (8 outputs); **requires Rare Gas Separation Chip** |
| 3 | Nether Air 10000 mB | Nitrogen Dioxide 1400 mB<br>Sulfur Dioxide 3800 mB<br>Sulfur Trioxide 2100 mB | 1000 ticks (50 sec) | -25 | Nether Air basic separation (3 outputs); no chip required |
| 4 | Nether Air 100000 mB | Nitrogen Dioxide 14000 mB<br>Sulfur Dioxide 35000 mB<br>Sulfur Trioxide 20000 mB<br>Chlorine 2000 mB<br>Neon 1200 mB<br>Anthracene 2500 mB<br>Radon 1 mB | 20000 ticks (1000 sec) | -250 | Nether Air rare gas separation (7 outputs); **requires Rare Gas Separation Chip** |

### 6.1 Rare Gas Separation Chip Unlock Mechanism

The Atmospheric Centrifuge's chip mechanism is controlled by the `RareGasSeparationChip`:

- **No chip**: Only runs basic recipes (≤ 3 fluid outputs), i.e., recipes #1 and #3. Steam consumption scales with parallel × lEUt (100% efficiency base): Bronze 4 parallel × 25 = 2,000 L/s.
- **With chip**: Only runs rare gas recipes (> 3 fluid outputs), i.e., recipes #2 and #4. Steam consumption scales with parallel × lEUt (100% efficiency base): Steel 16 parallel × 250 = 80,000 L/s.
- **Bronze tier ignores chip**, always runs basic recipes.
- **Only Steel tier** (`mSetTier >= 2`) activates the chip.

> ⚠️ **Warning:** The Rare Gas Separation Chip is crafted via the Assembler, requiring Steam Entangled Singularity ×16 + Stainless Steel Double Plate ×32 + HV Circuit ×8 + Stainless Steel Screw ×64 + HV Electric Motor ×32, with Soldering Alloy 6 ingots as flux, taking 40 sec (HV).

---

## 7. Steam Singularity Entangler Recipes (SSE)

The Steam Singularity Entangler (SSE, 蒸汽奇点纠缠装置) and its family machines (Critical Singularity Compressor CSC, Dense State Manipulator DSM) register NEI display pseudo-recipes. The machines do not query the RecipeMap for actual processing; instead, they devour steam to accumulate heat and produce a singularity when heat reaches 100%. These are among GTSR's ultimate machines.

### 7.1 Heat Mechanism Description

- **Heat gain**: Each cycle (20 ticks) drains the full amount of the highest-grade steam present; heat gain = steam coefficient x y(x).
- **Heat formula**: Tier 1 (SSE) y=0.005x/(x+200000) (cap 0.5%/s); Tier 2 (CSC) y=0.005x/(x+5000) (cap 0.5%/s).
- **Steam coefficients**: Steam/DenseSteam 0.5, Superheated/DenseSuperheated 1, Supercritical/DenseSupercritical 2 (SSE accepts only normal steam variants; CSC additionally accepts dense variants).
- **Output threshold**: At `100%` (1.0) heat, produces 1 singularity (Steam Entangled Singularity on Tier 1 / Critical Steam Entangled Singularity on Tier 2) and resets heat.
- **Heat decay**: 1% (0.01) per second whenever the machine is off (incl. soft-hammer shutdown) or starved.
- **Mode switching**: SSE/CSC are fixed aggregation modes with no screwdriver mode switching; the Dense State Manipulator (DSM) can be switched between Steam Compression / Steam Decompression at any time with a screwdriver (requires Tier 2 structure, see [Enhanced Machines](Enhanced-Machines_EN) for details).

> ⚠️ **Key Reminder:** Heat decay has no grace period - stopping steam supply immediately begins decay. Ensure continuous stable steam supply, otherwise previous accumulation will rapidly reset to zero.

### 7.2 SSE NEI Display Recipes (3)

The Steam Singularity Entangler (SSE) registers `steamSingularityEntanglerRecipes` with 3 NEI display recipes for display only. Actual output is computed by the machine's `checkProcessing()` based on the heat mechanism (fluid input amount is not written):

| # | Input (Fluid) | Output (Item) | Processing Time | EU/t | Notes |
|---|---|---|---|---|---|
| 1 | Steam `gregtech:steam` | Steam Entangled Singularity ×1 | 20 ticks | 0 | NEI display recipe; blue tooltip |
| 2 | Superheated Steam `ic2superheatedsteam` | Steam Entangled Singularity ×1 | 20 ticks | 0 | Same as above |
| 3 | Supercritical Steam `supercriticalsteam` | Steam Entangled Singularity ×1 | 20 ticks | 0 | Same as above |

### 7.3 CSC (Critical Singularity Compressor) NEI Display Recipes (3)

The Critical Singularity Compressor (CSC, 临界纠缠奇点稳定装置) is a Tier 2 machine registering `criticalSingularityCompressorRecipes` with 3 NEI display recipes for display only. CSC accepts dense steam variants (Dense Steam / Dense Superheated / Dense Supercritical), uses the heat formula y=0.005x/(x+5000) (cap 0.5%/s), and produces a **Critical Steam Entangled Singularity** at 100% heat; the structure requires an output bus (input bus optional since v1.11.19):

| # | Input (Fluid) | Output (Item) | Processing Time | EU/t | Notes |
|---|---|---|---|---|---|
| 1 | Dense Steam `densesteam` | Critical Steam Entangled Singularity ×1 | 20 ticks | 0 | NEI display recipe; blue tooltip |
| 2 | Dense Superheated Steam `densesuperheatedsteam` | Critical Steam Entangled Singularity ×1 | 20 ticks | 0 | Same as above |
| 3 | Dense Supercritical Steam `densesupercriticalsteam` | Critical Steam Entangled Singularity ×1 | 20 ticks | 0 | Same as above |

### 7.4 DSM (Dense State Manipulator) NEI Display Recipes (6)

The Dense State Manipulator (DSM, 致密态操纵装置) is a Tier 2 machine registering `denseStateManipulatorRecipes` with 6 NEI display recipes (3 compress + 3 decompress). The compress/decompress ratio is always **1000:1**; switch modes with a screwdriver:

| # | Mode | Input (Fluid) | Output (Fluid) | Processing Time | EU/t | Notes |
|---|---|---|---|---|---|---|
| 1 | Compress | Steam 1000 mB | Dense Steam 1 mB | 20 ticks | 0 | NEI display recipe |
| 2 | Compress | Superheated Steam 1000 mB | Dense Superheated Steam 1 mB | 20 ticks | 0 | NEI display recipe |
| 3 | Compress | Supercritical Steam 1000 mB | Dense Supercritical Steam 1 mB | 20 ticks | 0 | NEI display recipe |
| 4 | Decompress | Dense Steam 1 mB | Steam 1000 mB | 20 ticks | 0 | NEI display recipe |
| 5 | Decompress | Dense Superheated Steam 1 mB | Superheated Steam 1000 mB | 20 ticks | 0 | NEI display recipe |
| 6 | Decompress | Dense Supercritical Steam 1 mB | Supercritical Steam 1000 mB | 20 ticks | 0 | NEI display recipe |

---

## 8. Large Geothermal Steam Boiler Recipes (LGSB)

The Large Geothermal Steam Boiler (LGSB, 大型地热蒸汽锅炉) consumes lava to produce steam, with various mineral byproducts. NEI display recipes show byproduct probabilities; actual steam output is determined by the heat system.

### 8.1 No Chip Recipe (9 Byproducts)

| Input | Output | Chance | Notes |
|---|---|---|---|
| Lava 1000 mB | Obsidian ×1 | 4500 (45%) | minecraft:obsidian |
| | Ash Dust ×1 | 1500 (15%) | gregtech:dustAsh |
| | Sulfur Dust ×1 | 1000 (10%) | gregtech:dustSulfur |
| | Tantalite Dust ×1 | 800 (8%) | gregtech:dustTantalite |
| | Aluminium Oxide Dust ×1 | 600 (6%) | gregtech:dustAluminiumoxide |
| | Copper Ingot ×1 | 200 (2%) | gregtech:ingotCopper |
| | Tin Ingot ×1 | 100 (1%) | gregtech:ingotTin |
| | Silver Ingot ×1 | 50 (0.5%) | gregtech:ingotSilver |
| | Gold Ingot ×1 | 35 (0.35%) | gregtech:ingotGold |

### 8.2 With Chip Recipe (12 Byproducts)

Placing a `GeothermalOverheatChip` in the controller slot adds 3 additional rare minerals:

| Input | Output | Chance | Notes |
|---|---|---|---|
| Lava 1000 mB | Obsidian ×1 | 4500 (45%) | Same as no chip |
| | Ash Dust ×1 | 1500 (15%) | Same as no chip |
| | Sulfur Dust ×1 | 1000 (10%) | Same as no chip |
| | Tantalite Dust ×1 | 800 (8%) | Same as no chip |
| | Aluminium Oxide Dust ×1 | 600 (6%) | Same as no chip |
| | Copper Ingot ×1 | 200 (2%) | Same as no chip |
| | Tin Ingot ×1 | 100 (1%) | Same as no chip |
| | Silver Ingot ×1 | 50 (0.5%) | Same as no chip |
| | Gold Ingot ×1 | 35 (0.35%) | Same as no chip |
| | **Phosphorus Dust ×1** | 10 (0.1%) | **Chip bonus** |
| | **Rutile Dust ×1** | 5 (0.05%) | **Chip bonus** |
| | **Scheelite Dust ×1** | 2 (0.02%) | **Chip bonus** |

> ℹ️ **Chip Detection Logic:** The NEI Formatter checks `mOutputs.length > 8` to determine if it is a chip recipe (12 > 8). If true, it appends a "chip required" tooltip text.

---

## 9. Steam Fluid Drill Recipes (SFD)

The Steam Fluid Drill (SFD, 蒸汽流体钻井) extracts underground fluids. NEI display recipes show 4 output modes; actual output is determined by the efficiency system.

### Recipe Table (NEI Display Recipes)

| # | Input | Output | Processing Time | EU/t | Notes |
|---|---|---|---|---|---|
| 1 | (none) | Water 2000 mB `gregtech:water` | 0 | 0 | Water mode; Bronze/Steel both available |
| 2 | (none) | Distilled Water 400 mB `ic2distilledwater` | 0 | 0 | 20% efficiency; NEI appends gold tooltip; requires Steel tier |
| 3 | (none) | Saltwater 200 mB `gregtech:saltwater` | 0 | 0 | 10% efficiency; NEI appends gold tooltip; requires Steel tier |
| 4 | (none) | Lava 10 mB `minecraft:lava` | 0 | 0 | 0.5% efficiency (5% in Nether); NEI appends gold tooltip; requires Steel tier |

### 9.1 Dimension/Mode Output Description

- **Water mode** (Bronze/Steel): Produces water; efficiency accumulates over working time. Bronze +33/tick, Steel +3/tick.
- **Distilled Water mode** (Steel only): 20% of water mode efficiency, switch with screwdriver right-click.
- **Saltwater mode** (Steel only): 10% of water mode efficiency.
- **Lava mode** (Steel only): Extremely low efficiency (0.5%, 5% in Nether), requires large steam supply (4000 L/s).

> ℹ️ **Mode Switching:** Only Steel tier supports screwdriver right-click to switch modes. Bronze is locked to Water mode. Switching modes resets efficiency accumulation.

---

## 10. Gear Steam Compressor Recipes (GSC)

The Gear Steam Compressor (GSC, 自驱式机械蒸汽压缩机) compresses regular steam into superheated steam, and is the core upgrade machine of the GTSR steam system. The compression ratio is **4:1** (4 parts steam → 1 part superheated steam), with distilled water as a byproduct.

### Recipe Table (NEI Display Recipe)

| Input | Output | Processing Time | EU/t | Notes |
|---|---|---|---|---|
| Steam 6400 mB `gregtech:steam` | Superheated Steam 1600 mB `ic2superheatedsteam`<br>Distilled Water 30 mB `ic2distilledwater` | 0 | 0 | 4:1 compression ratio; Bronze tier baseline |

> ✅ **4:1 Compression Ratio:** 6400 mB Steam → 1600 mB Superheated Steam, strictly 4:1. Additionally produces 30 mB Distilled Water as byproduct. Superheated Steam can be used in all machines that support superheated acceleration (4× speed).

---

## 11. Appendix

### 11.1 Source File Locations

| Item | Location |
|---|---|
| RecipeMap Registration | `src/main/java/com/miaokatze/gtsr/api/recipe/GTSRRecipeMaps.java` |
| Recipe Loading (facade) | `src/main/java/com/miaokatze/gtsr/loader/GTSRRecipeLoader.java` |
| Recipe Implementation Entries | Domain-split classes under `src/main/java/com/miaokatze/gtsr/loader/recipes/`: ProcessingMachineRecipes (processing machines / chips / catalysts, incl. the v1.20.5 TcdsBoostChip), MultiblockMachineRecipes (multiblock workbench / assembler, incl. the v1.20.5 TcdsController), ClusterRecipes (v1.11.26 cluster, 14 recipes), etc. |
| Dispatch Chain | CommonProxy.postInit → `GTSRRecipeLoader.run()` → `safeRegister` (per-item try-catch error isolation; a single failure does not take down the rest) → static registration methods of each domain class |
| Registration Timing | PostInit phase (`GTSRRecipeLoader.run()`) |
| Registration Order | Coke Oven → Siemens-Martin → Ammonia → Air Compressor → Centrifuge → Chips (incl. v1.20.5 TcdsBoostChip) → Catalysts → Cache Nodes → Tiny Planet → Hub Terminal → Node NBT Clear → Nodes → Multiblock Workbench → Multiblock Assembler (incl. v1.20.5 TcdsController) → Hatches → Distilled Water Hatch → Geothermal Boiler Display → Fluid Drill Display → GSC Display → SSE Display → CSC Display → Implosion → DSM Display → Reinforced Brick Blast Furnace → Cluster (v1.11.26, 14 all-assembler recipes: 2400 ticks each, EUt 30/32 (LV tier) and 128 (MV tier), programming circuit 24 with zero consumption) |

### 11.2 Null Safety Mechanism

GTSRRecipeLoader implements comprehensive null safety to ensure recipe registration does not crash due to missing dependency items:

- `get()` wrapper methods: All item retrieval calls are wrapped, outputting warn logs on null.
- `hasNull()` check: Assembler recipe inputs are checked for null before registration.
- `filterNulls()`: Filters out null inputs to prevent GTRecipeBuilder crashes.
- Conditional registration: Skips entire recipe when key items are null (e.g., BC tank, IC2 mining pipe).
- Tumbaga fallback: When `MaterialsAlloy.TUMBAGA` is null, falls back to `Materials.RoseGold`.
- BC tank dual modId: Tries `"BuildCraft|Factory"` first, then `"BuildCraft:Factory"` on failure.

> ℹ️ **Tip:** All recipe data on this page is verified against source code GTSRRecipeMaps.java and GTSRRecipeLoader.java. If you find data inconsistent with in-game NEI display, please prioritize the in-game NEI display and submit an issue.

### 11.3 Hub Singularity Chip (Workbench Crafting)

The Hub Singularity Chip is crafted at the **workbench** (not the assembler), per `GTSRRecipeLoader.registerChipRecipes()`:

| Recipe Mode | Inputs |
|---|---|
| Workbench | 8× `gt.metaitem.01:19305` (outer ring) + 2× any LV circuit (OreDict, middle column) + 1× Steam Entangled Singularity (center) |

Layout: `AAA / BCB / AAA` (A=`gt.metaitem.01:19305`, B=any LV circuit, C=Steam Entangled Singularity).

> Added per code in v1.10.64: the old assembler recipe (singularity ×8 + steel plate ×32 + LV circuit ×8 + steel screw ×64 + LV sensor ×8 + LV emitter ×8) was removed in favor of this workbench recipe.

> ℹ️ **Related Pages:** For GTSR's Hub-Node cross-chunk transfer system, see [Hub-Node System](Hub-System_EN); for Mixin mechanics, see [Mixin Mechanics](Mixin-Mechanics_EN).

---

> ℹ️ **Last verified version: v1.20.8 | Verification date: 2026-09-07**

[Back to Home](Home) | [中文](Recipes_CN)
