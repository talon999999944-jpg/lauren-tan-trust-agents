# Runtime Verification 搭建

## R — 原文
> "runtime verification... is just a fancy way of saying giving your agent a way to run the code for itself and use debugging tools that human developers use as well, like the Chrome DevTools protocol."
> —— 第4章 [10:02-10:46]；幻灯片 Runtime verification [10:36]

## I — 解读
让 agent 自己运行真实应用并自查，而不是跑一遍测试脚本了事。两个部件：一是可达性——给 agent 运行应用的方式和人类同款调试工具；二是 feature map——从用户视角的功能站点地图，每条回答三问：有哪些功能、用户怎么到达、什么能证明它能用，它给提需求的人和 agent 一套共享词汇。再把操作封装成可复用 CLI driver 打包进 skill，省 token 且 driver 本身可测试。

## A1 — 原书案例
原书演示（worked example）：agent 用 CLI 依次 app aria-click --accessible-name "Settings" → app snapshot → app screenshot proof.png，产出截图证据自查。原书未交代该示例对应的真实缺陷。

## A2 — 触发
**适用场景**
- 想让 agent 自己验证改动对不对
- 需求描述含糊、agent 老猜错功能
- 每次验证都要重新摸索怎么操作应用

**语言信号**：让 agent 自己验证 / feature map / 运行时验证 / runtime verification / proof.png / 自查

**与相邻能力的区分（定稿，阶段 3）**：与 V08 区分：本卡负责生产验证产物，V08 负责用产物做 review。与 V09 区分：本卡看集成后的真实行为，V09 查跑一遍回答不了的性质问题。

## E — 执行
**输入契约**：必需：可真实运行的应用、agent 可用的调试接口、用户视角的功能清单。缺可运行环境时先停下说明，不用测试脚本冒充 runtime verification。

**步骤**
1. 给 agent 运行应用的方式+调试工具——完成标准：agent 能独立启动并操作应用
2. 写 feature map：每个功能填满三问——完成标准：任意功能可由描述唯一定位，不靠猜
3. 把操作封装为 CLI driver 并打包进 skill——完成标准：同一功能两次验证使用同一 driver
4. 让 agent 驱动真实应用并留证（点击→快照→截图/视频）——完成标准：每次改动有可查看的证据文件

**输出契约**：输出：feature map + CLI driver + 验证产物（截图/视频）。完成标准：review 者不看 diff 也能判断行为是否符合请求。

## B — 边界
不要用于：把「多写 e2e 测试」当成本卡的交付；CLI 命令是示例非规范，不得宣称通用命令集；feature map 粒度与证据充分性判据原书未给，默认按示例粒度并标注。

## 相关能力
- `verification-artifact-review` — 组合：本卡生产验证产物，V08 用产物做 review
- `formal-verification-selection` — 组合：本卡看集成行为，V09 查跑一遍回答不了的性质
- `verification-token-budget` — 组合：验证能力建成后，预算按 V10 配置
