# Hub-Node Binding System

The Hub-Node binding system is GTSR's core cross-chunk transfer mechanism, allowing players to bind "cache nodes" or "remote working nodes" to "hub multiblock machines", enabling cross-chunk and even cross-dimensional fluid transfer and remote operations.

> [Prosperity Dimension](Prosperity-Dimension_EN) · [Industrial Fluids](Industrial-Fluids_EN)

Current baseline: **GTNH 2.9.0-RC-2 / GT5U 5.09.54.205**. Universal fluid nodes can transport remote Prosperity resources. Each reservoir hub stores one fluid type at a time; use separate hubs/tanks for the six raw fluids and intermediates. Cross-dimension links require accessible target worlds and nodes; binding alone does not guarantee unlimited chunk loading.

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Three Hubs Overview](#2-three-hubs-overview)
3. [Twelve Nodes Overview](#3-twelve-nodes-overview)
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

The system consists of three hub types, twelve node types (six cache nodes, four singularity compartments, two remote working nodes), and two chip types, covering three major scenarios: steam transfer, universal fluid transfer, and remote mining/drilling. This page provides complete documentation of the binding mechanism, transfer mechanism, capacity system, singularity consumption rules, and node operation details.

---

## 2. Three Hubs Overview

The table below lists the core parameters of the three hub multiblock machines in GTSR.

| Hub | Chinese Name | English Name | Size | Tier | Accepted Nodes | Fluid Type | Steam Consumption |
|---|---|---|---|---|---|---|---|
| `MTESteamHubArray` | 蒸汽枢纽阵列 | Steam Hub Array (SHA) | 9×32×9 (variable height 3~32) | Bronze/Steel/TungstenSteel | Steam/Reinforced/Overpressure Steam Cache Node + Singularity Steam (Output) Compartment | steam (+dense/supercritical, requires reinforced chip) | None |
| `MTEWaterHubArray` | 蓄水枢纽阵列 | Water Hub Array (WHA) | 7×7×2-31 | Bronze/Steel/TungstenSteel | Universal Fluid Cache Node family (3) + Singularity Fluid Input/Output Compartment | Any fluid (one fluid type per hub at a time, single-type lock) | None |
| `MTESingularityDrillingHub` | 奇点钻井枢纽 | Singularity Drilling Hub (SDH) | 12×12×12 | Steel (only) | Singularity Miner/Drilling Node | None (driver type) | 8000 + node tier consumption L/s superheated steam |

---

## 3. Twelve Nodes Overview

The table below lists the core parameters of the twelve node/compartment types in GTSR.

| Node/Compartment | Chinese Name | English Name | Bound Hub | Direction Mode | Self Capacity | Auto Output Rate | Hub Interaction Rate | Binding Singularity Cost |
|---|---|---|---|---|---|---|---|---|
| `MTESteamCacheNode` | 蒸汽缓存节点 | Steam Cache Node | Steam Hub | Switchable | 16,000,000 L | 2,000,000 L/s | 2,000,000 L/s | 0 |
| `MTEReinforcedSteamCacheNode` | 强化蒸汽缓存节点 | Reinforced Steam Cache Node | Steam Hub | Switchable | 64,000,000 L | 8,000,000 L/s | 8,000,000 L/s | 1 |
| `MTEOverpressureSteamCacheNode` | 超压蒸汽缓存节点 | Overpressure Steam Cache Node | Steam Hub (requires reinforced chip + tier 3) | Switchable | 256,000,000 L | 64,000,000 L/s | 64,000,000 L/s | 8 |
| `MTEWaterCacheNode` | 通用流体缓存节点 | Universal Fluid Cache Node | Water Hub | Switchable | 2,000,000 L | 64,000 L/s | 64,000 L/s | 0 |
| `MTEReinforcedWaterCacheNode` | 耐压通用流体缓存节点 | Reinforced Universal Fluid Cache Node | Water Hub | Switchable | 8,000,000 L | 256,000 L/s | 256,000 L/s | 0 |
| `MTEOverpressureWaterCacheNode` | 超压通用流体缓存节点 | Overpressure Universal Fluid Cache Node | Water Hub (requires reinforced chip + tier 3) | Switchable | 32,000,000 L | 2,000,000 L/s | 2,000,000 L/s | 0 |
| `MTESingularitySteamCompartment` | 奇点通用蒸汽仓 | Singularity Steam Compartment | Steam Hub | **Locked: receive from hub** | 8,000,000 L | 8,000,000 L/s | 8,000,000 L/s base × rate tier | 1 |
| `MTESingularitySteamOutputCompartment` | 奇点通用蒸汽输出仓 | Singularity Steam Output Compartment | Steam Hub | **Locked: send to hub** | 8,000,000 L | 8,000,000 L/s | 8,000,000 L/s base × rate tier | 1 |
| `MTESingularityFluidInputCompartment` | 奇点输入仓 | Singularity Fluid Input Compartment | Water Hub | **Locked: receive from hub** | 256,000 L | — (no auto-output) | 256,000 L/s base × rate tier | 0 |
| `MTESingularityFluidOutputCompartment` | 奇点输出仓 | Singularity Fluid Output Compartment | Water Hub | **Locked: send to hub** | 256,000 L | — (no auto-output) | 256,000 L/s base × rate tier | 0 |
| `MTESingularityMinerNode` | 奇点采矿节点 | Singularity Miner Node | Singularity Drilling Hub | Fixed output | — | — | — | 1 |
| `MTESingularityDrillingNode` | 奇点钻井节点 | Singularity Drilling Node | Singularity Drilling Hub | Fixed output | — | — | — | 1 |

> ℹ️ **Note:**
> - The Universal Fluid Cache Node family was water-only in early versions and was renamed when the Water Hub became fluid-agnostic (machine ID unchanged, no save migration needed).
> - Singularity compartments are **mode-locked** cache compartments: terminal/GUI/right-click cannot switch their direction; right-clicking a bound compartment only unbinds (no mode flip). The singularity steam compartments accept the full steam family (steam/superheated/supercritical/dense); the fluid input/output compartments accept any fluid.
> - Singularity compartments are **hatch-based** (each extends its pressure-steam/hub hatch counterpart) and **can join the corresponding hub multiblock structure** (accepted by the structure 'C' piece); they have **no GUI**; **pipes cannot inject into them** (canTankBeFilled/acceptsFluid blocked — hub link only). Their effective hub interaction rate = fixed base × transfer rate tier (steam compartments base 8,000,000 L/s, fluid compartments base 256,000 L/s, see §4.5).
> - **Recipe origin (since v1.10.84)**: the Singularity Steam (Output) Compartment uses a **Reinforced Steam Cache Node** as its base (16 Steam Entangled Singularities + LV Sensor/Emitter ×8 + LV circuits ×16 + triple steel plates ×32, assembler); the Singularity Fluid Input/Output Compartment uses a **Reinforced Universal Fluid Cache Node** as its base (24 singularities + LV Sensor/Emitter ×12 + LV circuits ×24 + pulsating iron plates ×48). Receiving compartments use the LV Sensor, sending compartments the LV Emitter (solder 1144, 3200t, LV).
> - **Capacity limit tier** (S4): the whole cache node family plus the two receiving compartments (Singularity Steam Compartment, Singularity Fluid Input Compartment) support a 9-step cycle {100, 80, 60, 40, 20, 10, 5, 2, 1}% (see §4.5); send-type compartments are excluded.
> - Breaking a bound node/compartment drops it with the hub binding retained.

<img src="images/MTECacheNodesAndSingularityCompartments.png" width="300" alt="Cache Nodes & Singularity Compartments">

<img src="images/MTERemoteWorkerNodes.png" width="300" alt="Remote Worker Nodes">

> ℹ️ **Note:** Cache nodes are digital tanks; they can store and auto-output independently without binding to a hub.

---

## 4. Binding Mechanism

### 4.1 Binding Process (Steam/Water Hub)

1. Place a `HubSingularityChip` in the hub controller slot (Singularity Drilling Hub does not need a chip)
2. Hold the node item and right-click the hub controller
3. System checks: chip installed? Enough singularities in inventory? → Consumes singularity, writes NBT, hub registers node
4. First binding defaults to **output mode** (hub → node pushes fluid)

> ℹ️ **Whole-stack bind (since v1.11.32)**: hold a node item and **Alt+right-click** the hub controller to bind the entire held stack at once (singularity cost = per-node cost × stack size); a plain right-click still binds/flips/unbinds a single item.

> ℹ️ **Binding maintenance (since v1.10.83)**: after a successful binding, the node/compartment re-registers with its hub idempotently every 600 ticks (30 seconds; retried 20 ticks after a failure); if a hub is demolished and rebuilt at the same position, bindings recover automatically within 30 seconds — no re-binding needed. Hubs without a chip also periodically prune dangling binding records (only fluid transfer itself requires a chip).

### 4.2 Binding Process (Singularity Drilling Hub)

1. Hold the Singularity Miner/Drilling Node and right-click the hub controller
2. Consumes 1 Steam Entangled Singularity
3. Binds to fixed output mode (node → hub pushes output)

### 4.3 Mode Switching (Steam/Water Hub)

Right-click the same hub controller to cycle modes:

- 1st right-click: bind, **output mode** (hub → node)
- 2nd right-click: switch to **input mode** (node → hub)
- 3rd right-click: unbind

> ⚠️ **Singularity compartment exception (mode lock):** The four singularity compartments have a permanently fixed direction (compartment = receive from hub, output compartment = send to hub) and do not join the cycle — right-clicking a bound compartment on the hub **only unbinds, no mode flip**; the mode button in the hub terminal status UI (rejected server-side) cannot change their direction either.

> ⚠️ **Warning:** The NBT `output` field semantics is counter-intuitive:
> - `output=false` → **output mode** (hub → node pushes fluid)
> - `output=true` → **input mode** (node → hub extracts fluid)

### 4.4 Mode Switching (Singularity Drilling Hub)

- 1st right-click: bind
- 2nd right-click: unbind (no mode switch)

### 4.5 Rate Tier & Capacity Tier Adjustment

**Transfer rate tier (six cache nodes + four singularity compartments)**: Hold the **Hub Terminal** and **right-click the node/compartment** (not sneaking) to cycle the transfer rate percentage:

`100% → 80% → 60% → 40% → 20% → 10% → 5% → 2% → 1% → 0%`

You can also click the row's rate button in the Hub Terminal status UI (see next section). For the four singularity compartments, the effective hub interaction rate = fixed base × rate tier (steam compartments base 8,000,000 L/s, fluid compartments base 256,000 L/s).

**Capacity limit tier (S4, six cache nodes + the two receiving compartments)**: **Sneak+right-click with the terminal** on a node/receiving compartment to locally cycle the capacity limit percentage:

`100% → 80% → 60% → 40% → 20% → 10% → 5% → 2% → 1%`

Send-type compartments do not support capacity tiers; sneak+right-clicking them only shows a locked hint. Since v1.10.79, Shift+right-click without holding the terminal no longer triggers any interaction.

- Applies to: the six cache nodes + the Singularity Steam Compartment + the Singularity Fluid Input Compartment; send-type compartments (output-only tank) are excluded.
- Also cyclable remotely via the capacity button in the Hub Terminal status UI (see next section).
- The tier persists via NBT (`mCapacityLimitPercent`) in three places (tile save / item NBT / hub registry) and survives relog.
- **Soft retention of excess**: fluid above a lowered limit is kept in the tank (not destroyed); only new input is rejected.
- **Direction mode switching paths**: only the mode button in the terminal status UI and right-clicking the hub while holding the node remain (the handheld terminal's sneak+right-click now cycles the capacity tier instead).

---

## 5. Hub Terminal Status UI

The **Hub Terminal** is a handheld remote management device, crafted with 1×Steam Entangled Singularity surrounded by 8×steel plates. Right-click any hub controller with it to open that hub's status terminal UI. Two terminal types:

### 5.1 Cache Hub Status Terminal (Steam & Water hubs)

![Cache Hub Status Terminal](images/HubTerminalCacheStatus.png)

Lists all bound cache nodes, one row per node: node icon, custom name (default name if unnamed), coordinates + dimension, fluid type, storage/capacity (K/M/G formatted, 2 decimals).

Five 16×16 icon buttons on the right of each row (hover for tooltips):

| Button | Icon | Function |
|---|---|---|
| Rate cycle | Progress icon (tooltip shows current %) | Click to cycle transfer rate tiers (six cache nodes + four singularity compartments; disabled for offline rows) |
| Capacity cycle | Capacity icon (tooltip shows current %) | Click to cycle capacity limit tiers (cache nodes + the two receiving compartments; disabled for send-type compartments) |
| Mode toggle | export (output: node→hub) / import (input: hub→node), switches with state | Click to toggle direction mode (singularity compartments are mode-locked, rejected server-side) |
| Auto-output | Power on/off icon, switches with state | Toggle node auto fluid output to the front-facing container (decoupled from direction mode; compartments have no such mechanic) |
| Teleport | Locator icon | Teleports the player directly above the corresponding node; consumes 1 Steam Entangled Singularity from your main inventory only after a safe landing spot is confirmed (cross-dimensional supported) |

Each row also has a rename text field + confirm button (≤24 chars, trimmed server-side).

**Handheld shortcuts**: right-click (non-sneaking) a node/compartment with the terminal = cycle its transfer rate tier; sneak+right-click with the terminal = cycle the capacity limit tier (send-type compartments only show a locked hint). Direction modes can only be switched via the status UI's mode button or by right-clicking the hub while holding the node.

### 5.2 Drilling Hub Status Terminal (Singularity Drilling Hub)

![Drilling Hub Status Terminal](images/HubTerminalDrillingStatus.png)

Lists all bound miner/drilling nodes: icon, custom name, tier (Mk1~4), status (running/idle/stopped), coordinates + dimension.

Buttons on the right of each row:

| Button | Icon | Function |
|---|---|---|
| Start/stop toggle | Power icon | Remotely start/stop the node |
| Quick recycle | Export icon | Available when the node is fully stopped or idle (greyed out otherwise); clears deployed pipe blocks in the world and returns them as IC2 mining pipes via the output bus |
| Upgrade | Green arrow up | In-GUI upgrade (consumes upgrade items + singularities from inventory, tier by tier) |

Renaming works the same as in the cache hub terminal. Custom names also appear in the WAILA tooltip header and the node's own GUI title.

#### 5.2.1 Node Teleportation (Phase Teleport)

Each bound node row in the drilling hub status terminal also provides a **teleport button** that instantly moves the player to the corresponding node:

- **Target location**: Directly above the node block at y+1. If that position is unsafe (not air or no solid ground below), the search continues upward for the nearest safe air block.
- **Dimensional support**: Same-dimension teleport closes the GUI and sets the player position directly; cross-dimensional travel uses the GT5U dimension transfer helper, automatically dismounting, loading chunks, and syncing state.
- **Singularity cost**: 1 Steam Entangled Singularity is consumed from the player's main inventory **only after** a safe landing spot is found. If no safe spot is found or the player has no singularity, no teleport occurs.
- **No cooldown**: Each click is evaluated independently with no extra cooldown.

> ℹ️ **Note**: Both the cache hub and drilling hub status terminals provide this teleport function, letting players quickly reach remote nodes.

---

## 6. Transfer Mechanism

### 6.1 Steam Hub

- **Cross-dimensional supported**: Gets target dimension via `DimensionManager.getWorld(dim)`
- Transfer frequency: Every 20 ticks (1 second)
- Transfer direction: Bidirectional (output mode hub → node, input mode node → hub)
- Auto output: Pushes to front pipe via `SteamHubOutputHatch` at rate 20,000,000 L/s

### 6.2 Water Hub

- **Cross-dimensional supported**: Like the steam hub, water hub nodes can transfer cross-dimensionally
- **Any fluid type**: Any fluid can be transferred (universal fluid cache nodes / singularity fluid compartments / hub input-output hatches); the hub's `mStoredFluidType` single-type lock applies — one fluid per hub at a time
- Transfer frequency: Every 20 ticks
- Auto output rate: 1,280,000 L/s
- **Overpressure node gating**: Binding the Overpressure Universal Fluid Cache Node requires a tier 3 hub + Reinforced Hub Singularity Chip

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
Total capacity = normal units×1,280,000 + reinforced units×5,120,000 + overpressure units×20,480,000
Chip bonus: Hub Singularity Chip ×5 total; Reinforced chip (tier 3 only) ×20 total (takes priority over ×5)
```

Storage unit limit: `9 × mStackCount` (1-30 layers = 9-270 units)

**Tier and storage unit strict correspondence** (3-tier structure, mirroring the Steam Hub):

- Bronze: Can only use normal hub storage units
- Steel: Can only use reinforced hub storage units
- TungstenSteel: Must use overpressure hub storage units (at least 1)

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
| Universal Fluid Cache Node | 0 | Not consumed |
| Reinforced Universal Fluid Cache Node | 0 | Universal fluid family all 0 |
| Overpressure Universal Fluid Cache Node | 0 | Requires hub with reinforced chip + tier 3, but binding itself costs no singularity |
| Singularity Steam Compartment | 1 | Mode-locked (receive from hub) |
| Singularity Steam Output Compartment | 1 | Mode-locked (send to hub) |
| Singularity Fluid Input Compartment | 0 | Mode-locked (receive from hub) |
| Singularity Fluid Output Compartment | 0 | Mode-locked (send to hub) |
| Singularity Miner Node | 1 | |
| Singularity Drilling Node | 1 | |

Binding consumption is marked via the `gtsr.singularity_consumed` NBT tag, **never cleared** (the same node item will not consume again on re-binding). Breaking a bound node drops it with the binding retained.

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
6. Fortune (both modes unified, no truncation): same for normal & small ores (6/7/8/9/10, by tier); GT5U `GTOreAdapter` truncates fortune>3 to 3, so both raw/crushed modes first take the GT ore base drops (1 raw normal / 2 raw rich, `isNatural` forced), then append vanilla formula extras `max(0, nextInt(fortune+2)-1)` — 6~10 fully effective; non-GT ores use `block.getDrops(fortune)` directly
7. Crushed mode: toggled by screwdriver right-click (NBT-persisted); when on, ore drops are replaced with the matching crushed ore, quantity = original count × macerator recipe primary output × 1.5 (×3 fallback without a recipe); already-processed forms or ores without a matching crushed product keep their original drops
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
3. After reaching bedrock, extracts underground fluid once every 8 seconds (EXTRACTION_INTERVAL × WORK_CYCLE = 160 ticks)
4. Extraction range: 1×1/2×2/4×4/8×8 chunks (by tier)
5. Extraction coefficient: 10.0/12.0/15.0/18.0 (by tier)
6. Fluid lock: The fluid type of the first extraction is locked; only the same fluid is extracted afterwards
7. Auto-disables and retracts mining pipe when fluid is depleted
8. Output is pushed to hub OutputHatch
9. **Chunk loading**: binding to a hub automatically force-loads the node's own and work-range chunks for stable remote operation

By tier parameter table:

| Tier | Extraction Coefficient | Chunk Range | Extraction Interval | Upgrade Singularity Cost |
|---|---|---|---|---|
| 0 (base) | 10.0 | 1×1 | 8 seconds | 0 |
| 1 (Reinforced I) | 12.0 | 2×2 | 8 seconds | 16 |
| 2 (Reinforced II) | 15.0 | 4×4 | 8 seconds | 32 |
| 3 (Reinforced III) | 18.0 | 8×8 | 8 seconds | 64 |

### 9.3 Cache Node Status Appearance System

Cache nodes and singularity compartments switch their in-world appearance based on binding state / direction mode / stored fluid. State is synced by the server via the description packet (`mte` tag of S35PacketUpdateTileEntity) whenever it changes, and the client re-renders immediately.

- **Cache node top face, 3 layers**: [base, fluid window, status frame]; the family-default fluid window is shown even when unbound (status frame gray). The base texture follows the formed structure tier (steam LV = bronze top, reinforced = steel top, overpressure = overpressure casing; water family likewise); when bound, the status frame is red-orange = receiving from hub (receiver), purple-blue = sending to hub (sender).
- **Singularity compartments: 3-layer front + single-layer top**: front = [base, fluid window, semantically fixed frame] (receive compartments always red-orange, send compartments always purple-blue — never changes with binding); the top face is a single base layer only. The base texture follows the casing of the hub structure it is placed in (falls back to the LV casing when unformed).
- **Controller front face, 3 layers**: both hub controllers render their front as [tier base (bronze/steel/tungstensteel by formed tier), inset fluid window, dedicated frame], other faces a single tier-base layer. The inset window is a 20×20 pane at the face center; the stored fluid name syncs via the description packet, falling back to the default fluid when empty (Steam Hub Array → steam, Water Hub Array → water).
- **Fluid window**: shows the stored fluid in real time, identity-clipped from the same icon source as NEI (no scaling). Cache nodes fall back through "stored fluid → type-string parsing → family default" (steam family → steam, fluid family → water); singularity compartments fall back to their subclass default (steam pair → steam, fluid pair → water); unbound still shows the default window.
- **Fluid-window rendering compatibility**: RC-2 / GT5U 205 uses the new `begin/endDrawingQuads` contract. Runtime detection retains legacy beta-1/2 adaptation; this is historical compatibility information, not a new acceptance test of every old pack. It covers block/item rendering of cache-node top windows, compartment front windows, and hub inset windows.
- **Frame textures**: status frames are 11-frame 32×32 animated textures (frametime=5), pure frames with transparent centers.
- **Item form**: item icons fall back to GT's native 3D block rendering.
- **Switch timing**: Binding, unbinding, mode switch and tank fluid change all trigger a server packet (deduplicated by bound|out|fluidName for cache nodes and bound|fluidName for compartments — zero packets in steady state).

---

## 10. Chip Functions

### 10.1 HubSingularityChip (Hub Singularity Chip)

- Steam Hub: **Required** to enable node transfer; hub total capacity ×5 when installed (same on Water Hub)
- Water Hub: **Required** to enable node transfer (universal fluid cache node family and singularity fluid compartments)
- Singularity Drilling Hub: Optional, only for debugging (right-click hub to send binding debug info)

### 10.2 ReinforcedHubSingularityChip (Reinforced Hub Singularity Upgrade Chip)

- **Only effective on tier 3 (TungstenSteel) hubs — Steam Hub and Water Hub alike**
- Functions:
  - Steam Hub: Enables dense/supercritical steam compatibility
  - Both hubs: Capacity ×20 (takes priority over the Hub Chip's ×5; the two do not stack)
  - Allows Overpressure Steam / Universal Fluid Cache Node binding
  - Right-click a hub to send binding debug info (same as the normal chip)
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
> 2. Overpressure Steam Cache Node binding costs 8 singularities; each singularity steam (output) compartment costs 1
> 3. Normal steam nodes and the whole universal fluid cache node family cost no singularities (universal fluid family all 0)
> 4. Tier and storage units strictly correspond (3-tier structure on both hubs)
> 5. TungstenSteel tier requires at least 1 overpressure storage unit (both hubs)
> 6. Reinforced chip only effective on TungstenSteel tier (both hubs: ×20 capacity, overpressure node gating; Steam Hub additionally unlocks dense/supercritical)
> 7. Water Hub accepts any fluid type, but only one fluid per hub at a time (single-type lock)
> 8. Singularity compartments are mode-locked: right-click when bound only unbinds (no flip); terminal/GUI cannot switch their direction
> 9. Screwdriver right-click toggles overflow input mode
> 10. Singularity Drilling Hub requires superheated steam, no 4× speed
> 11. Steam consumption scales with node tier
> 12. Nodes can work cross-dimensionally (drilling node)
> 13. Drilling node fluid lock
> 14. Miner/Drilling node upgrade items are different
> 15. Node upgrades must be done tier by tier
> 16. Breaking a bound node/compartment drops it with the binding retained
> 17. Transfer rate tiers apply to the six cache nodes and all four singularity compartments (compartment effective rate = fixed base × tier); capacity limit tier = six cache nodes + the two receiving compartments (terminal sneak+right-click or the UI button)

> ℹ️ **Tip:** For full specs of each machine, see the Multiblock Machines Overview; for parameters of hatches and storage units, see the Components & Items detail page. For GTSR's recipe system, see [Recipes](Recipes_EN).

---

[Back to Home](Home) | [中文](Hub-System_CN)

> v1.20.98 documentation update: current RC-2 baseline and Prosperity industrial integration. Detailed capacity, rate, and singularity-cost tables retain their previous review scope; this update does not claim new runtime tests of every parameter.
