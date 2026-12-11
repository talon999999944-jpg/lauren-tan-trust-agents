# 自动化推进顺序与外循环

## R — 原文
> "if your inner coding loop produces slop, then automating that loop just produces more slop and you need to throw more and more tokens at the problem."
> —— 第7章 [15:32-15:46]；外循环 [16:07-16:42]

## I — 解读
自动化有严格先后：内循环（编辑→检查）先不产 slop，才轮到外循环编排。补课顺序是先加 lint 阻止反模式新增、再清存量、再把验证做强，三层到位后才建由触发器驱动的外循环。software factory 是这些基础之上的产物，不是起点；顺序反了，自动化只会放大 slop 并烧更多 token 去修。

## A1 — 原书案例
作者团队外循环（firsthand）：每次切 release 自动起一个新 project，fuzz 整个 build（像真实用户一样运行应用找 bug），为每个 bug 开修复 PR 并 automerge。作者自称 automerge「as crazy as that sounds」，前提是代码库已好到 PR 默认就是好的。回滚路径原书未给。

## A2 — 触发
**适用场景**
- 团队想搭 agent 自动化流水线/软件工厂
- 自动化跑起来后质量反而更差
- 想开 automerge 但心里没底

**语言信号**：自动化顺序 / software factory / automerge / 外循环 / inner loop outer loop / 先做什么

**与相邻能力的区分（定稿，阶段 3）**：与 V01 区分：V01 是静态投入排序，本卡是时间上的推进顺序与判停；与 V03 区分：本卡的第 2 步就是调用 V03 的清理程序。

## E — 执行
**输入契约**：必需：内循环现状（是否仍产 slop、依据是什么）、已知反模式清单、验证能力现状。无法判断内循环状态时先用 V14/V01 诊断，不直接进入编排设计。

**步骤**
1. 评估内循环：仍产 slop 则停止推进自动化——完成标准：给出产/不产 slop 的证据判断
2. 按序补课：lint 止血 → 清存量（V03）→ 强验证（V07/V09）——完成标准：三项各有交付物
3. 三层到位后设计外循环：触发器 → 编排 → fuzz/运行找 bug → 修复 PR →（可选）automerge——完成标准：每步的输入输出写明
4. automerge 前置核查：修复 PR 路径是否继承全部约束、是否有验证产物可查——完成标准：两项皆是才可开启

**输出契约**：输出：推进顺序表 + 判停结论 + 外循环流程图（文字）。完成标准：明确写出「现在能不能上自动化」。

## B — 边界
不要用于：在内循环仍产 slop 时先搭编排平台；外循环实现绑 Cursor 的 connectors/routines/cloud agents/projects，换平台时只迁移顺序与前提，不照搬产品名；「内循环已不产 slop」无量化判停标准，判停靠证据列举，不得假装有阈值。

## 相关能力
- `poteto-pyramid-investment` — 依赖：推进顺序的前提是 V01 的三层投资到位
- `stock-antipattern-cleanup` — 依赖：补课第 2 步即 V03 的存量清理
- `runtime-verification-setup` — 依赖：补课第 3 步即 V07 的验证能力
