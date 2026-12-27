---
title: 充分统计量
---

本的机器@sec:smod-opening是一个无参数的条件分布。对于有密度的分布，条件概率只在零测集外有确定值，而这个零测集可能依赖于$\theta$。因此，一般定义要求一个对所有$\theta$都适用的概率核（@def:cexp-kernel）。我们用$P_\theta^T$表示$T = T(X)$在$P_\theta$下的分布。

## 向量的条件分布

一个实随机变量有正则条件分布（@thm:cexp-regular-exists）。下一个引理把一个向量压缩成一个数。

::: lemma lem:smod-one-number (一个数表示一个向量) {lean="none: Mathlib has the general statement for standard Borel spaces, MeasurableEquiv"}
对于每一个$k \ge 1$，都存在贝塞尔可测映射$J \colon \mathbb{R}^k \to (0, 1)$和$L \colon (0, 1) \to \mathbb{R}^k$，满足$L(J(x)) = x$对每一个$x \in \mathbb{R}^k$成立。
:::

::: proof
函数$a(x) = 1/(1 + e^{-x})$将$\mathbb{R}$一一映射到$(0, 1)$，且具有连续的反函数$a^{-1}(s) = \ln \frac{s}{1 - s}$。每个$s \in (0, 1)$都有唯一的二进制展开$s = \sum_{i \ge 1} d_i(s) \, 2^{-i}$，其包含无限多个数字$1$。这些数字是$s$的可测函数，因为$\{d_i = 1\}$是若干区间的有限并集。

对$x \in \mathbb{R}^k$，把$k$个数$a(x_1), \ldots, a(x_k)$的各位数字排成一个序列：$a(x_j)$的第$i$位数字放在第$(i - 1)k + j$位。设$J(x)$是以这个数字序列为各位数字的数。该序列中有无穷多个数字$1$，所以它是$J(x)$的展开。它也有一个数字$0$，因为$a(x_1) < 1$，所以$0 < J(x) < 1$。映射$J$是若干可测函数的级数，因此可测。

对$s \in (0, 1)$，令$s_j = \sum_{i \ge 1} d_{(i-1)k + j}(s) \, 2^{-i}$，并令$L(s)$的第$j$个坐标为：若$0 < s_j < 1$，取$a^{-1}(s_j)$，否则取$0$。这个映射可测。对$s = J(x)$，得到$s_j = a(x_j)$，所以$L(J(x)) = x$。
:::

::: lemma lem:smod-regular-vector (向量的条件分布) {lean="none: Mathlib has it as ProbabilityTheory.condDistrib, for standard Borel spaces"}
设$B$是$\mathbb{R}^k$的博雷尔子集，$X$是取值于$B$的随机向量，$Y$是取值于可测空间$(E, \mathcal{E})$的随机元。则$X$在给定$Y$时有正则条件分布$\kappa$，使得对每个$y \in E$，$\kappa(y, \cdot)$是$B$上的概率测度。$X$在给定$Y$时的两个正则条件分布，对$\mathbb{P}_Y$-几乎每个$y$都一致。
:::

::: proof
设$\kappa'$是实随机变量$J(X)$在给定$Y$（@thm:cexp-regular-exists）下的一个正则条件分布。对博雷尔集$C \subseteq \mathbb{R}^k$，令$\kappa''(y, C) = \kappa'(y, L^{-1}(C))$。由于$X = L(J(X))$，事件$X \in C$就是事件$J(X) \in L^{-1}(C)$。所以对每个$D \in \mathcal{E}$
$$ \mathbb{P}(X \in C, Y \in D) = \int_D \kappa''(y, C) \, \mathbb{P}_Y(dy) . $$
对$C = B$和$D = E$，左边是$1$。所以集合$E_0 = \{y : \kappa''(y, B) = 1\}$满足$\mathbb{P}(Y \in E_0) = 1$。对$y \in E_0$，令$\kappa(y, \cdot) = \kappa''(y, \cdot)$。对$y \notin E_0$，令$\kappa(y, \cdot)$为$B$上一个固定点处的单位质量。

