# 倒金字塔投资优先级

## R — 原文
> "The first two layers are deterministic... you can use both of these layers together to constrain what agents can do and force them to do the right thing by default."
> —— 第1章 [02:10-02:30]；幻灯片 The Poteto pyramid [02:07]

## I — 解读
工程时间先投能一次性固化进代码的层：codebase（API/架构/重构）与 static analysis（lint/类型/编译器/测试/CI）。其次 verification，再次 prose（rules/skills/AGENTS.md），最后才是 human review。判据不是哪层更严格，而是决策能否写进代码后对每个改动自动生效、且结果确定性可复现。塔尖的人工 review 最贵，因为每次都要重新判断。

## A1 — 原书案例
作者团队的实践（firsthand）：lint 规则随纠正累积从 7 条涨到 167 条（见 V02 证据），code review 可审的东西越来越少，最终 agent 可自己 merge 大部分 PR。结果原书有述；各层投入比例未说明。

## A2 — 触发
**适用场景**
- 团队准备给 agent 提效、讨论先做什么
- 纠结要不要多写 rules / 多招 reviewer
- 预算有限、必须排工程投入顺序

**语言信号**：先投什么 / 工程时间花在哪 / 加规则还是加检查 / where should we spend engineering time / investment priority

**与相邻能力的区分（定稿，阶段 3）**：与 V14 区分：本卡回答投哪层；V14 先诊断现在处于低/高信任哪一环。与 V02 区分：本卡是组合层面的排序，V02 是单条纠正的处置。

## E — 执行
**输入契约**：必需：当前各层现状（已有 lint/类型/验证/rules/review 方式）、待投入的候选事项清单。缺失时先问现状，不凭空排序。

**步骤**
1. 逐项把候选事项按两判据分类（能否一次性固化 / 是否确定性可复现）——完成标准：每项有明确层归属和依据
2. 按 codebase > static analysis > verification > prose > human review 排序——完成标准：输出带顺序的清单
3. 对排在 prose/human review 的事项逐个追问能否下沉一层——完成标准：每项给出下沉方案或保留理由

**输出契约**：输出：分层排序表（事项｜层｜判据依据｜下沉方案）。完成标准：没有任何事项只写「加强 review」而不说明为何不能固化。

## B — 边界
不要用于：单条具体纠正的处置（用 V02）；作者未给各层投入比例，不得编造百分比；trust 无量化定义，不得用本卡给信任打分。

## 相关能力
- `trust-loop-diagnosis` — 组合：V14 是本卡的诊断前置，先定位循环再排序
- `correction-to-deterministic-check` — 组合：本卡定层级排序，V02 执行单条纠正的下沉
