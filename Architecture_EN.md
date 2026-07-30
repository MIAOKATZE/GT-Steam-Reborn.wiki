# Architecture Overview

This page provides an architecture overview of the GTSR project, for agents or developers to quickly preview the project structure, package organization, class inheritance hierarchy, and core interfaces. All data is verified against source code.

> ℹ️ **Data declaration:** Data on this page is verified from `MetaTileEntityID.java`, `GTSRRecipeMaps.java`, and 9 source files under the `mixin/` directory. Where conflicts with sum documents exist, source code takes precedence.

## Table of Contents

1. [Project Architecture Overview](#1-project-architecture-overview)
2. [Source Package Structure](#2-source-package-structure)
3. [Core Base Class Hierarchy](#3-core-base-class-hierarchy)
4. [Machine List (20)](#4-machine-list-20)
5. [RecipeMap List (9)](#5-recipemap-list-9)
6. [Mixin List (9)](#6-mixin-list-9)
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
| MTE ID Base | `BASE = 14620 + Config.metaIdOffset` (default offset 0) |
| Java Version | Java 17 → 8 (jvmDowngrader), source uses modern syntax, compiles to J8 bytecode |
| MC Version | Minecraft 1.7.10 / Forge 10.13.4.1614 |
| Build System | Gradle + GTNH Convention Plugin (`com.gtnewhorizons.gtnhconvention`) |
| Mixin | SpongePowered Mixin (GTNH branch, 9 Mixin classes) |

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
│   │   ├── GTSRRecipeMaps.java          — 9 RecipeMap definitions
│   │   └── FluidGridFrontend.java       — Atmospheric Centrifuge dedicated frontend
│   └── IAutoInputHatch.java             — Auto-input interface (for Mixin use)
│
├── common/
│   ├── api/enums/
│   │   ├── GTSRItemList.java            — Unified item index enum
│   │   └── MetaTileEntityID.java        — MTE ID enum (BASE=14620)
│   │
│   ├── items/                           # Item implementations
│   │   ├── AmmoniaCatalyst.java         — Ammonia catalyst x7 variants
│   │   ├── GeothermalOverheatChip.java  — Geothermal boiler overheat chip
│   │   ├── HubSingularityChip.java      — Hub singularity upgrade chip
│   │   ├── RareGasSeparationChip.java   — Rare gas separation chip
│   │   ├── SteamEntangledSingularity.java — Steam entangled singularity
│   │   └── VeinPyrolyzerChip.java       — Vein pyrolyzer chip T1/T2/T3
│   │
│   ├── machine/                         # Machine implementations (20 multiblocks + 2 single-block nodes)
│   │   ├── [9 SteamMultiBlockBase-system machines]
│   │   ├── [11 EnhancedMultiBlockBase-system machines]
│   │   ├── MTESingularityMinerNode.java — Singularity Miner Node
│   │   └── MTESingularityDrillingNode.java — Singularity Drilling Node
│   │
│   ├── machine/base/                    # Machine base classes and hatches
│   │   ├── IHubArray.java              — Hub interface
│   │   ├── MTEFilteredCacheNode.java    — Filtered cache node abstract base
│   │   ├── MTERemoteWorkerNode.java     — Remote worker node abstract base
│   │   ├── MTESteamStorageUnit.java     — Storage unit abstract base
│   │   ├── [3 CacheNode implementations] — Steam/Reinforced/Water
│   │   ├── [7 steam Hatches]            — Input/Output/Generic/Cooling/Pressure series
│   │   ├── [4 Hub dedicated Hatches]    — Steam/Water Hub Input/Output
│   │   └── [2 StorageUnit implementations] — Hub/ReinforcedHub
│   │
│   └── util/
│       └── UndergroundOilHelper.java    — Underground oil helper
│
├── config/
│   └── Config.java                      — metaIdOffset configuration
│
├── loader/                              # Registrars
│   ├── MachineLoader.java              — Machine registration
│   ├── GTSRRecipeLoader.java           — Recipe registration
│   └── ItemLoader.java                 — Item registration
│
├── main/
│   ├── GTSteamReborn.java              — @Mod main class
│   ├── CommonProxy.java                — Common proxy
│   └── ClientProxy.java                — Client proxy
│
├── mixin/                               # 9 Mixin classes
│   ├── MTESteamMultiBaseMixin.java
│   ├── MTEHatchCustomFluidBaseMixin.java
│   ├── MTEHatchInputMixin.java
│   ├── MTEHatchInputBusMixin.java
│   ├── MTEHatchSteamBusInputMixin.java
│   ├── MTEHatchSteamBusOutputMixin.java
│   ├── MTERockBreakerRecipeBuilderMixin.java
│   ├── SteamHatchElementOutputBusMixin.java
│   └── CommonMetaTileEntityMixin.java
│
└── register/                            # Registration management
    ├── CreativeTabManager.java          — Creative mode tab
    ├── ItemRegistrar.java               — Item registrar
    ├── MachineRegistrar.java            — Machine registrar base class
    ├── MultiblockMachineRegistrar.java  — Multiblock machine registrar
    ├── RegistrationManager.java         — Registration manager
    └── TextureManager.java              — Texture manager
```

---

## 3. Core Base Class Hierarchy

The 20 multiblock machines of GTSR fall into two major systems, inheriting from different base classes.

### A. MTESteamMultiBlockBase System (9 machines) — Dual-tier Steam Multiblock

Inherits from GT5U v2.9.0 native `MTESteamMultiBlockBase<T>` (older version was GT++ `MTESteamMultiBase`), supports Bronze/Steel dual-tier steam overclock. Cooling hatch support and superheated steam acceleration are injected via [MTESteamMultiBaseMixin](Mixin-Mechanics_EN).

```
MTESteamMultiBlockBase<T> (GT5U v2.9.0)
│  [Mixin injection] MTESteamMultiBaseMixin
│    - onRunningTick(): steam consumption + cooling product push
│    - getAllSteamStacks(): supports superheated steam detection
│    - depleteInput(): steam/superheated steam dual-channel consumption
│    - addToMachineList(): cooling hatch auto-recognition + steam bus dual registration
│
├── MTECrustSteamBorer           Crust Steam Borer (CSB)
├── MTEVoidCrustSteamBorer       Singularity Crust Steam Borer (SCSB)
├── MTESteamFluidDrill           Steam Fluid Drill (SFD)
├── MTEVeinSteamPyrolyzer        Vein Steam Pyrolyzer (VSP)
├── MTELargeSteamFurnace         Large Steam Furnace (LSF)
├── MTEAirCompressor             Air Compressor (AC)
├── MTEAtmosphericCentrifuge     Atmospheric Centrifuge (ATC)
├── MTESteamSingularityCompressor Steam Singularity Compressor (SSC)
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

### Single-block Node System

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

## 4. Machine List (20)

The table below lists all 20 multiblock machines, including Chinese name, English name, abbreviation, base class, and tier count.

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
| 12 | MTESteamFluidDrill | 蒸汽流体钻井 | Steam Fluid Drill | SFD | SteamMultiBase | 2 |
| 13 | MTECrustSteamBorer | 地壳蒸汽掘进机 | Crust Steam Borer | CSB | SteamMultiBase | 2 |
| 14 | MTEVoidCrustSteamBorer | 奇点地壳蒸汽掘进机 | Singularity Crust Steam Borer | SCSB | SteamMultiBase | 1 |
| 15 | MTEVeinSteamPyrolyzer | 地脉蒸汽热解机 | Vein Steam Pyrolyzer | VSP | SteamMultiBase | 2 |
| 16 | MTELargeSteamFurnace | 大型蒸汽熔炉 | Large Steam Furnace | LSF | SteamMultiBase | 2 |
| 17 | MTEAirCompressor | 空气压缩机 | Air Compressor | AC | SteamMultiBase | 2 |
| 18 | MTEAtmosphericCentrifuge | 空气离心机 | Atmospheric Centrifuge | ATC | SteamMultiBase | 2 |
| 19 | MTESteamSingularityCompressor | 蒸汽奇点压缩机 | Steam Singularity Compressor | SSC | SteamMultiBase | 1 |
| 20 | MTEReinforcedBrickBlastFurnace | 加固砖高炉 | Reinforced Brick Blast Furnace | RBBF | Enhanced | 1 |

> **Statistics:** Enhanced system 11 machines + SteamMultiBase system 9 machines = 20 multiblock machines. Additionally, 4 cache nodes + 2 remote worker nodes = 6 single-block nodes.

---

## 5. RecipeMap List (9)

GTSR defines 9 custom RecipeMaps, all declared in `com.miaokatze.gtsr.api.recipe.GTSRRecipeMaps`.

| # | Field Name | unlocalizedName | maxIO (item in/out, fluid in/out) | Associated Machine |
|---|---|---|---|---|
| 1 | largeCokeOvenRecipes | `gtsr.recipe.large_coke_oven` | 1/1, 0/1 | Large Coke Oven |
| 2 | siemensMartinRecipes | `gtsr.recipe.siemens_martin_furnace` | 2/2, 0/0 | Siemens-Martin Furnace |
| 3 | ammoniaPlantRecipes | `gtsr.recipe.ammonia_plant` | 0/2, 2/1 | Ammonia Plant |
| 4 | airCompressorRecipes | `gtsr.recipe.air_compressor` | 0/0, 1/1 | Air Compressor |
| 5 | atmosphericCentrifugeRecipes | `gtsr.recipe.atmospheric_centrifuge` | 0/0, 1/9 | Atmospheric Centrifuge |
| 6 | steamSingularityCompressorRecipes | `gtsr.recipe.steam_singularity_compressor` | 0/1, 1/0 | Steam Singularity Compressor |
| 7 | geothermalSteamBoilerRecipes | `gtsr.recipe.geothermal_steam_boiler` | 0/12, 1/0 | Large Geothermal Steam Boiler |
| 8 | steamFluidDrillRecipes | `gtsr.recipe.steam_fluid_drill` | 0/1, 1/0 | Steam Fluid Drill |
| 9 | gearSteamCompressorRecipes | `gtsr.recipe.gear_steam_compressor` | 0/0, 1/2 | Gear Steam Compressor |

> **Note:** `atmosphericCentrifugeRecipes` uses a custom Frontend `FluidGridFrontend`. `airCompressorRecipes`, `geothermalSteamBoilerRecipes`, and `steamFluidDrillRecipes` have custom NEI special info formatters.

---

## 6. Mixin List (9)

GTSR injects enhanced behavior into GT5U and GT++ through 9 Mixin classes. See the [Mixin Mechanics](Mixin-Mechanics_EN) page for detailed descriptions.

| # | Mixin Class | Target Class | Purpose | Details |
|---|---|---|---|---|
| 1 | MTESteamMultiBaseMixin | `MTESteamMultiBlockBase` | Steam multiblock core enhancement | [View](Mixin-Mechanics_EN) |
| 2 | MTEHatchCustomFluidBaseMixin | `MTEHatchCustomFluidBase` | Fluid hatch steam compat + auto-input | [View](Mixin-Mechanics_EN) |
| 3 | MTEHatchInputMixin | `MTEHatchInput` | Input hatch 4-state switching | [View](Mixin-Mechanics_EN) |
| 4 | MTEHatchInputBusMixin | `MTEHatchInputBus` | Input bus 4-state switching | [View](Mixin-Mechanics_EN) |
| 5 | MTEHatchSteamBusInputMixin | `MTEHatchSteamBusInput` | Steam input bus auto-output | [View](Mixin-Mechanics_EN) |
| 6 | MTEHatchSteamBusOutputMixin | `MTEHatchSteamBusOutput` | Steam output bus auto-output | [View](Mixin-Mechanics_EN) |
| 7 | MTERockBreakerRecipeBuilderMixin | `MTERockBreaker$RockBreakerRecipe$Builder` | Glowstone dust non-consumable | [View](Mixin-Mechanics_EN) |
| 8 | SteamHatchElementOutputBusMixin | `MTESteamMultiBlockBase$SteamHatchElement$2` | HatchElement extension | [View](Mixin-Mechanics_EN) |
| 9 | CommonMetaTileEntityMixin | `CommonMetaTileEntity` | Unified auto-input scheduling | [View](Mixin-Mechanics_EN) |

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
| `GTSRRecipeMaps` | Public static fields for 9 RecipeMaps, can be referenced by other mods |
| `GTSRItemList` | 43 unified item index enums, get item stacks via `.get(amount)` |
| `MetaTileEntityID` | MTE ID enum, BASE=14620 + Config.metaIdOffset |
| `IHubArray` | Hub interface, defines hub-node interaction protocol |
| `IAutoInputHatch` | Auto-input interface, scheduled by CommonMetaTileEntityMixin |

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

### MTE ID Allocation Table

BASE = 14620 + Config.metaIdOffset (default 0)

| ID Range | Offset | Category |
|---|---|---|
| 1-5 | +1~+5 | Single-block machines (3 cache nodes + water node + Steam Singularity Compressor) |
| 6-7 | +6~+7 | Storage hubs (SteamHubArray, WaterHubArray) |
| 8-14 | +8~+14 | Hub hatches and storage units |
| 15-18 | +15~+18 | Steam production + steam power generation + overpressure turbine hatch |
| 19-26 | +19~+26 | Working machines (8 steam machines + KPA) |
| 27-29 | +27~+29 | Special machines (drilling hub + 2 remote nodes) |
| 30-33 | +30~+33 | Atypical steam machines (coke oven + open-hearth furnace + ammonia plant + GSC) |
| 34-40 | +34~+40 | Hatches (steam input/output + pressure series + cooling series) |

### Version Correspondence Table

| GTSR Version | GTNH Version | GT5U Version | Key Changes |
|---|---|---|---|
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
