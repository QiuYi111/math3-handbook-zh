---
title: 自然边界
---

级数$\sum z^n$在$|z| = 1$处终止，因为其和函数在$1$处有极点，而其解析延拓可达其他所有点。有些级数在圆周上的每一个点都终止。本节介绍这类级数，并展示一种解析延拓跨越边界的可能性。

## 正规点与奇点

设 $f(z) = \sum a_n (z - c)^n$ 的半径为 $R$，且有 $0 < R < \infty$，设 $D = D(c, R)$。若存在一个以 $\zeta$ 为中心的圆盘 $E$ 和一个在 $E$ 上的全纯函数 $g$，且满足 $g = f$ 在 $E \cap D$ 上，则点 $\zeta$ 与 $|\zeta - c| = R$ 是 $f$ 的一个*正则点*。否则，$\zeta$ 是 $f$ 的一个*奇点*。正则点构成圆上的一个开子集，因为圆盘 $E$ 也适用于圆上邻近的点。

圆上至少有一个奇点。如果所有点都是正则的，那么圆将被有限多个区域$E_k$所覆盖，这些区域上有函数$g_k$。其中两个函数在$E_k \cap E_l \cap D$上一致，因此由恒等定理可知它们在$E_k \cap E_l$上一致。结合$f$，它们定义了一个在区域$D(c, R + \delta)$上的全纯函数。由@thm:cif-analytic可知，该函数在$c$处的级数，即$f$的级数，应在该更大的区域内收敛，这与@thm:cps-cauchy-hadamard矛盾。

::: definition def:gz-natural-boundary (自然边界)
圆周 $|z - c| = R$ 是级数 $f$ 的**自然边界**，如果该圆周上的每一个点都是 $f$ 的奇点。更一般地，设函数 $f$ 在区域 $U$ 上全纯。若区域 $U$ 的边界是级数 $f$ 的自然边界，则边界上任意一点均不存在以该点为中心的圆盘 $E$，使得存在一个在该圆盘 $E$ 上全纯且与 $f$ 在 $E \cap U$ 的某个连通分支上一致的全纯函数 $g$。
:::

::: lean def:gz-natural-boundary
:::

如果圆是自然边界，则沿任一路径继续$(f, D)$都无法离开闭合盘。因此该级数已给出函数的全部内容。

## 有间隔的数列

::: proposition prop:gz-lacunary (无法继续的数列) {lean="none: needs the growth of the series on the radii to all roots of unity of order a power of 2; the proof is long"}
该级数$f(z) = \sum_{n \ge 0} z^{2^n}$的收敛半径为$1$，单位圆是它的自然边界。
:::

::: proof
系数是 $0$ 和 $1$，无穷多个是 $1$，所以半径是 $1$。设 $w$ 为阶为 $2^m$ 的单位根。对于 $n \ge m$，$w^{2^n} = 1$，因此对于 $0 < r < 1$，
$$ f(rw) = \sum_{n < m} (rw)^{2^n} + \sum_{n \ge m} r^{2^n} . $$
第一个和的模至多为$m$。对每个$N$，第二个和至少为$\sum_{n = m}^{N} r^{2^n}$，并且当$r \to 1$时趋于$N - m + 1$。所以$|f(rw)| \to \infty$，而$w$不是正则点：正则点有一个圆盘$E$，$g$在$w$附近有界。对一切$m$，$2^m$次单位根在圆周上稠密。奇点集是闭集，所以每一点都是奇点。
:::

@fig:gz-natural-boundary 显示了 $|f|$ 沿三个半径方向的增长情况。增长速度较慢：大约每 $\frac{1}{1 - r}$ 翻倍，增长一单位。

::: figure fig:gz-natural-boundary {fig=n5-gz-natural-boundary width=0.52}
$f(z) = \sum z^{2^n}$沿半径$rw$、$0 \le r < 1$到单位根$w = 1$、$w = i$（虚线）及$w = e^{i\pi/4}$，以$\log_{10} \frac{1}{1 - r}$为横坐标绘制。在$r = 1 - 10^{-6}$处，$w = 1$的模为$19.60$，接近$\log_2 10^6 = 19.93$。在每条半径上，模值无界增长。
:::

该证明仅使用指数之间的大间隔。哈达玛证明了大间隔总是足够 [@hadamard1892]。

::: theorem thm:gz-gap (哈达玛间隙定理) {lean="none: the gap theorem of Hadamard is not in Mathlib; the proof is long"}
设$f(z) = \sum_{k \ge 0} a_k z^{n_k}$的半径为$1$，其中指数满足$n_{k+1} \ge \lambda n_k$对所有$k$成立，且具有固定的$\lambda > 1$。则单位圆是$f$的自然边界。
:::

我们不证明这个定理。级数$\sum z^{n!}$和$\sum 2^{-k} z^{3^k}$满足其前提条件。第二个级数在闭圆盘上一致收敛，因此其和函数在圆周上连续，但仍无法在任何一点延拓。所以自然边界并非由$f$在圆周附近的增长引起。

## 反射作为延续

Schwarz 反射原理（@thm:harm-schwarz-reflection）是一种用于跨越边界延拓的工具。设 $U$ 是关于 $\mathbb{R}$ 对称的区域，$U^+$ 是其上半平面部分，$I = U \cap \mathbb{R}$。若 $f$ 在 $U^+$ 上全纯，在 $U^+ \cup I$ 上连续，且在 $I$ 上为实值函数，则
$$ F(z) = \begin{cases} f(z) , & z \in U^+ \cup I , \\ \overline{f(\bar z)} , & z \in U^- , \end{cases} $$
在$U$上是全纯的。因此，$I$上的每一个点都是$f$的正则点，且$F$是$f$跨越$I$的解析延拓。

::: check chk:gz-natural-boundary
1. 证明点 $1$ 是 $\sum \frac{z^n}{n^2}$ 的奇点，尽管该级数在闭圆盘上绝对收敛。
2. 单位圆上的哪些点对$\frac{1}{1 + z^2}$是奇点？
3. $\sum z^{n^2}$是否满足@thm:gz-gap的假设条件？
:::
