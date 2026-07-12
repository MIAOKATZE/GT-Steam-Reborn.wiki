# Mixin Mechanics

GTSR injects 9 Mixin classes into core classes of GT5U and GT++ via SpongePowered Mixin, extending the steam machine experience without modifying upstream source code. This page explains the behavior changes each Mixin brings from a user perspective, with source code references in the appendix for developers.

> ℹ️ **Data statement:** All values on this page are verified against the 9 source files under `src/main/java/com/miaokatze/gtsr/mixin/`. Mixin config file: `src/main/resources/mixins.gtsr.json`.

## Contents

1. [Mixin System Overview](#1-mixin-system-overview)
2. [MTESteamMultiBaseMixin — Steam Multiblock Core Enhancement](#2-mtesteammultibasemixin--steam-multiblock-core-enhancement)
3. [MTEHatchCustomFluidBaseMixin — Fluid Hatch Steam Compatibility](#3-mtehatchcustomfluidbasemixin--fluid-hatch-steam-compatibility)
4. [MTEHatchInputMixin — Input Hatch 4-State Toggle](#4-mtehatchinputmixin--input-hatch-4-state-toggle)
5. [MTEHatchInputBusMixin — Input Bus 4-State Toggle](#5-mtehatchinputbusmixin--input-bus-4-state-toggle)
6. [Steam Bus Mixins — Auto-Output Fix](#6-steam-bus-mixins--auto-output-fix)
7. [MTERockBreakerRecipeBuilderMixin — Recipe Fix](#7-mterockbreakerrecipebuildermixin--recipe-fix)
8. [SteamHatchElementOutputBusMixin — HatchElement Extension](#8-steamhatchelementoutputbusmixin--hatchelement-extension)
9. [CommonMetaTileEntityMixin — Unified Auto-Input Dispatch](#9-commonmetatileentitymixin--unified-auto-input-dispatch)
10. [Appendix](#10-appendix)

---

## 1. Mixin System Overview

GTSR uses SpongePowered Mixin (GTNH branch, min version `0.8.5-GTNH`) to inject behavior into core classes of GT5U and GT++. The config file `mixins.gtsr.json` declares all 9 Mixin classes, all loaded on the common side (no client/server-specific injections).

### 9 Mixin Classes Overview

| # | Mixin Class | Target Class | Purpose | Source |
|---|---|---|---|---|
| 1 | [MTESteamMultiBaseMixin](#2-mtesteammultibasemixin--steam-multiblock-core-enhancement) | `MTESteamMultiBlockBase` | Steam multiblock core enhancement: superheated steam acceleration, cooling hatch support, standard output bus compatibility | GT5U |
| 2 | [MTEHatchCustomFluidBaseMixin](#3-mtehatchcustomfluidbasemixin--fluid-hatch-steam-compatibility) | `MTEHatchCustomFluidBase` | Fluid hatch steam compatibility + auto-input | GT++ |
| 3 | [MTEHatchInputMixin](#4-mtehatchinputmixin--input-hatch-4-state-toggle) | `MTEHatchInput` | Input hatch 4-state orthogonal toggle + auto-input | GT5U |
| 4 | [MTEHatchInputBusMixin](#5-mtehatchinputbusmixin--input-bus-4-state-toggle) | `MTEHatchInputBus` | Input bus 4-state toggle + Shift sort/limit + auto-input | GT5U |
| 5 | [MTEHatchSteamBusInputMixin](#6-steam-bus-mixins--auto-output-fix) | `MTEHatchSteamBusInput` | Steam input bus auto-output enable (excludes circuit slot) | GT++ |
| 6 | [MTEHatchSteamBusOutputMixin](#6-steam-bus-mixins--auto-output-fix) | `MTEHatchSteamBusOutput` | Steam output bus auto-output enable | GT++ |
| 7 | [MTERockBreakerRecipeBuilderMixin](#7-mterockbreakerrecipebuildermixin--recipe-fix) | `MTERockBreaker$RockBreakerRecipe$Builder` | Glowstone dust non-consumable in Netherrack recipe | GT5U |
| 8 | [SteamHatchElementOutputBusMixin](#8-steamhatchelementoutputbusmixin--hatchelement-extension) | `MTESteamMultiBlockBase$SteamHatchElement$2` | Extend steam output bus HatchElement to accept cooling hatches; fix NEI projection | GT5U |
| 9 | [CommonMetaTileEntityMixin](#9-commonmetatileentitymixin--unified-auto-input-dispatch) | `CommonMetaTileEntity` | Unified auto-input dispatch (IAutoInputHatch interface) | GT5U |

> ℹ️ **Note:** GT5U v2.9.0 migrated `MTESteamMultiBase` from GT++ to the GT5U native package and renamed it to `MTESteamMultiBlockBase`. GTSR's Mixin targets have been updated accordingly. All 9 Mixin injection targets' paths and signatures remain unchanged in beta-2 (5.09.54.20).

---

## 2. MTESteamMultiBaseMixin — Steam Multiblock Core Enhancement

This is GTSR's most critical Mixin, injecting enhancement behavior into `MTESteamMultiBlockBase`, the base class of all steam multiblock machines. It affects all 9 steam machines inheriting this base class.

### Core Features

#### Superheated Steam 4x Speed

When any input hatch contains superheated steam (`ic2superheatedsteam`):

- Steam consumption **×4**
- Processing time **÷4** (i.e., 4x speed), adjusted via `mMaxProgresstime` on the first tick of the recipe

**Steam consumption formula:** `aSteamVal = (-lEUt × 10000) / max(1000, mEfficiency)`

#### Cooling Hatch Support

Adds cooling product distribution for two types of cooling hatches:

| Item | Behavior |
|---|---|
| Superheated steam consumption | Pushed to pressure cooling hatch (`MTEPressureSteamCoolingHatch`), 1:1 ratio |
| Normal steam consumption | Accumulated in `gtsr$accumulatedSteam`; every 160mB steam produces 1mB cooling water, pushed to regular cooling hatch (`MTESteamCoolingHatch`) |

> ℹ️ **Accumulator mechanism:** Low-power machines may consume less than 160mB steam per tick, which would yield 0 by direct calculation. GTSR uses the `gtsr$accumulatedSteam` accumulator to carry remainders across ticks, ensuring cooling water is eventually produced. This value is persisted via NBT (key: `gtsr.accumulatedSteam`).

#### Standard Output Bus Compatibility

In GT5U 5.09.51.482+, `MTESteamMultiBlockBase`'s output logic only outputs to `mSteamOutputs` (steam output buses), completely ignoring `mOutputBusses` (standard output buses). GTSR intercepts `addOutputPartial` at HEAD via `@Inject`, changing it to:

1. First try outputting to `mSteamOutputs` (preserves original behavior)
2. If not fully accommodated, then output to `mOutputBusses` (new behavior)

This allows standard output buses added via structure definition `atLeast(OutputBus)` to also receive products.

#### Dual Steam Type Consumption

After overriding `depleteInput()`, requests to consume normal steam will also check superheated steam hatches — superheated steam can substitute for normal steam consumption (1:1 ratio).

#### Cooling Hatch & Steam Bus Dual Registration

After overriding `addToMachineList()`:

- Identifies `MTEPressureSteamCoolingHatch` / `MTESteamCoolingHatch` and adds them to respective lists, updating textures to match the current machine casing material
- `MTEHatchSteamBusInput` is registered to both `mSteamInputs` and `mInputBusses` (dual list)
- `MTEHatchSteamBusOutput` / `MTEHatchVoidBus` is registered to both `mSteamOutputs` and `mOutputBusses` (dual list)
- All `MTEHatchCustomFluidBase` (including pressure steam input hatch) registered to `mSteamInputFluids`

### Injection Methods

| Method | Injection Type | Description |
|---|---|---|
| `onRunningTick` | @Overwrite | Steam consumption + superheated acceleration + cooling product push |
| `getAllSteamStacks` | @Overwrite | Iterate all input hatches to detect normal+superheated steam |
| `depleteInput` | @Overwrite | Support dual-channel consumption (normal/superheated) |
| `addToMachineList` | @Overwrite | Cooling hatch identification + steam bus dual registration |
| `addOutputPartial` | @Inject HEAD cancellable | Standard output bus compatibility |
| `addSteamInputFluidHatch` | @Inject TAIL cancellable | Accept pressure steam input hatch (original method rejects it) |
| `addSteamBusInput` | @Inject TAIL | Steam input bus dual registration to mInputBusses |
| `addSteamBusOutput` | @Inject TAIL cancellable | Steam output bus dual registration + cooling hatch registration |
| `clearHatches` | @Inject RETURN | Clear cooling hatch lists and accumulated steam |
| `saveNBTData` | @Inject RETURN | Persist gtsr.accumulatedSteam |
| `loadNBTData` | @Inject RETURN | Load gtsr.accumulatedSteam |

### Unique Fields

| Field | Type | Purpose |
|---|---|---|
| `gtsr$mSteamCoolingHatches` | ArrayList&lt;MTESteamCoolingHatch&gt; | Regular steam cooling hatch list |
| `gtsr$mPressureCoolingHatches` | ArrayList&lt;MTEPressureSteamCoolingHatch&gt; | Pressure steam cooling hatch list |
| `gtsr$accumulatedSteam` | int | Accumulated steam amount (160:1 conversion to cooling water) |

---

## 3. MTEHatchCustomFluidBaseMixin — Fluid Hatch Steam Compatibility

Injects into GT++'s `MTEHatchCustomFluidBase`, affecting all fluid hatches inheriting this class (including GTSR's pressure steam input hatch `MTEHatchPressureSteamInput`).

### Core Features

#### Steam Type Compatible Input

When a fluid hatch is locked to any steam type, **all steam types** (`steam` / `ic2steam` / `ic2superheatedsteam`) can be input.

> ℹ️ **Original issue:** GT++'s `isFluidInputAllowed()` only allows exact matches to the locked fluid. For example, a hatch locked to `ic2steam` would not accept `steam` or `ic2superheatedsteam`. GTSR intercepts at HEAD and relaxes this restriction.

#### Auto-Input (2-State Toggle)

This Mixin implements the `IAutoInputHatch` interface, dispatched by [CommonMetaTileEntityMixin](#9-commonmetatileentitymixin--unified-auto-input-dispatch). Screwdriver right-click toggles auto-input on/off (2 states).

| Item | Value |
|---|---|
| Toggle method | Screwdriver right-click (intercepted by CommonMetaTileEntityMixin) |
| Auto-input rate | 1000mB / 100tick (average 200mB/s) |
| Extraction direction | Front side (getFrontFacing()) |
| Extraction implementation | GTUtility.moveFluid (two-phase simulate-then-extract) |
| NBT persistence | `gtsr$autoInput` (boolean) |

---

## 4. MTEHatchInputMixin — Input Hatch 4-State Toggle

Injects into GT5U's `MTEHatchInput`, affecting all input hatches inheriting this class (including GTSR steam input hatch, hub input hatch, water hub input hatch, and all vanilla GT5U input hatches).

### 4-State Orthogonal Toggle

Screwdriver right-click cycles through 4 states (input filter × auto-input):

| State | Input Filter | Auto-Input | Description |
|---|---|---|---|
| 0 (default) | Off | Off | All fluids allowed, no auto-extraction |
| 1 | On | Off | Only recipe fluids allowed, no auto-extraction |
| 2 | Off | On | All fluids allowed, auto-extract from front |
| 3 | On | On | Only recipe fluids allowed, auto-extract from front |

Each toggle shows a chat message: `Input Filter: On/Off  Auto-Input: On/Off`

### Auto-Input Parameters

| Item | Value |
|---|---|
| Toggle method | Screwdriver right-click (Shift not distinguished) |
| Auto-input rate | 1000mB / 100tick (average 200mB/s) |
| Extraction direction | Front side (getFrontFacing()) |
| Dispatch method | Implements IAutoInputHatch, dispatched by CommonMetaTileEntityMixin |
| NBT persistence | `gtsr$autoInput` (boolean) |

---

## 5. MTEHatchInputBusMixin — Input Bus 4-State Toggle

Injects into GT5U's `MTEHatchInputBus`, affecting all input buses inheriting this class (including GT++ steam input bus `MTEHatchSteamBusInput`, and all vanilla GT5U input buses).

### Dual-Mode Toggle

| Operation | Trigger | Behavior |
|---|---|---|
| 4-state orthogonal toggle | Screwdriver normal right-click | Cycle through input filter × auto-input (same 4 states as input hatch) |
| Sort/limit mode | Screwdriver Shift+right-click | 3-state cycle: sort on/limit on → sort off/limit on → sort off/limit off |

> ⚠️ **Warning:** Shift+screwdriver right-click preserves GT5U vanilla `MTEHatchInputBus` sort/limit mode toggle, not overridden by the 4-state toggle.

### Auto-Input Parameters

| Item | Value |
|---|---|
| Auto-input rate | 1 stack (64 items) / 100tick (5 seconds) |
| Extraction direction | Front side (getFrontFacing()) adjacent IInventory |
| Transfer logic | Iterate source slots, check allowPutStack, calculate space, insert |
| Dispatch method | Direct onPostTick(TAIL) injection (MTEHatchInputBus overrides onPostTick without calling super, so unified dispatch is ineffective for this class) |
| NBT persistence | `gtsr$autoInput` (boolean) |

---

## 6. Steam Bus Mixins — Auto-Output Fix

Two Mixins fix the auto-output issues of GT++ steam input/output buses, making them behave like standard buses.

### MTEHatchSteamBusInputMixin

| Item | Value |
|---|---|
| Target class | `MTEHatchSteamBusInput` (GT++) |
| Injection method | `allowPullStack` @Overwrite |
| Original issue | Does not override allowPullStack; pipes cannot extract items from steam input bus |
| After fix | Allow extraction from front side, excluding circuit slot (getCircuitSlot()) |

### MTEHatchSteamBusOutputMixin

| Item | Value |
|---|---|
| Target class | `MTEHatchSteamBusOutput` (GT++) |
| Injection method | `pushOutputInventory` @Overwrite |
| Original issue | Returns false; steam output bus cannot auto-push products to adjacent containers |
| After fix | Directly returns true, consistent with standard MTEHatchOutputBus behavior |

---

## 7. MTERockBreakerRecipeBuilderMixin — Recipe Fix

Injects into GT5U Rock Breaker's recipe builder, making glowstone dust non-consumable in the Netherrack recipe (programming circuit 6).

### Core Logic

When `inputItem()` is called and the following conditions are met, `consumed` is automatically set to `false`:

- `consumed` parameter is `true`
- Input item matches the unified item of `OrePrefixes.dust, Materials.Glowstone`

> ✅ **Dual effect:**
> - **Runtime:** Recipe processing does not consume glowstone dust
> - **NEI display:** Glowstone dust shows as non-consumable (no consumption mark) in the interface

---

## 8. SteamHatchElementOutputBusMixin — HatchElement Extension

Injects into GT5U v2.9.0's new `MTESteamMultiBlockBase$SteamHatchElement$2` (the `OutputBus_Steam` enum value), enabling cooling hatches to be placed at output bus positions of steam multiblock machines.

### Root Cause

GT5U v2.9.0's `OutputBus_Steam.mteClasses()` only returns `MTEHatchSteamBusOutput.class`. StructureLib's structure detection only allows hatch types in this list to pass. GTSR's cooling hatches (`MTESteamCoolingHatch` extends `MTEHatchOutput`) cannot match, preventing cooling hatches from being placed.

### Fix Logic

| Method | Behavior |
|---|---|
| `mteClasses()` @Overwrite | Returns `[MTEHatchSteamBusOutput.class, MTESteamCoolingHatch.class]`, allowing structure detection to accept cooling hatches |
| `mteBlacklist()` method injection | Returns `[MTESteamCoolingHatch.class, MTEPressureSteamCoolingHatch.class]`, excluding cooling hatches from NEI projection filter, preventing cooling hatches from overriding all casing positions in NEI preview |

> ℹ️ **Design detail:** Uses `MTESteamCoolingHatch.class` instead of `MTEHatchOutput.class` to avoid matching all fluid output hatches — more precise scope. `MTEPressureSteamCoolingHatch` extends `MTESteamCoolingHatch`, so it is also covered.

---

## 9. CommonMetaTileEntityMixin — Unified Auto-Input Dispatch

Injects into GT5U's `CommonMetaTileEntity` (the base class of all MetaTileEntities), providing a unified auto-input dispatch point for hatches implementing the `IAutoInputHatch` interface.

### Design Motivation

Previously, GTSR injected `onPostTick` separately for each hatch type needing auto-input (`MTEHatchInput`, `MTEHatchInputBus`, `MTEHatchCustomFluidBase`). This approach had issues:

- Each new hatch type required a separate `onPostTick` Mixin
- Auto-input logic was scattered across hatch types, hard to maintain
- Repeated injection points increased Mixin conflict risk

### Unified Dispatch Scheme

1. Define `IAutoInputHatch` interface; all hatches supporting auto-input implement it
2. Inject unified dispatch logic at the tail of `CommonMetaTileEntity.onPostTick`
3. At the end of each tick, check if the current entity is an `IAutoInputHatch` instance and `gtsr$isAutoInput()` is true
4. If so, call `gtsr$doAutoInput()` to execute auto-input

### Screwdriver Right-Click Interception (MTEHatchCustomFluidBase Only)

Since `MTEHatchCustomFluidBase` has no vanilla screwdriver right-click behavior, this Mixin intercepts `onScrewdriverRightClick` at HEAD to add a 2-state auto-input toggle (on/off).

| Item | Value |
|---|---|
| Injection method 1 | `onPostTick` @Inject TAIL — unified auto-input dispatch |
| Injection method 2 | `onScrewdriverRightClick` @Inject HEAD cancellable — 2-state toggle for MTEHatchCustomFluidBase |
| Dispatch condition | Server side + isAllowedToWork + IAutoInputHatch instance + gtsr$isAutoInput()=true |

> ℹ️ **Exception:** `MTEHatchInputBus` overrides `onPostTick` without calling super, so unified dispatch is ineffective for this class. `MTEHatchInputBusMixin` directly injects `onPostTick(TAIL)` as a supplement. `MTEHatchSteamBusInput` inherits `MTEHatchInputBus`'s methods, so it is also fixed by this supplement.

---

## 10. Appendix

### Source Locations

| Item | Location |
|---|---|
| Mixin source directory | `src/main/java/com/miaokatze/gtsr/mixin/` |
| Config file | `src/main/resources/mixins.gtsr.json` |
| Refmap | `mixins.gtsr.refmap.json` (runtime method/field mapping) |
| IAutoInputHatch interface | `src/main/java/com/miaokatze/gtsr/api/IAutoInputHatch.java` |

### mixins.gtsr.json Configuration

```json
{
  "required": false,
  "minVersion": "0.8.5-GTNH",
  "package": "com.miaokatze.gtsr.mixin",
  "target": "@env(DEFAULT)",
  "compatibilityLevel": "JAVA_8",
  "refmap": "mixins.gtsr.refmap.json",
  "mixins": [
    "MTESteamMultiBaseMixin",
    "MTEHatchCustomFluidBaseMixin",
    "MTEHatchSteamBusInputMixin",
    "MTEHatchSteamBusOutputMixin",
    "MTERockBreakerRecipeBuilderMixin",
    "MTEHatchInputMixin",
    "MTEHatchInputBusMixin",
    "SteamHatchElementOutputBusMixin",
    "CommonMetaTileEntityMixin"
  ],
  "client": [],
  "server": []
}
```

### Injection Type Statistics

| Injection Type | Count | Involved Mixins |
|---|---|---|
| @Overwrite | 10 | MTESteamMultiBaseMixin(4), MTEHatchSteamBusInputMixin(1), MTEHatchSteamBusOutputMixin(1), MTERockBreakerRecipeBuilderMixin(1), MTEHatchInputMixin(1), MTEHatchInputBusMixin(1), SteamHatchElementOutputBusMixin(1) |
| Plain method injection | 1 | SteamHatchElementOutputBusMixin(mteBlacklist) |
| @Inject | 13 | MTESteamMultiBaseMixin(7), MTEHatchCustomFluidBaseMixin(3), MTEHatchInputMixin(2), MTEHatchInputBusMixin(3), CommonMetaTileEntityMixin(2) |

### Version Notes

> ℹ️ **Version Notes:**
> - **v1.7.13:** GTNH 2.9.0 beta-2 adaptation; all 9 Mixin injection target paths and signatures verified, no additional adaptation needed
> - **GT5U v2.9.0:** `MTESteamMultiBase` migrated from GT++ to GT5U native package and renamed to `MTESteamMultiBlockBase`; Mixin targets updated accordingly
> - **required: false:** Mixin load failure does not prevent game startup

> ℹ️ **Related Pages:** For GTSR's Hub-Node cross-chunk transfer system, see [Hub-Node System](Hub-System_EN); for the recipe system, see [Recipes](Recipes_EN).

---

GTSR Wiki v1.7.15 | Mixin Mechanics | Data verified against 9 .java source files | [Back to Home](Home_EN) | [中文](Mixin-Mechanics_CN)
