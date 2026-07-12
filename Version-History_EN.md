# Version History

This page records the complete evolution history of the GTSR mod from inception to the current version, including new features, modifications, and bug fixes for each version.

> ℹ️ **Data statement:** Data on this page is extracted from `plan/sum/07_sum_version_history.md` and cross-verified with README.md's compatibility table. Current stable version: **v1.7.15**.

## Table of Contents

1. [Version Overview](#1-version-overview)
2. [Founding Period (v0.0.1 ~ v0.0.7)](#2-founding-period-v001--v007)
3. [Expansion Period (v0.0.8 ~ v0.0.16)](#3-expansion-period-v008--v0016)
4. [Furnace Period (v0.1.0 ~ v0.1.7)](#4-furnace-period-v010--v017)
5. [Refactor Period (v0.2.0 ~ v0.7.0)](#5-refactor-period-v020--v070)
6. [1.0 Period (v1.0.0 ~ v1.0.13)](#6-10-period-v100--v1013)
7. [1.1 Period (v1.1.0 ~ v1.1.7)](#7-11-period-v110--v117)
8. [1.2 Period (v1.2.0 ~ v1.2.5)](#8-12-period-v120--v125)
9. [1.7 Period (v1.7.10 ~ v1.7.15)](#9-17-period-v1710--v1715)
10. [Upgrade Guide](#10-upgrade-guide)

---

## 1. Version Overview

### Current Stable Version

| Item | Value |
|---|---|
| Current version | v1.7.15 |
| Release date | 2026-07-10 |
| GTNH compatibility | 2.9.0 beta-2 (GT5U 5.09.54.20) |
| MODID | `gtsr` |

### Compatibility Table

| GTNH Version | GTSR Version | Maintenance |
|---|---|---|
| 2.9.0 beta-2 | 1.7.15+ | ✔️ Active |
| 2.9.0 beta-1 | 1.7.1+ | ❌ Discontinued |
| 2.8.4 | 1.6.0 | ❌ Discontinued |

### Version Phase Overview

| Phase | Version Range | Date Range | Core Theme |
|---|---|---|---|
| Founding | v0.0.1 ~ v0.0.7 | 05-03 ~ 05-04 | Cache nodes + Hub array + Steam fluid drill |
| Expansion | v0.0.8 ~ v0.0.16 | 05-05 ~ 05-11 | Mixin system + Cooling hatch + Solar + Texture fixes |
| Furnace | v0.1.0 ~ v0.1.7 | 05-12 ~ 05-14 | Large steam furnace + Geothermal boiler + Hub binding |
| Refactor | v0.2.0 ~ v0.7.0 | 05-19 ~ 05-22 | Registration refactor + Translation + Tooltip + GUI |
| 1.0 | v1.0.0 ~ v1.0.13 | 05-26 ~ 05-28 | 7 new machines + Recipe system + Hatch system |
| 1.1 | v1.1.0 ~ v1.1.7 | 05-28 ~ 05-30 | Tooltip/GUI overhaul + Cache node refactor |
| 1.2 | v1.2.0 ~ v1.2.5 | 05-31 ~ | Singularity consumption + Parameter fixes + Docs |
| 1.7 | v1.7.10 ~ v1.7.15 | 06 ~ 07 | NEI fixes + GTNH beta-2 adaptation + Glass fix |

---

## 2. Founding Period (v0.0.1 ~ v0.0.7)

### v0.0.1 — Steam Cache Node Initial Implementation

- **Added:** MTESteamCacheNode, 16M capacity, 1M L/s output
- **Inheritance:** MTEDigitalTankBase (not MTESuperTank, immune to carry penalty)
- **Steam filtering:** isFluidInputAllowed() + fill() dual filtering
- **Key decision:** Inherit MTEDigitalTankBase instead of MTESuperTank

### v0.0.2 — Registration System Refactor

- GTSGUItemList enum refactor
- MetaTileEntityID adjustment
- Unified translation keys `gt.blockmachines.gtsgu.*.name`

### v0.0.3 — Reinforced Steam Cache Node

- **Added:** MTEReinforcedSteamCacheNode, 64M capacity, steel casing
- Accepts all steam types (originally planned superheated only, changed to flexible design)

### v0.0.4 — Steam Hub Array Initial Implementation

- **Added:** MTESteamHubArray multiblock machine
- MTESteamHubInputHatch / MTESteamHubOutputHatch / Storage units
- Stackable structure (1-13 layers), theoretical max capacity 19.2B L

### v0.0.5 — Multiblock Structure Fix

- **Key fix:** 'S' element changed from `.build()` to `.buildAndChain(casing)`, fixing structure recognition failure
- Four-segment structure definition pattern (base/stack/stackHint/topHint)
- Controller position correction
- NEI variable height display

### v0.0.6 — UI-less Delegated Hatches & Optimizations

- Input/output hatch fill()/drain() delegated to controller
- Auto-output 2M L/s
- Override shouldDisplayCheckRecipeResult() to hide "No valid recipe"
- Translation system improvements

### v0.0.7 — Steam Fluid Drill

- **Added:** MTESteamFluidDrill, 3×3×3 structure
- Dual tier: Bronze (200-2000L/s water) / Steel (10-1000L/s distilled water)
- Efficiency increment mechanism

---

## 3. Expansion Period (v0.0.8 ~ v0.0.16)

### v0.0.8 — Mixin System + Drills + Pressure Hatch

- **New Mixin:** MTESteamMultiBaseMixin (@Overwrite getAllSteamStacks/depleteInput/onRunningTick)
- **Superheated steam mechanism:** consumption ×4, time ÷4
- **New machines:** MTECrustSteamBorer (Bronze void mining) + MTEVoidCrustSteamBorer (Steel cross-dimensional)
- **New hatch:** MTEHatchPressureSteamInput (512K capacity)
- VoidMinerUtilityShim (reflection compatibility)

### v0.0.10 — Efficiency & Steam Consumption Fix

- **Bug fix:** getMaxEfficiency must return 10000 (was 0, causing 10x steam consumption)
- lEUt unit is L/tick not L/s
- ofBlocksTiered Casing tier detection

### v0.0.11 — Large Steam Furnace + Steam Bus Mixins

- **New machine:** MTELargeSteamFurnace, 3×3×4, Bronze/Steel dual-tier, furnaceRecipes
- **New Mixin:** MTEHatchSteamBusOutputMixin (enable auto-output)
- **New Mixin:** MTEHatchSteamBusInputMixin (enable pipe extraction)
- **Key lessons:** transpose is [y][z]; @Shadow final deadlock; setAndRegister auto addItemToTab

### v0.0.12 — Solar Overpressure Array Framework

- **New machine:** MTELargeSolarOverpressureArray (735 lines)
- **New hatches:** MTESteamOutputHatchGeneric (8K) + MTEPressureSteamOutputHatch (1024K)
- Three-tier detection (Bronze/Steel/Nickel)
- Heat system + calcification mechanism

### v0.0.13 — Solar Amplifier Differentiation

- HP Solar Panel → +200% (cap 300%)
- Standard boiler → +100% (cap 200%)
- Output hatch texture first attempt (failed)

### v0.0.14 — Controller Working Texture Fix

- getTexture() uses mIsHeating state to determine overlay texture
- onValueUpdate()/getUpdateData() sync mIsHeating

### v0.0.15 — Output Hatch Texture Attempt (Failed, Rolled Back)

- Calling updateTexture() in constructor caused registration crash
- **Lesson:** Never trigger GT5U internal state update methods in constructors

### v0.0.16 — Output Hatch Texture Final Fix

- Java reflection to directly set MTEHatch private fields texturePage/textureIndex
- Bypass updateTexture() side effects
- **Key finding:** MTEHatch.getTexture() dual-branch logic

---

## 4. Furnace Period (v0.1.0 ~ v0.1.7)

### v0.1.1 — Geothermal Boiler Optimization + Solar i18n

- Steam output format changed to integer display
- Solar array GUI/tooltip fully translated (33 new lang entries)
- Overheat chip Tier 2 only
- Hatch auto-update casing texture

### v0.1.4 — Cooling Hatch fill Chain Fix + Cross-tick Water Accumulation

- pushCoolingSteam uses polymorphic canStoreFluid instead of super.fill
- gtsr$accumulatedSteam accumulator (low-power machines steam/160=0 issue)
- NBT persistence of accumulatedSteam
- GT distilled water replaces regular water
- Auto-output rate correction

### v0.1.5 ~ v0.1.7 — Hub Binding System

- IHubArray interface definition
- MTEFilteredCacheNode abstract base class (extends MTEDigitalTankBase)
- 3 CacheNode implementations
- Hub-node bind/unbind/mode switching
- Chip gating + debug functionality
- GUI improvements (chip display, unified white font)

---

## 5. Refactor Period (v0.2.0 ~ v0.7.0)

### v0.2.0 — Registration System Refactor

- GTSRItemList enum unified index
- MachineLoader grouped registration
- ItemLoader item registration

### v0.3.0 — Translation System Refactor

- Unified translation key naming convention `gtsr.tooltip.*` / `gtsr.gui.*` / `gtsr.binding.*`
- zh_CN.lang / en_US.lang bilingual sync

### v0.4.0 — Tooltip Dual-Track Architecture

- createTooltip() (multiblock machines) + addAdditionalTooltipInformation() (single-block)
- addStructureHint() runtime hints
- Color conventions (AQUA/YELLOW/GOLD/GREEN/RED/GRAY)

### v0.5.0 ~ v0.7.0 — GUI System

- drawTexts() + FakeSyncWidget real-time data sync
- DoubleSyncer/IntegerSyncer/LongSyncer
- ModularUI node GUI
- Solar de-calcification button

---

## 6. 1.0 Period (v1.0.0 ~ v1.0.13)

### v1.0.0 — 7 New Machines

- **New machine:** MTELargeCokeOven (Large Coke Oven)
- **New machine:** MTESiemensMartinFurnace (Siemens-Martin Furnace)
- **New machine:** MTELargeGeothermalSteamBoiler (Geothermal Boiler)
- **New machine:** MTEMegaSteamTurbineArray (Mega Steam Turbine Array)
- **New machine:** MTEAirCompressor (Air Compressor)
- **New machine:** MTEAtmosphericCentrifuge (Atmospheric Centrifuge)
- **New machine:** MTEGearSteamCompressor (Gear Steam Compressor)

### v1.0.4 ~ v1.0.6 — Hatch System Refinement

- MTESteamInputHatch (8K)
- MTESteamOutputHatch (128K)
- MTESteamCoolingHatch (64K)
- MTEPressureSteamCoolingHatch (1024K)
- Hub-specific hatches (4 types)

### v1.0.8 ~ v1.0.10 — Recipe System

- GTSRRecipeLoader complete recipe registration
- 6 RecipeMap definitions
- Chip/catalyst/node/hatch recipes
- Null safety mechanism

### v1.0.13 — Ammonia Plant

- **New machine:** MTEAmmoniaPlant
- 7 catalysts (Nickel→Quantum)
- Dual-fuel preheating mechanism

---

## 7. 1.1 Period (v1.1.0 ~ v1.1.7)

### v1.1.0 — Tooltip/GUI Overhaul

- All 19 machines' createTooltip() rewritten
- drawTexts() + FakeSyncWidget unified
- 80+ translation keys standardized
- Brand suffix GT-Steam-Reborn

### v1.1.7 — Cache Node Refactor + Singularity Drilling Hub

- MTERemoteWorkerNode abstract base class
- **New nodes:** MTESingularityMinerNode + MTESingularityDrillingNode
- **New machine:** MTESingularityDrillingHub
- Remote worker node GUI (status + depth + bedrock marker)
- **New machine:** MTEWaterHubArray + MTEWaterCacheNode (Water Hub Array)

---

## 8. 1.2 Period (v1.2.0 ~ v1.2.5)

### v1.2.0 — Steam Singularity Compressor

- **New machine:** MTESteamSingularityCompressor
- Heat accumulation mechanism (0.02%/recipe, 100% produces singularity)
- Shutdown decay (1200tick then 0.1%/tick)
- NEI pseudo-recipe (600M steam)

### v1.2.1 ~ v1.2.2 — Singularity Consumption Binding

- 3 hubs' onRightclick() add singularity consumption logic
- NBT `gtsr.singularity_consumed` persistent marker
- 5 node tooltips add singularity consumption hints
- 3 hub tooltips add hub_singularity_cost
- Translation keys: singularity_cost / hub_singularity_cost / no_singularity

### v1.2.3 ~ v1.2.4 — Parameter Corrections

- Steam input hatch capacity: 128K → 8K
- Steam output hatch capacity: 128K → 8K, output rate: 6400L/t → 400L/t
- Steam cooling hatch output rate: 4800L/t → 3200L/t
- Steam input hatch GUI fix: onRightclick returns super

### v1.2.5 — NEI/Tooltip Corrections

- Steam Singularity Compressor NEI pseudo-recipe steam amount: 64000 → 600,000,000
- 3 machines remove "(Bronze)" NEI suffix: getOverclockDescriber() returns null
  - MTEAirCompressor
  - MTEAtmosphericCentrifuge
  - MTESteamSingularityCompressor

---

## 9. 1.7 Period (v1.7.10 ~ v1.7.15)

### v1.7.10 — NEI Structure Display Unified Fix (Batch 1)

- Added mteBlacklist() to GTSRHatchElement enum, excluding specific hatch classes
- Added SteamCoolingHatch, PressureSteamCoolingHatch, PressureSteamInputHatch enum constants
- Introduced local IHatchElement enums for multiple machines, replacing bare .hatchClass(...)
- Removed redundant steam output bus .hatchClass(MTEHatchSteamBusOutput.class) adders

### v1.7.11 — NEI Structure Display Unified Fix (Batch 2 / Finalization)

- Replaced remaining .hatchIds(...) pressure steam input adders with .atLeast(GTSRHatchElement.PressureSteamInputHatch)
- 9 machines affected: MTESteamSingularityCompressor, MTECrustSteamBorer, MTEVoidCrustSteamBorer, MTESingularityDrillingHub, MTEAirCompressor, MTEAtmosphericCentrifuge, MTESteamFluidDrill, MTELargeSteamFurnace, MTEVeinSteamPyrolyzer
- Changed MTESteamHubArray/MTEWaterHubArray 'A'/'C' positions from buildAndChain(casing) to ofChain(hatchAdder.build(), casing)

### v1.7.12 — NEI Structure Display casing-first Unified Fix

- **Root cause reconfirmed:** HatchElementBuilder.build()'s spawnHint() unconditionally returns true and draws hint particles, ignoring mteBlacklist()
- Changed all 20 multiblock machines' ofChain(hatch..., casing) to ofChain(casing, hatch...)
- Comments unified as "casing-first: NEI projection renders casing first"
- v1.7.10~v1.7.11 local IHatchElement enums and mteBlacklist() retained

### v1.7.13 — GTNH 2.9.0 beta-2 Adaptation + Overworld Dimension Bug Fix

- **GTNH 2.9.0 beta-2 adaptation:** GT5U upgraded from 5.09.52.594 to 5.09.54.20
- **glow overlay compatibility:** Added getActiveGlowOverlay()/getInactiveGlowOverlay() overrides for 9 steam multiblock machines, returning null
- **Mixin injection target compatibility check:** All 9 Mixin classes' injection targets' paths and signatures unchanged in beta-2
- **Overworld dimension bug fix:** MTEFilteredCacheNode and MTERemoteWorkerNode used mHubDim==0 as "unbound" sentinel, conflicting with overworld dim=0. Added independent boolean field mBound for binding state
- **Dependency upgrades:** GT5U 5.09.54.20, AE2 rv3-beta-997, ModularUI2 2.3.79, GTNHLib 0.11.23, StructureLib 1.4.42, NEI 2.8.110

### v1.7.14 — Creative Inventory Crash Fix (beta-2 glow overlay Regression Bug)

- **Crash root cause:** v1.7.13 made 9 machines' glow overlay return null, but beta-2's createTextureWithCasing doesn't check null, causing GTTextureBuilder.build() to throw IllegalStateException
- **Fix:** Changed 9 machines' getActiveGlowOverlay()/getInactiveGlowOverlay() return values from null to Textures.BlockIcons.VOID
- VOID uses InvisibleIcon; renderer skips glow layer, visually equivalent but avoids crash
- Consistent with GT5U official pattern (GTOptionalBlockIconContainer also uses InvisibleIcon as fallback)

### v1.7.15 — Reinforced Glass Structure Validation Fix (beta-2 Adaptation)

- **Bug symptom:** All GTSR machines cannot recognize "reinforced glass" in structures
- **Root cause:** In beta-2, IC2 removed blockAlloyGlass registration; Postea converts saved glass to GT5U sBlockGlass1 meta 10; GTSR's findBlock("IC2","blockAlloyGlass") returns null/invalid instance
- **Fix:** Changed 5 machines' 6 reinforced glass references from IC2 blockAlloyGlass to GT5U GregTechAPI.sBlockGlass1 (meta 10 = ReinforcedGlass)
- 5 files affected: MTEAtmosphericCentrifuge, MTEGearSteamCompressor, MTESingularityDrillingHub, MTESteamSingularityCompressor, MTELargeSolarOverpressureArray
- **Key detail:** MTELargeSolarOverpressureArray.getGlassTier check added && meta==10 constraint
- Old save compatibility: Postea has physically replaced old IC2 glass; this fix aligns validation logic with actual saved blocks

---

## 10. Upgrade Guide

### Upgrade from v1.7.14 to v1.7.15

> ✅ **Seamless upgrade:** v1.7.15 only fixes reinforced glass structure validation; old saves are automatically compatible (Postea has converted saved blocks). Just replace the jar file.

### Upgrade from v1.7.12 to v1.7.13+ (GTNH beta-1 → beta-2)

> ⚠️ **Warning: Important** This version requires upgrading the GTNH modpack to 2.9.0 beta-2 simultaneously. GTSR v1.7.13+ is incompatible with beta-1.
>
> - GT5U upgraded from 5.09.52.594 to 5.09.54.20
> - Overworld hub node binding state fix: old saves inferred compatible via hasKey("gtsr.hubPos")
> - 9 steam multiblock machines' glow overlay changed to return VOID (v1.7.14 fixes crash)

### Upgrade from v1.6.x to v1.7.x

> ⚠️ **Warning: GTNH version requirement** v1.7.x requires GTNH 2.9.0 beta-1 or higher. v1.6.0 is only compatible with GTNH 2.8.4.

### Upgrade from v1.2.x to v1.7.x

> ℹ️ **Note:**
>
> - Steam input hatch capacity adjusted from 128K to 8K (v1.2.4); existing save hatch capacities will change after upgrade
> - Steam output hatch capacity adjusted from 128K to 8K, output rate from 6400L/t to 400L/t
> - NEI display fix: some machines remove "(Bronze)" suffix
> - Singularity consumption binding system (v1.2.1+): consumes singularity when binding nodes; already bound nodes are unaffected
