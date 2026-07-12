# 版本历史

本页记录 GTSR 模组从初创到当前版本的完整演进历史，包括各版本的新增功能、修改内容与 Bug 修复。

> ℹ️ **数据声明：** 本页数据提取自 `plan/sum/07_sum_version_history.md`，并与 README.md 的兼容性表核对。当前稳定版本为 **v1.7.15**。

## 目录

1. [版本总览](#1-版本总览)
2. [创始期（v0.0.1 ~ v0.0.7）](#2-创始期v001--v007)
3. [扩展期（v0.0.8 ~ v0.0.16）](#3-扩展期v008--v0016)
4. [熔炉期（v0.1.0 ~ v0.1.7）](#4-熔炉期v010--v017)
5. [重构期（v0.2.0 ~ v0.7.0）](#5-重构期v020--v070)
6. [1.0 期（v1.0.0 ~ v1.0.13）](#6-10-期v100--v1013)
7. [1.1 期（v1.1.0 ~ v1.1.7）](#7-11-期v110--v117)
8. [1.2 期（v1.2.0 ~ v1.2.5）](#8-12-期v120--v125)
9. [1.7 期（v1.7.10 ~ v1.7.15）](#9-17-期v1710--v1715)
10. [升级指南](#10-升级指南)

---

## 1. 版本总览

### 当前稳定版本

| 项目 | 值 |
|---|---|
| 当前版本 | v1.7.15 |
| 发布日期 | 2026-07-10 |
| 对应 GTNH | 2.9.0 beta-2（GT5U 5.09.54.20） |
| MODID | `gtsr` |

### 兼容性表

| GTNH 版本 | GTSR 版本 | 维护状态 |
|---|---|---|
| 2.9.0 beta-2 | 1.7.15+ | ✔️ 维护中 |
| 2.9.0 beta-1 | 1.7.1+ | ❌ 已停止 |
| 2.8.4 | 1.6.0 | ❌ 已停止 |

### 版本阶段总览

| 阶段 | 版本范围 | 日期范围 | 核心主题 |
|---|---|---|---|
| 创始期 | v0.0.1 ~ v0.0.7 | 05-03 ~ 05-04 | 缓存节点 + 枢纽阵列 + 蒸汽流体钻 |
| 扩展期 | v0.0.8 ~ v0.0.16 | 05-05 ~ 05-11 | Mixin 体系 + 冷却仓 + 太阳能 + 纹理修复 |
| 熔炉期 | v0.1.0 ~ v0.1.7 | 05-12 ~ 05-14 | 大型蒸汽熔炉 + 地热锅炉 + 枢纽绑定 |
| 重构期 | v0.2.0 ~ v0.7.0 | 05-19 ~ 05-22 | 注册重构 + 翻译系统 + Tooltip 双轨 + GUI |
| 1.0 期 | v1.0.0 ~ v1.0.13 | 05-26 ~ 05-28 | 7 台新机器 + 配方系统 + 仓室体系 |
| 1.1 期 | v1.1.0 ~ v1.1.7 | 05-28 ~ 05-30 | Tooltip/GUI 全面重做 + 缓存节点重构 |
| 1.2 期 | v1.2.0 ~ v1.2.5 | 05-31 ~ | 奇点消耗 + 参数修正 + 文档总结 |
| 1.7 期 | v1.7.10 ~ v1.7.15 | 06 ~ 07 | NEI 修复 + GTNH beta-2 适配 + 防爆玻璃修复 |

---

## 2. 创始期（v0.0.1 ~ v0.0.7）

### v0.0.1 — 蒸汽缓存节点初始实现

- **新增：** MTESteamCacheNode，16M 容量，1M L/s 输出
- **继承：** MTEDigitalTankBase（非 MTESuperTank，免疫携带惩罚）
- **蒸汽过滤：** isFluidInputAllowed() + fill() 双重过滤
- **关键决策：** 继承 MTEDigitalTankBase 而非 MTESuperTank

### v0.0.2 — 注册系统重构

- GTSGUItemList 枚举重构
- MetaTileEntityID 调整
- 翻译键统一 `gt.blockmachines.gtsgu.*.name`

### v0.0.3 — 加固蒸汽缓存节点

- **新增：** MTEReinforcedSteamCacheNode，64M 容量，钢制外壳
- 接受所有蒸汽类型（原计划仅过热蒸汽，改为灵活设计）

### v0.0.4 — 蒸汽枢纽阵列初始实现

- **新增：** MTESteamHubArray 多方块机器
- MTESteamHubInputHatch / MTESteamHubOutputHatch / 存储单元
- 可堆叠结构（1~13 层），理论最大容量 19.2B L

### v0.0.5 — 多方块结构修复

- **关键修复：** 'S' 元素从 `.build()` 改为 `.buildAndChain(casing)`，解决结构识别失败
- 四片段结构定义模式（base/stack/stackHint/topHint）
- 控制器位置修正
- NEI 可变高度显示

### v0.0.6 — 无 UI 委托仓与功能优化

- 输入/输出仓 fill()/drain() 委托给控制器
- 自动输出 2M L/s
- 覆写 shouldDisplayCheckRecipeResult() 隐藏 "No valid recipe"
- 翻译系统完善

### v0.0.7 — 蒸汽流体钻机

- **新增：** MTESteamFluidDrill，3×3×3 结构
- 双等级：青铜(200~2000L/s 水) / 钢(10~1000L/s 蒸馏水)
- 效率递增机制

---

## 3. 扩展期（v0.0.8 ~ v0.0.16）

### v0.0.8 — Mixin 体系 + 钻探机 + 耐压仓

- **新增 Mixin：** MTESteamMultiBaseMixin（@Overwrite getAllSteamStacks/depleteInput/onRunningTick）
- **过热蒸汽机制：** 消耗×4，时间÷4
- **新增机器：** MTECrustSteamBorer（青铜虚空采矿）+ MTEVoidCrustSteamBorer（钢级跨维度）
- **新增仓室：** MTEHatchPressureSteamInput（512K 容量）
- VoidMinerUtilityShim（反射兼容）

### v0.0.10 — 效率与蒸汽消耗修复

- **Bug 修复：** getMaxEfficiency 必须返回 10000（原为 0 导致 10 倍蒸汽消耗）
- lEUt 单位是 L/tick 非 L/s
- ofBlocksTiered Casing 等级检测

### v0.0.11 — 大型蒸汽熔炉 + 蒸汽总线 Mixin

- **新增机器：** MTELargeSteamFurnace，3×3×4，Bronze/Steel 双级，furnaceRecipes
- **新增 Mixin：** MTEHatchSteamBusOutputMixin（启用自动输出）
- **新增 Mixin：** MTEHatchSteamBusInputMixin（启用管道抽取）
- **关键教训：** transpose 是 [y][z]；@Shadow final 死锁；setAndRegister 自动 addItemToTab

### v0.0.12 — 太阳能超压阵列基础框架

- **新增机器：** MTELargeSolarOverpressureArray（735 行）
- **新增仓室：** MTESteamOutputHatchGeneric（8K）+ MTEPressureSteamOutputHatch（1024K）
- 三版本等级检测（Bronze/Steel/Nickel）
- 热量系统 + 钙化机制

### v0.0.13 — 太阳能增幅器差异化

- HP Solar Panel → +200%（上限 300%）
- 普通锅炉 → +100%（上限 200%）
- 输出仓纹理第一次尝试（失败）

### v0.0.14 — 控制器工作纹理修复

- getTexture() 使用 mIsHeating 状态决定覆盖纹理
- onValueUpdate()/getUpdateData() 同步 mIsHeating

### v0.0.15 — 输出仓纹理尝试（失败，回退）

- 在构造器中调用 updateTexture() 导致注册崩溃
- **教训：** 永远不要在构造器中触发 GT5U 内部状态更新方法

### v0.0.16 — 输出仓纹理最终修复

- Java 反射直接设置 MTEHatch 私有字段 texturePage/textureIndex
- 绕过 updateTexture() 副作用
- **关键发现：** MTEHatch.getTexture() 双分支逻辑

---

## 4. 熔炉期（v0.1.0 ~ v0.1.7）

### v0.1.1 — 地热锅炉优化 + 太阳能 i18n

- 蒸汽输出格式改为整数显示
- 太阳能阵列 GUI/tooltip 完全翻译（33 个新 lang 条目）
- 过热芯片仅 Tier 2 可用
- 仓口自动更新 casing 纹理

### v0.1.4 — 冷却仓 fill 链修复 + 跨 tick 水累积

- pushCoolingSteam 使用多态 canStoreFluid 替代 super.fill
- gtsr$accumulatedSteam 累积器（低功率机器蒸汽/160=0 问题）
- NBT 持久化 accumulatedSteam
- GT 蒸馏水替代普通水
- 自动输出速率修正

### v0.1.5 ~ v0.1.7 — 枢纽绑定系统

- IHubArray 接口定义
- MTEFilteredCacheNode 抽象基类（继承 MTEDigitalTankBase）
- 3 个 CacheNode 实现
- 枢纽-节点绑定/解绑/模式切换
- 芯片门控 + 调试功能
- GUI 改进（芯片分显、白色统一字体）

---

## 5. 重构期（v0.2.0 ~ v0.7.0）

### v0.2.0 — 注册系统重构

- GTSRItemList 枚举统一索引
- MachineLoader 分组注册
- ItemLoader 物品注册

### v0.3.0 — 翻译系统重构

- 统一翻译键命名规范 `gtsr.tooltip.*` / `gtsr.gui.*` / `gtsr.binding.*`
- zh_CN.lang / en_US.lang 双语同步

### v0.4.0 — Tooltip 双轨架构

- createTooltip()（多方块机器）+ addAdditionalTooltipInformation()（单方块）
- addStructureHint() 运行提示
- 颜色规范（AQUA/YELLOW/GOLD/GREEN/RED/GRAY）

### v0.5.0 ~ v0.7.0 — GUI 系统

- drawTexts() + FakeSyncWidget 实时数据同步
- DoubleSyncer/IntegerSyncer/LongSyncer
- ModularUI 节点 GUI
- 太阳能除钙按钮

---

## 6. 1.0 期（v1.0.0 ~ v1.0.13）

### v1.0.0 — 7 台新机器

- **新增机器：** MTELargeCokeOven（大型焦炉）
- **新增机器：** MTESiemensMartinFurnace（平炉）
- **新增机器：** MTELargeGeothermalSteamBoiler（地热锅炉）
- **新增机器：** MTEMegaSteamTurbineArray（巨型蒸汽轮机阵列）
- **新增机器：** MTEAirCompressor（空气压缩机）
- **新增机器：** MTEAtmosphericCentrifuge（大气离心机）
- **新增机器：** MTEGearSteamCompressor（齿轮蒸汽压缩机）

### v1.0.4 ~ v1.0.6 — 仓室体系完善

- MTESteamInputHatch（8K）
- MTESteamOutputHatch（128K）
- MTESteamCoolingHatch（64K）
- MTEPressureSteamCoolingHatch（1024K）
- Hub 专用仓室（4 种）

### v1.0.8 ~ v1.0.10 — 配方系统

- GTSRRecipeLoader 完整配方注册
- 6 个 RecipeMap 定义
- 芯片/催化剂/节点/仓室配方
- 空值安全机制

### v1.0.13 — 制氨工厂

- **新增机器：** MTEAmmoniaPlant
- 7 种催化剂（Nickel→Quantum）
- 双燃料预热机制

---

## 7. 1.1 期（v1.1.0 ~ v1.1.7）

### v1.1.0 — Tooltip/GUI 全面重做

- 所有 19 台机器的 createTooltip() 重写
- drawTexts() + FakeSyncWidget 统一
- 80+ 翻译键规范化
- 品牌尾缀 GT-Steam-Reborn

### v1.1.7 — 缓存节点重构 + 奇点钻井枢纽

- MTERemoteWorkerNode 抽象基类
- **新增节点：** MTESingularityMinerNode + MTESingularityDrillingNode
- **新增机器：** MTESingularityDrillingHub
- 远程工作节点 GUI（状态+深度+基岩标记）
- **新增机器：** MTEWaterHubArray + MTEWaterCacheNode（水枢纽阵列）

---

## 8. 1.2 期（v1.2.0 ~ v1.2.5）

### v1.2.0 — 蒸汽奇点压缩机

- **新增机器：** MTESteamSingularityCompressor
- 热量累积机制（0.02%/配方，100% 产出奇点）
- 停机衰减（1200tick 后 0.1%/tick）
- NEI 伪配方（600M 蒸汽）

### v1.2.1 ~ v1.2.2 — 奇点消耗绑定

- 3 个枢纽的 onRightclick() 添加奇点消耗逻辑
- NBT `gtsr.singularity_consumed` 持久标记
- 5 个节点 tooltip 添加奇点消耗提示
- 3 个枢纽 tooltip 添加 hub_singularity_cost
- 翻译键: singularity_cost / hub_singularity_cost / no_singularity

### v1.2.3 ~ v1.2.4 — 参数修正

- 蒸汽输入仓容量: 128K → 8K
- 蒸汽输出仓容量: 128K → 8K，输出速率: 6400L/t → 400L/t
- 蒸汽冷却仓输出速率: 4800L/t → 3200L/t
- 蒸汽输入仓 GUI 修复: onRightclick 返回 super

### v1.2.5 — NEI/Tooltip 修正

- 蒸汽奇点压缩机 NEI 伪配方蒸汽量: 64000 → 600,000,000
- 3 台机器去除"(青铜)"NEI 后缀: getOverclockDescriber() 返回 null
  - MTEAirCompressor
  - MTEAtmosphericCentrifuge
  - MTESteamSingularityCompressor

---

## 9. 1.7 期（v1.7.10 ~ v1.7.15）

### v1.7.10 — NEI 结构显示统一修复（第一批）

- 为 GTSRHatchElement 枚举新增 mteBlacklist()，排除特定仓室类
- 新增 SteamCoolingHatch、PressureSteamCoolingHatch、PressureSteamInputHatch 三个枚举常量
- 为多台机器引入本地 IHatchElement 枚举，替换裸 .hatchClass(...)
- 删除冗余的蒸汽输出总线 .hatchClass(MTEHatchSteamBusOutput.class) adder

### v1.7.11 — NEI 结构显示统一修复（第二批/收尾）

- 将剩余所有使用 .hatchIds(...) 的压力蒸汽输入 adder 替换为 .atLeast(GTSRHatchElement.PressureSteamInputHatch)
- 涉及 9 台机器：MTESteamSingularityCompressor、MTECrustSteamBorer、MTEVoidCrustSteamBorer、MTESingularityDrillingHub、MTEAirCompressor、MTEAtmosphericCentrifuge、MTESteamFluidDrill、MTELargeSteamFurnace、MTEVeinSteamPyrolyzer
- 将 MTESteamHubArray/MTEWaterHubArray 的 'A'/'C' 位从 buildAndChain(casing) 改为 ofChain(hatchAdder.build(), casing)

### v1.7.12 — NEI 结构显示 casing-first 统一修复

- **根因再确认：** HatchElementBuilder.build() 的 spawnHint() 无条件返回 true 并绘制 hint 粒子，不读取 mteBlacklist()
- 将全项目 20 台多方块机器中所有 ofChain(hatch..., casing) 统一改为 ofChain(casing, hatch...)
- 注释统一为 "casing-first: NEI 投影优先渲染外壳"
- v1.7.10~v1.7.11 引入的本地 IHatchElement 枚举与 mteBlacklist() 保留

### v1.7.13 — GTNH 2.9.0 beta-2 适配 + 主世界维度 Bug 修复

- **GTNH 2.9.0 beta-2 适配：** GT5U 从 5.09.52.594 升级到 5.09.54.20
- **glow overlay 兼容补齐：** 为 9 台蒸汽多方块机器新增 getActiveGlowOverlay()/getInactiveGlowOverlay() 覆写，返回 null
- **Mixin 注入目标兼容性核查：** 9 个 Mixin 类的注入目标在 beta-2 中路径与签名均未变更
- **主世界维度 Bug 修复：** MTEFilteredCacheNode 与 MTERemoteWorkerNode 使用 mHubDim==0 作为"未绑定"哨兵，与主世界 dim=0 冲突。新增独立布尔字段 mBound 判断绑定状态
- **依赖升级：** GT5U 5.09.54.20、AE2 rv3-beta-997、ModularUI2 2.3.79、GTNHLib 0.11.23、StructureLib 1.4.42、NEI 2.8.110

### v1.7.14 — 创造物品栏崩溃修复（beta-2 glow overlay 回归 Bug）

- **崩溃根因：** v1.7.13 为 9 台机器补齐 glow overlay 返回 null，但 beta-2 的 createTextureWithCasing 不检查 null，导致 GTTextureBuilder.build() 抛出 IllegalStateException
- **修复方案：** 将 9 台机器的 getActiveGlowOverlay()/getInactiveGlowOverlay() 返回值从 null 改为 Textures.BlockIcons.VOID
- VOID 使用 InvisibleIcon，渲染器跳过发光层，视觉等价但避免崩溃
- 符合 GT5U 官方模式（GTOptionalBlockIconContainer 也用 InvisibleIcon 作回退）

### v1.7.15 — 防爆玻璃结构校验失败修复（beta-2 适配）

- **Bug 现象：** GTSR 所有机器在结构中无法识别"防爆玻璃"
- **根因：** beta-2 下 IC2 已移除 blockAlloyGlass 注册，Postea 把存档玻璃转为 GT5U sBlockGlass1 meta 10；GTSR 用 findBlock("IC2","blockAlloyGlass") 拿到 null/无效实例
- **修复方案：** 将 5 个机器 6 处防爆玻璃引用从 IC2 blockAlloyGlass 切换为 GT5U GregTechAPI.sBlockGlass1（meta 10 = ReinforcedGlass）
- 涉及 5 个文件：MTEAtmosphericCentrifuge、MTEGearSteamCompressor、MTESingularityDrillingHub、MTESteamSingularityCompressor、MTELargeSolarOverpressureArray
- **关键细节：** MTELargeSolarOverpressureArray.getGlassTier 判定增加 && meta==10 限定
- 旧存档兼容：Postea 已把旧 IC2 玻璃物理替换，本次修复使校验逻辑与存档实际方块对齐

---

## 10. 升级指南

### 从 v1.7.14 升级到 v1.7.15

> ✅ **无缝升级：** v1.7.15 仅修复防爆玻璃结构校验问题，旧存档自动兼容（Postea 已转换存档方块）。直接替换 jar 文件即可。

### 从 v1.7.12 升级到 v1.7.13+（GTNH beta-1 → beta-2）

> ⚠️ **警告：重要** 此版本需要同时升级 GTNH 整合包到 2.9.0 beta-2。GTSR v1.7.13+ 不兼容 beta-1。
>
> - GT5U 从 5.09.52.594 升级到 5.09.54.20
> - 主世界枢纽节点绑定状态修复：旧存档通过 hasKey("gtsr.hubPos") 推断兼容
> - 9 台蒸汽多方块机器 glow overlay 改为返回 VOID（v1.7.14 修复崩溃）

### 从 v1.6.x 升级到 v1.7.x

> ⚠️ **警告：GTNH 版本要求** v1.7.x 需要 GTNH 2.9.0 beta-1 或更高版本。v1.6.0 仅兼容 GTNH 2.8.4。

### 从 v1.2.x 升级到 v1.7.x

> ℹ️ **注意：**
>
> - 蒸汽输入仓容量已从 128K 调整为 8K（v1.2.4），升级后已有存档的仓室容量会变化
> - 蒸汽输出仓容量已从 128K 调整为 8K，输出速率从 6400L/t 调整为 400L/t
> - NEI 显示修复：部分机器去除"(青铜)"后缀
> - 奇点消耗绑定系统（v1.2.1+）：绑定节点时消耗奇点，已绑定节点不受影响
