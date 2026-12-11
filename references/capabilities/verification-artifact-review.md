# 验证产物 Review 与意图核对

## R — 原文
> "our code review process has now really shrunk into looking at verification artifacts instead. So things like videos, screenshots, diagrams, formal verification."
> —— 第4章 [09:52-10:02]；第5章 [12:54-13:20]

## I — 解读
当代码检查已承担大部分把关，review 的对象从 diff 换成变更产生的证据：视频看交互展开、截图看结果状态、图表看状态迁移、形式化结果看性质。另用 statechart 把「一个动作能通向哪些状态」画出来，与截图/视频对照，让「agent 理解错了用户想要的行为」这种原本没法讨论的假设变成可指认的 transition。人仍要偶尔读代码，但读的是范本（仓库在教下一个 agent 什么），不是逐行 diff。

## A1 — 原书案例
作者团队（firsthand）：review 已收缩为看验证产物；作者自认边界——通过的检查回答不了「agent 是否理解了用户想要哪个行为」，statechart 只是让该问题可讨论。未给出 review 时长前后对比。

## A2 — 触发
**适用场景**
- PR 太多、逐行读 diff 审不过来
- 检查全绿但行为不是用户想要的
- 想改革团队的 review 方式

**语言信号**：怎么审这么多 PR / 看截图审 / verification artifacts / statechart / 意图不对

**与相邻能力的区分（定稿，阶段 3）**：与 V07 区分：没有验证产物时先回 V07 搭建，不要用本卡空审。与 V01 区分：本卡是 review 形态，V01 是投入排序。

## E — 执行
**输入契约**：必需：改动对应的验证产物（视频/截图/图表/形式化结果至少其一）、需求原文。缺产物时退回 V07，不凭 diff 脑补行为。

**步骤**
1. 收集产物并与需求逐项对齐——完成标准：需求每条都有对应证据或明确缺证
2. 用 statechart 对照状态迁移——完成标准：意图偏差能指认到具体 transition，或明确无偏差
3. 给出结论：接受 / 退回（注明退回的是行为还是证据不足）——完成标准：结论可追溯到产物
4. 抽查留下的代码范本——完成标准：确认新代码不会成为坏范本，或转 V03

**输出契约**：输出：review 结论 + 证据对齐表 + 意图偏差指认（如有）。

## B — 边界
不要用于：把「看产物」执行成从此不读代码；不要用 CI 绿灯/覆盖率冒充验证产物；证据是否充分原书无判据，缺证时只能判「证据不足」不得判「行为正确」。

## 相关能力
- `runtime-verification-setup` — 依赖：没有 V07 产出的验证产物，本卡无从审起
- `quality-metrics-combination` — 组合：单次 review 看产物，长期质量看 V11 的三类指标
