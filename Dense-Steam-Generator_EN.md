# Thermochemical Dense Steam Generator (TCDS)

> [Back to Home](Home)

The Thermochemical Dense Steam Generator (TCDS) is GTSR's **24th multiblock machine** (introduced in v1.20.2, MTE ID 109 / absolute 14809): a giant steam boiler that devours any combustible fluid — 210,000 L/t of standard steam at 100% heat, doubled to 420,000 L/t at 200% heat; insert a Dense Steam Chip to switch the output to dense steam.

> 📷 Image placeholder: multiblock structure and formed preview

## Table of Contents

1. [Positioning](#1-positioning)
2. [Multiblock Structure](#2-multiblock-structure)
3. [Core Mechanics](#3-core-mechanics)
4. [Output Tier Control](#4-output-tier-control)
5. [Fuels and Gas-Oil Synergy Combustion](#5-fuels-and-gas-oil-synergy-combustion)
6. [Obtaining the Recipes](#6-obtaining-the-recipes)
7. [Version History](#7-version-history)

---

## 1. Positioning

The TCDS processes no items — it does exactly one thing: converts the chemical energy of combustible fluids into massive amounts of steam. It accepts every fluid from GT5U's **gas turbine fuel table** (gas family) and **diesel / semi-fluid fuel tables** (liquid family), automatically picking the highest heat value; when both families are supplied it enters **gas-oil synergy combustion**, multiplying steam output up to 3.85x and pushing the heat cap to 250%. For steam-hungry consumers such as the Mineral Processing Cluster or hub networks, it is one of the largest primary steam sources available.

> ⚠️ **Explosion warning:** above 100% heat, running out of distilled water makes the machine explode on the spot. Keep the water supply continuously topped up.

---

## 2. Multiblock Structure

- **Structure size**: 12×11×28 (width × height × length; 11 layers × 28 rows × 12 columns), controller on the front center
- **Main blocks**: clean stainless steel machine casing (`gt.blockcasings4:1`) + stainless steel frame boxes (`gt.blockframes:306`)
- **Four hatch types, at least 1 each** (placed in casing positions; missing any type breaks formation): Maintenance Hatch, Muffler Hatch, Input Hatch, Output Hatch
- **Input hatch contents**: fuel fluids, air (gas form, 100 L of air per 1 L of fuel), distilled water (1 L yields 160 L of steam equivalent)
- **Internal air shafts**: the cavities through the middle of the structure are forced-air positions that emit steam particles while running (since v1.20.5)

---

## 3. Core Mechanics

| Parameter | Value |
|---|---|
| Standard steam output | 210,000 L/t at 100% heat; 420,000 L/t at 200% heat (scales linearly with heat) |
| Dense tier output | With a Dense Steam Chip inserted, outputs dense steam at a ÷1000 conversion (unified since v1.20.4) |
| Superheated tier check | Single fuel: heat value ≥350 (gas) / ≥450 (liquid) EU/L; synergy: gas ≥350 AND liquid ≥450 |
| Heat start | 0% (a fresh machine self-heats from zero) |
| Heat cap | 200% (synergy co-firing temperature adds up to +50 → 250%; a cap clamped to 0 cannot burn) |
| Heating rate | Settled every 20 ticks: running below 100% heat +0.5%; between 100% and the cap +0.01%; stopped −1% (floor 0%) |
| Fuel consumption (baseline) | (standard steam output ÷ fuel heat value) × 50% × (1 − discount) — **does not grow with heat** and is not multiplied by any supply ratio |
| Overheat discount | Each 1% heat above 100% multiplies total consumption ×0.995 (halved at 200% heat, ×0.25 at 250%) |
| Air consumption | Fuel burn rate ×100 L (supplied via input hatches; runs stop without air) |
| Water use | Steam output ÷160 (distilled water, supplied via input hatches; explodes on water shortage above 100% heat) |
| Steam buffer | Internal equivalent buffer cap of 840,000,000 L (about 100 s at full 200% output; production pauses for the tick without consuming fuel when full) |

**Binary shutdown on undersupply (v1.20.9)**: if fuel or air supply falls below the current tick's demand, the machine immediately shuts down and cools (no throttling, no output, no fluid consumed); it restarts automatically once supply recovers. A distilled-water shortage stops it the same way — and above 100% heat it explodes outright.

**Heat cap formulas** (supply ratio = available ÷ demand, not clamped at 1):

- Single-fuel mode: cap = min(tier heat cap, 100 × fuel supply ratio, 100 × air supply ratio)
- Synergy mode: chain cap = max(0, tier heat cap + co-firing temperature) (a cap ≤0 means the pairing cannot burn), then min-ed with 100 × fuel supply ratio and 100 × air supply ratio
- Supply barely covering 1× demand caps heat at the lower of 100% and the tier chain cap (on low tiers, the tier cap); heat above the cap coasts back down automatically, while supply headroom lifts the cap proportionally up to the chain cap

---

## 4. Output Tier Control

**Shift + screwdriver right-click** the controller to cycle the max output tier: **100% → 80% → 60% → 40% → 20% → 10% → 5% → 2% → 1% → 100%** (expanded from five tiers to nine in v1.20.9).

| Tier | Max heat cap | Output ceiling |
|---|---|---|
| 100% | 200% | 420,000 L/t |
| 80% | 160% | 336,000 L/t |
| 60% | 120% | 252,000 L/t |
| 40% | 80% | 168,000 L/t |
| 20% | 40% | 84,000 L/t |
| 10% | 10% | 21,000 L/t |
| 5% | 5% | 10,500 L/t |
| 2% | 2% | 4,200 L/t |
| 1% | 1% | 2,100 L/t |

- Max heat cap = 2 × tier for the first five tiers; for the last four (10/5/2/1) it equals the tier itself (90/95/98/99 points below the 100%-heat baseline)
- Output naturally caps at 210,000 × max heat cap% (equivalent to 420,000 × tier% for the first five tiers)
- The tier persists via NBT and survives breaking and re-placing the machine (v1.20.8's old five-tier values remain legal); a plain (non-sneak) right-click only shows a chat hint and does not switch
- The GUI shows the current tier and heat cap in real time, decomposing the co-firing temperature in synergy mode (e.g. `218% (200+18)`)
- Purpose: step the tier down when downstream consumers cannot absorb full output, instead of letting the buffer sit full and burn fuel for nothing

---

## 5. Fuels and Gas-Oil Synergy Combustion

### Fuel Recognition

- **Burnable fluids**: every entry from GT5U's gas turbine fuel table (gas family) + diesel / semi-fluid fuel tables (liquid family)
- **Single family supplied**: automatically picks the highest heat value; fuels below the superheated threshold still burn normally, just without the superheated tier upgrade
- **Both families present**: automatically enters synergy mode — one best category is picked on each side (highest synergy coefficient first, ties broken by heat value)
- The GUI fuel row shows the current fuel's localized name and heat value in real time (since v1.20.4)

### Synergy Effects

- Each fuel burns at a **25% consumption quota × (1 − discount)** (together exactly the 50% single-fuel quota — energy-conserving; the discount is the same formula as single-fuel mode)
- Steam output is multiplied by the pair's **synergy coefficient** (20% ~ 385%; bad pairings underperform single-fuel burning — supply a single family to opt out)
- The pair's **co-firing temperature** (−50 ~ +50 percentage points) shifts the heat cap; positive temperatures break past 200% (up to 250%)
- Air = (gas + liquid burn rates) × 100 L
- Special pair: **Nefarious Gas × Nefarious Oil = 85% synergy, co-firing temperature +0** (same-origin interference — clean but mediocre; an exploration trap)

### Gas Categories (7)

| Category | Fluid members (reference heat value EU/L) |
|---|---|
| GH Hydrogen | Hydrogen (20) |
| GA Alkanes | Methane (104), Natural Gas (20), Refinery Gas (160), Ethane (168), Propane (232), Butane (296), LPG (320) |
| GO Alkenes | Ethylene (128), Propylene (192), Butene (256), Butadiene (206) |
| GG Coal Gas | Coal Gas (96), Wood Gas (24), Carbon Monoxide (24) |
| GT Aromatic Gas | Benzene (360), Toluene (328), Phenol (288), Naphtha (220) |
| GI Sulfuric | Sulfuric Gas (25), Sulfuric Naphtha (40) |
| GX Alien | Nefarious Gas (1200; BartWorks) |

### Liquid Categories (7)

| Category | Fluid members (reference heat value EU/L) |
|---|---|
| OL Light Fraction | Light Fuel (305), Octane (80) |
| OD Power Oils | Diesel (480), Gasoline (576), Bio Diesel (320) |
| OR Racing Fuel | High-Octane Gasoline (2500) |
| OO Oxygenated | Ethanol (192), Methanol (84), Glycerol (164), Biomass (8), Fish Oil (2), Seed Oil (2) |
| OH Heavy Oils | Heavy Fuel (240), Oil (20), Light/Medium/Heavy/Extra-Heavy Oil (20/30/40/45), Sulfuric Heavy Fuel (40), Sulfuric Light Fuel (40), Naphthenic Acid (80) |
| OE Nitrated | Nitro Fuel (1000), Nitro Coalfuel (48) |
| OT Tars | Coalfuel (16), Creosote (8), Nefarious Oil (256; BartWorks) |

### Synergy Coefficient Matrix (%)

| | OL Light | OD Power | OR Racing | OO Oxygenated | OH Heavy | OT Tar | OE Nitrated |
|---|---|---|---|---|---|---|---|
| **GH Hydrogen** | 132 | 155 | 217 | 128 | 166 | 182 | 245 |
| **GA Alkanes** | 118 | 150 | 183 | 112 | 138 | 105 | 147 |
| **GO Alkenes** | 108 | 132 | 158 | 118 | 136 | 82 | 134 |
| **GG Coal Gas** | 88 | 106 | 128 | 82 | 134 | 102 | 95 |
| **GT Aromatic** | 72 | 98 | 138 | 94 | 112 | 46 | 116 |
| **GI Sulfuric** | 30 | 26 | 44 | 47 | 20 | 29 | 51 |
| **GX Alien** | 228 | 262 | **385** | 195 | 214 | 238 | **336** |

### Co-Firing Temperature Matrix (percentage points, added to the heat cap)

| | OL | OD | OR | OO | OH | OT | OE |
|---|---|---|---|---|---|---|---|
| **GH Hydrogen** | +18 | +24 | +33 | +9 | +15 | +6 | **+50** |
| **GA Alkanes** | +14 | +18 | +27 | −3 | +11 | −5 | +38 |
| **GO Alkenes** | +9 | +13 | +22 | −6 | +4 | −16 | +31 |
| **GG Coal Gas** | −13 | −8 | +2 | −23 | −4 | −28 | +19 |
| **GT Aromatic** | −2 | +6 | +17 | −11 | +4 | −33 | +24 |
| **GI Sulfuric** | −38 | −27 | −14 | −25 | **−50** | −43 | −8 |
| **GX Alien** | +32 | +37 | +46 | +19 | +26 | +42 | +48 |

### Pairings Worth Trying

| Pairing | Synergy | Temp | Highlight |
|---|---|---|---|
| Nefarious Gas × High-Octane Gasoline | **385%** | +46 | Table peak: 246% heat, 3.85x steam |
| Nefarious Gas × Nitro Fuel | 336% | +48 | Sub-peak: 248% heat |
| Hydrogen × Nitro Fuel | 245% | **+50** | Temperature king: 250% heat plus the overheat discount |
| Hydrogen × High-Octane Gasoline | 217% | +33 | Advanced hydrocracking combo |
| Nefarious Gas × Creosote/Coalfuel | 238% | +42 | Cheap-tar hidden gem |
| Alkanes × Diesel | 150% | +18 | Mid-game classic dual-fuel workhorse |
| Sulfuric Gas × Heavy Fuel | 20% | −50 | Double-disaster trap floor: do not burn |
| Aromatic Gas × Tar | 46% | −33 | Carbon-buildup hell: do not burn |

### Design Rationale (GTNH-style Science)

The synergy coefficient encodes the chemical payoff of co-firing: hydrogen's hydrocracking of heavy hydrocarbons (GH×OT 182), the classic gas-diesel dual-fuel power plant (GA×OD 150), nitro-oxidizer detonation boosting (the entire OE column runs high), SOx/vanadium corrosion penalties for sulfur-laden fuels (the GI row runs low), and alien matter resonating with high-energy fuels (GX row 195~385) — plus the mediocrity of same-origin interference (GX×OT special pair 85). The co-firing temperature mirrors the adiabatic flame temperature of the mixture: hydrogen flames are the fastest and hottest (+50), sulfur impurities absorb heat and cool it down (−50).

---

## 6. Obtaining the Recipes

Both the controller and the Dense Steam Chip are **Assembler** recipes (added in v1.20.5) requiring **Programmed Circuit 24** (not consumed):

| Item | Machine | EUt | Time |
|---|---|---|---|
| TCDS Controller | Assembler | 512 | 2,400 t |
| Dense Steam Chip | Assembler | 2,048 | 2,400 t |

Look up the full material lists in NEI. Without a chip the machine runs normally and outputs normal/superheated steam; the chip only switches the output to the dense tier.

---

## 7. Version History

- **v1.20.2**: TCDS introduced; controller ID 366 clashed with GT5U and crashed startup (that version is unusable)
- **v1.20.3**: controller ID migrated 366 → 109 (absolute 14809), fixing the startup crash
- **v1.20.4**: dense conversion unified to ÷1000 (superseding the early ÷2000 scheme); heat starts at 0%; GUI shows the concrete fuel name and heat value
- **v1.20.5**: running steam particle animation; Assembler recipes for the controller and chip added
- **v1.20.6**: stainless steel frame structure mapping fixed
- **v1.20.8**: fuel formula clamped at 100%; screwdriver output tiers (five tiers); gas-oil synergy combustion (7×7 synergy coefficient + co-firing temperature matrices)
- **v1.20.9 (c18244c, released 2026-09-07)**: baseline consumption formula — consumption no longer grows with heat, only the >100% discount applies; binary shutdown on fuel/air undersupply (no throttling, no output, no fluids consumed); output tiers expanded to nine (new 10/5/2/1% tiers, max heat = tier itself)

---

## Related Pages

- [Machines Overview](Machines-Overview_EN)
- [Recipes](Recipes_EN)
- [Mineral Processing Cluster](Mineral-Processing-Cluster_EN)
- [Back to Home](Home)

[中文](Dense-Steam-Generator_CN)

> Last verified: v1.20.9 | Date: 2026-09-07
