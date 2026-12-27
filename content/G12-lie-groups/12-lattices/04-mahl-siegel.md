---
title: Siegel集
---

对于$n = 2$，我们知道一个集合几乎与每个轨道相交一次，至多相差符号。对于更大的$n$，这样的集合就很复杂。对于有限体积，我们需要更少的条件：一个测度有限的集合，使得它与每个轨道至少相交一次。由@lem:mahl-count可知，这已足够。

::: definition def:mahl-siegel-set (Siegel集)
$SL(n, \mathbb{R})$的**Siegel集**是集合$\mathfrak{S}$，由乘积$g = kan$构成，其中$k \in K$、$a \in A$、$n \in N$，且
$$ \frac{a_i}{a_{i + 1}} \le \frac{2}{\sqrt3} \quad (1 \le i < n) , \qquad |n_{ij}| \le \frac12 \quad (i < j) . $$ {#eq:mahl-siegel-set}
:::

::: lean def:mahl-siegel-set
:::

这些条件彼此独立，这使得$\mathfrak{S}$容易求积分。在以$g$的列为基$v_1, \dots, v_n$的坐标下，数$a_i$是$v_i$到$v_1, \dots, v_{i - 1}$的张成空间的距离。第一个条件说明，这些距离不会减小得太快。

::: theorem thm:mahl-siegel (基的约化) {lean="none: Siegel sets are not in Mathlib"}
$SL(n, \mathbb{R}) = \mathfrak{S} \cdot SL(n, \mathbb{Z})$。换句话说，$\mathbb{R}^n$中余体积为$1$的每个格都有一个定向为正的基，满足@eq:mahl-siegel-set。
:::

::: proof
设$\Lambda$是$n$维欧几里得空间$E$中余体积任意的格。我们对$n$用归纳法证明：$\Lambda$有一个基，满足@eq:mahl-siegel-set，且它的第一个向量是最短非零向量。这里$a_i$、$n_{ij}$是@eq:mahl-gram中的数。当$n = 1$时，无需证明。

设$n \ge 2$，并设$v_1$是一个最短非零向量，且$a_1 = |v_1|$。设$p$是$E$到$E' = v_1^\perp$的正交投影。设$w \in \Lambda$，且$p(w) \ne 0$。把$v_1$的一个倍数加到$w$上，使得$w = xv_1 + p(w)$，且$|x| \le \frac12$。由于$|w| \ge |v_1|$，
$$ |p(w)|^2 = |w|^2 - x^2|v_1|^2 \ge \tfrac34|v_1|^2 . $$ {#eq:mahl-projection}
所以$\Lambda' = p(\Lambda)$中非零元素的长度至少为$\frac{\sqrt3}{2}a_1$。因此$\Lambda'$是离散的，并且张成$E'$，所以由@lem:gexp-discrete可知，它是$E'$中的一个格。由归纳法，它有一个基$v_2', \dots, v_n'$，满足@eq:mahl-siegel-set，且$a_2 = |v_2'| \ge \frac{\sqrt3}{2}a_1$。

选取$v_j \in \Lambda$，使得$p(v_j) = v_j'$，其中$j \ge 2$。$\Lambda$中在$p$的核里的元素是$v_1$的倍数，因为$v_1$是最短向量。所以$v_1, \dots, v_n$是$\Lambda$的基。我们仍可按$v_1$的倍数修改$v_j$，使得$|n_{1j}| \le \frac12$。其余的数$a_i$、$n_{ij}$（$i \ge 2$）就是基$v_2', \dots, v_n'$的数。归纳到此结束。

如果基的定向不对，就把$v_n$换成$-v_n$。这样只有$k_n$和$n_{in}$的符号会改变。对于余体积$1$，以这些向量为列的矩阵$g$属于$SL(n, \mathbb{R})$，也属于$\mathfrak{S}$。
:::

::: corollary cor:mahl-hermite (Hermite界) {lean="none: the proof needs the reduction to a Siegel set, which this library has not stated yet"}
$\mathbb{R}^n$中余体积为$1$的每个格都有一个长度至多为$(4/3)^{(n - 1)/4}$的非零向量。
:::

::: proof
取上一个证明中的基。由$a_i \ge (\frac{\sqrt3}{2})^{i - 1}a_1$和$\prod a_i = 1$可得$1 \ge a_1^n(\frac{\sqrt3}{2})^{n(n - 1)/2}$。所以$a_1 \le (\frac{2}{\sqrt3})^{(n - 1)/2}$。
:::

Hermite曾用这个关于二次型的界 [@hermite1851]，其表述用的是第12.7节的语言。对于每个$n \ge 3$，都有更好的界，但这里这个界就够了。

::: theorem thm:mahl-finite-volume ($SL(n, \mathbb{Z})$是一个格) {lean="none: not in Mathlib"}
对于$n \ge 2$，群$SL(n, \mathbb{Z})$是$SL(n, \mathbb{R})$中的格。在测度@eq:mahl-kan下（其中$K$的质量为$1$，且$da = \prod dt_i/t_i$），它的余体积至多为
$$ \mu_G(\mathfrak{S}) = \prod_{i = 1}^{n - 1} \frac{1}{i(n - i)} \Big( \frac{2}{\sqrt3} \Big)^{i(n - i)} . $$ {#eq:mahl-siegel-volume}
:::

::: proof
在@lem:mahl-kan的坐标下，$\mathfrak{S}$上的积分是一个乘积。$K$上的积分是$1$，每个$n_{ij}$给出因子$1$。数$t_i$给出$\int_0^{2/\sqrt3} t^{i(n - i)} \, dt/t$，它是有限的，因为$i(n - i) > 0$。由@thm:mahl-siegel可知，集合$\mathfrak{S}$与每个陪集相交。所以@lem:mahl-count给出$\operatorname{covol}(\Gamma) \le \mu_G(\mathfrak{S}) < \infty$。
:::

指数$i(n - i)$来自$\rho(a)$。由于$t_1 \cdots t_{n - 1} = a_1/a_n$，一个小的$a_1$旁边有一个大的$a_n$时，至少有一个$t_i$会变小，而$SL(n, \mathbb{R})$的Haar测度在那里几乎没有质量。这就是尽管$X_n$不是紧的，体积却有限的原因。

::: example ex:mahl-siegel-overlap ($n = 2$时的重叠)
对于$n = 2$，条件为$|x| \le \frac12$和$y \ge \frac{\sqrt3}{2}$。这个带状区域包含$\mathcal{F}$（@fig:mahl-siegel），它的面积是$\frac{2}{\sqrt3} \approx 1.1547$。$\mathcal{F}$的面积是$\frac\pi3 \approx 1.0472$。由$\tau \mapsto -1/\tau$，带状区域中满足$|\tau| < 1$的点在$\mathcal{F}$中有一个第二副本。所以这个带状区域把所有格中的一部分（占$(1.1547 - 1.0472)/1.0472 \approx 10.3\%$）计算了两次。

对于$n = 3$，界@eq:mahl-siegel-volume是$(\frac12 \cdot \frac43)^2 = \frac49$。
:::

::: figure fig:mahl-siegel {fig=g12-mahl-siegel width=0.8}
左：$n = 2$的Siegel集是一个包含$\mathcal{F}$的带状区域。弧下方的浅色部分被计算了两次。右：这些部分在$\tau \mapsto -1/\tau$下的像位于$\mathcal{F}$中。
:::

::: check chk:mahl-siegel
1. 证明基$(1, 0)$、$(\frac12, \frac{\sqrt3}{2})$满足Siegel条件，并且等号成立两次。
2. 证明为什么把$v_1$取为最短向量？它用到了什么？
3. 计算 $n = 4$ 的界限 @eq:mahl-siegel-volume。
:::
