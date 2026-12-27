---
title: 迹会记住
---

本章中$G$是一个有限群，除非另有说明，每一个表示都是在$\mathbb{C}$上且有限维的。我们从@fig:chor-opening这个问题开始。

## 两组矩阵

如图@sec:rgal-opening所示，把三角形的顶点$1$放在$(0, 1)$，设$v_1$和$v_2$为从中心到顶点$1$和$2$的向量。设$A(g)$为对称$g$在标准基下的矩阵，$B(g)$为它在基$v_1, v_2$下的矩阵。若$P$是以$v_1$和$v_2$为列的矩阵，则对所有六个元素都有$B(g) = P^{-1}A(g)P$。所以@fig:chor-opening的两行是同一个表示在两种基下的形式。

不用$P$也能从迹看出这一点。对方阵有$\operatorname{tr}(XY) = \operatorname{tr}(YX)$，所以
$$ \operatorname{tr}(P^{-1}A(g)P) = \operatorname{tr}(A(g)PP^{-1}) = \operatorname{tr} A(g). $$
所以等价表示的迹相同。本章要问的是逆命题。假设$S_3$的两个$2$维表示迹相同。是否存在矩阵$P$把一个表示变成另一个？答案是肯定的，且@cor:chor-determines证明这一点对每个有限群都成立。

## 特征标

::: definition def:chor-character (特征标)
表示$\rho: G \to \mathrm{GL}(V)$的**特征标**是函数$\chi_\rho: G \to \mathbb{C}$，定义为$\chi_\rho(g) = \operatorname{tr}\rho(g)$。我们也记作$\chi_V$。$\chi_\rho$的度数是$\rho$的度数。不可约表示的特征标称为**不可约特征标**，$\operatorname{Irr}(G)$是$G$的不可约特征标组成的集合。
:::

::: lean def:chor-character
:::

若$f: V \to W$是从$\rho$到$\sigma$的等价映射，则$\sigma(g) = f\rho(g)f^{-1}$，由上面的计算得$\chi_\sigma = \chi_\rho$。特征标一般不是同态，因为乘积的迹不等于迹的乘积。

最初的例子来自第1章。

- 平凡表示的特征标是$1$。线性特征标（@def:rgal-linear-character）就是它自身的特征标，因为$1 \times 1$矩阵的迹是它的唯一元素。因此$S_n$的符号表示的特征标是$\operatorname{sgn}$。
- 设$G$作用于有限集$X$。置换矩阵的迹等于它固定的点数（@sec:rgal-examples）。所以该置换表示的特征标是$\pi(g) = |\{x \in X : gx = x\}|$，即$g$的不动点数。
- 正则表示是 $G$ 在其自身上的置换表示。只有 $g = 1$ 固定一个点，所以它在 $1$ 处的特征标值为 $|G|$，在其余每个元素处为 $0$。
- 设$V_0 \subset \mathbb{C}^n$为$S_n$的标准表示，也就是坐标和为$0$的向量组成的空间。直线$L$是由$(1, \dots, 1)$张成的，它与$V_0$只交于$0$，因此$\mathbb{C}^n = V_0 \oplus L$。在以这个和为第一基向量的基下，每个$\sigma$的矩阵都是分块对角的。所以$V_0$的特征标是$\pi - 1$，其中$\pi$是$S_n$在$n$个点上的置换特征标。

由A3（@thm:alt-conjugacy）可知，两个置换共轭，当且仅当它们具有相同的循环型。群$S_4$有五个共轭类，分别是$1$、$(1\ 2)$、$(1\ 2)(3\ 4)$、$(1\ 2\ 3)$和$(1\ 2\ 3\ 4)$的类，大小为$1, 6, 3, 8, 6$（A3，@prop:alt-class-size）。按此顺序，$S_4$在四个点上的置换特征标为$4, 2, 0, 1, 0$（@fig:chor-fixed-points），标准特征标为$3, 1, -1, 0, -1$。对于$S_3$，在$1$、$(1\ 2)$和$(1\ 2\ 3)$的共轭类上，标准特征标为$2, 0, -1$，即@fig:chor-opening的迹。

::: figure fig:chor-fixed-points {fig=a8-chor-fixed-points width=0.8}
$S_4$在$\{1, 2, 3, 4\}$上的置换特征标。每根柱子的高度是该类中元素固定的点数，其下方标注该类的大小：$4, 2, 0, 1, 0$。每根柱子里的圆点标出所选元素的不动点。
:::

