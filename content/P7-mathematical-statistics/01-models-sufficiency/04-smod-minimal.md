---
title: 最小充分统计量
---

在泊松模型中，和$S$以及配对$(S, X_1)$都是充分的，而配对中有一部分是多余的。我们寻找一个充分统计量，它是其他每个充分统计量的函数。

::: definition def:smod-minimal (最小充分统计量)
设 $S$ 是取值于 $\mathbb{R}^k$ 或取值于序列空间 $\mathbb{R}^\mathbb{N}$（其 σ-代数由坐标生成）的充分统计量。若对于每一个充分统计量 $T$，都存在一个可测映射 $H$，使得 $S = H(T)$ 在模型的零测集外成立，则称其为**最小充分统计量**。
:::

两个最小充分统计量彼此是函数关系，除了一个零测集。

## 密度之比

::: theorem thm:smod-minimal-ratio (密度之比是最小的) {lean="none: Mathlib has no sufficient statistics"}
设$\mathcal{X}$是$\mathbb{R}^m$的一个博雷尔子集。

1. 设$P_1, P_2, \ldots$为定义在$\mathcal{X}$上的概率测度，且设$P^* = \sum_j 2^{-j} P_j$。序列$S = \big( \frac{dP_1}{dP^*}, \frac{dP_2}{dP^*}, \ldots \big)$是模型$\{P_1, P_2, \ldots\}$的最小充分统计量。
2. 设$\{P_\theta : \theta \in \Theta\}$是定义在$\mathcal{X}$上的一个有支配的模型，且设$\Theta_0 \subseteq \Theta$满足$\{P_\theta : \theta \in \Theta_0\}$与整个模型具有相同的零测集。若$T$对整个模型是充分的，并且对$\Theta_0$的子族是最小充分的，则$T$对整个模型是最小充分的。
:::

::: proof
1. 统计量$S$是一个映射到$\mathbb{R}^\mathbb{N}$的映射，其各坐标可测，因此它是可测的。每个$\frac{dP_j}{dP^*}$是$S$的一个坐标，因而是关于$S$的可测函数；由@lem:smod-star可知，$S$是充分的。设$T$是充分的。由同一引理，存在可测函数$g_j$，使得$\frac{dP_j}{dP^*} = g_j(T)$在某个$P^*$-零测集$N_j$之外成立。令$H = (g_1, g_2, \ldots)$。则$S = H(T)$在$\bigcup_j N_j$之外成立，而该集合对$P^*$是零测的，因而对每个$P_j$也是零测的。

