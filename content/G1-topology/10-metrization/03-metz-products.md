---
title: 可度量化空间的积
---

两个度量空间的积有度量$d_1(x_1, y_1) + d_2(x_2, y_2)$，有限多个因子也一样。对有可数多个因子，和可能发散。我们先把每个度量限制在$1$以内，再给各因子加权，使权重之和为有限数。

::: theorem thm:metz-countable-product (可数积)
设$(X_n, d_n)$为度量空间，其中$n \ge 0$。在$X = \prod_n X_n$上定义
$$ D(x, y) = \sum_{n \ge 0} 2^{-n} \min(d_n(x_n, y_n), 1). $$
则$D$是$X$上的度量，且与积拓扑相容。所以可数多个可度量化空间的积可度量化。
:::

::: proof
该级数收敛，因为各项至多为$2^{-n}$，且$D(x, y) \le 2$。函数$\min(d_n, 1)$是$X_n$上的度量：三角不等式成立，因为对$a, b \ge 0$有$\min(a + b, 1) \le \min(a, 1) + \min(b, 1)$。这些项带正权重求和，是对称的且满足三角不等式；而$D(x, y) = 0$迫使对一切$n$都有$x_n = y_n$。所以$D$是度量。

$D$的每个球都包含一个以球心为中心的基本开集。设$r > 0$，选取$N$使$2^{1 - N} < r/2$。设$y$对每个$n < N$满足$d_n(x_n, y_n) < r/4$。满足$n < N$的项之和小于$(r/4) \sum_n 2^{-n} = r/2$，满足$n \ge N$的项之和至多为$\sum_{n \ge N} 2^{-n} = 2^{1 - N} < r/2$。所以$D(x, y) < r$。这些$y$的集合是包含$x$的基本开集。$D$的每个开球都是以其各点为中心的球的并，所以$D$的每个开集在积拓扑中都开。

每个基本开集都包含以它的每个点为中心的$D$的球。设$x \in \prod_n U_n$，其中$U_n$是开集，且对$F$之外的$n$有$U_n = X_n$。对$n \in F$选取$0 < \varepsilon_n < 1$使$B_{d_n}(x_n, \varepsilon_n) \subseteq U_n$，令$r$为满足$n \in F$的$2^{-n} \varepsilon_n$中最小的一个。若$D(x, y) < r$，则对$n \in F$有$2^{-n} \min(d_n(x_n, y_n), 1) < 2^{-n} \varepsilon_n$。由于$\varepsilon_n < 1$，得到$d_n(x_n, y_n) < \varepsilon_n$，所以$y_n \in U_n$。因此$B_D(x, r) \subseteq \prod_n U_n$。
:::

::: lean thm:metz-countable-product
:::

@fig:metz-weights展示了权重。前许多坐标都相同的两点，在$D$下很接近，不论后面的坐标如何。这是用度量来看积拓扑：基本开集只限制有限多个坐标。

::: figure fig:metz-weights {fig=g1-metz-weights width=0.85}
$D(x, y)$的项，对应积中两个点。坐标$n$的条形高度为$2^{-n} \min(d_n(x_n, y_n), 1)$，在虚线界$2^{-n}$之下。过了$N$的坐标对和最多增加$2^{1 - N}$。
:::

::: example ex:metz-products (可度量化的积空间)
空间$\mathbb{R}^{\mathbb{N}}$、$[0, 1]^{\mathbb{N}}$、$\{ 0, 1 \}^{\mathbb{N}}$和$\mathbb{N}^{\mathbb{N}}$都可度量化。在$\{ 0, 1 \}^{\mathbb{N}}$上，度量为$D(x, y) = \sum_n 2^{-n} |x_n - y_n|$。在坐标$k$首次不同的两点满足$2^{-k} \le D(x, y) \le 2^{1-k}$。
:::

## 不可数积

@prop:metz-necessary中的每个性质都是一个检验，不可数积空间通不过第一可数性检验。

::: proposition prop:metz-uncountable-product (不可数积)
设$X = \prod_{i \in I} X_i$，其中$I$不可数，且每个$X_i$都是至少有两个点的Hausdorff空间。那么$X$在任一点都不是第一可数的，因此$X$不可度量化。
:::

::: proof
固定$x \in X$。对每个$i$选取$y_i \in X_i$，使$y_i \ne x_i$，并取开集$U_i \ni x_i$，使$y_i \notin U_i$；豪斯多夫性质给出该开集。设$W_1, W_2, \dots$是$x$的邻域。每个$W_k$都含有一个关于$x$的基本开集，它只限制有限集$F_k$中的坐标。集合$F_k$的并是可数的，因此存在一个不在其中任何一个里的$j \in I$。集合$V = \{ z : z_j \in U_j \}$是$x$的一个邻域。令$z$在每个坐标上与$x$相同，除了$j$之外，其中$z_j = y_j$。则$z$位于每个$W_k$内的基本开集中，且$z \notin V$。因此没有$W_k$位于$V$中，所以集合$W_k$不是$x$处的邻域基。
:::

所以$\{ 0, 1 \}^{\mathbb{R}}$和$[0, 1]^{\mathbb{R}}$是紧致豪斯多夫空间，但不可度量化。连同@thm:metz-countable-product，该命题回答了积空间的问题：非空可度量化空间的积可度量化，当且仅当除可数多个因子外，其余因子都只有一个点。

::: check chk:metz-products
1. 在$\{ 0, 1 \}^{\mathbb{N}}$中，令$x = (0, 0, 0, \dots)$和$y = (0, 1, 0, 0, \dots)$。求$D(x, y)$。
2. 为什么@thm:metz-countable-product的证明要把$d_n$替换为$\min(d_n, 1)$？
3. $\aleph_1$个一点空间的乘积可度量化吗？
:::
