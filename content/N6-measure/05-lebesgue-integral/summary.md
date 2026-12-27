---
title: 本章小结
---

- 简单函数$\varphi = \sum a_i \mathbf{1}_{A_i} \ge 0$的积分是$\sum a_i \mu(A_i)$，其中约定$0 \cdot \infty = 0$（@def:lint-simple-integral）。积分不依赖于函数的表示形式，并且具有线性性和单调性（@prop:lint-well-defined、@alg:lint-simple）。
- 可测函数$f \ge 0$的积分是$\int \varphi \, d\mu$在所有简单函数$0 \le \varphi \le f$上的上确界（@def:lint-nonnegative）。当简单函数递增趋于$f$时，它们的积分递增趋于$\int f \, d\mu$（@thm:lint-simple-increasing），因此积分是可加的（@thm:lint-additive）。
- 当$\mu = \sum w_k \delta_{x_k}$时，积分是求和$\sum w_k f(x_k)$，所以级数是计数测度下的积分（@prop:lint-counting）。
- 可测函数$f$在$\int |f| \, d\mu < \infty$（@def:lint-integrable）时可积，此时$\int f = \int f^+ - \int f^-$（@def:lint-integral）。积分具有线性性和单调性（@thm:lint-linear）。马尔可夫不等式给出$\mu\{|f| \ge t\}$的上界（@prop:lint-markov）；可积函数几乎处处有限（@prop:lint-finite-ae）；在零测集上改变函数值不改变积分（@prop:lint-zero-ae）。
- 黎曼可积的函数也勒贝格可积，且积分值相同（@thm:lint-riemann）；N3 中的积分也相同。反常积分是勒贝格积分，当且仅当它绝对收敛（@thm:lint-improper），所以$\sin x / x$在$(0, \infty)$上不可积（@prop:lint-sinc）。勒贝格和按函数值域分割（@alg:lint-level-sum）。
- 一个集合上的积分是 $\int_A f = \int f \mathbf{1}_A$（@def:lint-set-integral）。积分沿映射移动由 $\int g \, d(T_*\mu) = \int g \circ T \, d\mu$决定，勒贝格测度给出了平移和伸缩的规则（@prop:lint-translation）。可积函数在每小测度集合上的积分都很小（@thm:lint-absolute-continuity）。
- P1 中的期望是积分$\int X \, d\mathbb{P}$，而 P1 留给本卷的这一步是@thm:lint-simple-increasing（@sec:lint-link-p1）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\int f \, d\mu$ | $f$对$\mu$的积分 | @sec:lint-nonnegative |
| $\int_A f \, d\mu$ | $f$在可测集$A$上的积分 | @sec:lint-functional |
| $f^{+}$ | 正部 $\max(f, 0)$ | @sec:lint-integrable |
| $f^{-}$ | 负部 $\max(-f, 0)$ | @sec:lint-integrable |
