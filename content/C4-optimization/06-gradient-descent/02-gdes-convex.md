---
title: L-光滑凸函数的速率
---

本节中，$f$是凸函数且L-光滑的，它有一个最小值点$x^*$，因此$f^* = f(x^*)$和$\nabla f(x^*) = 0$成立。我们证明，采用步长$1/L$的梯度下降法使差距至少以$1/k$的速率减小。证明先给出一步的不等式，再求和使各项相消，这是本卷后面所有收敛速率证明的共同模式。

## 迭代点不会远离最小值点

::: proposition prop:gdes-monotone-distance (迭代点不会远离最小值点) {lean="none: the proof needs the co coercivity of the gradient, which Mathlib does not have"}
设$f$是凸函数且L-光滑的，$x^*$是$f$的最小值点，且$0 < t \le 2/L$。那么@eq:gdes-iteration中取$t_k = t$的迭代满足
$$ \lVert x_{k+1} - x^* \rVert^2 \le \lVert x_k - x^* \rVert^2 - t \Big( \frac{2}{L} - t \Big) \lVert \nabla f(x_k) \rVert^2 . $$ {#eq:gdes-monotone-distance}
特别地，$\lVert x_{k+1} - x^* \rVert \le \lVert x_k - x^* \rVert$。
:::

::: proof
记$g_k = \nabla f(x_k)$。展开平方：
$$ \lVert x_{k+1} - x^* \rVert^2 = \lVert x_k - x^* - t g_k \rVert^2 = \lVert x_k - x^* \rVert^2 - 2t \langle g_k, x_k - x^* \rangle + t^2 \lVert g_k \rVert^2 . $$
余强制不等式（@prop:cvxf-cocoercive）取$x = x_k$、$y = x^*$和$\nabla f(x^*) = 0$，得到$\langle g_k, x_k - x^* \rangle \ge \frac1L \lVert g_k \rVert^2$。由于$t > 0$，
$$ \lVert x_{k+1} - x^* \rVert^2 \le \lVert x_k - x^* \rVert^2 - \frac{2t}{L} \lVert g_k \rVert^2 + t^2 \lVert g_k \rVert^2 , $$
这就是@eq:gdes-monotone-distance。当$t \le 2/L$时，@eq:gdes-monotone-distance的最后一项不为正。
:::

所以对每个最小值点$x^*$，所有迭代点都落在以$x^*$为球心、半径为$\lVert x_0 - x^* \rVert$的球内。

## 速率

::: theorem thm:gdes-convex-rate (凸函数的梯度下降法收敛速度) {lean="none: Mathlib has no convergence rates for gradient descent, and the proof needs a long telescoping argument"}
设$f$是凸函数且L-光滑的，它有一个最小值点$x^*$。取固定步长$t = 1/L$的梯度下降法，对每个$k \ge 1$，有
$$ f(x_k) - f^* \le \frac{L \lVert x_0 - x^* \rVert^2}{2k} . $$ {#eq:gdes-convex-rate}
:::

证明分两步。

1. 一步不等式。对每个$k \ge 0$，
$$ f(x_{k+1}) - f^* \le \frac{L}{2} \Big( \lVert x_k - x^* \rVert^2 - \lVert x_{k+1} - x^* \rVert^2 \Big) . $$ {#eq:gdes-basic}
它由下降引理和凸性得到。
2. 求和。对$j = 0, \dots, k - 1$把@eq:gdes-basic相加。右边相消后至多为$\frac{L}{2} \lVert x_0 - x^* \rVert^2$。由于$f(x_j)$是递减的，左边至少为$k (f(x_k) - f^*)$。

::: proof
第1步。记$g = \nabla f(x_k)$。由充分下降@eq:cvxf-sufficient-decrease得
$$ f(x_{k+1}) \le f(x_k) - \frac{1}{2L} \lVert g \rVert^2 . $$
由凸性的一阶条件@eq:cvxf-first-order，取$x = x_k$和$y = x^*$，得到$f(x_k) \le f^* + \langle g, x_k - x^* \rangle$。合起来，
$$ f(x_{k+1}) - f^* \le \langle g, x_k - x^* \rangle - \frac{1}{2L} \lVert g \rVert^2 . $$
现在配方。记$a = x_k - x^*$，并由$x_{k+1} - x^* = a - g/L$，
$$ \frac{L}{2} \Big( \lVert a \rVert^2 - \lVert a - \tfrac1L g \rVert^2 \Big) = \frac{L}{2} \Big( \frac2L \langle g, a \rangle - \frac{1}{L^2} \lVert g \rVert^2 \Big) = \langle g, a \rangle - \frac{1}{2L} \lVert g \rVert^2 . $$
所以上面式子的右边等于@eq:gdes-basic的右边。

第2步。对$j = 0, 1, \dots, k - 1$把@eq:gdes-basic相加：
$$ \sum_{j=1}^{k} \big( f(x_j) - f^* \big) \le \frac{L}{2} \Big( \lVert x_0 - x^* \rVert^2 - \lVert x_k - x^* \rVert^2 \Big) \le \frac{L}{2} \lVert x_0 - x^* \rVert^2 . $$
由@prop:gdes-one-step取$t = 1/L$，函数值递减：对$j \le k$有$f(x_k) \le f(x_j)$。所以左边的和至少为$k (f(x_k) - f^*)$。再除以$k$。
:::

这个界对每个最小值点都成立，而且不依赖于维数$n$。@exr:gdes-convex-rate-proof把它推广到每个固定步长$t \in (0, 1/L]$，界为$\lVert x_0 - x^* \rVert^2 / (2tk)$。

## 次线性收敛

当误差序列$e_k \to 0$趋于$0$的速度比所有等比序列（如$c/k$或$c/k^2$）都慢时，称它具有**次线性收敛**。在$\log e_k$对$\log k$的图上，误差$c/k^p$是一条斜率为$-p$的直线；对于$c/k$，每多得到一位数字，所需的步数是前一位的十倍。

$1/k$的速率真会出现吗？@sec:gdes-strong的线性速率依赖于$\mu$，当$\mu$很小时，它说明不了什么。@fig:gdes-sublinear给出了这样的例子。函数
$$ f(x) = \frac12 \sum_{i=0}^{29} 2^{-i} x_i^2 \qquad \text{on } \mathbb{R}^{30} $$ {#eq:gdes-octaves}
的$L = 1$和$\mu = 2^{-29} \approx 1.9 \cdot 10^{-9}$。从$x_0 = (1, \dots, 1)$出发、取$t = 1$的梯度下降法，每一步把坐标$x_i$乘以$1 - 2^{-i}$。所以
$$ f(x_k) = \frac12 \sum_{i=0}^{29} 2^{-i} \big( 1 - 2^{-i} \big)^{2k} . $$
界@eq:gdes-convex-rate是$15/k$。乘积$k f(x_k)$在$k = 1$时为$0.238$，在$k = 100$时为$0.3589$，在$k = 10^5$时为$0.3606$（`TestConvexRate`）。

::: figure fig:gdes-sublinear {fig=c4-gdes-sublinear width=0.8}
取$t = 1/L$的梯度下降法在@eq:gdes-octaves上从$(1, \dots, 1)$出发，用对数坐标作图。由@thm:gdes-convex-rate给出的界$15/k$是一条斜率为$-1$的直线。差距$f(x_k)$起初是弯曲的，大约从$k = 100$起与这条界平行，约为$0.36/k$。
:::

第$i$个坐标项至多为$\frac12 \lambda e^{-2k\lambda}$，其中$\lambda = 2^{-i}$。经过$k$步后，满足$\lambda$远大于$1/k$的项已消失。满足$\lambda < 1/k$的项加起来小于$1/k$，而满足$\lambda$接近$1/k$的少数项贡献的量级为$1/k$。每一段曲率依次被消去。速率$1/k$对一阶方法来说并不是最好的：第7章能达到$1/k^2$的阶。

## 非凸函数

没有凸性，就没有可以界定的差距。不过下降引理不需要凸性，充分下降给出梯度范数的速率。

::: theorem thm:gdes-nonconvex-rate (非凸函数的梯度下降速率)
设$f$是L-光滑的且有下界，且$f_{\inf} = \inf f$。取固定步长$t = 1/L$的梯度下降法，对每个$k \ge 1$，有
$$ \min_{0 \le j < k} \lVert \nabla f(x_j) \rVert^2 \le \frac{2L \big( f(x_0) - f_{\inf} \big)}{k} . $$ {#eq:gdes-nonconvex-rate}
此外 $\nabla f(x_k) \to 0$。
:::

::: proof
由@eq:cvxf-sufficient-decrease，对每个$j$有$\frac{1}{2L} \lVert \nabla f(x_j) \rVert^2 \le f(x_j) - f(x_{j+1})$。把$j = 0, \dots, k - 1$的这些不等式相加。右边逐项相消：
$$ \frac{1}{2L} \sum_{j=0}^{k-1} \lVert \nabla f(x_j) \rVert^2 \le f(x_0) - f(x_k) \le f(x_0) - f_{\inf} . $$
$k$个数的最小值不超过它们的平均值，由此得到@eq:gdes-nonconvex-rate。这个部分和的上界对每个$k$都成立，所以级数$\sum_j \lVert \nabla f(x_j) \rVert^2$收敛，其各项趋于$0$。
:::

::: lean thm:gdes-nonconvex-rate
:::

该定理给出的是前$k$次迭代中的一个近似临界点，而非接近最小值的点。取
$$ f(x, y) = 1 - \cos x + \tfrac12 (1 - \cos 3y) , $$
其 Hessian 为$\operatorname{diag}(\cos x, \frac92 \cos 3y)$，所以由中值不等式（@thm:mean-value-inequality）得$L = \frac92$。从$(\pi, 1)$出发，第一个坐标保持在$\pi$，因为$\sin \pi = 0$，而且迭代收敛到鞍点$(\pi, 0)$，该点的 Hessian 为$\operatorname{diag}(-1, \frac92)$。第12章会再讲鞍点，并用@thm:gdes-nonconvex-rate。

::: check chk:gdes-convex
取$t = 1/L$的梯度下降法在满足$L = 2$的凸函数上运行，从距最小值点$3$处出发。要保证$f(x_k) - f^* \le 10^{-2}$，@thm:gdes-convex-rate至少需要多少步？@prop:gdes-monotone-distance对迭代点的位置说明了什么？
:::
