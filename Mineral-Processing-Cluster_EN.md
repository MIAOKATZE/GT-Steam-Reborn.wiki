# Mineral Processing Cluster

> [Back to Home](Home)

The Mineral Processing Cluster (full name: Steam Mineral Logistics Cluster) is GTSR's mineral-processing logistics engineering system: it packs the entire ore processing pipeline, from coarse crushing to smelting, into a segment-extensible multiblock cluster. Logistics units define the processing chains, work units perform the processing, amplifier units provide bonuses, and the cluster controller coordinates the steam economy. Core operation, tier-linked casing textures, and two-stage lubricant settlement are implemented.

## Table of Contents

1. [Cluster Positioning](#1-cluster-positioning)
2. [Composition Overview](#2-composition-overview)
3. [Structure Construction](#3-structure-construction)
4. [Cluster Assembler Recipes](#4-cluster-assembler-recipes)
5. [Logistics Units and Processing Chains](#5-logistics-units-and-processing-chains)
6. [Steam Economy and Running States](#6-steam-economy-and-running-states)
7. [Amplifier Units and External Power](#7-amplifier-units-and-external-power)
8. [Current Operation Notes](#8-current-operation-notes)
9. [Important Notes](#9-important-notes)

---

## 1. Cluster Positioning

The cluster targets scaled mineral processing in the Steam Age: instead of building one machine per processing step, you assemble a cluster frame, define the processing chain (crushing, washing, centrifuging, smelting, etc.) on a logistics unit, and let the modular units inside the frame do the work. It is a structure/logistics system, not just another standalone processing machine (see the counting convention on the [Machines Overview](Machines-Overview_EN) page).

The cluster runs real processing chains. Start with a minimal chain, then expand work and amplifier units. Section 8 covers current operating behavior.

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

> ⚠️ **HAMMER (forge hammer) and SIMPLE_WASH (simple ore washing) are chain steps** (4 ticks base duration each — the whole table was divided by 4 in v1.20.12), not standalone machines — you will not find them in the item list. SIMPLE_WASH needs water (no GT++ dependency; recipes pass through when GT++ is absent, so the link stays available).

---

## 3. Structure Construction

- **Main segment + extension segments**: the cluster is built from one main segment (15×20×29) plus up to 19 extension segments (15×8×29) chained behind it, column-aligned, with at most 20 segments in total (one base plus 19 extensions) — grow from a small line into a mega factory step by step.
- **Total segment count control (length channel, since v1.20.3)**: right-click the held hologram to open the structure channel GUI and set the `length` channel, or run `/sl_channel set length N` — N is the target total segment count (main segment included, 1–20), replacing the old "held stack size" method; when the channel is unset it still falls back to the old convention (held hologram stack size = target total segments).
- **Four casing families, tier 0-3**: Bronze (tier 0) / Steel (tier 1) / Titanium (tier 2) / TungstenSteel (tier 3). The whole-cluster structure tier drives processing efficiency and consumption tiers.
- **Module mounts**: each segment can mount one work module (left), one amplifier module (middle), and one logistics module (right); mounts never validate orientation for any of the three module types (logistics included), and whether a module actually forms is decided by its own multiblock space and air requirements.
- **A slots (controller-side free slots)**: by default tiered casings; they can also hold standard input hatches / steam input hatches / pressure steam input hatches as the unified steam and fluid source of the cluster (general input hatches 1..10, steam hatch types combined 0..10).

<img src="images/CRUSH-T1.png" width="480" alt="MLC assembled main structure (warm casing tier): main segment + rear-chained extension segments / 矿物处理集群主结构整体照（暖色外壳档位示意）：主段 + 背面串接延伸段">

<img src="images/CRUSH-T4.png" width="480" alt="MLC assembled main structure (cool casing tier): the same structure in a higher-tier casing form / 矿物处理集群主结构整体照（冷色外壳档位示意）：同一结构的高档外壳形态">

---

## 4. Cluster Assembler Recipes

All 14 cluster components (controller + 7 work units + 5 amplifier units + 1 logistics unit) are crafted in the **Assembler** (all-assembler convention since v1.11.26; the old v1.11.23 crafting-table + assembler recipes were fully retired):

| Recipe Points | Details |
|---|---|
| Recipe Count | 14, all in the Assembler |
| Programming Circuit | #24 — matches when present in the slot, **not consumed** (zero-stack-size config circuit) |
| Duration | 2400 ticks for all |
| Voltage | Mostly LV (eut 30; speed booster 32); the thermal-centrifuge/sifter/magnetic-separator work units and the primary/secondary-output boosters are MV (eut 128) |
| Key Materials | Each recipe takes 16–32 Steam Entangled Singularities (32 for the controller and the primary/secondary-output boosters, 16 for the rest) |

---

## 5. Logistics Units and Processing Chains

- **Chains are defined on the logistics unit**: an ordered sequence of chain steps (for example CRUSH → ORE_WASH → CENTRIFUGE → FURNACE). The cluster does not run a single "machine recipe"; it processes whole batches along the chain. Logistics is compatible with ME input/output hatches, including advanced-storage input buses; transaction semantics are unchanged.
- **I/O boundary on the logistics unit**: material intake and output both go through the logistics unit's own input/output buses; batch fluids such as washing water and chemical bath liquids are settled from the logistics unit's input hatches.
- **Chain editing staging + save gate**: add/remove/reorder/clear edits only modify a local staging buffer; the save button (SAVE_CHAIN) sends them to the server only after client-side pre-validation passes, preventing accidental edits from disrupting the line.
- **Batch cooldown = recipe time, zero-gap chaining (v1.20.17)**: after a batch commits, the logistics unit's cooldown is set to that batch's recipe time in ticks (logistics leg included) and **decremented every tick by the logistics unit itself** — the cooldown hits zero exactly when the recipe completes; the controller checks batch-start eligibility every tick, so a batch period equals the recipe time with no fixed inter-batch idle (the old "decrement every 20t + skip just-zeroed units" convention is retired). The processing window has no minimum; a fully pass-through batch only costs logistics time (minimum 1 tick).
- **Queue mode (v1.20.12)**: toggle by screwdriver right-click on the logistics unit; when enabled, a batch starts only after a single item type (item+meta) accumulates to the batch parallel count, otherwise the unit waits with zero side effects (ME bus window symmetrically closed).
- **CRUSH byproduct three-tier nerf (v1.11.31~v1.11.33 evolution)**: crusher byproducts are nerfed by cluster structure tier — tier 0 ×0.1, tier 1 (steel) ×0.5, tier ≥2 ×1.0 with no nerf; the cluster terminal's chain page always shows the current multiplier in orange, with a gray "no nerf" label at tier ≥2.
- **Five terminal pages (v1.20.13~16)**: right-click the controller with the cluster terminal to open five tabs — Topology / Links / Boosters / Statistics / Performance. Links page = chain editor + chain chips for every logistics unit + peak button (▲); Statistics page = three item ledgers (cumulative input / output / boost output, two-step confirm clear); Performance page = three equal-height panels (run summary / steam caliber + cluster details / link overview + booster summary + booster actual cost), hovering any parameter for 0.5 s shows a Chinese mechanics tooltip, and ▶ expands into physics-style step-by-step derivations (formula → substitute → steps → result), with automatic line wrapping and a fully Chinese interface.

<img src="images/CRUSH-UI2.png" width="480" alt="Chain editor page: available links, chain editing, total chain formula, performance details / 集群终端链路页：可用链步 + 当前链编辑 + 链式总公式 + 性能详情">

---

## 6. Steam Economy and Running States

- **Weighted steam**: the chain-wide steam demand is time-weighted as Σ(Cᵢ·Tᵢ)/Σ(Tᵢ) (sum of each step's consumption × duration, divided by total duration), counting only units with work in progress — idle modules do not dilute the bill.
- **Chain time and steam**: each link has Tᵢ = recipe base ticks × divisor {1,8,32,64} by tier ÷ same-kind module count N, with a 0.2-tick (0.01-second) per-step floor. Total chain time = ceil((Σ fractional Tᵢ)/(1+speed bonus)+logistics time), minimum 1 tick (0.05 seconds). Link steam = base L/s × steam multiplier {1,16,128,512} × N. **The whole chain-step base-time table was divided by 4 (v1.20.12)**:

  | Chain Step | Base Ticks | Base Steam (L/s, normal-steam equivalent) |
  |---|---|---|
  | CRUSH | 120 | 2,000 |
  | HAMMER | 4 | 8,000 |
  | SIMPLE_WASH | 4 | 200 |
  | ORE_WASH | 160 | 200 |
  | CHEM_BATH | 240 | 1,000 |
  | CENTRIFUGE | 160 | 3,000 |
  | THERMOCENTRIFUGE | 120 | 1,000 |
  | SIFTER | 640 | 1,000 |
  | MAGNETIC_SEPARATOR | 40 | 100 |
  | FURNACE | 40 | 2,000 |

  Six steam grades remain tier-gated and converted (bronze takes all six; steel/titanium reject normal & dense steam — superheated and up; tungstensteel only supercritical & dense supercritical), best-grade auto-selected per conversion (Steam ×1 / Superheated ÷2 / Supercritical ÷4 / Dense ÷1000 / Dense Superheated ÷2000 / Dense Supercritical ÷4000). Duplicate processing modules divide time by N and multiply steam by N.
- **Power loss freezes but still bills**: if supply is cut mid-processing, the work progress already started is still billed under the same convention — no free ride during outages.
- **SHUT_DOWN state**: after shutdown the controller enters the SHUT_DOWN state and clears state. The cluster has a preheat/heat threshold: while heat is not full, no new batch opens (zero side effects); once heat refills, batching resumes automatically, no soft hammer reset needed.
- **Client work particles (fixed in v1.20.5)**: the controller's client-side particle spawning and candidate-position rebuild rely on `needsClientTick()` returning true to keep the controller in the client tick list — previously the base-class default of false removed it from the client tick list, so work particles never spawned.

<img src="images/CRUSH-UI1.png" width="480" alt="Topology page: steam/lubricant/heat/throughput overview, segmented module matrix, status legend / 集群终端拓扑页：蒸汽/润滑油/热量/吞吐总览 + 分段模块矩阵 + 状态图例">

---

## 7. Amplifier Units and External Power

- **Grouped amplifier penalties (v1.20.12 synergy decoupled from steam)**: speed/parallel/primary/secondary modules each multiply their per-unit structure-tier factor {1.2, 1.4, 1.8, 2.0} (steam saver never participates; no synergy factor) — the product is the **steam multiplier** and applies only to the weighted chain steam (the fixed steam term and lubricant are unaffected); synergy lives only in the booster fluid unit-price formula.
- **Amplifier constants and outputs**: parallel increments are {8,16,48,96}; effective parallel = logistics base {24,48,64,128} (new table since v1.20.12) + sum of parallel increments. Primary-output bonus is additive and uncapped: at p≥1, guarantee floor(p) full copies plus one extra by remainder probability. Secondary-output bonus is additive, applies to every byproduct slot, is uncapped, and guarantees over-100% copies before rolling the remainder.
- **Primary-output single peak (v1.20.12)**: the primary-output bonus is fully applied only at the peak chain step; all other processing steps count 10% (the secondary-output bonus does not scale). The effective peak is the first recipe-hit step at or after the configured peak position (relay pass-through steps auto-advance), adjustable via the ▲ peak button on the links page.
- **Booster fluid priced per ore unit (v1.20.16)**: unit price = base table ÷ 10 × (1+Σ speed/parallel surcharge of +5/10/30/40%) × (1+(same-kind count−1)×synergy) (synergy: speed/parallel/saver 10%, primary/secondary 50%), in L/ore; **debited once per batch at batch start as batch × price** — smaller batches pay less. If the tank cannot cover a full batch, the module fails for that batch only (no bonus, no steam multiplier, the batch proceeds, nothing is swallowed) with a one-shot chat alert (calcification-style latch, not repeated until the next successful run); the terminal performance/booster pages show the failed state. The old "per-second × WIP × short-run reciprocal multiplier" convention is retired.
- **Booster fluid feeds the H input hatches directly**: amplifier units have no internal fluid tank; the locked fluid is piped straight into their H input hatches, and batch precheck & debit share the same helper — a short batch deducts zero.
- **Magnetic separation / thermal centrifuging need continuous external power**: magnetic separation draws `32 EU/t × 1A × {1,2,8,16}` and thermal centrifuging draws `32 EU/t × 3A × {1,2,8,16}` during operation, paid from the unit energy hatch; energy hatches may occupy any mechanical-casing position.

---

## 8. Current Operation Notes

- **Tier-linked textures**: formed controllers and hatches use Bronze, Steel, Titanium, or Tungstensteel casing textures. Unformed structures fall back to Bronze; the hologram's `tier` channel selects preview materials.
- **Two-stage lubricant settlement**: the cluster constant term and active logistics term both include the extension factor. The logistics term scales with active chains; insufficient steam or lubricant does not cause partial payment of just one resource.
- **Operating feedback**: missing inputs, blocked outputs, and resource shortages trigger their corresponding waits and backoff. Ore washing uses per-batch caching, and smelting supports double-smelting chains. Read the terminal's reason before changing supplies or outputs.

---

## 9. Important Notes

- The cluster is a structure/logistics system, the 14 modular MTEs are counted separately (see the counting convention on the [Machines Overview](Machines-Overview_EN) page).
- The controller GUI shows no recipe entries — the cluster batch-processes along chains, with no single machine recipe.
- Forge hammer / simple ore washing are chain steps, not standalone machines; do not look for them in the item list.
- Start with the main segment: get a minimal chain (e.g. CRUSH → FURNACE) running first, then add extension segments and amplifier units.

---

## Related Pages

- [Machines Overview](Machines-Overview_EN)
- [Back to Home](Home)

[中文](Mineral-Processing-Cluster_CN)

> v1.20.98 documentation update: corrected outdated development labels and added current behavior. Detailed structures/formulas retain their previous review scope; this update does not claim new runtime testing of every value. Baseline: GTNH 2.9.0-RC-2 / GT5U 5.09.54.205.
