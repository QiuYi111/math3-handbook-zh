---
title: 数据与良定问题
---

## 三种数据类型

设$U$是$\mathbb{R}^n$中的有界开集，边界属于$C^1$类，外单位法向量为$\nu$。狄利克雷数据给出$u$在$\partial U$上的值。诺伊曼数据给出$\partial_\nu u$在$\partial U$上的值。拉普拉斯方程的狄利克雷问题要求找一个调和函数，使其具有给定的狄利克雷数据。

对于阶数为$m$的方程，柯西数据给出曲面$S$上的$u$以及所有阶数小于$m$的法向导数。当$m = 2$时，它们给出$u$和$\partial_\nu u$。**柯西问题**要求在$S$附近找一个解，使其具有给定的柯西数据。对于常微分方程，曲面是一个点，柯西问题就是初值问题。当$S$是集合$t = 0$，且方程关于$t$的阶数为$m$时，数据是时刻$0$的$u$、$u_t$、…、$\partial_t^{m-1} u$。对于热方程，关于$t$的阶数为$1$，虽然只给出$u(x, 0) = g(x)$，仍称之为柯西问题。@fig:pcl-data展示了每种类型所需的数据，第3至6章证明了这一点。

::: figure fig:pcl-data {fig=n9-pcl-data width=0.95}
对于每种情况给出的数据。 (a) 拉普拉斯方程：在整个边界上有一个条件。 (b) 区间上的热方程：$u$ 在 $t = 0$ 处，且在每个端点各有一个条件。 (c) 区间上的波动方程：$u$ 和 $u_t$ 在 $t = 0$ 处，且在每个端点各有一个条件。
:::

::: definition def:pcl-well-posed (适定问题)
一个问题由一个方程、一个数据集合 $X$ 和一个所求解的函数集合 $Y$ 构成。在 $X$ 和 $Y$ 上给出了距离。如果满足以下条件，则该问题是一个**良定问题**：

1. 对每一个$g \in X$，都存在一个解$u \in Y$。
2. 对每一个$g \in X$，在$Y$中至多有一个解；
3. 解连续依赖于数据：若$g_n \to g$在$X$中成立，则相应的解满足$u_n \to u$在$Y$中成立。
:::

::: lean def:pcl-well-posed
:::

哈达玛于1902年提出了前两个性质[@hadamard1902]，他的讲座中讨论了第三个性质[@hadamard1923]。测量数据有误差，程序也会舍入数值。没有第三个性质，算出的解可能与真解毫无关系。断言一个问题适定，必须指明$X$和$Y$。

::: example ex:pcl-neumann (无唯一解的问题)
考虑$U$中的$\Delta u = 0$，边界条件为$\partial U$上的$\partial_\nu u = h$。若$u$是一个解，则对每个常数$C$，$u + C$也是解，所以第二个性质不成立。第一个性质也不成立。由散度定理，对于在边界上属于$C^2$类的解，有$\int_{\partial U} h \, dS = \int_U \Delta u \, dx = 0$。因此当$\int_{\partial U} h \, dS \ne 0$时，不存在这样的解。
:::

::: example ex:pcl-heat-circle (圆上的热方程)
设$X$为圆上傅里叶级数绝对收敛的实连续函数集合，距离为$\max |f - g|$。设$Y$为$\mathbb{T} \times [0, \infty)$上有界连续函数的集合，这些函数对$t > 0$满足$u_t = u_{\theta\theta}$，距离为$\sup |u - v|$。由@thm:fwrk-heat，对每个$f \in X$恰好有一个解。由该定理的第3部分，它不超过$\max |f|$。该部分应用于$f - g$，给出$\sup |u - v| \le \max |f - g|$。所以该问题是适定的。
:::

## 哈达玛的例子

