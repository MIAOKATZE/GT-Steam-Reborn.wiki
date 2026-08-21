# Overview

## 1. Mod Introduction

**GT-Steam-Reborn (GTSR)** is a GregTech New Horizons (GTNH) expansion mod that **supplements the Steam Age and significantly expands steam usage**.

The mod provides 22 multiblock steam machines, 8 single-block nodes (6 cache + 2 remote), 15 hatch types, 4 singularity compartments and 3 storage units, 11 RecipeMaps, 11 Mixin mechanisms, and a Hub-Node binding system. It fills the gameplay gap between the steam age and the electric age in GTNH, making steam a viable and deep progression path rather than a transient phase.

- 22 multiblock machines cover smelting, compressing, coking, steelmaking, geothermal, turbines, solar, kinetic processing, ammonia, primitive blast furnace, drilling, and more
- 3 hubs (Steam / Water / Singularity Drilling) + 8 nodes (6 cache: Steam Cache / Reinforced Steam / Overpressure Steam / Universal Fluid / Reinforced Universal Fluid / Overpressure Universal Fluid + 2 remote: Miner / Drilling), enabling cross-chunk/dimensional fluid transfer and remote work
- 11 Mixin mechanisms injected into GT5U/GT++, enhancing steam hatches, auto-input, cooling distribution, and superheated steam acceleration
- 7 chip/catalyst systems that extend machine functionality and parallel capacity

> **Unofficial Mod Statement:** This is an unofficial mod. Please avoid discussing it in official GTNH forums.

## 2. Core Features

GTSR provides four core features around Steam Age expansion:

| Feature Category | Description | Module |
|---|---|---|
| **Steam Processing** | 7 steam multiblock machines inheriting `MTESteamMultiBlockBase`, supporting Bronze/Steel dual-tier and superheated steam 4x speed acceleration. Covers furnace, air compressor, atmospheric centrifuge, fluid drill, crust borer, vein pyrolyzer, singularity drilling hub, etc. Steam consumption formula: `aSteamVal = (-lEUt × 10000) / max(1000, mEfficiency)`. | 01 / 02 |
| **Enhanced Processing** | 11 advanced multiblock machines inheriting `MTEEnhancedMultiBlockBase`, supporting Steel-tier/multi-tier overclock. Covers coke oven, open-hearth furnace, geothermal boiler, mega turbine, solar array, kinetic processing array, gear compressor, ammonia plant, reinforced brick blast furnace, 2 hub arrays. | 01 / 03 |
| **Hub-Node System** | 3 hubs + 8 nodes for cross-chunk fluid transfer and remote work. Steam/Water hubs support bidirectional transfer (every 20 ticks); drilling hub consumes superheated steam to drive remote miner/drilling nodes. Nodes bind to hubs via `gtsr.hubPos` NBT; binding consumes Steam Entangled Singularities. | 04 |
| **Mixin Enhancements** | 11 Mixin classes injected into GT5U/GT++, including steam multiblock core enhancement (superheated acceleration, cooling hatch support, dual-steam consumption), fluid hatch steam compatibility and auto-input, input hatch/bus 4-state switching, steam bus auto-output, rock breaker recipe fix, HatchElement extension, unified auto-input scheduling. | 06 |

## 3. Dependencies

Dependencies required by the mod (runtime / compile-time) are listed below:

| Dependency | Version | Type | Usage |
|---|---|---|---|
| GT5-Unofficial | 5.09.54.20 | Required (runtime + compile) | Core API: MTE base classes, RecipeMap, GTUITextures, GTModHandler |
| GT++ | (with GTNH beta-2, via fat dev jar) | Required (compile) | MTESteamMultiBlockBase, MTEHatchCustomFluidBase, SteamOverclockDescriber |
| bartworks | (with GTNH beta-2) | Required (compile) | Werkstoff material system (Tumbaga, etc.) |
| AE2 (Applied Energistics 2) | rv3-beta-997-GTNH | Required (runtime + compile) | Dependency aligned with GT5U beta-2 (AE2 item/block API) |
| StructureLib | 1.4.42 | Required (runtime + compile) | StructureDefinition, addShape, transpose multiblock structure definition |
| ModularUI | 1.3.4 | Required (runtime + compile) | Machine GUI construction |
| ModularUI2 | 2.3.79 | Required (runtime + compile) | Next-gen GUI framework (Flow layout, SyncValue) |
| GTNHLib | 0.11.23 | Required (runtime + compile) | GTNH common utility library, jvmDowngrader stubs |
| Postea | 1.2.5 | Required (runtime + compile) | ItemStackReplacementManager legacy ID → new ID mapping (V2 meta migration) |
| NEI (Not Enough Items) | 2.8.110-GTNH | Required (compile) | HandlerInfo / RecipeMapBuilder.neiHandlerInfo(), NEI pseudo-recipe display |
| IC2 | 2.2.828-experimental (API) | Required (compile) | IElectricItem support for charging stations |
| etfuturum (EFR) | (with GTNH beta-2) | Optional (recipe reference) | blast_furnace block reference |
| BuildCraft | (with GTNH beta-2) | Optional (recipe reference) | Tank reference |

