---
title: 本章小结
---

- 一个有$n$个顶点的测地多边形，其面积为$(n - 2) \pi$减去各内角之和（@prop:fuch-triangle-area，@cor:fuch-polygon-area）。
- 迹决定$\operatorname{PSL}(2, \mathbb{R})$中的一个元素是椭圆型、抛物型还是双曲型。一个群是 Fuchs 群，即离散群，当且仅当它恰当地不连续地作用在$H$上。此时它的稳定子群是有限循环群（@prop:fuch-trace-types，@def:fuch-fuchsian，@thm:fuch-discrete）。
- 狄利克雷域是一个凸的基本域。它的边配对生成群（@def:fuch-dirichlet-domain，@lem:fuch-bisector，@thm:fuch-dirichlet，@def:fuch-side-pairing，@prop:fuch-pairings-generate）。对于模群，它就是模域，一个具有$S$和$T$移动的算法可将每个点送入其中（@prop:fuch-modular-domain，@alg:fuch-reduce）。
- 若每个顶点循环的角之和为$\frac{2 \pi}{m}$，则带有边配对的多边形是紧致的基本区域。这些关系来自各个循环（@thm:fuch-poincare-polygon）。因此，对每个亏格$g \geq 2$都有相应的曲面，也有三角群（@prop:fuch-triangle-groups）。
- 该面积为$2 \pi (2g - 2 + s + \sum (1 - \frac{1}{m_i}))$，对应签名$(g; m_1, \dots, m_r; s)$（@def:fuch-cusp,@def:fuch-signature,@thm:fuch-area）。最小面积为$\frac{\pi}{21}$，对应$(0; 2, 3, 7)$（@prop:fuch-least-area）。因此，一个亏格为$g \geq 2$的紧致曲面最多有$84(g - 1)$个自同构（@prop:fuch-hurwitz-area）。
- $H/\Gamma$是一个黎曼面，若$\Gamma$在模群中具有有限指数（@thm:fuch-quotient，@def:fuch-modular-curve），则加上尖点后是紧致的。$X(1)$由$\mathbb{P}^1$经$j$得到（@prop:fuch-j-invariant）。$X(\Gamma)$的亏格由其指数、椭圆点以及尖点决定（@thm:fuch-genus-formula，@alg:fuch-genus）。$X_0(11)$的亏格为$1$（@prop:fuch-x011）。
- 环面在双全纯映射下的等价类，对应于$H/\operatorname{PSL}(2, \mathbb{Z})$（@prop:fuch-moduli-tori）中的点。当$g \geq 2$时，存在$3g - 3$个独立的全纯二次微分（@prop:fuch-moduli-count）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Gamma_p$ | $p$在$\Gamma$中的稳定子 | @sec:fuch-groups |
| $\Gamma(N)$, $\Gamma_0(N)$ | $N$级同余群 | @sec:fuch-groups |
| $D_p$ | 中心为$p$的狄利克雷域 | @sec:fuch-dirichlet |
| $S$, $T$ | 兰兰和本的映射 $-1/z$ 和 $z + 1$ | @sec:fuch-dirichlet |
| $\Delta(p, q, r)$ | 角度为$\frac{\pi}{p}$、$\frac{\pi}{q}$、$\frac{\pi}{r}$的三角群 | @sec:fuch-polygon |
| $X(\Gamma)$、$X_0(N)$、$X(N)$ | 群$\Gamma$、$\Gamma_0(N)$、$\Gamma(N)$的模曲线 | @sec:fuch-quotients |
| $\mathcal{M}_g$ | 具有亏格 $g$ 的紧黎曼面的模空间 | @sec:fuch-moduli |
| $\mathcal{T}_g$ | 亏格$g$的泰希米勒空间 | @sec:fuch-moduli |
