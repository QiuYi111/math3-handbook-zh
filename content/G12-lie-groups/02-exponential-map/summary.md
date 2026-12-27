---
title: 本章小结
---

- 若$[X, Y] = 0$，则$\exp X \exp Y = \exp(X + Y)$（@lem:gexp-commuting）。$\mathbb{R}^n$的一个离散子群具有线性无关的基向量（@lem:gexp-discrete）。因此，一个连通的阿贝尔李群是$T^k \times \mathbb{R}^{n - k}$（@thm:gexp-abelian）。
- $\exp X(t)$的左速度是$\beta(\operatorname{ad} X) X'$，具有$\beta(z) = (1 - e^{-z})/z$（@thm:gexp-derivative）。因此$\exp$在$X$处是局部微分同胚，当且仅当$\operatorname{ad} X$没有特征值$2\pi i k$对应整数$k \ne 0$（@cor:gexp-regular）。
- 若$C(|X| + |Y|) < \ln 2$对一个范数满足$|[X, Y]| \le C|X||Y|$，则$\exp X \exp Y = \exp(X * Y)$。这里$X * Y$是一个积分（@thm:gexp-bch-integral），以及一个带余项上界（@thm:gexp-dynkin）的括号级数。它从@eq:gexp-low开始。对于幂零李代数，它是有限的，并且对所有$X$和$Y$（@prop:gexp-nilpotent）成立。
- 两个李群局部同构当且仅当它们的李代数同构（@cor:gexp-local-group）。
- 第一类与第二类坐标是$e$附近的坐标图（@prop:gexp-coordinates）。在第一类坐标中，乘积、逆以及所有同态都是解析的（@prop:gexp-analytic）。
- 连续同态是光滑的（@thm:gexp-continuous-smooth），因此李群的光滑结构由其拓扑决定（@cor:gexp-unique-smooth）。
- 一个李群没有小子群（@prop:gexp-no-small-subgroups）。一个局部紧致群在某个开子群上是李群的极限（@thm:gexp-gleason-yamabe）。
- 递推计算$X * Y$（@prop:gexp-recursion）的部分。分裂方法的误差阶为$h$，对称分裂方法的误差阶为$h^2$（@prop:gexp-splitting）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\exp X$ | $G$在$X \in \mathfrak{g}$点的指数映射 | @sec:gexp-abelian |
| $g^{-1} g'$ | 曲线$g(t)$在$G$中的左速度 | @sec:gexp-derivative |
| $\beta(z)$ | $(1 - e^{-z})/z$的幂级数展开 | @sec:gexp-derivative |
| $\ell(w)$ | $\log w/(w - 1)$在$1$处的幂级数 | @sec:gexp-bch |
| $X * Y$ | $\mathfrak{g}$中的元素$\log(\exp X \exp Y)$，由级数给出 | @sec:gexp-bch |
| $Z_n$ | $X * Y$的$n$次部分 | @sec:gexp-bch |
| $\kappa(z)$ | $\frac{z}{2} \coth \frac{z}{2}$的幂级数展开 | @sec:gexp-computing |