> **Note:** etfuturum (EFR) and BuildCraft are only referenced for blocks in recipes; their absence won't cause crashes but related crafting will fail. NEI and IC2 are compile-time API dependencies (provided at runtime by the GTNH pack). GT5U, GT++, bartworks, AE2, StructureLib, ModularUI, ModularUI2, GTNHLib, and Postea are hard dependencies.

## 4. Compatibility Information

GTNH Compatibility Matrix:

| GTNH Version | GTSR Version | GT5U Version | Maintenance |
|---|---|---|---|
| 2.9.0 beta-2 | 1.7.16+ | 5.09.54.20 | ✔️ Active |
| 2.9.0 beta-1 | 1.7.1 – 1.7.15 | 5.09.52.594 | ✔️ Active |
| 2.8.4 | 1.6.0 | 5.09.51.482 | ❌ Discontinued |

Tech stack: Java 17 → 8 (downgraded via jvmDowngrader) / Minecraft 1.7.10 / Forge 10.13.4.1614 / SpongePowered Mixin (GTNH branch, 11 Mixin classes).

## 5. Module Navigation

The wiki contains 8 module documents. Click the links to enter the corresponding module details:

- **00** [Overview](Overview_EN) — Project positioning, dependencies, quick start (this page)
- **01** [Machines Overview](Machines-Overview_EN) — 22 multiblock machine classification, quick reference, tier system
- **02** [Steam Base Machines](Steam-Base-Machines_EN) — 8 steam base machine details
- **03** [Enhanced Machines](Enhanced-Machines_EN) — 11 MTEEnhancedMultiBlockBase system machine details
- **04** [Hub-Node System](Hub-System_EN) — Hub-node binding, transfer, capacity, singularity consumption
- **05** [Recipes](Recipes_EN) — 11 RecipeMaps and crafting recipes
- **06** [Mixin Mechanics](Mixin-Mechanics_EN) — User-facing description of 11 Mixin classes
- **07** [Architecture](Architecture_EN) — Package structure, class inheritance, dev interfaces (for agent preview)

## 6. Quick Start

The following 5 steps let players experience GTSR's Steam Age expansion content from scratch.

### Step 1: Install the Mod

Use the GTNH 2.9.0 beta-2 modpack and place the GTSR jar file in the `mods` folder. Ensure hard dependencies like GT5U, GT++, StructureLib, ModularUI, and GTNHLib are in place.

### Step 2: Build Your First Steam Machine

Start with [Steam Base Machines](Steam-Base-Machines_EN) — craft a **Large Steam Furnace (LSF)** or **Air Compressor (AC)**, connect a steam input hatch, and it will work. Bronze tier supports normal steam; Steel tier is more efficient.

### Step 3: Upgrade to Superheated Steam

Craft a **Gear Steam Compressor (GSC)** to compress normal steam into superheated steam at a 4:1 ratio. Feed superheated steam into any steam machine to get 4x speed acceleration (consumes 4x steam, processing time ÷4).

### Step 4: Build the Hub-Node System

Craft a **Steam Hub Array (SHA)** and **Steam Cache Node**, hold the node and right-click the hub controller to bind (consumes a Hub Singularity Chip). Nodes can be placed anywhere, even in other dimensions, enabling cross-chunk/dimensional steam dispatch. See [Hub-Node System](Hub-System_EN).

### Step 5: Enter the Enhanced Processing Phase

Craft enhanced processing machines like **Large Coke Oven (LCO)**, **Siemens-Martin Furnace (SMF)**, or **Ammonia Plant (AP)** to enter the advanced processing phase with Steel-tier/multi-tier overclock. Craft a **Singularity Drilling Hub (SDH)** and miner/drilling nodes for remote void mining and fluid extraction.

> 最后核对版本: v1.10.84 | 核对日期: 2026-08-21