在平面上取拉普拉斯方程，给定在直线$y = 0$上的柯西数据：
$$ u_{xx} + u_{yy} = 0 , \qquad u(x, 0) = 0 , \qquad u_y(x, 0) = g(x) . $$ {#eq:pcl-hadamard-problem}
这条线不是特征线，因此根据@prop:pcl-cauchy-data，数据符合该方程。

::: proposition prop:pcl-hadamard (哈达玛的例子) {lean="none: this library has only that the functions solve the problem, not that the problem is not well posed"}
对于$n \ge 1$设$g_n(x) = e^{-\sqrt n} \sin nx$和
$$ u_n(x, y) = \frac{e^{-\sqrt n}}{n} \sin nx \, \sinh ny . $$

1. 函数$u_n$在整个平面上解@eq:pcl-hadamard-problem并满足$g = g_n$。
2. 对每一个$k \ge 0$，$\sup_x |g_n^{(k)}(x)| \to 0$作为$n \to \infty$。
3. 对每一个$y \ne 0$，$\sup_x |u_n(x, y)| \to \infty$作为$n \to \infty$。

设$X$包含$0$及所有$g_n$，其距离使用$g$与有限多个导数的上确界范数。设$Y$包含$0$及所有$u_n$，并设在$Y$中收敛可推出在直线$y = y_0$上一致收敛，且$0 < |y_0| < \delta$。则在条带$|y| < \delta$上的柯西问题@eq:pcl-hadamard-problem不适定。
:::

::: proof
第一部分：我们有$(u_n)_{xx} = -n^2 u_n$和$(u_n)_{yy} = n^2 u_n$。另外$\sinh 0 = 0$，而$(u_n)_y = e^{-\sqrt n} \sin nx \cosh ny$在$g_n$处是$y = 0$。

第二部分：导数$g_n^{(k)}$等于$\pm n^k e^{-\sqrt n}$乘以$\sin nx$或$\cos nx$。所以它的最大绝对值是$n^k e^{-\sqrt n}$，当$s = \sqrt n$时，它等于$s^{2k} e^{-s}$，从而趋于$0$。

第三部分：$x$的最大值是
$$ \sup_x |u_n(x, y)| = \frac{e^{-\sqrt n}}{n} \sinh n|y| = \frac{e^{n|y| - \sqrt n}}{2n} \big( 1 - e^{-2n|y|} \big) . $$ {#eq:pcl-hadamard-size}
对于固定的$y \ne 0$，当$n$足够大时，指数$n|y| - \sqrt n$至少为$n|y|/2$，且$e^{n|y|/2}/n \to \infty$。

最后，假设该问题是适定的。由唯一性，$u_n$是数据$g_n$的解，$0$是数据$g = 0$的解。由第2部分，$g_n \to 0$在$X$中成立。所以$u_n \to 0$在直线$y = y_0$上一致成立，这与第3部分矛盾。
:::

::: example ex:pcl-hadamard-numbers (取$n = 100$时的哈达玛数据)
当$n = 100$时，数据的大小为$e^{-10} = 4.54 \cdot 10^{-5}$。在$y = 1$处，解的大小为
$$ \frac{e^{-10}}{100} \sinh 100 = \frac{e^{90}}{200} \big( 1 - e^{-200} \big) = 6.10 \cdot 10^{36} . $$
在$y = 0.1$处，$e^{-10} \sinh 10$接近$\frac12$，此时大小仍只有$0.0050$。@fig:pcl-hadamard展示了它随$n$的增长。
:::

::: figure fig:pcl-hadamard {fig=n9-pcl-hadamard width=0.75}
数据的大小$e^{-\sqrt n}$以及在$y = 1$处解的大小@eq:pcl-hadamard-size，以对数尺度表示。在$n = 100$处，它们是$4.5 \cdot 10^{-5}$和$6.1 \cdot 10^{36}$。
:::

存在性也不成立。若$g$不是实解析的，则@eq:pcl-hadamard-problem在条带$0 \le y < \delta$上没有属于$C^2$类的解（@exr:pcl-hadamard-lectures）。

## 时间反向的热方程

已知杆在时刻$T$的温度，问在时刻$0$它的温度是多少？作代换$s = T - t$后，热方程$u_t = u_{xx}$变为$u_s = -u_{xx}$。它在$s = 0$处满足数据$\sin nx$的解为$e^{n^2 s} \sin nx$。所以频率$n$的误差会放大$e^{n^2 s}$倍，比哈达玛的例子中增长得还快。@exr:pcl-backward-heat给出了精确表述。

寻找污染源头是一个这样的问题。此时需要更多信息，例如解的一个上界 [@isakov2017]。

::: check chk:pcl-well-posed
1. 在平面上，对于带数据$u(x, 0) = g(x)$的$u_x = 0$，三个性质中哪些不成立？
2. 在@prop:pcl-hadamard中将$e^{-\sqrt n}$替换为$\frac1n$。第2部分和第3部分仍然成立吗？
3. 某程序求解@eq:pcl-hadamard-problem时，舍入误差的大小为$10^{-16}$。要使$y = 1$处的误差大小达到$1$，$n$大约应为多少？
:::
