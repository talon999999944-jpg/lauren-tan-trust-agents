# 目录结构即上下文

## R — 原文
> "we have these two top level directories literally called electron renderer and electron main and imports between them are forbidden or banned by our dependency graph analyzer and some lint rules."
> —— 第2章 [06:28-06:54]；幻灯片 Directory structure is a form of context [06:28]

## I — 解读
目录命名本身就是 agent 写代码那一刻能读到的上下文：把架构边界变成直白的顶层目录名，agent 靠路径就知道文件属于哪一侧。但命名只是提示，必须配依赖图分析器+lint 强制，连类型 import 也禁，合法共享走 shared/。命名还能承载运行约束，如 tick.hot.ts 表示每 tick 运行、禁止分配内存。

## A1 — 原书案例
Dune 模板（firsthand）：electron-renderer/（features/client/primitives）与 electron-main/（startup/notifications/update）互斥，标注 not even types，共享类型走 shared/。起因是 Cursor 中 agent 把 main 代码 import 进 renderer 造成 long tasks 与 jank（reported）。作者：规则简单，但 review 少了一件事。

## A2 — 触发
**适用场景**
- agent 老是跨域/跨线程 import
- 新人不看文档就放错文件位置
- 想用目录表达架构边界

**语言信号**：放哪个目录 / import 错了 / 跨线程 / directory structure / renderer main / not even types

**与相邻能力的区分（定稿，阶段 3）**：与 V04 区分：本卡管空间边界（文件属于哪侧），V04 管 API 可用面。与 V15 区分：出现卡顿症状先走 V15 定位，确认是跨线程 import 后回本卡建约束。

## E — 执行
**输入契约**：必需：要表达的架构边界、当前目录与 import 现状、可用的依赖图/lint 工具链。缺工具链时先只落命名+检查方案，不宣称已强制。

**步骤**
1. 找出被反复违反的那条边界——完成标准：能举出至少一次实际违规及其后果
2. 把边界变成直白顶层目录名——完成标准：只看路径即可判断归属
3. 给合法需求留 shared/ 出口——完成标准：共享类型有唯一存放处
4. 加依赖图+lint 禁跨目录 import（含类型）——完成标准：构造跨界 import 样例被拦下
5. （可选）用文件名承载运行约束，如 .hot 后缀——完成标准：约束写进命名约定并有检查或明确标注仅为提示

**输出契约**：输出：目录布局 + 跨界检查规则 + 验证样例结果。完成标准：该边界从 review 检查项消失。

## B — 边界
不要用于：只改目录名不配检查（agent 漏掉提示时约束即失效）；用「只是类型 import」作折中；哪些边界适合目录表达原书未给，shared/ 膨胀风险未讨论，不得假装已覆盖。

## 相关能力
- `nuance-api-elimination` — 组合：见 V04
- `electron-jank-troubleshooting` — 组合：卡顿定位为跨界 import 后，回本卡建约束
