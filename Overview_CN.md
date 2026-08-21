# 项目总览

## 1. 模组简介

**GT-Steam-Reborn (GTSR)** 是一个 GregTech New Horizons (GTNH) 扩展模组，**补充蒸汽时代并显著拓展蒸汽用途**。

模组提供 22 台多方块蒸汽机器、8 个单方块节点（6 缓存 + 2 远程）、15 类仓室、4 个奇点仓与 3 种存储单元、11 个 RecipeMap 与 11 个 Mixin 机制，以及一套枢纽-节点绑定系统。它填补了 GTNH 蒸汽阶段到电力阶段之间的玩法空白，让蒸汽成为一条可行且有深度的进阶路线，而非过渡阶段。

- 22 台多方块机器覆盖熔炼、压缩、焦化、炼钢、地热、轮机、太阳能、动力加工、制氨、原始高炉、钻井等场景
- 3 个枢纽（蒸汽枢纽阵列/蓄水枢纽阵列/奇点钻井枢纽）+ 8 个节点（6 缓存：蒸汽缓存/强化蒸汽/超压蒸汽/通用流体/耐压通用流体/超压通用流体 + 2 远程：采矿/钻井），实现跨区块/跨维度流体传输与远程作业
- 11 个 Mixin 机制注入 GT5U/GT++，增强蒸汽仓室、自动输入、冷却分配、过热蒸汽加速
- 7 种芯片/催化剂系统，扩展机器功能与并行能力

> **非官方模组声明：** 这是一个非官方模组，请避免在 GTNH 官方论坛讨论此模组。

## 2. 核心功能

GTSR 围绕蒸汽时代扩展提供四大核心功能：

| 功能类别 | 功能描述 | 对应模块 |
|---|---|---|
| **蒸汽加工 / Steam Processing** | 7 台继承 `MTESteamMultiBlockBase` 的蒸汽多方块机器，支持青铜/钢双级与过热蒸汽 4 倍速加速。涵盖熔炉、空气压缩机、大气离心机、流体钻井、地壳掘进机、地脉热解机、奇点钻井枢纽等。蒸汽消耗公式 `aSteamVal = (-lEUt × 10000) / max(1000, mEfficiency)`。 | 01 / 02 |
| **强化加工 / Enhanced Processing** | 11 台继承 `MTEEnhancedMultiBlockBase` 的高级多方块机器，支持钢级/多级 overclock。涵盖焦炉、平炉、地热锅炉、巨型轮机、太阳能阵列、动力加工阵列、齿轮压缩机、制氨工厂、加固砖高炉、2 个枢纽阵列。 | 01 / 03 |
| **Hub-Node 系统 / Hub-Node System** | 3 个枢纽 + 8 个节点的跨区块流体传输与远程作业系统。蒸汽/水枢纽支持双向传输（每 20 tick 一次），钻井枢纽消耗过热蒸汽驱动远程采矿/钻井节点。节点通过 `gtsr.hubPos` NBT 绑定枢纽，绑定消耗蒸汽纠缠奇点。 | 04 |
| **Mixin 增强 / Mixin Enhancements** | 11 个 Mixin 类注入 GT5U/GT++，包括蒸汽多方块核心增强（过热加速、冷却仓支持、双蒸汽消耗）、流体仓蒸汽兼容与自动输入、输入仓/总线 4 状态切换、蒸汽总线自动输出、岩石破碎机配方修正、HatchElement 扩展、统一自动输入调度。 | 06 |

## 3. 依赖清单

模组运行所需依赖（运行时 / 编译时）如下表：

| 依赖名称 | 版本 | 类型 | 用途 |
|---|---|---|---|
| GT5-Unofficial | 5.09.54.20 | 必需（运行时 + 编译时） | 核心 API：MTE 基类、RecipeMap、GTUITextures、GTModHandler |
| GT++ | （随 GTNH beta-2，经 fat dev jar） | 必需（编译时） | MTESteamMultiBlockBase、MTEHatchCustomFluidBase、SteamOverclockDescriber |
| bartworks | （随 GTNH beta-2） | 必需（编译时） | Werkstoff 材料系统（Tumbaga 等） |
| AE2 (Applied Energistics 2) | rv3-beta-997-GTNH | 必需（运行时 + 编译时） | 与 GT5U beta-2 对齐的依赖（AE2 物品/方块 API） |
| StructureLib | 1.4.42 | 必需（运行时 + 编译时） | StructureDefinition、addShape、transpose 多方块结构定义 |
| ModularUI | 1.3.4 | 必需（运行时 + 编译时） | 机器 GUI 构建 |
| ModularUI2 | 2.3.79 | 必需（运行时 + 编译时） | 新一代 GUI 框架（Flow 布局、SyncValue） |
| GTNHLib | 0.11.23 | 必需（运行时 + 编译时） | GTNH 通用工具库、jvmDowngrader stubs |
| Postea | 1.2.5 | 必需（运行时 + 编译时） | ItemStackReplacementManager 旧 ID → 新 ID 映射（V2 meta 迁移） |
| NEI (Not Enough Items) | 2.8.110-GTNH | 必需（编译时） | HandlerInfo / RecipeMapBuilder.neiHandlerInfo()、NEI 伪配方展示 |
| IC2 | 2.2.828-experimental（API） | 必需（编译时） | IElectricItem 充电站支持 |
| etfuturum（EFR） | （随 GTNH beta-2） | 可选（配方引用） | 高炉方块 blast_furnace 引用 |
| BuildCraft | （随 GTNH beta-2） | 可选（配方引用） | 储罐引用 |

