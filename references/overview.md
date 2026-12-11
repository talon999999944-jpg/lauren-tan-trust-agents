# Book Overview — 参考材料（阶段 3 并入 Bundle）

# References — 有来源价值、但不独立执行的内容

> 阶段 3 交付映射: 本文件内容将写入 Bundle 的 book/overview.md 参考区或 book/glossary.md，coverage-audit.md 登记实际路径。

## R1 术语词典（glossary 34 条 → GLOSSARY）
g01 slop / g02 trust+frontier / g03 software factory（作者拒绝的框定）/ g04 Poteto pyramid / g05 code is memory / g06 each copy… / g07 gardening·organic architecture / g08 nuance tends to lead to slop / g09 categorically eliminate / g10 deterministic check / g11 comments are liabilities / g12 unsolicited Markdown / g13 verification artifacts / g14 runtime verification / g15 feature map / g16 formal verification / g17 TLA+ / g18 Lean / g19 Bombadil / g20 low/high trust loop / g21 automerge / g22 the new meta·coding machine / g23 prose / g24 directory structure is a form of context / g25 quick fixes considered harmful / g26 golden age of testing / g27 inner/outer loop / g28 revert rate / g29 Dune / 其余专名条目。
- 理由: 术语是理解与引用支撑，本身不是可执行方法；其中可执行部分已分别进入 V01-V16。

## R2 案例证据库（cases 44 条 → overview 证据区）
- firsthand: c01 个人 PR 68→3,127（合计 10,732）/ c02 6 个月 ramp-up / c03 review 3→300/天 / c05 useEffect 禁用 / c07 目录互斥 / c12 注释 65,824→1,227 / c14 lint 7→167 / c16-c25 验证层诸例。
- reported（Cursor，前公司）: c06 跨线程 import / c10-c11 timers 蔓延与 GC。
- reported（第三方 Cindy）: c26-c30，见 V10/V13 的归属限定。
- worked_example: c19 Settings CLI 三步（已用作 V07 的 A1 演练原型）。
- 理由: 案例是 verified 单元的 A1 证据，不独立成能力。

## R3 框定与前提类
- coding machines / Brett Taylor 周末重写 Google Maps（c04）: 背景对照，方法绑定弱。
- golden age of software testing（f23/g26 的前提部分）: 经济前提，已作为 V09/V10/V13 的 Boundary 引用，不独立成能力。
- Dune 作为约束载体（f13/p85）: 框架价值判断，已并入 V04/V05 的说明，单独立能力会与两者重复。
- trust frontier 曲线形状（f04/p05 的定性部分）: 作为 V01/V14 的限定引用；其量化缺口见 NR01。

## R4 原始度量快照（不独立成方法，作 V11 的数据附录）
个人月产 PR 序列 68/254/352/685/1,113/2,401/2,732/3,127；团队月 merge 809/1,784/4,203/5,648/10,926（合计 23,370）；约每天一个 stable release；10 月 227 人贡献 ≥1 PR。口径缺口见 NR09。
