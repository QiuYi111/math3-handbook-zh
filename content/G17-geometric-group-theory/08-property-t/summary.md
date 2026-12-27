---
title: 本章小结
---

- 若每个带有$(S, \varepsilon)$-不变向量的酉表示都有一个固定向量$\neq 0$（@def:kazh-pair），则$(S, \varepsilon)$是$G$的一个 Kazhdan 对。$G$具有性质 (T)，如果它有这样的对（@def:kazh-property-t）。此时固定向量接近于那个几乎不变的向量（@lem:kazh-near）。
- 具有性质 (T) 的群是有限生成的（@thm:kazh-generated），且其阿贝尔化是有限的（@cor:kazh-abelian）。如果它是顺从的，则它是有限的（@thm:kazh-amenable）。
- 对于有限生成的群，性质 (T) 等价于：每个作用在希尔伯特空间上的仿射等距作用都有不动点（@thm:kazh-delorme-guichardet）。因此，该群在无反向作用的每棵树上都固定一个顶点（@cor:kazh-fa）。
- 如果链环图连通，且 $\lambda_1 > \frac12$，则 $G$ 具有性质 (T)（@thm:kazh-zuk，@cor:kazh-triangular）。一个有着七个生成元的无限群就是例子（@ex:kazh-seven）。
- $\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$ 与 $\mathbb{Z}^2$ 这对组合具有相对性质 (T)（@thm:kazh-relative）。由有界生成可得 $SL(3, \mathbb{Z})$ 具有性质 (T)（@thm:kazh-sl3）。
- 具有性质 (T) 的群，其有限商在阶数趋于无穷时构成扩张族（@thm:kazh-margulis）。
- 若 $\Delta^2 - \varepsilon\Delta$ 是 $\mathbb{R}[G]$ 中的平方和，则 $G$ 具有性质 (T)（@prop:kazh-ozawa）。数值解的一个小误差只付出很小的误差代价（$\varepsilon$）（@prop:kazh-rounding）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{H}^G$ | $\mathcal{H}$ 中被 $G$ 固定的向量 | @sec:kazh-pairs |
| $\alpha(g)$ | 仿射等距 $x \mapsto \pi(g)x + b(g)$ | @sec:kazh-affine |
| $b(g)$ | 余循环，$0$在$\alpha(g)$下的像 | @sec:kazh-affine |
| $L(S)$ | 集合 $S$ 的链环图 | @sec:kazh-zuk |
| $\lambda_1$ | $1 - A$ 的最小正特征值 | @sec:kazh-zuk |
| $\mu_v$ | 向量 $v$ 在环面 $\mathbb{T}^2$ 上的度量 | @sec:kazh-sl3 |
| $e(x)$ | 数字 $e^{2\pi ix}$ | @sec:kazh-sl3 |
| $\Gamma(G/N)$ | 商群 $G/N$ 的凯莱图 | @sec:kazh-expanders |
| $\mathbb{R}[G]$ | $G$的群环 | @sec:kazh-computer |
| $\Delta$ | 群环中的元素 $\lvert S \rvert - \sum_{s \in S} s$ | @sec:kazh-computer |
