---
title: 什么使希尔伯特变换特殊
---

$H$与平移可交换，与伸缩$f \mapsto f(r \, \cdot)$（$r > 0$）可交换，与反射$f \mapsto f(- \, \cdot)$反可交换。这三条性质把$H$确定到相差一个常数因子。

::: proposition prop:hht-characterization (对称性的刻画) {lean="none: Mathlib has no Hilbert transform"}
设$T$是复空间$L^2(\mathbb{R})$上的有界线性算子，它与所有平移可交换，也与所有伸缩$r > 0$可交换。

1. 存在$a, b \in \mathbb{C}$，使得$T = aI + bH$。
2. 若对所有$f$都有$T(f(- \, \cdot)) = -(Tf)(- \, \cdot)$，则$T = bH$。
:::

证明是@exr:hht-characterization。与平移可交换的有界算子是：把$\hat f$乘以一个有界函数$m$。伸缩迫使其满足$m(r \xi) = m(\xi)$，其中$r > 0$。所以$m$在每条半直线上是常数，只剩两个常数可以自由选取。

::: example ex:hht-half-line (到正频率的投影)
符号为$1_{(0, \infty)}$的算子$P$与平移、伸缩都可交换。所以它的形式为$aI + bH$。符号在两条半直线上的取值给出$a - ib = 1$和$a + ib = 0$。所以$a = \frac12$，$b = \frac i2$，$P = \frac12 (I + iH)$。因此，当$1 < p < \infty$时，$P$在$L^p(\mathbb{R})$上有界。但它在$L^1$的范数下无界，因为$H$无界。
:::

在$\mathbb{R}^n$中，当$n \ge 2$时，起反射作用的是正交映射。取$L^2(\mathbb{R}^n)$上的$n$个有界算子，它们与平移、伸缩可交换，并且在正交映射下的变化就像向量的坐标。它们是Riesz变换族的一个倍数。第4章研究这些算子。

::: check chk:hht-characterization
1. 哪些算子与平移、与以$r > 0$为尺度的伸缩、以及与反射都可交换？
2. 平移$f \mapsto f(\cdot - 1)$与所有平移都可交换。@prop:hht-characterization中的哪个假设不成立？
:::
