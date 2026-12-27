---
title: 梅尔策定理
---

对于$K$，级数@eq:cst-kernel-expansion变为
$$ \min(x, y) - x y = \sum_{n=1}^{\infty} \frac{2 \sin(n \pi x) \sin(n \pi y)}{n^2 \pi^2} . $$
在对角线$y = x$上，左边为$x (1 - x)$，含积分$\frac16$，右边含积分$\sum_n 1/(n^2 \pi^2)$。若在对角线上相等，就会得到$\sum_n 1/n^2 = \pi^2/6$。但@eq:cst-kernel-expansion在$L^2([0, 1]^2)$中成立，而对角线的测度为$0$。@fig:cst-mercer显示部分和确实在那些点上趋于$x (1 - x)$，梅尔克定理证明了这一点。

::: figure fig:cst-mercer {fig=n7-cst-mercer width=0.6}
部分和$\sum_{n \le N} 2 \sin^2(n \pi x)/(n^2 \pi^2)$在$[0, 1]$上、对$N = 1, 2, 4, 8$作图（细线），位于函数$x (1 - x)$（粗线）之下。每加入的一项$\ge 0$。所以部分和随$N$增大而增加。对$N = 8$，差距约为$0.016$。
:::

## 正核

本节中$[a, b]$是一个紧区间，核是定义在$[a, b]^2$上的连续函数。

::: definition def:cst-positive-kernel (Mercer核)
$[a, b]^2$上的连续函数$k$称为**梅尔克核**，如果对所有$x, y$有$k(y, x) = \overline{k(x, y)}$，并且对一切点$x_1, \dots, x_m \in [a, b]$和数$c_1, \dots, c_m \in \mathbb{K}$，
$$ \sum_{i, j = 1}^{m} \overline{c_i} \, k(x_i, x_j) \, c_j \ge 0 . $$
:::

::: lean def:cst-positive-kernel
:::

所以每个矩阵$(k(x_i, x_j))$是半正定的，且$k(x, x) \ge 0$。由@thm:cst-hilbert-schmidt-kernel在$[a, b]$上的应用，$T_k$是紧致的，而$k$的对称性使其为自伴的。

该条件使$T_k$为正。对连续$f$，$\langle f, T_k f \rangle$是Riemann和$h^2 \sum_{i, j} \overline{f(x_i)} k(x_i, x_j) f(x_j) \ge 0$的极限，其中$x_i$是长为$h$的$m$个子区间的中点。连续函数在$L^2[a, b]$中稠密，因此对每个$f$有$\langle f, T_k f \rangle \ge 0$。@exr:cst-mercer-positive证明了逆命题。

特征函数是连续的。对$f \in L^2[a, b]$，柯西-施瓦茨不等式给出$|T_k f(x) - T_k f(x')| \le \sup_y |k(x, y) - k(x', y)| \, \sqrt{b - a} \, \lVert f \rVert$，因此$e_n = T_k e_n / \mu_n$有连续代表元，我们始终使用它。

