---
title: 苏达科夫下界
---

如果一个集合中的许多点彼此相距较远，那么上确界会很大。与独立变量的比较使这一点变得精确。设$N(T, d, \varepsilon)$为集合@def:rmn-covering在过程的典范度量$d$下的覆盖数。

::: theorem thm:gcp-sudakov (苏达科夫下界) {lean="none: not in Mathlib"}
存在一个绝对常数$c > 0$，使得对非空集合$T$上的每个中心化高斯过程$(X_t)_{t \in T}$以及每个$\varepsilon > 0$，
$$ \mathbb{E} \sup_{t \in T} X_t \ge c \, \varepsilon \sqrt{\log N(T, d, \varepsilon)} . $$ {#eq:gcp-sudakov}
若$N(T, d, \varepsilon) = \infty$对某些$\varepsilon > 0$成立，则左边为$\infty$。
:::

这个下界称为**苏达科夫下界**。

::: proof
设$t_1, \ldots, t_N \in T$满足$d(t_i, t_j) \ge \varepsilon$对$i \ne j$成立。对于独立的标准高斯变量$g_i$，变量$Y_i = \frac{\varepsilon}{\sqrt2} \, g_i$具有距离$\varepsilon \le d(t_i, t_j)$。由@thm:gcp-sudakov-fernique
$$ \mathbb{E} \sup_{t \in T} X_t \ge \mathbb{E} \max_{i \le N} X_{t_i} \ge \frac{\varepsilon}{\sqrt2} \, \mathbb{E} \max_{i \le N} g_i . $$ {#eq:gcp-separated}
对$N \ge 2$，比值$\mathbb{E} \max_{i \le N} g_i / \sqrt{\log N}$为正，且当$N \to \infty$（@prop:sgv-gaussian-maximum）时趋于$\sqrt2$。所以它至少等于某个绝对常数$c_1 > 0$。对$N = 1$，$\mathbb{E} g_1$和$\log N$都是$0$。因此@eq:gcp-separated的右边至少为$c \, \varepsilon \sqrt{\log N}$，其中$c = c_1/\sqrt2$。

若$N(T, d, \varepsilon)$为有限值，则至少有$N(T, d, \varepsilon)$个点，其距离不小于$\varepsilon$（@prop:rmn-packing），且@eq:gcp-sudakov成立。若为无穷，则对每个$N$，均有$N$个这样的点，且左边对所有$N$至少为$c \, \varepsilon \sqrt{\log N}$。
:::

数值积分给出$N = 2$时的比值$0.678$，以及对$3 \le N \le 1{,}000$更大的比值。@fig:gcp-sudakov将界@eq:gcp-separated与上确界进行比较。

::: figure fig:gcp-sudakov {fig=p8-gcp-sudakov width=0.95 panels=2}
(a) 一个半轴为$1$和$\frac12$的椭圆，它包含$13$个点，任意两点距离至少为$\varepsilon = 0.4$。圆的半径为$0.2$。(b) 随机搜索找到的分离点集所对应的界@eq:gcp-separated，以$\varepsilon$为横轴。虚线是椭圆上上确界的均值$0.966$。
:::

::: example ex:gcp-ball-covering (球)
对$\mathbb{R}^n$的单位球$B$，上确界为$\lvert g \rvert$，其均值至多为$\sqrt n$。因此@thm:gcp-sudakov给出$\log N(B, \varepsilon) \le n/(c\varepsilon)^2$。体积给出$n \log(1/\varepsilon) \le \log N(B, \varepsilon) \le n \log(1 + 2/\varepsilon)$（@prop:rmn-volume）。对常数$\varepsilon < 1$，三个界都是$n$量级。对$\varepsilon \to 0$，第一个界太大了。
:::

用覆盖数对上确界进行上界估计需要同时考虑所有尺度 $\varepsilon$。这是第十章的内容。

## 顶点较少的多胞形 {#sec:gcp-maurey}

在高维情况下，也有直接构造小覆盖的方法。

::: lemma lem:gcp-maurey (莫雷引理) {lean="none: not in Mathlib"}
设$K \subseteq \mathbb{R}^n$为$V$个点的凸包，且$K$的直径至多为$1$。则对每个$\varepsilon > 0$
$$ N(K, \varepsilon) \le V^{\lceil 1/\varepsilon^2 \rceil} . $$ {#eq:gcp-maurey}
:::

点$x \in K$可写成$x = \sum_i \lambda_i v_i$，其中顶点为$v_i$，数$\lambda_i \ge 0$之和为$1$。所以$x = \mathbb{E} Z$，这里随机顶点$Z$以概率$\lambda_i$取$v_i$。$Z$的$k = \lceil 1/\varepsilon^2 \rceil$个独立副本的均值以正概率接近$x$，且至多取$V^k$个值。证明见@exr:gcp-maurey。该界与维数$n$无关。@fig:gcp-maurey给出了三角形情形的值。

::: figure fig:gcp-maurey {fig=p8-gcp-maurey width=0.95 panels=2}
(a) 一个三角形三个顶点的均值，允许重复取顶点。大圆点是$v_1$、$v_1$和$v_2$的均值。(b) 八个顶点的均值的情况相同。当边长为$1$时，各圆的圆心都是三角形的一个点$x$，半径为$1/\sqrt{2k}$，分别对应$k = 3$和$k = 8$。
:::

单位球内顶点较少的多面体体积较小。若它有$V$个顶点且$4 \log V \le n$，则@exr:gcp-polytope-volume表明
$$ \frac{\operatorname{vol}(K)}{\operatorname{vol}(B)} \le \Big( 4 \sqrt{e} \, \sqrt{\frac{\log V}{n}} \Big)^n . $$ {#eq:gcp-polytope-volume}
对$1{,}000$维空间中一百万个顶点，括号中的值为$0.775$，其幂小于$10^{-110}$。

::: check chk:gcp-sudakov
1. 设$e_1, e_2, \ldots$是希尔伯特空间的一个标准正交基，且$X_i = g_i$。为何@eq:gcp-sudakov说$\mathbb{E} \sup_i g_i = \infty$？
2. 对任意维度中的有限集合，其凸包在@lem:gcp-maurey中的中心个数是有限的。对无限维希尔伯特空间的单位球，这是否也成立？
:::