## 特征值

一个特征标所包含的信息远不止一个矩阵的迹所显示的，因为每个$\rho(g)$都有有限阶。

::: proposition prop:chor-basic (字符的基本性质)
设$\chi$为度数为$n$的表示$\rho: G \to \mathrm{GL}(V)$的特征，且设$g, h \in G$。

1. $\chi(1) = n$，以及$\chi(hgh^{-1}) = \chi(g)$。
2. 若$g$的阶为$m$，则$\rho(g)$可对角化，其特征值$\lambda_1, \dots, \lambda_n$满足$\lambda_i^m = 1$。所以$\chi(g) = \lambda_1 + \dots + \lambda_n$是$m$次单位根的和。
3. $\chi(g^{-1}) = \overline{\chi(g)}$.
4. $|\chi(g)| \le \chi(1)$，等号成立当且仅当$\rho(g)$是标量$cI$。
:::

::: proof
1. $\rho(1) = I$的迹是$n$。矩阵$\rho(hgh^{-1}) = \rho(h)\rho(g)\rho(h)^{-1}$和$\rho(g)$相似，因此它们有相同的迹。
2. $\rho(g)^m = \rho(g^m) = I$，所以$\rho(g)$的最小多项式整除$x^m - 1$。这个多项式有$m$个互不相同的根$e^{2\pi ik/m}$，所以由A2（@thm:minp-diagonalizable），$\rho(g)$可对角化，且每个特征值都是$x^m - 1$的根。迹是特征值之和。
3. 在由特征向量构成的基下，$\rho(g^{-1}) = \rho(g)^{-1}$是对角矩阵，对角线元素为$\lambda_i^{-1}$。由于$|\lambda_i| = 1$，$\lambda_i^{-1} = \overline{\lambda_i}$，所以和为$\overline{\chi(g)}$。
4. 由三角不等式，$|\chi(g)| \le \sum |\lambda_i| = n$。另外，$|\chi(g)|^2 = \sum_{i,j} \lambda_i\overline{\lambda_j}$，且这$n^2$项的实部都不超过$1$，等号成立当且仅当$\lambda_i = \lambda_j$。所以$|\chi(g)| = n$，当且仅当所有$\lambda_i$都等于同一个$\lambda$。此时可对角化的映射$\rho(g)$只有一个特征值$\lambda$，所以它是$\lambda I$。反之，若$\rho(g) = cI$且$c^m = 1$，则$|\chi(g)| = n|c| = n$。
:::

::: lean prop:chor-basic
:::

所以，特征标是共轭类上的函数，取值为单位根的和。@fig:chor-eigenvalues展示了$S_4$的标准表示的第2部分。长度为$\ell$的循环作用在它的$\ell$个坐标上，特征值为$1, \zeta, \dots, \zeta^{\ell - 1}$，其中$\zeta = e^{2\pi i/\ell}$。所以，一个置换作用在$\mathbb{C}^4$上的特征值，就是它所有循环对应的单位根；而在$V_0$上的特征值，是同一列特征值中去掉一个特征值$1$后剩下的。对于$(1\ 2\ 3\ 4)$，剩下的是$i, -1, -i$，其和为$-1$。

::: figure fig:chor-eigenvalues {fig=a8-chor-eigenvalues width=0.95}
$S_4$的标准表示的特征值，每个共轭类对应一个单位圆。圆上的点表示该类中元素的三个特征值；特征值每重复一次，就多加一个圆环。每个圆下方标的是它们的和，即特征标值$3, 1, -1, 0, -1$。
:::

第4部分找出以标量方式作用的元素。在$Q_8$的$2$维表示中（@sec:rgal-examples），$\rho(-1) = -I$，特征标在$1$处为$2$，在$-1$处为$-2$，在其余六个元素处为$0$。这里$|\chi(-1)| = \chi(1)$。第3部分还说明，当$g$与$g^{-1}$共轭时，$\chi(g)$是实数，所有对称群都是这样。

::: check chk:chor-opening
1. 求$D_4$在正方形平面上的表示的特征标。
2. 一个$3$次的表示满足$\chi(g) = -3$。那么$\rho(g)$是什么？
3. $S_3$的一个特征标能取到值$\tfrac{1}{2}$吗？
:::
