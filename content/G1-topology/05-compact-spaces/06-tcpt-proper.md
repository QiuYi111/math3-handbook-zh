---
title: 正常映射
---

一个连续映射会将紧集映为紧集。有些映射也能将紧集拉回为紧集，这类映射的行为类似于紧空间之间的映射。

::: definition def:tcpt-proper (正常映射)
连续映射$f \colon X \to Y$称为**正常映射**，如果对每个紧集$K \subseteq Y$，原像$f^{-1}(K)$都是紧集。
:::

::: lean def:tcpt-proper
:::

一些例子：

- 从紧空间到豪斯多夫空间的连续映射是正常映射。集合$f^{-1}(K)$是闭集，因为$K$是闭集，而紧空间的闭子集是紧集。
- $X$的闭子集$F$的包含映射是正常映射，因为$F \cap K$在$K$中是闭集。
- 次数至少为$1$的多项式映射$p \colon \mathbb{R} \to \mathbb{R}$是正常映射。当$|x| \to \infty$时，有$|p(x)| \to \infty$，因此有界集的原像有界，闭集的原像也是闭集。
- 常值映射$\mathbb{R} \to \mathbb{R}$不是正常映射，$x \mapsto e^x$也不是：$[0, 1]$的原像是$(-\infty, 0]$。

@fig:tcpt-proper比较了一个正常映射和一个非正常映射。

::: figure fig:tcpt-proper {fig=g1-tcpt-proper width=0.9}
左图：函数$x^3 - x$的图像。垂直轴上区间$[-1, 1]$的原像是在水平轴上一个有界闭集，已标出。右图：函数$\arctan x$的图像。区间$[-2, 2]$的原像是整个实数轴，它不是紧集。
:::

::: proposition prop:tcpt-proper-closed (正常映射是闭映射)
设$f \colon X \to Y$是恰当映射，且$Y$是局部紧豪斯多夫空间。则$f$是闭映射。
:::

::: proof
设$C \subseteq X$是闭的，且设$y$是$f(C)$的闭包中的一点。取开的$U$与紧的$K$，满足$y \in U \subseteq K$。集合$C \cap f^{-1}(K)$在紧集$f^{-1}(K)$中是闭的，因此它是紧的，而它的像$f(C) \cap K$是紧的，因而它在$Y$中是闭的。关于$y$的每个开集$W$给出关于$y$的开集$W \cap U$，它在$K$的一点处与$f(C)$相交。因此$y$位于$f(C) \cap K$的闭包中，而该闭包就是$f(C) \cap K$。从而$y \in f(C)$，并且$f(C)$是闭的。
:::

::: lean prop:tcpt-proper-closed
:::

恰当映射具有紧致纤维$f^{-1}(y)$，因为单点是紧致的。其逆命题不成立。映射$\arctan \colon \mathbb{R} \to \mathbb{R}$是单射，因此每个纤维至多含有一个点，但它不是恰当映射。它也不是闭映射：它的像$(-\pi/2, \pi/2)$不是闭集。@exr:tcpt-closed-fibres表明，具有紧致纤维的闭映射是恰当映射。因此，对于良好空间，恰当映射就是具有紧致纤维的闭映射。

恰当映射也适用于单点紧化。连续映射$f \colon X \to Y$可延拓为$f^* \colon X^* \to Y^*$，且满足$f^*(\infty) = \infty$。当$X$和$Y$是局部紧豪斯多夫空间时，$f^*$连续当且仅当$f$是恰当映射，因为$\infty$的开邻域就是紧集的补集。换句话说，恰当映射把趋于无穷的点映射到趋于无穷的点。

::: check chk:tcpt-proper
1. 映射$\mathbb{R}^2 \to \mathbb{R}$（$(x, y) \mapsto x^2 + y^2$）是恰当映射吗？$(x, y) \mapsto x$呢？
2. 证明两个恰当映射的复合也是恰当映射。
3. 证明一个同胚是恰当的。
:::
