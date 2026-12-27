---
title: 保持每个圆不变的映射
---

设环面$\mathbb{T}^2$上的映射为$T(x, y) = (x, y + x)$。它是恒等映射与旋转的斜积，因此保持勒贝格测度$m$（@prop:mps-skew）。每个圆$\{x\} \times \mathbb{T}$都映入自身，且在圆上，$T$就是旋转$x$（@fig:edc-opening）。该系统不是遍历的：集合$[0, \frac12) \times \mathbb{T}$是不变的，其测度为$\frac12$。

对无理数$x$，旋转$x$是唯一遍历的（@thm:erg-rotation）。因此，对每个连续函数$f$和每个$y$，
$$ A_N f(x, y) = \frac1N \sum_{n = 0}^{N - 1} f(x, y + nx) \to \int_0^1 f(x, t) \, dt \qquad (x \notin \mathbb{Q}) . $$ {#eq:edc-opening}
极限不是$f$在环面上的积分，而是$f$在起点所在圆上的平均值。对有理数$x$，轨道是有限的，极限是在该轨道上的平均值。但所有有理数对应的圆的测度之和为$0$。

这里不变集构成的σ-代数是$\mathcal{I}$吗？对连续函数$f$，@thm:bkh-birkhoff和@eq:edc-opening表明$\mathbb{E}[f \mid \mathcal{I}](x, y) = \int_0^1 f(x, t) \, dt$几乎处处成立。它是$x$的函数。连续函数在$L^1(m)$中稠密，而条件期望在该空间上是压缩映射（@prop:cexp-contraction）。因此，对每个可积函数$f$，$\mathbb{E}[f \mid \mathcal{I}]$几乎处处是$x$的函数。取$f = 1_A$，使$A \in \mathcal{I}$成立：在零测集之外，$A$是若干圆的并。

所以该系统是一族遍历旋转，几乎每个$x$各对应一个，而测度$m$是圆上测度$\delta_x \times m$的平均：
$$ m(A) = \int_0^1 (\delta_x \times m)(A) \, dx . $$ {#eq:edc-circles}
这里$\delta_x$是狄拉克测度，第二个$m$是圆上的勒贝格测度。

对于一般系统，我们只知道σ-代数$\mathcal{I}$。其中的集合未必带有坐标，而单个部分的测度通常为$0$。是否每个系统仍然都能这样由遍历系统拼成？

对标准空间，答案是肯定的。首先，我们用数$\mathbb{E}[f \mid \mathcal{I}](x)$在$x$的各部分上构造测度。这对每个σ-代数$\mathcal{Y} \subseteq \mathcal{B}$都成立。然后点态遍历定理表明，这些测度几乎全都是遍历的。

::: check chk:edc-opening
1. 对本章的映射，无理数$x$和$x = 0$时，$f(x, y) = \cos 2\pi(y + 3x)$的平均值的极限分别是什么？
2. 设 $g(x, y) = x$。$\mathbb{E}[g \mid \mathcal{I}]$是多少？
3. 是否存在一个点 $(x, y)$，其轨道在环面上是稠密的？
:::
