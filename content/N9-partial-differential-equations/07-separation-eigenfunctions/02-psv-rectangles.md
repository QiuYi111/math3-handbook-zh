---
title: 矩形
---

## 正弦的乘积

设$Q = (0, a_1) \times \dots \times (0, a_n)$是$\mathbb{R}^n$中的一个长方体。乘积$X_1(x_1) \cdots X_n(x_n)$满足$-\Delta u = \lambda u$，当且仅当$-X_i'' = \lambda_i X_i$和$\lambda = \lambda_1 + \dots + \lambda_n$。在各边上取值为$0$时，对于$m = (m_1, \dots, m_n)$（其中$m_i \ge 1$为整数），得到
$$ s_m(x) = \prod_{i=1}^n \sin \frac{m_i \pi x_i}{a_i} , \qquad \lambda_m = \pi^2 \sum_{i=1}^n \frac{m_i^2}{a_i^2} . $$ {#eq:psv-box}
数量够吗？@sec:psv-weyl也需要余弦，所以我们再多证明一点。在每个变量中，我们从两张表中选一张：所有$\sin \frac{m_i \pi x_i}{a_i}$（其中$m_i \ge 1$），或所有$\cos \frac{m_i \pi x_i}{a_i}$（其中$m_i \ge 0$）。

::: proposition prop:psv-rectangle (长方体上的乘积) {lean="none: Mathlib has no completeness of products of sine functions in L2 of a box"}
对每个变量$x_i$，从两张表中选一张。从每张表各取一个函数，所得乘积在$L^2(Q)$中正交，且没有一个为$0$。如果$f \in L^2(Q)$与它们都正交，则$f = 0$几乎处处成立。所以除以各自的范数后，它们构成$L^2(Q)$的完备标准正交系。每个乘积都是$-\Delta u = \lambda_m u$的解，其中$\lambda_m$由@eq:psv-box给出。
:::

::: proof
两个这种函数的乘积的积分，等于$n$个在区间$(0, a_i)$上的积分的乘积。不同的正弦在区间上正交，不同的余弦也如此。

*一个变量。* 设$f \in L^2(0, a)$与所有正弦正交。它的奇延拓到$(-a, a)$后，因为是奇函数而与所有余弦正交，按假设也与所有正弦正交。所以它的傅里叶系数全为$0$，由@thm:hilb-trig-complete（从$[-\pi, \pi]$缩放到$[-a, a]$）得$f = 0$几乎处处成立。对余弦，改用偶延拓。

*从$n - 1$个变量到$n$个变量。* 记$x = (x', x_n)$。设$f$与所有乘积$p(x') q(x_n)$正交。对每个$p$，令$F_p(x_n) = \int f(x', x_n) p(x') \, dx'$。由富比尼定理和柯西-施瓦茨不等式，$F_p$对几乎每个$x_n$有定义，且属于$L^2(0, a_n)$。它与所有$q$正交，所以由一个变量的情形，$F_p = 0$几乎处处成立。$p$只有可数多个。所以对几乎每个$x_n$，所有数$F_p(x_n)$都等于$0$，且$f(\cdot, x_n)$平方可积。由$n - 1$个变量的情形，$f(\cdot, x_n) = 0$几乎处处成立。因此$f = 0$在$Q$上几乎处处成立。
:::

在所有变量都用正弦时，每个乘积在$\partial Q$上为零。在所有变量都用余弦时，法向导数在每一边上为$0$。

::: example ex:psv-square (方形膜)
设$Q = (0, \pi)^2$。特征值为$m^2 + k^2$，依次为$2, 5, 5, 8, 10, 10, 13, 13, \dots$。值$5$是二重的：$\sin x \sin 2y$和$\sin 2x \sin y$都是解，它们的任意组合也是解。由于$\sin 2x = 2 \sin x \cos x$，
$$ \cos\alpha \, \sin x \sin 2y + \sin\alpha \, \sin 2x \sin y = 2 \sin x \sin y \, ( \cos\alpha \cos y + \sin\alpha \cos x ) . $$ {#eq:psv-five}
前两个因子在内部为正。所以膜静止在$\cos\alpha \cos y = -\sin\alpha \cos x$处。当$\alpha = 0$时这是直线$y = \frac\pi2$，当$\alpha = \frac\pi4$时这是对角线$x + y = \pi$，当$\alpha = \frac{3\pi}{4}$时这是对角线$y = x$，其他角度时为曲线。
:::

::: definition def:psv-nodal (节点集)
开集$U$上连续函数$u$的**节点集**，是满足$u(x) = 0$的点$x \in U$的集合。
:::

::: lean def:psv-nodal
:::

@fig:psv-square-modes展示了这一族中的四个成员。它们发出的音相同，所以音不能决定节点集。振动板上的沙粒会聚集在这些线上。

::: figure fig:psv-square-modes {fig=n9-psv-square-modes width=0.95}
正方形上的节点集 $(0, \pi)^2$ 对于特征值 $5$：函数 @eq:psv-five 满足 $\alpha = 0$、$\frac\pi8$、$\frac\pi4$ 和 $\frac{3\pi}{4}$。该函数在深色区域为正，在浅色区域为负。
:::

## 一块有一面温暖的板

设 $Q = (0, a) \times (0, b)$。我们寻找 $u$，在 $\Delta u = 0$上满足 $Q$，且在边 $y = b$上给定值 $g(x)$，在其他三条边 $0$上也给定值。设 $g$在 $[0, a]$上属于类 $C^1$，且满足 $g(0) = g(a) = 0$，其正弦系数为 $b_k$。@sec:psv-rod的乘积在 $x = 0$、$x = a$和 $y = 0$处为零，给出
$$ u(x, y) = \sum_{k=1}^\infty b_k \, \frac{\sinh(k\pi y/a)}{\sinh(k\pi b/a)} \, \sin \frac{k\pi x}{a} . $$ {#eq:psv-plate}
商介于$0$与$1$之间，对应$0 \le y \le b$。导数$g'$具有余弦系数$\frac{k\pi}{a} b_k$，其平方和为有限值。由Cauchy-Schwarz不等式结合$\sum k^{-2}$，得$\sum |b_k|$为有限值。因此该级数在$\overline Q$上一致收敛，其和函数在该区域连续，且在四边边界上取到正确的值。对于$y \le b - \delta$，当$k$充分大时，商至多为$2 e^{-k\pi\delta/a}$。因此可逐项求导，且$u$是调和的。对于在四边边界上且在四个角点处为零的数据，加上四个这样的解。

常数$g = 1$在角点处不为零。当$k$为奇数时，其系数为$\frac{4}{k\pi}$，级数在$y < b$处仍收敛。在正方形中心处它给出
$$ \sum_{k \ \text{odd}} \frac{4}{k\pi} \, (-1)^{(k-1)/2} \, \frac{1}{2 \cosh(k\pi/2)} = 0.253716 - 0.003812 + 0.000099 - \cdots = 0.2500 . $$
第三章通过将平方（@ex:plp-hot-side）转化为求值，得到了精确值$\frac14$。

::: check chk:psv-rectangles
1. 平方算子$(0, \pi)^2$有三个独立的特征函数时，其最小特征值是多少？
2. 求矩形$(0, 2) \times (0, 1)$在各边上的值$0$对应的$\lambda_1$、$\lambda_2$和$\lambda_3$。
3. 兰兰在证明@prop:psv-rectangle时，为何要使用乘积$p$构成可数集这一事实？
:::