> **说明：** etfuturum（EFR）、BuildCraft 仅在配方中被引用方块，缺失不会导致崩溃但相关合成会失效。NEI、IC2 为编译期 API 依赖（运行时随 GTNH 整合包提供）。GT5U、GT++、bartworks、AE2、StructureLib、ModularUI、ModularUI2、GTNHLib、Postea 为硬依赖。

## 4. 兼容性信息

GTNH 兼容性矩阵：

| GTNH 版本 | GTSR 版本 | GT5U 版本 | 维护状态 |
|---|---|---|---|
| 2.9.0 beta-2 | 1.7.16+ | 5.09.54.20 | ✔️ 维护中 |
| 2.9.0 beta-1 | 1.7.1 ~ 1.7.15 | 5.09.52.594 | ✔️ 维护中 |
| 2.8.4 | 1.6.0 | 5.09.51.482 | ❌ 已停止 |

技术栈：Java 17 → 8（通过 jvmDowngrader 降级）/ Minecraft 1.7.10 / Forge 10.13.4.1614 / SpongePowered Mixin（GTNH 分支，11 个 Mixin 类）。

## 5. 模块导航

Wiki 共 8 个模块文档，点击链接进入对应模块详情：

- **00** [项目总览](Overview_CN) — 项目定位、依赖、快速上手（本页）
- **01** [机器总览](Machines-Overview_CN) — 22 台多方块机器分类、速查表、Tier 体系
- **02** [蒸汽基座机器](Steam-Base-Machines_CN) — 8 台蒸汽基座机器详情
- **03** [强化加工机器](Enhanced-Machines_CN) — 11 台 MTEEnhancedMultiBlockBase 体系机器详情
- **04** [Hub-Node 系统](Hub-System_CN) — 枢纽-节点绑定、传输、容量、奇点消耗
- **05** [配方系统](Recipes_CN) — 11 个 RecipeMap 与合成配方
- **06** [Mixin 机制](Mixin-Mechanics_CN) — 11 个 Mixin 类的用户视角说明
- **07** [架构总览](Architecture_CN) — 包结构、类继承、开发接口（供 agent 预览）

## 6. 快速上手

以下 5 步可让玩家从零体验 GTSR 的蒸汽时代扩展内容。

### 步骤 1：安装模组

使用 GTNH 2.9.0 beta-2 整合包，将 GTSR 的 jar 文件放入 `mods` 目录。确保 GT5U、GT++、StructureLib、ModularUI、GTNHLib 等硬依赖已就位。

### 步骤 2：搭建第一台蒸汽机器

从 [蒸汽基座机器](Steam-Base-Machines_CN) 入手，合成 **大型蒸汽熔炉 (LSF)** 或 **空气压缩机 (AC)**，接入蒸汽输入仓即可工作。青铜级支持普通蒸汽，钢级效率更高。

### 步骤 3：升级到过热蒸汽

合成 **自驱式机械蒸汽压缩机 (GSC)**，将普通蒸汽以 4:1 比例压缩为过热蒸汽。将过热蒸汽接入任意蒸汽机器，即可获得 4 倍速加速（消耗 4 倍蒸汽，处理时间 ÷4）。

### 步骤 4：搭建 Hub-Node 系统

合成 **蒸汽枢纽阵列 (SHA)** 与 **蒸汽缓存节点**，手持节点右键枢纽控制器完成绑定（消耗枢纽奇点芯片）。节点可放置在任意位置甚至其他维度，实现跨区块/跨维度蒸汽调度。详见 [Hub-Node 系统](Hub-System_CN)。

### 步骤 5：进入强化加工阶段

合成 **大型焦炉 (LCO)**、**平炉 (SMF)** 或 **制氨工厂 (AP)** 等强化加工机器，进入钢级/多级 overclock 的高级加工阶段。合成 **奇点钻井枢纽 (SDH)** 与采矿/钻井节点，实现远程虚空采矿与流体抽取。

> 最后核对版本: v1.10.84 | 核对日期: 2026-08-21
