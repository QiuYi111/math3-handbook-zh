---
title: 布利希费尔特引理与闵可夫斯基定理
---

## 哪些集合具有体积

本章中，体积是 N2 的体积$v(S)$，它是一个黎曼积分。一个集合$S \subseteq \mathbb{R}^n$*具有体积*，当且仅当它是有界的，且其边界具有零内容（N2，@def:jordan-measurable）。我们使用四条规则。

1. 如果$S$和$T$有体积，那么$S \cup T$和$S \cap T$也有体积。如果$S$和$T$互不相交，那么$v(S \cup T) = v(S) + v(T)$（N2，@prop:volume-additive）。如果$S \subseteq T$，那么$T \setminus S$也有体积，因此$v(S) \leq v(T)$。
2. 平移不会改变体积。
3. 如果$A$是可逆矩阵，则$v(AS) = \lvert\det A\rvert\,v(S)$(N2, @thm:linear-change-volume)。特别地，$v(tS) = t^nv(S)$对于$t > 0$成立。
4. 一个有界的凸集具有体积。

规则1对并集、交集和差集成立，因为它们的边界位于两个边界之并中。规则2成立，因为平移会将盒子变为具有相同边长的盒子。规则4需要证明。回想一下，若一个集合$C$包含其任意两点之间的线段，则该集合是凸的。

::: proof
规则4的证明。设$C$有界且凸。对于$n = 1$，集合$C$为空、一个点或一个区间。设$n \geq 2$。若$C$位于一个超平面内，则$C$及其边界位于由$n - 1$个坐标构成的线性函数的有界部分的图上。因此边界具有零内容（N2，@prop:content-zero-graph）。否则$C$包含$n + 1$个不在同一超平面内的点，因而包含它们所张成的单纯形。该单纯形有内部点。经平移后，以$0$为球心、半径为$\rho > 0$的球包含于$C$中。

设$\bar C$为$C$的闭包，$C^\circ$为其内部，且设$\lambda > 1$。我们断言$\lambda^{-1}\bar C \subseteq C^\circ$。取$x \in \bar C$，并选取$x' \in C$满足$\lvert x - x' \rvert < \frac12(\lambda - 1)\rho$。对于满足$\lvert h \rvert < \frac12(1 - \lambda^{-1})\rho$的向量$h$，我们有
$$ \lambda^{-1}x + h = \lambda^{-1}x' + (1 - \lambda^{-1})u, \qquad u = \frac{\lambda^{-1}(x - x') + h}{1 - \lambda^{-1}}, \quad \lvert u \rvert < \rho . $$
这是一个位于$x' \in C$与$u \in C$之间的线段上的点。因此，围绕$\lambda^{-1}x$的邻域在$C$中。

集合$\lambda^{-1}\bar C$是紧集，因此它与$C^\circ$的补集之间有正距离。所以，细网格中与之相交的闭立方体全部位于$C^\circ$内。令$W$为这些立方体的并集。则$\bar C \subseteq \lambda W$成立，且$C$的边界在$\lambda W$中但不在$W$中。$\lambda W$与$W \subseteq \lambda W$的差集被有限个盒子覆盖，这些盒子的总体积为$v(\lambda W) - v(W) = (\lambda^n - 1)v(W)$。其中$v(W)$至多等于包含$C$的某个固定盒子的体积。当$\lambda$接近$1$时，总体积可以任意小，因此边界的内容为零。
:::

## 布利希费尔特引理

::: lemma lem:geon-blichfeldt (布利希费尔特引理)
设$\Lambda$是$\mathbb{R}^n$中的格，$S \subseteq \mathbb{R}^n$是具有体积的集合。假设

1. $v(S) > \operatorname{covol}(\Lambda)$，或
2. $S$是紧致的且$v(S) \geq \operatorname{covol}(\Lambda)$。

则$S$包含两个不同的点$x$和$y$，满足$x - y \in \Lambda$。
:::

::: proof
1. 设$P$是$\Lambda$的某个基的胞。由@eq:geon-tiling知，$S$是其各部分$S_\lambda = S \cap (\lambda + P)$的不交并，其中$\lambda \in \Lambda$。集合$S$和$P$有界，因此只有有限多个部分非空。将每个部分移入$P$，并令$T_\lambda = S_\lambda - \lambda \subseteq P$（@fig:geon-blichfeldt）。由规则1和规则2，
$$ \sum_\lambda v(T_\lambda) = \sum_\lambda v(S_\lambda) = v(S) > \operatorname{covol}(\Lambda) = v(P) . $$
如果集合$T_\lambda$互不相交，它们的并集将是$P$的一个子集，其体积大于$P$。因此存在一点$p$，它同时在$T_\lambda$和$T_\mu$中，且满足$\lambda \neq \mu$。点$x = p + \lambda$和$y = p + \mu$在$S$中，而$x - y = \lambda - \mu$在$\Lambda$中，且不是$0$。
2. 对于$k \geq 1$，集合$(1 + \frac1k)S$满足条件1，根据规则3。因此存在$x_k, y_k \in S$，使得$\lambda_k = (1 + \frac1k)(x_k - y_k) \in \Lambda$且$\lambda_k \neq 0$。所有$\lambda_k$都位于有界集合中，所以它们只有有限个取值，其中某个值$\lambda$被无限多个$k$取到。对于这些$k$，点$x_k$有一个子列收敛于$x \in S$，因为$S$是紧集。于是$y_k = x_k - \lambda/(1 + \frac1k)$沿该子列趋于$y = x - \lambda$，且$y \in S$。
:::

