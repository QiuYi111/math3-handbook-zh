---
title: 本章小结
---

- 度量空间中的序列，当它的项彼此靠近时是柯西序列：对所有$m, n \ge N$，有$d(x_m, x_n) < \varepsilon$（@def:cmpl-cauchy）。每个收敛序列都是柯西序列，每个柯西序列都有界（@prop:cmpl-cauchy-bounded）。像等比数列那样缩短的步骤给出柯西序列（@prop:cmpl-geometric-steps）。
- 序列是否为柯西序列取决于度量，而不仅取决于它的开集。$\mathbb{R}$上的反正切度量与通常度量等价，但它有柯西序列$x_n = n$，却没有极限。
- 一个度量空间，如果它的每个柯西序列都收敛，就称为完备的（@def:cmpl-complete）。空间$\mathbb{R}$和$\mathbb{R}^m$是完备的，而$\mathbb{Q}$和$(0, 1)$不完备。完备空间的子集完备，当且仅当它是闭集（@thm:cmpl-closed-subspace）。
- 有界函数空间$B(X)$在一致距离下是完备的（@thm:cmpl-bounded-functions），$C[a, b]$、$\ell^\infty$和$\ell^2$也是如此。空间$C[0, 1]$在$L^1$距离下不完备（@prop:cmpl-l1-incomplete）。
- 在完备空间中，一串非空闭集若相互嵌套且直径趋于$0$，则有且仅有一个公共点（@thm:cmpl-cantor-intersection）。每一个条件都是必需的。
- $X$的完备化是一个完备空间$\widehat{X}$，其中$X$以等距嵌入的方式映射到一个稠密子集（@def:cmpl-completion）。每个度量空间都有一个这样的完备化，它由柯西序列的等价类（@thm:cmpl-completion-exists）构成，且在固定$X$的情况下，其完备化是唯一的。
- 从稠密集到完备空间的一致连续映射，可以唯一地延拓为全空间上的连续映射（@thm:cmpl-extension）。由此，$2^q$从有理数延拓为$\mathbb{R}$上的$2^x$。
- $\mathbb{Q}$在通常距离下的完备化是$\mathbb{R}$，在$p$-进距离下的完备化是$p$-进数域$\mathbb{Q}_p$（@def:cmpl-p-adic-numbers）。在$\mathbb{Q}_5$中，数$-1$有平方根（@prop:cmpl-hensel-five），其各位数字由@alg:cmpl-hensel逐位计算。

## 记号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\widehat{X}$ | 度量空间$X$的完备化，即一个完备空间，其中$X$稠密 | @sec:cmpl-completion |
| $[x_n]$ | 柯西序列$(x_n)$的类，即与它距离趋于 0 的序列的类 | @sec:cmpl-completion |
| $\mathbb{Q}_p$ | $p$-进数域，$\mathbb{Q}$对于$p$-进距离的完备化 | @sec:cmpl-reals-padics |
| $\mathbb{Z}_p$ | $p$-进整数环，$\mathbb{Q}_p$的闭单位球 | @sec:cmpl-reals-padics |
