# 架构总览

本页为 GTSR 项目的架构概览，供 agent 或开发者快速预览项目结构、包组织、类继承体系与核心接口。既有结构说明保留原核对范围；本轮补充现行功能入口与兼容基线。

> v1.20.98 文档范围：现行开发基线为 GTNH 2.9.0-RC-2 / GT5U 5.09.54.205；本轮核对 Mixin 配置与新增功能入口。下方既有蒸汽类表与结构说明保留历史范围，不代表整个项目的完整类清单。

## 目录

1. [项目架构概述](#1-项目架构概述)
2. [源码包结构](#2-源码包结构)
3. [核心基类体系](#3-核心基类体系)
4. [既有蒸汽机器与新增入口](#4-既有蒸汽机器与新增入口)
5. [RecipeMap 列表（11 个）](#5-recipemap-列表11-个)
6. [Mixin 列表](#6-mixin-列表)
7. [Hub-Node 系统架构](#7-hub-node-系统架构)
8. [开发接口](#8-开发接口)
9. [附录](#9-附录)

---

## 1. 项目架构概述

### 模组基本信息

| 项目 | 值 |
|---|---|
| MODID | `gtsr` |
| 名称 | GTSteamReborn（GT-Steam-Reborn） |
| 主包 | `com.miaokatze.gtsr` |
| 主类 | `com.miaokatze.gtsr.main.GTSteamReborn` |
| MTE ID 基准 | `BASE = 14700 + Config.metaIdOffset`（默认偏移 0） |
| Java 版本 | Java 17 → 8（jabel），源码可用现代语法，编译为 J8 字节码 |
| MC 版本 | Minecraft 1.7.10 / Forge 10.13.4.1614 |
| 构建系统 | Gradle + GTNH Convention Plugin（`com.gtnewhorizons.gtnhconvention`） |
| Mixin | SpongePowered Mixin（18 通用侧 + 4 客户端侧，`required: true`；以现行 JSON 配置为准） |

### 依赖关系

| 依赖 | 用途 | 引用方式 |
|---|---|---|
| **GT5U** (gregtech) | 核心 API：MTE 基类、RecipeMap、GTUITextures、GTModHandler | `required-after:gregtech` |
| **GT++** (gtpp) | MTESteamMultiBlockBase、MTEHatchCustomFluidBase、SteamOverclockDescriber | 编译依赖 |
| **bartworks** | Werkstoff 材料系统（Tumbaga 等） | 编译依赖 |
| **StructureLib** | StructureDefinition、addShape、transpose | 编译依赖 |
| **ModularUI** | 机器 GUI 构建 | 编译依赖 |
| **EFR** | ExtendedRailcraftFurnace 高炉方块引用 | 配方引用 |
| **Railcraft** | 焦炉砖引用 | 配方引用 |
| **BuildCraft** | 储罐引用 | 配方引用 |

---

## 2. 源码包结构

```
com.miaokatze.gtsr/
├── api/
│   ├── recipe/                          # RecipeMap 定义
│   │   ├── GTSRRecipeMaps.java          — 11 个 RecipeMap 定义
│   │   └── FluidGridFrontend.java       — 大气离心机专用 Frontend
│   ├── compat/                          # 上游兼容层
│   │   ├── GTVersionCompat.java         — GT5U beta-1/beta-2/beta-3 三态版本差异兼容（当前开发基线为 RC-2 / GT5U 205）
│   │   ├── SteamCoolingSupport.java     — 冷却产物推送辅助
│   │   ├── ICoolingHatchHolder.java     — 冷却仓列表访问接口（Mixin 用）
│   │   └── GTSRHatchFluidAccess.java    — 仓流体访问辅助
│   ├── util/
│   │   └── CasingTierTextureHelper.java — 外壳等级材质辅助
│   ├── IAutoInputHatch.java             — 自动输入接口（Mixin 用）
│   └── IShiftRightClickDecalcifiable.java — 除垢交互接口（Mixin 用）
│
├── common/
│   ├── api/enums/
│   │   ├── GTSRHatchElement.java        — 仓室元素枚举
│   │   ├── GTSRItemList.java            — 物品统一索引枚举
│   │   └── MetaTileEntityID.java        — MTE ID 枚举（BASE=14700）
│   │
│   ├── api/progress/                    # 进度词条（机器进度显示）
│   │   ├── GTSRProgressEntry.java       — 进度显示词条（取值与格式化口径）
│   │   ├── GTSRProgressBar.java         — 进度条容器（词条注册/查询/客户端同步）
│   │   └── IGTSRProgressProvider.java   — 进度提供者接口
│   │
│   ├── items/                           # 物品实现（10 个）
│   │   ├── AmmoniaCatalyst.java         — 制氨催化剂×7 变体
│   │   ├── CriticalSteamEntangledSingularity.java — 临界纠缠奇点
│   │   ├── GeothermalOverheatChip.java  — 地热锅炉过热芯片
│   │   ├── HubSingularityChip.java      — 枢纽奇点升级芯片
│   │   ├── HubTerminal.java             — 枢纽终端
│   │   ├── RareGasSeparationChip.java   — 稀有气体分离芯片
│   │   ├── ReinforcedHubSingularityChip.java — 强化枢纽芯片
│   │   ├── SteamEntangledSingularity.java — 蒸汽纠缠奇点
│   │   ├── SteamTurbineCycleOverlimitChip.java — 涡轮循环超限芯片
│   │   └── VeinPyrolyzerChip.java       — 矿脉裂解器芯片 T1/T2/T3
│   │
│   ├── machine/                         # 机器、仓室、节点与集群实现（此树为蒸汽核心子集）
│   │   ├── [7 台 MTESteamMultiBlockBase 体系机器]
│   │   ├── [11 台 MTEEnhancedMultiBlockBase 体系机器]
│   │   ├── [4 台 MTESingularityMachineBase 体系机器] — CMA/CSC/DSM/SSE
│   │   ├── MTEThermoChemicalDenseSteamGenerator.java — 热化学致密蒸汽发生系统 (TCDS)
│   │   ├── MTESingularityMinerNode.java — 奇点采矿节点
│   │   ├── MTESingularityDrillingNode.java — 奇点钻井节点
│   │   ├── tcds/                        # TCDS 机器族配套
│   │   │   └── TcdsParticleFx / TcdsParticleFxClient — TCDS 粒子特效
│   │   ├── cluster/                     # 矿物处理集群（主控 + 单元/增幅 + 支撑类）
│   │   │   ├── MTESteamMineralLogisticsCluster.java — 集群主控（Steam Mineral Logistics Cluster）
│   │   │   ├── MTEClusterUnitBase.java  — 集群单元抽象基类（extends MTEGTSRMultiBlockBase）
│   │   │   ├── [13 个注册单元/增幅 MTE]  — 破碎/洗矿/离心/热离心/筛分/磁选/熔炼单元 + 并行/速度/初级/次级/省汽增幅 + 物流单元
│   │   │   └── [支撑类]                 — 链执行 FSM/拓扑/蒸汽经济/持久化/粒子特效等
│   │   └── turbine/                     # MSTA 配套（结构定义与蒸汽类型表）
│   │
│   ├── machine/base/                    # 机器基类与仓室
│   │   ├── IHubArray.java              — 枢纽接口
│   │   ├── MTEGTSRMultiBlockBase.java  — GTSR 多方块机器基类（extends MTEEnhancedMultiBlockBase）
│   │   ├── MTEHubArrayBase.java        — 枢纽阵列抽象基类（跨维度节点解析，extends MTEGTSRMultiBlockBase）
│   │   ├── MTESingularityMachineBase.java — 奇点机器抽象基类
│   │   ├── MTEFilteredCacheNode.java    — 缓存节点抽象基类
│   │   ├── MTERemoteWorkerNode.java     — 远程工作节点抽象基类
│   │   ├── MTESteamStorageUnit.java     — 存储单元抽象基类
│   │   ├── [6 个 CacheNode 实现]        — Steam/Reinforced/Overpressure/Water/ReinforcedWater/OverpressureWater
│   │   ├── [14 个仓室]                  — Input/Output/Generic/Cooling/Pressure/Hub/Distilled/MegaAir 系列
│   │   ├── [3 个 StorageUnit 实现]      — Hub/ReinforcedHub/OverpressureHub
│   │   └── VoidMinerUtilityShim.java    — 虚空采矿兼容垫片
│   │
│   ├── blocks/                          # 失控奇点方块与 TE
│   │   ├── BlockRunawaySingularity.java — 失控奇点方块
│   │   ├── TileRunawaySingularity.java  — 失控奇点方块实体
│   │   ├── ItemBlockRunawaySingularity.java — 方块物品
│   │   └── GTSRSingularityFX.java       — 奇点特效（材质自包含）
│   │
│   ├── fx/                              # 粒子特效引擎（GTSRFXEngine）
│   │   └── GTSRArcFX / GTSRBeamFX / GTSRGlowFX / GTSRFXParticle / GTSRFXVec
│   │
│   ├── gui/                             # 机器 GUI 与配置界面工厂
│   │   ├── MTExxxGui.java               — 各机器 GUI（含 MTESingularityMachineGui 基类 GUI）
│   │   └── AggregatorConfigGuiFactory / HubStatusGuiFactory 等
│   │
│   ├── network/
│   │   └── GTSRFXNet.java               — FX 网络包（服务端粒子调度）
│   │
│   ├── tick/
│   │   └── SingularityClientFXHandler.java — 客户端奇点特效调度
│   │
│   ├── world/
│   │   └── WorldGenRunawaySingularity.java — 失控奇点自然生成
│   │
│   ├── loot/
│   │   └── LootInjectionRunawaySingularity.java — 蒸汽纠缠奇点战利品注入
│   │
│   ├── crossmod/                        # 跨模组兼容
│   │   └── waila/GTSRWailaCompat.java   — WAILA 兼容
│   │
│   ├── commands/
│   │   └── GTSRCommand.java             — 调试命令
│   │
│   └── util/
│       ├── UndergroundOilHelper.java    — 地下油液辅助
│       ├── HubTeleportUtil.java         — 枢纽跨维度传送
│       ├── OreCrushedUtil.java          — 粗矿产出辅助
│       ├── CriticalSingularityTexture.java — 临界奇点材质
│       ├── GTSRFluidWindowTexture.java — 流体窗口贴图（自定义 ITexture，方块面绘制流体 still 贴图）
│       ├── SingularityDropExplosion.java — 奇点爆炸
│       └── UnitFormatUtil.java          — 单位格式化
│
├── crossmod/                           # 跨模组任务注入
│   └── bq/
│       ├── BqCompat.java               — BetterQuesting 兼容入口
│       └── BqQuestInjector.java        — BQ 任务注入
│
├── config/
│   └── Config.java                      — metaIdOffset / gtnlEnhancement 配置
│
├── loader/                              # 注册器
│   ├── MachineLoader.java              — 机器注册
│   ├── GTSRRecipeLoader.java           — 配方注册
│   ├── ItemLoader.java                 — 物品注册
│   ├── BlockLoader.java                — 方块注册
│   └── recipes/                        # 配方实现类
│       └── MultiblockMachineRecipes / ProcessingMachineRecipes / ClusterRecipes 等 — 多方块机器/加工机器/集群配方
│
├── main/
│   ├── GTSteamReborn.java              — @Mod 主类
│   ├── CommonProxy.java                — 通用代理
│   └── ClientProxy.java                — 客户端代理
│
├── mixin/                               # 蒸汽核心注入子集；完整列表见 mixins.gtsr.json
│   ├── MTESteamMultiBaseMixin.java
│   ├── MTEHatchCustomFluidBaseMixin.java
│   ├── MTEHatchInputMixin.java
│   ├── MTEHatchInputBusMixin.java
│   ├── MTEHatchSteamBusInputMixin.java
│   ├── MTEHatchSteamBusOutputMixin.java
│   ├── MTERockBreakerRecipeBuilderMixin.java
│   ├── SteamHatchElementOutputBusMixin.java
│   ├── CommonMetaTileEntityMixin.java
│   ├── BaseMetaTileEntityMixin.java
│   ├── StructureCheckerMixin.java      — StructureChecker 红石仓放行
│   ├── GTSRMixinPlugin.java             — Mixin 配置插件（GTNL 加载探测）
│   └── gtnl/
│       └── SteamMultiMachineBaseGTNLMixin.java — GTNL 蒸汽机兼容（@Pseudo）
│
└── register/                            # 注册管理
    ├── CreativeTabManager.java          — 创造模式标签页
    ├── IItemContainer.java              — 物品容器接口
    └── TextureManager.java              — 材质管理器
```

---

## 3. 核心基类体系

GTSR 的多方块机器分为四大体系，分别继承自不同的基类：前三大体系覆盖 22 台主力机器，第四体系为 GTSR 自有基类 `MTEGTSRMultiBlockBase`（TCDS 与矿物处理集群机器族）。

### A. MTESteamMultiBlockBase 体系（7 台）— 双级蒸汽多方块

继承自 GT++ 的 `MTESteamMultiBlockBase<T>`（包：`gtPlusPlus.xmod.gregtech.api.metatileentity.implementations.base`），支持青铜/钢双级蒸汽 overclock。通过 [MTESteamMultiBaseMixin](Mixin-Mechanics_CN) 注入冷却仓支持和过热蒸汽加速（全部 @Inject，0 个 @Overwrite）。

```
MTESteamMultiBlockBase<T> (GT++)
│  [Mixin 注入] MTESteamMultiBaseMixin（14 个 @Inject，含 gtsr$isGTNLMachine() 守卫）
│    - onRunningTick(): 蒸汽消耗 + 冷却产物推送
│    - getAllSteamStacks(): 支持过热蒸汽检测
│    - depleteInput(): 蒸汽/过热蒸汽双通道消耗
│    - addToMachineList(): 冷却仓自动识别 + 蒸汽总线双注册
│
├── MTECrustSteamBorer           地壳蒸汽掘进机 (CSB)
├── MTESteamFluidDrill           蒸汽流体钻井 (SFD)
├── MTEVeinSteamPyrolyzer        地脉蒸汽热解机 (VSP)
├── MTELargeSteamFurnace         大型蒸汽熔炉 (LSF)
├── MTEAirCompressor             空气压缩机 (AC)
├── MTEAtmosphericCentrifuge     大气离心机 (ATC)
└── MTESingularityDrillingHub    奇点钻井枢纽 (SDH) [implements IHubArray]
```

| 项目 | 值 |
|---|---|
| 蒸汽消耗公式 | `aSteamVal = (-lEUt × 10000) / max(1000, mEfficiency)` |
| 过热蒸汽加速 | 消耗 4 倍蒸汽，处理时间 ÷4（即 4 倍速） |
| 冷却产物（过热） | 推入耐压冷却仓（1:1 比率） |
| 冷却产物（普通） | 累积后产出冷却水（160 蒸汽:1 水） |

### B. MTEEnhancedMultiBlockBase 体系（11 台）— 增强多方块

继承自 GTNH 的 `MTEEnhancedMultiBlockBase<T>`，支持钢级/多级 overclock，不使用蒸汽消耗机制（除特殊说明外）。

```
MTEEnhancedMultiBlockBase<T> (GTNH)
│
├── MTESteamHubArray            蒸汽枢纽阵列 (SHA) [implements IHubArray]
├── MTEWaterHubArray            蓄水枢纽阵列 (WHA) [implements IHubArray]
├── MTELargeCokeOven            大型焦炉 (LCO)
├── MTESiemensMartinFurnace     平炉 (SMF)
├── MTELargeGeothermalSteamBoiler 大型地热蒸汽锅炉 (LGB)
├── MTEMegaSteamTurbineArray    巨型蒸汽轮机机组 (MSTA)
├── MTELargeSolarOverpressureArray 大型太阳能超压阵列 (LSOA)
├── MTEKineticProcessingArray   动力加工阵列 (KPA)
├── MTEGearSteamCompressor      自驱式机械蒸汽压缩机 (GSC)
├── MTEAmmoniaPlant             制氨工厂 (AP)
└── MTEReinforcedBrickBlastFurnace 加固砖高炉 (RBBF)
```

### C. MTESingularityMachineBase 体系（4 台）— 奇点机器

继承自 GTSR 自有的 `MTESingularityMachineBase`（`common/machine/base/`，本身继承 `MTEEnhancedMultiBlockBase`），处理蒸汽/致密态/临界蒸汽与奇点交互。3 台（CSC/DSM/SSE）位于奇点 ID 段 200-202，CMA 使用相对 102 槽位。

```
MTESingularityMachineBase<T> (GTSR, extends MTEEnhancedMultiBlockBase)
│
├── MTECrustMatterAggregator       地壳物质聚合器 (CMA)
├── MTECriticalSingularityCompressor 临界纠缠奇点稳定装置 (CSC)
├── MTEDenseStateManipulator       致密态蒸汽操控装置 (DSM)
└── MTESteamSingularityEntangler   蒸汽奇点纠缠装置 (SSE)
```

### D. MTEGTSRMultiBlockBase 体系 — GTSR 自有多方块基类（TCDS + 集群）

继承自 GTSR 自有的 `MTEGTSRMultiBlockBase<T>`（`common/machine/base/`，本身继承 GTNH `MTEEnhancedMultiBlockBase`）。枢纽阵列层（Steam/Water Hub）与 TCDS、矿物处理集群机器族均基于此基类。

```
MTEGTSRMultiBlockBase<T> (GTSR, extends MTEEnhancedMultiBlockBase)
│
├── MTEHubArrayBase (abstract)            枢纽阵列抽象基类（跨维度节点解析）
│   ├── MTESteamHubArray                  蒸汽枢纽阵列 (SHA)
│   └── MTEWaterHubArray                  蓄水枢纽阵列 (WHA)
├── MTEThermoChemicalDenseSteamGenerator  热化学致密蒸汽发生系统 (TCDS)
├── MTESteamMineralLogisticsCluster       蒸汽矿物物流集群主控
└── MTEClusterUnitBase (abstract)         集群单元/增幅抽象基类
```

> TCDS 详情见 [热化学致密蒸汽发生系统](Dense-Steam-Generator_CN)；集群 14 个 MTE（相对 ID 351-364）见 [矿物处理集群](Mineral-Processing-Cluster_CN)。

### 单方块节点与奇点仓体系（8 节点 + 4 奇点仓）

```
MetaTileEntity (GregTech)
├── MTERemoteWorkerNode (abstract) [implements IAddUIWidgets]
│   ├── MTESingularityMinerNode      奇点采矿节点
│   └── MTESingularityDrillingNode   奇点钻井节点
│
├── MTEDigitalTankBase (GregTech)
│   └── MTEFilteredCacheNode (abstract) [implements IHubCacheNode]
│       ├── MTESteamCacheNode          蒸汽缓存节点
│       ├── MTEReinforcedSteamCacheNode 强化蒸汽缓存节点
│       ├── MTEOverpressureSteamCacheNode 超压蒸汽缓存节点
│       ├── MTEWaterCacheNode          通用流体缓存节点
│       ├── MTEReinforcedWaterCacheNode 耐压通用流体缓存节点
│       └── MTEOverpressureWaterCacheNode 超压通用流体缓存节点
│
└── MTESingularityCompartmentBase (interface, extends IHubCacheNode)
    │   # 奇点仓公共契约：非抽象类、无 GUI；组合状态载体 HubCompartmentState
    │   # 承载传输速率档/容量上限档/模式锁定（isOutputModeLocked 恒真）
    ├── MTESingularitySteamCompartment        奇点通用蒸汽仓 extends MTEHatchPressureSteamInput
    ├── MTESingularitySteamOutputCompartment  奇点通用蒸汽输出仓 extends MTEPressureSteamOutputHatch
    ├── MTESingularityFluidInputCompartment   奇点输入仓 extends MTEWaterHubInputHatch
    └── MTESingularityFluidOutputCompartment  奇点输出仓 extends MTEWaterHubOutputHatch
```

---

## 4. 既有蒸汽机器与新增入口

下表保留既有蒸汽机器分类，含中文名、英文名、缩写、基类与等级数。新增功能入口另列如下：

- `MTESpacetimeCalibration`：LuV 时空校准入口，独立预热/供电与结构门控。
- `common/dimension/prosperity/`：地形、遗址、历史、遭遇、当地资源及旅行。
- `common/weapons/` 与 `client/weapons/`：便携武器输入、服务端弹体/附魔及客户端呈现。
- `loader/recipes/SpacetimeMachineRecipes.java`、`PortableWeaponRecipes.java` 与工业配方注册：原生机器配方，不新增对应自有 RecipeMap。

玩家说明见[繁荣维度](Prosperity-Dimension_CN)、[便携武器](Portable-Weapons_CN)、[六流体工业线](Industrial-Fluids_CN)。

| # | 类名 | 中文名 | 英文名 | 缩写 | 基类 | 等级数 |
|---|---|---|---|---|---|---|
| 1 | MTESteamHubArray | 蒸汽枢纽阵列 | Steam Hub Array | SHA | Enhanced | 3 |
| 2 | MTEWaterHubArray | 蓄水枢纽阵列 | Water Hub Array | WHA | Enhanced | 3 |
| 3 | MTESingularityDrillingHub | 奇点钻井枢纽 | Singularity Drilling Hub | SDH | SteamMultiBase | 1 |
| 4 | MTELargeCokeOven | 大型焦炉 | Large Coke Oven | LCO | Enhanced | 2 |
| 5 | MTESiemensMartinFurnace | 平炉 | Siemens-Martin Furnace | SMF | Enhanced | 1 |
| 6 | MTELargeGeothermalSteamBoiler | 大型地热蒸汽锅炉 | Large Geothermal Steam Boiler | LGB | Enhanced | 2 |
| 7 | MTEMegaSteamTurbineArray | 巨型蒸汽轮机机组 | Mega Steam Turbine Array | MSTA | Enhanced | 12 |
| 8 | MTELargeSolarOverpressureArray | 大型太阳能超压阵列 | Large Solar Overpressure Array | LSOA | Enhanced | 3 |
| 9 | MTEKineticProcessingArray | 动力加工阵列 | Kinetic Processing Array | KPA | Enhanced | 12 |
| 10 | MTEGearSteamCompressor | 自驱式机械蒸汽压缩机 | Gear Steam Compressor | GSC | Enhanced | 2 |
| 11 | MTEAmmoniaPlant | 制氨工厂 | Ammonia Plant | AP | Enhanced | 1 |
| 12 | MTEReinforcedBrickBlastFurnace | 加固砖高炉 | Reinforced Brick Blast Furnace | RBBF | Enhanced | 1 |
| 13 | MTESteamFluidDrill | 蒸汽流体钻井 | Steam Fluid Drill | SFD | SteamMultiBase | 2 |
| 14 | MTECrustSteamBorer | 地壳蒸汽掘进机 | Crust Steam Borer | CSB | SteamMultiBase | 2 |
| 15 | MTECrustMatterAggregator | 地壳物质聚合器 | Crust Matter Aggregator | CMA | SingularityMachineBase | 1 |
| 16 | MTEVeinSteamPyrolyzer | 地脉蒸汽热解机 | Vein Steam Pyrolyzer | VSP | SteamMultiBase | 2 |
| 17 | MTELargeSteamFurnace | 大型蒸汽熔炉 | Large Steam Furnace | LSF | SteamMultiBase | 2 |
| 18 | MTEAirCompressor | 空气压缩机 | Air Compressor | AC | SteamMultiBase | 2 |
| 19 | MTEAtmosphericCentrifuge | 大气离心机 | Atmospheric Centrifuge | ATC | SteamMultiBase | 2 |
| 20 | MTECriticalSingularityCompressor | 临界纠缠奇点稳定装置 | Critical Entangled Singularity Stabilizer | CSC | SingularityMachineBase | 2 |
| 21 | MTEDenseStateManipulator | 致密态蒸汽操控装置 | Dense State Steam Manipulator | DSM | SingularityMachineBase | 2 |
| 22 | MTESteamSingularityEntangler | 蒸汽奇点纠缠装置 | Steam Singularity Entangler | SSE | SingularityMachineBase | 1 |
| 23 | MTEThermoChemicalDenseSteamGenerator | 热化学致密蒸汽发生系统 | ThermoChemical Dense Steam Generator | TCDS | GTSRMultiBlockBase | 1 |

> **既有蒸汽分类统计（不含后续时空功能）：** Enhanced 体系 11 台 + SteamMultiBase 体系 7 台 + SingularityMachineBase 体系 4 台 + GTSRMultiBlockBase 体系（TCDS）1 台 = 23 台多方块机器。另有矿物处理集群 14 个 MTE（相对 ID 351-364：集群主控 + 破碎/洗矿/离心/热离心/筛分/磁选/熔炼 7 个工作单元 + 并行/速度/初级/次级/省汽 5 个增幅单元 + 物流单元，基类 `MTEClusterUnitBase`，见 [矿物处理集群](Mineral-Processing-Cluster_CN)），以及 6 个缓存节点 + 2 个远程工作节点 = 8 个单方块节点。

---

## 5. RecipeMap 列表（11 个）

GTSR 定义了 11 个自定义 RecipeMap，均在 `com.miaokatze.gtsr.api.recipe.GTSRRecipeMaps` 中声明。

| # | 字段名 | unlocalizedName | maxIO（物品入/出, 流体入/出） | 关联机器 |
|---|---|---|---|---|
| 1 | largeCokeOvenRecipes | `gtsr.recipe.large_coke_oven` | 1/1, 0/1 | 大型焦炉 |
| 2 | siemensMartinRecipes | `gtsr.recipe.siemens_martin_furnace` | 2/2, 0/0 | 平炉 |
| 3 | ammoniaPlantRecipes | `gtsr.recipe.ammonia_plant` | 0/2, 2/1 | 制氨工厂 |
| 4 | airCompressorRecipes | `gtsr.recipe.air_compressor` | 0/0, 1/1 | 空气压缩机 |
| 5 | atmosphericCentrifugeRecipes | `gtsr.recipe.atmospheric_centrifuge` | 0/0, 1/9 | 大气离心机 |
| 6 | geothermalSteamBoilerRecipes | `gtsr.recipe.geothermal_steam_boiler` | 0/12, 1/0 | 大型地热蒸汽锅炉 |
| 7 | steamFluidDrillRecipes | `gtsr.recipe.steam_fluid_drill` | 0/0, 0/1 | 蒸汽流体钻井 |
| 8 | steamSingularityEntanglerRecipes | `gtsr.recipe.steam_singularity_entangler` | 0/1, 1/0 | 蒸汽奇点纠缠装置（NEI 展示伪合成表） |
| 9 | criticalSingularityCompressorRecipes | `gtsr.recipe.critical_singularity_compressor` | 0/1, 1/0 | 临界纠缠奇点稳定装置（NEI 展示伪合成表） |
| 10 | denseStateManipulatorRecipes | `gtsr.recipe.dense_state_manipulator` | 0/0, 1/1 | 致密态蒸汽操控装置 |
| 11 | gearSteamCompressorRecipes | `gtsr.recipe.gear_steam_compressor` | 0/0, 1/2 | 自驱式机械蒸汽压缩机 |

> **注意：** `atmosphericCentrifugeRecipes` 使用自定义 Frontend `FluidGridFrontend`。`airCompressorRecipes`、`geothermalSteamBoilerRecipes`、`steamFluidDrillRecipes`、`steamSingularityEntanglerRecipes`、`criticalSingularityCompressorRecipes` 有自定义 NEI 特殊信息格式化器。奇点三机 RecipeMap（SSE/CSC/DSM）为展示用伪合成表。

---

## 6. Mixin 列表

现行配置为 18 个通用侧与 4 个客户端侧条目。下表是既有蒸汽核心子集，维度、遭遇、武器与客户端新增注入见 [Mixin 机制](Mixin-Mechanics_CN)。

| # | Mixin 类 | 目标类 | 用途 | 详情 |
|---|---|---|---|---|
| 1 | MTESteamMultiBaseMixin | `MTESteamMultiBlockBase`（GT++） | 蒸汽多方块核心增强（14 个 @Inject） | [查看](Mixin-Mechanics_CN) |
| 2 | MTEHatchCustomFluidBaseMixin | `MTEHatchCustomFluidBase` | 流体仓蒸汽兼容 + 自动输入 | [查看](Mixin-Mechanics_CN) |
| 3 | MTEHatchInputMixin | `MTEHatchInput` | 输入仓 4 状态切换 | [查看](Mixin-Mechanics_CN) |
| 4 | MTEHatchInputBusMixin | `MTEHatchInputBus` | 输入总线 4 状态切换 | [查看](Mixin-Mechanics_CN) |
| 5 | MTEHatchSteamBusInputMixin | `MTEHatchSteamBusInput` | 蒸汽输入总线自动输出 | [查看](Mixin-Mechanics_CN) |
| 6 | MTEHatchSteamBusOutputMixin | `MTEHatchSteamBusOutput` | 蒸汽输出总线自动输出 | [查看](Mixin-Mechanics_CN) |
| 7 | MTERockBreakerRecipeBuilderMixin | `MTERockBreaker$RockBreakerRecipe$Builder` | 荧石粉不可消耗 | [查看](Mixin-Mechanics_CN) |
| 8 | SteamHatchElementOutputBusMixin | `MTESteamMultiBlockBase$SteamHatchElement$2` | HatchElement 扩展 | [查看](Mixin-Mechanics_CN) |
| 9 | CommonMetaTileEntityMixin | `CommonMetaTileEntity` | 统一自动输入调度 | [查看](Mixin-Mechanics_CN) |
| 10 | BaseMetaTileEntityMixin | `BaseMetaTileEntity` | 空手潜行右击除垢 | [查看](Mixin-Mechanics_CN) |
| 11 | SteamMultiMachineBaseGTNLMixin | `com.science.gtnl...SteamMultiMachineBase`（@Pseudo） | GTNL 蒸汽机过热加速 + 冷却产物推送 | [查看](Mixin-Mechanics_CN) |
| 12 | StructureCheckerMixin | `gregtech.api.structure.StructureChecker` | 红石仓结构校验放行：任意多方块可装入最多 4 个红石仓（第 5 个起结构失败并写入超限错误），并向红石仓注册控制器供其输出红石信号 | [查看](Mixin-Mechanics_CN) |

---

## 7. Hub-Node 系统架构

Hub-Node 系统是 GTSR 的核心创新，实现跨区块甚至跨维度的流体传输和远程作业。详细使用说明见 [Hub-Node 系统完整指南](Hub-System_CN)。

### IHubArray 接口

3 个枢纽类实现此接口，定义枢纽与节点之间的交互协议：

```java
public interface IHubArray {
    int receiveFluid(FluidStack fluid, boolean doFill);
    FluidStack extractFluid(int amount, boolean doDrain);
    void registerCacheNode(int x, int y, int z, int dim, boolean isOutputMode);
    void unregisterCacheNode(int x, int y, int z, int dim);
    void updateCacheNodeMode(int x, int y, int z, int dim, boolean isOutputMode);
    boolean acceptsNodeType(String type);
}
```

| 实现类 | 接受节点类型 | 跨维度 |
|---|---|---|
| MTESteamHubArray | `steam` | ✔️ 支持 |
| MTEWaterHubArray | `water` | ✔️ 支持（MTEHubArrayBase 以 `DimensionManager.getWorld(bound.dimensionId)` 解析跨维度节点，dim 字段随 NBT 持久化） |
| MTESingularityDrillingHub | `singularity` | ✔️ 支持 |

### 节点体系

| 基类 | 说明 |
|---|---|
| MTEFilteredCacheNode | 过滤型缓存节点基类，继承 MTEDigitalTankBase 并实现 IHubCacheNode，支持流体锁定/自动输出/溢出虚空/速率档与容量档 |
| MTERemoteWorkerNode | 远程工作节点基类，通过 gtsr.hubPos NBT 绑定枢纽，WORK_CYCLE=20（1 秒） |
| MTESingularityCompartmentBase | 奇点仓公共接口（interface，extends IHubCacheNode），组合状态 HubCompartmentState 承载速率档/容量档/方向锁定；四个具体仓各自继承近亲仓室类（耐压蒸汽仓/耐压蒸汽输出仓/枢纽输入仓/枢纽输出仓）并实现该接口 |

---

## 8. 开发接口

### 主要公开类

| 类 | 说明 |
|---|---|
| `GTSRRecipeMaps` | 11 个 RecipeMap 的公开静态字段，可供其他 mod 引用 |
| `GTSRItemList` | 物品统一索引枚举，通过 `.get(amount)` 获取物品栈 |
| `MetaTileEntityID` | MTE ID 枚举，BASE=14700 + Config.metaIdOffset |
| `IHubArray` | 枢纽接口，定义枢纽与节点交互协议 |
| `IAutoInputHatch` | 自动输入接口，由 CommonMetaTileEntityMixin 统一调度 |
| `IShiftRightClickDecalcifiable` | 除垢交互接口，由 BaseMetaTileEntityMixin 统一分发 |

### RecipeMap 注册接口

```java
// 引用 GTSR 的 RecipeMap（其他 mod 可用）
import static com.miaokatze.gtsr.api.recipe.GTSRRecipeMaps.largeCokeOvenRecipes;

GTValues.RA.stdBuilder()
    .itemInputs(...)
    .itemOutputs(...)
    .duration(100)
    .eut(0)
    .addTo(largeCokeOvenRecipes);
```

### 物品引用接口

```java
// 引用 GTSR 物品
import com.miaokatze.gtsr.common.api.enums.GTSRItemList;

ItemStack singularity = GTSRItemList.SteamEntangledSingularity.get(1);
```

### NBT 键命名规范

所有 GTSR 自定义 NBT 键使用 `gtsr.` 前缀：

| NBT 键 | 类型 | 用途 |
|---|---|---|
| `gtsr.hubPos` | NBTTagCompound | 枢纽绑定坐标(x/y/z/dim/type/output) |
| `gtsr.singularity_consumed` | boolean | 奇点消耗标记（持久，解绑不清除） |
| `gtsr.accumulatedSteam` | int | 累积蒸汽计数（160:1 换算冷却水） |
| `gtsr$autoInput` | boolean | 自动输入开关状态（各类仓室） |

---

## 9. 附录

### MTE ID 分配表

分段 `BASE = 14700 + Config.metaIdOffset`（默认 0）。旧 ID 映射机制（占位转换器/[OLD] 实机/Postea 物品迁移/转换配方）已于 v1.11.34 整体移除。

| ID 段 | 相对 ID | 类别 |
|---|---|---|
| 已发布旧节点段 | 0-3 | 预留（v1.10.84 前 14700-14703 已发布位，映射已于 v1.11.34 移除） |
| 远程工作节点段 | 4-5 | 2 个远程节点（Miner/Drilling，绝对 14704-14705） |
| 缓存节点段 | 6-11 | 6 个缓存节点（绝对 14706-14711：Steam/Reinforced Steam/Overpressure Steam/Water/Reinforced Water/Overpressure Water） |
| 奇点仓段 | 16-19 | 奇点仓四件套（绝对 14716-14719：Singularity Steam/Steam Output/Fluid Input/Fluid Output Compartment） |
| 枢纽段 | 50-52 | 蒸汽枢纽阵列、蓄水枢纽阵列、奇点钻井枢纽 |
| 蒸汽基类段 | 100-109 | 10 台（SFD/CSB/CMA(占 102 槽)/VSP/LSF/AC/ATC/LGB/LSOA/TCDS=109 即绝对 14809） |
| 工作机器段 | 150-156 | 7 台（MSTA/KPA/LCO/SMF/AP/GSC/RBBF） |
| 临界段 | 200-202 | 3 台奇点机器（CSC/DSM/SSE） |
| 仓室段 | 250-267 | 18 个仓室与存储单元（蒸汽/Hub/耐压/冷却/巨型空气/蒸馏水/超压轮机/红石/存储单元系列） |
| 集群段 | 351-364 | 14 个集群 MTE（绝对 15051-15064：主控 + 7 工作单元 + 5 增幅单元 + 物流单元） |
| 硬边界 | 365+ | 禁用：GT5U 自绝对 15065 起为 EV*A 无线能量仓连续占用区（v1.20.2 曾误置 TCDS 于相对 366 引发注册冲突，v1.20.3 迁至 109） |

### 构建信息

- **构建命令：** `./gradlew.bat spotlessApply`（格式化，必须）+ `./gradlew.bat build`
- **输出目录：** `build/libs/`
- **预期产物：** `GTSteamReborn-xxx.jar`、`-sources.jar`、`-dev.jar`
- **Spotless：** 格式检查是构建前置条件，未通过会导致 build 失败

### 相关链接

- [机器总览](Machines-Overview_CN)
- [Hub-Node 系统完整指南](Hub-System_CN)
- [配方系统](Recipes_CN)
- [Mixin 机制详解](Mixin-Mechanics_CN)
- [热化学致密蒸汽发生系统](Dense-Steam-Generator_CN)
- [矿物处理集群](Mineral-Processing-Cluster_CN)

---

> 旧结构与蒸汽参数历史核对：v1.20.8（2026-09-07）；v1.20.98 补充当前基线、功能入口与注入侧别，未做全项目运行复验。
