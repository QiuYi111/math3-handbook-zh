---
title: 本章小结
---

- $\mathrm{MA}(\kappa)$说明：对每个ccc偏序集和至多$\kappa$个稠密集，存在一个与它们全都相交的滤子（@def:itma-ma）。它对$\kappa = \aleph_0$成立，对$\kappa = 2^{\aleph_0}$不成立（@prop:itma-bounds）。大小至多为$\kappa$的偏序集就足够了（@lem:itma-small）。
- 在$\mathrm{MA}(\kappa)$下，$\kappa$个零测集的并仍是零测集（@thm:itma-null），$\kappa$个微集的并仍是微集（@thm:itma-meager）。
- 在$\mathrm{MA}(\aleph_1)$下不存在Suslin线（@thm:itma-suslin），并且两个ccc偏序集的乘积仍具有ccc（@thm:itma-product）。
- 在$\mathrm{MA}(\kappa)$下，$\omega$的一个子集编码了一个大小为$\kappa$的几乎不相交族的子集。所以$2^\kappa = 2^{\aleph_0}$（@thm:itma-almost-disjoint），并且在MA下连续统是正则的（@cor:itma-regular）。
- 两步迫近合为一步，其条件为$\mathbb{P} * \dot{\mathbb{Q}}$（@thm:itma-two-step）。两步都具有ccc，给出合为一步后的ccc（@thm:itma-ccc-two-step）。
- 有限支撑迭代保持ccc（@thm:itma-ccc-iteration）。如果长度是正则不可数的，则小集在最后一步之前出现（@lem:itma-reals-last-stage）。
- 通过簿记（@lem:itma-bookkeeping，@alg:itma-bookkeeping），迭代得到满足$2^{\aleph_0} = \kappa$（@thm:itma-solovay-tennenbaum）的MA模型。所以若ZFC一致，则它不能决定Suslin假设（@cor:itma-suslin-independent）。
- $\aleph_1 \le \mathfrak{p} \le \mathfrak{t} \le \mathfrak{b} \le \mathfrak{d} \le 2^{\aleph_0}$（@thm:itma-inequalities），并且在MA下最后四个符号取等号（@prop:itma-ma-characteristics）。
- PFA 和 MM 要求更多的偏序集都有滤子（@def:itma-pfa）。两者都蕴含$2^{\aleph_0} = \aleph_2$。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathrm{MA}(\kappa)$, $\mathrm{MA}$ | 对$\kappa$个稠密集的马丁公理，以及对全体$\kappa < 2^{\aleph_0}$的马丁公理 | @sec:itma-axiom |
| $\mathbb{A}_\varepsilon$ | 测度小于$\varepsilon$的开集构成的偏序集 | @sec:itma-category-measure |
| $\mathbb{P}_T$ | 把树$T$倒过来得到的偏序集 | @sec:itma-consequences |
| $A_x$ | 由$x \in 2^\omega$给出的二叉树分支 | @sec:itma-consequences |
| $\dot{\mathbb{Q}}$ | 偏序集的名称 | @sec:itma-two-step |
| $\mathbb{P} * \dot{\mathbb{Q}}$ | 两步迭代 | @sec:itma-two-step |
| $G * H$ | 两步$G$与$H$的脱殊滤子 | @sec:itma-two-step |
| $\operatorname{supp}(p)$ | 条件$p$的支撑 | @sec:itma-iteration |
| $i_{\beta\alpha}$ | $\mathbb{P}_\beta$到$\mathbb{P}_\alpha$的嵌入 | @sec:itma-iteration |
| $G_\beta$ | $G$到前$\beta$步的限制 | @sec:itma-iteration |
| $f \le^* g$, $A \subseteq^* B$ | 除有限多个例外外成立 | @sec:itma-characteristics |
| $\mathfrak{p}$, $\mathfrak{t}$ | 伪交数与塔数 | @sec:itma-characteristics |
| $\mathfrak{b}$, $\mathfrak{d}$ | 有界数与支配数 | @sec:itma-characteristics |
