# 形式化 / 性质验证选型

## R — 原文
> "we now use TLA+ to do some model checking of major user flows such as notifications across multiple devices and platforms. We use Lean as well for proving certain algorithms."
> —— 第4章 [10:50-11:33]；幻灯片 Formal verification [10:56]

## I — 解读
按「跑一遍 app 回答不了什么」选型：问题是多设备/多平台的状态空间组合 → TLA+ 建模状态机、查规则在所有状态是否成立；问题是单个算法的性质 → Lean 写证明、逐步查逻辑；问题是 UI 使用中应恒成立的性质 → Bombadil 做 property-based UI 测试。三者是补充层，不是替代 runtime verification，更不是银弹；作者自述仍在实验、已有早期成果（发现了不少 bug）。

## A1 — 原书案例
作者团队（firsthand）：TLA+ 用于跨设备跨平台通知的模型检查；Lean 用于自研虚拟化库、查 flicker/jitter；Bombadil 已抓到若干 UI bug。各自具体 bug 数原书未分别给出。

## A2 — 触发
**适用场景**
- 流程状态组合太多、测不过来
- 算法性质想证明而不只是测试
- 纠结要不要上形式化验证

**语言信号**：形式化验证 / TLA+ / Lean / property-based / model checking / 跑一遍测不出来

**与相邻能力的区分（定稿，阶段 3）**：与 V07 区分：集成 UI 的真实行为永远归 V07 看，本卡的证明不替代它。与 V13 区分：本卡是三种深度验证技术的选型，V13 是全生命周期测试清单。

## E — 执行
**输入契约**：必需：待验证的问题描述、它属于状态空间/算法性质/UI 性质哪一类、现有 runtime verification 是否已就位。分类不清时先按 E 步骤的问题三分法归类。

**步骤**
1. 三分归类问题——完成标准：问题被明确归入状态空间/算法性质/UI 性质之一
2. 按类选工具（TLA+/Lean/Bombadil）并写明它回答什么、回答不了什么——完成标准：边界句随方案一起交付
3. 小范围试点并记录发现——完成标准：有实际发现或明确的零发现记录，不宣称成熟流程
4. 与 runtime verification 对照——完成标准：集成行为仍有运行证据覆盖

**输出契约**：输出：选型结论（工具｜回答的问题｜不回答的问题）+ 试点记录。

## B — 边界
不要用于：把形式化验证当银弹或唯一验证手段；证明通过 ≠ 功能正确（Lean 证明的是算法性质，集成 UI 行为仍靠运行应用）；作者明言仍在实验，交付时必须带此限定。

## 相关能力
- `runtime-verification-setup` — 组合：证明不替代运行验证，两者分工见各自 B 段
- `lifecycle-testing-selection` — 组合：本卡是深度技术选型，V13 是全阶段清单
