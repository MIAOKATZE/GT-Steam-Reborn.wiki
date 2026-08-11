# Hub-Node Binding System

The Hub-Node binding system is GTSR's core cross-chunk transfer mechanism, allowing players to bind "cache nodes" or "remote working nodes" to "hub multiblock machines", enabling cross-chunk and even cross-dimensional fluid transfer and remote operations.

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Three Hubs Overview](#2-three-hubs-overview)
3. [Six Nodes Overview](#3-six-nodes-overview)
4. [Binding Mechanism](#4-binding-mechanism)
5. [Hub Terminal Status UI](#5-hub-terminal-status-ui)
6. [Transfer Mechanism](#6-transfer-mechanism)
7. [Capacity System](#7-capacity-system)
8. [Singularity Consumption Mechanism](#8-singularity-consumption-mechanism)
9. [Node Operation Details](#9-node-operation-details)
10. [Chip Functions](#10-chip-functions)
11. [Debug Function](#11-debug-function)
12. [Important Notes](#12-important-notes)

---

## 1. System Overview

The Hub-Node binding system allows players to bind "cache nodes" or "remote working nodes" to "hub multiblock machines", enabling cross-chunk and even cross-dimensional fluid transfer and remote operations.

The system consists of three hub types, six node types, and two chip types, covering three major scenarios: steam transfer, water transfer, and remote mining/drilling. This page provides complete documentation of the binding mechanism, transfer mechanism, capacity system, singularity consumption rules, and node operation details.

---

## 2. Three Hubs Overview

The table below lists the core parameters of the three hub multiblock machines in GTSR.

| Hub | Chinese Name | English Name | Size | Tier | Accepted Nodes | Fluid Type | Steam Consumption |
|---|---|---|---|---|---|---|---|
| `MTESteamHubArray` | 蒸汽枢纽阵列 | Steam Hub Array (SHA) | 9×9×3-32 | Bronze/Steel/TungstenSteel | Steam/Reinforced/Overpressure Steam Cache Node | steam (+dense/supercritical, requires reinforced chip) | None |
| `MTEWaterHubArray` | 蓄水枢纽阵列 | Water Hub Array (WHA) | 7×7×2-31 | Bronze/Steel | Water Cache Node | water, ic2distilledwater | None |
| `MTESingularityDrillingHub` | 奇点钻井枢纽 | Singularity Drilling Hub (SDH) | 12×12×12 | Steel (only) | Singularity Miner/Drilling Node | None (driver type) | 8000 + node tier consumption L/s superheated steam |

---

## 3. Six Nodes Overview

The table below lists the core parameters of the six node types in GTSR.

| Node | Chinese Name | English Name | Bound Hub | Self Capacity | Auto Output Rate | Hub Interaction Rate | Binding Singularity Cost |
|---|---|---|---|---|---|---|---|
| `MTESteamCacheNode` | 蒸汽缓存节点 | Steam Cache Node | Steam Hub | 16,000,000 L | 2,000,000 L/s | 2,000,000 L/s | 0 |
| `MTEReinforcedSteamCacheNode` | 强化蒸汽缓存节点 | Reinforced Steam Cache Node | Steam Hub | 16,000,000 L | 2,000,000 L/s | 2,000,000 L/s | 1 |
| `MTEOverpressureSteamCacheNode` | 超压蒸汽缓存节点 | Overpressure Steam Cache Node | Steam Hub (requires reinforced chip + tier 3) | 256,000,000 L | 64,000,000 L/s | 64,000,000 L/s | 8 |
| `MTEWaterCacheNode` | 水缓存节点 | Water Cache Node | Water Hub | 128,000 L | 16,000 L/s | 16,000 L/s | 0 |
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

Hold the **Hub Terminal** and **right-click the node** (not the hub) to cycle the transfer rate percentage (replaces chip right-click since v1.8.3):

`100% → 80% → 60% → 40% → 20% → 10% → 5% → 1% → 0%`

You can also click the node's rate button in the Hub Terminal status UI (see next section).

---

## 5. Hub Terminal Status UI

The **Hub Terminal** is a handheld remote management device (added in v1.8.2), crafted with 1×Steam Entangled Singularity surrounded by 8×steel plates. Right-click any hub controller with it to open that hub's status terminal UI. Two terminal types:

### 5.1 Cache Hub Status Terminal (Steam & Water hubs)

![Cache Hub Status Terminal](images/HubTerminalCacheStatus.png)

(Image pending: this image exists only in the README/ directory; missing from plan/wiki/images/)

Lists all bound cache nodes, one row per node: node icon, custom name (default name if unnamed), coordinates + dimension, fluid type, storage/capacity (K/M/G formatted, 2 decimals).

Three 16×16 icon buttons on the right of each row (hover for tooltips):

| Button | Icon | Function |
|---|---|---|
| Rate cycle | Progress icon (tooltip shows current %) | Click to cycle transfer rate tiers |
| Mode toggle | export (output: node→hub) / import (input: hub→node), switches with state | Click to toggle direction mode |
| Auto-output | Power on/off icon, switches with state | Toggle node auto fluid output to the front-facing container (decoupled from direction mode) |

Each row also has a rename text field + confirm button (≤24 chars, trimmed server-side).

**Handheld shortcuts** (v1.8.3): right-click a node with the terminal = cycle rate; sneak+right-click = toggle input/output mode.

### 5.2 Drilling Hub Status Terminal (Singularity Drilling Hub)

![Drilling Hub Status Terminal](images/HubTerminalDrillingStatus.png)

(Image pending: this image exists only in the README/ directory; missing from plan/wiki/images/)

Lists all bound miner/drilling nodes: icon, custom name, tier (Mk1~4), status (running/idle/stopped), coordinates + dimension.

Buttons on the right of each row:

| Button | Icon | Function |
|---|---|---|
| Start/stop toggle | Power icon | Remotely start/stop the node |
| Quick recycle | Export icon | Available when the node is fully stopped or idle (greyed out otherwise); clears deployed pipe blocks in the world and returns them as IC2 mining pipes via the output bus |
| Upgrade | Green arrow up | In-GUI upgrade (consumes upgrade items + singularities from inventory, tier by tier) |

Renaming works the same as in the cache hub terminal. Custom names also appear in the WAILA tooltip header and the node's own GUI title (v1.8.3).

#### 5.2.1 Node Teleportation (Phase Teleport)

Each bound node row in the drilling hub status terminal also provides a **teleport button** that instantly moves the player to the corresponding node:

- **Target location**: Directly above the node block at y+1. If that position is unsafe (not air or no solid ground below), the search continues upward for the nearest safe air block.
- **Dimensional support**: Same-dimension teleport closes the GUI and sets the player position directly; cross-dimensional travel uses the GT5U dimension transfer helper, automatically dismounting, loading chunks, and syncing state.
- **Singularity cost**: 1 Steam Entangled Singularity is consumed from the player's main inventory **only after** a safe landing spot is found. If no safe spot is found or the player has no singularity, no teleport occurs.
- **No cooldown**: Each click is evaluated independently with no extra cooldown.

> ℹ️ **Note**: This feature is currently only available through the Singularity Drilling Hub status terminal, allowing players to quickly reach remote working nodes.

---

## 6. Transfer Mechanism

### 6.1 Steam Hub

- **Cross-dimensional supported**: Gets target dimension via `DimensionManager.getWorld(dim)`
- Transfer frequency: Every 20 ticks (1 second)
- Transfer direction: Bidirectional (output mode hub → node, input mode node → hub)
- Auto output: Pushes to front pipe via `SteamHubOutputHatch` at rate 20,000,000 L/s

### 6.2 Water Hub

- **Same dimension only**: `if (node.dimensionId != dimId) continue;`
- Transfer frequency: Every 20 ticks
- Auto output rate: 1,280,000 L/s

### 6.3 Singularity Drilling Hub

- **Cross-dimensional supported**: Nodes can be in any dimension
- Node work is driven by the node itself; the hub only consumes steam to stay active
- Output push: Miner Node → hub OutputBus; Drilling Node → hub OutputHatch

---

## 7. Capacity System

### 7.1 Steam Hub Capacity

```
Total capacity = normal units×320,000,000 + reinforced units×1,280,000,000 + overpressure units×20,480,000,000
Chip bonus: Hub Singularity Chip ×5 total; Reinforced chip (tier 3 only) ×20 total
```

Storage unit limit scales with structure layers: `25 × mStackCount` (1-30 layers = 25-750 units)

**Tier and storage unit strict correspondence**:

- Bronze: Can only use normal storage units
- Steel: Can only use reinforced storage units
- TungstenSteel: Must use overpressure storage units (at least 1)

### 7.2 Water Hub Capacity

```
Total capacity = normal units×1,280,000 + reinforced units×5,120,000
```

Storage unit limit: `9 × mStackCount` (1-30 layers = 9-270 units)

- Bronze: Can only use normal hub storage units
- Steel: Can only use reinforced hub storage units

### 7.3 Singularity Drilling Hub

No internal fluid storage, does not use storage units. Output is pushed directly to OutputBus/OutputHatch.

---

## 8. Singularity Consumption Mechanism

### 8.1 Binding Consumption

| Node | Cost | Notes |
|---|---|---|
| Steam Cache Node | 0 | Not consumed |
| Reinforced Steam Cache Node | 1 | |
| Overpressure Steam Cache Node | 8 | Requires hub with reinforced chip + tier 3 |
| Water Cache Node | 0 | Not consumed (explicit in code comments) |
| Singularity Miner Node | 1 | |
| Singularity Drilling Node | 1 | |

Binding consumption is marked via the `gtsr.singularity_consumed` NBT tag, **never cleared** (the same node item will not consume again on re-binding).

### 8.2 Node Upgrade Consumption (Miner/Drilling Node)

| Upgrade to tier | Miner Node Upgrade Item | Drilling Node Upgrade Item | Singularity Cost |
|---|---|---|---|
| tier 1 (Reinforced I) | OreDrill1 | OilDrill2 | 16 |
| tier 2 (Reinforced II) | OreDrill2 | OilDrill3 | 32 |
| tier 3 (Reinforced III) | OreDrill3 | OilDrill4 | 64 |
| tier 4 (Reinforced IV, Miner only) | OreDrill4 | — | 256 |

> ⚠️ **Warning:** Upgrades must be done tier by tier (no skipping).

### 8.3 Singularity Drilling Hub Steam Consumption

- **Must use superheated steam** (`ic2superheatedsteam`)
- Base consumption: 8,000 L/s (fixed cost for hub to stay active)
- Each active working node consumes extra (by node tier):
  - Drilling Node: tier0=2000, tier1=6000, tier2=12000, tier3=20000 L/s
  - Miner Node: tier0=5000, tier1=10000, tier2=20000, tier3=80000, tier4=240000 L/s
- **Note**: Steam is consumed only when the node is actually working. A non-working node (e.g. missing drilling pipe, not yet at bedrock) does not consume its share.
- **No 4× speed bonus** (explicitly disabled)

---

## 9. Node Operation Details

### 9.1 Singularity Miner Node

1. Needs IC2 mining pipe (`miningPipe`) in the input slot
2. Node drills downward, placing mining pipe tip (`miningPipeTip`)
3. After reaching bedrock, scans ores within radius (by tier 64×64/96×96/128×128/192×192/288×288)
4. Uses FakePlayer to mine ores; drops are pushed to hub OutputBus
5. Work cycle: 4s/3s/2s/1s/10t (by tier)
6. Fortune (both modes unified, truncation removed since v1.10.54): same for normal & small ores (6/7/8/9/10, by tier); GT5U `GTOreAdapter` truncates fortune>3 to 3, so since v1.10.54 both raw/crushed modes first take the GT ore base drops (1 raw normal / 2 raw rich, `isNatural` forced), then append vanilla formula extras `max(0, nextInt(fortune+2)-1)` — 6~10 fully effective; non-GT ores use `block.getDrops(fortune)` directly
7. Crushed mode (v1.10.54): toggled by screwdriver right-click (NBT-persisted); when on, ore drops are replaced with the matching crushed ore, quantity = original count × macerator recipe primary output × 1.5 (no recipe falls back to ×3 legacy behavior); already-processed forms or ores without a matching crushed product keep their original drops
8. **Chunk loading**: binding to a hub automatically force-loads the node's own and work-range chunks for stable remote operation

By tier parameter table:

| Tier | Mining Radius | Range | Fortune | Work Cycle | Steam Cost L/s |
|---|---|---|---|---|---|
| 0 (base) | 32 | 64×64 | VI | 80t (4s) | 5,000 |
| 1 (Reinforced I) | 48 | 96×96 | VII | 60t (3s) | 10,000 |
| 2 (Reinforced II) | 64 | 128×128 | VIII | 40t (2s) | 20,000 |
| 3 (Reinforced III) | 96 | 192×192 | IX | 20t (1s) | 80,000 |
| 4 (Reinforced IV) | 144 | 288×288 | X | 10t | 240,000 |

### 9.2 Singularity Drilling Node

1. Needs IC2 mining pipe in input slots (3 slots)
2. Node drills downward to bedrock
3. After reaching bedrock, extracts underground fluid once every 8 ticks (0.4 seconds)
4. Extraction range: 1×1/2×2/4×4/8×8 chunks (by tier)
5. Extraction coefficient: 10.0/12.0/15.0/18.0 (by tier)
6. Fluid lock: The fluid type of the first extraction is locked; only the same fluid is extracted afterwards
7. Auto-disables and retracts mining pipe when fluid is depleted
8. Output is pushed to hub OutputHatch
9. **Chunk loading**: binding to a hub automatically force-loads the node's own and work-range chunks for stable remote operation

By tier parameter table:

| Tier | Extraction Coefficient | Chunk Range | Extraction Interval | Upgrade Singularity Cost |
|---|---|---|---|---|
| 0 (base) | 10.0 | 1×1 | 8 ticks | 0 |
| 1 (Reinforced I) | 12.0 | 2×2 | 8 ticks | 16 |
| 2 (Reinforced II) | 15.0 | 4×4 | 8 ticks | 32 |
| 3 (Reinforced III) | 18.0 | 8×8 | 8 ticks | 64 |

---

## 10. Chip Functions

### 10.1 HubSingularityChip (Hub Singularity Chip)

- Steam Hub: **Required** to enable node transfer; hub total capacity ×5 when installed (same on Water Hub)
- Water Hub: **Required** to enable node transfer
- Singularity Drilling Hub: Optional, only for debugging (right-click hub to send binding debug info)
- ~~Right-click node while held: Adjust transfer rate percentage~~ (removed in v1.8.3; use Hub Terminal right-click on node / terminal UI button instead)

### 10.2 ReinforcedHubSingularityChip (Reinforced Hub Singularity Upgrade Chip)

- **Only effective on tier 3 (TungstenSteel) Steam Hub**
- Functions:
  - Enables dense/supercritical steam compatibility
  - Capacity ×20
  - Allows Overpressure Steam Cache Node binding
  - Backward compatible with all `HubSingularityChip` functions
- Not effective on non-tier-3 hubs (GUI shows red "Requires higher hub tier")

---

## 11. Debug Function

Hold a `HubSingularityChip` and right-click any hub to send binding debug info to the chat box:

- Steam/Water Hub: Shows coordinates, dimension, mode (output/input) of all bound nodes
- Singularity Drilling Hub: Also shows node type (miner/drilling) and active status

---

## 12. Important Notes

> ⚠️ **Key Warnings:**
> 1. Binding cost is not repeated (`gtsr.singularity_consumed` tag is never cleared)
> 2. Overpressure Steam Cache Node binding costs 8 singularities
> 3. Normal Steam/Water Cache Node binding costs no singularities
> 4. Overworld dimension binding fixed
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

[Back to Home](Home) | [中文](Hub-System_CN)

> Last verified: v1.10.57 | Date: 2026-08-11
