# Enhanced Machines (11 machines)

This page details the 11 multiblock machines of the **MTEEnhancedMultiBlockBase** base class. These are enhanced machines, most of which do not directly consume steam (unless specifically noted), featuring complex mechanisms such as heat systems, catalyst grading, and hub-node transmission.

Back to [Machines Overview](Machines-Overview_EN).

## Table of Contents

1. [Steam Hub Array](#1-steam-hub-array)
2. [Water Hub Array](#2-water-hub-array)
3. [Large Coke Oven](#3-large-coke-oven)
4. [Siemens-Martin Furnace](#4-siemens-martin-furnace)
5. [Large Geothermal Steam Boiler](#5-large-geothermal-steam-boiler)
6. [Mega Steam Turbine Array](#6-mega-steam-turbine-array)
7. [Large Solar Overpressure Array](#7-large-solar-overpressure-array)
8. [Kinetic Processing Array](#8-kinetic-processing-array)
9. [Gear Steam Compressor](#9-gear-steam-compressor)
10. [Ammonia Plant](#10-ammonia-plant)
11. [Reinforced Brick Blast Furnace](#11-reinforced-brick-blast-furnace)

---

## 1. Steam Hub Array (蒸汽枢纽阵列, SHA)

<img src="images/MTESteamHubArray.png" width="400" alt="Steam Hub Array">

| Parameter | Value |
|---|---|
| MetaTileEntityID | STEAM_HUB_ARRAY (6) |
| Class Name | MTESteamHubArray |
| Structure Size | 9×9×3-5 (CAP+BASE+1-3 STACK, variable height) |
| Tier | 3-tier: Bronze(1) / Steel(2) / TungstenSteel(3) |
| Steam Type | Normal+Dense+Supercritical (Tier 3 + reinforced chip unlocks any steam fluid) |
| Auto Output Rate | 2,000,000 L/s |
| Node Transmission Rate | 1,000,000 L/20tick |
| Storage Unit Capacity | Normal 16M L / Reinforced 64M L / Overpressure 512M L |
| Storage Unit Limit | 25 × mStackCount (1-3 layers = 25-75 units) |
| RecipeMap | None (Hub type) |
| Parallel Count | N/A |
| Controller Slot | HubSingularityChip (enables node binding) / ReinforcedHubSingularityChip (Tier 3: capacity×10 + accepts any steam + allows overpressure node binding) |
| Tier-Storage Unit Strict Correspondence | Bronze can only use Normal units / Steel can only use Reinforced units / TungstenSteel must use Overpressure units (at least 1) |
| Special | Does not consume steam; transmits with bound nodes every 20tick; screwdriver right-click toggles overflow input mode; node binding consumes singularities (Steam 0 / Reinforced 1 / Overpressure 8) |

### Working Mechanism

The Steam Hub Array is the core hub for steam storage and distribution, supporting variable-height structures (1-3 STACK layers), with capacity scaling linearly with layer count.

**Storage Units**: Must strictly correspond to Tier. Bronze can only use Normal units (16M L), Steel can only use Reinforced units (64M L), TungstenSteel must use Overpressure units (512M L, at least 1).

**Node Binding**: Enabled by placing a chip in the controller slot. Normal chip binds steam nodes (consumes 0 singularities), reinforced chip binds reinforced nodes (consumes 1 singularity), overpressure node binding consumes 8 singularities.

**Tier 3 Privileges**: ReinforcedHubSingularityChip unlocks capacity×10, accepts any steam fluid, and allows overpressure node binding.

**Does Not Consume Steam**: The hub itself does not consume steam; it only serves as a storage and transmission center. Every 20tick it transmits 1,000,000 L with bound nodes.

---

## 2. Water Hub Array (蓄水枢纽阵列, WHA)

<img src="images/MTEWaterHubArray.png" width="400" alt="Water Hub Array">

| Parameter | Value |
|---|---|
| MetaTileEntityID | WATER_HUB_ARRAY (7) |
| Class Name | MTEWaterHubArray |
| Structure Size | 7×7×2-4 (BASE+1-3 STACK) |
| Tier | 2-tier: Bronze(1) / Steel(2) |
| Auto Output Rate | 128,000 L/s |
| Node Transmission Rate | 1,000,000 L/20tick (note: base transmission, but water node's own rate is 8,000 L/s) |
| Storage Unit Capacity | Normal 64,000 L / Reinforced 256,000 L |
| Storage Unit Limit | 9 × mStackCount (1-3 layers = 9-27 units) |
| Accepted Fluids | water / ic2distilledwater |
| RecipeMap | None |
| Cross-Dimension | Same-dimension transmission only |
| Special | Water buffer node binding consumes 0 singularities |

### Working Mechanism

The Water Hub Array is the storage and distribution center for water/distilled water, with a structure similar to the Steam Hub Array but smaller in scale. It accepts both `water` and `ic2distilledwater` fluids.

**Storage Units**: Normal unit 64,000 L, Reinforced unit 256,000 L. Up to 9 units per layer; 1-3 layers can accommodate 9-27 units.

**Transmission Limit**: Only supports same-dimension transmission, not cross-dimension. The transmission rate between hub and nodes is 1,000,000 L/20tick, but the water node's own transmission rate is 8,000 L/s.

**Node Binding**: Water buffer node binding consumes 0 singularities, very low cost.

---

## 3. Large Coke Oven (大型焦炉, LCO)

<img src="images/MTELargeCokeOven.png" width="400" alt="Large Coke Oven">

| Parameter | Value |
|---|---|
| MetaTileEntityID | LARGE_COKE_OVEN (30) |
| Class Name | MTELargeCokeOven |
| Structure Size | 3×7×7 |
| Tier | Bronze(1) / Steel(2) |
| Parallel Count | Bronze=24 / Steel=64 |
| Base Processing Speed | Bronze=120% (duration×1/1.2) / Steel=200% (duration×1/2.0) |
| Heat Acceleration | Each 1% heat adds 1% work speed (duration further ÷ (1+mHeat)) |
| Heat-up Rate | 0.01%/second (HEAT_UP_PER_SECOND=0.0001) |
| Cool-down Rate | 0.1%/second (HEAT_DOWN_PER_SECOND=0.001) |
| RecipeMap | RecipeMaps.cokeOvenRecipes (same as GT5U vanilla coke oven) |
| Hatch | InputBus≥1, OutputBus≥1, OutputHatch≥1 |
| Recipe | Same as GT5U vanilla coke oven (coal→coke, lumps→coke block, logs→charcoal, cactus/sugarcane etc., 8 recipes total, registered only when Railcraft is loaded) |

### Working Mechanism

The Large Coke Oven is a self-running coke oven that requires no power supply, using the GT5U vanilla coke oven recipe map (`RecipeMaps.cokeOvenRecipes`). It accelerates through temperature — work speed increases as heat rises.

**Base Processing Speed**: Bronze tier 120% (duration × 1/1.2 ≈ 0.833), Steel tier 200% (duration × 1/2.0 = 0.5).

**Temperature Mechanism**: Heat rises from 0% to 100%; each 1% heat adds 1% work speed (stacked on base speed). Final duration multiplier = base multiplier ÷ (1 + mHeat). Heat-up rate 0.01%/second, cool-down rate 0.1%/second.

**Parallel Processing**: Bronze 24 parallel, Steel 64 parallel, can process multiple recipe inputs simultaneously.

**No Power Required**: Runs autonomously (coke oven recipes have eut=0); just supply recipe inputs to produce corresponding outputs (e.g., Coal → Coke + Creosote Oil).

> **Tip:** It is recommended to run continuously to maintain temperature and avoid cool-down reducing work speed.

---

## 4. Siemens-Martin Furnace (平炉, SMF)

<img src="images/MTESiemensMartinFurnace.png" width="400" alt="Siemens-Martin Furnace">

| Parameter | Value |
|---|---|
| MetaTileEntityID | SIEMENS_MARTIN_FURNACE (31) |
| Class Name | MTESiemensMartinFurnace |
| Structure Size | 12×19×14 (beginStructureBlock(12,19,14)) |
| Tier | Steel only |
| Max Parallel | 64 (at 100% furnace temp) ~ 128 (at 200% furnace temp), scales linearly with temperature |
| Base Recipe Time | ×0.75 (applied before overheat reduction) |
| Air Consumption | 1,000 L/s during operation (preheat phase exempt; stops if insufficient) |
| Superheated Steam Consumption | Base 6,000 L/s / Superheated 100%~200% 3,000 L/s / Full heat 200% 1,500 L/s |
| Temperature Increment | 0.025%/tick |
| Temperature Decrement | 0.1%/tick |
| Superheat Increment | 0.01%/s (only when running) |
| Superheat Decay | 1%/s (falls back to 100% when shut down) |
| Max Furnace Temperature | 200% |
| Recipe Time Reduction | After base ×0.75, each 1% extra furnace temperature reduces 0.5%, max 50% |
| Heat-up Time | ~4,000 ticks (~200 seconds) |
| RecipeMap | GTSRRecipeMaps.siemensMartinRecipes |
| Requires Superheated Steam | Yes (accepts ic2superheatedsteam only) |
| Air Input Hatch | Mega Air Input Hatch or normal Input Hatch (accepts air/nether air) |
| Recipe | 2 Iron + 2 Coal → 2 Steel + Dark Ashes (2:2 ratio, not 1:1) |

### Working Mechanism

The Siemens-Martin Furnace is the core machine for steelmaking and must be supplied with superheated steam (`ic2superheatedsteam`). It features a dual heat system: furnace temperature (0-200%) and superheat degree (100%+).

**Heat System**: Furnace temperature +0.025%/tick (when running), -0.1%/tick when shut down. Superheat degree +0.01%/s (when running), -1%/s when shut down, falling back to 100%.

**Base Recipe Time**: All recipe times are multiplied by 0.75 (applied before overheat reduction).

**Recipe Acceleration**: Each 1% extra furnace temperature (above 100%) reduces 0.5% recipe time, max 50% reduction (applied after the 0.75 base factor). At full furnace temperature 200%, recipe time is further halved.

**Parallel System**: 64 parallel at 100% furnace temperature, scaling linearly up to 128 parallel at 200% furnace temperature.

**Air Consumption**: Consumes 1,000 L/s air during recipe operation (drawn from input hatch, accepts air/nether air). Preheat phase does not consume air. If air is insufficient, the machine stops (similar to insufficient steam).

**Steam Consumption Decay**: Base 6,000 L/s; at superheat 100%~200% reduced to 3,000 L/s; at full heat 200% only 1,500 L/s. Encourages continuous operation to maintain temperature.

**Heat-up Time**: About 4,000 ticks (200 seconds) to reach full furnace temperature.

**Recipe Ratio**: 2 Iron + 2 Coal → 2 Steel + Dark Ashes (note the 2:2 ratio, not 1:1).

> ℹ️ **Note:** The recipe ratio is 2:2, not 1:1 — that is, 2 Iron + 2 Coal produces 2 Steel. Do not confuse.

---

## 5. Large Geothermal Steam Boiler (大型地热蒸汽锅炉, LGB)

<img src="images/MTELargeGeothermalSteamBoiler.png" width="400" alt="Large Geothermal Steam Boiler">

| Parameter | Value |
|---|---|
| MetaTileEntityID | LARGE_GEOTHERMAL_STEAM_BOILER (16) |
| Class Name | MTELargeGeothermalSteamBoiler |
| Structure Size | 7×8×7 |
| Tier | Bronze(1) / Steel(2) |
| Max Steam Output | Bronze=60,000 L/s / Steel=150,000 L/s |
| Heat-up Rate | Bronze=0.006%/s / Steel=0.003%/s |
| Base Recipe Time | 60 ticks / heating 200(Bronze)/100(Steel) ticks |
| Lava Consumption per Operation | 1,000 mB |
| Steam/Water Ratio | 160:1 |
| Calcification | 1h delay (CALCIFICATION_DELAY_TICKS=72,000); Bronze 12h / Steel 4h / Steel+Overheat Chip 2h to full; output drops to 1% when fully calcified, owner reminded every 10 minutes; distilled water does not calcify |
| RecipeMap | GTSRRecipeMaps.geothermalSteamBoilerRecipes |
| Byproducts (no chip, 9 types) | Obsidian 45% / Ash 15% / Sulfur 10% / Tantalite Dust 8% / Alumina Dust 6% / Copper 2% / Tin 1% / Silver 0.5% / Gold 0.35% |
| Byproducts (with chip, 12 types) | Additional + Phosphorus 0.1% / Rutile Dust 0.05% / Scheelite Dust 0.02% |
| Chip | GeothermalOverheatChip (Steel only): produces superheated steam, slower heat-up (0.002%/tick, ~0.04%/s), recipe time 80 ticks |

### Working Mechanism

The Large Geothermal Steam Boiler consumes lava to produce steam and is the main steam source in the steam age. Steam/water ratio is 160:1 (1 unit of water evaporates into 160 units of steam).

**Output**: Bronze up to 60,000 L/s, Steel up to 150,000 L/s. Each operation consumes 1,000 mB of lava; base recipe time 60 ticks.

**Calcification Mechanism**: Using normal water causes calcification, with a 1-hour delay (CALCIFICATION_DELAY_TICKS=72,000). Bronze fills with calcification in 12 hours, Steel in 4 hours, and Steel with the Overheat Chip in 2 hours. When fully calcified, steam output drops to 1% and the owner receives a chat reminder every 10 minutes. Using distilled water does not calcify.

**Byproducts**: Without a chip, produces 9 byproducts (Obsidian 45% as main). With GeothermalOverheatChip (Steel only), produces 3 additional rare byproducts (Phosphorus, Rutile Dust, Scheelite Dust), totaling 12.

**Overheat Chip**: Steel with GeothermalOverheatChip produces superheated steam, but heat-up is slower (0.002%/tick, ~0.04%/s) and recipe time extended to 80 ticks.

> **Tip:** Using distilled water avoids calcification issues. It is recommended to prioritize distilled water supply.

---

## 6. Mega Steam Turbine Array (巨型蒸汽轮机机组, MSTA)

<img src="images/MTEMegaSteamTurbineArray.png" width="400" alt="Mega Steam Turbine Array">

| Parameter | Value |
|---|---|
| MetaTileEntityID | MEGA_STEAM_TURBINE_ARRAY (17) |
| Class Name | MTEMegaSteamTurbineArray |
| Structure Size | 13×9-25×13 (BASE+0-4 STACK+CAP) |
| Tier | 12 levels (Steel→UMV) |
| SteamType | 7 types: NONE/STEAM/DENSE_STEAM/SH_STEAM/DENSE_SH_STEAM/SC_STEAM/DENSE_SC_STEAM |
| Steam Efficiency Factor | STEAM=0.5, SH=1.0, SC=1.0; Dense variants euPerL=500/1000/1000 |
| Power Generation Formula | Base EU/t = V[tier] × global power parameter × groupCount × steamEffFactor; Actual EU/t = Base EU/t × (current efficiency / 10000) |
| Global Power Parameter | 10/8/6/4/2 (100%/80%/60%/40%/20%), cycled by screwdriver right-click |
| Max Efficiency | STEAM=15000 / DENSE_STEAM=20000 / SH=20000 / DENSE_SH=25000 / SC=25000 / DENSE_SC=30000 |
| Max Efficiency Bonuses | +10% per extra group, +5% advanced Gear, +10% Titanium Pipe, +25% TungstenSteel Pipe, +5% per Tier above 1; +100% in Singularity Mode |
| Base Steam Savings | 10→20% / 8→15% / 6→10% / 4→5% / 2→0% |
| Structural Steam Savings | +5% per extra group, +2.5% advanced Gear, +2.5% Titanium Pipe, +7.5% TungstenSteel Pipe |
| Singularity Mode Steam Savings | +15% |
| Tier 6+ Restriction | Required to use Dense/SC variants |
| Steam Priority | Dense Supercritical > Supercritical > Dense Superheated > Dense > Superheated > Normal |
| Singularity Mode Trigger | Steam Entangled Singularity in input buses, each lasts 600s (with 5s hidden buffer) |
| Singularity Mode Effects | Power ×2, max efficiency +100%, steam savings +15% |
| Dynamo | Supports MTEHatchDynamo and MTEHatchDynamoMulti |

### Working Mechanism

The Mega Steam Turbine Array is GTSR's main power generation machine, supporting 12 Tier levels and 7 steam types. Variable-height structure (0-4 STACK); more groups mean more power generation.

**Power Generation Formula**: Base EU/t = V[tier] × global power parameter × groupCount × steamEffFactor. Actual EU/t = Base EU/t × (current efficiency / 10000). Higher Tier, more groups, and higher steam grade all mean more power generation.

**Global Power Parameter**: Default 10 (100%). Screwdriver right-click on the controller cycles 10→8→6→4→2→10. Lowering the parameter reduces base output but also changes base steam savings: 10→20%, 8→15%, 6→10%, 4→5%, 2→0%.

**Steam Efficiency**: Normal steam factor 0.5, superheated/supercritical factor 1.0. Dense variants contain more EU per liter (euPerL=500/1000/1000).

**Max Efficiency Cap**: Dense supercritical steam base 30000, normal steam base 15000. +1000 (+10%) per extra group, +500 (+5%) advanced Gear, +1000 (+10%) Titanium Pipe, +2500 (+25%) TungstenSteel Pipe, +500 (+5%) per Tier above 1.

**Tier 6+ Unlock**: Required to use Dense and SC (supercritical) steam variants.

**Steam Savings Rate**: Base savings depends on global power parameter, plus structural bonuses (+5% per extra group, +2.5% advanced Gear, +2.5% Titanium Pipe, +7.5% TungstenSteel Pipe). In Singularity Mode, additional +15%.

**Steam Priority**: Automatically prioritizes consuming higher-grade steam (Dense Supercritical > Supercritical > Dense Superheated > Dense > Superheated > Normal).

**Singularity Mode**: When a Steam Entangled Singularity is present in any input bus, checks once per second. Entering the mode consumes 1 singularity and grants 600s duration (stored internally as 605s with 5s hidden buffer). When remaining time drops to ≤5s, attempts to consume another singularity to refresh; if unavailable, the mode ends when the countdown reaches 0. In Singularity Mode: base EU/t ×2, max efficiency cap +100%, steam savings +15%.

---

## 7. Large Solar Overpressure Array (大型太阳能超压阵列, LSOA)

<img src="images/MTELargeSolarOverpressureArray.png" width="400" alt="Large Solar Overpressure Array">

| Parameter | Value |
|---|---|
| MetaTileEntityID | LARGE_SOLAR_OVERPRESSURE_ARRAY (15) |
| Class Name | MTELargeSolarOverpressureArray |
| Structure Size | 13×4×13 |
| Tier | 3-tier: Bronze(1) / Steel(2) / Nickel(3) |
| Steam Output Type | Bronze/Steel=Normal / Nickel=Superheated Steam |
| Base Output | T1=24,000 L/s / T2,T3=60,000 L/s (max boosted output T1=72,000 / T2,T3=180,000 L/s) |
| Steam/Water Ratio | 160:1 |
| Calcification | 1h delay; T1=12h, T2=4h, T3=2h (full); output drops to 1% when fully calcified, owner reminded every 10 minutes; distilled water does not calcify |
| Solar Boiler Boost | Place single-block solar boilers in the controller slot: Advanced Solar Boiler +2.0x per full stack of 64, Simple Solar Boiler +1.0x per full stack of 64 (up to 3.0x) |
| Conductor Tier | Electrum(Metal6:10) / Gold(Gold Block) / Aluminium(Metal5:4) |
| Glass Tier | Normal Glass / GT5U Reinforced Glass (sBlockGlass1:10) |
| Weather Requirement | Requires clear weather + daytime + sky visible |
| Decalcification | Manual decalcification available in GUI |

### Working Mechanism

The Large Solar Overpressure Array uses solar energy to evaporate water and produce steam, an eco-friendly steam source. Requires clear weather, daytime, and sky visibility (no obstruction) to operate.

**Output**: T1 produces 24,000 L/s normal steam, T2/T3 produce 60,000 L/s. Nickel tier (T3) directly produces superheated steam. With the solar boiler boost (up to 3.0x), max output reaches T1=72,000 L/s and T2/T3=180,000 L/s.

**Solar Boiler Boost**: Place single-block solar boilers in the GUI controller slot to amplify steam output — the Advanced Solar Boiler (HP Solar Boiler) provides +2.0x per full stack of 64, while the Simple Solar Boiler (Bronze Solar Boiler) provides +1.0x per full stack of 64, stacking up to 3.0x.

**Calcification**: Using normal water causes calcification after a 1-hour delay; T1 fills in 12 hours, T2 in 4 hours, T3 in 2 hours. When fully calcified, steam output drops to 1% and the owner receives a chat reminder every 10 minutes. Distilled water does not calcify. Manual decalcification is available in the GUI.

**Conductor and Glass**: Structure requires conductor blocks (Electrum/Gold/Aluminium) and glass (normal or GT5U reinforced glass sBlockGlass1:10).

> ⚠️ **Warning:** Must have clear weather, daytime, and sky visibility (no block obstruction) to operate. Recommended to deploy in open-air areas.

---

## 8. Kinetic Processing Array (动力加工阵列, KPA)

<img src="images/MTEKineticProcessingArray.png" width="400" alt="Kinetic Processing Array">

| Parameter | Value |
|---|---|
| MetaTileEntityID | KINETIC_PROCESSING_ARRAY (26) |
| Class Name | MTEKineticProcessingArray |
| Structure Size | 7×5×7 |
| Tier | 12 levels (same as turbine array, Casing+Pipe+Gear+Frame) |
| Steam Type | Superheated Steam only |
| Parallel Formula | maxParallel = (1 + 2×machineTier) + stackSize |
| Base Run Speed | 200% (durationModifier=0.5) |
| Base Energy Reduction | 40% (EUtDiscount=0.6) |
| Pipe Block Bonus | Steel Pipe(0.5) / SS Pipe(0.4) / Ti Pipe(1/3) |
| Gearbox Block Bonus | Steel Gear(0.6) / Ti Gear(0.4) |
| Steam Consumption Rate (indexed by mMachineTier) | LV(1)=4.0× / MV(2)=2.0× / HV(3)=1.0× / EV(4)=0.5× / IV(5)=0.25× / LuV(6)=0.1× / ZPM(7)=0.1× |
| RecipeMap | Dynamic (determined by the MTEBasicMachineWithRecipe placed in the controller slot) |
| Built-in Cleanroom | KineticCleanroom INSTANCE (cleanness=10000) |
| Hatch | Energy Hatch + PressureSteamInput + PressureSteamCooling + InputBus/OutputBus/InputHatch/OutputHatch |

### Working Mechanism

The Kinetic Processing Array is a general-purpose recipe processing machine that **dynamically inherits the RecipeMap of the MTEBasicMachineWithRecipe placed in the controller slot**. Place different machines to process different recipes.

**Parallel Formula**: maxParallel = (1 + 2×machineTier) + stackSize. Higher Tier and more structure layers mean more parallel count.

**Base Bonuses**: Run speed 200% (recipe time halved), energy reduction 40%.

**Block Bonuses**: Pipe blocks (Steel/SS/Ti Pipe) and gearbox blocks (Steel/Ti Gear) further reduce durationModifier and EUtDiscount.

**Steam Consumption**: Indexed by mMachineTier; LV is most expensive (4.0×), LuV/ZPM cheapest (0.1×). Encourages high-Tier operation.

**Temporary Recipe Voltage Boost**: Right-click the controller with a Steam Entanglement Node to raise the recipe voltage limit by one tier for 1200 seconds.

**Built-in Cleanroom**: KineticCleanroom (cleanness=10000), no external cleanroom needed for recipes requiring cleanliness.

**Crafting/ME Input Compatibility**: Supports Crafting Input Bus/Buffer/Proxy (ME), and maps Electrolyzer, Centrifuge, and Chemical Reactor recipes to multiblock-compatible recipe maps.

**Superheated Steam Only**: Must be supplied with superheated steam, input via PressureSteamInput, cooled via PressureSteamCooling.

> **Tip:** Steam consumption rate decreases with Tier (LV=4.0× → ZPM=0.1×), encouraging higher-Tier operation to reduce steam costs.

---

## 9. Gear Steam Compressor (自驱式机械蒸汽压缩机, GSC)

<img src="images/MTEGearSteamCompressor.png" width="400" alt="Gear Steam Compressor">

| Parameter | Value |
|---|---|
| MetaTileEntityID | GEAR_STEAM_COMPRESSOR (33) |
| Class Name | MTEGearSteamCompressor |
| Structure Size | 9×5×7 |
| Tier | Bronze(1) / Steel(2) |
| Steam Consumption | Bronze=6,400 L/s / Steel=25,600 L/s |
| Superheated Steam Output | Bronze=1,600 L/s / Steel=6,400 L/s |
| Distilled Water Output | Bronze=30 L/s / Steel=120 L/s |
| Conversion Ratio | 4:1 (Steam:Superheated Steam) |
| RecipeMap | GTSRRecipeMaps.gearSteamCompressorRecipes |
| Strict Tier Consistency | Casing/Pipe/Gear/Frame must all be the same tier (getEffectiveTier check) |
| Special | Consumes normal steam → produces superheated steam + distilled water; mMaxProgresstime=1 (executes per tick) |

### Working Mechanism

The Gear Steam Compressor consumes normal steam to produce superheated steam and distilled water; it is a superheated steam production machine. Conversion ratio is 4:1 (4 units of normal steam → 1 unit of superheated steam).

**Output**: Bronze consumes 6,400 L/s normal steam, produces 1,600 L/s superheated steam + 30 L/s distilled water. Steel consumes 25,600 L/s, produces 6,400 L/s superheated steam + 120 L/s distilled water.

**Per-tick Execution**: mMaxProgresstime=1, completes one recipe per tick, extremely fast.

**Strict Tier Consistency**: Casing, Pipe, Gear, Frame — all four block types must be the same tier; `getEffectiveTier` checks consistency. Mixing different tier blocks invalidates the structure.

> ⚠️ **Warning:** Casing, Pipe, Gear, Frame must all be the same tier. Mixing will invalidate the structure.

---

## 10. Ammonia Plant (制氨工厂, AP)

<img src="images/MTEAmmoniaPlant.png" width="400" alt="Ammonia Plant">

| Parameter | Value |
|---|---|
| MetaTileEntityID | AMMONIA_PLANT (32) |
| Class Name | MTEAmmoniaPlant |
| Structure Size | 13×14×10 |
| Tier | Steel only |
| Preheat Steam Consumption | 8,000 L/s |
| Preheat Refinery Gas Consumption | 200 L/s |
| Maintenance Steam Consumption | 12,000 L/s |
| Maintenance Refinery Gas Consumption | 200 L/s |
| Extra Steam Formula | parallelCount × 16,000 / reactionTimeSec L/s |
| RecipeMap | GTSRRecipeMaps.ammoniaPlantRecipes |
| Heat Cap | HEAT_MAX=10000 (100%), HEAT_INCREASE_PER_SEC=10, HEAT_DECREASE_PER_SEC=50 |
| Output | Ammonia + Superheated Steam (byproduct) |
| Dual Input | Steam + Refinery Gas must be supplied simultaneously |

### Working Mechanism

The Ammonia Plant synthesizes ammonia via the Haber process, requiring **dual input**: steam + refinery gas must be supplied simultaneously. Outputs ammonia and superheated steam (byproduct).

**Preheat Phase**: Consumes 8,000 L/s steam + 200 L/s refinery gas for preheating. After heat accumulates to operating temperature, enters maintenance phase.

**Maintenance Phase**: Consumes 12,000 L/s steam + 200 L/s refinery gas to maintain operation. Extra steam consumption per formula: parallelCount × 16,000 / reactionTimeSec L/s.

**Heat System**: HEAT_MAX=10000 (100%), heat-up 10/s, cool-down 50/s. Heat drops rapidly when shut down.

**7-Level Catalyst** (catalystType / parallel / reaction time seconds):

| Catalyst | catalystType | Parallel Count | Reaction Time (seconds) |
|---|---|---|---|
| None | 0 | 64 | 64 |
| Nickel | 1 | 96 | 48 |
| Platinum | 2 | 128 | 64 |
| Uranium | 3 | 192 | 24 |
| Osmium | 4 | 256 | 16 |
| FeCo | 5 | 256 | 8 |
| Ruthenium | 6 | 256 | 4 |
| Quantum | 7 | 256 | 1 |

Advanced catalysts significantly increase parallel count and shorten reaction time. The Quantum catalyst (level 7) achieves 256 parallel, 1 second reaction, but requires rare materials to craft.

> ℹ️ **Note:** Steam and refinery gas must be supplied simultaneously — neither can be missing. It is recommended to establish a stable refinery gas supply line.

---

## 11. Reinforced Brick Blast Furnace (加固砖高炉, RBBF)

<img src="images/MTEReinforcedBrickBlastFurnace.png" width="400" alt="Reinforced Brick Blast Furnace">

| Parameter | Value |
|---|---|
| Class Name | MTEReinforcedBrickBlastFurnace |
| Structure Size | 3×3×5 |
| Tier | Single-tier (no Bronze/Steel grading) |
| Parallel Count | 1-4 (scales with furnace temperature, +1 per 25% heat, cap 4) |
| Base Speed | 1.0x-1.5x (recipe duration ÷ (1 + 0.5 × furnace temp), 1.5x speed at 100% temp) |
| Heat Acceleration | Higher furnace temp = shorter recipe time (see formula above) |
| Heat-up Rate | +0.01%/s (when running) |
| Cool-down Rate | -1%/s (when idle) |
| Temperature Range | 0-100% |
| Steam Consumption | None (no power required) |
| Maintenance | None |
| RecipeMap | RecipeMaps.primitiveBlastRecipes (GT5U primitive blast furnace recipes) |
| Structure Materials | Solid Steel Casing ×9, Steel Firebox Casing ×9, Firebricks ×24 |
| Controller Position | Middle layer, front center |
| Input/Output | Accepts normal or steam-plate input/output buses |
| Special | Built-in furnace temperature mechanism; no maintenance hatch, muffler hatch, air input, or pressure steam input required |

### Working Mechanism

The Reinforced Brick Blast Furnace is a single-tier primitive blast furnace that uses the GT5U vanilla primitive blast furnace recipe map (`RecipeMaps.primitiveBlastRecipes`), driven by a furnace temperature mechanism that controls parallel count and recipe acceleration. It requires no steam power, no maintenance hatch, no air input, and no pressure steam input — it runs autonomously on its steel-reinforced brick structure.

**Temperature Mechanism**: Furnace temperature rises from 0% to 100%; +0.01%/s when running, -1%/s when idle (cool-down is very fast, so continuous operation is recommended to maintain temperature).

**Parallel Calculation**: Base parallel is 1; each 25% furnace temperature grants an additional +1 parallel, up to 4. That is: 0% temp = 1 parallel, 25% temp = 2 parallel, 50% temp = 3 parallel, 75%-100% temp = 4 parallel.

**Speed Calculation**: Recipe duration ÷ (1 + 0.5 × furnace temp). At 0% temp it runs at 1.0x speed; at 100% temp it runs at 1.5x speed (recipe time reduced to 1/1.5 ≈ 0.667).

**Structure Materials**: Solid Steel Casing ×9, Steel Firebox Casing ×9, and Firebricks ×24 form the 3×3×5 structure; the controller is located in the middle layer, front center.

**Input/Output**: Accepts normal or steam-plate input/output buses; no special hatches required.

> **Tip:** Cool-down is extremely fast (-1%/s); idling will quickly lose furnace temperature, causing parallel count and speed to fall off. It is recommended to keep it fed and running continuously to maintain high furnace temperature.

---

[Back to Machines Overview](Machines-Overview_EN)

