# Mixin 机制

GTSR 使用 SpongePowered Mixin 扩展蒸汽机器、繁荣维度与便携武器行为。本页保留蒸汽核心注入的详细说明，并补充现行维度/武器注入。

> v1.20.98 本轮核对现行 `mixins.gtsr.json`：18 个通用侧、4 个客户端侧、服务端专用列表为空，共 22 个条目。旧蒸汽参数保留历史核对范围，不据此声称全部参数已重新实测。

## 目录

1. [Mixin 系统概述](#1-mixin-系统概述)
2. [MTESteamMultiBaseMixin — 蒸汽多方块核心增强](#2-mtesteammultibasemixin--蒸汽多方块核心增强)
3. [MTEHatchCustomFluidBaseMixin — 流体仓蒸汽兼容](#3-mtehatchcustomfluidbasemixin--流体仓蒸汽兼容)
4. [MTEHatchInputMixin — 输入仓 4 状态切换](#4-mtehatchinputmixin--输入仓-4-状态切换)
5. [MTEHatchInputBusMixin — 输入总线 4 状态切换](#5-mtehatchinputbusmixin--输入总线-4-状态切换)
6. [蒸汽总线 Mixin — 自动输出修复](#6-蒸汽总线-mixin--自动输出修复)
7. [MTERockBreakerRecipeBuilderMixin — 配方修正](#7-mterockbreakerrecipebuildermixin--配方修正)
8. [SteamHatchElementOutputBusMixin — HatchElement 扩展](#8-steamhatchelementoutputbusmixin--hatchelement-扩展)
9. [CommonMetaTileEntityMixin — 统一自动输入调度](#9-commonmetatileentitymixin--统一自动输入调度)
10. [BaseMetaTileEntityMixin — 空手潜行右击除垢](#10-basemetatileentitymixin--空手潜行右击除垢)
11. [GTNL 蒸汽机兼容 Mixin](#11-gtnl-蒸汽机兼容-mixin)
12. [StructureCheckerMixin — 红石仓结构放行](#12-structurecheckermixin--红石仓结构放行)
13. [附录](#13-附录)

---

## 1. Mixin 系统概述

现行 `mixins.gtsr.json` 最低版本为 `0.8.5-GTNH`，`required: true`，兼容级别 `JAVA_8`。通用侧与客户端侧分开声明；GTNL 注入为可配置的软兼容。当前兼容基线为 GTNH 2.9.0-RC-2 / GT5U 5.09.54.205。

### 维度与武器新增注入

| Mixin | 侧别 | 玩家行为 |
|---|---|---|
| `MTEHatchAirIntakeMixin` | 通用 | 繁荣四群系的进气仓返回对应当地资源流体 |
| `MTEHatchFluidGeneratorMixin` | 通用 | 依当地资源条件调整进气生成量，保留原生周期、空气面与容量要求 |
| `GameRegistryMixin` | 通用 | 自有维度只运行自有世界生成器，避免第三方生成器干扰场景 |
| `EncounterReachMixin` / `EncounterMouseOverMixin` | 通用 / 客户端 | 遭遇实体命中与客户端指向支持 |
| `WeaponLootingMixin` / `WeaponLootingApplicabilityMixin` | 通用 | 便携射击抢夺结算与抢夺附魔适用性 |
| `ModelBipedWeaponPoseMixin` / `RendererLivingWeaponYawMixin` | 客户端 | 持枪身体/手臂姿势与朝向 |
| `WeaponCreativeBooksMixin` | 客户端 | 工具创造栏加入武器附魔书与抢夺 III，去重 |

维度旅行、工业配方与武器服务端输入还有事件/实体实现，不能仅凭 Mixin 列表判断整个功能范围。参见[繁荣维度](Prosperity-Dimension_CN)、[便携武器](Portable-Weapons_CN)。

### 蒸汽核心注入（既有详细说明）

| # | Mixin 类 | 目标类 | 用途 | 来源 |
|---|---|---|---|---|
| 1 | [MTESteamMultiBaseMixin](#2-mtesteammultibasemixin--蒸汽多方块核心增强) | `MTESteamMultiBlockBase` | 蒸汽多方块核心增强：过热蒸汽加速、冷却仓支持、标准输出总线兼容（全部 @Inject，0 个 @Overwrite） | GT++ |
| 2 | [MTEHatchCustomFluidBaseMixin](#3-mtehatchcustomfluidbasemixin--流体仓蒸汽兼容) | `MTEHatchCustomFluidBase` | 流体仓蒸汽兼容 + 自动输入 | GT++ |
| 3 | [MTEHatchInputMixin](#4-mtehatchinputmixin--输入仓-4-状态切换) | `MTEHatchInput` | 输入仓 4 状态正交切换 + 自动输入 | GT5U |
| 4 | [MTEHatchInputBusMixin](#5-mtehatchinputbusmixin--输入总线-4-状态切换) | `MTEHatchInputBus` | 输入总线 4 状态切换 + Shift 排序/限制 + 自动输入 | GT5U |
| 5 | [MTEHatchSteamBusInputMixin](#6-蒸汽总线-mixin--自动输出修复) | `MTEHatchSteamBusInput` | 蒸汽输入总线启用自动输出（排除电路槽） | GT++ |
| 6 | [MTEHatchSteamBusOutputMixin](#6-蒸汽总线-mixin--自动输出修复) | `MTEHatchSteamBusOutput` | 蒸汽输出总线启用自动输出 | GT++ |
| 7 | [MTERockBreakerRecipeBuilderMixin](#7-mterockbreakerrecipebuildermixin--配方修正) | `MTERockBreaker$RockBreakerRecipe$Builder` | 荧石粉在地狱岩配方中不可消耗 | GT5U |
| 8 | [SteamHatchElementOutputBusMixin](#8-steamhatchelementoutputbusmixin--hatchelement-扩展) | `MTESteamMultiBlockBase$SteamHatchElement$2` | 扩展蒸汽输出仓 HatchElement 接受冷却仓；修复 NEI 投影 | GT++ |
| 9 | [CommonMetaTileEntityMixin](#9-commonmetatileentitymixin--统一自动输入调度) | `CommonMetaTileEntity` | 统一自动输入调度（IAutoInputHatch 接口分发） | GT5U |
| 10 | [BaseMetaTileEntityMixin](#10-basemetatileentitymixin--空手潜行右击除垢) | `BaseMetaTileEntity` | 空手潜行右击除垢（IShiftRightClickDecalcifiable 接口分发） | GT5U |
| 11 | [SteamMultiMachineBaseGTNLMixin](#11-gtnl-蒸汽机兼容-mixin) | `com.science.gtnl.common.machine.multiMachineBase.SteamMultiMachineBase` | GTNL 蒸汽机过热加速 + 冷却产物推送（@Pseudo 软兼容，配置开关门控） | GTNL |
| 12 | [StructureCheckerMixin](#12-structurecheckermixin--红石仓结构放行) | `gregtech.api.structure.StructureChecker` | 红石仓结构放行：任意多方块可装入 ≤4 个红石仓并施加底材，超限报结构错误 | GT5U |

> ℹ️ **说明：** 核心目标类 `MTESteamMultiBlockBase` 位于 GT++ 包（`gtPlusPlus.xmod.gregtech.api.metatileentity.implementations.base`），GTSR 的 7 台蒸汽多方块机器直接继承该类。GTNL 软兼容采用三层防护：① 核心机器逻辑全部使用 `@Inject`（HEAD cancellable）+ `gtsr$isGTNLMachine()` 守卫，GTNL 子类机器（覆写 `onRunningTick` 且不调用 super）自动走原生行为；② GTNL 专用 Mixin 使用 `@Pseudo` 注解，编译期跳过目标类存在性校验，目标类不存在时静默跳过；③ `GTSRMixinPlugin.shouldApplyMixin()` 在 GTNL 未加载时跳过 `mixin.gtnl` 包，与 `@Pseudo` 形成双重控制。

---

## 2. MTESteamMultiBaseMixin — 蒸汽多方块核心增强

这是 GTSR 最核心的 Mixin，向所有蒸汽多方块机器的基类 `MTESteamMultiBlockBase` 注入增强行为。影响所有 7 台继承该基类的蒸汽机器（SFD、CSB、VSP、LSF、AC、ATC、SDH）。本 Mixin **不使用任何 @Overwrite**（0 个），全部 14 个注入点均为 `@Inject`，且每个注入点都带 `gtsr$isGTNLMachine()` 守卫：GTNL 子类机器（或 `Config.gtnlEnhancement` 关闭时）直接走原生行为。

### 核心功能

#### 过热蒸汽 4 倍速

当任意输入仓含有过热蒸汽（`ic2superheatedsteam`）时：

- 蒸汽消耗量 **×4**
- 处理时间 **÷4**（即 4 倍速），在配方首个 tick 调整 `mMaxProgresstime`

**蒸汽消耗公式：** `aSteamVal = (-lEUt × 10000) / max(1000, mEfficiency)`

#### 冷却仓支持

新增两类冷却仓的冷却产物分配机制：

| 项 | 行为 |
|---|---|
| 过热蒸汽消耗 | 推入耐压蒸汽冷却仓（`MTEPressureSteamCoolingHatch`），1:1 比率 |
| 普通蒸汽消耗 | 累积至 `gtsr$accumulatedSteam`，每 160mB 蒸汽产出 1mB 冷却水，推入普通蒸汽冷却仓（`MTESteamCoolingHatch`） |

> ℹ️ **累积器机制：** 低功率机器单 tick 蒸汽消耗可能不足 160mB，直接计算会得 0。GTSR 使用 `gtsr$accumulatedSteam` 累积器跨 tick 保存余数，确保最终能产出冷却水。该值通过 NBT 持久化（键：`gtsr.accumulatedSteam`）。

#### 标准输出总线兼容

GT5U 中 `MTESteamMultiBlockBase` 的输出逻辑仅向 `mSteamOutputs`（蒸汽输出总线）输出，完全忽略 `mOutputBusses`（标准输出总线）。GTSR 通过 `@Inject` 在 `addOutputPartial` 方法 HEAD 拦截，改为：

1. 先尝试向 `mSteamOutputs` 输出（保持原行为）
2. 若未完全容纳，再向 `mOutputBusses` 输出（新增）

这样通过结构定义 `atLeast(OutputBus)` 添加的标准输出总线也能接收产物。

#### 双蒸汽类型消耗

`depleteInput()` 在 HEAD 拦截后（@Inject cancellable），请求消耗普通蒸汽时会同时检查过热蒸汽仓——过热蒸汽可替代普通蒸汽消耗（1:1 比率）。

#### 冷却仓与蒸汽总线双注册

`addToMachineList()` 在 HEAD 拦截后（@Inject cancellable，重写 GT++ 原生注册逻辑）：

- 识别 `MTEPressureSteamCoolingHatch` / `MTESteamCoolingHatch` 并加入对应列表，更新贴图为当前机器外壳材质
- `MTEHatchSteamBusInput` 同时注册到 `mSteamInputs` 和 `mInputBusses`（双列表）
- `MTEHatchSteamBusOutput` / `MTEHatchVoidBus` 同时注册到 `mSteamOutputs` 和 `mOutputBusses`（双列表）
- 所有 `MTEHatchCustomFluidBase`（含耐压蒸汽输入仓）注册到 `mSteamInputFluids`

### 注入方法一览（14 个 @Inject，0 个 @Overwrite）

| 方法 | 注入类型 | 说明 |
|---|---|---|
| `onRunningTick` | @Inject HEAD cancellable | 蒸汽消耗 + 过热加速（蒸汽 ×4 消耗、时间 ÷4）+ 冷却产物推送 |
| `addOutputPartial` | @Inject HEAD cancellable | 标准输出总线兼容 |
| `addToMachineList` | @Inject HEAD cancellable | 仓注册重写：冷却仓识别 + 蒸汽总线双注册 + ME 仓兼容 |
| `addSteamInputFluidHatch` | @Inject TAIL cancellable | 接受耐压蒸汽输入仓（GT++ 原方法会拒绝） |
| `addSteamBusOutput` | @Inject TAIL cancellable | 蒸汽输出总线双注册 + 冷却仓注册 |
| `clearHatches` | @Inject RETURN | 清除冷却仓列表与累积蒸汽 |
| `saveNBTData` | @Inject RETURN | 持久化 gtsr.accumulatedSteam |
| `loadNBTData` | @Inject RETURN | 读取 gtsr.accumulatedSteam |
| `getAllStoredInputs` | @Inject RETURN cancellable | 合并注入：标准输入仓并入配方输入收集 |
| `getStoredInputsForColor` | @Inject RETURN cancellable | 合并注入：按颜色过滤的标准输入仓并入 |
| `getOutputBusses` | @Inject RETURN cancellable | 合并注入：标准输出总线并入产物输出收集 |
| `getStoredFluidsForColor` | @Inject HEAD cancellable | 恢复 ME 输入仓流体在配方收集中的可见性（GT++ 覆写会丢弃 ME 仓） |
| `getAllSteamStacks` | @Inject HEAD cancellable | 遍历所有输入仓检测普通 + 过热蒸汽 |
| `depleteInput` | @Inject HEAD cancellable | 蒸汽/过热蒸汽双通道消耗 |

### 独有字段

| 字段 | 类型 | 用途 |
|---|---|---|
| `gtsr$mSteamCoolingHatches` | ArrayList&lt;MTESteamCoolingHatch&gt; | 普通蒸汽冷却仓列表 |
| `gtsr$mPressureCoolingHatches` | ArrayList&lt;MTEPressureSteamCoolingHatch&gt; | 耐压蒸汽冷却仓列表 |
| `gtsr$accumulatedSteam` | int | 累积蒸汽量（160:1 换算冷却水） |

---

## 3. MTEHatchCustomFluidBaseMixin — 流体仓蒸汽兼容

向 GT++ 的 `MTEHatchCustomFluidBase` 注入，影响所有继承该类的流体仓（含 GTSR 的耐压蒸汽输入仓 `MTEHatchPressureSteamInput`）。

### 核心功能

#### 蒸汽类型兼容输入

当流体仓被锁定为蒸汽类型时，**3 种基础蒸汽类型**（`steam` / `ic2steam` / `ic2superheatedsteam`）均可输入（致密/超临界等特殊蒸汽类型不在放宽范围内）。

> ℹ️ **原版问题：** GT++ 的 `isFluidInputAllowed()` 仅允许精确匹配锁定流体。例如锁定 `ic2steam` 的仓不接受 `steam` 或 `ic2superheatedsteam`。GTSR 在 HEAD 拦截并放宽至上述 3 种基础蒸汽类型。

#### 自动输入（2 状态切换）

该 Mixin 实现 `IAutoInputHatch` 接口，由 [CommonMetaTileEntityMixin](#9-commonmetatileentitymixin--统一自动输入调度) 统一调度。螺丝刀右键切换自动输入开关（开/关 2 状态）。

| 项 | 值 |
|---|---|
| 切换方式 | 螺丝刀右键（由 CommonMetaTileEntityMixin 拦截） |
| 自动输入速率 | 1000mB / 100tick（平均 200mB/s） |
| 抽取方向 | 正面（getFrontFacing()） |
| 抽取实现 | GTUtility.moveFluid（两阶段模拟-实抽） |
| NBT 持久化 | `gtsr$autoInput`（boolean） |

---

## 4. MTEHatchInputMixin — 输入仓 4 状态切换

向 GT5U 的 `MTEHatchInput` 注入，影响所有继承该类的输入仓（含 GTSR 蒸汽输入仓、枢纽输入仓、水枢纽输入仓，以及 GT5U 原版所有输入仓）。

### 4 状态正交切换

螺丝刀右键循环切换 4 个状态（输入过滤 × 自动输入）：

| 状态 | 输入过滤 | 自动输入 | 说明 |
|---|---|---|---|
| 0（默认） | 关 | 关 | 所有流体均可输入，无自动抽取 |
| 1 | 开 | 关 | 仅配方流体可输入，无自动抽取 |
| 2 | 关 | 开 | 所有流体均可输入，自动从正面抽取 |
| 3 | 开 | 开 | 仅配方流体可输入，自动从正面抽取 |

每次切换显示聊天消息：`输入过滤: 开/关  自动输入: 开/关`

### 自动输入参数

| 项 | 值 |
|---|---|
| 切换方式 | 螺丝刀右键（不区分 Shift） |
| 自动输入速率 | 1000mB / 100tick（平均 200mB/s） |
| 抽取方向 | 正面（getFrontFacing()） |
| 调度方式 | 实现 IAutoInputHatch，由 CommonMetaTileEntityMixin 统一调度 |
| NBT 持久化 | `gtsr$autoInput`（boolean） |

---

## 5. MTEHatchInputBusMixin — 输入总线 4 状态切换

向 GT5U 的 `MTEHatchInputBus` 注入，影响所有继承该类的输入总线（含 GT++ 蒸汽输入总线 `MTEHatchSteamBusInput`，以及 GT5U 原版所有输入总线）。

### 双模式切换

| 操作 | 触发方式 | 行为 |
|---|---|---|
| 4 状态正交切换 | 螺丝刀普通右键 | 循环切换 输入过滤 × 自动输入（同输入仓 4 状态） |
| 排序/限制模式 | 螺丝刀 Shift+右键 | 3 状态循环：排序开/限制开 → 排序关/限制开 → 排序关/限制关 |

> ⚠️ **警告：** Shift+螺丝刀右键保留 GT5U 原版 `MTEHatchInputBus` 的排序/限制模式切换，不被 4 状态切换覆盖。

### 自动输入参数

| 项 | 值 |
|---|---|
| 自动输入速率 | 1 组（64 个物品）/ 100tick（5 秒） |
| 抽取方向 | 正面（getFrontFacing()）相邻 IInventory |
| 传输逻辑 | 遍历来源槽位，调用 allowPutStack 检查，计算空间后插入 |
| 调度方式 | 直接注入 onPostTick(TAIL)（MTEHatchInputBus 覆写了 onPostTick 且不调用 super，统一调度对本类无效） |
| NBT 持久化 | `gtsr$autoInput`（boolean） |

---

## 6. 蒸汽总线 Mixin — 自动输出修复

两个 Mixin 分别修复 GT++ 蒸汽输入/输出总线的自动输出问题，使其与标准总线行为一致。

### MTEHatchSteamBusInputMixin

| 项 | 值 |
|---|---|
| 目标类 | `MTEHatchSteamBusInput`（GT++） |
| 注入方法 | `allowPullStack` @Overwrite |
| 原版问题 | 未覆写 allowPullStack，管道无法从蒸汽输入总线提取物品 |
| 修复后 | 允许从正面方向提取，排除电路槽位（getCircuitSlot()） |

### MTEHatchSteamBusOutputMixin

| 项 | 值 |
|---|---|
| 目标类 | `MTEHatchSteamBusOutput`（GT++） |
| 注入方法 | `pushOutputInventory` @Overwrite |
| 原版问题 | 返回 false，蒸汽输出总线无法自动将产物推入相邻容器 |
| 修复后 | 直接返回 true，与标准 MTEHatchOutputBus 行为一致 |

---

## 7. MTERockBreakerRecipeBuilderMixin — 配方修正

向 GT5U 岩石破碎机的配方构建器注入，使荧石粉在地狱岩配方（编程电路 6）中不可消耗。

### 核心逻辑

当 `inputItem()` 被调用且满足以下条件时，自动将 `consumed` 设为 `false`：

- `consumed` 参数为 `true`
- 输入物品与 `OrePrefixes.dust, Materials.Glowstone` 统一化后的物品匹配

> ✅ **双重效果：**
> - **运行时：** 配方处理不会消耗荧石粉
> - **NEI 显示：** 界面中荧石粉显示为不可消耗（无消耗标记）

---

## 8. SteamHatchElementOutputBusMixin — HatchElement 扩展

向 GT5U 的 `MTESteamMultiBlockBase$SteamHatchElement$2`（即 `OutputBus_Steam` 枚举值）注入，使冷却仓能被放置在蒸汽多方块机器的输出仓位置。

### 问题根源

GT5U 的 `OutputBus_Steam.mteClasses()` 仅返回 `MTEHatchSteamBusOutput.class`。StructureLib 的结构检测仅允许该列表中的仓类型通过。GTSR 的冷却仓（`MTESteamCoolingHatch` 继承自 `MTEHatchOutput`）无法匹配，导致冷却仓无法放置。

### 修复逻辑

| 方法 | 行为 |
|---|---|
| `mteClasses()` @Overwrite | 返回 `[MTEHatchSteamBusOutput.class, MTESteamCoolingHatch.class]`，使结构检测接受冷却仓 |
| `mteBlacklist()` 方法注入 | 返回 `[MTESteamCoolingHatch.class, MTEPressureSteamCoolingHatch.class]`，从 NEI 投影过滤器中排除冷却仓，避免 NEI 预览时冷却仓覆盖所有外壳位置 |

> ℹ️ **设计细节：** 使用 `MTESteamCoolingHatch.class` 而非 `MTEHatchOutput.class`，避免匹配所有流体输出仓，范围更精确。`MTEPressureSteamCoolingHatch` 继承自 `MTESteamCoolingHatch`，因此也被覆盖。

---

## 9. CommonMetaTileEntityMixin — 统一自动输入调度

向 GT5U 的 `CommonMetaTileEntity`（所有 MetaTileEntity 的基类）注入，为实现了 `IAutoInputHatch` 接口的仓提供统一的自动输入调度点。

### 统一调度方案

1. 定义 `IAutoInputHatch` 接口，所有支持自动输入的仓实现此接口
2. 在 `CommonMetaTileEntity.onPostTick` 尾部注入统一调度逻辑
3. 每次 tick 结束时，检查当前实体是否为 `IAutoInputHatch` 实例且 `gtsr$isAutoInput()` 为 true
4. 若是，调用 `gtsr$doAutoInput()` 执行自动输入

### 螺丝刀右键拦截（MTEHatchCustomFluidBase 专属）

由于 `MTEHatchCustomFluidBase` 没有原版螺丝刀右键行为，本 Mixin 在 HEAD 拦截 `onScrewdriverRightClick`，为其添加 2 状态自动输入切换（开/关）。

| 项 | 值 |
|---|---|
| 注入方法 1 | `onPostTick` @Inject TAIL — 统一自动输入调度 |
| 注入方法 2 | `onScrewdriverRightClick` @Inject HEAD cancellable — 为 MTEHatchCustomFluidBase 提供 2 状态切换 |
| 调度条件 | 服务端 + isAllowedToWork + IAutoInputHatch 实例 + gtsr$isAutoInput()=true |

> ℹ️ **例外：** `MTEHatchInputBus` 覆写了 `onPostTick` 且不调用 super，因此统一调度对本类无效。`MTEHatchInputBusMixin` 直接在本类注入 `onPostTick(TAIL)` 作为补充。`MTEHatchSteamBusInput` 继承 `MTEHatchInputBus` 的方法，同样由此补充修复。

---

## 10. BaseMetaTileEntityMixin — 空手潜行右击除垢

向 GT5U 的 `BaseMetaTileEntity`（所有 MTE 的方块实体基类）注入，为实现了 `IShiftRightClickDecalcifiable` 接口的机器提供空手潜行右击的除垢入口。

| 项 | 值 |
|---|---|
| 目标类 | `BaseMetaTileEntity`（GT5U） |
| 注入方法 | `onRightclick` @Inject HEAD cancellable |
| 触发条件 | 服务端 + 空手（heldItem == null）+ 潜行 + 目标 MTE 实现 `IShiftRightClickDecalcifiable` |
| 行为 | 调用 `decalcifiable.onShiftRightClick(...)`，返回 true 时取消默认行为并返回 true |
| 接口 | `com.miaokatze.gtsr.api.IShiftRightClickDecalcifiable` |

> ℹ️ **当前实现类：** `MTELargeGeothermalSteamBoiler`（LGB）、`MTELargeSolarOverpressureArray`（LSOA）。该 Mixin 提供通用分发入口，后续机器只需实现接口即可获得除垢交互。

---

## 11. GTNL 蒸汽机兼容 Mixin — SteamMultiMachineBaseGTNLMixin

向 GTNL 的蒸汽机基类 `com.science.gtnl.common.machine.multiMachineBase.SteamMultiMachineBase` 注入，使 GTNL 蒸汽机器在开启配置时获得与 GTSR 蒸汽机器一致的过热加速与冷却产物推送。

| 项 | 值 |
|---|---|
| 目标类 | `com.science.gtnl.common.machine.multiMachineBase.SteamMultiMachineBase`（GTNL） |
| 注解 | `@Pseudo` + `@Mixin(targets=..., remap=false)` |
| 注入方法 | `onRunningTick` @Inject HEAD cancellable |
| 配置开关 | `Config.gtnlEnhancement`（默认关闭；关闭时方法体直接 return，Mixin 完全沉默，GTNL 走原生行为） |
| 增强内容 | 过热蒸汽 4 倍消耗 + 4 倍速（`aSteamVal *= 4`、配方首 tick `mMaxProgresstime /= 4`）+ 冷却舱室产物推送（经 `ICoolingHatchHolder` 接口访问父类注入字段） |
| 加载控制 | `GTSRMixinPlugin.shouldApplyMixin()` 探测 `com.science.gtnl.ScienceNotLeisure` 类，GTNL 未加载时跳过本 Mixin |

> ℹ️ **设计动机：** GTNL 的 `SteamMultiMachineBase` 覆写了 `onRunningTick` 且不调用 super，Java 虚方法分派使父类 Mixin（注入 `MTESteamMultiBlockBase.onRunningTick` HEAD）对 GTNL 机器不触发。本 Mixin 直接注入 GTNL 子类 `onRunningTick` HEAD，在开关开启时 cancel 原方法体走 GTSR 增强逻辑。GTNL 是可选依赖，不引入编译依赖；`@Pseudo` 与 `GTSRMixinPlugin` 构成双重控制（GTNL 为编译期依赖时 GT5U API 与 beta-1/beta-2 存在冲突风险）。

---

## 12. StructureCheckerMixin — 红石仓结构放行

向 GT5U 的 `gregtech.api.structure.StructureChecker`（多方块结构校验器）注入，使 GTSR 红石仓（`MTEGTSRRedstoneHatch`）可以装入任意多方块机器的任意结构位并输出红石信号。本 Mixin 无条件加载（非 GTNL 条件 Mixin），对所有走 GT 结构校验的多方块机器生效。

| 项 | 值 |
|---|---|
| 目标类 | `gregtech.api.structure.StructureChecker`（GT5U） |
| 注入方法 | `visit` @Inject HEAD cancellable（1 个 @Inject，0 个 @Overwrite） |
| 放行逻辑 | 结构校验访问到红石仓所在位置时直接放行（返回 true，红石仓替换该位的结构方块），并把控制器元实体注册给红石仓（setController），供其读取机器词条/GT 标准键并输出红石信号 |
| 数量上限 | 同一轮结构校验最多放行 4 个红石仓；第 5 个起该位置校验失败（visit 返回 false 并终止遍历，结构不成立），并向结构错误列表写入超限位置与提示文案 |
| 底材施加 | 优先经控制器 `IGTSRHatchCasingProvider` 解析机壳贴图，否则从结构元素的期望方块提取 casing 贴图应用到红石仓；解析失败仅保持当前底材，不否决结构 |
| 失败回滚 | 任一结构位置校验失败时，统一解除本轮已绑定红石仓的控制器绑定，避免失败结构继续输出信号 |

---

## 13. 附录

### 源码位置

| 项 | 位置 |
|---|---|
| Mixin 源码目录 | `src/main/java/com/miaokatze/gtsr/mixin/`（含 `mixin/gtnl/` 子包） |
| 配置文件 | `src/main/resources/mixins.gtsr.json` |
| Refmap | `mixins.gtsr.refmap.json`（运行时方法/字段映射） |
| Mixin 插件 | `src/main/java/com/miaokatze/gtsr/mixin/GTSRMixinPlugin.java`（GTNL 加载探测） |
| IAutoInputHatch 接口 | `src/main/java/com/miaokatze/gtsr/api/IAutoInputHatch.java` |
| IShiftRightClickDecalcifiable 接口 | `src/main/java/com/miaokatze/gtsr/api/IShiftRightClickDecalcifiable.java` |

### mixins.gtsr.json 配置

```json
{
  "required": true,
  "minVersion": "0.8.5-GTNH",
  "package": "com.miaokatze.gtsr.mixin",
  "target": "@env(DEFAULT)",
  "compatibilityLevel": "JAVA_8",
  "refmap": "mixins.gtsr.refmap.json",
  "mixins": [
    "MTESteamMultiBaseMixin",
    "MTEHatchCustomFluidBaseMixin",
    "MTEHatchSteamBusInputMixin",
    "MTEHatchSteamBusOutputMixin",
    "MTERockBreakerRecipeBuilderMixin",
    "MTEHatchInputMixin",
    "MTEHatchInputBusMixin",
    "CommonMetaTileEntityMixin",
    "SteamHatchElementOutputBusMixin",
    "StructureCheckerMixin",
    "BaseMetaTileEntityMixin",
    "gtnl/SteamMultiMachineBaseGTNLMixin"
  ],
  "client": [],
  "server": []
}
```

### 注入方式统计

| 注入方式 | 数量 | 涉及 Mixin |
|---|---|---|
| @Overwrite | 6 | MTEHatchInputMixin(1), MTEHatchInputBusMixin(1), MTEHatchSteamBusInputMixin(1), MTEHatchSteamBusOutputMixin(1), MTERockBreakerRecipeBuilderMixin(1), SteamHatchElementOutputBusMixin(1) |
| 普通方法注入 | 1 | SteamHatchElementOutputBusMixin(mteBlacklist) |
| @Inject | 27 | MTESteamMultiBaseMixin(14), MTEHatchCustomFluidBaseMixin(3), MTEHatchInputMixin(2), MTEHatchInputBusMixin(3), CommonMetaTileEntityMixin(2), BaseMetaTileEntityMixin(1), gtnl/SteamMultiMachineBaseGTNLMixin(1), StructureCheckerMixin(1) |

### 相关页面

> ℹ️ **相关页面：** 有关 GTSR 的 Hub-Node 跨区块传输系统，参阅 [Hub-Node 系统](Hub-System_CN)；有关配方系统，参阅 [配方系统](Recipes_CN)。

---

> 基础蒸汽说明历史核对：v1.20.8；现行注入列表于 v1.20.98 文档更新中核对。

[返回首页](Home) | [English](Mixin-Mechanics_EN)
