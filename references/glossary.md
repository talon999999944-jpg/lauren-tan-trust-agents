# GLOSSARY — Lauren Tan 演讲术语表（阶段 3 定稿）

> 来源：candidates/glossary.md（34 条候选术语，经原文核验）。定义为作者用法，非词典义；完整版含 key_distinction 与出处见候选池原文。

## slop
作者自嘲用的贬义词, 原指"别人写的、我看不上眼的代码": "How many of you have ever looked at code that somebody else wrote and you thought that's all slop? Well, I have too." [0:23–0:31]。 全篇的转折是把它转向自己: 官方文章 — "It's easy to look at somebody else's code and call it slop. The harder case 

## trust (含 frontier)
作者对"如何在大幅提速的同时维持质量"这件事的命名: "some people like to call this a software factory. Uh, but I like to keep it simple and I think of it as all about trust. Not blind trust, but investing in your agents' environment so you can trust that your agents are going to do th

## software factory
作者**引用但自己不用**的说法: "To get there, some people like to call this a software factory. Uh, but I like to keep it simple and I think of it as all about trust." [1:23–1:30] 她并不否认工厂可以建, 但把它放在顺序的**末端**: "you can really easily build your own factory on top of these fou

## the Poteto pyramid (inverse pyramid / inverse trust pyramid)
"this inverse pyramid is how I think about where to spend time on your agents' environment" [2:03–2:08]。 自上而下五层 (幻灯片文字): codebase (good api design, architecture, refactoring) static analysis (lints, types, compilers, tests, ci) verification (formal, runtime) p

## code is memory
"Agents generate their outputs based on their inputs. And so the quality of the input really matters. And it just so happens that your codebase is one of the largest inputs." [3:01–3:10] 官方文章: "The codebase itself is one of the largest inputs an agent sees." 推

## each copy makes the next copy more likely
幻灯片标题即定义: 一株标着 "one workaround" 的植物通过地下茎连到一排标着 "the pattern" 的 相似植物, 三个 "copy →" 箭头沿排延伸。 官方文章: "Leave a workaround in the repository and the next agent can reasonably take it for the established pattern. Each copy gives the next agent another example." 讲者版: "i

## gardening / organic architecture
两个词是同一套架构观的两面。 gardening — 工程师的新工作隐喻: "the analogy that I like to use is that your codebase is kind of like a garden" [3:27–3:31]; "the job of being a software engineer is kind of becoming like gardening" [4:18–4:21]; 目标是 "make your codebase as pristine as pos

## nuance tends to lead to slop
"anything that requires nuance to use well often leads to slop" [5:26–5:31]。 范例是 React 的 useEffect: "It has its use cases but it's often misused. Some people joke that you need a PhD to use useEffect... it really requires a lot of nuance to use and agents are 

## categorically eliminate
"every time we correct our agents, it turns into one of these deterministic checks or we think about how to categorically eliminate that problem in the code through better API design, through better architecture." [9:10–9:21] 幻灯片 `Whenever you correct your age

## deterministic check
"whenever you're correcting your agent, think about how you can make that a deterministic check instead of adding another line to your rules or your agents.md because it's far more reproducible when it's in code and it lets you trust it more." [3:13–3:24] 官方文章

## comments are liabilities
幻灯片标题即定义, 配计数: "jul 31: 65,824" → "today: 1,227" (另注 "also see /no-comments in pstack")。 理由有四 [8:20–8:52]: "we decided to just ban 99% of comments because they go stale easily, humans just really don't bother reading the comment slop anyway, and again it gives

## unsolicited Markdown
幻灯片标题即定义, 配对话: 一个人举着 .md 文件问 "Source?", 机器人答 "I made it up"。 "agents using markdown. So things like documentation, code comments, rules or skills, and they use this as a place to write down their justifications for not doing the right thing, or... they'll over

## verification artifacts
"our code review process has now really shrunk into looking at verification artifacts instead. So things like videos, screenshots, diagrams, formal verification." [9:49–9:58] 官方文章: "the team spent more time looking at what a change produced. A video can show a

## runtime verification (含 Chrome DevTools Protocol)
"the most basic example of this is runtime verification. Which is just a fancy way of saying giving your agent a way to run the code for itself and use debugging tools that you know, human developers use as well, like the Chrome DevTools protocol." [10:02–10:1

## feature map
"in our runtime verification skills, we have this thing that we call a feature map. And that's basically kind of like a site map of all of the features that are available in your application from the user's point of view. And so with this, agents don't need to

## formal verification
幻灯片标题即定义, 列出两条路径: TLA+ — "Model a state machine. Check that its rules hold." / "model state machines and check that all states are correctly handled" Lean — "Write proofs about code. Check every logical step." / "check implementation for bugs" 讲者版: "we now use

## TLA+
幻灯片定义: "Model a state machine. Check that its rules hold." / "TLA+ model — model state machines and check that all states are correctly handled"。 在演讲里的具体用法: 对**主要用户流程**做模型检查, 例子是"跨多设备多平台的通知" ("model checking of major user flows such as notifications across mul

## Lean
幻灯片定义: "Write proofs about code. Check every logical step." / "Lean proof — check implementation for bugs"。 在演讲里的具体用法: 为**具体代码/算法**写证明 — "we use Lean as well for proving certain algorithms. For example, we wrote our own custom virtualization library and we use

## Bombadil
"another thing that we just started looking at is property based testing as well for UIs. So we use this library called Bombadil. And this has also caught a few UI bugs for us already." [11:35–11:48] 官方文章: "Property-based UI tests with Bombadil. The team also 

## low trust loop / high trust loop
两张幻灯片给出完整循环 (作者原话): low trust — "most people get stuck here": agent writes slop code → human verifies it → issues found high trust — "you want to be here": agent writes good code → agent verifies it → issues found "let's start by talking about how we move from

## automerge
"it's going to open fixed PRs for each of those bugs that it finds and it's going to automerge it as crazy as that sounds. And that's because our code base is good enough that pull requests tend to just be good by default. And most product code that we land no

## the new meta / coding machine
幻灯片标题即定义: "quality & quantity / everyone can be a coding machine / the new meta is shipping fast without compromising on quality"。 coding machine 的来历: "at my previous company, we call these people coding machines. People like Brett Taylor, who famously rewrote

## prose
倒金字塔第四层的专名, 幻灯片写作 "prose (rules, skills, AGENTS.md)"。 "And then finally, you want to layer with a little bit of prose. So things like rules, skills, agents.md, things that require judgment." [2:48–2:56] 官方文章: "The smallest layer is prose, including rules and s

## directory structure is a form of context
幻灯片标题即定义, 配 Dune 的目录树: electron-renderer/ (features/, client/, primitives/) 与 electron-main/ (startup/, notifications/, update/) 两者之间标着 "not even types" 的禁止箭头, 共同指向 shared/ (shared types); 另附 tibo.dog 的 src/sim/tick.hot.ts → "runs every tick / no allocations"。

## quick fixes considered harmful
幻灯片标题即定义, 配时间线: Sep 9 — `// release later, in case it comes back` + `setTimeout(() => release(id), 0)` → "fixes a flicker", agent: "it would be a larger change" Oct 3 — `setTimeout(…, 0)` "copied into a shared module" Oct 17 — "183 timers" 机制: "agents really l