形式为$k(x, y) = \int_0^1 \overline{g_x(t)} g_y(t) \, dt$的核，其中$x \mapsto g_x$从$[a, b]$连续到$L^2[0, 1]$，是一个Mercer核，因为定义中的求和是$\lVert \sum_j c_j g_{x_j} \rVert^2$。本节中的两个核都具有这种形式：
$$ \min(x, y) = \int_0^1 \mathbb{1}_{[0, x]} \mathbb{1}_{[0, y]} \, dt , \qquad \min(x, y) - x y = \int_0^1 \big( \mathbb{1}_{[0, x]} - x \big) \big( \mathbb{1}_{[0, y]} - y \big) \, dt . $$ {#eq:cst-gram-kernels}

## 梅尔策定理

::: theorem thm:cst-mercer (梅尔策定理) {lean="none: Mathlib has no theorem of Mercer and no expansion of a continuous kernel in eigenfunctions"}
设$k$是定义在$[a, b]^2$上的Mercer核，且$\mu_n$和$e_n$分别为$T_k$的特征值和连续特征函数，如@thm:cst-spectral所述。则
$$ k(x, y) = \sum_n \mu_n \, e_n(x) \, \overline{e_n(y)} , $$ {#eq:cst-mercer}
级数在$[a, b]^2$上绝对且一致收敛。特别地，
$$ \sum_n \mu_n = \int_a^b k(x, x) \, dx . $$ {#eq:cst-trace}
:::

这就是**梅尔克定理**，@exr:cst-mercer-proof用迪尼定理（@prop:nsp-dini）给出了证明。

对于一个矩阵，特征值之和与对角线元素之和都等于迹。

::: proposition prop:cst-basel ($1/n^2$的和)
$$ \sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} . $$
:::

::: proof
核$\min(x, y) - x y$为$K$是Mercer核，依据@eq:cst-gram-kernels。其特征值为$1/(n^2 \pi^2)$，且$k(x, x) = x (1 - x)$。由@eq:cst-trace得$\sum_n 1/(n^2 \pi^2) = \int_0^1 x (1 - x) \, dx = \frac16$。
:::

::: lean prop:cst-basel
:::

## 核 $\min(x, y)$

核$\min(x, y)$是布朗运动的协方差。@fig:cst-min-kernel将其表示为关于$x$的函数，并展示了其前几个特征函数。

::: figure fig:cst-min-kernel {fig=n7-cst-min-kernel width=0.95}
左：核$\min(x, y)$作为$x \in [0, 1]$的函数，取$y = 0.25, 0.5, 0.75, 1$。右：特征函数$\sqrt2 \sin((n - \frac12) \pi x)$，取$n = 1, 2, 3$。
:::

::: proposition prop:cst-min-kernel (核 $\min(x, y)$) {lean="none: Mathlib does not have the complete system of sines with half-integer frequencies on an interval"}
在$L^2[0, 1]$上的积分算子，其核为$\min(x, y)$，是$V V^*$。它的特征值为$1/((n - \frac12)^2 \pi^2)$、$n \ge 1$，对应的特征函数为$\sqrt2 \sin((n - \frac12) \pi x)$，和
$$ \min(x, y) = \sum_{n=1}^{\infty} \frac{2 \sin((n - \frac12) \pi x) \sin((n - \frac12) \pi y)}{(n - \frac12)^2 \pi^2} $$
在$[0, 1]^2$上一致成立。其迹为$\frac12$。
:::

::: proof
由菲比尼定理，$V V^* f(x) = \int_0^x \int_t^1 f(y) \, dy \, dt = \int_0^1 \min(x, y) f(y) \, dy$，因为对固定的$y$，变量$t$在$[0, \min(x, y)]$上取值。对$V$应用@thm:cst-schmidt，其中用到$V^* V$的特征函数$e_n = \sqrt2 \cos((n - \frac12) \pi x)$以及@prop:cst-volterra-norm中的$s_n = 1/((n - \frac12) \pi)$。于是$\tilde e_n = V e_n / s_n = \sqrt2 \sin((n - \frac12) \pi x)$。对@eq:cst-schmidt取伴随得$V^* y = \sum_n s_n \langle \tilde e_n, y \rangle e_n$，所以
$$ V V^* y = \sum_n s_n^2 \, \langle \tilde e_n, y \rangle \, \tilde e_n . $$
这就是$V V^*$的展开式@eq:cst-expansion，$\tilde e_n$是其特征函数，对应的特征值为$s_n^2$。由@eq:cst-gram-kernels知核$\min(x, y)$是梅尔克核，因此@thm:cst-mercer给出这个展开式的一致收敛性，而@eq:cst-trace给出迹$\int_0^1 x \, dx = \frac12$。
:::

$V^* V$与$V V^*$的特征值相同，但特征函数不同：$V^* V$对应余弦函数，$V V^*$对应正弦函数。

## 迹类算子

::: definition def:cst-trace-class (迹类算子)
希尔伯特空间之间的紧算子$T \colon H_1 \to H_2$如果满足$\sum_n s_n(T) < \infty$，就称为**迹类算子**。若$T \in B(H)$为正且是迹类的，则其迹为$\operatorname{tr} T = \sum_n \mu_n$。
:::

::: lean def:cst-trace-class
:::

在可分空间之间，迹类算子是希尔伯特-施密特算子，因为$\sum_n s_n^2 \le s_1 \sum_n s_n$。由@thm:cst-mercer，每个 Mercer 核都是迹类算子，其迹等于对角线元素的积分，例如$\operatorname{tr} K = \frac16$。

::: check chk:cst-mercer
1. 核$k(x, y) = x - y$是$[0, 1]^2$上的 Mercer 核吗？$k(x, y) = x y$呢？
2. 用@eq:cst-trace求以$e^{x + y}$为核、定义在$[0, 1]^2$上的积分算子的迹，并求它唯一的非零特征值。
3. $V$是迹类算子吗？
:::
