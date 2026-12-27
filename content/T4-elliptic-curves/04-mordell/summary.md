---
title: 本章小结
---

- 莫德尔定理：$E(\mathbb{Q}) \cong \mathbb{Z}^r \times E(\mathbb{Q})_{\mathrm{tors}}$（@thm:mord-mordell，@def:mord-rank）。
- 仅有有限个有理数具有有界高度，一个点的朴素高度是 $h(x)$（@prop:mord-finite-height，@def:mord-naive-height）。
- 三个高度性质和一个有限的$\Gamma/2\Gamma$使得$\Gamma$有限生成（@thm:mord-descent）。朴素高度具有这三个性质，由$\Phi$与$\Psi$的结式（预解式）可得（@thm:mord-height-lemmas）。
- 在$y^2 = x^3 + ax^2 + bx$上，2-同源及其对偶复合得到2（@prop:mord-two-isogeny）。映射$\alpha$的值只取$b$的因数，并且$2^r = |\alpha(\Gamma)|\,|\bar{\alpha}(\bar{\Gamma})|/4$（@prop:mord-alpha-image、@thm:mord-weak、@prop:mord-index-formula）。
- 一般情形转化为分裂域（@lem:mord-kernel），韦伊定理涵盖数域（@thm:mord-weil）。
- 典范高度$\lim h(2^nP)/4^n$是二次型，恰好在一个点属于挠群时取零；对$y^2 + y = x^3 - x$上的$(0, 0)$，其值为$0.0511114$（@prop:mord-canonical-quadratic）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $r$ | 椭圆曲线群$E(\mathbb{Q})$（定义在$\mathbb{Q}$上）的秩 | @sec:mord-statement |
| $H(x)$ | 最简分数$p/q$的高度$\max(\lvert p \rvert, \lvert q \rvert)$ | @sec:mord-heights |
| $h(x)$ | 有理数的对数高度$\log H(x)$，以及点的朴素高度$h(x(P))$ | @sec:mord-heights |
| $T$ | $y^2 = x^3 + ax^2 + bx$上阶为2的点$(0, 0)$ | @sec:mord-weak |
| $\bar{E}$ | 与$y^2 = x^3 + ax^2 + bx$通过2-同源相配的曲线$y^2 = x^3 - 2ax^2 + (a^2 - 4b)x$ | @sec:mord-weak |
| $\phi$ | 从$y^2 = x^3 + ax^2 + bx$到$y^2 = x^3 - 2ax^2 + (a^2 - 4b)x$的2-同源 | @sec:mord-weak |
| $\psi$ | 从$y^2 = x^3 - 2ax^2 + (a^2 - 4b)x$回到$y^2 = x^3 + ax^2 + bx$的2-同源 | @sec:mord-weak |
| $\alpha(P)$ | 从$E(\mathbb{Q})$到$\mathbb{Q}^\times/\mathbb{Q}^{\times 2}$的映射：把点映到其$x$-坐标所在的类 | @sec:mord-weak |
| $\hat{h}(P)$ | 点$P$的典范高度，即$h(2^n P)/4^n$的极限 | @sec:mord-canonical |
