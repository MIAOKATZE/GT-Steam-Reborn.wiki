# Thermochemical Dense Steam Generator (TCDS)

[Home](Home) · [Machines overview](Machines-Overview_EN) · [中文](Dense-Steam-Generator_CN)

TCDS converts fluids from GT5U gas turbine, diesel and semifluid fuel maps into steam for large networks and mineral processing clusters. **The supply-driven model has been in use since v1.20.18**; the fixed 210,000 L/t baseline, synergy matrices and co-firing temperature bonuses are retired.

<img src="images/MTEThermochemicalDenseSteamGenerator.png" width="640" alt="Thermochemical dense steam generator">

## Structure and acquisition

- **12×11×28** structure, controller offset `(4,5,0)`; follow structure hints and use horizontal facing.
- Clean stainless steel machine casings and stainless steel frames; marked interior air positions must remain empty.
- At least one maintenance hatch, muffler, input hatch and output hatch in the permitted casing positions.
- Supply fuel, air and distilled water. Internal equivalent-steam buffer: **840,000,000 L**.
- Controller relative MTE ID: 109 (default absolute ID 14809, affected by configured offset). Use NEI for complete controller and dense steam chip assembly recipes.

## Controls

Right-click the controller with the **machine terminal** to edit per-family fuel flow **F (integer L/t, minimum 1, default 100)** and confirm. Open the main GUI empty-handed to read heat, flow, fuel, output and consumption.

**Sneak + screwdriver right-click** cycles nine tiers: 100 → 80 → 60 → 40 → 20 → 10 → 5 → 2 → 1%. Their base heat caps are **200 / 160 / 120 / 80 / 40 / 10 / 5 / 2 / 1%**, multiplied by the flow heat factor for the actual target. Flow and tier persist in NBT. If a reduced setting puts current heat above the new target, production pauses while cooling.

## Supply, output and consumption

The gas and liquid fuel families each select their available fuel with the highest heat value. Actual flow per family is `f = min(F, available supply)`. Partial fuel supply reduces actual flow; absent fuel stops production only when neither family has fuel. With both families supplied, **their output contributions are added directly**.

```text
Equivalent steam output = Σ(f × fuel value × η(F) × 2 × current heat/100)
Fuel consumption = actual f for each family
Air consumption = Σf × 100
Distilled water consumption ≈ equivalent output / 160 (rounded per tick)
Heat cap = tier base heat cap × flow heat factor(F)
```

| Configured flow F | Efficiency η(F) | Flow heat factor |
|---|---|---|
| F < 100 | 1 | max(0.5, F/100) |
| 100 ≤ F ≤ 500 | 1 | 1 + 0.5×(F−100)/400 |
| 500 < F ≤ 1000 | 500/F | 1.5 |
| F > 1000 | 0.5×(1000/F)^0.4307 | 1.5 |

Both factors use **configured F**, even when actual supply is lower. For one fuel valued at 480 EU/L, F=100, actual flow 100 and heat 200%, output is **192,000 L/t equivalent steam**, consuming **10,000 L/t air** and **1,200 L/t distilled water**.

## Heat, output and safety

New machines start at 0% heat. Every 20 ticks, operation below 100% adds 0.5 percentage points; above 100% it adds 0.01 toward the target. Stopping removes 1 percentage point, down to 0.

Single fuel produces superheated steam at **350 EU/L for gas** or **450 EU/L for liquid**. Dual fuel requires both thresholds. Lower-value fuels still produce ordinary steam. The dense steam chip converts either ordinary or superheated output at **1000:1** into its dense variant without increasing flow. Output enters the equivalent buffer before distribution across output hatches; any undelivered equivalent remains buffered.

**Insufficient air or distilled water stops the tick with no output or fluid deduction. Water shortage above 100% heat causes an explosion.** A full buffer also pauses production without consuming fuel. Maintain water supply and output capacity.

## Version notes and navigation

v1.20.18 introduced supply-driven operation and retired synergy matrices; v1.20.19 moved flow editing into the machine terminal; v1.20.20 fixed input focus and added formula text. Fixed output, synergy and consumption tables from v1.20.2–9 describe historical operation.

[Mineral processing cluster](Mineral-Processing-Cluster_EN) · [Hub system](Hub-System_EN) · [Recipes](Recipes_EN)

> Documentation update: v1.20.98 | Date: 2026-10-07 | Current TCDS flow, output, consumption, heat and output code checked; no in-game structure or explosion acceptance performed.
