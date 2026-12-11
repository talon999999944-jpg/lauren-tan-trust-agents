---
name: lauren-tan-trust-agents
description: |
  Lauren Tan 关于让 agent at scale 写代码而不降质量的方法：投资 agent 的环境（codebase、静态分析、验证），把纠正沉淀为确定性约束，让 agent 自己验证。用于 agent 工程投入排序、反复纠正处置、存量反模式清理、验证体系搭建与自动化推进顺序判断。
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: single
  cangjie.bundle-id: bundle.lauren-tan-trust-agents
  cangjie.capability-count: 17
  cangjie.entrypoint-count: 1
---
# What would you trust an agent to merge in your sleep? — 全书能力入口

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- 代写业务代码
- 原书未给出的量化标准（trust 量化、注释保留 1% 标准、各层投入比例）
- 非 Electron 场景的性能排障（本包仅覆盖原书两条已验证路径）

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. trust 是投资 agent 的环境，不是盲信或相信模型能力
2. 先投能一次性固化进代码的层：codebase 与 static analysis 优先，prose 与 human review 最后
3. 每纠正一次 agent，就沉淀一条确定性检查或整类消除问题
4. 代码库是 agent 的记忆：留下的反模式会被复制且自我强化
5. 验证责任从人移到 agent：让 agent 跑真实应用、自查并留下验证产物
6. 内循环不产 slop 之后，才推进外循环自动化

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| 工程投入排序；agent 环境投资；技术规划优先级 | references/capabilities/poteto-pyramid-investment.md | references/capabilities/trust-loop-diagnosis.md、references/capabilities/correction-to-deterministic-check.md |
| 纠正 agent；review 反复问题；加 lint 规则；沉淀约束 | references/capabilities/correction-to-deterministic-check.md | references/capabilities/nuance-api-elimination.md、references/capabilities/stock-antipattern-cleanup.md、references/capabilities/comments-are-liabilities.md |
| 清理技术债；workaround 蔓延；废弃代码清理 | references/capabilities/stock-antipattern-cleanup.md | references/capabilities/quick-fix-entry-scan.md、references/capabilities/correction-to-deterministic-check.md |
| API 设计；禁用误用 API；框架设计 | references/capabilities/nuance-api-elimination.md | references/capabilities/correction-to-deterministic-check.md、references/capabilities/directory-structure-as-context.md |
| 目录结构；架构边界；import 规则 | references/capabilities/directory-structure-as-context.md | references/capabilities/nuance-api-elimination.md、references/capabilities/electron-jank-troubleshooting.md |
| 注释治理；文档治理；lint 诊断写法 | references/capabilities/comments-are-liabilities.md | references/capabilities/correction-to-deterministic-check.md、references/capabilities/quick-fix-entry-scan.md |
| 搭建 agent 自验证；功能地图；验证工具链 | references/capabilities/runtime-verification-setup.md | references/capabilities/verification-artifact-review.md、references/capabilities/formal-verification-selection.md、references/capabilities/verification-token-budget.md |
| code review 改革；PR 审查；意图核对 | references/capabilities/verification-artifact-review.md | references/capabilities/runtime-verification-setup.md、references/capabilities/quality-metrics-combination.md |
| 形式化验证选型；模型检查；性质测试 | references/capabilities/formal-verification-selection.md | references/capabilities/runtime-verification-setup.md、references/capabilities/lifecycle-testing-selection.md |
| token 成本规划；agent 预算 | references/capabilities/verification-token-budget.md | references/capabilities/runtime-verification-setup.md、references/capabilities/quality-metrics-combination.md |
| 质量汇报；研发效能度量 | references/capabilities/quality-metrics-combination.md | references/capabilities/electron-jank-troubleshooting.md、references/capabilities/verification-token-budget.md |
| 自动化规划；流水线搭建顺序 | references/capabilities/automation-sequencing.md | references/capabilities/poteto-pyramid-investment.md、references/capabilities/stock-antipattern-cleanup.md、references/capabilities/runtime-verification-setup.md |
| 测试策略；测试选型 | references/capabilities/lifecycle-testing-selection.md | references/capabilities/formal-verification-selection.md、references/capabilities/verification-token-budget.md |
| agent 成熟度评估；信任诊断 | references/capabilities/trust-loop-diagnosis.md | references/capabilities/poteto-pyramid-investment.md、references/capabilities/runtime-verification-setup.md |
| 性能排障；Electron 性能 | references/capabilities/electron-jank-troubleshooting.md | references/capabilities/directory-structure-as-context.md、references/capabilities/stock-antipattern-cleanup.md |
| 代码巡检；workaround 发现 | references/capabilities/quick-fix-entry-scan.md | references/capabilities/stock-antipattern-cleanup.md、references/capabilities/comments-are-liabilities.md |
| 审计 AGENTS.md 与技能文件；精简给 agent 的指令；证明哪些规则真有用 | references/capabilities/agent-prose-audit-ablation.md | references/capabilities/poteto-pyramid-investment.md、references/capabilities/correction-to-deterministic-check.md、references/capabilities/comments-are-liabilities.md |

**非能力类查询**：
- 书名/作者/章节/整书概览 → references/overview.md
- 术语解释 → references/glossary.md
- 决策规则速查（不需要原文依据时） → references/cheatsheet.md
- 完整意图与关键词索引（本表未覆盖的意图先查这里） → references/capability-index.md

## 加载规则

- 每次任务先读本文件，再按路由表加载 **1** 张能力卡；任务明确跨域时最多加载 2 张。
- 概览/书名类问题不加载能力卡，用「核心原则」与 overview.md 回答。
- 路由表与 capability-index.md 都无法命中的意图，明确告知超出本书范围，不要硬套。

## 边界与判停

- 输入信息不足以定位根因/现状时先询问，不静默猜值
- 待验证问题不属于已覆盖分类时明确说未覆盖，不硬套方法
- 引用第三方（Cindy Sridharan）数据时必须带归属与样本限定
