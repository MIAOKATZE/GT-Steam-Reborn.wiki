# 蒸汽基座机器（9 台）

本页详细介绍 **MTESteamMultiBlockBase** 基类的 9 台多方块机器。该体系机器以蒸汽为主要能源，支持过热蒸汽 4 倍速加速机制（`isHighPressure` 为 true 且供给过热蒸汽时生效）。

返回 [机器总览](Machines-Overview_CN)。

## 目录

1. [奇点钻井枢纽](#1-奇点钻井枢纽-singularity-drilling-hub)
2. [蒸汽流体钻井](#2-蒸汽流体钻井-steam-fluid-drill)
3. [地壳蒸汽掘进机](#3-地壳蒸汽掘进机-crust-steam-borer)
4. [地壳物质聚合器](#4-地壳物质聚合器-crust-matter-aggregator)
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

## 4. 地壳物质聚合器 (Crust Matter Aggregator, CMA)

<img src="images/MTEVoidCrustSteamBorer.png" width="400" alt="地壳物质聚合器">
（图片待更新）

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | CRUST_MATTER_AGGREGATOR (14802) |
| 类名 | MTECrustMatterAggregator |
| 注册名 | gtsr.crust.matter.aggregator |
| 结构尺寸 | 26×26×8（26 行×26 列×8 层） |
| 基类 | MTESingularityMachineBase |
| Tier | 仅 Steel |
| 蒸汽档位 | 普通/过热/超临界各 24,000 L/s；致密变体 240 L/s（1/100） |
| 工作周期 | 20 秒（致密态 5 秒） |
| 热量上涨 | 致密态 ×2 |
| 热量速率 | 0.05%/0.1%/0.5% 每秒（对应三档，上限 100%） |
| 热量衰减 | 停机时 5%/20tick |
| 产出公式 | 10 × 热量 × 蒸汽系数（0.5/1/2）× 奇点系数（无 0.5/纠缠 2/临界 5），实数累积 |
| 奇点模式 | 输入总线奇点自动消耗/无缝续杯，单颗 200 秒，关机继续倒数 |
| 维度选择 | 默认当前维度；控制器槽可选 GTNEIOrePlugin 维度显示物品 |
| RecipeMap | 无（热量累积虚空产出） |
| 仓室 | 输入仓/耐压蒸汽仓/输入总线（可选）；输出总线（必填） |
| 控制器面板 | OVERLAY_FRONT_ORE_DRILL |

### 工作机制

地壳物质聚合器（v1.10.33 由「奇点地壳蒸汽掘进机」改名重构，旧机器保留为 `MTEVoidCrustSteamBorerOLD`）是地壳蒸汽掘进机的终极升级。它脱离 `MTESteamMultiBlockBase` 蒸汽基类，改继承 **MTESingularityMachineBase**。结构为 8 层×26×26 的巨型虚空采矿机器（26 行×26 列×8 层）：A 固体钢外壳（`casings2:0`，可替换为仓口）/ B 钢齿轮箱（`casings2:3`）/ C 钢管（`casings2:13`）/ D 钢框架（`frames:305`）/ E 防爆玻璃（`glass1:10`）/ F 圆石位×1（失控奇点节点）/ G 泥土位×54（工作粒子）/ H 草方块位×36（热量粒子）。

**蒸汽档位与热量**：普通/过热/超临界三档蒸汽各以 24,000 L/s 消耗；供给致密变体时消耗降至 240 L/s（1/100）、热量上涨 ×2、周期由 20 秒缩短至 5 秒。热量按档位每秒上涨 0.05%/0.1%/0.5%（上限 100%）；停机时每 20 tick 衰减 5%。

**产出公式**：产出 = 10 × 热量 × 蒸汽系数（普通 0.5/过热 1/超临界 2）× 奇点系数（无奇点 0.5/蒸汽纠缠 2/临界 5），按实数累积（NBT 持久化）。

**奇点模式**（巨型蒸汽轮机式）：输入总线中的奇点燃料自动消耗，单颗续航 200 秒、无缝续杯；关机期间倒计时继续；期间失控奇点必定渲染。

**维度逻辑**：无 GT NEI Ore Plugin 维度显示物品时默认当前维度。

**仓室规则**：输入仓/耐压蒸汽仓/输入总线可选，输出总线必填。

**粒子**：G 位（泥土位）渲染工作粒子，H 位（草方块位）渲染热量粒子。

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
| 等级 | 1/2（等级2：强化镀铑钯方块） |
| 电力 | 无（脱离 lEUt） |
| 周期 | 每次配方检查执行一个完整周期（成功时 20 tick 进度，完成后立即重查，连续循环） |
| 等级1 方块 | 固体钢外壳×175、钢管×16、钢齿轮箱×73、防爆玻璃×252、钢框架×144 |
| 等级2 方块 | 强化镀铑钯机械方块×264、LuV+级玻璃×252、镀铑钯框架×144 |
| 等级1 热量公式 | y=0.005x/(x+200000)，上限 0.5%/s |
| 等级2 热量公式 | y=0.002x/(x+1000)，上限 0.2%/s |
| 蒸汽系数 | 蒸汽/致密蒸汽 0.5、过热/致密过热 1、超临界/致密超临界 2 |
| 热量衰减 | 机器关机（含软锤关闭）或无蒸汽时 1%/s |
| 奇点产出阈值 | 100% (1.0) |
| 产出 | 蒸汽纠缠奇点（等级1）/ 临界蒸汽纠缠奇点（等级2） |
| 三模式 | 等级2 螺丝刀切换（运行中亦可切换），切入压缩/解压自动清空热量；1 颗奇点续航 600s |
| 仓室 | 输入仓/蒸汽仓/耐压蒸汽仓/巨型超压蒸汽输入仓（兼容 ME）；输出总线/输出总线（蒸汽）（兼容 ME）；输出仓（兼容 ME） |

### 工作机制

蒸汽奇点压缩机吞噬输入仓中**最高等级**的蒸汽（等级1：蒸汽/过热/超临界；等级2：另含全部致密变体），脱离电力消耗，按对数方程提升热量；热量达到 100%（1.0）时清零并产出 1 个奇点（等级1 产出蒸汽纠缠奇点，等级2 产出临界蒸汽纠缠奇点）。

**热量累积**：每个周期吞噬最高等级蒸汽的全部存量，热量增量 = 蒸汽系数 × y(x)，其中等级1 y=0.005x/(x+200000)（上限 0.5%/s）、等级2 y=0.002x/(x+1000)（上限 0.2%/s）。多种蒸汽共存时只识别最高等级。

**热量衰减**：机器关机（结构失效或软锤/红石关闭）或没有蒸汽时，热量每秒降低 1%，需持续供汽。

**三模式系统（等级2）**：用螺丝刀循环切换三种模式——奇点纠缠（吞噬蒸汽提升热量、热量达 100% 产出奇点）/ 蒸汽压缩（蒸汽/过热/超临界按 1000:1 压缩为对应致密流体，输出仓）/ 蒸汽解压（致密蒸汽/致密过热/致密超临界按 1:1000 解压为对应普通蒸汽）。切换仅需等级2，运行中亦可切换；切入压缩/解压时热量自动清零，切换任意模式都会清零奇点维持时间，GUI 热量栏在压缩/解压模式改为显示奇点维持时间。每输入 1 颗蒸汽纠缠奇点（输入总线/ME 总线/样板仓）运行 600 秒，**维持时间即使关机也会持续消耗**，归零瞬间自动续杯；无奇点支撑时 GUI 显示"请输入蒸汽纠缠奇点"。压缩与解压采用浮点累计（同蒸汽冷却机制）：同种蒸汽累计、异种顶掉。

**ME 兼容（v1.10.4）**：蒸汽输入仓位支持 ME 输入仓（MTEHatchInputME，需在仓槽配置对应流体），输出仓支持 ME 输出仓（输出进入 ME 网络缓存），奇点燃料支持 ME 输入总线与样板仓。

**仓室兼容**：输入侧接受输入仓/蒸汽仓/耐压蒸汽仓/巨型超压蒸汽输入仓（含 ME 仓室），输出侧接受输出总线/输出总线（蒸汽）/输出仓（含 ME 仓室）。耐压蒸汽仓仅接受蒸汽与过热蒸汽。

> ⚠️ **警告：** 产物奇点（普通/临界）掉落物会自行爆炸，请勿丢弃！

---

[返回机器总览](Machines-Overview_CN)

