# 存量反模式清理：先止血再清存量

## R — 原文
> "any workarounds, anti-patterns, deprecated code, tech, it's now likely to be just copied by the next agent since it looks like the established pattern in your codebase."
> —— 第1章 [04:24-04:37]；第3章 timers 时间线 [07:27]

## I — 解读
代码库是 agent 最大的输入，留下的 workaround 会被当成既定模式复制，且每多一份拷贝下一次复制概率更高——这是自我强化，不是线性技术债。所以清理顺序固定：先加检查阻止新增，再删为它辩护的注释，再清存量，最后处理它掩盖的架构冲突。目标是让代码库 pristine，使 agent 总是复制好东西。

## A1 — 原书案例
Cursor 案例（reported，作者前公司）：一个 setTimeout workaround 9 月 9 日出现，10 月 3 日被复制进共享模块，10 月 17 日全库已有 183 个 timer，大量创建销毁触发 major GC，用户感到 lag/jank。原书未说明最终清理结果。

## A2 — 触发
**适用场景**
- 仓库里同一种 workaround 出现多份
- 废弃 API 还在被新代码引用
- 准备清理技术债但不知从哪下手

**语言信号**：workaround 越来越多 / 先清哪批 / 废弃代码能不能删 / anti-pattern cleanup / each copy makes the next copy more likely

**与相邻能力的区分（定稿，阶段 3）**：与 V16 区分：V16 是入口扫描（找到疑似项），本卡是确认后的处置。与 V02 区分：V02 管新增纠正，本卡管已存在的存量及其顺序。

## E — 执行
**输入契约**：必需：目标反模式的识别特征、当前存量分布（文件/份数）、是否已进入共享模块。缺分布数据时先用 V16 扫描，不直接开清。

**步骤**
1. 加检查阻止新增——完成标准：新写一份该模式会被拦下
2. 删除为存量辩护的注释/文档——完成标准：grep 不到辩护性文字
3. 按「是否在共享模块 > 被引用次数」顺序清存量——完成标准：存量计数归零或剩余项有逐项保留理由
4. 记录它掩盖的架构冲突并转 V04/V02 处置——完成标准：冲突有明确去向

**输出契约**：输出：止血检查 + 存量清理清单（清前份数/清后份数/保留项及理由）。完成标准：该模式新增为零。

## B — 边界
不要用于：把清理当普通重构排期无限延后（等待本身在涨成本）；存量多到清不完时的降级方案原书未给，不得编造；不要只删代码不删辩护注释，否则复制通道仍在。

## 相关能力
- `quick-fix-entry-scan` — 组合：V16 先扫描出疑似项，本卡负责确诊与处置
- `correction-to-deterministic-check` — 依赖：止血检查的写法来自 V02