设$\kappa_1$和$\kappa_2$是$X$在给定$Y$时的两个正则条件分布。$J$在$\kappa_1(y, \cdot)$和$\kappa_2(y, \cdot)$下的分布都是$J(X)$在给定$Y$时的正则条件分布。由@thm:cexp-regular-exists，它们对几乎每个$y$都一致。对这些$y$，$L \circ J$的分布也一致，而这两个分布是$\kappa_1(y, \cdot)$和$\kappa_2(y, \cdot)$。
:::

## 定义

::: definition def:smod-sufficient (充分统计量)
设$\{P_\theta : \theta \in \Theta\}$是$\mathcal{X}$上的模型，$T$是取值于可测空间$\mathcal{T}$的统计量。如果存在一个从$\mathcal{T}$到$\mathcal{X}$的概率核$\kappa$，在每个$P_\theta$下都是$X$在给定$T$时的正则条件分布，那么称统计量$T$对该模型是充分的：
$$ P_\theta(X \in B, \, T \in C) = \int_C \kappa(t, B) \, P_\theta^T(dt) \qquad (\theta \in \Theta) $$ {#eq:smod-sufficient}
对所有可测集$B \subseteq \mathcal{X}$和$C \subseteq \mathcal{T}$。
:::

P2 的定义（@def:pest-sufficient）要求对每个集合$B$给出一个函数$q_B$。对于$\mathbb{R}^m$的博雷尔子集上的受控模型，两者一致：取$P^*$下的一个正则条件分布$\kappa$。

::: example ex:smod-ordered (有序样本)
设$X_1, \ldots, X_n$为独立的实随机变量，均服从相同的分布$P$，设$P$为定义在$\mathbb{R}$上的任意概率测度。有序样本为$T = (X_{(1)}, \ldots, X_{(n)})$，其中$X_{(1)} \le \cdots \le X_{(n)}$。设$\kappa(t, B)$为向量$t$的所有$n!$种排列中落在$B$内的比例。对每一个排列$\sigma$，向量$X_\sigma = (X_{\sigma(1)}, \ldots, X_{\sigma(n)})$的分布与$X$相同，且具有相同的有序样本。所以
$$ P(X \in B, \, T \in C) = \frac{1}{n!} \sum_\sigma P(X_\sigma \in B, \, T \in C) = \int_C \kappa(t, B) \, P^T(dt) . $$
所以有序样本对这个模型是充分的，而这个模型不受控。
:::

核$\kappa(t, \cdot)$是集合$T = t$上的分布，如@fig:smod-orbits所示。

::: figure fig:smod-orbits {fig=p7-smod-orbits width=0.85 panels=2}
(a) 掷两次硬币的四种结果，其中$1$表示正面。正面朝上的次数把它们分成三组。在中间那组里，每个结果的条件概率是$\frac12$。(b) 从分布$N(0, \sigma^2)$中取出两个值$x_1$和$x_2$。统计量$x_1^2 + x_2^2$在每个圆上是常数。密度在每个圆上也是常数，所以对每个$\sigma$，圆上的条件分布都是均匀分布。
:::

## 由统计量生成新数据

::: proposition prop:smod-simulate (来自$T$的一个新样本) {lean="none: Mathlib has no sufficient statistics"}
设$\mathcal{X}$是$\mathbb{R}^m$的博雷尔子集，统计量$T$是充分的，其核为$\kappa$。则存在一个可测映射$r \colon \mathcal{T} \times (0, 1) \to \mathcal{X}$，具有以下性质。设$U$在$(0, 1)$上服从均匀分布，并与$X$独立，令$X' = r(T(X), U)$。那么在每个$P_\theta$下，随机向量对$(X', T(X))$的分布与$(X, T(X))$相同。特别地，$X'$服从分布$P_\theta$。
:::

