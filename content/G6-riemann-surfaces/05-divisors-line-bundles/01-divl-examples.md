---
title: 零点与极点
---

本节的例子是第1至第3章中的函数和微分。对每个例子，我们列出阶数不为$0$的点，以阶数为系数。当$\mathbb{P}^1$上的点或环面上的点用数$a$表示时，我们在表中写作$[a]$，这样$[1] - [0]$就是两个点的形式差，而不是一个数。点$\infty$不加括号。

## 有理函数

在$\mathbb{P}^1$上，函数$z$在$0$处有一个单零点，在$\infty$处有一个单极点。我们写
$$ \operatorname{div} z = [0] - \infty . $$
最简形式的有理函数$f = c \, (z - a_1) \cdots (z - a_m)/((z - b_1) \cdots (z - b_n))$，其中$c \neq 0$，其零点为$a_j$，极点为$b_k$，在$\infty$处的阶数为$n - m$（@prop:rsurf-sphere-functions）。因此
$$ \operatorname{div} f = [a_1] + \dots + [a_m] - [b_1] - \dots - [b_n] + (n - m) \, \infty . $$ {#eq:divl-rational-divisor}
系数之和为$0$。这些数据确定$f$，只差因子$c$。反之，每一组系数为整数、和为$0$的点都来自一个有理函数：对表中的有限点$a$，乘以$z - a$的幂即可，此时$\infty$处的系数也就对了。

## 椭圆函数

在环面$\mathbb{C}/\Lambda$上，函数$\wp$在$[0]$处有二阶极点，且没有其他极点。对$c \in \mathbb{C}$，由@thm:ell-zeros-poles知函数$\wp - c$有两个零点；又因为$\wp$是偶函数，这两个零点为$[a]$和$[-a]$，对某个$a$。因此
$$ \operatorname{div}(\wp - \wp(a)) = [a] + [-a] - 2 [0] , \qquad a \notin \Lambda . $$ {#eq:divl-wp}
若$2a \in \Lambda$，则两个零点是同一点，即二重零点（@fig:divl-wp-divisor）。这样的点有三个，即半周期。它们是$\wp'$的零点，因此$\operatorname{div} \wp' = [\frac{\omega_1}{2}] + [\frac{\omega_2}{2}] + [\frac{\omega_1 + \omega_2}{2}] - 3 [0]$。

::: figure fig:divl-wp-divisor {fig=g6-divl-wp-divisor width=0.9}
$\wp - e$在由$\Lambda$构成的平行四边形中的除子，中心在$0$。位于$0$处的极点用正方形表示，标记为$-2$；零点用点表示。(a) 对大多数值$e$，有两个单零点$a$和$-a$。(b) 当$e = \wp(\frac{\omega_1}{2})$时，半周期$\frac{\omega_1}{2}$是二重零点。对边上的点$\frac{\omega_1}{2}$和$-\frac{\omega_1}{2}$是环面上的同一点。
:::

这里系数之和又为$0$，但这不足以确定一个函数。没有椭圆函数只有一个单零点和一个单极点（@cor:ell-no-order-one）。在@eq:divl-wp中，零点$a$和$-a$的和在$\mathbb{C}/\Lambda$中也为$0$。由阿贝尔关系（@thm:ell-abel）可知，这对每个非常数椭圆函数都成立：零点之和减去极点之和在$\mathbb{C}/\Lambda$中为$0$。

## 亏格为 2 的曲面

设$X$为紧致曲面$y^2 = x^5 - 1$，其上有一个点$\infty$对应于$x = \infty$。设$P_\pm = (0, \pm i)$和$Q_k = (\zeta^k, 0)$为$k = 0, \dots, 4$的局部坐标，其中$\zeta = e^{2 \pi i/5}$。在$P_\pm$处，函数$x$是一个坐标图。在$Q_k$处，函数$y$是一个坐标图，且$x - \zeta^k$在此处有二重零点。在$\infty$处，函数$v$（关于@eq:rsurf-second-chart）是一个坐标图，且$u = 1/x$在此处有二重零点，因为$v^2 = u - u^6$。因此，$x = 1/u$的阶为$-2$，$y = v/u^3$的阶为$1 - 6 = -5$。这给出了@fig:divl-opening的除子：
$$ \operatorname{div} x = P_+ + P_- - 2 \infty , \qquad \operatorname{div} y = Q_0 + Q_1 + Q_2 + Q_3 + Q_4 - 5 \infty . $$ {#eq:divl-xy}
在系数之和为$0$时，正如@thm:brc-degree所要求的：一个非常数函数取值$0$和$\infty$的次数相等。

微分也有除子。微分$dx$在$Q_k$附近是$2y \, dy/(5 x^4)$，有一个单零点。由@eq:sdf-order-df知，它在$\infty$处的阶为$-3$，且没有其他零点或极点。所以
$$ \operatorname{div}(dx) = Q_0 + Q_1 + Q_2 + Q_3 + Q_4 - 3 \infty , \qquad \operatorname{div} \Big( \frac{dx}{y} \Big) = 2 \infty . $$ {#eq:divl-dx}
两者都有@thm:sdf-degree的次数$2 = 2g - 2$，并且它们的差是$\operatorname{div} y$。

## 两个问题

在$\mathbb{P}^1$上，满足系数之和为$0$的点列总是来自一个函数。在环面上则会多出一个条件。在$X$上，点列$P_+ - \infty$不来自任何函数，因为若存在这样的函数，它便只有一个单极点，这会使$X$与$\mathbb{P}^1$双全纯等价的结论（@cor:brc-simple-pole）成立。因此，第一个问题是哪些点列是某函数的除子。第二个问题是：至多在指定点有极点的函数构成的空间有多大。例如，在$\mathbb{P}^1$上，至多在$\infty$处有阶为$2$的极点的函数是次数不超过$2$的多项式，它们构成维数为$3$的空间。在$X$上，这些函数是$a + b x$，构成维数为$2$的空间，如第5.3节所示。本章为这两个问题建立语言，并对球面和环面给出解答。对于所有紧致曲面，第6章把第二个问题的答案确定到二阶误差项，第7章回答第一个问题。

::: check chk:divl-examples
1. 写出$z^2/(z - 1)$在$\mathbb{P}^1$上的除子，并找出除子为$2 [i] - [0] - \infty$的函数。
2. 求$1/x$与$x^2/y$在$y^2 = x^5 - 1$上的除子。
3. 求$x \, dx/y$在$y^2 = x^5 - 1$上的除子。
:::
