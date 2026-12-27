---
title: 图像测度
---

一个可测映射将一个空间上的测度传递到另一个空间。我们在新空间中测量一个集合，方法是取其原像的测度。本节从对$[0, 1]$上的平方映射开始，然后给出定义，最后介绍可测函数的分布函数。

## 平方映射

设 $T(x) = x^2$ 在 $[0, 1]$ 上，$[0, 1]$ 上取勒贝格测度 $m$。随机均匀地取一点 $x$，观察 $y = x^2$。$y$ 落在哪里？对 $0 \le t \le 1$ 有：
$$ \{ x \in [0, 1] : x^2 \le t \} = [0, \sqrt{t}] , $$
所以$y \le t$在一个测度为$\sqrt{t}$的集合上成立。对 Borel 集$B \subseteq [0, 1]$定义$\nu(B) = m(T^{-1}(B))$。那么对$0 < a < b \le 1$，
$$ \nu([a, b]) = \sqrt{b} - \sqrt{a} = \int_a^b \frac{dy}{2 \sqrt{y}} . $$
所以$\nu$的密度为$\frac{1}{2 \sqrt{y}}$，在$0$附近较大。$[0, 1]$的四个象限分别趋于区间$[0, \frac{1}{16}]$、$[\frac{1}{16}, \frac14]$、$[\frac14, \frac{9}{16}]$和$[\frac{9}{16}, 1]$。每个区间都有$\nu$-测度$\frac14$，其中第一个区间最短。@fig:mfn-image展示了这一点。

::: figure fig:mfn-image {fig=n6-mfn-image width=0.95}
左：$y = x^2$ 在 $[0, 1]$ 上的图像。$x$ 轴的四个象限对应 $y$ 轴上的四个区间，每个区间的 $\nu$ 测度为 $\frac14$。右：$\nu$ 的密度 $\frac{1}{2\sqrt{y}}$，具有相同的四个区间。曲线下的每个条带的面积为 $\frac14$。
:::

## 定义

::: definition def:mfn-image (像测度)
设$(X, \mathcal{A}, \mu)$为一个测度空间，$(Y, \mathcal{B})$为一个可测空间，$T : X \to Y$为一个可测映射。$\mu$在$T$下的**像测度**是
$$ T_*\mu(B) = \mu(T^{-1}(B)), \qquad B \in \mathcal{B} . $$
其他名称是$\mu$的正向传递和$T$的分布。
:::

集合$T^{-1}(B)$属于$\mathcal{A}$，因为$T$是可测的，所以该定义成立。在上面的例子中，$\nu = T_*m$。

::: proposition prop:mfn-image-measure
在@def:mfn-image中，$T_*\mu$是定义在$(Y, \mathcal{B})$上的测度，具有$T_*\mu(Y) = \mu(X)$。若$S : Y \to Z$是另一个可测映射，则$(S \circ T)_*\mu = S_*(T_*\mu)$。
:::

::: proof
首先 $T_*\mu(\varnothing) = \mu(\varnothing) = 0$ 和 $T_*\mu(Y) = \mu(X)$。如果 $B_1, B_2, \dots$ 是 $\mathcal{B}$ 中的不相交集合，则它们的原像也是不相交的，且并集的原像是原像的并集。所以
$$ T_*\mu\Big(\bigcup_n B_n\Big) = \mu\Big(\bigcup_n T^{-1}(B_n)\Big) = \sum_n \mu(T^{-1}(B_n)) = \sum_n T_*\mu(B_n) . $$
对于最后一个结论，$(S \circ T)^{-1}(C) = T^{-1}(S^{-1}(C))$对每个$C$成立。
:::

这里有四个关于$\mathbb{R}$的例子，使用勒贝格测度$m$。

1. 平移。设$T(x) = x + c$。则$T^{-1}(B) = B - c$，且由@prop:omeas-translate-line得$m(B - c) = m(B)$。因此$T_*m = m$：平移不改变勒贝格测度。
2. 伸缩。设$T(x) = r x$，其中$r \ne 0$。则$T^{-1}(B) = r^{-1} B$，因此$T_*m = |r|^{-1} m$。映射$x \mapsto 2x$把质量分散到两倍长的区间上，所以每个集合的测度减半。
3. 常值映射。若对所有的$x$都有$T(x) = c$，且$\mu$是任意测度，则当$c \in B$时$T^{-1}(B)$为$X$，否则为$\varnothing$。因此$T_*\mu = \mu(X) \, \delta_c$，即在$c$处的狄拉克测度的倍数。
4. 分位数映射。设$F$是分布函数，$G$是它在$(0, 1)$上的分位数函数。由@prop:omeas-quantile知，$G^{-1}(B)$是博雷尔集，且$m(G^{-1}(B)) = \mu_F(B)$。用本章的话说，$G$是可测映射，且$G_*m = \mu_F$。因此，$\mathbb{R}$上的每个博雷尔概率测度都是$(0, 1)$上勒贝格测度的像。

