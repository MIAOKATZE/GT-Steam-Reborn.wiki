# Mixin Mechanics

GTSR uses SpongePowered Mixin for steam-machine, Prosperity-dimension, and portable-weapon behavior. This page preserves the detailed steam-core descriptions and adds current dimension/weapon injections.

> v1.20.98 review of current `mixins.gtsr.json`: 18 common entries, 4 client entries, and an empty server-only list; 22 entries total. Older steam parameters retain their previous review scope, without a claim of new runtime testing.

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
10. [BaseMetaTileEntityMixin — Sneak Right-Click Decalcify](#10-basemetatileentitymixin--sneak-right-click-decalcify)
11. [GTNL Steam Machine Compat Mixin](#11-gtnl-steam-machine-compat-mixin)
12. [StructureCheckerMixin — Redstone Hatch Structure Passthrough](#12-structurecheckermixin--redstone-hatch-structure-passthrough)
13. [Appendix](#13-appendix)

---

## 1. Mixin System Overview

Current configuration uses minimum `0.8.5-GTNH`, `required: true`, and `JAVA_8`. Common and client lists are separate; GTNL is configurable soft compatibility. Current baseline: GTNH 2.9.0-RC-2 / GT5U 5.09.54.205.

### Current dimension and weapon injections

| Mixin | Side | Behavior |
|---|---|---|
| `MTEHatchAirIntakeMixin` | Common | Local resource fluids from air intakes in Prosperity's four biomes |
| `MTEHatchFluidGeneratorMixin` | Common | Local generation amount while retaining native intervals, air-side rules, and capacity |
| `GameRegistryMixin` | Common | Owned world generators in GTSR dimensions, preventing third-party scene interference |
| `EncounterReachMixin` / `EncounterMouseOverMixin` | Common / Client | Encounter hit detection and client targeting support |
| `WeaponLootingMixin` / `WeaponLootingApplicabilityMixin` | Common | Portable-shot Looting and enchantment applicability |
| `ModelBipedWeaponPoseMixin` / `RendererLivingWeaponYawMixin` | Client | Weapon-holding body/arm pose and yaw |
| `WeaponCreativeBooksMixin` | Client | Deduplicated weapon enchantment books and Looting III in the tools creative tab |

Travel, industrial recipes, and authoritative weapon input also use events and entities. The Mixin list alone does not describe the entire feature. See [Prosperity](Prosperity-Dimension_EN) and [Portable Weapons](Portable-Weapons_EN).

### Steam-core injections (existing detailed descriptions)

| # | Mixin Class | Target Class | Purpose | Source |
|---|---|---|---|---|
| 1 | [MTESteamMultiBaseMixin](#2-mtesteammultibasemixin--steam-multiblock-core-enhancement) | `MTESteamMultiBlockBase` | Steam multiblock core enhancement: superheated steam acceleration, cooling hatch support, standard output bus compatibility (all @Inject, 0 @Overwrite) | GT++ |
| 2 | [MTEHatchCustomFluidBaseMixin](#3-mtehatchcustomfluidbasemixin--fluid-hatch-steam-compatibility) | `MTEHatchCustomFluidBase` | Fluid hatch steam compatibility + auto-input | GT++ |
| 3 | [MTEHatchInputMixin](#4-mtehatchinputmixin--input-hatch-4-state-toggle) | `MTEHatchInput` | Input hatch 4-state orthogonal toggle + auto-input | GT5U |
| 4 | [MTEHatchInputBusMixin](#5-mtehatchinputbusmixin--input-bus-4-state-toggle) | `MTEHatchInputBus` | Input bus 4-state toggle + Shift sort/limit + auto-input | GT5U |
| 5 | [MTEHatchSteamBusInputMixin](#6-steam-bus-mixins--auto-output-fix) | `MTEHatchSteamBusInput` | Steam input bus auto-output enable (excludes circuit slot) | GT++ |
| 6 | [MTEHatchSteamBusOutputMixin](#6-steam-bus-mixins--auto-output-fix) | `MTEHatchSteamBusOutput` | Steam output bus auto-output enable | GT++ |
| 7 | [MTERockBreakerRecipeBuilderMixin](#7-mterockbreakerrecipebuildermixin--recipe-fix) | `MTERockBreaker$RockBreakerRecipe$Builder` | Glowstone dust non-consumable in Netherrack recipe | GT5U |
| 8 | [SteamHatchElementOutputBusMixin](#8-steamhatchelementoutputbusmixin--hatchelement-extension) | `MTESteamMultiBlockBase$SteamHatchElement$2` | Extend steam output bus HatchElement to accept cooling hatches; fix NEI projection | GT++ |
| 9 | [CommonMetaTileEntityMixin](#9-commonmetatileentitymixin--unified-auto-input-dispatch) | `CommonMetaTileEntity` | Unified auto-input dispatch (IAutoInputHatch interface) | GT5U |
| 10 | [BaseMetaTileEntityMixin](#10-basemetatileentitymixin--sneak-right-click-decalcify) | `BaseMetaTileEntity` | Empty-hand sneak right-click decalcify (IShiftRightClickDecalcifiable dispatch) | GT5U |
| 11 | [SteamMultiMachineBaseGTNLMixin](#11-gtnl-steam-machine-compat-mixin) | `com.science.gtnl.common.machine.multiMachineBase.SteamMultiMachineBase` | GTNL steam machine superheated acceleration + cooling product push (@Pseudo soft compat, config-gated) | GTNL |
| 12 | [StructureCheckerMixin](#12-structurecheckermixin--redstone-hatch-structure-passthrough) | `gregtech.api.structure.StructureChecker` | Redstone hatch structure passthrough: any multiblock accepts ≤4 redstone hatches with casing applied; limit exceeded reports a structure error | GT5U |

> ℹ️ **Note:** The core target `MTESteamMultiBlockBase` lives in the GT++ package (`gtPlusPlus.xmod.gregtech.api.metatileentity.implementations.base`), and GTSR's 7 steam multiblock machines extend it directly. GTNL soft compatibility uses three layers of protection: ① Core machine logic uses `@Inject` (HEAD cancellable) exclusively with the `gtsr$isGTNLMachine()` guard, so GTNL subclass machines (which override `onRunningTick` without calling super) automatically fall back to vanilla behavior; ② The GTNL-specific Mixin uses `@Pseudo`, skipping compile-time target-class validation and being silently skipped at runtime when the target is absent; ③ `GTSRMixinPlugin.shouldApplyMixin()` skips the `mixin.gtnl` package when GTNL is not loaded, forming double control with `@Pseudo`.

---

## 2. MTESteamMultiBaseMixin — Steam Multiblock Core Enhancement

This is GTSR's most critical Mixin, injecting enhancement behavior into `MTESteamMultiBlockBase`, the base class of all steam multiblock machines. It affects all 7 steam machines inheriting this base class (SFD, CSB, VSP, LSF, AC, ATC, SDH). This Mixin uses **no @Overwrite (0)**: all 14 injection points are `@Inject`, and every injection point carries the `gtsr$isGTNLMachine()` guard, so GTNL subclass machines (or when `Config.gtnlEnhancement` is off) fall back to vanilla behavior.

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

In GT5U, `MTESteamMultiBlockBase`'s output logic only outputs to `mSteamOutputs` (steam output buses), completely ignoring `mOutputBusses` (standard output buses). GTSR intercepts `addOutputPartial` at HEAD via `@Inject`, changing it to:

1. First try outputting to `mSteamOutputs` (preserves original behavior)
2. If not fully accommodated, then output to `mOutputBusses` (new behavior)

This allows standard output buses added via structure definition `atLeast(OutputBus)` to also receive products.

#### Dual Steam Type Consumption

After `depleteInput()` is intercepted at HEAD (@Inject cancellable), requests to consume normal steam will also check superheated steam hatches — superheated steam can substitute for normal steam consumption (1:1 ratio).

#### Cooling Hatch & Steam Bus Dual Registration

After `addToMachineList()` is intercepted at HEAD (@Inject cancellable, rewriting the GT++ native registration logic):

- Identifies `MTEPressureSteamCoolingHatch` / `MTESteamCoolingHatch` and adds them to respective lists, updating textures to match the current machine casing material
- `MTEHatchSteamBusInput` is registered to both `mSteamInputs` and `mInputBusses` (dual list)
- `MTEHatchSteamBusOutput` / `MTEHatchVoidBus` is registered to both `mSteamOutputs` and `mOutputBusses` (dual list)
- All `MTEHatchCustomFluidBase` (including pressure steam input hatch) registered to `mSteamInputFluids`

### Injection Methods (14 @Inject, 0 @Overwrite)

| Method | Injection Type | Description |
|---|---|---|
| `onRunningTick` | @Inject HEAD cancellable | Steam consumption + superheated acceleration (steam ×4, time ÷4) + cooling product push |
| `addOutputPartial` | @Inject HEAD cancellable | Standard output bus compatibility |
| `addToMachineList` | @Inject HEAD cancellable | Hatch registration rewrite: cooling hatch recognition + steam bus dual registration + ME hatch compatibility |
| `addSteamInputFluidHatch` | @Inject TAIL cancellable | Accept pressure steam input hatch (original method rejects it) |
| `addSteamBusOutput` | @Inject TAIL cancellable | Steam output bus dual registration + cooling hatch registration |
| `clearHatches` | @Inject RETURN | Clear cooling hatch lists and accumulated steam |
| `saveNBTData` | @Inject RETURN | Persist gtsr.accumulatedSteam |
| `loadNBTData` | @Inject RETURN | Load gtsr.accumulatedSteam |
| `getAllStoredInputs` | @Inject RETURN cancellable | Merge injection: standard input hatches merged into recipe input collection |
| `getStoredInputsForColor` | @Inject RETURN cancellable | Merge injection: color-filtered standard input hatches merged |
| `getOutputBusses` | @Inject RETURN cancellable | Merge injection: standard output buses merged into product output collection |
| `getStoredFluidsForColor` | @Inject HEAD cancellable | Restore ME input hatch fluid visibility in recipe collection (GT++ override drops ME hatches) |
| `getAllSteamStacks` | @Inject HEAD cancellable | Iterate all input hatches to detect normal+superheated steam |
| `depleteInput` | @Inject HEAD cancellable | Dual-channel consumption (normal/superheated) |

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

When a fluid hatch is locked to a steam type, **3 base steam types** (`steam` / `ic2steam` / `ic2superheatedsteam`) can be input (dense/supercritical and other special steam types are NOT included in the relaxation).

> ℹ️ **Original issue:** GT++'s `isFluidInputAllowed()` only allows exact matches to the locked fluid. For example, a hatch locked to `ic2steam` would not accept `steam` or `ic2superheatedsteam`. GTSR intercepts at HEAD and relaxes the restriction to the 3 base steam types above.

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

Injects into GT5U's `MTESteamMultiBlockBase$SteamHatchElement$2` (the `OutputBus_Steam` enum value), enabling cooling hatches to be placed at output bus positions of steam multiblock machines.

### Root Cause

GT5U's `OutputBus_Steam.mteClasses()` only returns `MTEHatchSteamBusOutput.class`. StructureLib's structure detection only allows hatch types in this list to pass. GTSR's cooling hatches (`MTESteamCoolingHatch` extends `MTEHatchOutput`) cannot match, preventing cooling hatches from being placed.

### Fix Logic

| Method | Behavior |
|---|---|
| `mteClasses()` @Overwrite | Returns `[MTEHatchSteamBusOutput.class, MTESteamCoolingHatch.class]`, allowing structure detection to accept cooling hatches |
| `mteBlacklist()` method injection | Returns `[MTESteamCoolingHatch.class, MTEPressureSteamCoolingHatch.class]`, excluding cooling hatches from NEI projection filter, preventing cooling hatches from overriding all casing positions in NEI preview |

> ℹ️ **Design detail:** Uses `MTESteamCoolingHatch.class` instead of `MTEHatchOutput.class` to avoid matching all fluid output hatches — more precise scope. `MTEPressureSteamCoolingHatch` extends `MTESteamCoolingHatch`, so it is also covered.

---

## 9. CommonMetaTileEntityMixin — Unified Auto-Input Dispatch

Injects into GT5U's `CommonMetaTileEntity` (the base class of all MetaTileEntities), providing a unified auto-input dispatch point for hatches implementing the `IAutoInputHatch` interface.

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

## 10. BaseMetaTileEntityMixin — Sneak Right-Click Decalcify

Injects into GT5U's `BaseMetaTileEntity` (the block-entity base class of all MTEs), providing an empty-hand sneak right-click decalcify entry for machines implementing the `IShiftRightClickDecalcifiable` interface.

| Item | Value |
|---|---|
| Target class | `BaseMetaTileEntity` (GT5U) |
| Injection method | `onRightclick` @Inject HEAD cancellable |
| Trigger conditions | Server side + empty hand (heldItem == null) + sneaking + target MTE implements `IShiftRightClickDecalcifiable` |
| Behavior | Calls `decalcifiable.onShiftRightClick(...)`; if it returns true, cancels default behavior and returns true |
| Interface | `com.miaokatze.gtsr.api.IShiftRightClickDecalcifiable` |

> ℹ️ **Current implementors:** `MTELargeGeothermalSteamBoiler` (LGB), `MTELargeSolarOverpressureArray` (LSOA). This Mixin provides the generic dispatch entry; future machines only need to implement the interface to gain decalcify interaction.

---

## 11. GTNL Steam Machine Compat Mixin — SteamMultiMachineBaseGTNLMixin

Injects into GTNL's steam machine base class `com.science.gtnl.common.machine.multiMachineBase.SteamMultiMachineBase`, giving GTNL steam machines the same superheated acceleration and cooling product push as GTSR steam machines when the config is enabled.

| Item | Value |
|---|---|
| Target class | `com.science.gtnl.common.machine.multiMachineBase.SteamMultiMachineBase` (GTNL) |
| Annotations | `@Pseudo` + `@Mixin(targets=..., remap=false)` |
| Injection method | `onRunningTick` @Inject HEAD cancellable |
| Config switch | `Config.gtnlEnhancement` (default off; when off the method body returns immediately and the Mixin stays completely silent, GTNL keeps vanilla behavior) |
| Enhancement | Superheated steam 4x consumption + 4x speed (`aSteamVal *= 4`, `mMaxProgresstime /= 4` on first recipe tick) + cooling hatch product push (via the `ICoolingHatchHolder` interface accessing parent-injected fields) |
| Load control | `GTSRMixinPlugin.shouldApplyMixin()` probes for `com.science.gtnl.ScienceNotLeisure`; the Mixin is skipped when GTNL is not loaded |

> ℹ️ **Design motivation:** GTNL's `SteamMultiMachineBase` overrides `onRunningTick` without calling super, so Java virtual dispatch means the parent Mixin (injecting into `MTESteamMultiBlockBase.onRunningTick` HEAD) never fires for GTNL machines. This Mixin injects directly into the GTNL subclass's `onRunningTick` HEAD and cancels the original body when the switch is on, running the GTSR enhancement logic instead. GTNL is an optional dependency and is not added as a compile dependency (doing so risks GT5U API conflicts between beta-1/beta-2); `@Pseudo` and `GTSRMixinPlugin` form double control.

---

## 12. StructureCheckerMixin — Redstone Hatch Structure Passthrough

Injects into GT5U's `gregtech.api.structure.StructureChecker` (the multiblock structure validator), letting GTSR's redstone hatch (`MTEGTSRRedstoneHatch`) occupy any structure position of any multiblock machine and emit redstone signals. This Mixin loads unconditionally (not a GTNL-conditional Mixin) and applies to every multiblock validated through GT's structure checking.

| Item | Value |
|---|---|
| Target class | `gregtech.api.structure.StructureChecker` (GT5U) |
| Injection method | `visit` @Inject HEAD cancellable (1 @Inject, 0 @Overwrite) |
| Passthrough logic | When structure checking reaches a redstone hatch position, the position is passed directly (returns true — the hatch replaces that structure block), and the controller meta-tile-entity is registered to the hatch (setController) so it can read the machine's entries / GT standard keys and emit redstone signals |
| Count limit | At most 4 redstone hatches pass per structure check; from the 5th onward that position fails (visit returns false and terminates the traversal — structure invalid), writing the over-limit position and a hint message into the structure error list |
| Casing application | Resolves the casing texture first via the controller's `IGTSRHatchCasingProvider`, otherwise extracts it from the structure element's expected blocks and applies it to the hatch; on resolution failure the current casing is kept and the structure is not rejected |
| Failure rollback | When any structure position fails the check, the controller bindings of all hatches passed this round are released, preventing a failed structure from continuing to emit signals |

---

## 13. Appendix

### Source Locations

| Item | Location |
|---|---|
| Mixin source directory | `src/main/java/com/miaokatze/gtsr/mixin/` (including `mixin/gtnl/` subpackage) |
| Config file | `src/main/resources/mixins.gtsr.json` |
| Refmap | `mixins.gtsr.refmap.json` (runtime method/field mapping) |
| Mixin plugin | `src/main/java/com/miaokatze/gtsr/mixin/GTSRMixinPlugin.java` (GTNL load probing) |
| IAutoInputHatch interface | `src/main/java/com/miaokatze/gtsr/api/IAutoInputHatch.java` |
| IShiftRightClickDecalcifiable interface | `src/main/java/com/miaokatze/gtsr/api/IShiftRightClickDecalcifiable.java` |

### mixins.gtsr.json Configuration

```json
{
  "required": true,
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
    "CommonMetaTileEntityMixin",
    "SteamHatchElementOutputBusMixin",
    "StructureCheckerMixin",
    "BaseMetaTileEntityMixin",
    "gtnl/SteamMultiMachineBaseGTNLMixin"
  ],
  "client": [],
  "server": []
}
```

### Injection Type Statistics

| Injection Type | Count | Involved Mixins |
|---|---|---|
| @Overwrite | 6 | MTEHatchInputMixin(1), MTEHatchInputBusMixin(1), MTEHatchSteamBusInputMixin(1), MTEHatchSteamBusOutputMixin(1), MTERockBreakerRecipeBuilderMixin(1), SteamHatchElementOutputBusMixin(1) |
| Plain method injection | 1 | SteamHatchElementOutputBusMixin(mteBlacklist) |
| @Inject | 27 | MTESteamMultiBaseMixin(14), MTEHatchCustomFluidBaseMixin(3), MTEHatchInputMixin(2), MTEHatchInputBusMixin(3), CommonMetaTileEntityMixin(2), BaseMetaTileEntityMixin(1), gtnl/SteamMultiMachineBaseGTNLMixin(1), StructureCheckerMixin(1) |

### Related Pages

> ℹ️ **Related Pages:** For GTSR's Hub-Node cross-chunk transfer system, see [Hub-Node System](Hub-System_EN); for the recipe system, see [Recipes](Recipes_EN).

---

> Core steam descriptions retain their v1.20.8 review; current injection lists were checked for this v1.20.98 documentation update.

[Back to Home](Home) | [中文](Mixin-Mechanics_CN)
