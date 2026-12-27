---
title: Mahler准则
---

在前两节中，群是给定的，我们研究它的商。现在我们转向商中的点：它们是$\mathbb{R}^n$中的格，我们要问一组格什么时候是有界的。

::: definition def:mahl-space-of-lattices (格空间)
**幺模格空间**是$X_n = SL(n, \mathbb{R})/SL(n, \mathbb{Z})$。点$g\,SL(n, \mathbb{Z})$是格$g\mathbb{Z}^n$。对于$\Lambda \in X_n$，设$\ell(\Lambda)$是$\Lambda$中最短非零向量的长度。
:::

::: lean def:mahl-space-of-lattices
:::

这里“幺模”指余体积为$1$。拓扑是商的拓扑：$\Lambda_k \to \Lambda$当且仅当存在$\Lambda_k$的基收敛到$\Lambda$的一个基。这由@thm:gsub-quotient的局部截面推出。由@thm:mahl-finite-volume可知，空间$X_n$上有一个$SL(n, \mathbb{R})$-不变的概率测度。我们把它记为$\lambda_1$。*随机格*是$X_n$中按这个分布取出的随机点。

函数$\ell$是连续的。事实上，对于$h \in SL(n, \mathbb{R})$，每个向量$v$都满足$|v|/\lVert h^{-1} \rVert \le |hv| \le \lVert h \rVert |v|$。因此
$$ \lVert h^{-1} \rVert^{-1}\ell(\Lambda) \le \ell(h\Lambda) \le \lVert h \rVert \, \ell(\Lambda) , $$ {#eq:mahl-ell}
并且对于$h \to I$，两个因子都趋于$1$。

::: theorem thm:mahl-mahler (Mahler准则) {lean="none: not in Mathlib"}
$X_n$的子集$M$有紧致的闭包，当且仅当存在数$r > 0$，使得对所有$\Lambda \in M$都有$\ell(\Lambda) \ge r$。
:::

::: proof
若$M$的闭包是紧的，则其上的连续正值函数$\ell$有最小值$r > 0$。

反之，设$\ell \ge r$在$M$上成立。由@thm:mahl-siegel，每个$\Lambda \in M$都可写成$g\mathbb{Z}^n$，其中$g = kan \in \mathfrak{S}$。$g$的第一列$a_1k_1$属于$\Lambda$，所以$a_1 \ge r$。由Siegel条件，
$$ a_i \ge \Big( \frac{\sqrt3}{2} \Big)^{i - 1}a_1 \ge \Big( \frac{\sqrt3}{2} \Big)^{n}r = s \qquad (1 \le i \le n) . $$ {#eq:mahl-lower}
由于$\prod a_i = 1$，还有$a_i \le s^{-(n - 1)}$。所以$(k, a, n)$属于$K \times A \times N$的某个紧子集，而这个子集不依赖于$\Lambda$。它在$X_n$中的像是紧的，并且包含$M$。
:::

这个定理称为**Mahler紧性准则** [@mahler1946]。换句话说，$X_n$中一个序列的格想要离开每个紧集，只有一种方式：它们含有越来越短的向量。所以$X_n$是紧集$\{ \Lambda : \ell(\Lambda) \ge r \}$的并，其余部分$\{ \ell < r \}$称为*尖点*。对于$n = 2$，约化基满足$|v_1| = y^{-1/2}$，所以
$$ \ell(\Lambda) = y^{-1/2} \quad \text{for the shape } x + iy \in \mathcal{F} , $$ {#eq:mahl-ell-y}
尖点就是$\mathcal{F}$的上端。

::: example ex:mahl-cusp (通往尖点的路径)
设$\Lambda_t = \operatorname{diag}(1/t, t)\mathbb{Z}^2$，其中$t \ge 1$。点$(m/t, 0)$彼此越来越近，各行越来越分开，距离为$t$（@fig:mahl-cusp）。我们有$\ell(\Lambda_t) = 1/t$，形状为$\tau = it^2$。序列$\Lambda_1, \Lambda_2, \dots$在$X_2$中没有极限点。如果固定一个大圆盘，那么$\Lambda_t$的点最终会在其中填满一条线段。所以集合$\Lambda_t$的极限是一条直线，而不是一个格。
:::

::: figure fig:mahl-cusp {fig=g12-mahl-cusp width=1.0}
格$\operatorname{diag}(1/t, t)\mathbb{Z}^2$在$t = 1$、$1.5$和$2.5$处的情形。格胞的面积总是$1$。最短向量的长度是$1/t$，形状在$\mathcal{F}$中向上移动。
:::

::: pitfall pit:mahl-covolume
这个准则针对余体积固定的格。格$t\mathbb{Z}^n$（其中$t \ge 1$）没有短向量，但没有任何矩阵的紧集能包含所有这类格。对于余体积任意的格，需要两个界：$\ell(\Lambda) \ge r$，以及余体积的上界。
:::

::: corollary cor:mahl-systole (最优格存在) {lean="none: the statement uses the length of a shortest nonzero vector of a lattice, which this library has not defined yet"}
函数$\ell$在$X_n$上取得最大值，且$1 \le \max\ell \le (4/3)^{(n - 1)/4}$。对于$n = 2$，最大值是$(4/3)^{1/4} \approx 1.0746$，并且只有六角格的旋转副本能取得它。
:::

::: proof
集合$\{ \ell \ge 1 \}$是闭的，并且包含$\mathbb{Z}^n$。由@thm:mahl-mahler可知它是紧的，所以$\ell$有最大值，即为@cor:mahl-hermite。对于$n = 2$，用@eq:mahl-ell-y来判断。$y$在$\mathcal{F}$上的最小值是$\frac{\sqrt3}{2}$，且只在两个角点处取到。
:::

以$\Lambda$中各点为中心、半径为$\frac12\ell(\Lambda)$的球互不重叠。所以推论说明：在所有格中，有一种格能以格点为球心，在$\mathbb{R}^n$中给出等球的最密堆积。紧性证明这种格存在，但并没有找出它。@fig:mahl-shortest展示了$\ell$在$\mathcal{F}$上的情况。

::: figure fig:mahl-shortest {fig=g12-mahl-shortest width=0.72}
长度为$\ell$的最短向量的等值线位于$\mathcal{F}$上。最大值$1.0746$出现在角点处。每条线以上的部分是尖点的邻域，右侧的数值表示该邻域在所有格点中所占的比例。
:::

::: check chk:mahl-criterion
1. 对于哪个$c$，集合$\{ \Lambda \in X_2 : \ell(\Lambda) \ge c \}$是空集？
2. 设$C \subset SL(n, \mathbb{R})$为紧集且$\Lambda \in X_n$。证明$\ell \ge r > 0$在$\{ h\Lambda : h \in C \}$上成立，先用@eq:mahl-ell，再用判据。
3. 给出$X_3$中一条通向尖点的路径，使得第二个相继距离$a_2$也趋于$0$。
:::
