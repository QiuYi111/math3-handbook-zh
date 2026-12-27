---
title: 本章小结
---

- 佩尔方程是$x^2 - d y^2 = 1$，其中$d$是一个正的非平方数（@def:pell-equation）。它的解是$\mathbb{Z}[\sqrt d]$中范数为1的数$x + y\sqrt d$，布拉马古普塔的组合法则可以相乘这些解（@prop:pell-composition）。
- $x^2 - d y^2 = \pm 1$的每个正解都是$\sqrt d$的连分数渐近分数，并且$p_n^2 - d q_n^2 = (-1)^{n+1} Q_{n+1}$（@lem:pell-norm-q）。这些解是周期末尾的渐近分数$p_{jk-1}/q_{jk-1}$（@thm:pell-from-cf），因此解总是存在的（@thm:pell-existence）。
- 基本解$\varepsilon = x_1 + y_1\sqrt d$是最小的解（@def:pell-fundamental）。所有解都是$\pm\varepsilon^n$（@thm:pell-all-solutions），且满足$u_{n+1} = 2x_1 u_n - u_{n-1}$（@prop:pell-recurrence）。
- 查克拉瓦拉法把当前三元组$a^2 - d b^2 = k$与$m^2 - d$组合，再除以$k^2$（@prop:pell-chakravala，@alg:pell-chakravala）。它比连分数法用更少的步骤求得基本解。
- 负佩尔方程$x^2 - d y^2 = -1$可解，当且仅当$\sqrt d$的周期为奇数；此时它的最小解的平方等于$\varepsilon$（@thm:pell-negative）。方程$x^2 - d y^2 = N$的解分为有限多个类，每类都有一个代表元位于某个有界区间内（@prop:pell-general-classes）。
- 牛群问题导出$h^2 - 410286423278424\, t^2 = 1$，它的最小解给出的答案有206545位数字。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{Z}[\sqrt d]$ | 由数$x + y \sqrt{d}$构成的环，其中$x$和$y$为整数 | @sec:pell-composition |
| $N(x + y\sqrt d)$ | $x + y\sqrt{d}$的范数$x^2 - d y^2$ | @sec:pell-composition |
| $x_1 + y_1\sqrt d$ | $x^2 - d y^2 = 1$的基本解，也记为$\varepsilon$ | @sec:pell-all |
