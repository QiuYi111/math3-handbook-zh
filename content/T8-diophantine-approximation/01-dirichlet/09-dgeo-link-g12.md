---
title: 链接：近似与格点空间
---

本节面向G12李群的读者。后面的章节不依赖本节。当对角矩阵群移动格$\Lambda_A$时，$A$的逼近性质就显现出来。

## 近似与格点空间 {#sec:dgeo-link-lattices link=G12}

设$N = m + n$。$\mathbb{R}^N$中所有余体积为$1$的格构成的空间$X_N$是商空间$SL(N, \mathbb{R})/SL(N, \mathbb{Z})$（G12，@def:mahl-space-of-lattices）。对于实$n \times m$矩阵$A$，由@eq:dgeo-lattice-of-system定义的格$\Lambda_A$是$X_N$中的一个点。对于$t \geq 0$，设$g_t$是$\mathbb{R}^m \times \mathbb{R}^n$的线性映射$g_t(x, y) = (e^{-nt}x, e^{mt}y)$。它的行列式是$1$，所以它会移动$X_N$中的点。

::: theorem thm:dgeo-dani (达尼对应) {lean="none: Mathlib has neither the space of lattices nor Mahler's criterion"}
一个实$n \times m$矩阵$A$是极坏逼近的，当且仅当轨道$\{ g_t\Lambda_A : t \geq 0 \}$在$X_N$中有紧的闭包。
:::

::: proof
令$T = e^t$。$\Lambda_A$的一个非零向量是$(q, Aq - p)$，其中$(q, p) \neq (0, 0)$，它在$g_t$下的像是$(T^{-n}q, T^m(Aq - p))$。因此，由@lem:dgeo-bad-box，$A$是极坏逼近的，当且仅当存在$\delta > 0$>0，使得对所有非零$v \in g_t\Lambda_A$和所有$t \geq 0$都有$|v|_\infty \geq \delta$。由于$|v|_\infty \leq |v|_2 \leq \sqrt N\,|v|_\infty$，这里可以使用长度。根据马勒判别法（G12，@thm:mahl-mahler），这等价于闭包是紧的。
:::

G12，@thm:mahl-dani讨论了$m = n = 1$并给出了精确常数。丹尼证明了一般情形[@dani1985]。

::: check chk:dgeo-link-lattices
1. 设$m = n = 1$和$A = 0$。哪一个向量$g_t\Lambda_A$趋近于$0$？
2. 本章中的哪个结论说明$\Lambda_A$的轨道有界当且仅当$\Lambda_{A^{\mathsf T}}$的轨道有界？
:::
