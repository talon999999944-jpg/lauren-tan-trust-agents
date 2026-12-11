# Nuance API 处置：整类禁用、判断上移

## R — 原文
> "anything that requires nuance to use well often leads to slop... our solution has been to just ban it in product code and it's really only allowed in some places inside of Dune APIs."
> —— 第2章 [05:26-06:08]；幻灯片 Nuance tends to lead to slop [05:24]

## I — 解读
一个 API 若需要细微判断才能用好，agent 最终一定会把它用成 slop，教也教不会。解法不是培训，而是重新设计可用面：产品代码整类禁用，只在框架/库内部少数位置保留，由框架作者承担那份判断。成功标准是这个问题在 review 里永远不用再出现。约束要窄：只禁引发问题的那部分用法，合法用法留出口。

## A1 — 原书案例
Dune 案例（firsthand）：React useEffect 被判定需要「PhD 级」nuance，Dune 在产品代码禁用、仅框架 API 内保留。作者原话：问题被 categorically eliminated，reviewer 不再需要判断某个 effect 是否值得例外。未给出误用数量前后对比。

## A2 — 触发
**适用场景**
- 某 API 反复被 agent 误用
- review 里总在争论某个用法这次行不行
- 团队有「这个要小心用」的口头知识

**语言信号**：这个 API 太难用了 / 总是用错 / 要不要禁用 / nuance / useEffect / ban in product code

**与相邻能力的区分（定稿，阶段 3）**：与 V02 区分：V02 是通用纠正程序，本卡是其中「整类消除」路径在 API 层面的专门处置；触发信号是 API 本身需要 nuance，而非单次犯错。

## E — 执行
**输入契约**：必需：被反复误用的 API/工具、误用形态、框架层是否存在可收纳它的位置、无框架权限时明确标注。缺误用证据（只有感觉难用）时先收集 review 记录。

**步骤**
1. 确认 nuance 信号：反复误用 / review 反复讨论 / 文档写「除非真的需要」——至少命中两项才进入处置
2. 把能力收进框架层：框架 API 内实现该行为，产品层只给更简单的替代 API——完成标准：产品代码有合法出口
3. 产品层整类禁用并加检查——完成标准：产品代码新增该 API 会被拦下
4. 从 review 清单删除该项——完成标准：后续 review 不再出现该判断

**输出契约**：输出：禁用规则 + 框架层替代方案 + review 清单删项记录。

## B — 边界
不要用于：没有自研框架/库权限的团队硬套整类禁用（改走 V02 的 lint 路径）；「需要 nuance」无客观判据，不得仅凭个人好恶禁用一个 API；不要设逐个 PR 申请例外的流程——那是把判断搬回最贵的 review 层。

## 相关能力
- `correction-to-deterministic-check` — 对比：整类消除（本卡）vs 加检查（V02 路径 B），二选一
- `directory-structure-as-context` — 组合：同为框架层约束，一个管 API 可用面、一个管空间边界
