# GT-Steam-Reborn Wiki

> Welcome to the GT-Steam-Reborn wiki!
>
> 欢迎来到 GT-Steam-Reborn Wiki！

**GTNH**: 2.9.0 beta-1 / beta-2 / beta-3（单 jar 运行时兼容；编译目标 beta-3，GT5U 5.09.54.133）  
**类型 / Type**: 非官方模组 / Unofficial mod  
**MODID**: `gtsr`

---

## 项目简介 / Introduction

GT-Steam-Reborn (GTSR) 是一个 GregTech New Horizons (GTNH) 扩展模组，**补充蒸汽时代并显著拓展蒸汽用途**，提供 23 台多方块蒸汽机器、8 个单方块节点、15 类仓室、4 个奇点仓与 3 种存储单元、11 个 RecipeMap 与 12 个 Mixin 机制、一套枢纽-节点绑定系统，以及一套矿物处理集群（主体已实装，个别子项开发中）。它填补了 GTNH 蒸汽阶段到电力阶段之间的玩法空白，让蒸汽成为一条可行且有深度的进阶路线，而非过渡阶段。

GT-Steam-Reborn (GTSR) is a GregTech New Horizons expansion mod that **supplements the Steam Age and significantly expands steam usage**, providing 23 multiblock steam machines, 8 single-block nodes, 15 hatch types, 4 singularity compartments and 3 storage units, 11 RecipeMaps, 12 Mixin mechanisms, a Hub-Node binding system, and a mineral processing cluster (core implemented; a few sub-items still in development). It fills the gameplay gap between the steam age and the electric age in GTNH, making steam a viable and deep progression path rather than a transient phase.

> ⚠️ 这是一个非官方模组，请避免在 GTNH 官方论坛讨论。  
> ⚠️ This is an unofficial mod. Please avoid discussing it in official GTNH forums.

---

## 模块文档索引 / Module Documentation Index

### 中文版 / Chinese Version

| 编号 | 模块 | 链接 |
|---|---|---|
| 00 | 项目总览 | [Overview_CN](Overview_CN) |
| 01 | 机器总览 | [Machines-Overview_CN](Machines-Overview_CN) |
| 02 | 蒸汽基座机器 | [Steam-Base-Machines_CN](Steam-Base-Machines_CN) |
| 03 | 强化加工机器 | [Enhanced-Machines_CN](Enhanced-Machines_CN) |
| 04 | Hub-Node 系统 | [Hub-System_CN](Hub-System_CN) |
| 05 | 配方系统 | [Recipes_CN](Recipes_CN) |
| 06 | Mixin 机制 | [Mixin-Mechanics_CN](Mixin-Mechanics_CN) |
| 07 | 架构总览 | [Architecture_CN](Architecture_CN) |
| 08 | 失控奇点系统 | [Singularity-System_CN](Singularity-System_CN) |
| 09 | 矿物处理集群 | [Mineral-Processing-Cluster_CN](Mineral-Processing-Cluster_CN) |
| 10 | 热化学-致密蒸汽发生系统 | [Dense-Steam-Generator_CN](Dense-Steam-Generator_CN) |

### English Version / 英文版

| No. | Module | Link |
|---|---|---|
| 00 | Overview | [Overview_EN](Overview_EN) |
| 01 | Machines Overview | [Machines-Overview_EN](Machines-Overview_EN) |
| 02 | Steam Base Machines | [Steam-Base-Machines_EN](Steam-Base-Machines_EN) |
| 03 | Enhanced Machines | [Enhanced-Machines_EN](Enhanced-Machines_EN) |
| 04 | Hub-Node System | [Hub-System_EN](Hub-System_EN) |
| 05 | Recipes | [Recipes_EN](Recipes_EN) |
| 06 | Mixin Mechanics | [Mixin-Mechanics_EN](Mixin-Mechanics_EN) |
| 07 | Architecture | [Architecture_EN](Architecture_EN) |
| 08 | Runaway Singularity System | [Singularity-System_EN](Singularity-System_EN) |
| 09 | Mineral Processing Cluster | [Mineral-Processing-Cluster_EN](Mineral-Processing-Cluster_EN) |
| 10 | Thermochemical Dense Steam Generator | [Dense-Steam-Generator_EN](Dense-Steam-Generator_EN) |

---

## 快速上手 / Quick Start

### 中文

