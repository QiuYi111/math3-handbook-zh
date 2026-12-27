---
title: 坐标所不能消除的东西
---

固定黎曼流形上的一点$p$，设其维数为$n$，再取一张坐标卡$x$，满足$x(p) = 0$。我们在不同的坐标卡中比较点$p$处的泰勒系数。

## 值与一阶导数

新的坐标卡$y$满足$x^i = a^i_k y^k + \frac{1}{2} b^i_{kl} y^k y^l + \frac{1}{6} c^i_{klm} y^k y^l y^m + \dots$，其中$b$和$c$关于下标对称，并且满足$\tilde{g}_{kl} = \frac{\partial x^i}{\partial y^k} \frac{\partial x^j}{\partial y^l} \, g_{ij}$。

*取值。* 有$\frac{1}{2} n(n + 1)$个值$g_{ij}(0)$。借助$T_pM$的一组标准正交基，矩阵$a$使$\tilde{g}(0)$成为单位矩阵。从现在起，设$g_{ij}(0) = \delta_{ij}$和$a = 1$。

*一阶导数。* 共有$n \cdot \frac{1}{2} n(n + 1)$个。同样多的一阶导数系数$b^i_{kl}$可以自由选取。利用$b^i_{kl} = -\Gamma^i_{kl}(0)$，$\tilde{g}$在$0$处的所有一阶导数都为零。事实上，由乘积法则得$\partial_m \tilde{g}_{kl}(0) = \partial_m g_{kl}(0) + b^l_{km} + b^k_{lm}$，并且由于联络是度量的，在$0$处有$\partial_m g_{kl} = \Gamma^l_{mk} + \Gamma^k_{ml}$。

## 二阶导数

有$\frac{1}{2} n(n+1) \cdot \frac{1}{2} n(n+1)$个二阶导数$\partial_k \partial_l g_{ij}(0)$。为了保留已有内容，我们只能使用系数$c^i_{klm}$。共有$n \cdot \binom{n+2}{3}$个。它们的差别是
$$ \frac{n^2 (n+1)^2}{4} - \frac{n^2 (n+1)(n+2)}{6} = \frac{n^2 (n+1)}{12} \big( 3(n+1) - 2(n+2) \big) = \frac{n^2(n^2 - 1)}{12} . $$ {#eq:rcur-count}
所以，每选一次坐标，至少有这么多个数保持不变。对$n = 1$，这个数是$0$：每条曲线都有单位速度参数，因此它局部等距于直线。对$n = 2, 3, 4$，则分别是$1$、$6$和$20$。

对$n = 2$，你知道这个数。由@thm:egr-theorema-egregium，$\mathbb{R}^3$中曲面的高斯曲率只依赖于度量。在一张坐标卡中，若在$p$处$g_{ij} = \delta_{ij}$且$\partial_k g_{ij} = 0$，则 Brioschi 公式（@thm:egr-brioschi）写成
$$ K(p) = \partial_1 \partial_2 g_{12} - \tfrac{1}{2} \, \partial_1 \partial_1 g_{22} - \tfrac{1}{2} \, \partial_2 \partial_2 g_{11} . $$ {#eq:rcur-brioschi}

下一节找出一个张量，其分量是二阶导数的恰当组合。它的对称性使得恰好有$\frac{1}{12} n^2(n^2-1)$个自由分量（@prop:rcur-dimension）。

::: check chk:rcur-opening
1. 计算$n = 2$的三个数值：@eq:rcur-count（二阶导数、系数$c$、差值）。
2. 证明$c$不会改变@eq:rcur-brioschi中的二阶导数组合。
:::
