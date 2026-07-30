# 架构总览

本页为 GTSR 项目的架构概览，供 agent 或开发者快速预览项目结构、包组织、类继承体系与核心接口。所有数据与源码核对。

> ℹ️ **数据声明：** 本页数据核对自 `MetaTileEntityID.java`、`GTSRRecipeMaps.java`、`mixin/` 目录下 9 个源码文件。与 sum 文档不一致处以源码为准。

## 目录

1. [项目架构概述](#1-项目架构概述)
2. [源码包结构](#2-源码包结构)
3. [核心基类体系](#3-核心基类体系)
4. [机器列表（20 台）](#4-机器列表20-台)
5. [RecipeMap 列表（9 个）](#5-recipemap-列表9-个)
6. [Mixin 列表（9 个）](#6-mixin-列表9-个)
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
| MTE ID 基准 | `BASE = 14620 + Config.metaIdOffset`（默认偏移 0） |
| Java 版本 | Java 17 → 8（jvmDowngrader），源码可用现代语法，编译为 J8 字节码 |
| MC 版本 | Minecraft 1.7.10 / Forge 10.13.4.1614 |
| 构建系统 | Gradle + GTNH Convention Plugin（`com.gtnewhorizons.gtnhconvention`） |
| Mixin | SpongePowered Mixin（GTNH 分支，9 个 Mixin 类） |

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
│   │   ├── GTSRRecipeMaps.java          — 9 个 RecipeMap 定义
│   │   └── FluidGridFrontend.java       — 空气离心机专用 Frontend
│   └── IAutoInputHatch.java             — 自动输入接口（Mixin 用）
│
├── common/
│   ├── api/enums/
│   │   ├── GTSRItemList.java            — 物品统一索引枚举
│   │   └── MetaTileEntityID.java        — MTE ID 枚举（BASE=14620）
│   │
│   ├── items/                           # 物品实现
│   │   ├── AmmoniaCatalyst.java         — 制氨催化剂×7 变体
│   │   ├── GeothermalOverheatChip.java  — 地热锅炉过热芯片
│   │   ├── HubSingularityChip.java      — 枢纽奇点升级芯片
│   │   ├── RareGasSeparationChip.java   — 稀有气体分离芯片
│   │   ├── SteamEntangledSingularity.java — 蒸汽纠缠奇点
│   │   └── VeinPyrolyzerChip.java       — 矿脉裂解器芯片 T1/T2/T3
│   │
│   ├── machine/                         # 机器实现（20 台多方块 + 2 单方块节点）
│   │   ├── [9 台 SteamMultiBlockBase 体系机器]
│   │   ├── [11 台 EnhancedMultiBlockBase 体系机器]
│   │   ├── MTESingularityMinerNode.java — 奇点采矿节点
│   │   └── MTESingularityDrillingNode.java — 奇点钻井节点
│   │
│   ├── machine/base/                    # 机器基类与仓室
│   │   ├── IHubArray.java              — 枢纽接口
│   │   ├── MTEFilteredCacheNode.java    — 缓存节点抽象基类
│   │   ├── MTERemoteWorkerNode.java     — 远程工作节点抽象基类
│   │   ├── MTESteamStorageUnit.java     — 存储单元抽象基类
│   │   ├── [3 个 CacheNode 实现]        — Steam/Reinforced/Water
│   │   ├── [7 个蒸汽 Hatch]             — Input/Output/Generic/Cooling/Pressure 系列
│   │   ├── [4 个 Hub 专用 Hatch]        — Steam/Water Hub Input/Output
│   │   └── [2 个 StorageUnit 实现]      — Hub/ReinforcedHub
│   │
│   └── util/
│       └── UndergroundOilHelper.java    — 地下油液辅助
│
├── config/
│   └── Config.java                      — metaIdOffset 配置
│
├── loader/                              # 注册器
│   ├── MachineLoader.java              — 机器注册
│   ├── GTSRRecipeLoader.java           — 配方注册
│   └── ItemLoader.java                 — 物品注册
│
├── main/
│   ├── GTSteamReborn.java              — @Mod 主类
│   ├── CommonProxy.java                — 通用代理
│   └── ClientProxy.java                — 客户端代理
│
├── mixin/                               # 9 个 Mixin 类
│   ├── MTESteamMultiBaseMixin.java
│   ├── MTEHatchCustomFluidBaseMixin.java
│   ├── MTEHatchInputMixin.java
│   ├── MTEHatchInputBusMixin.java
│   ├── MTEHatchSteamBusInputMixin.java
│   ├── MTEHatchSteamBusOutputMixin.java
│   ├── MTERockBreakerRecipeBuilderMixin.java
│   ├── SteamHatchElementOutputBusMixin.java
│   └── CommonMetaTileEntityMixin.java
│
└── register/                            # 注册管理
    ├── CreativeTabManager.java          — 创造模式标签页
    ├── ItemRegistrar.java               — 物品注册器
    ├── MachineRegistrar.java            — 机器注册器基类
    ├── MultiblockMachineRegistrar.java  — 多方块机器注册器
    ├── RegistrationManager.java         — 注册管理器
    └── TextureManager.java              — 材质管理器
```

---

## 3. 核心基类体系

GTSR 的 20 台多方块机器分为两大体系，分别继承自不同的基类。

### A. MTESteamMultiBlockBase 体系（9 台）— 双级蒸汽多方块

继承自 GT5U v2.9.0 原生的 `MTESteamMultiBlockBase<T>`（旧版为 GT++ 的 `MTESteamMultiBase`），支持青铜/钢双级蒸汽 overclock。通过 [MTESteamMultiBaseMixin](Mixin-Mechanics_CN) 注入冷却仓支持和过热蒸汽加速。

```
MTESteamMultiBlockBase<T> (GT5U v2.9.0)
│  [Mixin 注入] MTESteamMultiBaseMixin
│    - onRunningTick(): 蒸汽消耗 + 冷却产物推送
│    - getAllSteamStacks(): 支持过热蒸汽检测
│    - depleteInput(): 蒸汽/过热蒸汽双通道消耗
│    - addToMachineList(): 冷却仓自动识别 + 蒸汽总线双注册
│
├── MTECrustSteamBorer           地壳蒸汽掘进机 (CSB)
├── MTEVoidCrustSteamBorer       奇点地壳蒸汽掘进机 (SCSB)
├── MTESteamFluidDrill           蒸汽流体钻井 (SFD)
├── MTEVeinSteamPyrolyzer        地脉蒸汽热解机 (VSP)
├── MTELargeSteamFurnace         大型蒸汽熔炉 (LSF)
├── MTEAirCompressor             空气压缩机 (AC)
├── MTEAtmosphericCentrifuge     空气离心机 (ATC)
├── MTESteamSingularityCompressor 蒸汽奇点压缩机 (SSC)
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

### 单方块节点体系

```
MetaTileEntity (GregTech)
├── MTERemoteWorkerNode (abstract) [implements IAddUIWidgets]
│   ├── MTESingularityMinerNode      奇点采矿节点
│   └── MTESingularityDrillingNode   奇点钻井节点
│
└── MTEDigitalTankBase (GregTech)
    └── MTEFilteredCacheNode (abstract)
        ├── MTESteamCacheNode          蒸汽缓存节点
        ├── MTEReinforcedSteamCacheNode 强化蒸汽缓存节点
        ├── MTEOverpressureSteamCacheNode 超压蒸汽缓存节点
        └── MTEWaterCacheNode          水缓存节点
```

---

## 4. 机器列表（20 台）

下表列出全部 20 台多方块机器，含中文名、英文名、缩写、基类与等级数。

| # | 类名 | 中文名 | 英文名 | 缩写 | 基类 | 等级数 |
|---|---|---|---|---|---|---|
| 1 | MTESteamHubArray | 蒸汽枢纽阵列 | Steam Hub Array | SHA | Enhanced | 3 |
| 2 | MTEWaterHubArray | 蓄水枢纽阵列 | Water Hub Array | WHA | Enhanced | 2 |
| 3 | MTESingularityDrillingHub | 奇点钻井枢纽 | Singularity Drilling Hub | SDH | SteamMultiBase | 1 |
| 4 | MTELargeCokeOven | 大型焦炉 | Large Coke Oven | LCO | Enhanced | 2 |
| 5 | MTESiemensMartinFurnace | 平炉 | Siemens-Martin Furnace | SMF | Enhanced | 1 |
| 6 | MTELargeGeothermalSteamBoiler | 大型地热蒸汽锅炉 | Large Geothermal Steam Boiler | LGB | Enhanced | 2 |
| 7 | MTEMegaSteamTurbineArray | 巨型蒸汽轮机机组 | Mega Steam Turbine Array | MSTA | Enhanced | 12 |
| 8 | MTELargeSolarOverpressureArray | 大型太阳能超压阵列 | Large Solar Overpressure Array | LSOA | Enhanced | 3 |
| 9 | MTEKineticProcessingArray | 动力加工阵列 | Kinetic Processing Array | KPA | Enhanced | 12 |
| 10 | MTEGearSteamCompressor | 自驱式机械蒸汽压缩机 | Gear Steam Compressor | GSC | Enhanced | 2 |
| 11 | MTEAmmoniaPlant | 制氨工厂 | Ammonia Plant | AP | Enhanced | 1 |
| 12 | MTESteamFluidDrill | 蒸汽流体钻井 | Steam Fluid Drill | SFD | SteamMultiBase | 2 |
| 13 | MTECrustSteamBorer | 地壳蒸汽掘进机 | Crust Steam Borer | CSB | SteamMultiBase | 2 |
| 14 | MTEVoidCrustSteamBorer | 奇点地壳蒸汽掘进机 | Singularity Crust Steam Borer | SCSB | SteamMultiBase | 1 |
| 15 | MTEVeinSteamPyrolyzer | 地脉蒸汽热解机 | Vein Steam Pyrolyzer | VSP | SteamMultiBase | 2 |
| 16 | MTELargeSteamFurnace | 大型蒸汽熔炉 | Large Steam Furnace | LSF | SteamMultiBase | 2 |
| 17 | MTEAirCompressor | 空气压缩机 | Air Compressor | AC | SteamMultiBase | 2 |
| 18 | MTEAtmosphericCentrifuge | 空气离心机 | Atmospheric Centrifuge | ATC | SteamMultiBase | 2 |
| 19 | MTESteamSingularityCompressor | 蒸汽奇点压缩机 | Steam Singularity Compressor | SSC | SteamMultiBase | 1 |
| 20 | MTEReinforcedBrickBlastFurnace | 加固砖高炉 | Reinforced Brick Blast Furnace | RBBF | Enhanced | 1 |

> **统计：** Enhanced 体系 11 台 + SteamMultiBase 体系 9 台 = 20 台多方块机器。另有 4 个缓存节点 + 2 个远程工作节点 = 6 个单方块节点。

---

## 5. RecipeMap 列表（9 个）

GTSR 定义了 9 个自定义 RecipeMap，均在 `com.miaokatze.gtsr.api.recipe.GTSRRecipeMaps` 中声明。

| # | 字段名 | unlocalizedName | maxIO（物品入/出, 流体入/出） | 关联机器 |
|---|---|---|---|---|
| 1 | largeCokeOvenRecipes | `gtsr.recipe.large_coke_oven` | 1/1, 0/1 | 大型焦炉 |
| 2 | siemensMartinRecipes | `gtsr.recipe.siemens_martin_furnace` | 2/2, 0/0 | 平炉 |
| 3 | ammoniaPlantRecipes | `gtsr.recipe.ammonia_plant` | 0/2, 2/1 | 制氨工厂 |
| 4 | airCompressorRecipes | `gtsr.recipe.air_compressor` | 0/0, 1/1 | 空气压缩机 |
| 5 | atmosphericCentrifugeRecipes | `gtsr.recipe.atmospheric_centrifuge` | 0/0, 1/9 | 空气离心机 |
| 6 | steamSingularityCompressorRecipes | `gtsr.recipe.steam_singularity_compressor` | 0/1, 1/0 | 蒸汽奇点压缩机 |
| 7 | geothermalSteamBoilerRecipes | `gtsr.recipe.geothermal_steam_boiler` | 0/12, 1/0 | 大型地热蒸汽锅炉 |
| 8 | steamFluidDrillRecipes | `gtsr.recipe.steam_fluid_drill` | 0/1, 1/0 | 蒸汽流体钻井 |
| 9 | gearSteamCompressorRecipes | `gtsr.recipe.gear_steam_compressor` | 0/0, 1/2 | 自驱式机械蒸汽压缩机 |

> **注意：** `atmosphericCentrifugeRecipes` 使用自定义 Frontend `FluidGridFrontend`。`airCompressorRecipes`、`geothermalSteamBoilerRecipes`、`steamFluidDrillRecipes` 有自定义 NEI 特殊信息格式化器。

---

## 6. Mixin 列表（9 个）

GTSR 通过 9 个 Mixin 类向 GT5U 和 GT++ 注入增强行为。详细说明见 [Mixin 机制](Mixin-Mechanics_CN) 页面。

| # | Mixin 类 | 目标类 | 用途 | 详情 |
|---|---|---|---|---|
| 1 | MTESteamMultiBaseMixin | `MTESteamMultiBlockBase` | 蒸汽多方块核心增强 | [查看](Mixin-Mechanics_CN) |
| 2 | MTEHatchCustomFluidBaseMixin | `MTEHatchCustomFluidBase` | 流体仓蒸汽兼容 + 自动输入 | [查看](Mixin-Mechanics_CN) |
| 3 | MTEHatchInputMixin | `MTEHatchInput` | 输入仓 4 状态切换 | [查看](Mixin-Mechanics_CN) |
| 4 | MTEHatchInputBusMixin | `MTEHatchInputBus` | 输入总线 4 状态切换 | [查看](Mixin-Mechanics_CN) |
| 5 | MTEHatchSteamBusInputMixin | `MTEHatchSteamBusInput` | 蒸汽输入总线自动输出 | [查看](Mixin-Mechanics_CN) |
| 6 | MTEHatchSteamBusOutputMixin | `MTEHatchSteamBusOutput` | 蒸汽输出总线自动输出 | [查看](Mixin-Mechanics_CN) |
| 7 | MTERockBreakerRecipeBuilderMixin | `MTERockBreaker$RockBreakerRecipe$Builder` | 荧石粉不可消耗 | [查看](Mixin-Mechanics_CN) |
| 8 | SteamHatchElementOutputBusMixin | `MTESteamMultiBlockBase$SteamHatchElement$2` | HatchElement 扩展 | [查看](Mixin-Mechanics_CN) |
| 9 | CommonMetaTileEntityMixin | `CommonMetaTileEntity` | 统一自动输入调度 | [查看](Mixin-Mechanics_CN) |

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
| MTEWaterHubArray | `water` | ❌ 仅同维度 |
| MTESingularityDrillingHub | `singularity` | ✔️ 支持 |

### 节点体系

| 基类 | 说明 |
|---|---|
| MTEFilteredCacheNode | 过滤型缓存节点基类，继承 MTEDigitalTankBase，支持流体锁定/自动输出/溢出虚空 |
| MTERemoteWorkerNode | 远程工作节点基类，通过 gtsr.hubPos NBT 绑定枢纽，WORK_CYCLE=20（1 秒） |

---

## 8. 开发接口

### 主要公开类

| 类 | 说明 |
|---|---|
| `GTSRRecipeMaps` | 9 个 RecipeMap 的公开静态字段，可供其他 mod 引用 |
| `GTSRItemList` | 43 个物品统一索引枚举，通过 `.get(amount)` 获取物品栈 |
| `MetaTileEntityID` | MTE ID 枚举，BASE=14620 + Config.metaIdOffset |
| `IHubArray` | 枢纽接口，定义枢纽与节点交互协议 |
| `IAutoInputHatch` | 自动输入接口，由 CommonMetaTileEntityMixin 统一调度 |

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

BASE = 14620 + Config.metaIdOffset（默认 0）

| ID 段 | 范围 | 类别 |
|---|---|---|
| 1-5 | +1~+5 | 单方块机器（缓存节点×3 + 水节点 + 蒸汽奇点压缩机） |
| 6-7 | +6~+7 | 存储枢纽（SteamHubArray, WaterHubArray） |
| 8-14 | +8~+14 | 枢纽仓室与存储单元 |
| 15-18 | +15~+18 | 蒸汽生产 + 蒸汽产电 + 超压轮机仓 |
| 19-26 | +19~+26 | 工作机器（8 台蒸汽机器 + KPA） |
| 27-29 | +27~+29 | 特殊机器（钻井枢纽 + 2 远程节点） |
| 30-33 | +30~+33 | 非典型蒸汽机（焦炉 + 平炉 + 制氨 + GSC） |
| 34-40 | +34~+40 | 仓室（蒸汽输入/输出 + 耐压系列 + 冷却系列） |

### 版本对应表

| GTSR 版本 | GTNH 版本 | GT5U 版本 | 关键变更 |
|---|---|---|---|
| v1.7.15 | 2.9.0 beta-2 | 5.09.54.20 | 防爆玻璃修复 |
| v1.7.14 | 2.9.0 beta-2 | 5.09.54.20 | glow overlay 崩溃修复 |
| v1.7.13 | 2.9.0 beta-2 | 5.09.54.20 | beta-2 适配 + 主世界 bug 修复 |
| v1.7.12 | 2.9.0 beta-1 | 5.09.52.594 | NEI casing-first 统一修复 |
| v1.6.0 | 2.8.4 | 5.09.51.482 | 旧版兼容 |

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