1. **安装前置依赖**：使用 GTNH 2.9.0 beta-1 / beta-2 / beta-3 整合包（GTSR 单 jar 兼容三者，编译目标 beta-3），将 GTSR jar 放入 mods 目录
2. **了解机器全貌**：查看 [机器总览](Machines-Overview_CN) 了解 23 台多方块机器的分类与定位
3. **学习枢纽系统**：参考 [Hub-Node 系统](Hub-System_CN) 掌握跨区块流体传输与远程作业
4. **查阅配方**：进入 [配方系统](Recipes_CN) 了解各机器的输入输出与合成路径
5. **理解机制**：阅读 [Mixin 机制](Mixin-Mechanics_CN) 理解蒸汽加速、自动输入等增强行为
6. **了解失控奇点**：阅读 [失控奇点系统](Singularity-System_CN) 了解失控奇点的 NBT 七参数与 /gtsr 命令

### English

1. **Install dependencies**: Use a GTNH 2.9.0 beta-1 / beta-2 / beta-3 modpack (a single GTSR jar is runtime-compatible with all three; compile target beta-3), place the GTSR jar in the mods folder
2. **Machine overview**: See [Machines Overview](Machines-Overview_EN) for the classification and positioning of 23 multiblock machines
3. **Learn Hub system**: Refer to [Hub-Node System](Hub-System_EN) to master cross-chunk fluid transfer and remote work
4. **Check recipes**: Enter [Recipes](Recipes_EN) to understand each machine's inputs, outputs, and crafting paths
5. **Understand mechanics**: Read [Mixin Mechanics](Mixin-Mechanics_EN) to understand steam acceleration, auto-input, and other enhanced behaviors
6. **Learn the runaway singularity**: See [Runaway Singularity System](Singularity-System_EN) for the seven NBT parameters and the /gtsr command

---

## 核心特性 / Key Features

| 特性 / Feature | 说明 / Description |
|---|---|
| 🏭 23 台多方块机器 / 23 Multiblock Machines | 蒸汽熔炉、焦炉、平炉、地热锅炉、轮机阵列、制氨工厂、热化学-致密蒸汽发生系统等 / Steam furnace, coke oven, open-hearth furnace, geothermal boiler, turbine array, ammonia plant, thermochemical dense steam generator, etc. |
| 🔗 Hub-Node 系统 / Hub-Node System | 3 个枢纽 + 8 个节点，跨区块/跨维度流体传输与远程采矿钻井 / 3 hubs + 8 nodes, cross-chunk/dimensional fluid transfer and remote mining/drilling |
| ⚡ 过热蒸汽加速 / Superheated Steam Acceleration | 消耗 4 倍蒸汽、处理时间 ÷4（4 倍速），冷却产物自动分配 / Consumes 4x steam, processing time ÷4 (4x speed), cooling products auto-distributed |
| 🔧 12 个 Mixin 机制 / 12 Mixin Mechanisms | 注入 GT5U/GT++，增强蒸汽仓室、自动输入、冷却分配 / Injected into GT5U/GT++, enhancing steam hatches, auto-input, cooling distribution |
| 📦 15 类仓室 + 3 种存储单元 / 15 Hatch Types + 3 Storage Units | 蒸汽输入/输出/冷却、耐压系列、枢纽专用仓室、蒸馏水仓 / Steam input/output/cooling, pressure series, hub-specific hatches, distilled water hatch |
| 🧪 11 个 RecipeMap / 11 RecipeMaps | 自定义配方映射，含 NEI 伪配方与特殊格式化器 / Custom recipe maps, including NEI pseudo-recipes and special formatters |

---

## 技术规格 / Technical Specs

| 项目 / Item | 值 / Value |
|---|---|
| Minecraft | 1.7.10 |
| Forge | 10.13.4.1614 |
| GT5-Unofficial | 5.09.54.133 (beta-3 编译目标 / compile target；运行时兼容 / runtime-compatible with beta-1 / beta-2) |
| GTNHLib | 0.11.46 |
| StructureLib | 1.4.42 |
| ModularUI2 | 2.3.88 |
| Java | jabel (v1.7.20 起以 jabel 编译 / compiled with jabel since v1.7.20, Java 8 字节码 / bytecode) |
| Mixin | SpongePowered Mixin (GTNH branch, 12 classes) |
| MTE ID 基准 / MTE ID Base | 14700 + Config.metaIdOffset |
| 主包 / Main Package | `com.miaokatze.gtsr` |

详见 [架构总览 / Architecture](Architecture_CN)。

---

## 数据声明 / Data Statement

本 Wiki 所有数值均与项目源码核对。如发现不一致，以源码为准。

All data in this wiki is verified against the project source code. In case of discrepancies, the source code takes precedence.

---

## 相关链接 / Related Links

- [GitHub 仓库 / Repository](https://github.com/MIAOKATZE/GT-Steam-Reborn)
- [GTNH 官方 / GTNH Official](https://www.gtnewhorizons.com/)

> 最后核对版本: v1.20.8 | 核对日期: 2026-09-07
