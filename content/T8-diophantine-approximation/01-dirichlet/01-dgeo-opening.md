---
title: 两个数的同一个分母
---

我们要找一个正整数$q$，使$q\sqrt2$和$q\sqrt3$都接近整数。

## 最佳分母表

对于实数$x$，设$\lVert x \rVert$为$x$到最近整数的距离。分母$q$的误差是
$$ E(q) = \max\bigl(\lVert q\sqrt2 \rVert, \lVert q\sqrt3 \rVert\bigr) . $$ {#eq:dgeo-error}
我们称$q$为*最佳分母*，如果对所有满足$1 \leq q' < q$的$q'$，都有$E(q) < E(q')$。搜索到$5000$时，找到了十个这样的数。

| $q$ | $1$ | $3$ | $7$ | $22$ | $34$ | $41$ | $1183$ | $1463$ | $2646$ | $4109$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $E(q)$ | $0.4142$ | $0.2426$ | $0.1244$ | $0.1127$ | $0.1103$ | $0.0172$ | $0.0161$ | $0.0097$ | $0.0091$ | $0.0035$ |

::: example ex:dgeo-41 (分母 $41$ 和 $4109$)
我们有$41\sqrt2 = 57.9827\ldots$和$41\sqrt3 = 71.0140\ldots$。所以$\frac{58}{41}$和$\frac{71}{41}$与这两个数的差小于$\frac{0.018}{41} < 0.0005$。当$q = 4109$时，最接近的整数是$5811$和$7117$。
:::

对于数$\alpha$，最佳分母来自连分数：每个最佳近似都是$\alpha$的连分数渐近分数（T1，@thm:cfr-best-approximation）。$\sqrt2$的渐近分数的分母是$1, 2, 5, 12, 29, \dots$，$\sqrt3$的渐近分数的分母是$1, 3, 4, 11, 15, 41, \dots$。数$7$不在任何一个列表中。所以这两个连分数都不能给出这张表。

## 误差的大小

$E(q)$可以有多小？点$q(\sqrt2, \sqrt3)$模$1$，且满足$q \leq Q$，它们在面积为$1$的正方形中共有$Q$个点。如果这些点均匀分布，最小误差应为$1/\sqrt Q$的量级。图@fig:dgeo-error-plot展示了乘积$\sqrt q\,E(q)$。

::: figure fig:dgeo-error-plot {fig=t8-dgeo-error-plot width=0.95}
$q \leq 5000$时的乘积$\sqrt q\,E(q)$，其中低于$2$的部分用对数坐标表示$q$。最佳分母已标出。由狄利克雷定理，有无穷多个点位于高度为$1$的直线下方。
:::

T2 证明了$n$数的上界（T2，@cor:geon-dirichlet），而 T1 证明了单个数的上界（T1，@prop:cfr-dirichlet）。对每一个整数$N \geq 1$，都存在一个$q \leq N^2$，使得$E(q) < \frac1N$成立。本章回答了三个问题。

1. 指数$\frac12$是两个数的最佳选择吗？@sec:dgeo-transference证明了这一点。
2. 数$\sqrt2$和$\sqrt3$也有小的组合：$5\sqrt2 + 4\sqrt3 = 14 - 0.00072\ldots$。这与一个好的公分母有关吗？一个关于两个对偶格子的定理给出了肯定的回答。
3. 搜索逐一尝试了每个$q$。怎样才能不用$4109$次试算就找到$4109$？@sec:dgeo-lll只需要几十步。

## 本卷的词语与字母

下列约定在所有章节中均适用。

- 对于$x \in \mathbb{R}^n$，我们写作$|x|_\infty = \max|x_i|$和$|x|_2 = (x_1^2 + \dots + x_n^2)^{1/2}$。乘积$x \cdot y$是$x_1y_1 + \dots + x_ny_n$。竖线$\lVert \cdot \rVert$始终表示一个实数到最近整数的距离。
- $\mathbb{R}^n$中的格子$\Lambda$具有满秩：它是$B\mathbb{Z}^n$，其中矩阵$B$可逆。它的余体积是$\operatorname{covol}(\Lambda) = |\det B|$（T2，@def:geon-covolume）。
- $\mathbb{R}^n$中的*凸体*是集合$K$，它紧致、凸、关于$0$对称，并且有内点。它的体积是$\operatorname{vol} K$。数$V_n$是单位球$|x|_2 \leq 1$的体积，所以$V_1 = 2$、$V_2 = \pi$和$V_3 = \frac{4\pi}{3}$（N2，@thm:volume-ball）。
- 函数$\log$是自然对数。
- 本章中$\alpha$和$\beta$是实数或$\mathbb{R}^n$中的点，无论代数与否。

::: check chk:dgeo-opening
1. 计算 $E(12)$。为什么 $12$ 不是最佳分母？
2. 数对$(\frac12, \frac13)$的最佳分母是什么？
3. 证明对任意整数$k$，$\lVert x + y \rVert \leq \lVert x \rVert + \lVert y \rVert$和$\lVert kx \rVert \leq |k| \, \lVert x \rVert$成立。
:::