::: proof
设$F(t, s) = \kappa(t, \{x : J(x) \le s\})$，其中$J$来自@lem:smod-one-number，$k = m$。对固定的$t$，这是$J$在$\kappa(t, \cdot)$下的分布函数。设$q(t, u) = \inf\{s : F(t, s) \ge u\}$是它的分位函数。$J$的取值在$(0, 1)$中，所以$0 < q(t, u) < 1$。由于$q(t, u) \le s$等价于$F(t, s) \ge u$，映射$q$关于$(t, u)$可测。对固定的$t$，$q(t, U)$的分布函数为$F(t, \cdot)$（@prop:omeas-quantile），所以$L(q(t, U))$服从分布$\kappa(t, \cdot)$。若这个点属于$\mathcal{X}$，令$r(t, u) = L(q(t, u))$；否则令$r(t, u)$为$\mathcal{X}$的一个固定点。对每个$t$，第二种情况的概率为$0$。由于$U$与$T(X)$独立，托内利定理（@thm:fub-tonelli）给出
$$ P_\theta(X' \in B, \, T \in C) = \int_C \mathbb{P}(r(t, U) \in B) \, P_\theta^T(dt) = \int_C \kappa(t, B) \, P_\theta^T(dt) , $$
由@eq:smod-sufficient，它等于$P_\theta(X \in B, T \in C)$。
:::

## 因式分解定理

对于受控模型，密度能说明$T$是否充分。证明借助$P^*$进行。

::: lemma lem:smod-star (关于$P^*$的密度) {lean="none: Mathlib has no sufficient statistics"}
设$\{P_\theta\}$是$\mathbb{R}^m$的博雷尔子集$\mathcal{X}$上的受控模型，$P^* = \sum_j 2^{-j} P_{\theta_j}$如@lem:smod-halmos-savage所述，$T$是统计量。则$T$充分，当且仅当对每个$\theta$，存在可测函数$g_\theta \colon \mathcal{T} \to [0, \infty)$，使得
$$ \frac{dP_\theta}{dP^*} = g_\theta(T) \qquad P^*\text{-almost surely} . $$ {#eq:smod-star}
:::

::: proof
设$T$充分，其核为$\kappa$。对每个$\theta_j$取@eq:smod-sufficient，乘以$2^{-j}$后相加。因此$\kappa$也是$X$在给定$T$时、在$P^*$下的正则条件分布。每个$P^*$-零集都是$P_\theta$-零集，所以$P_\theta^T \ll P^{*T}$。设$g_\theta$是$P_\theta^T$关于$P^{*T}$的密度。对$P^*$及函数$g_\theta(t) \mathbf{1}_B(x)$，由@thm:cexp-disintegration
$$ P_\theta(B) = \int \kappa(t, B) \, g_\theta(t) \, P^{*T}(dt) = \int_B g_\theta(T) \, dP^* $$
对每个可测集$B$成立。这就是@eq:smod-star。

反过来，设@eq:smod-star成立。由@lem:smod-regular-vector，$X$在$P^*$下关于给定$T$有正则条件分布$\kappa$。这是证明中唯一需要$\mathbb{R}^m$是博雷尔子集的地方。对可测集$C \subseteq \mathcal{T}$，@eq:smod-star给出$P_\theta(T \in C) = \int_C g_\theta \, dP^{*T}$，所以$g_\theta$是$P_\theta^T$关于$P^{*T}$的密度。再次由@thm:cexp-disintegration
$$ P_\theta(X \in B, \, T \in C) = \int \mathbf{1}_B(X) \mathbf{1}_C(T) \, g_\theta(T) \, dP^* = \int_C \kappa(t, B) \, g_\theta(t) \, P^{*T}(dt) = \int_C \kappa(t, B) \, P_\theta^T(dt) . $$
核$\kappa$在任何$\theta$之前根据$P^*$选定，因此服务于每一个$\theta$。
:::

::: theorem thm:smod-factorization (因式分解定理，受控模型) {lean="none: Mathlib has no sufficient statistics"}
设$\{P_\theta\}$是$\mathbb{R}^m$的博雷尔子集$\mathcal{X}$上的模型，其关于 σ-有限测度$\mu$的密度为$p_\theta$，$T$是取值于$\mathcal{T}$的统计量。则$T$充分，当且仅当存在可测函数$h \colon \mathcal{X} \to [0, \infty)$和$g_\theta \colon \mathcal{T} \to [0, \infty)$，使得对每个$\theta \in \Theta$
$$ p_\theta(x) = g_\theta(T(x)) \, h(x) \qquad \text{for } \mu\text{-almost all } x . $$ {#eq:smod-factorization}
例外的零测集可能依赖于$\theta$，函数$h$则不依赖。
:::

::: proof
设$P^*$如@lem:smod-halmos-savage所述，设$p^* = \frac{dP^*}{d\mu}$，其取值在$[0, \infty)$中。链式法则（@prop:radn-chain-rule）说明$p_\theta = \frac{dP_\theta}{dP^*} \, p^*$在$\mu$几乎处处成立。若$T$充分，则@eq:smod-star给出@eq:smod-factorization，其中$h = p^*$。这里，一个$P^*$-例外集是一个$\mu$-零集与满足$p^* = 0$的点的并集，在这些点上两边都是$0$。

反过来，设@eq:smod-factorization成立。令$g^*(t) = \sum_j 2^{-j} g_{\theta_j}(t)$，其值在$[0, \infty]$中。加上可数个零测集，得到$p^* = \sum_j 2^{-j} p_{\theta_j} = g^*(T) \, h$在$\mu$几乎处处成立，其中$\infty \cdot 0 = 0$。令当$0 < g^*(t) < \infty$时$g_\theta'(t) = g_\theta(t)/g^*(t)$，其余处为$g_\theta'(t) = 0$。我们断言，对每个$\theta$
$$ p_\theta = g_\theta'(T) \, p^* \qquad \mu\text{-almost everywhere} . $$ {#eq:smod-claim}
在$0 < g^*(T) < \infty$处，右边是$g_\theta(T) \, h = p_\theta$。集合$\{g^*(T) = 0\}$几乎处处具有$p^* = 0$，因此是一个$P^*$-零集。故其为$P_\theta$-零集，且在该集合上几乎处处满足$p_\theta = 0$。在$g^*(T) = \infty$处，$p^*$的有限性迫使$h = 0$几乎处处成立，因此$p_\theta = g_\theta(T) \, h = 0$。这证明了该命题。由@eq:smod-claim可知，对每一个$B$有$P_\theta(B) = \int_B g_\theta'(T) \, dP^*$，且由@lem:smod-star知$T$充分。
:::

P2 对可数空间证明了这一点（@thm:pest-factorization）。

::: example ex:smod-uniform-interval (两个数对应一个参数)
设$X_1, \ldots, X_n$是来自在$(\theta - \frac12, \theta + \frac12)$上均匀分布的样本，且$\theta \in \mathbb{R}$成立。在$\mathbb{R}^n$上的勒贝格测度下，密度为
$$ p_\theta(x) = \mathbf{1}\big\{ x_{(n)} - \tfrac12 < \theta < x_{(1)} + \tfrac12 \big\} . $$ {#eq:smod-interval-density}
所以$T(x) = (x_{(1)}, x_{(n)})$成立，结合$h = 1$。
:::

::: pitfall pit:smod-larger-model (哪个模型是充分的？)
对于来自$N(\theta, 1)$的样本，和$\sum_i X_i$是充分的，因为$\sum_i (x_i - \theta)^2 = \sum_i x_i^2 - 2\theta \sum_i x_i + n\theta^2$且仅当中间项同时满足$x$和$\theta$。现在假设方差也未知。在已知和的情况下，$\sum_i (X_i - \bar X)^2$的规律依赖于$\sigma$，因此在更大的模型中，对于$n \ge 2$而言，和不再充分。
:::

::: check chk:smod-sufficiency
1. 设$X_1, \ldots, X_n$是来自$N(m, \sigma^2)$的样本，其中两个参数均未知。求一个具有两个组成部分的充分统计量，以及函数$g_\theta$和$h$。
2. $T(x) = x$是否充分？它的核是什么？@prop:smod-simulate又给出什么？
3. 设模型仅有一个法则，$N(0, 1)$，且$T$为常数。证明$T$是充分的。哪一个密度是$T$的函数：相对于$P^*$的密度，还是相对于勒贝格测度的密度？
:::
