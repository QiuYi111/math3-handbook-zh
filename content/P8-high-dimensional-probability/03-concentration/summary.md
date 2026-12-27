---
title: 本章小结
---

- 球面 $S^{n-1}$ 上的球帽 $\langle \xi, u \rangle \ge \varepsilon$ 的测度至多为 $e^{-n\varepsilon^2/2}$（@prop:cms-cap）。@alg:cms-cap 给出了它的计算。
- 浓度函数$\alpha(t)$给出了一个集合的$t$-邻域之外部分的测度上界，而该集合的测度至少占一半（@def:cms-concentration-function）。它是$\mu(f \ge Mf + t)$在所有$1$-Lipschitz 函数上的最优上界（@prop:cms-equivalence）。对于高斯尾部，中位数与均值只相差一个常数倍（@lem:cms-median-mean）。
- 对于$\mathbb{R}^n$上的任意$L$-Lipschitz 函数$f$，都有$\mathbb{P}(f(g) - \mathbb{E} f(g) \ge t) \le e^{-2t^2/(\pi^2L^2)}$，且与维数无关（@thm:cms-gauss）。
- 对于球面上的$1$-Lipschitz $f$，有$\mathbb{P}(\lvert f(\theta) - \mathbb{E} f(\theta) \rvert \ge t) \le 2e^{-cnt^2}$（@thm:cms-sphere）。
- 球面上球帽的邻域最小（@thm:cms-sphere-isoperimetry），高斯空间中半空间的邻域也最小（@thm:cms-gauss-isoperimetry）。由此得到$\gamma^n$上$\alpha(t) = 1 - \Phi(t)$的结论。
- 符号立方体在汉明距离下的波动量级为$\sqrt n$（@prop:cms-cube）。高斯空间中的利普希茨像，例如立方体$[0, 1]^n$和球体，继承了集中性（@prop:cms-lipschitz-image）。
- 随机投影到$m$维，会把固定的长度乘以近似$\sqrt{m/n}$（@thm:cms-projection）。对于$N$个点和误差$\varepsilon$，维度达到$\varepsilon^{-2} \log N$的量级就足够了（@cor:cms-few-dimensions）。
- $\lVert g \rVert_p$的相对波动至多为$n^{-1/2}$的量级（当$p \le 2$时），或$n^{-1/p}$的量级（当$2 < p < \infty$时）（@prop:cms-lp）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Phi$ | $N(0, 1)$的分布函数 | @sec:cms-isoperimetry |
| $A_t$ | 集合 $A$ 的开 $t$ 邻域 | @sec:cms-function |
| $\alpha(t)$ | 浓度函数 | @sec:cms-function |
| $Mf$ | $f$的中位数 | @sec:cms-function |
| $P$ | 向一个随机子空间的投影 | @sec:cms-projection |
