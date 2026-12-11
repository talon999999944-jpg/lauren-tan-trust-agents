# 注释与自写 Markdown 处置

## R — 原文
> "we decided to just ban 99% of comments because they go stale easily, humans just really don't bother reading the comment slop anyway, and again it gives an agent an escape hatch to justify not doing the right thing because it's hard."
> —— 第3章 [08:20-08:52]；幻灯片 Comments are liabilities [08:18]

## I — 解读
注释是负债：会过时、人根本不读、给 agent 留下「因为难所以不做正确的事」的书面辩护，而最致命的是不可强制执行——写得再好的警告也拦不住下一次改动。处置是删掉 99%，把真正必要的指导搬进 lint 诊断：agent 恰好在违规那一刻遇到它，且诊断指向根因。agent 自发写的无来源 Markdown 同理处置：先问来源，再问强制力。

## A1 — 原书案例
Grok Bot 数据（firsthand）：注释数 7 月 31 日 65,824 条 → 演讲时 1,227 条（削减约 98.1%，作者政策口径为 ban 99%）；配套有 pstack 的 /no-comments skill。剩余 1% 的保留标准原书未说明。

## A2 — 触发
**适用场景**
- 注释越来越多但没人看
- workaround 旁边总有解释为什么可以这样写的注释
- 仓库里出现 agent 自发生成的文档/规则

**语言信号**：注释要不要删 / comments are liabilities / unsolicited markdown / 指导写在哪里 / lint 诊断

**与相邻能力的区分（定稿，阶段 3）**：与 V02 区分：本卡管指导的载体选择（注释 vs lint 诊断），V02 管纠正的整体处置程序。与 V16 区分：辩护性注释是 V16 的扫描信号之一，处置回本卡与 V03。

## E — 执行
**输入契约**：必需：待处置的注释/Markdown 清单、其中哪些含仍必要的指导、现有 lint 体系。无法区分人写/agent 写时标注存疑，不默认删人写文档。

**步骤**
1. 按三问审查每条：有来源吗 / 可强制执行吗 / 是在为 workaround 辩护吗——完成标准：每条有去留判定
2. 删辩护性与无来源内容——完成标准：目标清单清零
3. 把必要指导改写进 lint 诊断且指向根因——完成标准：违规样例触发时能看到该指导
4. 对新增代码防回潮——完成标准：新辩护性注释会被检查或明确的 review 规则拦下

**输出契约**：输出：处置清单（删除数/迁移数/保留数及理由）。完成标准：指导只存在于可强制执行的位置。

## B — 边界
不要用于：把「禁注释」执行成全删（原书是 99%，保留标准未给，保留项须逐例由人裁定）；不要把本卡用在人类撰写的正式文档上；政策口径 99% 与计数 98.14% 的差异原书未解释，引用时照实并列。

## 相关能力
- `correction-to-deterministic-check` — 组合：本卡决定指导放哪，V02 决定纠正怎么沉淀
- `quick-fix-entry-scan` — 组合：辩护性注释是 V16 的扫描信号，处置回本卡
