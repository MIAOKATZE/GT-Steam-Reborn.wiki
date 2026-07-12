# Recipes Overview

This page details the **9 RecipeMaps** of the GTSR mod and all their recipes. The GTSR recipe system consists of two classes: `GTSRRecipeMaps` (RecipeMap registration) and `GTSRRecipeLoader` (recipe loading), covering machine processing recipes, NEI display pseudo-recipes, and related catalyst and chip crafting recipes.

> ℹ️ **Data Declaration:** All recipe data on this page has been verified one-by-one against the source code `GTSRRecipeMaps.java` and `GTSRRecipeLoader.java` (v1.7.15). If any data is inconsistent with in-game NEI display, please refer to the source code as authoritative and submit an issue.

## Table of Contents

1. [Recipe System Overview](#1-recipe-system-overview)
2. [Large Coke Oven Recipes](#2-large-coke-oven-recipes-lco)
3. [Siemens-Martin Furnace Recipes](#3-siemens-martin-furnace-recipes-smf)
4. [Ammonia Plant Recipes](#4-ammonia-plant-recipes-ap)
5. [Air Compressor Recipes](#5-air-compressor-recipes-ac)
6. [Atmospheric Centrifuge Recipes](#6-atmospheric-centrifuge-recipes-ac)
7. [Steam Singularity Compressor Recipes](#7-steam-singularity-compressor-recipes-ssc)
8. [Large Geothermal Steam Boiler Recipes](#8-large-geothermal-steam-boiler-recipes-lgsb)
9. [Steam Fluid Drill Recipes](#9-steam-fluid-drill-recipes-sfd)
10. [Gear Steam Compressor Recipes](#10-gear-steam-compressor-recipes-gsc)
11. [Appendix](#11-appendix)

---

## 1. Recipe System Overview

GTSR defines a total of **9 RecipeMaps**, each bound to one or more multiblock machines. Recipes are registered uniformly during the PostInit phase via `GTSRRecipeLoader.run()`.

### 1.1 RecipeMap Overview Table

| # | RecipeMap Name | Machine | Purpose | maxIO (Item In/Out, Fluid In/Out) |
|---|---|---|---|---|
| 1 | `largeCokeOvenRecipes` | Large Coke Oven (大型焦炉, LCO) | Coal → Coke + Creosote | 1 / 1, 0 / 1 |
| 2 | `siemensMartinRecipes` | Siemens-Martin Furnace (平炉, SMF) | Iron + Carbon source → Steel | 2 / 2, 0 / 0 |
| 3 | `ammoniaPlantRecipes` | Ammonia Plant (制氨工厂, AP) | Refinery Gas + Nitrogen → Ammonia | 0 / 2, 2 / 1 |
| 4 | `airCompressorRecipes` | Air Compressor (空气压缩机, AC) | Produces Air / Nether Air | 0 / 0, 1 / 1 |
| 5 | `atmosphericCentrifugeRecipes` | Atmospheric Centrifuge (空气离心机, AC) | Separates air into Nitrogen, Oxygen and rare gases | 0 / 0, 1 / 9 |
| 6 | `steamSingularityCompressorRecipes` | Steam Singularity Compressor (蒸汽奇点压缩机, SSC) | Steam → Steam Entangled Singularity (NEI display) | 0 / 1, 1 / 0 |
| 7 | `geothermalSteamBoilerRecipes` | Large Geothermal Steam Boiler (大型地热蒸汽锅炉, LGSB) | Lava byproduct display (NEI display) | 0 / 12, 1 / 0 |
| 8 | `steamFluidDrillRecipes` | Steam Fluid Drill (蒸汽流体钻井, SFD) | Water / Distilled Water / Saltwater / Lava output display | 0 / 1, 1 / 0 |
| 9 | `gearSteamCompressorRecipes` | Gear Steam Compressor (自驱式机械蒸汽压缩机, GSC) | Steam → Superheated Steam + Distilled Water (NEI display) | 0 / 0, 1 / 2 |

### 1.2 Recipe Lookup and Execution Mechanism

GTSR RecipeMaps fall into two categories:

- **Actual processing recipes** (#1~#3): Machines query the RecipeMap via `checkProcessing()` and execute actual processing with real input consumption and output production.
- **NEI display recipes** (#4~#9): Machines do not query the RecipeMap at runtime; instead, they produce output based on built-in logic. Recipes registered in the RecipeMap are only used for NEI interface display to help players understand output content.

> ℹ️ **Note:** Although the Air Compressor and Atmospheric Centrifuge register NEI display recipes, the actual machine output is determined by Tier (Bronze/Steel) and parallel count. The values in the recipes are baseline values only.

**Custom Frontend**: `atmosphericCentrifugeRecipes` uses `FluidGridFrontend`, which displays up to 9 fluid outputs in a grid layout, suitable for the multi-fluid output of rare gas separation recipes.

**Custom NEI Formatters**:

- `AIR_COMPRESSOR_FORMATTER`: In Air Compressor recipes, if output contains `netherair`, appends a Nether recipe tooltip.
- `GEOTHERMAL_CHIP_FORMATTER`: In Geothermal Boiler recipes, if output exceeds 8 items (i.e., chip recipe), appends a chip requirement tooltip.
- `STEAM_FLUID_DRILL_FORMATTER`: In Fluid Drill recipes, appends efficiency tooltips based on output fluid type (Saltwater/Distilled Water 10%, Lava 0.5%).

---

## 2. Large Coke Oven Recipes (LCO)

The Large Coke Oven (LCO, 大型焦炉) is the multiblock-enhanced version of the vanilla coke oven, converting coal into coke with creosote as a byproduct.

### Recipe Table

| Input | Output | Processing Time | EU/t | Notes |
|---|---|---|---|---|
| Coal ×1 `gregtech:gemCoal` | Coke ×1 `fuelCoke`<br>Creosote 500 mB `gregtech:creosote` | 1800 ticks (90 sec) | 0 | Base recipe; parallel Bronze=8 / Steel=16 |

> ℹ️ **Note:** The base recipe time is 90 seconds (1800 ticks). The Large Coke Oven features a heat system; at full heat, actual processing time can be reduced to approximately 800 seconds (this is a machine runtime behavior, not a recipe attribute). See the Large Coke Oven machine page for details.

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

The Atmospheric Centrifuge (AC, 空气离心机) separates air into various gas components, and is the key machine for obtaining rare gases (Argon, Neon, Krypton, Helium, etc.). It can output up to **9 fluids** simultaneously.

### Recipe Table

| # | Input | Output | Processing Time | EU/t | Notes |
|---|---|---|---|---|---|
| 1 | Air 10000 mB | Nitrogen 7800 mB<br>Oxygen 2100 mB | 1000 ticks (50 sec) | -25 | Basic separation recipe (2 outputs); no chip required |
| 2 | Air 2000000 mB | Nitrogen 1560000 mB<br>Oxygen 420000 mB<br>Argon 3860 mB<br>Carbon Dioxide 600 mB<br>Neon 40 mB<br>Methane 4 mB<br>Krypton 2 mB<br>Helium 1 mB | 40000 ticks (2000 sec) | -250 | Rare gas separation recipe (8 outputs); **requires Rare Gas Separation Chip** |
| 3 | Nether Air 10000 mB | Nitrogen Dioxide 1400 mB<br>Sulfur Dioxide 3800 mB<br>Sulfur Trioxide 2100 mB | 1000 ticks (50 sec) | -25 | Nether Air basic separation (3 outputs); no chip required |
| 4 | Nether Air 100000 mB | Nitrogen Dioxide 14000 mB<br>Sulfur Dioxide 35000 mB<br>Sulfur Trioxide 20000 mB<br>Chlorine 2000 mB<br>Neon 1200 mB<br>Anthracene 2500 mB<br>Radon 1 mB | 20000 ticks (1000 sec) | -250 | Nether Air rare gas separation (7 outputs); **requires Rare Gas Separation Chip** |

### 6.1 Rare Gas Separation Chip Unlock Mechanism

The Atmospheric Centrifuge's chip mechanism is controlled by the `RareGasSeparationChip`:

- **No chip**: Only runs basic recipes (≤ 3 fluid outputs), i.e., recipes #1 and #3. Steam consumption 500 L/s.
- **With chip**: Only runs rare gas recipes (> 3 fluid outputs), i.e., recipes #2 and #4. Steam consumption 5000 L/s.
- **Bronze tier ignores chip**, always runs basic recipes.
- **Only Steel tier** (`mSetTier >= 2`) activates the chip.

> ⚠️ **Warning:** The Rare Gas Separation Chip is crafted via the Assembler, requiring Steam Entangled Singularity ×16 + Stainless Steel Double Plate ×32 + HV Circuit ×8 + Stainless Steel Screw ×64 + HV Electric Motor ×32, with Soldering Alloy 4 ingots as flux, taking 40 sec (HV).

---

## 7. Steam Singularity Compressor Recipes (SSC)

The Steam Singularity Compressor (SSC, 蒸汽奇点压缩机) accumulates heat through continuous operation, producing a **Steam Entangled Singularity** when heat reaches 100%. This is one of GTSR's ultimate machines.

### NEI Display Recipe

| Input | Output | Processing Time | EU/t | Notes |
|---|---|---|---|---|
| Steam 600,000,000 mB `gregtech:steam` | Steam Entangled Singularity ×1 | 100000 ticks (5000 sec) | 0 | NEI pseudo-recipe, for display of total consumption only |

### 7.1 Heat Mechanism Description

The NEI display recipe is a pseudo-recipe. The actual mechanism is as follows:

- **Heat increment**: Each recipe completion (20 tick cycle) increases heat by `0.02%` (0.0002).
- **Output threshold**: When heat reaches `100%` (1.0), produces 1 singularity and resets heat.
- **Required runs**: 5000 recipe completions.
- **Required time**: Approximately 5000 seconds (83.3 minutes) of continuous operation.
- **Shutdown decay**: Once operation stops (insufficient steam), heat immediately decays at `0.1%/tick` (0.001), with no 1200 tick grace period.
- **Steam consumption**: 80,000 L/s.
- **Superheated steam acceleration**: When supplied with superheated steam, 4× speed, reducing output time to approximately 21 minutes.

> ⚠️ **Key Reminder:** Heat decay has no grace period — stopping steam supply immediately begins decay. Ensure continuous stable steam supply, otherwise previous accumulation will rapidly reset to zero.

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
| 2 | (none) | Distilled Water 200 mB `ic2distilledwater` | 0 | 0 | 10% efficiency; NEI appends gold tooltip; requires Steel tier |
| 3 | (none) | Saltwater 200 mB `gregtech:saltwater` | 0 | 0 | 10% efficiency; NEI appends gold tooltip; requires Steel tier |
| 4 | (none) | Lava 10 mB `minecraft:lava` | 0 | 0 | 0.5% efficiency; NEI appends gold tooltip; requires Steel tier |

### 9.1 Dimension/Mode Output Description

- **Water mode** (Bronze/Steel): Produces water; efficiency accumulates over working time. Bronze +33/tick, Steel +3/tick.
- **Distilled Water mode** (Steel only): 10% of water mode efficiency, switch with screwdriver right-click.
- **Saltwater mode** (Steel only): 10% of water mode efficiency.
- **Lava mode** (Steel only): Extremely low efficiency (0.5%), requires large steam supply (4000 L/s).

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
| Recipe Loading | `src/main/java/com/miaokatze/gtsr/loader/GTSRRecipeLoader.java` |
| Registration Timing | PostInit phase (`GTSRRecipeLoader.run()`) |
| Registration Order | Coke Oven → Siemens-Martin → Ammonia → Air Compressor → Centrifuge → Chips → Catalysts → Cache Nodes → Remote Nodes → Workbench Recipes → Assembler Recipes → Hatch Recipes → Singularity Compressor Pseudo-recipe → Geothermal Boiler Pseudo-recipe → Fluid Drill Pseudo-recipe → Gear Compressor Pseudo-recipe |

### 11.2 Version Information

- **Wiki Version**: v1.7.15
- **Data Verification Baseline**: Source code commit `c01912c` (2026-07-10)
- **GTNH Compatibility**: 2.9.0 beta-2 (GT5U 5.09.54.20)
- **Total RecipeMaps**: 9
- **Total Recipes**: 24 in RecipeMaps + 7 catalysts + 6 chips (Assembler)

### 11.3 Null Safety Mechanism

GTSRRecipeLoader implements comprehensive null safety to ensure recipe registration does not crash due to missing dependency items:

- `get()` wrapper methods: All item retrieval calls are wrapped, outputting warn logs on null.
- `hasNull()` check: Assembler recipe inputs are checked for null before registration.
- `filterNulls()`: Filters out null inputs to prevent GTRecipeBuilder crashes.
- Conditional registration: Skips entire recipe when key items are null (e.g., BC tank, IC2 mining pipe).
- Tumbaga fallback: When `MaterialsAlloy.TUMBAGA` is null, falls back to `Materials.RoseGold`.
- BC tank dual modId: Tries `"BuildCraft|Factory"` first, then `"BuildCraft:Factory"` on failure.

> ℹ️ **Tip:** All recipe data on this page is verified against source code GTSRRecipeMaps.java and GTSRRecipeLoader.java (v1.7.15). If you find data inconsistent with in-game NEI display, please prioritize the in-game NEI display and submit an issue.

> ℹ️ **Related Pages:** For GTSR's Hub-Node cross-chunk transfer system, see [Hub-Node System](Hub-System_EN); for Mixin mechanics, see [Mixin Mechanics](Mixin-Mechanics_EN).

---

GTSR Wiki v1.7.15 | [Back to Home](Home_EN) | [中文](Recipes_CN) | Data baseline: commit `c01912c`
