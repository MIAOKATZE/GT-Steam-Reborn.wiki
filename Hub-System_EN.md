# Hub-Node Binding System

The Hub-Node binding system is GTSR's core cross-chunk transfer mechanism, allowing players to bind "cache nodes" or "remote working nodes" to "hub multiblock machines", enabling cross-chunk and even cross-dimensional fluid transfer and remote operations.

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Three Hubs Overview](#2-three-hubs-overview)
3. [Six Nodes Overview](#3-six-nodes-overview)
4. [Binding Mechanism](#4-binding-mechanism)
5. [Transfer Mechanism](#5-transfer-mechanism)
6. [Capacity System](#6-capacity-system)
7. [Singularity Consumption Mechanism](#7-singularity-consumption-mechanism)
8. [Node Operation Details](#8-node-operation-details)
9. [Chip Functions](#9-chip-functions)
10. [Debug Function](#10-debug-function)
11. [Important Notes](#11-important-notes)

---

## 1. System Overview

The Hub-Node binding system allows players to bind "cache nodes" or "remote working nodes" to "hub multiblock machines", enabling cross-chunk and even cross-dimensional fluid transfer and remote operations.

The system consists of three hub types, six node types, and two chip types, covering three major scenarios: steam transfer, water transfer, and remote mining/drilling. This page provides complete documentation of the binding mechanism, transfer mechanism, capacity system, singularity consumption rules, and node operation details.

---

## 2. Three Hubs Overview

The table below lists the core parameters of the three hub multiblock machines in GTSR.

| Hub | Chinese Name | English Name | Size | Tier | Accepted Nodes | Fluid Type | Steam Consumption |
|---|---|---|---|---|---|---|---|
| `MTESteamHubArray` | 蒸汽枢纽阵列 | Steam Hub Array (SHA) | 9×9×3~5 | Bronze/Steel/TungstenSteel | Steam/Reinforced/Overpressure Steam Cache Node | steam (+dense/supercritical, requires reinforced chip) | None |
| `MTEWaterHubArray` | 蓄水枢纽阵列 | Water Hub Array (WHA) | 7×7×2~4 | Bronze/Steel | Water Cache Node | water, ic2distilledwater | None |
| `MTESingularityDrillingHub` | 奇点钻井枢纽 | Singularity Drilling Hub (SDH) | 12×12×12 | Steel (only) | Singularity Miner/Drilling Node | None (driver type) | 8000 + node tier consumption L/s superheated steam |

---

## 3. Six Nodes Overview

The table below lists the core parameters of the six node types in GTSR.

| Node | Chinese Name | English Name | Bound Hub | Self Capacity | Auto Output Rate | Hub Interaction Rate | Binding Singularity Cost |
|---|---|---|---|---|---|---|---|
| `MTESteamCacheNode` | 蒸汽缓存节点 | Steam Cache Node | Steam Hub | 16,000,000 L | 1,000,000 L/s | 1,000,000 L/s | 0 |
| `MTEReinforcedSteamCacheNode` | 强化蒸汽缓存节点 | Reinforced Steam Cache Node | Steam Hub | 16,000,000 L | 1,000,000 L/s | 1,000,000 L/s | 1 |
| `MTEOverpressureSteamCacheNode` | 超压蒸汽缓存节点 | Overpressure Steam Cache Node | Steam Hub (requires reinforced chip + tier 3) | 256,000,000 L | 32,000,000 L/s | 32,000,000 L/s | 8 |
| `MTEWaterCacheNode` | 水缓存节点 | Water Cache Node | Water Hub | 128,000 L | 8,000 L/s | 8,000 L/s | 0 |
| `MTESingularityMinerNode` | 奇点采矿节点 | Singularity Miner Node | Singularity Drilling Hub | — | — | — | 1 |
| `MTESingularityDrillingNode` | 奇点钻井节点 | Singularity Drilling Node | Singularity Drilling Hub | — | — | — | 1 |

> ℹ️ **Note:** Cache nodes are digital tanks; they can store and auto-output independently without binding to a hub.

---

## 4. Binding Mechanism

### 4.1 Binding Process (Steam/Water Hub)

1. Place a `HubSingularityChip` in the hub controller slot (Singularity Drilling Hub does not need a chip)
2. Hold the node item and right-click the hub controller
3. System checks: chip installed? Enough singularities in inventory? → Consumes singularity, writes NBT, hub registers node
4. First binding defaults to **output mode** (hub → node pushes fluid)

### 4.2 Binding Process (Singularity Drilling Hub)

1. Hold the Singularity Miner/Drilling Node and right-click the hub controller
2. Consumes 1 Steam Entangled Singularity
3. Binds to fixed output mode (node → hub pushes output)

### 4.3 Mode Switching (Steam/Water Hub)

Right-click the same hub controller to cycle modes:

- 1st right-click: bind, **output mode** (hub → node)
- 2nd right-click: switch to **input mode** (node → hub)
- 3rd right-click: unbind

> ⚠️ **Warning:** The NBT `output` field semantics is counter-intuitive:
> - `output=false` → **output mode** (hub → node pushes fluid)
> - `output=true` → **input mode** (node → hub extracts fluid)

### 4.4 Mode Switching (Singularity Drilling Hub)

- 1st right-click: bind
- 2nd right-click: unbind (no mode switch)

### 4.5 Transfer Rate Adjustment

Hold a `HubSingularityChip` or `ReinforcedHubSingularityChip` and **right-click the node** (not the hub) to cycle the transfer rate percentage:

`100% → 80% → 60% → 40% → 20% → 10% → 5% → 1% → 0%`

---

## 5. Transfer Mechanism

### 5.1 Steam Hub

- **Cross-dimensional supported**: Gets target dimension via `DimensionManager.getWorld(dim)`
- Transfer frequency: Every 20 ticks (1 second)
- Transfer direction: Bidirectional (output mode hub → node, input mode node → hub)
- Auto output: Pushes to front pipe via `SteamHubOutputHatch` at rate 2,000,000 L/s

### 5.2 Water Hub

- **Same dimension only**: `if (node.dimensionId != dimId) continue;`
- Transfer frequency: Every 20 ticks
- Auto output rate: 128,000 L/s

### 5.3 Singularity Drilling Hub

- **Cross-dimensional supported**: Nodes can be in any dimension
- Node work is driven by the node itself; the hub only consumes steam to stay active
- Output push: Miner Node → hub OutputBus; Drilling Node → hub OutputHatch

---

## 6. Capacity System

### 6.1 Steam Hub Capacity

```
Total capacity = normal units×16,000,000 + reinforced units×64,000,000 + overpressure units×512,000,000
Reinforced chip bonus (tier 3 only): total capacity × 10
```

Storage unit limit scales with structure layers: `25 × mStackCount` (1~3 layers = 25~75 units)

**Tier and storage unit strict correspondence**:

- Bronze: Can only use normal storage units
- Steel: Can only use reinforced storage units
- TungstenSteel: Must use overpressure storage units (at least 1)

### 6.2 Water Hub Capacity

```
Total capacity = normal units×64,000 + reinforced units×256,000
```

Storage unit limit: `9 × mStackCount` (1~3 layers = 9~27 units)

- Bronze: Can only use normal hub storage units
- Steel: Can only use reinforced hub storage units

### 6.3 Singularity Drilling Hub

No internal fluid storage, does not use storage units. Output is pushed directly to OutputBus/OutputHatch.

---

## 7. Singularity Consumption Mechanism

### 7.1 Binding Consumption

| Node | Cost | Notes |
|---|---|---|
| Steam Cache Node | 0 | Not consumed |
| Reinforced Steam Cache Node | 1 | |
| Overpressure Steam Cache Node | 8 | Requires hub with reinforced chip + tier 3 |
| Water Cache Node | 0 | Not consumed (explicit in code comments) |
| Singularity Miner Node | 1 | |
| Singularity Drilling Node | 1 | |

Binding consumption is marked via the `gtsr.singularity_consumed` NBT tag, **never cleared** (the same node item will not consume again on re-binding).

### 7.2 Node Upgrade Consumption (Miner/Drilling Node)

| Upgrade to tier | Miner Node Upgrade Item | Drilling Node Upgrade Item | Singularity Cost |
|---|---|---|---|
| tier 1 (Reinforced I) | OreDrill1 | OilDrill2 | 16 |
| tier 2 (Reinforced II) | OreDrill2 | OilDrill3 | 32 |
| tier 3 (Reinforced III) | OreDrill3 | OilDrill4 | 64 |

> ⚠️ **Warning:** Upgrades must be done tier by tier (no skipping).

### 7.3 Singularity Drilling Hub Steam Consumption

- **Must use superheated steam** (`ic2superheatedsteam`)
- Base consumption: 8,000 L/s (fixed cost for hub to stay active)
- Each active working node consumes extra (by node tier):
  - Drilling Node: tier0=2000, tier1=6000, tier2=12000, tier3=20000 L/s
  - Miner Node: tier0=2000, tier1=5000, tier2=12000, tier3=20000 L/s
- **Note**: Steam is consumed only when the node is actually working. A non-working node (e.g. missing drilling pipe, not yet at bedrock) does not consume its share.
- **No 4× speed bonus** (explicitly disabled)

---

## 8. Node Operation Details

### 8.1 Singularity Miner Node

1. Needs IC2 mining pipe (`miningPipe`) in the input slot
2. Node drills downward, placing mining pipe tip (`miningPipeTip`)
3. After reaching bedrock, scans ores within radius (by tier 24×24/48×48/64×64/96×96)
4. Uses FakePlayer to mine ores; drops are pushed to hub OutputBus
5. Work cycle: 8s/5s/3s/1s (by tier)
6. Fortune: normal ores 2/3/4/5, small ores 5/5/6/7

By tier parameter table:

| Tier | Mining Radius | Range | Fortune (normal) | Fortune (small vein) | Work Cycle | Steam Cost/tick |
|---|---|---|---|---|---|---|
| 0 (base) | 12 | 25×25 | 2 | 5 | 160t (8s) | 2,000 |
| 1 (Reinforced I) | 24 | 49×49 | 3 | 5 | 100t (5s) | 5,000 |
| 2 (Reinforced II) | 32 | 65×65 | 4 | 6 | 60t (3s) | 12,000 |
| 3 (Reinforced III) | 48 | 97×97 | 5 | 7 | 20t (1s) | 20,000 |

### 8.2 Singularity Drilling Node

1. Needs IC2 mining pipe in input slots (3 slots)
2. Node drills downward to bedrock
3. After reaching bedrock, extracts underground fluid once every 8 work cycles (about 8 seconds)
4. Extraction range: 1×1/2×2/4×4/8×8 chunks (by tier)
5. Extraction coefficient: 10.0/12.0/15.0/18.0 (by tier)
6. Fluid lock: The fluid type of the first extraction is locked; only the same fluid is extracted afterwards
7. Auto-disables and retracts mining pipe when fluid is depleted
8. Output is pushed to hub OutputHatch

By tier parameter table:

| Tier | Extraction Coefficient | Chunk Range | Extraction Interval | Upgrade Singularity Cost |
|---|---|---|---|---|
| 0 (base) | 10.0 | 1×1 | 8 ticks | 0 |
| 1 (Reinforced I) | 12.0 | 2×2 | 8 ticks | 16 |
| 2 (Reinforced II) | 15.0 | 4×4 | 8 ticks | 32 |
| 3 (Reinforced III) | 18.0 | 8×8 | 8 ticks | 64 |

---

## 9. Chip Functions

### 9.1 HubSingularityChip (Hub Singularity Chip)

- Steam Hub: **Required** to enable node transfer
- Water Hub: **Required** to enable node transfer
- Singularity Drilling Hub: Optional, only for debugging (right-click hub to send binding debug info)
- Right-click node while held: Adjust transfer rate percentage

### 9.2 ReinforcedHubSingularityChip (Reinforced Hub Singularity Upgrade Chip)

- **Only effective on tier 3 (TungstenSteel) Steam Hub**
- Functions:
  - Enables dense/supercritical steam compatibility
  - Capacity ×10
  - Allows Overpressure Steam Cache Node binding
  - Backward compatible with all `HubSingularityChip` functions
- Not effective on non-tier-3 hubs (GUI shows red "Requires higher hub tier")

---

## 10. Debug Function

Hold a `HubSingularityChip` and right-click any hub to send binding debug info to the chat box:

- Steam/Water Hub: Shows coordinates, dimension, mode (output/input) of all bound nodes
- Singularity Drilling Hub: Also shows node type (miner/drilling) and active status

---

## 11. Important Notes

> ⚠️ **Key Warnings:**
> 1. Binding cost is not repeated (`gtsr.singularity_consumed` tag is never cleared)
> 2. Overpressure Steam Cache Node binding costs 8 singularities
> 3. Normal Steam/Water Cache Node binding costs no singularities
> 4. Overworld dimension binding fixed (v1.7.13)
> 5. Tier and storage units strictly correspond
> 6. TungstenSteel tier requires at least 1 overpressure storage unit
> 7. Reinforced chip only effective on TungstenSteel tier
> 8. Screwdriver right-click toggles overflow input mode
> 9. Singularity Drilling Hub requires superheated steam, no 4× speed
> 10. Steam consumption scales with node tier
> 11. Nodes can work cross-dimensionally (drilling node)
> 12. Drilling node fluid lock
> 13. Miner/Drilling node upgrade items are different
> 14. Node upgrades must be done tier by tier

> ℹ️ **Tip:** For full specs of each machine, see the Multiblock Machines Overview; for parameters of hatches and storage units, see the Components & Items detail page. For GTSR's recipe system, see [Recipes](Recipes_EN).

---

GTSR Wiki v1.7.15 | [Back to Home](Home_EN) | [中文](Hub-System_CN)
