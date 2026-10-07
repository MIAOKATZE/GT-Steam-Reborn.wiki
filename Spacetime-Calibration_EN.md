# Spacetime Singularity Calibration Engineering

[Home](Home) · [Machines overview](Machines-Overview_EN) · [中文](Spacetime-Calibration_CN)

**Spacetime Singularity Calibration Engineering** (`MTESpacetimeCalibration`) is a LuV electrical multiblock utility. It continuously powers and calibrates a central spacetime singularity, then attracts and transfers entities as an engineering entrance to [Prosperity](Prosperity-Dimension_EN). It has no processing recipes and consumes no steam.

<img src="images/MTESpacetimeSingularityCalibration.png" width="640" alt="Spacetime singularity calibration engineering">

## Structure and preparation

| Item | Requirement |
|---|---|
| Overall dimensions | 43×46×9 (width×height×depth) |
| Facing | Horizontal directions; no additional rotation or flip |
| Main materials | LuV machine casings, superconducting coils, rhodium plated palladium frames, RPP reinforced borosilicate glass and Naquadah plated blastproof stone |
| Power | At least one normal LuV+ energy hatch; every energy hatch must have maximum input voltage ≥32,768 EU |
| Maintenance | At least one normal maintenance hatch, with complete repairs |
| Optional hatches | Item/fluid input and output hatches may replace LuV casing positions; these are not operating reagent interfaces |
| Space | Preserve marked interior air and the central core position; keep all covering chunks loaded |

The controller sits on the front centreline, flush with the base. Use structure hints or survival construction for placement. The central core is maintained automatically; do not obstruct its position. Consult NEI for the controller recipe.

## Calibration and travel

1. Complete the structure and maintenance, connect reliable LuV power and enable operation.
2. Warm up continuously for **600 ticks (30 seconds)** at **30,720 EU/t**. Warmup does not enable travel.
3. Once calibrated, upkeep costs **15,360 EU/t**. Approaching the active core allows attraction and transfer; **sneak to exit attraction**.
4. See [Prosperity](Prosperity-Dimension_EN) for exploration, arrival and return. The related portable return tool is the **Spacetime Anchor Beacon**, a separate device from this controller.

The GUI shows status, calibration progress, consumption, core count, maximum input voltage and stored energy. Check structure, repairs, power, the work switch or an obstructed core position when it fails to start.

## Interruptions and singularity behavior

Power loss, missing repairs, disabled operation, broken structure or unloaded covering chunks stop operation and reset warmup. Restoring conditions requires a new warmup. Loading a save also resets warmup; persisted core visuals do not authorize travel. Entity contact revalidates the complete structure, power and core ownership before transfer.

This utility uses a dedicated **Spacetime Singularity** block with its own entity behavior and vertical accretion disk. It does not run the runaway singularity's block absorption or damage processes. Attraction and travel require a live calibrated owner. The `/gtsr` seven-parameter command does not create or maintain this device. For ordinary, natural and runaway singularities see [Singularity system](Singularity-System_EN).

[Industrial fluids](Industrial-Fluids_EN) · [Enhanced machines](Enhanced-Machines_EN)

> Documentation update: v1.20.98 | Date: 2026-10-07 | Names, structure interface, warmup/upkeep, shutdown and core ownership checked against current code; no client construction or player travel acceptance performed.
