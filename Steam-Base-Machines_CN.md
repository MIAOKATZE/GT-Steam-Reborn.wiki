# 蒸汽基座机器（8 台在役 + 1 台废弃）

本页详细介绍蒸汽基座机器体系的 **8 台在役多方块机器**（蒸汽加工 7 台 + 奇点钻井枢纽 SDH），以及 **1 台已废弃机器**（蒸汽奇点压缩机 SSC，功能已拆分，见第 9 节）。多数机器基于 **MTESteamMultiBlockBase** 基类；地壳物质聚合器（CMA）已脱离该基类，改继承 **MTESingularityMachineBase**。该体系机器以蒸汽为主要能源，支持过热蒸汽 4 倍速加速机制（`isHighPressure` 为 true 且供给过热蒸汽时生效）。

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
9. [蒸汽奇点压缩机（已废弃）](#9-蒸汽奇点压缩机-steam-singularity-compressor)

---

## 1. 奇点钻井枢纽 (Singularity Drilling Hub, SDH)

<img src="images/MTESingularityDrillingHub.png" width="300" alt="奇点钻井枢纽 / Singularity Drilling Hub">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | SINGULARITY_DRILLING_HUB (14752) |
| 类名 | MTESingularityDrillingHub |
| 结构尺寸 | 12×12×12 |
| 基类 | MTESteamMultiBlockBase |
| Tier | 仅 Steel |
| 蒸汽类型 | 仅过热蒸汽（`ic2superheatedsteam`） |
| 超热加速 | 无（显式禁用，必须过热但不获得 4 倍速） |
| 基础蒸汽消耗 | 8,000 L/s |
| 节点蒸汽消耗 | 钻井节点 tier0=2000 / tier1=6000 / tier2=12000 / tier3=20000 L/s；采矿节点 tier0=5000 / tier1=10000 / tier2=20000 / tier3=80000 / tier4=240000 L/s |
| 蒸汽消耗公式 | 8,000 + Σ(每个活跃工作节点的等级消耗) L/s |
| RecipeMap | 无（checkProcessing 返回 NO_RECIPE） |
| 并行数 | N/A |
| 控制器槽 | 无必需物品（旧 HubSingularityChip 芯片判定为死代码；绑定改由节点物品右击 / 枢纽终端完成） |
| 工作周期 | 20 ticks |
| isHighPressure | true |

### 工作机制

奇点钻井枢纽是驱动远程采矿/钻井节点的核心枢纽，通过远程节点（MTERemoteWorkerNode）进行跨维度采矿与钻井作业。

**蒸汽消耗**：在 `onPostTick` 中处理。基础消耗 8,000 L/s，加上每个活跃工作节点按其等级对应的消耗。必须供给过热蒸汽，但**不享受 4 倍速加速**（显式禁用）。

**产出路由**：采矿节点的产出 → 枢纽的 OutputBus；钻井节点的产出 → 枢纽的 OutputHatch。

**节点绑定**：手持远程节点物品（SingularityMinerNode 采矿节点 / SingularityDrillingNode 钻井节点）右击枢纽完成绑定，每个节点消耗 1 个蒸汽纠缠奇点；对同一枢纽再次右击可解除绑定。手持**机器终端**（HubTerminal）右击枢纽打开节点状态管理界面，可远程开始/停止节点、升级节点、重命名、回收节点，以及传送至节点（每次传送消耗 1 个蒸汽纠缠奇点）。旧版「控制器槽放入 HubSingularityChip 才能启用节点绑定」的芯片判定已为死代码，不再需要。

> ⚠️ **警告：** 虽然必须供给过热蒸汽，但本机器不享受 4 倍速加速效果。这是源码显式禁用的设计取舍。

---

## 2. 蒸汽流体钻井 (Steam Fluid Drill, SFD)

<img src="images/MTESteamFluidDrill-T1.png" width="220" alt="蒸汽流体钻井 T1 / Steam Fluid Drill T1"><img src="images/MTESteamFluidDrill-T2.png" width="220" alt="蒸汽流体钻井 T2 / Steam Fluid Drill T2"><br>

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | STEAM_FLUID_DRILL (14800) |
| 类名 | MTESteamFluidDrill |
| 结构尺寸 | 5×6×5 |
| Tier | Bronze(1) / Steel(2) |
| 蒸汽消耗 | 水/蒸馏水模式 1,000 L/s；盐水/岩浆模式 4,000 L/s |
| 超热加速 | 支持，4 倍速（isHighPressure = mSetTier >= 2） |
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

<img src="images/MTECrustSteamBorer.png" width="280" alt="地壳蒸汽掘进机 / Crust Steam Borer">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | CRUST_STEAM_BORER (14801) |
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

**有效维度**：仅主世界和下界可用（`isValidDimension` 判定 dim 0 / -1）。

**产出表口径**：产出表 = 当前维度对应的 VoidMinerUtility DropMap（主表 + extra 表合并缓存），每次采矿按权重随机抽取 1 个矿石方块。

**蒸汽消耗**：固定 2,000 L/s，基于 lEUt=100 换算。

---

## 4. 地壳物质聚合器 (Crust Matter Aggregator, CMA)

<img src="images/MTECrustMatterAggregator.png" width="340" alt="地壳物质聚合器 / Crust Matter Aggregator">

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | CRUST_MATTER_AGGREGATOR (14802) |
| 类名 | MTECrustMatterAggregator |
| 注册名 | gtsr.crust.matter.aggregator |
| 结构尺寸 | 26×26×8（26 行×26 列×8 层） |
| 基类 | MTESingularityMachineBase |
| 等级 | 单级（钢制结构，无等级概念） |
| 蒸汽档位 | 蒸汽/过热/超临界；普通 24,000 L/s（1,200 L/tick），致密变体 240 L/s（1/100） |
| 工作周期 | 20 秒（致密态 5 秒） |
| 产出公式 | 10 × 档位系数（0.5/1/2）× 奇点系数（无 0.5/纠缠 2/临界 5），实数累积（v1.10.50 起无热量，产出恒满） |
| 矿石模式 | 原矿 ×1（不吃时运）/ 粗矿 / 粉碎矿；蒸汽加成 +0% / +100% / +200% |
| 时运 | III~XV 共 7 档（默认 III）；每档 +50% 蒸汽（III +0% → XV +300%）；IX/XI 需蒸汽纠缠奇点模式、XIII/XV 需临界；超限即时钳位（无奇点→VII、奇点→XI、临界→XV） |
| 蒸汽消耗公式 | 基础 24,000 L/s × (1+矿石模式+时运加成) × (1+0.2×额外维度槽) × (1+筛选消耗增加/100)；定向模式 ×(3.0+0.2×额外维度槽) × 定向倍率 |
| 筛选消耗增加 | 被过滤矿石跨维权重和 + 5×k×(k-1)/2（k = 被过滤矿数） |
| 定向倍率 | 1 + 2500% ÷ 最低 3 个定向权重之和（无定向目标时停机） |
| 维度加成（定向） | 固定 +200% + 20%/额外维度槽（v1.10.55 起 25 槽全部生效，不限制维度） |
| UU 物质 | 仅定向模式消耗：1 L/s × (1+矿石模式+时运) × 定向倍率（UU 不吃维度项；`ic2uumatter` 优先 / `uumatter` 回退；存量 ≤ 0 停机） |
| 奇点模式 | 输入总线奇点自动消耗（临界优先），单颗 200 秒、无缝续杯；仅开机消耗，关机倒计时继续 |
| 维度选择 | 25 格（槽 1 = 控制器槽 + 24 格插件槽），仅接受 GTNEIOrePlugin 维度显示物品；无槽回退当前维度；矿池 = 各维 DropMap 并集 |
| 配置持久化 | 矿石模式/时运/维度槽/过滤表/定向表 NBT 持久化（过滤与定向两表独立）；终端「清除配置」按钮清当前模式表 |
| 仓室 | 输入仓/耐压蒸汽仓/输入总线（奇点燃料，可选）；输出总线（必填）；ME 输入仓兼容 |
| 控制器面板 | OVERLAY_FRONT_ORE_DRILL |
| 终端 | 手持机器终端（HubTerminal）右击打开配置界面（矿石浏览器/过滤/定向/时运） |

<img src="images/MTECrustMatterAggregatorUI.png" width="320" alt="地壳物质聚合器终端配置界面">

### 工作机制

地壳物质聚合器（v1.10.33 由「奇点地壳蒸汽掘进机」改名重构；旧机器保留为 `MTEVoidCrustSteamBorerOLD`，注册于 `SINGULARITY_CRUST_STEAM_BORER.OLD_ID`）是地壳蒸汽掘进机的终极升级。它脱离 `MTESteamMultiBlockBase` 蒸汽基类，改继承 **MTESingularityMachineBase**，为 8 层×26 行×26 列的巨型虚空采矿机器：A 固体钢外壳（`casings2:0`，可替换为仓口）/ B 钢齿轮箱（`casings2:3`）/ C 钢管（`casings2:13`）/ D 钢框架（`frames:305`）/ E 防爆玻璃 / F 圆石位×1（失控奇点节点，CheckOnly 构建不放置）/ G 泥土位×54（工作粒子）/ H 草方块位×36（粒子位，结构按空气处理）。

**蒸汽档位与周期**：蒸汽/过热/超临界三档各以 24,000 L/s 消耗；供给致密变体时消耗降至 240 L/s（1/100）、周期由 20 秒缩短至 5 秒。**v1.10.50 起热量机制已删除**——产出恒满，无热量累积/衰减。

**产出公式**：产出 = 10 × 档位系数（蒸汽 0.5/过热 1/超临界 2）× 奇点系数（无 0.5/蒸汽纠缠 2/临界 5），按实数累积（NBT 持久化），整数部分按矿池权重抽取矿石方块。

**矿石模式与时运**（终端配置）：原矿模式原样输出矿石方块 ×1（不吃时运）；粗矿模式按 GT 矿挖掘掉落（基础普通 1 / 富矿 2 个 + 原版时运公式额外份数 `max(0, nextInt(档位+2)-1)`，非 GT 矿 `block.getDrops(fortune)` 直通）；粉碎矿模式 = 粗矿数量 × 研磨配方主产物数 × 1.5（运行时查 macerator 配方，普通矿 ×2→×3、红石 ×10→×15 等自动正确；无配方回退 ×2；已是加工形态不转换）。蒸汽加成：原矿 +0% / 粗矿 +100% / 粉碎矿 +200%。时运共 7 档（III~XV，默认 III），每档 +50% 蒸汽（III +0% → XV +300%）；IX/XI 需蒸汽纠缠奇点模式、XIII/XV 需临界模式，超限档位由服务端每 tick 即时钳位（v1.10.57 起，onPostTick 降档）。

**筛选模式**（「已解放权重」语义）：被过滤矿石从抽取分布中**剔除并重归一化**（非「出现后销毁」）；消耗增加% = 被过滤矿石跨维权重和 + 5×k×(k-1)/2（k = 被过滤矿数）。蒸汽倍率 = (1+矿石模式+时运加成) × (1+0.2×额外维度槽) × (1+消耗增加/100)。

**定向模式**（螺丝刀右击或终端按钮切换）：v1.10.55 起**不限制维度**、全部 25 个维度槽参与矿池；只产出被定向矿石（无定向目标权重和 ≤ 0 时停机 `no_direction`）；维度加成 = 固定 +200% + 20%/额外维度槽；蒸汽倍率 = (1+矿石模式+时运) × (3.0+0.2×额外维度槽) × 定向倍率（定向倍率 = 1 + 2500% ÷ 最低 3 个定向权重之和）；同时每 tick 消耗 UU 物质（速率 = 1 L/s × UU 倍率，(1+矿石模式+时运) × 定向倍率，**UU 不吃维度项**；`ic2uumatter` 优先、`uumatter` 回退；存量 ≤ 0 停机 `no_uumatter`）。定向模式下失控奇点节点颜色变为**紫色**（常规为黑色）。进入/退出定向模式会强制停机并清空奇点模式。

**奇点模式**（巨型蒸汽轮机式）：输入总线（含 ME 输入总线/样板仓）中的奇点燃料自动消耗，临界蒸汽纠缠奇点优先；单颗续航 200 秒、无缝续杯，**仅开机消耗**（关机倒计时照走但不消耗，v1.10.51）；期间失控奇点必定渲染（参数随模式变化：基础 (6,0,1) / 纠缠 (8,0,2) / 临界 (12,0,4)，onlypull，光效半径 10/15/20）。

**维度与矿池**：25 格维度槽（槽 1 = 控制器槽 + 24 格插件槽）仅接受 GT NEI Ore Plugin 维度显示物品（栈上限 1）；无槽时回退当前维度；矿池 = 各维 DropMap 的并集（含 extra 合并），槽位变化触发重建（终端「刷新」按钮可手动即时重建）。

**配置持久化与 ME 兼容**：矿石模式/时运/维度槽/过滤表/定向表均 NBT 持久化（过滤与定向两表独立，v1.10.55；旧档双格式兼容读取）；终端「清除配置」按钮仅清当前模式表。输入仓支持 ME 输入仓（v1.10.55 起探测统一走 `getTankInfo`，修复 beta-1 ME 仓吞蒸汽根因）。

**仓室规则**：输入仓/耐压蒸汽仓/物品输入总线可选，输出总线必填。

**粒子**：G 位（泥土位）工作即 1 粒子/tick，H 位（草方块位）工作即 2 粒子/tick（恒满浓度，热量机制删除后无变化）。

---

## 5. 地脉蒸汽热解机 (Vein Steam Pyrolyzer, VSP)

<img src="images/MTEVeinSteamPyrolyzer-T1.png" width="220" alt="地脉蒸汽热解机 T1 / Vein Steam Pyrolyzer T1"><img src="images/MTEVeinSteamPyrolyzer-T2.png" width="220" alt="地脉蒸汽热解机 T2 / Vein Steam Pyrolyzer T2"><br>

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | VEIN_STEAM_PYROLYZER (14803) |
| 类名 | MTEVeinSteamPyrolyzer |
| 结构尺寸 | 7×7×7 |
| Tier | Bronze(1) / Steel(2) |
| 蒸汽消耗 | lEUt Bronze=50 / Steel=200（1,000 / 4,000 L/s） |
| 工作时间 | Bronze 7,200 ticks (360 秒) / Steel 3,600 ticks (180 秒) |
| 流体增量/次 | Bronze 10,000 mB / Steel 25,000 mB |
| 芯片范围加成 | 无 0（基础 1×1=1 chunk）/ T1: +1 (2×2=4 chunk) / T2: +3 (4×4=16 chunk) / T3: +7 (8×8=64 chunk) |
| RecipeMap | 无（操作 UndergroundOil 系统） |
| 超热加速 | 支持，4 倍速（isHighPressure = mSetTier >= 2） |

### 工作机制

地脉蒸汽热解机以蒸汽为能源逆向注入地下，**增加地下流体储量**，解决长期存档流体枯竭问题。直接操作 GTNH 的 UndergroundOil 系统。

**工作机制**：消耗蒸汽向地下油脉注入能量，每次操作增加地下流体储量（锁定控制器所在区块检测到的流体类型）。Bronze 每次增加 10,000 mB，Steel 每次增加 25,000 mB。

**芯片加成**：在控制器槽放入芯片可扩大作用范围（chunk 数）。T1 覆盖 2×2=4 个区块，T2 覆盖 4×4=16 个区块，T3 覆盖 8×8=64 个区块。

**超热加速**：仅 Steel tier（mSetTier >= 2）启用 isHighPressure，供给过热蒸汽时 4 倍速。

> **提示：** 这是解决 GTNH 长期存档地下流体枯竭问题的关键机器，建议尽早部署。

---

## 6. 大型蒸汽熔炉 (Large Steam Furnace, LSF)

<img src="images/MTELargeSteamFurnace-T1.png" width="220" alt="大型蒸汽熔炉 T1 / Large Steam Furnace T1"><img src="images/MTELargeSteamFurnace-T2.png" width="220" alt="大型蒸汽熔炉 T2 / Large Steam Furnace T2"><br>

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | LARGE_STEAM_FURNACE (14804) |
| 类名 | MTELargeSteamFurnace |
| 结构尺寸 | 5×5×5 |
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

<img src="images/MTEAirCompressor-T1.png" width="220" alt="空气压缩机 T1 / Air Compressor T1"><img src="images/MTEAirCompressor-T2.png" width="220" alt="空气压缩机 T2 / Air Compressor T2"><br>

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | AIR_COMPRESSOR (14805) |
| 类名 | MTEAirCompressor |
| 结构尺寸 | 5×4×3 |
| Tier | Bronze(1) / Steel(2) |
| lEUt | Bronze=-20 / Steel=-60 |
| 蒸汽消耗 | Bronze=400 L/s / Steel=1,200 L/s |
| 并行数 | Bronze=1 / Steel=4 |
| 空气产出 | 800×parallel L/周期 (20 tick) |
| 产出类型 | 主世界产 Air，下界(dim=-1)产 NetherAir |
| RecipeMap | GTSRRecipeMaps.airCompressorRecipes（不查配方，直接产出） |
| 超热加速 | 支持，4 倍速（isHighPressure = mSetTier >= 2） |

### 工作机制

空气压缩机消耗蒸汽压缩产生空气流体。根据所在维度自动产出不同气体：主世界产 Air，下界产 NetherAir。

**产出公式**：每个周期（20 ticks）产出 800×parallel L。Bronze parallel=1（800 L/周期），Steel parallel=4（3,200 L/周期）。

**lEUt 负值**：表示该机器在逻辑上发电（lEUt=-20/-60），但实际消耗蒸汽而非产出 EU。

**RecipeMap**：仅用于 NEI 显示，机器不查询配方，直接按公式产出。

---

## 8. 空气离心机 (Atmospheric Centrifuge, ATC)

<img src="images/MTEAtmosphericCentrifuge-T1.png" width="220" alt="空气离心机 T1 / Atmospheric Centrifuge T1"><img src="images/MTEAtmosphericCentrifuge-T2.png" width="220" alt="空气离心机 T2 / Atmospheric Centrifuge T2"><br>

| 参数 | 数值 |
|---|---|
| MetaTileEntityID | ATMOSPHERIC_CENTRIFUGE (14806) |
| 类名 | MTEAtmosphericCentrifuge |
| 结构尺寸 | 7×4×7 |
| Tier | Bronze(1) / Steel(2) |
| 并行数 | Bronze=4 / Steel=16 |
| 蒸汽消耗 | 2,000 L/s（普通配方，4 并行 × 500）/ 80,000 L/s（稀有气体配方，16 并行 × 5,000） |
| RecipeMap | GTSRRecipeMaps.atmosphericCentrifugeRecipes（maxIO 9 流体出） |
| 芯片 | RareGasSeparationChip（仅 Steel tier 生效） |
| 超热加速 | 支持，4 倍速（isHighPressure = mSetTier >= 2） |

### 工作机制

空气离心机将空气分离为多种气体组分，是获取稀有气体的关键机器。最多可同时输出 9 种流体。

**芯片机制**（RareGasSeparationChip，仅 Steel 生效）：

- **无芯片**：只运行普通配方（≤3 流体输出），每并行 500 L/s（4 并行共 2,000 L/s）。
- **有芯片**：只运行稀有气体配方（>3 流体输出），每并行 5,000 L/s（16 并行共 80,000 L/s）。
- Bronze tier 装芯片无效，始终运行普通配方。

**超热加速**：仅 Steel tier 启用，供给过热蒸汽时 4 倍速。

**巨型空气输入仓**：可使用巨型空气输入仓输入大量的空气与下界空气（1亿L容量，仅接受空气/下界空气）。

> ℹ️ **注意：** Bronze tier 装入芯片无效，始终运行普通配方。需 Steel tier 才能启用稀有气体分离。

---

## 9. 蒸汽奇点压缩机 (Steam Singularity Compressor, SSC)

> 🚫 **已废弃机器（v1.10.28 起）。** 蒸汽奇点压缩机已被更名并拆分为三台新机器，请使用新机器，勿再新建本机。

| 参数 | 数值 |
|---|---|
| 状态 | 已废弃（v1.10.28 起标记，将于下一大版本移除） |
| 注册 ID | `STEAM_SINGULARITY_ENTANGLER.OLD_ID`（旧 meta 5，绝对 14625 + `Config.metaIdOffset`） |
| 类名 | MTESteamSingularityCompressorOLD |
| 结构尺寸 | 11×11×11（等级 1 结构：固体钢外壳×175、钢管×16、钢齿轮箱×73、防爆玻璃×252、钢框架×144） |
| 等级 | 永久等级 1（仅聚合；原等级 2 已随拆分移除） |
| 产出 | 热量达 100% 时产出 1 个蒸汽纠缠奇点 |
| 转换 | 工作台无序合成：旧控制器 → 新蒸汽奇点纠缠装置（SSE）控制器（v1.10.30 转换配方） |

**废弃原因与功能去向**：v1.10.24~v1.10.28 机器体系重组——聚合奇点功能更名迁移至 **蒸汽奇点纠缠装置（SSE）**，临界奇点聚合迁移至 **临界纠缠奇点稳定装置（CESS/CSC）**，蒸汽压缩/解压功能迁移至 **致密态蒸汽操控装置（DSM）**。三台新机器的结构、仓室与机制详见 [强化加工机器（Enhanced Machines）](Enhanced-Machines_CN) 页。

**旧存档处理**：旧 SSC 控制器仍注册于 `STEAM_SINGULARITY_ENTANGLER.OLD_ID`，类名 `MTESteamSingularityCompressorOLD`，可继续放置运行（永久等级 1 聚合机）；机器 tooltip 已标注「该机器将于下一个大版本移除，请替换为新结构」。旧档方块可通过工作台转换配方直接升级为新 SSE 控制器。

**历史机制（保留供存档参考）**：消耗 80,000 L/s 蒸汽热量 +0.02%/秒，或 320,000 L/s 过热蒸汽 +0.08%/秒（过热优先）；热量 100% 时清零并产出 1 个蒸汽纠缠奇点；机器关机（含软锤关闭）或无蒸汽时热量每秒 -1%。原「等级 2 + 三模式（奇点纠缠/蒸汽压缩/蒸汽解压）」机制已随拆分移除，不再赘述。

---

[返回机器总览](Machines-Overview_CN)

---

*最后核对版本: v1.10.57 | 核对日期: 2026-08-11*

> 注：MetaTileEntityID 一列为当前绝对 ID（`BASE 14700 + 相对 ID + Config.metaIdOffset`，默认 0）；本页旧稿所列 ID（如 SDH 27）为 v1.10.3x 元数据迁移前的旧占位值。
