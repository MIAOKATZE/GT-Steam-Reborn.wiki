# 失控奇点系统

失控奇点（Runaway Singularity）是 GTSR 的可放置特殊方块实体，由多方块机器按预设规格自动生成，也可通过 `/gtsr` 命令手动生成。其行为完全由七参数 NBT 控制。

## 目录

1. [概述](#1-概述)
2. [NBT 七参数](#2-nbt-七参数)
3. [特殊状态](#3-特殊状态)
4. [光效半径与光效换算](#4-光效半径与光效换算)
5. [已使用组合登记表](#5-已使用组合登记表)
6. [/gtsr 命令](#6-gtsr-命令)
7. [动画语义简述](#7-动画语义简述)
8. [临界蒸汽纠缠奇点掉落爆炸](#8-临界蒸汽纠缠奇点掉落爆炸)

---

## 1. 概述

> 📷 图片待补充：失控奇点渲染效果（不同参数组合下的吸积盘/辉光/光片视觉）

失控奇点方块（`BlockRunawaySingularity`，方块实体 `TileRunawaySingularity`）可放置于世界中。多方块机器（蒸汽奇点纠缠器 SSE、临界奇点压缩机 CSC、致密态蒸汽操纵器 DSM、地壳物质聚合器 CMA）按各自预设规格在定位点**惰性生成**：仅当定位点为空气时才放置，不覆盖已有 NBT；机器关闭、挂机或结构破坏后，下一次检查即惰性移除；控制器被拆时也会清理奇点。

七参数存储于方块实体 NBT 的 `gtsrSingularity` 复合标签。NBT 丢失时回退默认参数 `(10 0 0 600 null white 10)`——惰性有限时长奇点（600 tick = 30 秒），绝不摧毁周边机器；机器发现参数与规格不符时会重新应用（自愈）。

**方块材质**：使用原版全透明方块贴图（16×16 alpha 全 0），零外部依赖；材质包覆盖同名文件亦全透明。

## 2. NBT 七参数

| 参数 | NBT 键 | 类型 | 语义 | 钳制 / 缺省 |
|---|---|---|---|---|
| 作用半径 | `range` | double | 牵引/吸收半径 | [0.5, 128] |
| 吸收速度 | `speed` | double | 每 20 tick 吸收的方块数 | [0, 100] |
| 伤害 | `damage` | double | 每 20 tick 对实体造成的伤害 | [0, 1000] |
| 持续时间 | `duration` | int | 存活 tick 数；`NA` 表示无限（-1） | NA → -1；否则 [1, 360000] |
| 特殊效果 | `attribute` | int | 特殊状态（见 [§3](#3-特殊状态)） | null=-1 / onlypull=-2 / nullplus=-3 / nature=-4；否则 [0, 999] |
| 颜色 | `color` | string | 16 原版染料色之一，仅影响视觉 | 缺省 `white` |
| 光效半径 | `fxRadius` | double | 光片/辉光视觉半径，与吸收半径独立 | [0.5, 128]，缺省 10（`/gtsr` 命令缺省 10） |

## 3. 特殊状态

| 特殊状态 | 值 | 语义 |
|---|---|---|
| `null` | -1 | 纯动画：不吸引/不破坏/不吸收任何方块与实体 |
| `onlypull` | -2 | 只牵引不吸收：仅取消电弧（粒子/光片/辉光保留）、不吸方块、不吸不毁掉落物，牵引力度减半，伤害照常 |
| `nullplus` | -3 | 仅取消电弧：吸积盘粒子保留（半径 3+辉光），光片/辉光保留 |
| `nature` | -4 | 自然生成专用：不吸引/不伤害实体，只牵引破坏掉落物并吸收方块；方块硬度位置感知 4（空手可挖）；挖除后触发 explodeNature：TNT 视觉、不破坏方块、不伤 HP、仅击退，产 0-1 个蒸汽纠缠奇点 |
| 0-999 | — | 常规数值状态 |

## 4. 光效半径与光效换算

- `fxRadius` 仅影响视觉（光片/辉光），与吸收/牵引半径 `range` 相互独立。
- 换算基准：glowBase = fxRadius × 0.2，再按活跃系数 af 缩放：
  - 辉光 = glowBase × af = fxRadius × 0.2 × af
  - 光片 = 1.5 × 辉光 = fxRadius × 0.3 × af
  - 吸积盘 = 6 + 辉光（`nullplus` 状态下为 3 + 辉光）
  - 电弧终点 = 吸收范围（`range` × af，不变）
  - 粒子放大：吸积盘粒子大小 = 原有 ×（1 + min(fxRadius, 30) / 30 × 2）——fxRadius = 30 时达上限 3 倍，30 以上封顶；`GTSRSingularityFX.spawnDisk` 提供 `scaleFactor` 参数，由 `SingularityClientFXHandler` 计算传入
- fxRadius = 10 参考视觉：辉光 2 / 光片 3 / 吸积盘 8 格。
- 活跃系数 af：无限（NA）恒为 1；有限时长在寿命前 80% 为 1，最后 20% 线性衰减至 0，过期为 0。

## 5. 已使用组合登记表

GTSR 机器当前使用的奇点参数组合（列序：作用半径 / 吸收速度 / 伤害 / 持续时间 / 特殊状态 / 颜色 / 光效半径）：

| 用途 | 作用半径 | 吸收速度 | 伤害 | 持续时间 | 特殊状态 | 颜色 | 光效半径 |
|---|---|---|---|---|---|---|---|
| SSE（蒸汽奇点纠缠器） | 9 | 0 | 0 | NA | null | white | 40 |
| CSC（临界奇点压缩机） | 9 | 0 | 0 | NA | null | gray | 40 |
| DSM 左（致密态蒸汽操纵器） | 14 | 0 | 0 | NA | nullplus | white | 30 |
| DSM 右（致密态蒸汽操纵器） | 8 | 0 | 0 | NA | nullplus | gray | 10 |
| 聚合器 基础 | 6 | 0 | 1 | NA | onlypull | black | 10 |
| 聚合器 蒸汽纠缠 | 8 | 0 | 2 | NA | onlypull | black | 15 |
| 聚合器 临界 | 12 | 0 | 4 | NA | onlypull | black | 20 |
| 自然生成（WorldGenRunawaySingularity，主世界+下界，平均 24×24=576 区块 1 个） | 8–16 | 1–3 | 0 | NA | nature | white | 10–25 随机（`10.0D + random.nextInt(16)`） |

> ℹ️ **定向模式变体**：地壳物质聚合器（CMA）开启定向模式（`mDirectionalMode`）后，三种状态（基础/蒸汽纠缠/临界）的奇点颜色统一由黑色变为**紫色**——`MTECrustMatterAggregator` 生成奇点规格时按 `mDirectionalMode ? "purple" : "black"` 决定，与模式无关的三态参数（range/speed/damage/fxRadius）不变。

## 6. /gtsr 命令

在命令发送者位置生成失控奇点，需要 OP 权限等级 4：

```
/gtsr singularity <range> <speed/20tick> <damage/20tick> <durationTicks|NA> <special|null|onlypull|nullplus|nature> [color] [fxRadius]
```

- 前 5 个参数必选（`singularity` 子命令计入共 6 段）：作用半径、吸收速度（每 20 tick 吸收方块数）、伤害（每 20 tick）、持续时间（tick 数，`NA` 表示无限）、特殊状态（数值或 `null`/`onlypull`/`nullplus`/`nature`）。
- 后 2 个可选：`color` 为 16 原版染料色之一（缺省 `white`）；`fxRadius` 光效半径（缺省 10）。
- 钳制规则与 NBT 一致：range [0.5,128]、speed [0,100]、damage [0,1000]、duration NA 或 [1,360000]、special `null`/`onlypull`/`nullplus`/`nature` 或 [0,999]、fxRadius [0.5,128]。
- 生成成功后聊天栏回显全部参数（duration 以 NA/tick 显示，special 以可读名显示）。
- Tab 补全：第 5 参建议 `NA`/`0`/`null`/`onlypull`/`nullplus`/`nature`，第 6 参建议 16 种染料色。

## 7. 动画语义简述

- **null**：纯动画——保留主体动画但不产生任何实际效果（不吸引/不破坏/不吸收）。
- **onlypull**：只牵引不吸收——跳过吸收扫描（不吸方块、不处理掉落物），仅取消电弧（粒子/光片/辉光保留），牵引力度减半，伤害照常。
- **nullplus**：仅取消电弧——吸积盘粒子保留（半径 3+辉光），光片/辉光保留。
- **nature**：自然生成专用——不吸引/不伤害实体，只牵引破坏掉落物并吸收方块；方块硬度位置感知 4（空手可挖）；挖除后触发 explodeNature：TNT 视觉、不破坏方块、不伤 HP、仅击退，并产出 0-1 个蒸汽纠缠奇点。
- 无 NBT 默认参数回退为惰性有限时长奇点，绝不摧毁周边机器。

## 8. 临界蒸汽纠缠奇点掉落爆炸

临界蒸汽纠缠奇点（Critical Steam Entangled Singularity）物品被丢弃时会触发延迟爆炸（`SingularityDropExplosion`，与失控奇点方块机制相互独立）：

- **倒计时**：掉落 **3 秒**（`CRITICAL_DELAY_TICKS = 60`）后爆炸，等待期每 4 tick 冒一次白色云朵粒子。
- **方块破坏**：威力 2.0，为 TNT（4.0）的 **50%**。
- **实体伤害**：威力 80.0，为 TNT 的 **20 倍**。
- **产物**：爆炸后沿爆炸半径随机生成 **4-12 个普通蒸汽纠缠奇点**，各自带有 **80-200 tick（4-10 秒）** 的随机掉落爆炸倒计时（NBT `gtsrDropDelay`），倒计时结束后依次自行爆炸（普通奇点爆炸：两倍 TNT 实体伤害、不破坏方块、无产物）。
- 爆炸动画半径 8.0（普通奇点掉落爆炸 4.0 的两倍）。

> ⚠️ **警告：** 请勿丢弃临界蒸汽纠缠奇点——爆炸虽保证产出普通奇点，但会破坏方块并对实体造成重创。

---

[返回首页](Home) | [English](Singularity-System_EN)

> 最后核对版本: v1.20.8 | 核对日期: 2026-09-07
