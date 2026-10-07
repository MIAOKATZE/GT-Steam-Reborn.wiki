# Overview

[Home](Home) · [中文](Overview_CN)

GT-Steam-Reborn is an unofficial GTNH expansion spanning steam processing, singularity engineering, dimension exploration and industrial fluid cycles. Large machines, remote logistics and a mineral processing cluster keep steam useful beyond early progression; portable weapons and the Prosperity dimension add exploration and combat objectives.

## Installation and compatibility

This documentation targets **v1.20.98**. A single jar supports GTNH **2.9.0 beta-1, beta-2, beta-3, RC-1 and RC-2** at runtime. The compile and development target is **RC-2 / GT5U 5.09.54.205**. This compatibility scope does not mean all five packs were retested in-game during this documentation update.

Place the jar in the pack's `mods` directory. Minecraft is 1.7.10. Use the GT5U, GTNHLib, StructureLib, ModularUI/ModularUI2, AE2 and other dependencies supplied by your complete GTNH pack rather than assembling a runtime from old individual dependency versions.

## Suggested progression

| Stage | Gameplay and preparation | Guide |
|---|---|---|
| Steam processing | Start with the large steam furnace or air compressor; learn structures, hatches and output handling | [Steam base machines](Steam-Base-Machines_EN) |
| Steam supply and processing | Build coke ovens, furnaces, boilers, turbines and compressors; use superheated acceleration where supported | [Enhanced machines](Enhanced-Machines_EN) |
| Logistics and minerals | Distribute fluids through hubs and nodes, configure utilities with the machine terminal and organize cluster processing chains | [Hubs](Hub-System_EN) / [Mineral cluster](Mineral-Processing-Cluster_EN) |
| Bulk steam and singularities | Configure TCDS flow; use entangling, stabilizing and dense-state machinery according to their own rules | [TCDS](Dense-Steam-Generator_EN) / [Singularities](Singularity-System_EN) |
| LuV spacetime engineering | Build the 43×46×9 calibration engineering and provide continuous power for warmup and upkeep | [Spacetime calibration](Spacetime-Calibration_EN) |
| Exploration and industry | Explore Prosperity, its ruins and combat, and process its six resource fluids | [Prosperity](Prosperity-Dimension_EN) / [Industrial fluids](Industrial-Fluids_EN) |
| Portable equipment | Learn weapons, ammunition, power supply and controls | [Portable weapons](Portable-Weapons_EN) |

## Reading machine and mechanic guides

[Machines overview](Machines-Overview_EN) keeps the existing machine directory and parameters; TCDS and spacetime calibration have separate guides. “Enhanced machines” is a player-facing grouping, not a claim about current source inheritance.

Superheated steam acceleration applies only where supported. The singularity drilling hub explicitly disables it, and singularity machines do not inherit ordinary steam acceleration. Since v1.20.18, TCDS uses a supply-driven model: partial fuel supply reduces actual flow and dual fuel output is added directly. Retired synergy matrices and fixed output values do not describe current operation.

Use [Recipes](Recipes_EN) and in-game NEI for crafting, [Mechanics](Mixin-Mechanics_EN) for hatch and steam behavior, and [Architecture](Architecture_EN) for development reference.

> Documentation update: v1.20.98 | Date: 2026-10-07 | Player navigation, compatibility and new gameplay updated; historical numeric data has not been individually reverified.
