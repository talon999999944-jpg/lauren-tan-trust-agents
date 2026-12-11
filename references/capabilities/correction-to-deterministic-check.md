# 纠正沉淀：lint against it or categorically eliminate

## R — 原文
> "every time we correct our agents, it turns into one of these deterministic checks or we think about how to categorically eliminate that problem in the code through better API design, through better architecture."
> —— 第3章 [09:10-09:21]；幻灯片 Whenever you correct your agent [09:28]；Key takeaways 第1条

## I — 解读
每次在 review 里纠正 agent，都不许只留一句意见或往 AGENTS.md 加一行。二选一：路径 A 改 API/架构，让这个错误在产品代码里根本写不出来；路径 B 加一条确定性检查拦住它，且报错信息要把 agent 指向根因和修法，而不是只说不许。累积效果是 review 清单越来越短。

## A1 — 原书案例
作者团队（firsthand）：lint 规则数 2026 年 7 月 1 日 7 条 → 11 月 1 日 167 条（阶梯 7/17/38/90/139/149/157/167，幻灯片数据）；作者原话：做到足够多次后「there's nothing left to review」。

## A2 — 触发
**适用场景**
- review 里第二次指出同一个问题
- 想往 rules/AGENTS.md 里加一条禁令
- agent 反复犯同一个错

**语言信号**：又犯了 / 同一个问题 / 加一条规则 / lint against it / recurring review comment / deterministic check

**与相邻能力的区分（定稿，阶段 3）**：与 V04 区分：先走本卡判断；当错误源于某个 API 本身难用好、且能整类收窄时转 V04。与 V01 区分：本卡管单条纠正，V01 管整体投入排序。

## E — 执行
**输入契约**：必需：这次纠正的具体形态（agent 做了什么、为何错、根因）、该问题在仓库的现有出现位置、是否有改 API/架构的权限。缺根因时先定位根因，不直接写规则。

**步骤**
1. 记录纠正形态与根因——完成标准：能一句话说清「错在哪、为什么会错」
2. 先判路径 A：能否改 API/架构使错误无法表达——能则实施并保留框架层例外出口
3. 不能则走路径 B：写确定性检查，诊断信息必须含根因+修法——完成标准：agent 读报错就知道改哪、怎么改
4. 验证自动生效：新改动触发该问题时检查必然拦截——完成标准：构造一个违规样例被拦下
5. 回头处理存量（顺序见 V03）

**输出契约**：输出：一条检查（含诊断文案）或一次 API/架构改动 + 违规样例验证结果。完成标准：该问题从 review 检查清单中删除。

## B — 边界
不要用于：一次性的、不会重复的个别错误（直接改掉即可）；两条路径都不成立时何时退回 prose 原书未给，不得自行宣布「只能写 rules」为结论，应标注开放分支；诊断只写「不许」不写根因是本卡明令的失败模式。

## 相关能力
- `nuance-api-elimination` — 对比：本卡先判断；能整类消除时走 V04，不能时走本卡的检查路径
- `stock-antipattern-cleanup` — 组合：本卡拦新增后，V03 按序清存量
- `comments-are-liabilities` — 组合：指导的载体选择（lint 诊断）由 V06 给出
