---
title: 黎曼定理
---

## 除数的缺陷

由@prop:cdiv-bound，若$\deg D \ge -1$，则$l(D)$至多为$\deg D + 1$。它最小能有多小？我们设
$$ s(D) = \deg D + 1 - l(D) . $$ {#eq:cdiv-defect}
在$y^2 = h(x)$上，若$\deg h = 2m + 1$且$\operatorname{char} k \ne 2$，则@eq:cdiv-hyperelliptic-count给出$s(nO) = m$，对所有充分大的$n$成立。对于$m = 1$和$n = 0, 1, 2, 3$，其值为$0, 1, 1, 1$。黎曼定理说明，在每条曲线上，缺陷都有一个对所有除子统一适用的界。

::: lemma lem:cdiv-defect (三条规则) {lean="none: 关于 s(D) = deg D + 1 - l(D) 的规则需要 l(D) 的有限性，而 Mathlib 对空间 L(D) 没有这一结论) of the Lean files"}
1. $s(0) = 0$.
2. 如果 $D \sim E$，那么 $s(D) = s(E)$。
3. 如果 $D \le E$，那么 $s(D) \le s(E)$。
:::

::: proof
规则1是$l(0) = 1$。线性等价的除子具有相同的次数和相同的$l$。对于规则3，我们每次加一个点，从$D$走到$E$。每一步中度数增加$1$，而$l$至多增加$1$（@lem:cdiv-one-step）。
:::

::: theorem thm:cdiv-riemann (黎曼定理) {lean="none: Mathlib 中没有 l(D) 的有限性) and no bound by the degree, which Riemann's theorem needs"}
设$C$是一条光滑射影曲线。

1. 存在一个最小的整数$g \ge 0$，使得对$C$上的每个除子$D$，都有$l(D) \ge \deg D + 1 - g$。
2. 存在一个整数$N$，使得对每个满足$\deg D \ge N$的除子$D$，都有$l(D) = \deg D + 1 - g$。
:::

::: proof
*第1步：一族除子。* 设$x \in k(C)$不是常数，并设$n = [k(C) : k(x)]$。设$P$是$x$的极点除子，即$P = x^*[\infty]$。它的次数为$n$（@cor:cdiv-degree-zero）。选取$k(C)$在$k(x)$上的一个基$w_1, \dots, w_n$。若$w_j$在某点$p$处有极点，且$x(p) = a \ne \infty$，则我们把$w_j$乘以$x - a$的幂，消去这个极点。因子$x - a$只在$P$的点处有极点。经过有限步后，每个$w_j$都只在$P$的点处有极点，而$w_j$仍是一个基。因此存在$m_0 \ge 0$，使得对所有$j$都有$w_j \in L(m_0P)$。对于$m \ge m_0$，空间$L(mP)$包含这些函数
$$ x^iw_j \qquad \text{with } 0 \le i \le m - m_0 , \ 1 \le j \le n . $$ {#eq:cdiv-riemann-basis}
它们关于$k$线性无关。所以$l(mP) \ge n(m - m_0 + 1)$，并且
$$ s(mP) \le nm + 1 - n(m - m_0 + 1) = n(m_0 - 1) + 1 . $$ {#eq:cdiv-riemann-bound}
右边与$m$无关。我们称它为$c$。由规则3，$s(mP) \le c$对所有$m \ge 0$成立。

*第2步：所有除子。* 设$D$是任意除子。设$h$是对所有满足$n_p(D) > 0$和$x(p) \ne \infty$的点$p$，因子$(x - x(p))^{n_p(D)}$的乘积。在这样的点上，$\operatorname{ord}_p h \ge n_p(D)$。在满足$x \ne \infty$的其他点上，有$\operatorname{ord}_p h \ge 0 \ge n_p(D)$。因此$D - \operatorname{div} h$只在$P$的点处有正系数，且对某个$m$有$D - \operatorname{div} h \le mP$。由规则2和规则3，$s(D) = s(D - \operatorname{div} h) \le s(mP) \le c$。

*第3步：数$g$。* 整数$s(D)$有上界，因此有最大值$g$。由规则1，$g \ge s(0) = 0$。这就是第1部分中的最小数。

*第4步：等号成立。* 设$D_0$是满足$s(D_0) = g$的除子，并令$N = \deg D_0 + g$。若$\deg D \ge N$，则由第1部分得$l(D - D_0) \ge \deg D - \deg D_0 + 1 - g \ge 1$。因此存在非零的$f \in L(D - D_0)$，且$D_0 \le D + \operatorname{div} f$。由上述规则，$g = s(D_0) \le s(D + \operatorname{div} f) = s(D) \le g$。故$s(D) = g$。
:::

::: definition def:cdiv-genus (亏格)
@thm:cdiv-riemann中的数$g$是**光滑射影曲线$C$的亏格**。我们也记作$g(C)$。
:::

::: lean def:cdiv-genus
:::

所以，对大次数的除子而言，亏格是曲线相对直线所失去的维数。它由$k$上的域$k(C)$定义，因为点和阶都是（@prop:cdiv-points）。同构的曲线有相同的亏格。这里既不使用坐标，也不使用拓扑。

## 计算亏格

要找$g$，只需知道某列次数趋于无穷的除子$D_n$对应的$l(D_n)$：由定理的第2部分，对所有充分大的$n$都有$g = \deg D_n + 1 - l(D_n)$。

::: example ex:cdiv-genus (曲线 $y^2 = h(x)$)
1. 在直线上，对$n \ge 0$有$l(n[\infty]) = n + 1$。因此$\mathbb{P}^1$的亏格为$0$。
2. 设$\operatorname{char} k \ne 2$，设$C$是$y^2 = h(x)$的光滑模型，其中$h$的次数为$2m + 1$，且仅有单根。由@eq:cdiv-hyperelliptic-count知其亏格为$m$。因此三次曲线$y^2 = x^3 - x$的亏格为$1$。曲线$y^2 = x^5 - 1$的亏格为$2$当且仅当$\operatorname{char} k \ne 2, 5$。每一个数$m \ge 0$都是某条曲线的亏格。
:::

在@fig:cdiv-ell中，我们把数字$l(nO)$与两个界限进行比较。

::: figure fig:cdiv-ell {fig=g7-cdiv-ell width=0.95}
直线以及亏格为$1$的$y^2 = h(x)$对应的数$l(nO)$分别为$2$和$3$。上方虚线是$n + 1$，下方虚线是$n + 1 - g$。从$n = 2g - 1$起，这些点都落在下方直线上。
:::

若$n < g$，则下界$n + 1 - g$不是正数，因而说明不了什么。定理第2部分中的数$N$不是显式的。在第8.7节中我们将看到，$N = 2g - 1$总是足够的。

::: check chk:cdiv-riemann
1. 设$D$是亏格为$2$的曲线上次数为$5$的除子。@thm:cdiv-riemann和@prop:cdiv-bound允许$l(D)$取哪些值？
2. 证明：在亏格为$g$的曲线上，每一个具有$\deg D \ge g$的除子$D$都线性等价于一个有效除子。
3. $\mathbb{C}$上的曲线$y^2 = x^7 - x$和$y^2 = x^5 - x$：它们的函数域在$\mathbb{C}$上是否同构？
:::
