# Quick Fix 入口扫描

## R — 原文
> "Sep 9 // release later, in case it comes back / setTimeout(() => release(id), 0) / fixes a flicker / agent: "it would be a larger change" → Oct 17: 183 timers"
> —— 第3章 幻灯片 Quick fixes considered harmful [07:27]；话术信号 [06:55-07:19]

## I — 解读
用原书给出的可检索信号低成本巡检代码库，找疑似 quick fix：一查三个命令式计时器 API（setTimeout/requestAnimationFrame/requestIdleCallback）的密度与分布；二查辩护性文字（// release later, in case it comes back、「it would be a larger change」式规模借口、无来源的自发文档）；三查看它是否已被提升进共享模块——进了共享模块就是蔓延加速期。命中只是疑似，确诊要回 V03 判断它是否在掩盖架构冲突。本卡是 V03 的入口段。

## A1 — 原书案例
时间线证据见 V03 的 Cursor 案例（reported）：1 个 timer 38 天滚成 183 个。信号清单全部来自原书原文短语，可直接 grep；183 的统计方式原书未说明。

## A2 — 触发
**适用场景**
- 想巡检代码库有没有 workaround 蔓延
- review 时总闻到 quick fix 的味道
- 清理存量前先摸清分布

**语言信号**：扫一下有没有 / quick fix / setTimeout 太多 / workaround 巡检 / grep 信号

**与相邻能力的区分（定稿，阶段 3）**：与 V03 区分：本卡只负责发现与分级，处置回 V03；与 V06 区分：辩护注释的删除与迁移回 V06，本卡只标记。

## E — 执行
**输入契约**：必需：代码库检索权限、目标 API/短语清单（用本卡给出的原书清单）。无检索权限时只交付扫描方案，不宣称已扫描。

**步骤**
1. grep 三个 timer API 并统计分布——完成标准：给出份数与高密度文件
2. grep 辩护性短语与无来源文档——完成标准：命中项逐条列出位置
3. 标记共享模块提升项——完成标准：命中项标注是否在共享模块
4. 分级输出疑似清单并转 V03 确诊——完成标准：每项有去向，无一项在本卡内直接下「确诊」结论

**输出契约**：输出：疑似 quick fix 清单（位置｜信号｜份数｜是否进共享模块｜去向）。

## B — 边界
不要用于：命中信号就直接删代码（须回 V03 确诊其掩盖的冲突）；不要把「禁用 setTimeout」写成结论——原书反对的是用它盖住架构冲突，不是这个 API 本身；不要自创原书没有的信号短语并冒充原书清单。

## 相关能力
- `stock-antipattern-cleanup` — 组合：扫描后回 V03 确诊处置
- `comments-are-liabilities` — 组合：辩护注释的删除与迁移回 V06
