# 蒸汽基座机器（9 台）

本页详细介绍 **MTESteamMultiBlockBase** 基类的 9 台多方块机器。该体系机器以蒸汽为主要能源，支持过热蒸汽 4 倍速加速机制（`isHighPressure` 为 true 且供给过热蒸汽时生效）。

返回 [机器总览](Machines-Overview_CN)。

## 目录

1. [奇点钻井枢纽](#1-奇点钻井枢纽-singularity-drilling-hub)
2. [蒸汽流体钻井](#2-蒸汽流体钻井-steam-fluid-drill)
3. [地壳蒸汽掘进机](#3-地壳蒸汽掘进机-crust-steam-borer)
4. [奇点地壳蒸汽掘进机](#4-奇点地壳蒸汽掘进机-void-crust-steam-borer)
5. [地脉蒸汽热解机](#5-地脉蒸汽热解机-vein-steam-pyrolyzer)
6. [大型蒸汽熔炉](#6-大型蒸汽熔炉-large-steam-furnace)
7. [空气压缩机](#7-空气压缩机-air-compressor)
8. [空气离心机](#8-空气离心机-atmospheric-centrifuge)
9. [蒸汽奇点压缩机](#9-蒸汽奇点压缩机-steam-singularity-compressor)

---

## 1. 奇点钻井枢纽 (Singularity Drilling Hub, SDH)

<img src="images/MTESingularityDrillingHub.png" width="400" alt="奇点钻井枢纽">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | SINGULARITY_DRILLING_HUB (27) |
| 类名 | MTESingularityDrillingHub |
| 结构尺寸 | 12×12×12 |
| 基类 | MTESteamMultiBlockBase |
| Tier | 仅 Steel |
| 蒸汽类型 | 仅过热蒸汽（`ic2superheatedsteam`） |
| 超热加速 | 无（显式禁用，必须过热但不获得 4 倍速） |
| 基础蒸汽消耗 | 8,000 L/s |
| 节点蒸汽消耗 | 钻井节点 tier0=2000 / tier1=6000 / tier2=12000 / tier3=20000 L/s；采矿节点 tier0=2000 / tier1=5000 / tier2=12000 / tier3=20000 L/s |
| 蒸汽消耗公式 | 8,000 + Σ(每个活跃工作节点的等级消耗) L/s |
| RecipeMap | 无（checkProcessing 返回 NO_RECIPE） |
| 并行数 | N/A |
| 控制器槽 | HubSingularityChip（启用节点绑定） |
| 工作周期 | 20 ticks |
| isHighPressure | true |

### 工作机制

奇点钻井枢纽是驱动远程采矿/钻井节点的核心枢纽。必须在控制器槽放入 `HubSingularityChip` 才能启用节点绑定功能。

**蒸汽消耗**：在 `onPostTick` 中处理。基础消耗 8,000 L/s，加上每个活跃工作节点按其等级对应的消耗。必须供给过热蒸汽，但**不享受 4 倍速加速**（显式禁用）。

**产出路由**：采矿节点的产出 → 枢纽的 OutputBus；钻井节点的产出 → 枢纽的 OutputHatch。

**节点绑定**：通过芯片与远程 MiningNode / DrillingNode 节点建立绑定关系，枢纽为节点供能并收集产出。

> ⚠️ **警告：** 虽然必须供给过热蒸汽，但本机器不享受 4 倍速加速效果。这是源码显式禁用的设计取舍。

---

## 2. 蒸汽流体钻井 (Steam Fluid Drill, SFD)

<img src="images/MTESteamFluidDrill.png" width="400" alt="蒸汽流体钻井">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | STEAM_FLUID_DRILL (19) |
| 类名 | MTESteamFluidDrill |
| 结构尺寸 | 5×6×5 |
| Tier | Bronze(1) / Steel(2) |
| 蒸汽消耗 | 水/蒸馏水模式 1,000 L/s；盐水/岩浆模式 4,000 L/s |
| 超热加速 | 支持，4 倍速 |
| 产出模式 | 水 (200-2000/200-8000 L) / 蒸馏水 (×0.2) / 盐水 (×0.1) / 岩浆 (×0.005，下界×0.05，仅 Steel) |
| 效率增长 | Bronze +33/tick / Steel +3/tick |
| RecipeMap | GTSRRecipeMaps.steamFluidDrillRecipes（NEI 显示用，不查配方） |
| 特殊 | 螺丝刀右击切换模式（仅 Steel）；Bronze 锁定水模式；切换重置效率 |

### 工作机制

蒸汽流体钻井用于抽取地下流体（水、蒸馏水、盐水、岩浆）。效率随工作时间累积增长，Bronze 增长较快（+33/tick），Steel 增长较慢（+3/tick）但上限更高。

**模式切换**：仅 Steel tier 支持螺丝刀右击切换模式。Bronze 锁定为水模式。切换模式会重置效率累积。

**产出系数**：蒸馏水模式为水模式的 20%，盐水模式为 10%，岩浆模式在其他维度为 0.5%、在下界为 5%。切换模式会重置效率累积。

**岩浆模式**：仅 Steel 可用，产出系数极低（其他维度×0.005，下界×0.05），需大量蒸汽（4,000 L/s）。

**超热加速**：供给过热蒸汽时，工作效率提升至 4 倍。

---

## 3. 地壳蒸汽掘进机 (Crust Steam Borer, CSB)

<img src="images/MTECrustSteamBorer.png" width="400" alt="地壳蒸汽掘进机">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | CRUST_STEAM_BORER (20) |
| 类名 | MTECrustSteamBorer |
| 结构尺寸 | 9×11×9 |
| Tier | Bronze(1) / Steel(2) |
| 蒸汽消耗 | lEUt=100，2,000 L/s |
| 工作周期 | 500 ticks (25 秒) |
| 有效维度 | 主世界(0)、下界(-1) |
| RecipeMap | 无（虚空采矿，DropMap 随机产出） |
| 超热加速 | 支持，4 倍速（125 ticks） |

### 工作机制

地壳蒸汽掘进机是虚空采矿机器，从地壳中随机产出矿物。无需实际挖掘方块，通过 DropMap 随机生成产出。

**工作周期**：默认 500 ticks（25 秒）完成一次采矿。供给过热蒸汽时缩短至 125 ticks（约 6.25 秒）。

**有效维度**：仅主世界和下界可用。

**蒸汽消耗**：固定 2,000 L/s，基于 lEUt=100 换算。

---

## 4. 奇点地壳蒸汽掘进机 (Singularity Crust Steam Borer, SCB)

<img src="images/MTEVoidCrustSteamBorer.png" width="400" alt="奇点地壳蒸汽掘进机">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | SINGULARITY_CRUST_STEAM_BORER (21) |
| 类名 | MTEVoidCrustSteamBorer |
| 结构尺寸 | 9×12×9 |
| Tier | 仅 Steel |
| 蒸汽消耗 | lEUt=400，8,000 L/s |
| 工作周期 | 100 ticks (5 秒) |
| 维度选择 | 控制器槽（mInventory[1]）放入 GTNEIOrePlugin 维度显示物品 |
| 支持维度缩写 | Ow(0), Ne(-1), ED/EA(1), TF(7) |
| RecipeMap | 无（虚空采矿） |
| 超热加速 | 支持，4 倍速（isHighPressure=true） |

### 工作机制

奇点地壳蒸汽掘进机是地壳掘进机的升级版，支持多维度虚空采矿。通过控制器槽放入对应维度的 GTNEIOrePlugin 显示物品来选择采矿维度。

**维度选择**：支持 Ow（主世界 0）、Ne（下界 -1）、ED/EA（末地 1）、TF（暮色森林 7）。不同维度产出不同的矿物分布。

**工作周期**：100 ticks（5 秒），远快于普通版。供给过热蒸汽可进一步加速至 4 倍速。

**蒸汽消耗**：8,000 L/s，消耗较高但效率显著提升。

---

## 5. 地脉蒸汽热解机 (Vein Steam Pyrolyzer, VSP)

<img src="images/MTEVeinSteamPyrolyzer.png" width="400" alt="地脉蒸汽热解机">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | VEIN_STEAM_PYROLYZER (22) |
| 类名 | MTEVeinSteamPyrolyzer |
| 结构尺寸 | 5×7×5 |
| Tier | Bronze(1) / Steel(2) |
| 蒸汽消耗 | lEUt Bronze=50 / Steel=200 |
| 工作时间 | Bronze 7,200 ticks (360 秒) / Steel 3,600 ticks (180 秒) |
| 流体增量/次 | Bronze 10,000 mB / Steel 25,000 mB |
| 芯片范围加成 | 无 0 / T1: +1 (2×2=4 chunk) / T2: +3 (4×4=16 chunk) / T3: +7 (8×8=64 chunk) |
| RecipeMap | 无（操作 UndergroundOil 系统） |
| 超热加速 | 支持，4 倍速（isHighPressure = mSetTier >= 2） |

### 工作机制

地脉蒸汽热解机以蒸汽为能源逆向注入地下，**增加地下流体储量**，解决长期存档流体枯竭问题。直接操作 GTNH 的 UndergroundOil 系统。

**工作机制**：消耗蒸汽向地下油脉注入能量，每次操作增加地下流体储量。Bronze 每次增加 10,000 mB，Steel 每次增加 25,000 mB。

**芯片加成**：在控制器槽放入芯片可扩大作用范围（chunk 数）。T1 覆盖 2×2=4 个区块，T2 覆盖 4×4=16 个区块，T3 覆盖 8×8=64 个区块。

**超热加速**：仅 Steel tier（mSetTier >= 2）启用 isHighPressure，供给过热蒸汽时 4 倍速。

> **提示：** 这是解决 GTNH 长期存档地下流体枯竭问题的关键机器，建议尽早部署。

---

## 6. 大型蒸汽熔炉 (Large Steam Furnace, LSF)

<img src="images/MTELargeSteamFurnace.png" width="400" alt="大型蒸汽熔炉">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | LARGE_STEAM_FURNACE (23) |
| 类名 | MTELargeSteamFurnace |
| 结构尺寸 | 3×5×5（注意 beginStructureBlock(3,3,5)） |
| Tier | Bronze(1) / Steel(2) |
| 并行数 | Bronze=24 / Steel=48 |
| EU 折扣 | Bronze=0.6 (40% 减免) / Steel=0.4 (60% 减免) |
| 时间修正 | Bronze=1/2.5=0.4 (2.5 倍速) / Steel=1/5=0.2 (5 倍速) |
| RecipeMap | RecipeMaps.furnaceRecipes |
| 超热加速 | 支持，4 倍速（isHighPressure = mSetTier >= 2） |

### 工作机制

大型蒸汽熔炉是原版熔炉的多方块强化版，处理 `furnaceRecipes` 配方。具备高并行数和显著的能耗减免、时间加速。

**并行处理**：Bronze 可同时处理 24 个熔炉配方，Steel 提升至 48 个，大幅提升烧制效率。

**能耗与时间**：Bronze 享 40% EU 减免、2.5 倍速；Steel 享 60% EU 减免、5 倍速。叠加超热 4 倍速后效率极高。

**超热加速**：仅 Steel tier 启用，供给过热蒸汽时 4 倍速。

---

## 7. 空气压缩机 (Air Compressor, AC)

<img src="images/MTEAirCompressor.png" width="400" alt="空气压缩机">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | AIR_COMPRESSOR (24) |
| 类名 | MTEAirCompressor |
| 结构尺寸 | 5×4×3 |
| Tier | Bronze(1) / Steel(2) |
| lEUt | Bronze=-20 / Steel=-60 |
| 蒸汽消耗 | Bronze=400 L/s / Steel=1,200 L/s |
| 并行数 | Bronze=1 / Steel=4 |
| 空气产出 | 800×parallel L/周期 (20 tick) |
| 产出类型 | 主世界产 Air，下界(dim=-1)产 NetherAir |
| RecipeMap | GTSRRecipeMaps.airCompressorRecipes（不查配方，直接产出） |
| 超热加速 | 支持，4 倍速 |

### 工作机制

空气压缩机消耗蒸汽压缩产生空气流体。根据所在维度自动产出不同气体：主世界产 Air，下界产 NetherAir。

**产出公式**：每个周期（20 ticks）产出 800×parallel L。Bronze parallel=1（800 L/周期），Steel parallel=4（3,200 L/周期）。

**lEUt 负值**：表示该机器在逻辑上发电（lEUt=-20/-60），但实际消耗蒸汽而非产出 EU。

**RecipeMap**：仅用于 NEI 显示，机器不查询配方，直接按公式产出。

---

## 8. 空气离心机 (Atmospheric Centrifuge, ATC)

<img src="images/MTEAtmosphericCentrifuge.png" width="400" alt="空气离心机">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | ATMOSPHERIC_CENTRIFUGE (25) |
| 类名 | MTEAtmosphericCentrifuge |
| 结构尺寸 | 7×4×7 |
| Tier | Bronze(1) / Steel(2) |
| 并行数 | Bronze=4 / Steel=16 |
| 蒸汽消耗 | 500 L/s（普通配方）/ 5,000 L/s（稀有气体配方） |
| RecipeMap | GTSRRecipeMaps.atmosphericCentrifugeRecipes（maxIO 9 流体出） |
| 芯片 | RareGasSeparationChip（仅 Steel tier 生效） |
| 超热加速 | 支持，4 倍速（isHighPressure = mSetTier >= 2） |

### 工作机制

空气离心机将空气分离为多种气体组分，是获取稀有气体的关键机器。最多可同时输出 9 种流体。

**芯片机制**（RareGasSeparationChip，仅 Steel 生效）：

- **无芯片**：只运行普通配方（≤3 流体输出），蒸汽消耗 500 L/s。
- **有芯片**：只运行稀有气体配方（>3 流体输出），蒸汽消耗 5,000 L/s。
- Bronze tier 装芯片无效，始终运行普通配方。

**超热加速**：仅 Steel tier 启用，供给过热蒸汽时 4 倍速。

**巨型空气输入仓**：可使用巨型空气输入仓输入大量的空气与下界空气（1亿L容量，仅接受空气/下界空气）。

> ℹ️ **注意：** Bronze tier 装入芯片无效，始终运行普通配方。需 Steel tier 才能启用稀有气体分离。

---

## 9. 蒸汽奇点压缩机 (Steam Singularity Compressor, SSC)

<img src="images/MTESteamSingularityCompressor.png" width="400" alt="蒸汽奇点压缩机">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | STEAM_SINGULARITY_COMPRESSOR (5) |
| 类名 | MTESteamSingularityCompressor |
| 结构尺寸 | 11×11×11 |
| Tier | 仅 Steel |
| lEUt | -4,000 |
| 蒸汽消耗 | 80,000 L/s |
| 工作周期 | 20 ticks |
| 热量增量/配方 | +0.02% (0.0002) |
| 奇点产出阈值 | 100% (1.0) |
| 停机衰减率 | 0.1%/tick (0.001)，停机即衰减（无 1200 tick 阈值） |
| 产出 | 蒸汽纠缠奇点（SteamEntangledSingularity） |
| RecipeMap | GTSRRecipeMaps.steamSingularityCompressorRecipes（NEI 显示，不查配方） |
| isHighPressure | true |
| 超热加速 | 支持，4 倍速（产出时间 ÷ 4 ≈ 21 分钟） |
| 仓室 | 1 个蒸汽输入仓 + 1 个输出总线；冷却仓可选 |

### 工作机制

蒸汽奇点压缩机通过持续运行累积热量，热量达到 100% 时产出 **蒸汽纠缠奇点**（SteamEntangledSingularity）。蒸汽消耗极高（80,000 L/s），是 GTSR 终极机器之一。

**热量累积**：每次配方完成增加 0.02% 热量。达到 100%（1.0）后产出奇点并重置热量。

**停机衰减**：一旦停止运行（蒸汽不足），热量立即以 0.1%/tick 衰减，无 1200 tick 宽限期。需持续供汽不可中断。

**产出周期**：约需 5000 次配方（约 83 分钟不间断运行）。供给过热蒸汽时 4 倍速，产出时间缩短至约 21 分钟。

**冷却仓**：可选配置，用于降低热量或改变行为（具体见源码）。

> ⚠️ **警告：** 停机后热量立即衰减，无宽限期。必须保证持续供汽，否则前期累积的热量会快速流失。

---

[返回机器总览](Machines-Overview_CN)

