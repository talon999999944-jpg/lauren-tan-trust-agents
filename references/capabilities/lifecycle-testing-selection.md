# 按生命周期阶段选测试技术

## R — 原文
> "none of these things here are new or novel techniques... ones that might have been prohibitively expensive to use before... But agents drastically cut this cost down."
> —— 第5章 [12:22-12:50]；幻灯片 Testing practices [12:20]（图表为第三方）

## I — 解读
选测试技术按四个阶段逐段查清单：pre-production（unit/functional/component/fuzz/property/formal/static/mutation/coverage/contract/lint/acceptance/regression/smoke/usability/渗透/威胁建模/性能等）、deploy（integration/tap compare/load/shadowing/config/soak）、release（canary/monitoring/traffic shaping/feature flag/exception tracking）、post-release（profiling/logs/chaos/A-B/tracing/RUM/auditing 等）。清单来自 Cindy Sridharan 的图表（作者重绘引用）；作者本人的主张是成本反转：这些技术都不新，以前贵在编写维护，agent 已把成本打下来，旧的「太贵所以不做」结论必须重估。

## A1 — 原书案例
第三方材料（reported）：Cindy 2026-11-05 称这套技术组合是她信任 agent 代码的必要条件、「不再可选」。作者未给各技术的采用比例或优先级。

## A2 — 触发
**适用场景**
- 给功能/系统补测试、不知道选哪些
- 老技术因为太贵一直没上
- 想系统化测试策略而非补丁式加测试

**语言信号**：测试选型 / 测试策略 / 补哪些测试 / testing techniques / golden age of testing

**与相邻能力的区分（定稿，阶段 3）**：与 V09 区分：本卡是全阶段清单扫描，V09 是 formal/property 三种深度技术的专项选型；与 V07 区分：本卡含生产后阶段，V07 只管开发侧自验证。

## E — 执行
**输入契约**：必需：目标功能/系统所处阶段、现有测试清单。缺现状清单时先盘点再选型，不直接抄全清单。

**步骤**
1. 按四阶段逐段对照清单盘点已有/缺失——完成标准：每阶段有已有项与缺失项
2. 对缺失项逐个重估成本：按 agent 时代的编写维护成本，而非旧印象——完成标准：每项有做/不做及理由
3. 排优先级落地——完成标准：先落能拦住已发生过的问题类型的技术
4. 标注归属：清单为第三方图表，落地项注明本团队的选择理由

**输出契约**：输出：四阶段选型表（阶段｜已有｜新增｜理由）。

## B — 边界
不要用于：把整张清单无差别全上（原书无采用比例，须按问题选）；不要把第三方清单说成作者原创方法；不要用本卡替代 V09 的深度选型判断。

## 相关能力
- `formal-verification-selection` — 组合：清单中的 formal/property 项回 V09 做深度选型
- `verification-token-budget` — 组合：成本重估的预算口径见 V10