## 函数的分布函数

设$f$是定义在$(X, \mathcal{A}, \mu)$上的可测函数。函数$f$的分布函数是
$$ \lambda_f(t) = \mu\{ x : |f(x)| > t \}, \qquad t \ge 0 . $$
它是在半直线$\lambda_f(t) = |f|_*\mu((t, \infty])$上取值的$\mu$在$|f|$下的像测度。函数$\lambda_f$忽略了$f$在哪些地方较大，只保留空间中使$|f|$超过每一水平值的部分的测度。第7章证明了逐层分解公式，它只用$\lambda_f$就能计算$|f|$的积分。

举例：设$\mu = m$在$[0, 1]$上，且$f(x) = 2x$在$[0, \frac12]$上，$f(x) = 1$在$[\frac12, \frac34]$上，$f(x) = 4x - 2$在$[\frac34, 1]$上。对于$0 \le t < 1$，$f(x) > t$当且仅当$x > \frac{t}{2}$，因此$\lambda_f(t) = 1 - \frac{t}{2}$。对于$1 \le t < 2$，$f(x) > t$当且仅当$x > \frac{t + 2}{4}$，因此$\lambda_f(t) = \frac{2 - t}{4}$。并且当$t \ge 2$时，$\lambda_f(t) = 0$。在$t = 1$处，值从$\frac12$降到$\frac14$。跳跃的大小为$\frac14 = m\{f = 1\}$，它等于$f$的水平线段的长度。@fig:mfn-distribution画出了$f$和$\lambda_f$。

::: figure fig:mfn-distribution {fig=n6-mfn-distribution width=0.95}
左：函数$f$在$[0, 1]$上的图像，在$[\frac12, \frac34]$处有一段高度为$1$的水平线段。右：它的分布函数$\lambda_f(t) = m\{f > t\}$。它递减，右连续，并在$t = 1$处向下跳跃$\frac14$，即水平线段的高度。
:::

::: proposition prop:mfn-distribution-function
函数$\lambda_f$在$[0, \infty)$上递减且右连续。若对某个$t_0$有$\lambda_f(t_0) < \infty$，则当$t \to \infty$时$\lambda_f(t) \to \mu\{|f| = \infty\}$。
:::

::: proof
若$s < t$，则$\{|f| > t\} \subseteq \{|f| > s\}$，故$\lambda_f(t) \le \lambda_f(s)$。固定$t$。当$n$增大时，集合$\{|f| > t + \frac1n\}$增大，其并集为$\{|f| > t\}$。由@thm:salg-continuity中的下连续性，得$\lambda_f(t + \frac1n) \to \lambda_f(t)$。由于$\lambda_f$递减，这就给出了右连续性。对于最后一个结论，集合$\{|f| > n\}$（$n \ge t_0$）递减，第一个集合测度有限，其交集为$\{|f| = \infty\}$。由上连续性完成证明。
:::

$\lambda_f$的跳跃来自$|f|$的平直部分：当$\mu\{|f| = t\} > 0$成立时，$\lambda_f$在$t$处发生跳跃，且该跳跃为$\mu\{|f| = t\}$（@exr:mfn-distribution-jumps）。

::: check chk:mfn-image
1. 设$T(x) = 2x$在$[0, 1]$上，测度取勒贝格测度。求$T_*m([0, 1])$和$T_*m([1, 2])$。
2. 设$\mu = \delta_0 + \delta_1$在$\mathbb{R}$上，并设$T(x) = x^2 - x$。求$T_*\mu$。
3. 求$\lambda_f$，其中$f = \mathbf{1}_{[0, 1]} + 2 \cdot \mathbf{1}_{[1, 4]}$定义在$\mathbb{R}$上，测度取勒贝格测度。
:::
