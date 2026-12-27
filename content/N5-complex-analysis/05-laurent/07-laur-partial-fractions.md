---
title: 部分分式
---

N1 用部分分式对有理函数进行积分（@thm:partial-fractions）。@thm:laur-rational的证明给出了该定理的复数形式，也给出了求系数的方法。

## 分解

::: corollary cor:laur-partial-fractions (部分分式) {lean="none: Mathlib has only the algebraic form for coprime factors; the step to the principal parts at the zeros is long"}
设$P$和$Q$为没有公共零点的多项式，且$Q$不是常数。设$a_1, \dots, a_k$为$Q$的互异零点，其重数为$m_1, \dots, m_k$。则存在一个多项式$S$和一些数$A_{jn}$，使得
$$ \frac{P(z)}{Q(z)} = S(z) + \sum_{j = 1}^{k} \sum_{n = 1}^{m_j} \frac{A_{jn}}{(z - a_j)^n} . $$ {#eq:laur-partial-fractions}
这里$S$是$P$除以$Q$的商，$\sum_n A_{jn} (z - a_j)^{-n}$是$P/Q$在$a_j$处的主部。此分解是唯一的。
:::

::: proof
设$f = P/Q$。由于$P(a_j) \ne 0$，由@eq:laur-quotient可知$f$在$a_j$处有阶为$m_j$的极点。因此$f$在$\hat{\mathbb{C}}$上亚纯，由@thm:laur-rational得$f = c + P_\infty + \sum_j P_j$，其中各主部$P_j$具有所述的形式。作带余除法，得$P = SQ + T$，其中$\deg T < \deg Q$。于是
$$ c + P_\infty(z) - S(z) = \frac{T(z)}{Q(z)} - \sum_j P_j(z) . $$
左边是多项式，右边当$z \to \infty$时趋于$0$。因此两边都等于$0$，且$c + P_\infty = S$。唯一性成立，因为由@prop:laur-uniqueness可知，主部和$S$由$f$唯一确定。
:::

## 求系数

设$a$是$f$的阶为$m$的极点，且定义$g(z) = (z - a)^m f(z)$，它在$a$附近解析，由@thm:laur-pole-order给出。函数$g$的泰勒系数是函数$f$的洛朗系数向右平移$m$个单位。所以
$$ A_n = c_{-n} = \frac{g^{(m - n)}(a)}{(m - n)!} \qquad (1 \le n \le m) . $$ {#eq:laur-pf-coefficients}
对于单极点，这是$A_1 = g(a) = P(a)/Q'(a)$，由@eq:laur-simple-pole得出。

::: example ex:laur-partial-fractions (一个双极点)
设 $f(z) = \frac{1}{(z - 1)^2 (z + 1)}$。在 $-1$处极点是一阶的，且 $A = 1/(-2)^2 = \frac14$。在 $1$处极点是二阶的，且 $g(z) = 1/(z + 1)$给出 $g(1) = \frac12$和 $g'(1) = -\frac14$。所以
$$ \frac{1}{(z - 1)^2 (z + 1)} = \frac{1/4}{z + 1} - \frac{1/4}{z - 1} + \frac{1/2}{(z - 1)^2} . $$
在$z = 0$两边都是$1$。
:::

@fig:laur-partial-fractions展示了函数@ex:laur-partial-fractions及其两个主部在实轴上的图像。在每个极点附近，该函数与它在该极点处的主部图像相同，只相差一个有界量。

::: figure fig:laur-partial-fractions {fig=n5-laur-partial-fractions width=0.6}
函数$f(x) = 1/((x - 1)^2 (x + 1))$（实线）定义在$-3 \le x \le 3$上，其在$-1$处的主部$\frac{1}{4(x + 1)}$（虚线）和在$1$处的主部$-\frac{1}{4(x - 1)} + \frac{1}{2(x - 1)^2}$（点线）。该函数是这两个主部之和，多项式部分$S$为$0$。
:::

::: example ex:laur-roots-of-unity (极点位于单位根处。)
设 $n \ge 1$ 和 $\omega = e^{2\pi i/n}$。函数 $1/(z^n - 1)$ 在点 $\omega^k$、$0 \le k < n$处有简单极点。由 @eq:laur-simple-pole 知，$\omega^k$ 项的系数为 $1/(n \omega^{k(n - 1)}) = \omega^k/n$，因为 $\omega^{kn} = 1$。所以
$$ \frac{1}{z^n - 1} = \frac{1}{n} \sum_{k = 0}^{n - 1} \frac{\omega^k}{z - \omega^k} . $$
:::

## 实系数

设$P$和$Q$具有实系数。则$\overline{f(\bar z)} = f(z)$，因此非实极点成对出现$a$和$\bar a$，且在$\bar a$处的主部是$a$处主部的共轭。对于一阶极点$a$，其系数为$A$，这对项给出
$$ \frac{A}{z - a} + \frac{\bar A}{z - \bar a} = \frac{2 \operatorname{Re}(A) \, z - 2 \operatorname{Re}(A \bar a)}{z^2 - 2 \operatorname{Re}(a) \, z + |a|^2} . $$
对于实数$x$，这是形如$(Bx + C)/(x^2 + px + q)$的项，即@eq:tech-partial-fractions中的一项，含一个不可约二次因子。例如，$1/(x^2 + 1) = \frac{-i/2}{x - i} + \frac{i/2}{x + i}$，且这两项相加又得到$1/(x^2 + 1)$。复数形式不需要二次因子，其系数直接由@eq:laur-pf-coefficients得出，不需要解线性方程组。

::: check chk:laur-partial-fractions
1. 将$\frac{z^3}{z^2 - 1}$表示为一个多项式加上主部。
2. 求$\frac{1}{z^2 (z - 2)}$的部分分式。
3. 证明$n \ge 2$时，由@ex:laur-roots-of-unity得出$\sum_{k=0}^{n-1} \omega^k = 0$，方法是比较当$z \to \infty$时两边的变化趋势。
:::
