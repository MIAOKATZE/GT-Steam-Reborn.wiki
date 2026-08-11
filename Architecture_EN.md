# Architecture Overview

This page provides an architecture overview of the GTSR project, for agents or developers to quickly preview the project structure, package organization, class inheritance hierarchy, and core interfaces. All data is verified against source code.

> ℹ️ **Data declaration:** Data on this page is verified from `MetaTileEntityID.java`, `GTSRRecipeMaps.java`, and 11 source files under the `mixin/` directory. Where conflicts with sum documents exist, source code takes precedence.

## Table of Contents

1. [Project Architecture Overview](#1-project-architecture-overview)
2. [Source Package Structure](#2-source-package-structure)
3. [Core Base Class Hierarchy](#3-core-base-class-hierarchy)
4. [Machine List (22)](#4-machine-list-22)
5. [RecipeMap List (11)](#5-recipemap-list-11)
6. [Mixin List (11)](#6-mixin-list-11)
7. [Hub-Node System Architecture](#7-hub-node-system-architecture)
8. [Development Interfaces](#8-development-interfaces)
9. [Appendix](#9-appendix)

---

## 1. Project Architecture Overview

### Mod Basic Info

| Item | Value |
|---|---|
| MODID | `gtsr` |
| Name | GTSteamReborn (GT-Steam-Reborn) |
| Main Package | `com.miaokatze.gtsr` |
| Main Class | `com.miaokatze.gtsr.main.GTSteamReborn` |
| MTE ID Base | V2 migration complete: `BASE = 14700 + Config.metaIdOffset` (default offset 0); legacy anchor `BASE_OLD = 14620` |
| Java Version | Java 17 → 8 (jvmDowngrader), source uses modern syntax, compiles to J8 bytecode |
| MC Version | Minecraft 1.7.10 / Forge 10.13.4.1614 |
| Build System | Gradle + GTNH Convention Plugin (`com.gtnewhorizons.gtnhconvention`) |
| Mixin | SpongePowered Mixin (GTNH branch, 11 Mixin classes, `required: true`) |

### Dependencies

| Dependency | Usage | Reference |
|---|---|---|
| **GT5U** (gregtech) | Core API: MTE base classes, RecipeMap, GTUITextures, GTModHandler | `required-after:gregtech` |
| **GT++** (gtpp) | MTESteamMultiBlockBase, MTEHatchCustomFluidBase, SteamOverclockDescriber | Compile dependency |
| **bartworks** | Werkstoff material system (Tumbaga, etc.) | Compile dependency |
| **StructureLib** | StructureDefinition, addShape, transpose | Compile dependency |
| **ModularUI** | Machine GUI construction | Compile dependency |
| **EFR** | ExtendedRailcraftFurnace blast furnace block reference | Recipe reference |
| **Railcraft** | Coke oven brick reference | Recipe reference |
| **BuildCraft** | Tank reference | Recipe reference |

---

## 2. Source Package Structure

```
com.miaokatze.gtsr/
├── api/
│   ├── recipe/                          # RecipeMap definitions
│   │   ├── GTSRRecipeMaps.java          — 11 RecipeMap definitions
│   │   └── FluidGridFrontend.java       — Atmospheric Centrifuge dedicated frontend
│   ├── compat/                          # Upstream compatibility layer
│   │   ├── GTVersionCompat.java         — GT5U beta-1/beta-2 version difference compat
│   │   ├── SteamCoolingSupport.java     — Cooling product push helper
│   │   ├── ICoolingHatchHolder.java     — Cooling hatch list access interface (for Mixin use)
│   │   └── GTSRHatchFluidAccess.java    — Hatch fluid access helper
│   ├── util/
│   │   └── CasingTierTextureHelper.java — Casing tier texture helper
│   ├── IAutoInputHatch.java             — Auto-input interface (for Mixin use)
│   └── IShiftRightClickDecalcifiable.java — Decalcify interaction interface (for Mixin use)
│
├── common/
│   ├── api/enums/
│   │   ├── GTSRHatchElement.java        — Hatch element enum
│   │   ├── GTSRItemList.java            — Unified item index enum
│   │   └── MetaTileEntityID.java        — MTE ID enum (BASE=14700 / BASE_OLD=14620)
│   │
│   ├── items/                           # Item implementations (10)
│   │   ├── AmmoniaCatalyst.java         — Ammonia catalyst x7 variants
│   │   ├── CriticalSteamEntangledSingularity.java — Critical entangled singularity
│   │   ├── GeothermalOverheatChip.java  — Geothermal boiler overheat chip
│   │   ├── HubSingularityChip.java      — Hub singularity upgrade chip
│   │   ├── HubTerminal.java             — Hub terminal
│   │   ├── RareGasSeparationChip.java   — Rare gas separation chip
│   │   ├── ReinforcedHubSingularityChip.java — Reinforced hub chip
│   │   ├── SteamEntangledSingularity.java — Steam entangled singularity
│   │   ├── SteamTurbineCycleOverlimitChip.java — Turbine cycle overlimit chip
│   │   └── VeinPyrolyzerChip.java       — Vein pyrolyzer chip T1/T2/T3
│   │
│   ├── machine/                         # Machine implementations (22 multiblocks + 2 single-block nodes + 3 [OLD])
│   │   ├── [7 MTESteamMultiBlockBase-system machines]
│   │   ├── [11 MTEEnhancedMultiBlockBase-system machines]
│   │   ├── [4 MTESingularityMachineBase-system machines] — CMA/CSC/DSM/SSE
│   │   ├── [3 [OLD] legacy-ID machines] — SSC/LSOA/VoidCSB structure-reset retention
│   │   ├── MTESingularityMinerNode.java — Singularity Miner Node
│   │   └── MTESingularityDrillingNode.java — Singularity Drilling Node
│   │
│   ├── machine/base/                    # Machine base classes and hatches
│   │   ├── IHubArray.java              — Hub interface
│   │   ├── MTESingularityMachineBase.java — Singularity machine abstract base (new in v1.10.x)
│   │   ├── MTEFilteredCacheNode.java    — Filtered cache node abstract base
│   │   ├── MTERemoteWorkerNode.java     — Remote worker node abstract base
│   │   ├── MTESteamStorageUnit.java     — Storage unit abstract base
│   │   ├── MTELegacyConverter.java      — Legacy ID placeholder converter (40 instances, converts on first tick)
│   │   ├── [4 CacheNode implementations] — Steam/Reinforced/Overpressure/Water
│   │   ├── [14 hatches]                 — Input/Output/Generic/Cooling/Pressure/Hub/Distilled/MegaAir series
│   │   ├── [3 StorageUnit implementations] — Hub/ReinforcedHub/OverpressureHub
│   │   └── VoidMinerUtilityShim.java    — Void miner compat shim
│   │
│   ├── blocks/                          # Runaway singularity block and TE
│   │   ├── BlockRunawaySingularity.java — Runaway singularity block
│   │   ├── TileRunawaySingularity.java  — Runaway singularity tile entity
│   │   ├── ItemBlockRunawaySingularity.java — Block item
│   │   └── GTSRSingularityFX.java       — Singularity FX (self-contained textures since v1.10.56)
│   │
│   ├── fx/                              # Particle FX engine (GTSRFXEngine)
│   │   └── GTSRArcFX / GTSRBeamFX / GTSRGlowFX / GTSRFXParticle / GTSRFXVec
│   │
│   ├── gui/                             # Machine GUIs and config GUI factories
│   │   ├── MTExxxGui.java               — Per-machine GUIs (incl. MTESingularityMachineGui base GUI)
│   │   └── AggregatorConfigGuiFactory / HubStatusGuiFactory etc.
│   │
│   ├── network/
│   │   └── GTSRFXNet.java               — FX network packet (server-side particle dispatch)
│   │
│   ├── tick/
│   │   └── SingularityClientFXHandler.java — Client singularity FX scheduling
│   │
│   ├── world/
│   │   └── WorldGenRunawaySingularity.java — Runaway singularity natural generation
│   │
│   ├── loot/
│   │   └── LootInjectionRunawaySingularity.java — Steam entangled singularity loot injection
│   │
│   ├── crossmod/                        # Cross-mod compatibility
│   │   ├── postea/PosteaCompat.java     — Postea legacy→new ID item mapping
│   │   └── waila/GTSRWailaCompat.java   — WAILA compatibility
│   │
│   ├── commands/
│   │   └── GTSRCommand.java             — Debug command
│   │
│   └── util/
│       ├── UndergroundOilHelper.java    — Underground oil helper
│       ├── HubTeleportUtil.java         — Hub cross-dimension teleport
│       ├── OreCrushedUtil.java          — Crushed ore output helper
│       ├── CriticalSingularityTexture.java — Critical singularity texture
│       ├── SingularityDropExplosion.java — Singularity drop explosion
│       └── UnitFormatUtil.java          — Unit formatting
│
├── config/
│   └── Config.java                      — metaIdOffset / gtnlEnhancement configuration
│
├── loader/                              # Registrars
│   ├── MachineLoader.java              — Machine registration (incl. 40 LegacyConverters + 3 [OLD])
│   ├── GTSRRecipeLoader.java           — Recipe registration
│   ├── ItemLoader.java                 — Item registration
│   └── BlockLoader.java                — Block registration
│
├── main/
│   ├── GTSteamReborn.java              — @Mod main class
│   ├── CommonProxy.java                — Common proxy
│   └── ClientProxy.java                — Client proxy
│
├── mixin/                               # 11 Mixin classes
│   ├── MTESteamMultiBaseMixin.java
│   ├── MTEHatchCustomFluidBaseMixin.java
│   ├── MTEHatchInputMixin.java
│   ├── MTEHatchInputBusMixin.java
│   ├── MTEHatchSteamBusInputMixin.java
│   ├── MTEHatchSteamBusOutputMixin.java
│   ├── MTERockBreakerRecipeBuilderMixin.java
│   ├── SteamHatchElementOutputBusMixin.java
│   ├── CommonMetaTileEntityMixin.java
│   ├── BaseMetaTileEntityMixin.java
│   ├── GTSRMixinPlugin.java             — Mixin config plugin (GTNL load probing)
│   └── gtnl/
│       └── SteamMultiMachineBaseGTNLMixin.java — GTNL steam machine compat (@Pseudo)
│
└── register/                            # Registration management
    ├── CreativeTabManager.java          — Creative mode tab
    ├── IItemContainer.java              — Item container interface
    └── TextureManager.java              — Texture manager
```

---

## 3. Core Base Class Hierarchy

The 22 multiblock machines of GTSR fall into three major systems, inheriting from different base classes.

### A. MTESteamMultiBlockBase System (7 machines) — Dual-tier Steam Multiblock

Inherits from GT++'s `MTESteamMultiBlockBase<T>` (package: `gtPlusPlus.xmod.gregtech.api.metatileentity.implementations.base`), supports Bronze/Steel dual-tier steam overclock. Cooling hatch support and superheated steam acceleration are injected via [MTESteamMultiBaseMixin](Mixin-Mechanics_EN) (all @Inject, 0 @Overwrite).

```
MTESteamMultiBlockBase<T> (GT++)
│  [Mixin injection] MTESteamMultiBaseMixin (14 @Inject, with gtsr$isGTNLMachine() guard)
│    - onRunningTick(): steam consumption + cooling product push
│    - getAllSteamStacks(): supports superheated steam detection
│    - depleteInput(): steam/superheated steam dual-channel consumption
│    - addToMachineList(): cooling hatch auto-recognition + steam bus dual registration
│
├── MTECrustSteamBorer           Crust Steam Borer (CSB)
├── MTESteamFluidDrill           Steam Fluid Drill (SFD)
├── MTEVeinSteamPyrolyzer        Vein Steam Pyrolyzer (VSP)
├── MTELargeSteamFurnace         Large Steam Furnace (LSF)
├── MTEAirCompressor             Air Compressor (AC)
├── MTEAtmosphericCentrifuge     Atmospheric Centrifuge (ATC)
└── MTESingularityDrillingHub    Singularity Drilling Hub (SDH) [implements IHubArray]
```

| Item | Value |
|---|---|
| Steam Consumption Formula | `aSteamVal = (-lEUt × 10000) / max(1000, mEfficiency)` |
| Superheated Steam Acceleration | Consumes 4x steam, processing time ÷4 (i.e., 4x speed) |
| Cooling Products (superheated) | Pushed to pressure cooling hatch (1:1 ratio) |
| Cooling Products (normal) | Accumulated then produces cooling water (160 steam : 1 water) |

### B. MTEEnhancedMultiBlockBase System (11 machines) — Enhanced Multiblock

Inherits from GTNH's `MTEEnhancedMultiBlockBase<T>`, supports Steel-tier/multi-tier overclock, does not use the steam consumption mechanism (unless specifically noted).

```
MTEEnhancedMultiBlockBase<T> (GTNH)
│
├── MTESteamHubArray            Steam Hub Array (SHA) [implements IHubArray]
├── MTEWaterHubArray            Water Hub Array (WHA) [implements IHubArray]
├── MTELargeCokeOven            Large Coke Oven (LCO)
├── MTESiemensMartinFurnace     Siemens-Martin Furnace (SMF)
├── MTELargeGeothermalSteamBoiler Large Geothermal Steam Boiler (LGB)
├── MTEMegaSteamTurbineArray    Mega Steam Turbine Array (MSTA)
├── MTELargeSolarOverpressureArray Large Solar Overpressure Array (LSOA)
├── MTEKineticProcessingArray   Kinetic Processing Array (KPA)
├── MTEGearSteamCompressor      Gear Steam Compressor (GSC)
├── MTEAmmoniaPlant             Ammonia Plant (AP)
└── MTEReinforcedBrickBlastFurnace Reinforced Brick Blast Furnace (RBBF)
```

### C. MTESingularityMachineBase System (4 machines) — Singularity Machines (new in v1.10.x)

Inherits from GTSR's own `MTESingularityMachineBase` (`common/machine/base/`, itself extending `MTEEnhancedMultiBlockBase`), handling steam/dense/critical steam and singularity interactions. Three of them (CSC/DSM/SSE) occupy singularity ID segment 200-202; CMA reuses the former Singularity Crust Steam Borer ID slot (relative 102).

```
MTESingularityMachineBase<T> (GTSR, extends MTEEnhancedMultiBlockBase)
│
├── MTECrustMatterAggregator       Crust Matter Aggregator (CMA)
├── MTECriticalSingularityCompressor Critical Entangled Singularity Stabilizer (CSC)
├── MTEDenseStateManipulator       Dense State Steam Manipulator (DSM)
└── MTESteamSingularityEntangler   Steam Singularity Entangler (SSE)
```

### Single-block Node System (6)

```
MetaTileEntity (GregTech)
├── MTERemoteWorkerNode (abstract) [implements IAddUIWidgets]
│   ├── MTESingularityMinerNode      Singularity Miner Node
│   └── MTESingularityDrillingNode   Singularity Drilling Node
│
└── MTEDigitalTankBase (GregTech)
    └── MTEFilteredCacheNode (abstract)
        ├── MTESteamCacheNode          Steam Cache Node
        ├── MTEReinforcedSteamCacheNode Reinforced Steam Cache Node
        ├── MTEOverpressureSteamCacheNode Overpressure Steam Cache Node
        └── MTEWaterCacheNode          Water Cache Node
```

---

## 4. Machine List (22)

The table below lists all 22 multiblock machines, including Chinese name, English name, abbreviation, base class, and tier count.

| # | Class | Chinese Name | English Name | Abbr. | Base Class | Tiers |
|---|---|---|---|---|---|---|
| 1 | MTESteamHubArray | 蒸汽枢纽阵列 | Steam Hub Array | SHA | Enhanced | 3 |
| 2 | MTEWaterHubArray | 蓄水枢纽阵列 | Water Hub Array | WHA | Enhanced | 2 |
| 3 | MTESingularityDrillingHub | 奇点钻井枢纽 | Singularity Drilling Hub | SDH | SteamMultiBase | 1 |
| 4 | MTELargeCokeOven | 大型焦炉 | Large Coke Oven | LCO | Enhanced | 2 |
| 5 | MTESiemensMartinFurnace | 平炉 | Siemens-Martin Furnace | SMF | Enhanced | 1 |
| 6 | MTELargeGeothermalSteamBoiler | 大型地热蒸汽锅炉 | Large Geothermal Steam Boiler | LGB | Enhanced | 2 |
| 7 | MTEMegaSteamTurbineArray | 巨型蒸汽轮机机组 | Mega Steam Turbine Array | MSTA | Enhanced | 12 |
| 8 | MTELargeSolarOverpressureArray | 大型太阳能超压阵列 | Large Solar Overpressure Array | LSOA | Enhanced | 3 |
| 9 | MTEKineticProcessingArray | 动力加工阵列 | Kinetic Processing Array | KPA | Enhanced | 12 |
| 10 | MTEGearSteamCompressor | 自驱式机械蒸汽压缩机 | Gear Steam Compressor | GSC | Enhanced | 2 |
| 11 | MTEAmmoniaPlant | 制氨工厂 | Ammonia Plant | AP | Enhanced | 1 |
| 12 | MTEReinforcedBrickBlastFurnace | 加固砖高炉 | Reinforced Brick Blast Furnace | RBBF | Enhanced | 1 |
| 13 | MTESteamFluidDrill | 蒸汽流体钻井 | Steam Fluid Drill | SFD | SteamMultiBase | 2 |
| 14 | MTECrustSteamBorer | 地壳蒸汽掘进机 | Crust Steam Borer | CSB | SteamMultiBase | 2 |
| 15 | MTECrustMatterAggregator | 地壳物质聚合器 | Crust Matter Aggregator | CMA | SingularityMachineBase | 1 |
| 16 | MTEVeinSteamPyrolyzer | 地脉蒸汽热解机 | Vein Steam Pyrolyzer | VSP | SteamMultiBase | 2 |
| 17 | MTELargeSteamFurnace | 大型蒸汽熔炉 | Large Steam Furnace | LSF | SteamMultiBase | 2 |
| 18 | MTEAirCompressor | 空气压缩机 | Air Compressor | AC | SteamMultiBase | 2 |
| 19 | MTEAtmosphericCentrifuge | 空气离心机 | Atmospheric Centrifuge | ATC | SteamMultiBase | 2 |
| 20 | MTECriticalSingularityCompressor | 临界纠缠奇点稳定装置 | Critical Entangled Singularity Stabilizer | CSC | SingularityMachineBase | 2 |
| 21 | MTEDenseStateManipulator | 致密态蒸汽操控装置 | Dense State Steam Manipulator | DSM | SingularityMachineBase | 2 |
| 22 | MTESteamSingularityEntangler | 蒸汽奇点纠缠装置 | Steam Singularity Entangler | SSE | SingularityMachineBase | 1 |

> **Statistics:** Enhanced system 11 machines + SteamMultiBase system 7 machines + SingularityMachineBase system 4 machines = 22 multiblock machines. Additionally, 4 cache nodes + 2 remote worker nodes = 6 single-block nodes.
>
> **Deprecated:** The Steam Singularity Compressor (SSC, legacy relative ID 5) is now occupied by the `[OLD]` machine `MTESteamSingularityCompressorOLD` (serving only legacy-save structure resets; no conversion, no new registration). Its singularity-compression role is taken over by SSE/CSC.

---

## 5. RecipeMap List (11)

GTSR defines 11 custom RecipeMaps, all declared in `com.miaokatze.gtsr.api.recipe.GTSRRecipeMaps`.

| # | Field Name | unlocalizedName | maxIO (item in/out, fluid in/out) | Associated Machine |
|---|---|---|---|---|
| 1 | largeCokeOvenRecipes | `gtsr.recipe.large_coke_oven` | 1/1, 0/1 | Large Coke Oven |
| 2 | siemensMartinRecipes | `gtsr.recipe.siemens_martin_furnace` | 2/2, 0/0 | Siemens-Martin Furnace |
| 3 | ammoniaPlantRecipes | `gtsr.recipe.ammonia_plant` | 0/2, 2/1 | Ammonia Plant |
| 4 | airCompressorRecipes | `gtsr.recipe.air_compressor` | 0/0, 1/1 | Air Compressor |
| 5 | atmosphericCentrifugeRecipes | `gtsr.recipe.atmospheric_centrifuge` | 0/0, 1/9 | Atmospheric Centrifuge |
| 6 | geothermalSteamBoilerRecipes | `gtsr.recipe.geothermal_steam_boiler` | 0/12, 1/0 | Large Geothermal Steam Boiler |
| 7 | steamFluidDrillRecipes | `gtsr.recipe.steam_fluid_drill` | 0/0, 0/1 | Steam Fluid Drill |
| 8 | steamSingularityEntanglerRecipes | `gtsr.recipe.steam_singularity_entangler` | 0/1, 1/0 | Steam Singularity Entangler (NEI showcase pseudo-table) |
| 9 | criticalSingularityCompressorRecipes | `gtsr.recipe.critical_singularity_compressor` | 0/1, 1/0 | Critical Entangled Singularity Stabilizer (NEI showcase pseudo-table) |
| 10 | denseStateManipulatorRecipes | `gtsr.recipe.dense_state_manipulator` | 0/0, 1/1 | Dense State Steam Manipulator |
| 11 | gearSteamCompressorRecipes | `gtsr.recipe.gear_steam_compressor` | 0/0, 1/2 | Gear Steam Compressor |

> **Note:** `atmosphericCentrifugeRecipes` uses a custom Frontend `FluidGridFrontend`. `airCompressorRecipes`, `geothermalSteamBoilerRecipes`, `steamFluidDrillRecipes`, `steamSingularityEntanglerRecipes`, and `criticalSingularityCompressorRecipes` have custom NEI special info formatters. The three singularity-machine RecipeMaps (SSE/CSC/DSM) are showcase pseudo-tables.

---

## 6. Mixin List (11)

GTSR injects enhanced behavior into GT5U, GT++, and GTNL through 11 Mixin classes. See the [Mixin Mechanics](Mixin-Mechanics_EN) page for detailed descriptions.

| # | Mixin Class | Target Class | Purpose | Details |
|---|---|---|---|---|
| 1 | MTESteamMultiBaseMixin | `MTESteamMultiBlockBase` (GT++) | Steam multiblock core enhancement (14 @Inject) | [View](Mixin-Mechanics_EN) |
| 2 | MTEHatchCustomFluidBaseMixin | `MTEHatchCustomFluidBase` | Fluid hatch steam compat + auto-input | [View](Mixin-Mechanics_EN) |
| 3 | MTEHatchInputMixin | `MTEHatchInput` | Input hatch 4-state switching | [View](Mixin-Mechanics_EN) |
| 4 | MTEHatchInputBusMixin | `MTEHatchInputBus` | Input bus 4-state switching | [View](Mixin-Mechanics_EN) |
| 5 | MTEHatchSteamBusInputMixin | `MTEHatchSteamBusInput` | Steam input bus auto-output | [View](Mixin-Mechanics_EN) |
| 6 | MTEHatchSteamBusOutputMixin | `MTEHatchSteamBusOutput` | Steam output bus auto-output | [View](Mixin-Mechanics_EN) |
| 7 | MTERockBreakerRecipeBuilderMixin | `MTERockBreaker$RockBreakerRecipe$Builder` | Glowstone dust non-consumable | [View](Mixin-Mechanics_EN) |
| 8 | SteamHatchElementOutputBusMixin | `MTESteamMultiBlockBase$SteamHatchElement$2` | HatchElement extension | [View](Mixin-Mechanics_EN) |
| 9 | CommonMetaTileEntityMixin | `CommonMetaTileEntity` | Unified auto-input scheduling | [View](Mixin-Mechanics_EN) |
| 10 | BaseMetaTileEntityMixin | `BaseMetaTileEntity` | Empty-hand sneak right-click decalcify | [View](Mixin-Mechanics_EN) |
| 11 | SteamMultiMachineBaseGTNLMixin | `com.science.gtnl...SteamMultiMachineBase` (@Pseudo) | GTNL steam machine superheated acceleration + cooling product push | [View](Mixin-Mechanics_EN) |

---

## 7. Hub-Node System Architecture

The Hub-Node system is GTSR's core innovation, enabling cross-chunk and even cross-dimensional fluid transfer and remote work. For detailed usage, see [Hub-Node System Complete Guide](Hub-System_EN).

### IHubArray Interface

Three hub classes implement this interface, defining the interaction protocol between hubs and nodes:

```java
public interface IHubArray {
    int receiveFluid(FluidStack fluid, boolean doFill);
    FluidStack extractFluid(int amount, boolean doDrain);
    void registerCacheNode(int x, int y, int z, int dim, boolean isOutputMode);
    void unregisterCacheNode(int x, int y, int z, int dim);
    void updateCacheNodeMode(int x, int y, int z, int dim, boolean isOutputMode);
    boolean acceptsNodeType(String type);
}
```

| Implementation Class | Accepted Node Type | Cross-dimensional |
|---|---|---|
| MTESteamHubArray | `steam` | ✔️ Supported |
| MTEWaterHubArray | `water` | ❌ Same dimension only |
| MTESingularityDrillingHub | `singularity` | ✔️ Supported |

### Node System

| Base Class | Description |
|---|---|
| MTEFilteredCacheNode | Filtered cache node base class, extends MTEDigitalTankBase, supports fluid locking/auto-output/overflow voiding |
| MTERemoteWorkerNode | Remote worker node base class, binds to hub via gtsr.hubPos NBT, WORK_CYCLE=20 (1 second) |

---

## 8. Development Interfaces

### Main Public Classes

| Class | Description |
|---|---|
| `GTSRRecipeMaps` | Public static fields for 11 RecipeMaps, can be referenced by other mods |
| `GTSRItemList` | Unified item index enum, get item stacks via `.get(amount)` |
| `MetaTileEntityID` | MTE ID enum, BASE=14700 + Config.metaIdOffset (legacy BASE_OLD=14620) |
| `IHubArray` | Hub interface, defines hub-node interaction protocol |
| `IAutoInputHatch` | Auto-input interface, scheduled by CommonMetaTileEntityMixin |
| `IShiftRightClickDecalcifiable` | Decalcify interaction interface, dispatched by BaseMetaTileEntityMixin |

### RecipeMap Registration Interface

```java
// Reference GTSR's RecipeMap (available to other mods)
import static com.miaokatze.gtsr.api.recipe.GTSRRecipeMaps.largeCokeOvenRecipes;

GTValues.RA.stdBuilder()
    .itemInputs(...)
    .itemOutputs(...)
    .duration(100)
    .eut(0)
    .addTo(largeCokeOvenRecipes);
```

### Item Reference Interface

```java
// Reference GTSR items
import com.miaokatze.gtsr.common.api.enums.GTSRItemList;

ItemStack singularity = GTSRItemList.SteamEntangledSingularity.get(1);
```

### NBT Key Naming Convention

All GTSR custom NBT keys use the `gtsr.` prefix:

| NBT Key | Type | Usage |
|---|---|---|
| `gtsr.hubPos` | NBTTagCompound | Hub binding coordinates (x/y/z/dim/type/output) |
| `gtsr.singularity_consumed` | boolean | Singularity consumption marker (persistent, not cleared on unbind) |
| `gtsr.accumulatedSteam` | int | Accumulated steam count (160:1 conversion to cooling water) |
| `gtsr$autoInput` | boolean | Auto-input switch state (various hatches) |

---

## 9. Appendix

### MTE ID Allocation Table (V2 migration complete)

New segment `BASE = 14700 + Config.metaIdOffset` (default 0); legacy anchor `BASE_OLD = 14620`, both share the same offset. The legacy segment is occupied by **40 `MTELegacyConverter`** placeholders (converting old machines to new-ID machines on first tick), plus **3 `[OLD]` machines** (`MTESteamSingularityCompressorOLD` / `MTEVoidCrustSteamBorerOLD` / `MTELargeSolarOverpressureArrayOLD`) that keep their legacy IDs for structure resets (legacy saves are not converted).

| ID Segment | Relative IDs | Category |
|---|---|---|
| Single-block node segment | 0-5 | 6 nodes (4 cache nodes Steam/Reinforced/Overpressure/Water + 2 remote worker nodes Miner/Drilling) |
| Hub segment | 50-52 | Steam Hub Array, Water Hub Array, Singularity Drilling Hub |
| Steam base-class segment | 100-108 | 9 machines (SFD/CSB/CMA(occupies slot 102)/VSP/LSF/AC/ATC/LGB/LSOA) |
| Working machine segment | 150-156 | 7 machines (MSTA/KPA/LCO/SMF/AP/GSC/RBBF) |
| Critical segment | 200-202 | 3 singularity machines (CSC/DSM/SSE) |
| Hatch segment | 250-266 | 17 hatches and storage units (Steam/Hub/Pressure/Cooling/MegaAir/Distilled/OverpressureTurbine/StorageUnit series) |

> ℹ️ **Migration note:** Legacy relative IDs are only used for legacy-ID placeholder registration (`LEGACY_TO_NEW_MAP` old→new mapping table, used by Postea ItemStackReplacementManager and migration logic); the three structure-reset machines (SSC slot, LSOA slot, VoidCSB slot) are not mapped and not converted. Legacy-ID registration will be removed in the next major version.

### Version Correspondence Table

| GTSR Version | GTNH Version | GT5U Version | Key Changes |
|---|---|---|---|
| v1.10.57 | 2.9.0 beta-2 | 5.09.54.20 | Fortune clamping made immediate + fortune tooltip simplification + aggregator tooltip correction |
| v1.10.56 | 2.9.0 beta-2 | 5.09.54.20 | Runaway singularity block textures self-contained (no GT5U external TRANSPARENT dependency) |
| v1.10.55 | 2.9.0 beta-2 | 5.09.54.20 | Aggregator beta-1 steam-swallow fix + directed dimension unlock + config persistence |
| v1.10.53 | 2.9.0 beta-2 | 5.09.54.20 | MSTA/KPA tier-11 structure block swap (Mining Black Plutonium + Infinity) |
| v1.10.50 | 2.9.0 beta-2 | 5.09.54.20 | Aggregator heat removal & directed-mode fix + solar/geothermal overpressure modes |
| v1.10.33 | 2.9.0 beta-2 | 5.09.54.20 | Singularity Crust Steam Borer fully renamed/refactored into Crust Matter Aggregator (CMA) |
| v1.10.28 | 2.9.0 beta-2 | 5.09.54.20 | Steam-system machine overhaul: SSE/CSC/DSM debut (new structures + runaway singularity) |
| v1.10.24 | 2.9.0 beta-2 | 5.09.54.20 | Steam Singularity Entangler (Entangler) new structure + full rename |
| v1.9.34 | 2.9.0 beta-2 | 5.09.54.20 | Hub Array enhancement: 30-layer stacking, storage unit capacity x20, output hatch flow x10 |
| v1.9.27 | 2.9.0 beta-2 | 5.09.54.20 | Hub-Node cross-dimension support (UI/teleport/drilling power control) |
| v1.8.0 | 2.9.0 beta-2 | 5.09.54.20 | Package structure & registrar refactor (44 files, StandardMachineRegistrar removed) |
| v1.7.15 | 2.9.0 beta-2 | 5.09.54.20 | Reinforced glass fix |
| v1.7.14 | 2.9.0 beta-2 | 5.09.54.20 | glow overlay crash fix |
| v1.7.13 | 2.9.0 beta-2 | 5.09.54.20 | beta-2 adaptation + overworld bug fix |
| v1.7.12 | 2.9.0 beta-1 | 5.09.52.594 | NEI casing-first unified fix |
| v1.6.0 | 2.8.4 | 5.09.51.482 | Legacy compatibility |

### Build Information

- **Build commands:** `./gradlew.bat spotlessApply` (formatting, required) + `./gradlew.bat build`
- **Output directory:** `build/libs/`
- **Expected artifacts:** `GTSteamReborn-xxx.jar`, `-sources.jar`, `-dev.jar`
- **Spotless:** Format checking is a build prerequisite; failure will cause build to fail

### Related Links

- [Machines Overview](Machines-Overview_EN)
- [Hub-Node System Complete Guide](Hub-System_EN)
- [Recipes System](Recipes_EN)
- [Mixin Mechanics Details](Mixin-Mechanics_EN)

---

> **Last verified version:** v1.10.57 | **Verification date:** 2026-08-11
