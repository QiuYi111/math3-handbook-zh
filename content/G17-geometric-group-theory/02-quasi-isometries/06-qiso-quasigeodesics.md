---
title: 准测地线
---

::: definition def:qiso-quasi-geodesic (准测地线)
度量空间$X$中的**准测地线**是区间$I \subseteq \mathbb{R}$的一个准等距嵌入$\gamma \colon I \to X$。
:::

一个准等距嵌入将测地线映射为准测地线，后者可能有跳跃。准测地线不必接近某条测地线（@fig:qiso-spiral）。

::: figure fig:qiso-spiral {fig=g17-qiso-spiral width=1.0}
螺旋$\gamma(t) = t(\cos \log t, \sin \log t)$，其中$1 \leq t \leq T$且$T = e^{2\pi}$，以及从$\gamma(1)$到$\gamma(T)$的线段。(a) 整条曲线。虚线的端点是$\gamma(Te^{-\pi/2})$，在线段下方距离$0.2079 \, T$处。(b) 靠近$0$的部分，放大$e^{\pi} = 23.14$倍。它是同一条曲线，旋转了$\pi$。
:::

::: proposition prop:qiso-spiral (对数螺线)
设$\gamma \colon [1, \infty) \to \mathbb{R}^2$，且$\gamma(t) = t(\cos \log t, \sin \log t)$。则
$$ |s - t| \leq |\gamma(s) - \gamma(t)| \leq \sqrt2 \, |s - t| \qquad \text{for all } s, t \geq 1 , $$ {#eq:qiso-spiral}
所以$\gamma$是准测地线，取$L = \sqrt2$和$C = 0$。不存在常数$D$，使得对每个$T$，满足$1 \leq t \leq T$的点$\gamma(t)$都在从$\gamma(1)$到$\gamma(T)$的线段距离$D$以内。
:::

::: proof
由于$|\gamma(t)| = t$，三角不等式得到下界。导数$\gamma'(t) = (\cos \log t, \sin \log t) + (-\sin \log t, \cos \log t)$是两个正交单位向量的和，因此其长度为$\sqrt2$。这给出了上界。

设$T = e^{2\pi k}$，其中整数$k \geq 1$。则$\gamma(1) = (1, 0)$，且$\gamma(T) = (T, 0)$。点$\gamma(Te^{-\pi/2}) = (0, -Te^{-\pi/2})$到线段的距离至少为$e^{-\pi/2} T > 0.2 \, T$。
:::

在双曲平面中这种情况不会发生。第四章表明，一条在$\mathbb{H}^2$中的拟测地线其两端之间的测地线保持在距离之内，该距离仅依赖于$L$和$C$。

::: check chk:qiso-quasigeodesics
1. $t \mapsto (t, \sqrt{t})$、$t \geq 0$在平面上是拟测地线吗？$t \mapsto (t, t^2)$呢？
2. 一条路径在$\mathbb{Z}^2$中走$n$步向右，然后走$n$步向上。它是字度量下的测地线。其拐角点到连接两端点的线段在平面上的距离是多少？
:::
