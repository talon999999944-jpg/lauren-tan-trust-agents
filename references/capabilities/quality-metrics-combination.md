# 质量度量组合：量 + revert 率 + 体验维度

## R — 原文
> "As volume rose, the share of PRs that were reverted fell and settled at about 0.5%. That figure measures reversions. A bug fixed in a subsequent PR would escape that count."
> —— 第6章 [13:32-15:09]；Key takeaways

## I — 解读
汇报 agent 产出质量必须三类一起看：交付量、revert 率、用户实际体验维度（相对发布时的 startup/typing/打开新会话/切换会话）。只报 merged PR 数会制造 velocity 幻觉：带 subtle bugs 合并的 PR 看起来很快，修复的数天和人工验证被记到后面。revert 率只是被 revert 的占比，不等于缺陷率——后续 PR 里修掉的 bug 不计入，这是作者自认的口径缺陷，必须随数字一起交付。

## A1 — 原书案例
作者团队数据（firsthand，幻灯片口径）：团队 2026 年 10 月 merge 10,926 个 PR（6-10 月 809/1,784/4,203/5,648/10,926，合计 23,370），revert 率稳定约 0.5%，体验四维相对发布时都更快；10 月 227 人贡献 ≥1 个 PR。revert 的分子分母绝对值原书未给，不可复算。

## A2 — 触发
**适用场景**
- 要汇报 agent 产出的质量/速度
- 团队只看 PR 数量考核
- 速度涨了但用户抱怨变多

**语言信号**：怎么衡量质量 / velocity / revert 率 / 质量报表 / metrics / 只看 PR 数行不行

**与相邻能力的区分（定稿，阶段 3）**：与 V10 区分：本卡是产出侧质量，V10 是投入侧 token。与 V15 区分：本卡发现体验维度退化后，定位走 V15。

## E — 执行
**输入契约**：必需：统计窗口、PR 量与 revert 的原始计数、体验维度的基线（发布时）与当前值。缺原始计数时只能报趋势并标注不可复算，不编造比率。

**步骤**
1. 三类指标同表呈现——完成标准：量、revert 率、体验维度缺一不可
2. revert 率旁标注口径缺陷——完成标准：报表含「后续 PR 修复的 bug 不计入」一句
3. 体验维度与基线对比——完成标准：每维给出变快/变慢结论，无基线则标注缺基线
4. 禁止单独用 PR 量下质量结论——完成标准：结论段同时引用三类指标

**输出契约**：输出：质量报表（量｜revert 率+口径注｜体验维度对比｜综合结论）。

## B — 边界
不要用于：把 0.5% 当缺陷率或质量分对外宣传；团队范围与 merge 口径原书未统一定义，跨团队套用数字前先对齐口径；Grok Bot 仍是 Electron 应用，体验改善有天花板，引用时带此限定。

## 相关能力
- `electron-jank-troubleshooting` — 组合：体验维度退化后，用 V15 定位归因
- `verification-token-budget` — 对比：见 V10