2. 设$T'$对整个模型是充分的。其核也服务于子族，因此$T'$在子族中是充分的。故$T = H(T')$在除一个对子族为零测集$N$之外的地方成立。由假设可知$N$在整个模型中为零测集。
:::

有限家族是指序列中的成员重复出现的情况。

::: corollary cor:smod-ratio-test (最小性的检验方法) {lean="none: Mathlib has no sufficient statistics"}
设$T$是取值于$\mathbb{R}^k$的充分统计量，用于$\mathbb{R}^m$的博雷尔子集上的有支配模型；并设$\theta_1, \theta_2, \ldots$为一组参数，其相应的分布合起来具有该模型的零测集。记$P^* = \sum_j 2^{-j} P_{\theta_j}$。若在几乎处处意义下，$T$是序列$\big( \frac{dP_{\theta_j}}{dP^*} \big)_j$的可测函数，则$T$是最小充分统计量。若该模型的所有分布具有相同的零测集，则只需$T$是有限个比值$p_{\theta_1}/p_{\theta_0}, \ldots, p_{\theta_k}/p_{\theta_0}$的可测函数即可。
:::

::: proof
设$S$为该序列。对充分的$T'$，由@thm:smod-minimal-ratio可得$S = H(T')$，因此$T = G(S) = G(H(T'))$在零测集之外成立。第二部分使用族$P_{\theta_0}, \ldots, P_{\theta_k}$。比值$p_{\theta_j}/p_{\theta_0}$是$P_{\theta_j}$与$P_{\theta_0}$关于$P^*$的密度之商，并且第二个密度在一个零测集之外为正。
:::

::: example ex:smod-normal-curve (族$N(\theta, \theta^2)$)
设$X_1, \ldots, X_n$是来自$N(\theta, \theta^2)$的样本，具有$\theta > 0$和$n \ge 2$。则
$$ \ln \frac{p_\theta(x)}{p_1(x)} = \Big( \frac1\theta - 1 \Big) \sum_i x_i - \frac12 \Big( \frac{1}{\theta^2} - 1 \Big) \sum_i x_i^2 - n \ln \theta . $$ {#eq:smod-normal-curve}
所以$T = \big( \sum_i X_i, \sum_i X_i^2 \big)$是充分的。对于$\theta = \frac12$和$\theta = \frac13$，比值给出两个数$\sum_i x_i - \frac32 \sum_i x_i^2$和$2 \sum_i x_i - 4 \sum_i x_i^2$。这些线性方程的行列式为$-4 + 3 = -1$，因此它们确定$T$。由@cor:smod-ratio-test，$T$是最小的：这个单参数族的最小统计量有两个分量。
:::

::: example ex:smod-interval-minimal (最小值与最大值)
在@ex:smod-uniform-interval中，设$\theta_1, \theta_2, \ldots$为有理数的一个列表。对每个满足$p_\theta(x) = 1$的$x$，开区间$(x_{(n)} - \frac12, x_{(1)} + \frac12)$包含$\theta$，因此它包含一个有理数$\theta_j$，并且$p_{\theta_j}(x) = 1$。因此，对所有$P_{\theta_j}$都是零测集的集合，对该模型也是零测集。密度$\frac{dP_{\theta_j}}{dP^*}(x)$为正的数$\theta_j$，在一个零测集之外，正是这个区间的有理点。它们的上确界是$x_{(1)} + \frac12$，下确界是$x_{(n)} - \frac12$。所以$(X_{(1)}, X_{(n)})$是密度序列的可测函数，并且是最小充分统计量。
:::

## 当有序样本无法缩短时

对于某些族，只能去掉顺序。证明需要一个可测的逆映射。

::: lemma lem:smod-inverse (可测逆函数) {lean="none: Mathlib has the stronger MeasurableEmbedding of a continuous injective map on a standard Borel space"}
设$F \subseteq \mathbb{R}^n$为闭集，且$e \colon F \to \mathbb{R}^d$为连续且一一对应的函数。则$e(F)$为Borel集，其反函数$e^{-1} \colon e(F) \to F$为Borel可测的。
:::

::: proof
设$C \subseteq F$为闭集。则$C$是紧集$C_i = \{x \in C : \lVert x \rVert \le i\}$的并，而$e(C) = \bigcup_i e(C_i)$是可数个紧集的并，因此是博雷尔集。对于$C = F$，这是第一个结论。$C$在$e^{-1}$下的原像为$e(C)$，而闭集生成$F$的博雷尔集。
:::

::: example ex:smod-cauchy (柯西分布)
设样本来自$\mathbb{R}$上的密度$\frac{1}{\pi (1 + (x - \theta)^2)}$。由@ex:smod-ordered可知有序样本是充分的。令
$$ q_x(\theta) = \prod_{i=1}^n \big( 1 + (x_i - \theta)^2 \big) , \qquad \frac{p_\theta(x)}{p_0(x)} = \frac{q_x(0)}{q_x(\theta)} . $$ {#eq:smod-cauchy}
取$2n$个不同的值$\theta_1, \ldots, \theta_{2n}$，它们都不等于$0$。函数$r(\theta) = q_x(\theta)/q_x(0)$是关于$\theta$的$2n$次多项式，且$r(0) = 1$。$2n$个比值给出了它在另外$2n$个点上的值，因此它们确定了$r$。多项式$r$的复零点（计重数）为$x_i + \mathrm{i}$和$x_i - \mathrm{i}$，其中$i = 1, \ldots, n$。这些零点的实部给出有序样本。

所以在闭集$\{x_1 \le \cdots \le x_n\}$上，从有序样本到$2n$比值的映射是一一对应的，并且是连续的。由@lem:smod-inverse可知，有序样本是比值的可测函数，由@cor:smod-ratio-test可知，它是最小充分统计量。
:::

::: example ex:smod-logistic (逻辑斯蒂分布)
密度是$e^{-(x - \theta)} / (1 + e^{-(x - \theta)})^2$。利用$y_i = e^{-x_i}$和$s = e^\theta$，比值$p_\theta(x)/p_0(x)$为$s^n \prod_i (1 + y_i)^2 / (1 + s y_i)^2$。因此，对于$n$个不同取值$\theta \ne 0$，可确定次数为$n$的多项式$r(s) = \prod_i \frac{1 + s y_i}{1 + y_i}$及其系数$r(1) = 1$，并得到其零点$-1/y_i$。如前所述，有序样本是最小充分的。
:::

@fig:smod-ratio-shapes把柯西分布与正态分布作了比较。

::: figure fig:smod-ratio-shapes {fig=p7-smod-ratio-shapes width=0.95 panels=2}
四个样本的似然函数，每个样本大小为$3$，并除以其最大值。这些样本分别为$(-2, 1, 4)$、$(4, -2, 1)$、$(0, 1, 2)$和$(-1, 0, 4)$，且均具有均值$1$。（a）对于分布$N(\theta, 1)$，四个曲线完全一致。（b）对于柯西分布，只有前两个样本的曲线一致，且这两个样本在另一顺序下具有相同的数值。粗线属于前两个样本，细实线属于$(0, 1, 2)$，虚线属于$(-1, 0, 4)$。
:::

::: pitfall pit:smod-one-number (分量少并不意味着简短)
由@lem:smod-one-number得到的数$J(X_{(1)}, \ldots, X_{(n)})$是一个实数，且它是柯西族的最小充分统计量。所以“最小”与分量的个数无关。
:::

## 存在一个最小统计量

::: proposition prop:smod-minimal-exists (存在性) {lean="none: Mathlib has no sufficient statistics"}
$\mathbb{R}^m$的博雷尔子集$\mathcal{X}$上的每个有支配模型都有一个最小充分统计量。
:::

::: proof
设$P^*$如@lem:smod-halmos-savage所述，且设$f_\theta = \frac{dP_\theta}{dP^*}$。首先，$L^1(P^*)$有一个可数稠密集。设$\mathcal{C}$为在$\mathcal{X}$中由具有有理坐标的矩形生成的可数代数。能被$C \in \mathcal{C}$近似、且$P^*(A \mathbin{\triangle} C)$可小到任意程度的集合$A$构成一个σ-代数，因此所有博雷尔集都属于此类。由@thm:lsp-dense知，简单函数是稠密的，进而以有理数为系数的指示函数$\mathbf{1}_C$$C \in \mathcal{C}$的组合也是稠密的。

一个度量空间的子集，若包含可数稠密集，则也包含可数稠密集。因此，在$\Theta$中存在一个序列$\theta_1, \theta_2, \ldots$，使得每个$f_\theta$都是$L^1(P^*)$中若干$(f_{\theta_j})$元素的极限。对任意$N$和$j$
$$ P_\theta(N) \le P_{\theta_j}(N) + \int \lvert f_\theta - f_{\theta_j} \rvert \, dP^* . $$ {#eq:smod-l1-null}
若对所有$P_{\theta_j}$，$N$为零，则右边可以任意小，因此$P_\theta(N) = 0$。该子族与模型具有相同的零测集。

设 $Q^* = \sum_j 2^{-j} P_{\theta_j}$，并设 $S$为密度序列 $s_j = \frac{dP_{\theta_j}}{dQ^*}$。由 @thm:smod-minimal-ratio的第一部分可知，它对子族是极小充分的。对于 $\theta \in \Theta$，选取满足 $f_{\theta_{j_i}} \to f_\theta$在 $L^1(P^*)$中的索引。由链式法则可知，$\int \lvert s_{j_i} - \frac{dP_\theta}{dQ^*} \rvert \, dQ^*$的积分与 @eq:smod-l1-null中的积分相同，因此趋于 $0$。由马尔可夫不等式可知这是测度收敛，且由 @prop:lsp-riesz-subsequence可知存在一个子列几乎处处收敛于 $Q^*$。其极限是 $S$坐标的一个可测函数。所以 $\frac{dP_\theta}{dQ^*} = g_\theta(S)$在 $Q^*$几乎处处成立，且由 @lem:smod-star中将 $Q^*$代入 $P^*$可知，$S$对整个模型是充分的。由 @thm:smod-minimal-ratio的第二部分可知，它是极小的。
:::

::: check chk:smod-minimal
1. 对于均值为$\lambda > 0$的十个泊松计数，利用取值$\lambda = 1$和$\lambda = 2$证明其和是极小充分统计量。
2. 和$S$以及配对$(S, X_1)$在泊松模型中是充分的。$S$是配对的函数吗？配对是$S$的函数吗？
3. 证明@prop:smod-minimal-exists的哪一步在@ex:smod-not-dominated的模型中失效了？
:::
