---
title: Ascoli 定理
---

N3 求出了紧度量空间$K$$C(K)$的紧集：它们就是有界且等度连续的闭集（@thm:asc-arzela-ascoli）。这里$X$是一个不带度量的空间，而$C(X, \mathbb{R}^n)$带紧开拓扑。我们使用$\mathbb{R}^n$上的范数$|\cdot|$。在一点处等度连续的定义中，需要用邻域来替代$\delta$。

一族映射$\mathcal{F} \subseteq C(X, \mathbb{R}^n)$在$x \in X$处*等度连续*，是指对每个$\varepsilon > 0$，都存在$x$的一个邻域$N$，使得对所有$f \in \mathcal{F}$和所有$y \in N$都有$|f(y) - f(x)| < \varepsilon$。如果它在每一点处都在该点处等度连续，就称它是等度连续的。如果对每个$x$，集合$\{ f(x) : f \in \mathcal{F} \}$都有界，就称它是逐点有界的。对度量空间$X$，这些就是 N3 中的定义（@def:asc-equicontinuous-at，@def:asc-pointwise-bounded）。证明依赖一个引理。

::: lemma lem:fsp-equicontinuous-topologies (两种拓扑相同)
在等度连续的函数族$\mathcal{G} \subseteq C(X, \mathbb{R}^n)$上，点态拓扑与紧开拓扑相同。
:::

::: proof
紧开拓扑更细。反之，设$f \in \mathcal{G}$，设$K$为紧集且$\varepsilon > 0$。由@thm:fsp-compact-open-metric，只需找到$f$的一个逐点邻域，使得其中的点在$\mathcal{G}$中属于$B_K(f, \varepsilon)$。对每个$x \in K$，存在一个邻域$N_x$，使对所有$g \in \mathcal{G}$和所有$y \in N_x$有$|g(y) - g(x)| < \varepsilon/4$。其中有限多个，即$N_{x_1}, \dots, N_{x_m}$，覆盖了$K$。取$g \in \mathcal{G}$使得对每个$i$有$|g(x_i) - f(x_i)| < \varepsilon/4$。对$y \in K$，取$i$，使$y \in N_{x_i}$。于是
$$ |g(y) - f(y)| \le |g(y) - g(x_i)| + |g(x_i) - f(x_i)| + |f(x_i) - f(y)| < \tfrac34 \varepsilon . $$
所以 $\sup_K |g - f| < \varepsilon$。
:::

::: theorem thm:fsp-ascoli (Ascoli 定理)
设$X$为局部紧豪斯多夫空间，且$\mathcal{F} \subseteq C(X, \mathbb{R}^n)$。在紧开拓扑中，$\mathcal{F}$的闭包是紧致的，当且仅当$\mathcal{F}$是等连续且逐点有界的。
:::

::: proof
设$\mathcal{F}$等度连续且逐点有界。设$\mathcal{H}$是$\mathcal{F}$在$(\mathbb{R}^n)^X$中带逐点拓扑的闭包。设$x \in X$和$\varepsilon > 0$，其中$N$按$\varepsilon/2$的定义中的方式取得。不等式$|h(y) - h(x)| \le \varepsilon/2$是关于$h$在逐点拓扑中的闭条件，因此它对每个$h \in \mathcal{H}$和每个$y \in N$都成立。所以$\mathcal{H}$等度连续，且它的每个成员都连续。对每个$x$，设$C_x$是$\{ f(x) : f \in \mathcal{F} \}$的闭包，这是$\mathbb{R}^n$中的一个紧集。乘积$\prod_x C_x$由@thm:tych-tychonoff可知是紧的，并且它在$(\mathbb{R}^n)^X$中是闭的。它包含$\mathcal{F}$，因此也包含$\mathcal{H}$，于是$\mathcal{H}$在逐点拓扑中是紧的。由@lem:fsp-equicontinuous-topologies，$\mathcal{H}$在$C(X, \mathbb{R}^n)$中是紧的。豪斯多夫空间$C(X, \mathbb{R}^n)$中的紧集是闭集（@prop:fsp-hausdorff，@thm:tcpt-compact-closed）。所以$\mathcal{F}$的闭包包含在$\mathcal{H}$中，而作为紧集的闭子集，它是紧的。

反之，设$\mathcal{K}$是$\mathcal{F}$的闭包，且它是紧的。映射$f \mapsto f(x)$连续，所以$\{ f(x) : f \in \mathcal{K} \}$是紧集，从而$\mathcal{F}$逐点有界。设$x \in X$和$\varepsilon > 0$。取紧集$K$和开集$U$，满足$x \in U \subseteq K$。由@thm:fsp-compact-open-metric，对每个$f \in \mathcal{K}$，集合$B_K(f, \varepsilon/3)$是开集，并且其中有限多个覆盖$\mathcal{K}$，设为$f_1, \dots, f_m$。每个$f_i$在$x$处连续，所以$x$有一个邻域$N \subseteq U$，使对所有$i$和所有$y \in N$有$|f_i(y) - f_i(x)| < \varepsilon/3$。对$f \in \mathcal{F}$，取$i$使$\sup_K |f - f_i| < \varepsilon/3$。对$y \in N$，
$$ |f(y) - f(x)| \le |f(y) - f_i(y)| + |f_i(y) - f_i(x)| + |f_i(x) - f(x)| < \varepsilon . $$
所以$\mathcal{F}$在$x$处等度连续。
:::

证明的前半部分不需要对$X$加任何条件。局部紧性在后半部分出现，通过围绕$x$的紧集$K$。当$X$是紧度量空间时，紧开拓扑就是上确界范数（@prop:fsp-comparison）的拓扑，而逐点有界的等度连续族是有界的（@prop:asc-uniform-bound）。所以@thm:fsp-ascoli给出 N3 中的@thm:asc-arzela-ascoli。没有紧性时，条件会改变。映射$f_n(x) = \sin(n x)$在$\mathbb{R}$上被$1$所界住，并且在$0$处不等度连续，所以它们的闭包不是紧的。每个满足$0 < t \le 1$的映射$x \mapsto t x$在$\mathbb{R}$上都是无界的，然而由这些满足$t \in [0, 1]$的映射组成的族却有紧的闭包。

::: check chk:fsp-ascoli
1. $\{ x \mapsto x + c : c \in [0, 1] \}$中的$C(\mathbb{R}, \mathbb{R})$作为映射族是否等度连续？它的闭包是紧的吗？
2. 常值映射族$x \mapsto c$（$c \in \mathbb{R}$）是否逐点有界？
3. 为什么$C(X, \mathbb{R}^n)$中的收敛序列连同它的极限构成一个紧集？它是等度连续的吗？
:::
