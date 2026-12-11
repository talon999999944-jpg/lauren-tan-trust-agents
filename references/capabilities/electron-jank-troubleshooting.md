# Electron 卡顿排障（两条已验证路径）

## R — 原文
> "agents would often import main thread code into the renderer thread which would cause long tasks and jank... when you have tons of timers being rapidly created and destroyed causes a lot of major garbage collection, which causes a lot of lag and jank."
> —— 第2章 [06:20-06:24]；第3章 [07:53-08:01]

## I — 解读
Electron 界面卡顿在原书里只有两条已验证归因：路径 1 跨线程 import——main 代码被引进 renderer 形成 long task；路径 2 timer 风暴——大量 timer 快速创建销毁触发 major GC。排障就是依次查这两条：有跨界 import 走 V05 建约束，有 timer 集合走 V03 清理并处理其掩盖的架构冲突。两条都不是，就明确说本方法未覆盖，不硬套。验证回到用户可感知的四维（startup/typing/打开/切换会话）与基线对比。

## A1 — 原书案例
两案例均为 reported（Cursor，前公司）：跨线程 import 致 long tasks/jank；183 个 timer 致 major GC 与 lag。性能四维的测量方法与阈值原书未给出。

## A2 — 触发
**适用场景**
- Electron 应用出现卡顿/掉帧
- 性能回归不知道从哪查
- agent 写的代码让界面变卡

**语言信号**：卡顿 / jank / long task / 掉帧 / lag / garbage collection / 性能回归

**与相邻能力的区分（定稿，阶段 3）**：与 V05/V03 区分：本卡负责定位归因，处置分别回 V05/V03；与 V11 区分：V11 是常态度量，本卡是症状出现后的排障。

## E — 执行
**输入契约**：必需：卡顿的复现场景、import 关系数据或依赖图、timer 使用分布。缺数据时先采集，不凭感觉归因。

**步骤**
1. 查路径 1：是否存在 main→renderer 跨界 import——命中则转 V05 并以消除跨界为修复
2. 查路径 2：是否存在高频创建销毁的 timer 集合——命中则转 V03/V16 处理
3. 两条皆无：明确输出「本方法未覆盖，需另行排查」——完成标准：不给出无依据的归因
4. 修复后用四维与基线对比验证——完成标准：每维给出变好/未变的事实结论

**输出契约**：输出：归因结论（路径 1/路径 2/未覆盖）+ 处置去向 + 四维验证结果。

## B — 边界
不要用于：非 Electron 环境硬套两条路径；把卡顿默认归因于「某个函数慢」而不查线程边界与 GC；四维无测量方法与阈值，不得编造达标线。

## 相关能力
- `directory-structure-as-context` — 组合：路径 1 的处置是 V05
- `stock-antipattern-cleanup` — 组合：路径 2 的处置是 V03
