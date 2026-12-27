---
title: 在一点处把空间翻转
---

在$\mathbb{R}^n$中，映射$s_p(x) = 2p - x$是保持$p$的等距变换，且在此处的导数为$-1$。其他模型空间中也存在这样的映射：
$$ s_p(x) = 2 \langle x, p \rangle p - x \ \text{ on } S^n , \qquad s_p(x) = -2 \langle x, p \rangle_L \, p - x \ \text{ on } \mathbb{H}^n . $$ {#eq:rsym-models}
这里$\mathbb{H}^n$是双曲面$\langle x, x \rangle_L = -1$。这两个映射都是线性的，并保持该形式、点$p$和模型。在垂直于$p$的向量上，它们的作用是$-1$。在@fig:rsym-opening（c）的圆盘中，中心的对称是$z \mapsto -z$。

下一个空间贯穿本章。

::: example ex:rsym-inverse (正定矩阵)
设$\mathcal{P}_n$为正定对称$n \times n$矩阵的集合。它是对称矩阵向量空间$\operatorname{Sym}(n)$中的开集。因此，$A \in \mathcal{P}_n$处的切向量是一个矩阵$V \in \operatorname{Sym}(n)$。用下式来度量它
$$ |V|_A^2 = \operatorname{tr} \big( (A^{-1} V)^2 \big) = \operatorname{tr} \big( (A^{-1/2} V A^{-1/2})^2 \big) , $$
它对$V \ne 0$为正。对于$n = 1$，这就是$(0, \infty)$的度量$\frac{dx^2}{x^2}$，而$x$到$y$的距离是$|\log \frac{y}{x}|$。

映射$S(A) = A^{-1}$把$\mathcal{P}_n$映到自身。它有一个不动点：由$A^2 = 1$和$A > 0$得$A = 1$。它在$A$处的导数是$dS_A(V) = -A^{-1} V A^{-1}$，且$|dS_A(V)|_{A^{-1}}^2 = \operatorname{tr} \big( (V A^{-1})^2 \big) = |V|_A^2$。因此$S$是等距变换，在点$1$处其导数为$V \mapsto -V$。矩阵求逆在$1$处把该空间翻转，正如$x \mapsto \frac{1}{x}$在$(0, \infty)$上所做的那样。
:::

这个条件有多强？设一个曲面在每个点处都有导数为$-1$的等距变换。若$m$是从$x$到$y$的最短测地线的中点，则$m$处的等距变换交换$x$和$y$。因此，$x$和$y$处的高斯曲率相同。这样的曲面具有常曲率。

在更高维中，同样的论证表明所有点都相同，但并非所有平面都相同。空间$\mathcal{P}_n$对某些平面有$K = 0$，对其他平面有$K < 0$。

本章回答三个问题。度量的哪个局部性质对应这种对称（第11.3节）？哪些代数数据描述所有这样的空间（第11.4至11.6节）？这对矩阵计算有什么帮助（第11.7至11.9节）？

::: check chk:rsym-opening
1. 验证$s_p$在@eq:rsym-models作用下于$S^n$上保持内积。它的不动点是什么？
2. 在$\mathbb{R}^3$中的圆柱面上，是否每一点都有导数为$-1$的等距变换？
3. 求$\mathcal{P}_n$的一个等距变换，它以$4 \cdot 1$为不动点，且在该处的导数为$-1$。
:::