::: lean lem:geon-blichfeldt
:::

::: figure fig:geon-blichfeldt {fig=t2-geon-blichfeldt width=0.85}
一个面积为$1.33$的圆盘和格$\mathbb{Z}^2$。左图：格胞把圆盘切成若干块。右图：所有块都被移入同一个格胞。它们的总面积大于$1$，所以有些块重叠，重叠部分是深色区域。该区域中的一点来自圆盘中的两个点，这两点之差属于$\mathbb{Z}^2$。
:::

## 闵可夫斯基定理

一个集合 $C$ 在满足 $-x \in C$ 对于每一个 $x \in C$ 的情况下称为对称的。一个非空的凸对称集合包含 $0$，即 $x$ 和 $-x$ 的中点。

::: theorem thm:geon-minkowski (闵可夫斯基凸体定理)
设$\Lambda$为$\mathbb{R}^n$中的格，设$C \subseteq \mathbb{R}^n$有界、凸且对称，满足
$$ v(C) > 2^n\operatorname{covol}(\Lambda) . $$
则$C$包含$\Lambda$中的一个点，该点不同于$0$。
:::

::: proof
集合$\frac12C$的体积为$2^{-n}v(C) > \operatorname{covol}(\Lambda)$。由@lem:geon-blichfeldt可知，存在不同的$x, y \in \frac12C$，满足$x - y \in \Lambda$。点$2x$和$2y$在$C$中。由对称性，$-2y$在$C$中。$2x$与$-2y$的中点是$x - y$，且它在$C$中，因为$C$是凸集。
:::

::: lean thm:geon-minkowski
:::

这就是**闵可夫斯基凸体定理**，该引理称为**布利希费尔特引理**。集合$\frac12C$是@sec:geon-opening中半径为$\rho$的圆盘。在每个格点周围放一个$\frac12C$的平移，就得到圆盘相互重叠的图。在@fig:geon-minkowski中，该集合是一个椭圆。

::: figure fig:geon-minkowski {fig=t2-geon-minkowski width=0.72}
一个余体积为$5$的格，以及一个中心为$0$、面积为$20.4$的椭圆，面积略大于$4 \cdot 5$。该定理保证椭圆内有一个不同于$0$的格点。由对称性，它的相反点也在其中。
:::

::: corollary cor:geon-compact (紧凸体)
如果$C$是紧致、凸且对称的，则$v(C) \geq 2^n\operatorname{covol}(\Lambda)$在@thm:geon-minkowski中是充分的。
:::

::: proof
集合$\frac12C$是紧集，因此@lem:geon-blichfeldt的第2部分适用，其余证明相同。
:::

::: lean cor:geon-compact
:::

在@exr:geon-compact中，你从定理本身推导出推论。

::: pitfall pit:geon-hypotheses (每个假设都是必要的)
开正方形$-1 < x, y < 1$是凸的且对称，面积为$4 = 2^2\operatorname{covol}(\mathbb{Z}^2)$，它与$\mathbb{Z}^2$的唯一交点是$0$（@fig:geon-sharp）。因此，对非紧集而言，严格不等式是必要的，因子$2^n$不能更小。矩形$0.1 \leq x \leq 0.9$，$-100 \leq y \leq 100$是凸的，面积为$160$。它不对称，且不包含$\mathbb{Z}^2$中的点。以$0$为中心的大正方形，去掉除$0$以外$\mathbb{Z}^2$中各点周围的小圆盘后，是中心对称的，但不是凸的。
:::

::: figure fig:geon-sharp {fig=t2-geon-sharp width=0.75}
左图：边长为$2$的开正方形面积为$4$，它与$\mathbb{Z}^2$的唯一交点是$0$。它附近的格点都在边界上。右图：以$\mathbb{Z}^2$中各点为中心、边长为$1$的开正方形互不重叠，它们合起来铺满平面，只差一些直线。
:::

::: check chk:geon-minkowski
1. 以$0$为中心的圆盘，其半径$r$至少为多大时，定理才能保证圆盘内有一个不同于$0$的$\mathbb{Z}^2$中的点？并与实际情况比较。
2. 从$(-10, -10\sqrt2)$到$(10, 10\sqrt2)$的线段是凸的、对称的，而且较长。它是否包含一个不同于$0$的$\mathbb{Z}^2$中的点？
3. 设$S$的体积大于$\operatorname{covol}(\Lambda)$。证明$S$的某个平移包含$\Lambda$中的至少两个点。
:::
