# Enhanced Machines (14 machines)

> Current player notes (v1.20.98): compatible with GTNH 2.9.0 beta-1–3 / RC-1–2; compile target RC-2 (GT5U205). Current inheritance and guide entries are updated, while dimensions, parallel counts and formulas retain their v1.20.8 review boundary. New exploration and resource uses: [Prosperity](Prosperity-Dimension_EN) and [industrial fluids](Industrial-Fluids_EN).

This page groups 14 processing, steam supply, power, hub and singularity machines by gameplay. It is not one source inheritance family. Most current processing machines use MTEGTSRMultiBlockBase, hubs use MTEHubArrayBase, the turbine uses MTESingularityModeMachineBase and singularity processing uses MTESingularityMachineBase.

Back to [Machines Overview](Machines-Overview_EN).

> See the separate [TCDS](Dense-Steam-Generator_EN) and [spacetime calibration engineering](Spacetime-Calibration_EN) guides. Calibration is a LuV electrical utility, outside steam acceleration mechanics.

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
12. [Steam Singularity Entangler](#12-steam-singularity-entangler)
13. [Critical Entangled Singularity Stabilizer](#13-critical-entangled-singularity-stabilizer)
14. [Dense State Steam Manipulator](#14-dense-state-steam-manipulator)

---

## 1. Steam Hub Array (蒸汽枢纽阵列, SHA)

<img src="images/MTESteamHubArray-T1.png" width="200" alt="Steam Hub Array T1"><img src="images/MTESteamHubArray-T2.png" width="200" alt="Steam Hub Array T2"><img src="images/MTESteamHubArray-T3.png" width="200" alt="Steam Hub Array T3"><br>

| Parameter | Value |
|---|---|
| MetaTileEntityID | STEAM_HUB_ARRAY (6) |
| Class Name | MTESteamHubArray |
| Structure Size | 9×32×9 (variable height 3~32: CAP+BASE+1-30 STACK, total height 3~32 layers) |
| Tier | 3-tier: Bronze(1) / Steel(2) / TungstenSteel(3) |
| Steam Type | Normal+Dense+Supercritical (Tier 3 + reinforced chip unlocks any steam fluid) |
| Auto Output Rate | 1,000,000 L/tick (= 20,000,000 L/s, true L/s since v1.10.64) |
| Node Transmission Rate | By node effective interaction rate (since v1.10.61; Steam/Reinforced/Overpressure nodes 2M/8M/64M L per 20tick, reinforced upgraded in v1.10.64) |
| Storage Unit Capacity | Normal 320M L / Reinforced 1.28G L / Overpressure 20.48G L |
| Storage Unit Limit | 25 × mStackCount (1-30 layers = 25-750 units) |
| Max Total Capacity | 307.2T L (750 overpressure units × 20.48G L × reinforced chip ×20) |
| RecipeMap | None (Hub type) |
| Parallel Count | N/A |
| Controller Slot | HubSingularityChip (capacity ×5, enables node binding) / ReinforcedHubSingularityChip (Tier 3: capacity ×20 + accepts any steam + allows overpressure node binding) |
| Tier-Storage Unit Strict Correspondence | Bronze can only use Normal units / Steel can only use Reinforced units / TungstenSteel must use Overpressure units (at least 1) |
| Special | Does not consume steam; transmits with bound nodes every 20tick; screwdriver right-click toggles overflow input mode; node binding consumes singularities (Steam 0 / Reinforced 1 / Overpressure 8) |

### Working Mechanism

The Steam Hub Array is the core hub for steam storage and distribution, supporting variable-height structures (1-30 STACK layers), with capacity scaling linearly with layer count.

**Storage Units**: Must strictly correspond to Tier. Bronze can only use Normal units (320M L), Steel can only use Reinforced units (1.28G L), TungstenSteel must use Overpressure units (20.48G L, at least 1). Up to 25 units per layer; 1-30 layers can accommodate 25-750 units.

**Capacity Multiplier Chips**: Placing a chip in the controller slot multiplies capacity — HubSingularityChip ×5, ReinforcedHubSingularityChip ×20. Max total capacity = 750 overpressure units × 20.48G L × 20 = 307.2T L.

**Node Binding**: Enabled by placing a chip in the controller slot. Normal chip binds steam nodes (consumes 0 singularities), reinforced chip binds reinforced nodes (consumes 1 singularity), overpressure node binding consumes 8 singularities.

**Tier 3 Privileges**: ReinforcedHubSingularityChip unlocks capacity ×20, accepts any steam fluid, and allows overpressure node binding.

**Does Not Consume Steam**: The hub itself does not consume steam; it only serves as a storage and transmission center. Every 20tick it transmits with bound nodes at each node's effective interaction rate.

---

## 2. Water Hub Array (蓄水枢纽阵列, WHA)

<img src="images/MTEWaterHubArray-T1.png" width="220" alt="Water Hub Array T1"><img src="images/MTEWaterHubArray-T2.png" width="220" alt="Water Hub Array T2"><br>

| Parameter | Value |
|---|---|
| MetaTileEntityID | WATER_HUB_ARRAY (7) |
| Class Name | MTEWaterHubArray |
| Structure Size | 7×7×2-31 (BASE+1-30 STACK, total height 2~31 layers) |
| Tier | 3-tier: Bronze(1) / Steel(2) / TungstenSteel(3) |
| Auto Output Rate | 64,000 L/tick (= 1,280,000 L/s, true L/s since v1.10.64) |
| Node Transmission Rate | By node effective interaction rate (since v1.10.61; Universal Fluid Cache Node 64,000 L per 20tick, upgraded in v1.10.64) |
| Storage Unit Capacity | Normal 1.28M L / Reinforced 5.12M L / Overpressure 20.48M L |
| Storage Unit Limit | 9 × mStackCount (1-30 layers = 9-270 units) |
| Max Total Capacity | 110.59G L (270 overpressure units × 20.48M L × reinforced chip ×20) |
| Accepted Fluids | Any fluid (one fluid type per hub at a time, single-type lock) |
| RecipeMap | None |
| Cross-Dimension | Cross-dimension transmission supported |
| Controller Slot | HubSingularityChip (capacity ×5, enables node binding) / ReinforcedHubSingularityChip (tier 3: capacity ×20, takes priority over ×5, allows overpressure node binding) |
| Special | Universal Fluid Cache Node family binding consumes 0 singularities |

### Working Mechanism

The Water Hub Array is the storage and distribution center for universal fluids, with a structure similar to the Steam Hub Array but smaller in scale. It accepts any registered fluid (one fluid type per hub at a time, constrained by the `mStoredFluidType` single-type lock).

**Storage Units**: Normal unit 1.28M L, Reinforced unit 5.12M L, Overpressure unit 20.48M L (tier-unit strict correspondence: Bronze can only use normal units / Steel only reinforced units / TungstenSteel must use overpressure units, at least 1). Up to 9 units per layer; 1-30 layers can accommodate 9-270 units.

**Capacity Multiplier Chip**: Placing a HubSingularityChip in the controller slot multiplies capacity ×5; on tier 3 (TungstenSteel) the ReinforcedHubSingularityChip grants ×20 (taking priority over ×5) and unlocks overpressure node binding. Max total capacity = 270 overpressure units × 20.48M L × 20 = 110.59G L (with the reinforced chip ×20).

**Transmission Limit**: Cross-dimension transmission is supported. The hub transmits with bound nodes at each node's effective interaction rate (since v1.10.61); the Universal Fluid Cache Node's base interaction rate is 64,000 L per 20tick (upgraded in v1.10.64).

**Node Binding**: Universal Fluid Cache Node family binding consumes 0 singularities, very low cost; the Overpressure Universal Fluid Cache Node requires a tier 3 hub + the reinforced chip (still no singularity cost).

---

## 3. Large Coke Oven (大型焦炉, LCO)

<img src="images/MTELargeCokeOven-T1.png" width="220" alt="Large Coke Oven T1"><img src="images/MTELargeCokeOven-T2.png" width="220" alt="Large Coke Oven T2"><br>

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

<img src="images/MTESiemensMartinFurnace.png" width="300" alt="Siemens-Martin Furnace">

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
| Heat-up Time | \~4,000 ticks (\~200 seconds) |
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

<img src="images/MTELargeGeothermalSteamBoiler-T1.png" width="220" alt="Large Geothermal Steam Boiler T1"><img src="images/MTELargeGeothermalSteamBoiler-T2.png" width="220" alt="Large Geothermal Steam Boiler T2"><br>

| Parameter | Value |
|---|---|
| MetaTileEntityID | LARGE_GEOTHERMAL_STEAM_BOILER (16) |
| Class Name | MTELargeGeothermalSteamBoiler |
| Structure Size | 7×8×7 (8 layers × 7 rows × 7 columns, GTUDK export) |
| Tier | Bronze(1) / Steel(2) |
| Max Steam Output | Bronze=60,000 L/s / Steel=150,000 L/s (doubled at 200% heat in overpressure mode: 120,000 / 300,000 L/s) |
| Heat-up Rate | Bronze=0.012%/s / Steel=0.006%/s; ×0.2 more in overpressure mode |
| Cool-down Rate | 0.2%/s (×2 = 0.4%/s in overpressure mode) |
| Base Recipe Time | 60 ticks; heated: Bronze=200 / Steel=100 / Chip=80 ticks |
| Lava Consumption | 1,000 mB per operation; cold 333 mB/s, at full heat Bronze=100 / Steel=200 / Chip=250 mB/s |
| Steam/Water Ratio | 160:1 |
| Overpressure Mode | Screwdriver right-click toggle (requires heat ≥100%); heat cap 200%; heat-up ×0.2, cool-down ×2; auto-disables when heat drops below 100% |
| Calcification | 1h delay (CALCIFICATION_DELAY_TICKS=72,000); Bronze 12h / Steel 4h / Steel+Overheat Chip 2h to full; overpressure + normal water: delay skipped, increment ×20 (full in 1/20 time: 36min / 12min / 6min); output drops to 1% when fully calcified, owner reminded every 10 minutes; distilled water does not calcify |
| RecipeMap | GTSRRecipeMaps.geothermalSteamBoilerRecipes |
| Byproducts (no chip, 9 types) | Obsidian 20% / Ash Dust 10% / Sulfur Dust 8% / Tantalite Dust 4% / Alumina Dust 6% / Copper Ingot 2% / Tin Ingot 1% / Silver Ingot 0.5% / Gold Ingot 0.35% |
| Byproducts (with chip, 12 types) | Additional + Phosphorus Dust 0.1% / Rutile Dust 0.05% / Scheelite Dust 0.02% |
| Chip | GeothermalOverheatChip (Steel only): produces superheated steam, slower heat-up (0.004%/s), recipe time 80 ticks |
| Water-Shutdown | Auto-stops when water/distilled water runs out (steam production blocked), requires manual restart (soft hammer or GUI power switch) |

### Working Mechanism

The Large Geothermal Steam Boiler consumes lava to produce steam and is the main steam source in the steam age. Steam/water ratio is 160:1 (1 unit of water evaporates into 160 units of steam).

**Output**: Bronze up to 60,000 L/s, Steel up to 150,000 L/s. Each operation consumes 1,000 mB of lava; cold state (60 ticks/operation) burns 333 mB/s; at full heat the recipe time shortens — Bronze 100 mB/s, Steel 200 mB/s, Overheat Chip 250 mB/s.

**Heat-up Rates**: Bronze 0.012%/s, Steel 0.006%/s, Overheat Chip 0.004%/s; cool-down 0.2%/s when idle.

**Overpressure Mode**: After heat reaches 100%, toggle with screwdriver right-click. Heat cap opens to 200% (heat-up ×0.2, cool-down ×2), and steam output scales linearly with heat up to 2× (Bronze 120,000 / Steel 300,000 L/s). When heat drops below 100%, overpressure mode auto-disables with a one-time chat notice.

**Calcification Mechanism**: Using normal water causes calcification, with a 1-hour delay (CALCIFICATION_DELAY_TICKS=72,000). Bronze fills with calcification in 12 hours, Steel in 4 hours, and Steel with the Overheat Chip in 2 hours. In overpressure mode the delay is skipped and the increment is ×20 (full calcification in 1/20 of the time: 36min / 12min / 6min). When fully calcified, steam output drops to 1% and the owner receives a chat reminder every 10 minutes. Using distilled water does not calcify.

**Byproducts**: Without a chip, produces 9 byproducts (Obsidian 20% as main). With GeothermalOverheatChip (Steel only), produces 3 additional rare byproducts (Phosphorus, Rutile Dust, Scheelite Dust), totaling 12.

**Overheat Chip**: Steel with GeothermalOverheatChip produces superheated steam, but heat-up is slower (0.004%/s) and recipe time extended to 80 ticks (250 mB/s at full heat).

**Water-Shutdown**: When water/distilled water is exhausted, the machine auto-stops (`mWaterStop` blocks steam production and cools down) with a one-time no-water chat notice; it must be manually restarted (soft hammer right-click or GUI power switch).

> **Tip:** Using distilled water avoids calcification issues. It is recommended to prioritize distilled water supply.

---

## 6. Mega Steam Turbine Array (巨型蒸汽轮机机组, MSTA)

<img src="images/MTEMegaSteamTurbineArray-T1.png" width="200" alt="Mega Steam Turbine Array T1"><img src="images/MTEMegaSteamTurbineArray-T3.png" width="200" alt="Mega Steam Turbine Array T3"><img src="images/MTEMegaSteamTurbineArray-T6.png" width="200" alt="Mega Steam Turbine Array T6"><br>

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
| Cycle Overlimit Chip | SteamTurbineCycleOverlimitChip (controller slot): active when installed AND 4 extra stack groups (max-height structure); steam efficiency factors accumulate within the same steam family (SH 1.0→1.5, SC 1.0→2.5; Dense SH→1.5, Dense SC→2.5), boosting EU per liter; the multiplier applies to the output side only — steam consumption is unchanged (EU/L converted in sync) |
| Singularity Mode Trigger | Steam Entangled Singularity / Critical Steam Entangled Singularity in input buses, each lasts 200s (critical consumed first; checked once per second; seamless refill on expiry by current mode's fuel) |
| Singularity Mode Effects | Steam Entangled: power ×2, max efficiency +100%, steam savings +15%; Critical: power ×5, max efficiency +200%, steam savings +20% |
| Dynamo | Supports MTEHatchDynamo and MTEHatchDynamoMulti |

### Working Mechanism

The Mega Steam Turbine Array is GTSR's main power generation machine, supporting 12 Tier levels and 7 steam types. Variable-height structure (0-4 STACK); more groups mean more power generation.

**Power Generation Formula**: Base EU/t = V[tier] × global power parameter × groupCount × steamEffFactor. Actual EU/t = Base EU/t × (current efficiency / 10000). Higher Tier, more groups, and higher steam grade all mean more power generation.

**Global Power Parameter**: Default 10 (100%). Screwdriver right-click on the controller cycles 10→8→6→4→2→10. Lowering the parameter reduces base output but also changes base steam savings: 10→20%, 8→15%, 6→10%, 4→5%, 2→0%.

**Steam Efficiency**: Normal steam factor 0.5, superheated/supercritical factor 1.0. Dense variants contain more EU per liter (euPerL=500/1000/1000).

**Max Efficiency Cap**: Dense supercritical steam base 30000, normal steam base 15000. +1000 (+10%) per extra group, +500 (+5%) advanced Gear, +1000 (+10%) Titanium Pipe, +2500 (+25%) TungstenSteel Pipe, +500 (+5%) per Tier above 1.

**Tier 6+ Unlock**: Required to use Dense and SC (supercritical) steam variants.

**Steam Savings Rate**: Base savings depends on global power parameter, plus structural bonuses (+5% per extra group, +2.5% advanced Gear, +2.5% Titanium Pipe, +7.5% TungstenSteel Pipe). In Singularity Mode, Steam Entangled adds +15% and Critical adds +20%.

**Steam Priority**: Automatically prioritizes consuming higher-grade steam (Dense Supercritical > Supercritical > Dense Superheated > Dense > Superheated > Normal).

**Cycle Overlimit Chip**: When SteamTurbineCycleOverlimitChip is installed in the controller slot and the structure has 4 extra stack groups (max height), the chip activates: steam efficiency factors accumulate within the same steam family — Superheated 1.0+0.5=1.5, Supercritical 1.0+1.0+0.5=2.5 (Dense family likewise 1.5/2.5), increasing EU generated per liter of steam.

**Singularity Mode**: Checks input buses once per second. When not in a mode, it first consumes 1 Critical Steam Entangled Singularity (mode 2), otherwise 1 Steam Entangled Singularity (mode 1); each singularity lasts 200s (SINGULARITY_DURATION_TICKS=4000). When the countdown expires, it seamlessly refills with the current mode's fuel; only exits the mode if refill fails. Steam Entangled mode: base EU/t ×2, max efficiency cap +100%, steam savings +15%; Critical mode: power ×5, max efficiency +200%, steam savings +20%.

---

## 7. Large Solar Overpressure Array (大型太阳能超压阵列, LSOA)

<img src="images/MTELargeSolarOverpressureArray-T1.png" width="200" alt="Large Solar Overpressure Array T1"><img src="images/MTELargeSolarOverpressureArray-T2.png" width="200" alt="Large Solar Overpressure Array T2"><img src="images/MTELargeSolarOverpressureArray-T3.png" width="200" alt="Large Solar Overpressure Array T3"><br>

| Parameter | Value |
|---|---|
| MetaTileEntityID | LARGE_SOLAR_OVERPRESSURE_ARRAY (15) |
| Class Name | MTELargeSolarOverpressureArray |
| Structure Size | 30×27×7 (810 blocks footprint) |
| Tier | 3-tier: Bronze(1) / Steel(2) / Silver(3) |
| Metal Block Tiers | Gold Block (T1) / Nickel sBlockMetal5:4 (T2) / Silver sBlockMetal6:10 (T3) |
| Glass | Normal Glass / GT5U Reinforced Glass (sBlockGlass1:10, IC2 alloy glass compatible) |
| Steam Output Type | Bronze/Steel=Normal / Silver=Superheated Steam |
| Base Output | T1=120,000 L/s / T2=180,000 L/s / T3=240,000 L/s |
| Max Boosted Output | T1=480,000 / T2=720,000 / T3=960,000 L/s (total multiplier ×4.0: base 100% + solar extra up to +200% + overpressure extra up to +100%) |
| Steam/Water Ratio | 160:1 |
| Overpressure Mode | Screwdriver right-click toggle (requires heat ≥100%); heat cap 200%; heat-up ×0.2, cool-down ×2; auto-disables when heat drops below 100% |
| Calcification | 1h delay; T1=12h, T2=4h, T3=2h (full); overpressure + normal water: delay skipped, increment ×20 (full in 1/20 time: 36min / 12min / 6min); output drops to 1% when fully calcified, owner reminded every 10 minutes; distilled water does not calcify |
| Solar Boiler Boost | Place single-block solar boilers in the controller slot: Advanced Solar Boiler +2.0x per full stack of 64, Simple Solar Boiler +1.0x per full stack of 64 (solar multiplier up to 3.0x, extra +200%) |
| Amplification Formula | Total multiplier = 1 + solar extra (booster-1) + overpressure extra (heat above 100%) = solarBooster + mHeat - 1.0 (additive) |
| Weather Requirement | Requires clear weather + daytime + sky visible (top-surface sun ratio affects output and heating; ratio 0 stops heating) |
| Decalcification | Manual decalcification available in GUI (or sneak right-click) |
| Water-Shutdown | Auto power-off when water/distilled water runs out (disableWorking), requires manual restart (soft hammer or GUI power switch) |

### Working Mechanism

The Large Solar Overpressure Array uses solar energy to evaporate water and produce steam, an eco-friendly steam source. Requires clear weather, daytime, and sky visibility (no obstruction) to operate.

**Output**: T1 produces 120,000 L/s normal steam, T2 produces 180,000 L/s, and T3 (Silver) produces 240,000 L/s superheated steam.

**Solar Boiler Boost**: Place single-block solar boilers in the GUI controller slot to amplify steam output — the Advanced Solar Boiler (HP Solar Boiler) provides +2.0x per full stack of 64, while the Simple Solar Boiler (Bronze Solar Boiler) provides +1.0x per full stack of 64, solar multiplier up to 3.0x (extra +200%).

**Overpressure Mode**: After heat reaches 100%, toggle with screwdriver right-click. Heat cap opens to 200% (heat-up ×0.2, cool-down ×2); auto-disables when heat drops below 100%.

**Amplification Formula** (additive): Total multiplier = 1 + solar extra boost (booster-1) + overpressure extra boost (heat above 100%) = solarBooster + mHeat - 1.0. Heat at 200% contributes only +100% extra; combined with the 3.0x solar boiler, the max total multiplier is ×4.0 (extra +300%), i.e. T1=480,000 / T2=720,000 / T3=960,000 L/s.

**Calcification**: Using normal water causes calcification after a 1-hour delay; T1 fills in 12 hours, T2 in 4 hours, T3 in 2 hours. In overpressure mode the delay is skipped and the increment is ×20 (full calcification in 1/20 of the time: 36min / 12min / 6min). When fully calcified, steam output drops to 1% and the owner receives a chat reminder every 10 minutes. Distilled water does not calcify. Manual decalcification is available in the GUI (sneak right-click works too).

**Metal Blocks and Glass**: The structure requires tier-matched metal blocks (Gold Block/Nickel/Silver) and glass (normal or GT5U reinforced glass).

**Water-Shutdown**: When water/distilled water is exhausted, the machine auto power-offs (`disableWorking()`) with a one-time no-water chat notice; it must be manually restarted (soft hammer right-click or GUI power switch).

> ⚠️ **Warning:** Must have clear weather, daytime, and sky visibility (no block obstruction) to operate. Recommended to deploy in open-air areas.

---

## 8. Kinetic Processing Array (动力加工阵列, KPA)

<img src="images/MTEKineticProcessingArray-T1.png" width="220" alt="Kinetic Processing Array T1"><img src="images/MTEKineticProcessingArray-T5.png" width="220" alt="Kinetic Processing Array T5"><br>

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

<img src="images/MTEGearSteamCompressor-T1.png" width="220" alt="Gear Steam Compressor T1"><img src="images/MTEGearSteamCompressor-T2.png" width="220" alt="Gear Steam Compressor T2"><br>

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

<img src="images/MTEAmmoniaPlant.png" width="300" alt="Ammonia Plant">

| Parameter | Value |
|---|---|
| MetaTileEntityID | AMMONIA_PLANT (32) |
| Class Name | MTEAmmoniaPlant |
| Structure Size | 10×14×13 |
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
| Nickel | 1 | 64 | 64 |
| Platinum | 2 | 96 | 48 |
| Uranium | 3 | 128 | 64 |
| Osmium | 4 | 192 | 24 |
| FeCo | 5 | 256 | 16 |
| Ruthenium | 6 | 256 | 8 |
| Quantum | 7 | 256 | 1 |

Advanced catalysts significantly increase parallel count and shorten reaction time. The Quantum catalyst (level 7) achieves 256 parallel, 1 second reaction, but requires rare materials to craft.

> ℹ️ **Note:** Steam and refinery gas must be supplied simultaneously — neither can be missing. It is recommended to establish a stable refinery gas supply line.

---

## 11. Reinforced Brick Blast Furnace (加固砖高炉, RBBF)

<img src="images/MTEReinforcedBrickBlastFurnace.png" width="220" alt="Reinforced Brick Blast Furnace">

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

## 12. Steam Singularity Entangler (蒸汽奇点纠缠装置, SSE)

<img src="images/MTESteamSingularityEntangler.png" width="340" alt="Steam Singularity Entangler">

| Parameter | Value |
|---|---|
| MetaTileEntityID | STEAM_SINGULARITY_ENTANGLER (202) |
| Class Name | MTESteamSingularityEntangler (extends MTESingularityMachineBase) |
| Structure Size | 24×30×23 (Tier 1 structure) |
| Tier | Tier 1 (single-tier, steel) |
| Structure Materials | Solid Steel Casing (sBlockCasings2:0, hatch positions), Steel Pipe (sBlockCasings2:13), Steel Frame, Reinforced Glass |
| Heat Formula | y = 0.005x/(x+200000), cap 0.5%/cycle; actual heat = steam coefficient × y |
| Steam Coefficients | 0.5 (Normal) / 1.0 (Superheated) / 2.0 (Supercritical), normal (non-dense) variants only |
| Heat Decay | 1%/s (when stopped or no steam, HEAT_DECAY_PER_SECOND=0.01) |
| Output | At 100% heat, resets to 0 and produces 1 Steam Entangled Singularity |
| Steam Devouring | Each cycle devours all steam of the highest grade in input hatches (steam cooling disabled) |
| RecipeMap | GTSRRecipeMaps.steamSingularityEntanglerRecipes (NEI display only, 3 recipes) |
| Hatch | Steam Hatch / Pressure Steam Hatch / Input Hatch / Mega Overpressure Steam Input Hatch (ME-compatible) + Output Bus (required) |
| Runaway Singularity | White entanglement singularity animation at the structure core (pure visual, no attraction/destruction/absorption; range 9, fx radius 40) |
| Singularity Fuel | The produced Steam Entangled Singularity can fuel other machines (e.g., 200s each in the Dense State Steam Manipulator) |

### Working Mechanism

The Steam Singularity Entangler (SSE) is the starting point of the singularity machine line: it devours steam from input hatches, accumulates heat via a saturation function, and produces Steam Entangled Singularities when full. No EU required.

**Heat Accumulation**: One 20-tick cycle devours all steam of the highest grade (Steam/Superheated/Supercritical) in the input hatches; heat gain = steam coefficient × 0.005 × x/(x+200000) (x = devoured amount this cycle, L). Steam coefficients: Normal 0.5, Superheated 1.0, Supercritical 2.0. When multiple grades coexist, only the highest is processed. Heat gain is capped at 0.5%/cycle (1s), so reaching 100% takes ≥200 cycles.

**Heat Decay**: When the machine is stopped (including soft-hammer off) or has no steam, heat decays 1% per second.

**Output**: At 100% heat, heat resets to 0 and 1 Steam Entangled Singularity is output (output bus capacity is probed first; the threshold branch is skipped if it cannot fit, preventing VOIDed singularities).

**NEI Recipes**: 3 display recipes (Steam/Superheated Steam/Supercritical Steam → Steam Entangled Singularity, eut=0; actual logic runs in checkProcessing).

**Singularity Animation**: While running, a white entanglement singularity animation is generated at the structure core (pure visual). It disappears when the machine is stopped, idle, or the structure is destroyed.

---

## 13. Critical Entangled Singularity Stabilizer (临界纠缠奇点稳定装置, CSC)

<img src="images/MTECriticalSingularityCompressor.png" width="340" alt="Critical Entangled Singularity Stabilizer">

| Parameter | Value |
|---|---|
| MetaTileEntityID | CRITICAL_SINGULARITY_COMPRESSOR (200) |
| Class Name | MTECriticalSingularityCompressor (extends MTESingularityMachineBase) |
| Structure Size | 27×27×21 (Tier 2 structure) |
| Tier | Tier 2 (reinforced rhodium-plated palladium structure) |
| Structure Materials | Reinforced Rhodium-Plated Palladium Casing (sBlockCasings8:6, hatch positions), BartWorks Tiered Glass 3 (BW_TieredGlass:3), Rhodium-Plated Palladium Frame (bw.frames:88), etc. |
| Heat Formula | y = 0.005x/(x+5000), cap 0.5%/cycle; actual heat = steam coefficient × y |
| Steam Coefficients | 0.5 (Dense Steam) / 1.0 (Dense Superheated) / 2.0 (Dense Supercritical); accepts dense-state variants only (isDenseSteamOnly) |
| Heat Decay | 1%/s (when stopped or no steam) |
| Output | At 100% heat, resets to 0 and produces 1 Critical Steam Entangled Singularity |
| RecipeMap | GTSRRecipeMaps.criticalSingularityCompressorRecipes (NEI display only, 3 recipes) |
| Hatch | Steam Hatch / Pressure Steam Hatch / Input Hatch / Mega Overpressure Steam Input Hatch + Input Bus (optional since v1.11.19) + Output Bus (required); Output Hatch optional |
| Runaway Singularity | Gray entanglement singularity animation at the structure core (rendered whenever the structure is formed, even when stopped; range 9, fx radius 40) |

### Working Mechanism

The Critical Entangled Singularity Stabilizer (CSC) is the higher-tier machine of the SSE line: it devours higher-grade dense-state steam and produces Critical Steam Entangled Singularities when heat is full.

**Heat Accumulation**: Each 20-tick cycle devours all steam of the highest grade (Dense Steam/Dense Superheated/Dense Supercritical) in the input hatches; heat gain = steam coefficient × 0.005 × x/(x+5000) (x = devoured amount this cycle, L). Steam coefficients: Dense Steam 0.5, Dense Superheated 1.0, Dense Supercritical 2.0. The half-saturation point is 5,000 L and heat gain is capped at 0.5%/cycle. When multiple grades coexist, only the highest is processed.

**Heat Decay**: When the machine is stopped or has no steam, heat decays 1% per second.

**Output**: At 100% heat, heat resets to 0 and 1 Critical Steam Entangled Singularity is output (output bus capacity is probed first).

**NEI Recipes**: 3 display recipes (Dense Steam/Dense Superheated Steam/Dense Supercritical Steam → Critical Steam Entangled Singularity, eut=0).

**Hatch Requirements**: Steam Hatch / Pressure Steam Hatch / Input Hatch / Mega Overpressure Steam Input Hatch (steam input) and Output Bus are mandatory; the Input Bus is optional (`requiresInputBus()`=false since v1.11.19, reserved as a singularity-mode outlet — placeable but not required); Output Hatch is optional.

**Singularity Animation**: The gray entanglement singularity is rendered whenever the structure is formed (overriding the default "only while working" condition) — it also renders while stopped or soft-hammered, and only disappears when the structure is destroyed.

---

## 14. Dense State Steam Manipulator (致密态蒸汽操控装置, DSM)

<img src="images/MTEDenseStateManipulator.png" width="340" alt="Dense State Steam Manipulator">

| Parameter | Value |
|---|---|
| MetaTileEntityID | DENSE_STATE_MANIPULATOR (201) |
| Class Name | MTEDenseStateManipulator (extends MTESingularityMachineBase) |
| Structure Size | 21×30×11 (Tier 2 structure) |
| Tier | Tier 2 (reinforced rhodium-plated palladium structure) |
| Structure Materials | Reinforced Rhodium-Plated Palladium Casing (sBlockCasings8:6, hatch positions), BartWorks Tiered Glass 3 (BW_TieredGlass:3), Rhodium-Plated Palladium Frame (bw.frames:88), etc. |
| Mode | Compress (default) / Decompress, toggled by screwdriver right-click (resets fuel and accumulation on switch) |
| Compression | 1000:1 — devours normal steam (Steam/Superheated/Supercritical) → outputs the corresponding dense variant (Dense Steam/Dense Superheated/Dense Supercritical) |
| Decompression | 1:1000 — devours dense steam → outputs the corresponding normal steam |
| Fuel | Dual type: Normal (Steam Entangled Singularity, 20% output loss) / Critical (Critical Steam Entangled Singularity, no loss), 200s each (SINGULARITY_DURATION_TICKS=4000); countdown continues while off, singularity consumed only while working |
| Accumulation | Output accumulates as a real number (NBT-persisted), integer parts are output; grade switches convert proportionally by grade ratio |
| RecipeMap | GTSRRecipeMaps.denseStateManipulatorRecipes (NEI display only, 6 recipes: 3 compress + 3 decompress) |
| Hatch | Steam Hatch / Pressure Steam Hatch / Input Hatch + Input Bus (singularity fuel, required) + Output Hatch (required) |
| Runaway Singularity | Two locator positions (left white range 14 fx 30 / right gray range 8 fx 10), rendered whenever the structure is formed |
| Special | Devours all steam in input hatches; no heat system (output unaffected by heat) |

### Working Mechanism

The Dense State Steam Manipulator (DSM) compresses or decompresses between normal steam and dense steam — a Tier 2 steam conversion machine. It supports Steam, Superheated Steam, Supercritical Steam and their dense counterparts, consuming Steam Entangled Singularities to keep running.

**Compression Mode** (default): Each cycle devours all steam of the highest grade in the input hatches and accumulates dense-steam equivalents at 1000:1, outputting the integer part to the Output Hatch (e.g., 1000 L steam → 1 L dense steam).

**Decompression Mode**: Toggle with screwdriver right-click. Each cycle devours all dense steam of the highest grade and accumulates normal-steam equivalents at 1:1000, outputting the integer part (e.g., 1 L dense steam → 1000 L steam). Switching modes resets the fuel countdown and accumulated amount.

**Singularity Fuel**: Runs in two singularity modes — Normal mode consumes Steam Entangled Singularities (20% output loss), Critical mode consumes Critical Steam Entangled Singularities (no loss); each provides 200s (SINGULARITY_DURATION_TICKS=4000). The countdown continues while off, but singularities are consumed only while working; the machine stops when the countdown expires without fuel. Outputs smaller than 1 unit accumulate across cycles.

**NEI Recipes**: 6 display recipes (3 compression: 1000 L normal steam → 1 L dense steam; 3 decompression: 1 L dense steam → 1000 L normal steam, eut=0).

**Hatch Requirements**: Steam Hatch / Pressure Steam Hatch / Input Hatch (steam), Input Bus (singularity fuel) and Output Hatch (steam output) are all mandatory.

**Singularity Animation**: While running, the two runaway singularity locator positions continuously generate runaway singularity animations (left white, right gray; pure visual); they disappear immediately when the machine stops or the structure fails.

---

[Back to Machines Overview](Machines-Overview_EN)

---



[Back to Home](Home) | [中文](Enhanced-Machines_CN)

> Documentation update: v1.20.98 | Date: 2026-10-07 | Player notes and navigation updated; historical numeric data retains its stated review boundary, without a full source or gameplay audit claim.
