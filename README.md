# Trust Engineering for Coding Agents

**让 AI 自己验证，你只看结果。**

一个可直接装进 agent 的 skill：17 张可执行能力卡，解决用 coding agent 时最常见的五种烦恼——

- **反复纠正无效**：同一个错在 review 里说了四次，第五次还犯 → 每次纠正必须沉淀为一条确定性检查（*lint against it*），或从 API/架构上整类消除（*categorically eliminate*），不再靠往规则文件里加一行字。
- **存量反模式蔓延**：代码库是 agent 的记忆，留下的每个 workaround 都会被下一个 agent 复制 → 先止血（加检查拦新增），再清存量。
- **注释是负债**：辩护性注释是给 agent 的逃生舱 → 删掉，必要指导搬进 lint 诊断文案，让它在犯错那一刻正好读到。
- **人审爆炸**：PR 从每天 3 个涨到 300 个 → 搭 runtime verification（feature map + 可复用 CLI driver），让 agent 自己跑真实应用、自查、留下截图与视频证据，人只审产物。
- **自动化顺序反了**：内循环还在产 slop 就上 automerge，只会更快生产垃圾 → 先修内循环，再建外循环。

## 来源与诚实声明

16 个能力蒸馏自 Lauren Tan（Grok Bot / Dune）的公开演讲 [《What would you trust an agent to merge in your sleep?》](https://poteto.dev/)，经三重验证（预测力 / 独特性 / 证据定位）与独立盲测（触发 24/24、输出断言 10/10）。第 17 个能力「面向智能体的文本审计与盲法消融评估」是本 skill 创作者的扩展，**非原书内容**，已在卡内明确标注。原书没有给出的量化标准（trust 的量化定义、各层投入比例等）本 skill 不发明。

## 内容

- `SKILL.md` — 唯一可发现入口：触发条件、能力路由表、核心原则与停止条件
- `references/capabilities/` — 17 张能力卡，每张含：原文依据（R）、原书应用（A1）、触发与近邻区分（A2）、可执行步骤与完成判据（E）、边界（B）
- `references/capability-index.md` — 能力索引（意图 / 触发词 → 卡）
- `references/cheatsheet.md` — 速查表
- `references/glossary.md` — 术语表（作者用法）
- `references/overview.md` — 全书概览与来源说明

## 安装

把本仓库目录放进你的 agent 的 skills 目录即可，例如：

- Muse / 通用：`~/.claude/skills/lauren-tan-trust-agents/`
- 本仓库同时提供打包版：WorkBuddy（¥10）与 Agensi（$19.9）上架中，内容与本仓库一致。

## 怎么用

直接向 agent 描述你的处境，不需要点名 skill：

- 「agent 又犯同一个错了，review 说了三次了」
- 「仓库里同一种临时补丁已经十几份了，怎么清」
- 「我们想上 automerge，现在能上吗」
- 「帮我审一下 AGENTS.md 和这些 skill 文件，哪些值得留」

## 作者

Talone · 蒸馏与扩展
方法论原作者：Lauren Tan (@poteto)