## golden age of software testing and verification
"if you really look closely at our process, none of these things here are new or novel techniques that we've never had before. These are just good software engineering tools, but ones that might have been prohibitively expensive to use before as they were hard

## inner loop / outer loop
内循环 = agent 的"编辑–检查"循环 (codebase + 静态分析 + 验证)。 外循环 = 触发器驱动的自动化编排: "when you're ready is a great way to build that outer loop. We have tons of connectors, routines that can kick off Cursor cloud agents and projects which let you orchestrate hundreds or even tho

## revert rate (≈0.5%)
"despite this velocity accelerating... the number of PRs that get reverted has actually gotten lower on a relative basis and it's steady at about half a percent." [14:14–14:28] 官方文章: "As volume rose, the share of PRs that were reverted fell and settled at abou

## Dune
"Dune is a client framework that we created for Grok Bot to implement this idea for organic architecture. It's not really that interesting technically. You can kind of think of Dune as kind of like Next.js for Electron apps. But the interesting part of Dune is

## Grok Bot (含 Electron 天花板)
作者所在的产品/团队 ("I work on Grok Bot at SpaceXSI" [0:16–0:19]), 在演讲里是**案例主体**: 团队 6 月 809 个 PR → 10 月 10,926 个 (五个月合计 23,370); 每天约一个 stable release; 10 月约 227 人贡献过至少 1 个 PR; revert 率稳定约 0.5% [13:32–14:28]。 它的客户端是 Electron 应用 — "keep in mind Grok Bot is still an Ele

## Cursor
作者在演讲里**以两种不同角色**使用这个词: (a) 反面案例的证据来源 — "one anti-pattern that we saw with Cursor which is an Electron app is that agents would often import main thread code into the renderer thread" [6:15–6:24]; 计时器案例 "here's another example from Cursor" (Sep 9 → Oct 3 → Oct

## pstack (含 statechart skill)
作者自己发布的 Cursor 插件栈 (github.com/cursor/plugins), 里面是**她把本篇方法落成的具体 skill**: `/no-comments` (幻灯片 `Comments are liabilities` 页脚) `/create-verification-skill` (幻灯片 `Runtime verification` 页脚) `/create-formal-verification-skill` (幻灯片 `Formal verification` 页脚) `statec

## "testing techniques 四阶段分期 (pre-production / deploy / release / post-release) — 第三方"
**第三方来源**: Cindy Sridharan (@copyconstruct) 的推文 (Nov 5, 2026), 作者重绘 (幻灯片注明 "chart from this tweet by Cindy Sridharan (@copyconstruct), redrawn")。 四列分组: PRE-PRODUCTION — unit / functional / component / fuzz / property based / formal verification / static analys

## "70% 验证 / 20–30% 创建 (token 分配) — 第三方"
**第三方来源**: Cindy Sridharan (@copyconstruct) 的两条推文前后对照。 2026-05-15 (幻灯片 `Subtle bugs in merged AI-generated pull requests`): "Might be anecdotal, but just this week multiple AI generated PRs with subtle bugs got merged that required several additional days and 
