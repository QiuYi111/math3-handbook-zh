---
title: 点过程
---

点的列表有顺序，而在这里顺序没有意义。集合$A$中的点数$N(A)$保留了真正重要的信息。它们也能处理同一位置上的两个点。

::: definition def:ppp-point-process (点过程)
设$S$为一个非空的波兰空间，其博雷尔集为$\mathcal{B}(S)$。设$\kappa$为取值于$\{0, 1, 2, \ldots\} \cup \{\infty\}$的随机变量，设$X_1, X_2, \ldots$为定义在同一概率空间上的$S$的随机元素。记
$$ N(A) = \sum_{i=1}^{\kappa} \mathbf{1}_A(X_i) , \qquad A \in \mathcal{B}(S) . $$ {#eq:ppp-counts}
假设存在Borel集$S_1 \subseteq S_2 \subseteq \cdots$，满足$\bigcup_n S_n = S$，且对每个$n$几乎必然有$N(S_n) < \infty$。那么族$N = (N(A))_{A \in \mathcal{B}(S)}$是$S$上的**点过程**，$X_1, \ldots, X_\kappa$是它的点。
:::

::: lean def:ppp-point-process
:::

对每个$\omega$，映射$A \mapsto N(A)$是单位点质量之和$\sum_{i \le \kappa} \delta_{X_i}$，因此它是一个测度。点过程是随机计数测度。对可测的$f \colon S \to [0, \infty]$，积分就是各点之和。
$$ \int f \, dN = \sum_{i=1}^{\kappa} f(X_i) , $$ {#eq:ppp-integral}
它是一个取值于$[0, \infty]$的随机变量。集合$S_n$在整个范围内包含无穷多个点，例如在$\mathbb{R}$上，但在每一部分中仅包含有限多个点。

## 计数决定分布

用第一章的语言，$N$是一个随机过程。它的索引集不是时间集合，而是家族$\mathcal{B}(S)$，其状态空间是$E = \{0, 1, 2, \ldots\} \cup \{\infty\}$。因此，它的分布是定义在$E^{\mathcal{B}(S)}$上的概率。$N$的拉普拉斯函数是映射
$$ L_N(f) = \mathbb{E}\Big[\exp\Big(-\int f \, dN\Big)\Big] , \qquad f \colon S \to [0, \infty] \text{ measurable} , $$ {#eq:ppp-laplace-functional}
用$e^{-\infty} = 0$。

::: proposition prop:ppp-law (不相交集合的计数决定分布) {lean="none: the proof that the counts on finitely many sets fix the law needs a pi-system argument on the space of measures, a long argument that is not in Lean yet"}
设$N$和$N'$是$S$上的点过程，它们可以定义在不同的概率空间上。下列条件等价：

1. $N$和$N'$具有相同的分布；
2. 对所有$k$及所有不相交的博雷尔集$A_1, \ldots, A_k$，向量$(N(A_1), \ldots, N(A_k))$与$(N'(A_1), \ldots, N'(A_k))$具有相同的分布；
3. 对每个可测的$f \ge 0$，$L_N(f) = L_{N'}(f)$。

在这种情况下，对每个可测的$f \ge 0$，$\int f \, dN$和$\int f \, dN'$具有相同的分布。
:::

::: proof
*从1到3，以及最后的断言。* 如果$f = \sum_j a_j \mathbf{1}_{A_j}$是简单的，那么$\int f \, dN = \sum_j a_j N(A_j)$是有限个计数的函数，因此它对$N'$有相同的分布。对于一般的$f$，取简单的$f_n \uparrow f$（@thm:mfn-simple-approx）。对每个$\omega$，由单调收敛（@thm:mct-monotone）得$\int f_n \, dN \uparrow \int f \, dN$。因此，对每个实数$t$，事件$\{\int f_n \, dN > t\}$递增到$\{\int f \, dN > t\}$，且$\mathbb{P}(\int f \, dN > t)$对$N'$也相同。积分的分布一致，因此$L_N$和$L_{N'}$的值也相同。

从3到2。设$A_1, \ldots, A_k$互不相交，设$s_1, \ldots, s_k \in (0, 1)$，取$f = \sum_j (-\ln s_j) \mathbf{1}_{A_j}$。则
$$ L_N(f) = \mathbb{E}\big[s_1^{N(A_1)} \cdots s_k^{N(A_k)}\big] = \sum_{n_1, \ldots, n_k} \mathbb{P}(N(A_1) = n_1, \ldots, N(A_k) = n_k) \, s_1^{n_1} \cdots s_k^{n_k} , $$
当$n_j$取遍有限值时求和，因为$s_j^\infty = 0$。一个在$(0, 1)$上恒为零的幂级数，其系数为$0$。逐个变量使用这一性质。因此，$N$和$N'$中有限值的概率一致。对列表$A_1, \ldots, A_k$的每一部分也成立。某些计数取给定有限值、其余为无穷的概率，是这类项的组合。例如，$\mathbb{P}(N(A_1) = n, N(A_2) = \infty) = \mathbb{P}(N(A_1) = n) - \sum_m \mathbb{P}(N(A_1) = n, N(A_2) = m)$。

*从2到1。* 设$B_1, \ldots, B_m$是任意博雷尔集。它们把$S$分成至多$2^m$个互不相交的部分，即集合$B_i$或其补集的非空交集。每个$N(B_i)$是$B_i$中相应部分计数之和。因此$(N(B_1), \ldots, N(B_m))$是不相交集合计数的固定函数，且它对$N'$有相同的分布。有限维分布一致，而@prop:kext-fdd-determine给出$\mu_N = \mu_{N'}$。
:::

## 平均计数

::: definition def:ppp-intensity (强度测度)
点过程$N$在$S$上的**强度测度**是$\Lambda(A) = \mathbb{E}[N(A)] \in [0, \infty]$，其中$A \in \mathcal{B}(S)$。
:::

::: lean def:ppp-intensity
:::

它是一个测度：对不相交的$A_1, A_2, \ldots$，对每个$\omega$有$N(\bigcup_j A_j) = \sum_j N(A_j)$，且非负变量之和的期望等于期望之和。当$S = \mathbb{R}^d$且$\Lambda$有密度$\lambda(x)$时，$\lambda(x) \, dx$是$x$处小单元$dx$中的平均点数。克拉克的方格说明，常数密度$537/144 \approx 3.73$适用于每平方公里。

::: example ex:ppp-binomial-process (一个固定的点数)
设$X_1, \ldots, X_n$相互独立，都服从分布$\mu$，并设$\kappa = n$。则$N(A) \sim \operatorname{Bin}(n, \mu(A))$，因此$\Lambda = n \mu$。对覆盖$S$的互不相交集合$A_1, \ldots, A_k$，计数服从多项分布。
$$ \mathbb{P}(N(A_1) = n_1, \ldots, N(A_k) = n_k) = \frac{n!}{n_1! \cdots n_k!} \, \mu(A_1)^{n_1} \cdots \mu(A_k)^{n_k} , \qquad n_1 + \cdots + n_k = n . $$ {#eq:ppp-multinomial}
:::

强度不决定分布。取$n = 2$和一个不是点质量的分布$\mu$，比较点$X_1, X_2$与点$X_1, X_1$。两个过程都有$\Lambda = 2\mu$。在第一个过程中，当$0 < \mu(A) < 1$时，$N(A) = 1$有正概率。在第二个过程中，$N(A)$总是$0$或$2$。

::: check chk:ppp-point-processes
1. 设$N$为一个点过程。证明$\mathbb{P}(N(A) = 0) = \lim_{t \to \infty} L_N(t \mathbf{1}_A)$对每个博雷尔集$A$成立。
2. 求@ex:ppp-binomial-process中过程的$L_N(f)$。
3. 设$U$在$[0, 1)$上服从均匀分布，且$N$上的点为$U + n$（当$n \in \mathbb{Z}$成立时）。证明其强度为勒贝格测度。$[0, \frac12)$与$[1, \frac32)$中的计数相互独立吗？
:::
