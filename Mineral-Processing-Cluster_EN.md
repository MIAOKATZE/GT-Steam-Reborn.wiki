# Mineral Processing Cluster (in development, rolling out progressively)

> [Back to Home](Home)

The Mineral Processing Cluster (full name: Steam Mineral Logistics Cluster) is GTSR's mineral-processing logistics engineering system: it packs the entire ore processing pipeline, from coarse crushing to smelting, into a segment-extensible multiblock cluster. Logistics units define the processing chains, work units perform the processing, amplifier units provide bonuses, and the cluster controller coordinates the steam economy. The core functionality is implemented and still evolving; a few sub-items remain in development (see Section 7).

## Table of Contents

1. [Cluster Positioning](#1-cluster-positioning)
2. [Composition Overview](#2-composition-overview)
3. [Structure Construction](#3-structure-construction)
4. [Logistics Units and Processing Chains](#4-logistics-units-and-processing-chains)
5. [Steam Economy and Running States](#5-steam-economy-and-running-states)
6. [Amplifier Units and External Power](#6-amplifier-units-and-external-power)
7. [Items in Development](#7-items-in-development)
8. [Important Notes](#8-important-notes)

---

## 1. Cluster Positioning

The cluster targets scaled mineral processing in the Steam Age: instead of building one machine per processing step, you assemble a cluster frame, define the processing chain (crushing, washing, centrifuging, smelting, etc.) on a logistics unit, and let the modular units inside the frame do the work. It is a structure/logistics system, not just another standalone processing machine (see the counting convention on the [Machines Overview](Machines-Overview_EN) page).

The cluster entry carries the **(in development, rolling out progressively)** label: the core behavior (structure formation, chain batch processing, steam economy, amplifier aggregation) is implemented, while two evolving sub-items keep the in-development marker — see Section 7.

---

## 2. Composition Overview

The cluster consists of **14 modular multiblock machines**: 1 controller + 7 work units + 5 amplifier units + 1 logistics unit. Registration names share the prefix `gtsr.cluster.`.

| Category | Count | Machines (registration suffix) | Responsibility |
|---|---|---|---|
| Cluster Controller | 1 | Steam Mineral Logistics Cluster (`cluster.controller`) | Structure orchestration, steam/lubricant settlement, status aggregation |
| Work Units | 7 | Crusher (`unit.crusher`), Ore Washer (`unit.ore_washer`), Centrifuge (`unit.centrifuge`), Thermal Centrifuge (`unit.thermal_centrifuge`), Sifter (`unit.sifter`), Magnetic Separator (`unit.magnetic_separator`), Furnace (`unit.furnace`) | Execute the ten chain steps |
| Amplifier Units | 5 | Parallel (`booster.parallel`), Speed (`booster.speed`), Primary (`booster.primary`), Secondary (`booster.secondary`), Steam Saver (`booster.steam_saver`) | Provide parallel/speed/primary-output/secondary-output/steam-saving bonuses |
| Logistics Unit | 1 | Logistics (`unit.logistics`) | Define processing chains, receive cluster input and output |

**The ten chain steps are executed by seven work unit classes**: CRUSH, HAMMER, SIMPLE_WASH, ORE_WASH, CHEM_BATH, CENTRIFUGE, THERMOCENTRIFUGE, SIFTER, MAGNETIC_SEPARATOR, FURNACE. The Crusher handles both CRUSH and HAMMER, the Ore Washer handles SIMPLE_WASH, ORE_WASH and CHEM_BATH, and the remaining five classes each map to one chain step.

<img src="images/CRUSH-Module.png" width="480" alt="MLC module group: controller + 7 processing + 5 amplifier + 1 logistics module / 矿物处理集群模块合影：主控 + 7 加工模块 + 5 增幅模块 + 物流模块">

> ⚠️ **HAMMER (forge hammer) and SIMPLE_WASH (simple ore washing) are chain steps** (16t base duration each), not standalone machines — you will not find them in the item list. SIMPLE_WASH needs water (no GT++ dependency; recipes pass through when GT++ is absent, so the link stays available).

---

## 3. Structure Construction

- **Main segment + extension segments**: the cluster is built from one main segment (15×20×29) plus up to 19 extension segments (15×8×29) chained behind it, column-aligned, with at most 20 segments in total (one base plus 19 extensions) — grow from a small line into a mega factory step by step.
- **Four casing families, tier 0-3**: Bronze (tier 0) / Steel (tier 1) / Titanium (tier 2) / TungstenSteel (tier 3). The whole-cluster structure tier drives processing efficiency and consumption tiers.
- **Module mounts**: each segment reserves F mounts for work units ×4, H mounts for amplifier units ×4, and a G mount for the logistics unit ×1. Work-unit F recognition is y=10→9. Magnetic-separation and thermal-centrifuge energy hatches may occupy any mechanical-casing position (the original fixed position remains); tier is determined from the actual casing. Mounts do not validate orientation; whether a module actually forms is decided by the module's own multiblock space. A second module of the same category in the same segment is not attached.
- **A slots (controller-side free slots)**: by default tiered casings; they can also hold standard input hatches / steam input hatches / pressure steam input hatches as the unified steam and fluid source of the cluster (general input hatches 1..20, steam hatch types combined 0..20).

<img src="images/CRUSH-T1.png" width="480" alt="MLC assembled main structure (warm casing tier): main segment + rear-chained extension segments / 矿物处理集群主结构整体照（暖色外壳档位示意）：主段 + 背面串接延伸段">

<img src="images/CRUSH-T4.png" width="480" alt="MLC assembled main structure (cool casing tier): the same structure in a higher-tier casing form / 矿物处理集群主结构整体照（冷色外壳档位示意）：同一结构的高档外壳形态">

---

## 4. Logistics Units and Processing Chains

- **Chains are defined on the logistics unit**: an ordered sequence of chain steps (for example CRUSH → ORE_WASH → CENTRIFUGE → FURNACE). The cluster does not run a single "machine recipe"; it processes whole batches along the chain. Logistics is compatible with ME input/output hatches, including advanced-storage input buses; transaction semantics are unchanged.
- **I/O boundary on the logistics unit**: material intake and output both go through the logistics unit's own input/output buses; batch fluids such as washing water and chemical bath liquids are settled from the logistics unit's input hatches.
- **Chain editing staging + save gate**: add/remove/reorder/clear edits only modify a local staging buffer; the save button (SAVE_CHAIN) sends them to the server only after client-side pre-validation passes, preventing accidental edits from disrupting the line.
- **Batch cooldown = recipe time**: after a batch commits, the unit cools down for that batch's actual recipe time before starting the next batch; the processing window has a 40-tick (2-second) minimum, and a fully pass-through batch only costs logistics time.
- **CRUSH byproduct three-tier nerf (v1.11.31~v1.11.33 evolution)**: crusher byproducts are nerfed by cluster structure tier — tier 0 ×0.1, tier 1 (steel) ×0.5, tier ≥2 ×1.0 with no nerf; the cluster terminal's chain page always shows the current multiplier in orange, with a gray "no nerf" label at tier ≥2.

<img src="images/CRUSH-UI2.png" width="480" alt="Chain editor page: available links, chain editing, total chain formula, performance details / 集群终端链路页：可用链步 + 当前链编辑 + 链式总公式 + 性能详情">

---

## 5. Steam Economy and Running States

- **Weighted steam**: the chain-wide steam demand is time-weighted as Σ(Cᵢ·Tᵢ)/Σ(Tᵢ) (sum of each step's consumption × duration, divided by total duration), counting only units with work in progress — idle modules do not dilute the bill.
- **Chain time and steam**: each link has Tᵢ = recipe base ticks × divisor {1,4,16,64} by tier ÷ same-kind module count N, with a 0.2-tick (0.01-second) per-link floor. Total chain time = ceil((Σ fractional Tᵢ)/(1+speed bonus)+logistics time), minimum 1 tick (0.05 seconds). Link steam = base L/s × steam multiplier {1,16,128,512} × N; duplicate processing modules divide time by N and multiply steam by N. Six steam grades remain tier-gated and converted (Steam ×1 / Superheated ÷2 / Supercritical ÷4 / Dense ÷1000 / Dense Superheated ÷2000 / Dense Supercritical ÷4000).
- **Power loss freezes but still bills**: if supply is cut mid-processing, the work progress already started is still billed under the same convention — no free ride during outages.
- **SHUT_DOWN state**: after shutdown the controller enters the SHUT_DOWN state and clears state. The cluster has a preheat/heat threshold: while heat is not full, no new batch opens (zero side effects); once heat refills, batching resumes automatically, no soft hammer reset needed.

<img src="images/CRUSH-UI1.png" width="480" alt="Topology page: steam/lubricant/heat/throughput overview, segmented module matrix, status legend / 集群终端拓扑页：蒸汽/润滑油/热量/吞吐总览 + 分段模块矩阵 + 状态图例">

---

## 6. Amplifier Units and External Power

- **Grouped amplifier penalties**: speed, parallel, primary-output and secondary-output each form a group (steam saver is exempt). Within a group, multiply per-unit tier factors {1.2, 1.4, 1.8, 2.0}, then multiply by `1+(group count-1)×synergy`; synergy is 10% for speed/parallel/steam-efficiency and 50% for primary/secondary output. Groups multiply together.
- **Amplifier constants and outputs**: parallel increments are {8,16,48,96}; effective parallel = logistics base {4,8,24,48}+sum of parallel increments. Primary-output bonus is additive and uncapped: at p≥1, guarantee floor(p) full copies plus one extra by remainder probability. Secondary-output bonus is additive, applies to every byproduct slot, is uncapped, and guarantees over-100% copies before rolling the remainder.
- **Amplifier fluid**: base × (1+speed/parallel pressure surcharge) × running links × (1+(same-kind count-1)×synergy); a same-kind secondary-output group uses 50% synergy.
- **Magnetic separation / thermal centrifuging need continuous external power**: magnetic separation draws `32 EU/t × 1A × {1,2,8,16}` and thermal centrifuging draws `32 EU/t × 3A × {1,2,8,16}` during operation, paid from the unit energy hatch; energy hatches may occupy any mechanical-casing position.

---

## 7. Items in Development

The following evolving sub-items keep the **(in development, rolling out progressively)** marker:

- **Tier-linked casing textures**: the structure texture is currently a static Bronze hint; tier-linked textures for the four casing families land with upcoming texture slices (in development, rolling out progressively).
- **Two-stage lubricant demand (temporary wiring)**: the two-stage lubricant demand (cluster constant stage + logistics working stage) is currently temporary wiring while the formal economy model keeps evolving (in development, rolling out progressively).

---

## 8. Important Notes

- The cluster is a structure/logistics system, **not a 23rd multiblock machine**; the 14 modular MTEs are counted separately (see the counting convention on the [Machines Overview](Machines-Overview_EN) page).
- The controller GUI shows no recipe entries — the cluster batch-processes along chains, with no single machine recipe.
- Forge hammer / simple ore washing are chain steps, not standalone machines; do not look for them in the item list.
- Start with the main segment: get a minimal chain (e.g. CRUSH → FURNACE) running first, then add extension segments and amplifier units.

---

## Related Pages

- [Machines Overview](Machines-Overview_EN)
- [Back to Home](Home)

[中文](Mineral-Processing-Cluster_CN)

> Last verified: v1.11.33 | Date: 2026-09-05
