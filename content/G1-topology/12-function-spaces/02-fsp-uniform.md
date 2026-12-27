---
title: 一致收敛与在紧集上收敛
---

设$(Y, d)$是度量空间。N3 用两个映射的函数值之间的最大距离来度量它们的距离（@def:nsp-uniform-convergence）。这个最大距离可能是无穷大，所以把$d$在$1$处截断。在$Y^X$上定义
$$ \rho(f, g) = \sup_{x \in X} \min \bigl( d(f(x), g(x)), 1 \bigr) . $$
这是一个度量，称为*一致度量*；序列在其中收敛当且仅当它一致收敛。它的拓扑称为*一致收敛拓扑*。以$f$为中心的球是$f$的图像周围的一条带（@fig:fsp-uniform）。若$X$是空间，则连续映射的一致极限仍连续（@thm:nsp-uniform-limit），所以在此度量下$C(X, Y)$在$Y^X$中是闭集。

::: figure fig:fsp-uniform {fig=g1-fsp-uniform width=0.7}
一致度量下以$f$为中心、半径为$\varepsilon$的球：即图像在整个直线上都保持在$f$的图像周围高度为$2 \varepsilon$的带内的映射。映射$g$在$[-3, 3]$上留在带内，在远处离开该带，所以它不在球内。
:::

对于定义在$\mathbb{R}$上的映射，一致度量要求过高。映射$f_n(x) = x/n$逐点收敛于$0$，在每个有界区间上也一致收敛，但$\rho(f_n, 0) = 1$对每个$n$成立。还有一种拓扑介于两者之间。

::: definition def:fsp-compact-convergence (紧收敛的拓扑)
设$X$是拓扑空间，$(Y, d)$是度量空间。对$f \in Y^X$、紧集$K \subseteq X$和$\varepsilon > 0$，令
$$ B_K(f, \varepsilon) = \Bigl\{ g \in Y^X : \sup_{x \in K} d(f(x), g(x)) < \varepsilon \Bigr\} . $$
**紧收敛的拓扑**在$Y^X$上以$B_K(f, \varepsilon)$为基。
:::

::: lean def:fsp-compact-convergence
:::

这些集合构成一个基。若$g \in B_K(f, \varepsilon)$，令$\delta = \varepsilon - \sup_K d(f, g) > 0$。则由三角不等式得$B_K(g, \delta) \subseteq B_K(f, \varepsilon)$。于是对$B_{K_1}(f_1, \varepsilon_1) \cap B_{K_2}(f_2, \varepsilon_2)$中的$g$，取这样得到的数$\delta_1$和$\delta_2$，集合$B_{K_1 \cup K_2}(g, \min(\delta_1, \delta_2))$包含在交集中。网$f_i$在此拓扑中收敛于$f$，当且仅当它在每个紧集上一致收敛。因此$f_n(x) = x/n$收敛于$0$（@fig:fsp-compact）。

::: figure fig:fsp-compact {fig=g1-fsp-compact width=0.7}
紧收敛拓扑的一个基本邻域$B_K(f, \varepsilon)$，其中$K = [-2, 2]$。只有$K$上方的那部分带子有效。映射$g$在$K$之外保持带子不变，且仍属于该邻域。
:::

::: proposition prop:fsp-comparison (拓扑的比较)
设$X$是拓扑空间，$(Y, d)$是度量空间。在$Y^X$上，
$$ \text{pointwise} \subseteq \text{compact convergence} \subseteq \text{uniform} . $$
若$X$是紧的，则后两种拓扑相同。若$X$的每个紧集都是有限的，离散的$X$即是这种情况，则前两种拓扑相同。
:::

::: proof
设$f \in \{ g : g(x) \in U \}$，取$\varepsilon$使$B(f(x), \varepsilon) \subseteq U$。则$B_{\{ x \}}(f, \varepsilon)$属于这个子基本集，所以点态拓扑更粗。设$g \in B_K(f, \varepsilon)$及$\delta$如上。若$\rho(g, h) < \min(\delta, 1)$，则对所有$x$都有$d(g(x), h(x)) < \delta$，所以$h \in B_K(g, \delta) \subseteq B_K(f, \varepsilon)$。因此紧收敛拓扑比一致拓扑更粗。若$X$是紧的且$\varepsilon \le 1$，则$f$的半径为$\varepsilon$的一致球是$B_X(f, \varepsilon)$。若$K = \{ x_1, \dots, x_k \}$是有限的，则$B_K(f, \varepsilon)$是点态拓扑的基本集，由球$B(f(x_i), \varepsilon)$给出。
:::

每个连续映射在每个紧集上连续，且在$K$上连续映射的一致极限在$K$上连续。因此，在紧收敛拓扑下，连续映射网的极限在每个紧集上连续。若$X$是局部紧的，则每个点都有一个紧邻域，这样的极限在$X$上连续。所以对局部紧的$X$，集合$C(X, Y)$在此拓扑下是$Y^X$中的闭集。

::: check chk:fsp-uniform
1. 在$C(\mathbb{R}, \mathbb{R})$上，$f_n(x) = \sin(x/n)$是否一致收敛于$0$？在紧收敛拓扑下呢？
2. 在$C([0, 1], \mathbb{R})$上，映射$x^n$在紧收敛拓扑下收敛吗？
3. 给出一个紧集$K$和一个$\varepsilon$，使得$B_K(0, \varepsilon)$位于$\mathbb{R}^{\mathbb{R}}$中$0$的点态邻域$\{ g : |g(1)| < 1, |g(2)| < 3 \}$内。
:::
