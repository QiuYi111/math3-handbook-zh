---
title: 哈纳克不等式
---

## 一步

取值为$u \ge 0$的调和函数，不可能在一点很大，而在附近的另一点很小。原因是：第二点周围的球包含第一点周围的球。

::: lemma lem:plp-harnack-step (一步) {lean="none: needs the mean value property for harmonic functions on balls of R^n, which Mathlib has only in the plane"}
设$u \ge 0$在$U$上是调和的。设$|x - y| \le r$和$\bar B(x, 2r) \subseteq U$。则$u(y) \le 2^n u(x)$。
:::

::: proof
我们有$B(y, r) \subseteq B(x, 2r)$，并且有$\bar B(y, r) \subseteq \bar B(x, 2r) \subseteq U$。由于$u \ge 0$，
$$ u(y) = \frac{1}{\omega_n r^n} \int_{B(y, r)} u \, d\xi \le \frac{1}{\omega_n r^n} \int_{B(x, 2r)} u \, d\xi = 2^n \, \frac{1}{\omega_n (2r)^n} \int_{B(x, 2r)} u \, d\xi = 2^n u(x) . $$
:::

## 紧集

::: theorem thm:plp-harnack (哈纳克不等式) {lean="none: Mathlib has no Harnack inequality"}
设$U$为开连通集，$K \subset U$为紧的非空集。存在一个常数$C$，它只依赖于$n$、$U$和$K$，使得
$$ \max_K u \le C \min_K u $$ {#eq:plp-harnack}
对每个$U$上的调和函数$u$且$u \ge 0$，
:::

::: proof
这个计划分三步。用一个紧连通集$L \subset U$包含$K$。用半径固定的球组成链，把$L$中的两点连接起来，且链的步数有界。然后在每一步中使用@lem:plp-harnack-step。

*第1步。* 用有限个开球覆盖$K$，这些球的闭包都包含在$U$内。由@thm:mcon-open-path-connected可知，第一个球心可以通过$U$中的折线路径连接到其他每个球心。令$L$为所有这些闭球和这些路径的并集。则$L$是紧的，$K \subseteq L \subset U$，且$L$中任意两点都可用$L$中的一条路径连接。因此$L$是连通的。

*第2步。* 选取一个固定的$r > 0$，使得对所有$x \in L$都有$\bar B(x, 2r) \subseteq U$。这是可行的，因为紧集$L$到$U$的补集的距离为正。（若$U = \mathbb{R}^n$，取$r = 1$。）用有限个球$B_j = B(x_j, \frac{r}{2})$覆盖$L$，其中$x_j \in L$，$1 \le j \le N$。

若$B_j \cap B_k \ne \emptyset$，则称$j$和$k$为相邻的。那么，任意两个指标都可以通过相邻关系互相到达。否则，这些指标会分成两个非空类，两类之间没有相邻关系。这两类球之并将是两个互不相交的开集。它们各自与$L$相交，合起来覆盖$L$。这是不可能的，因为$L$是连通的。

*第3步。* 设$x, y \in L$，其中$x \in B_j$且$y \in B_k$。取一条从$j$到$k$的最短相邻链。链中至多有$N$个指标。点$x$，接着是链中各球的球心，最后是$y$，构成$L$中一条至多有$N + 1$步的点链。每一步的长度都小于$r$：首尾两步小于$\frac{r}{2}$，中间各步小于$\frac{r}{2} + \frac{r}{2}$。@lem:plp-harnack-step适用于每一步，因此
$$ u(x) \le 2^{n(N+1)} u(y) . $$
数$N$通过选取$L$、$r$和覆盖，依赖于$U$和$K$，但不依赖于$u$。取$x$为$u$在$K$上的最大值点，$y$为最小值点。这就用$C = 2^{n(N+1)}$证明了@eq:plp-harnack。
:::

因此，若$u \ge 0$在连通集的一点处等于$0$，则它在整个集合上都等于$0$。这又是强最大值原理，但现在给出了数值。每一个假设都是必要的。在两个不相交的球上，一个取$u = 1$，另一个取$0$。对于变号函数，例如$x_1$，最小值可以是$0$，而最大值则不然。并且当$K$接近边界时，$C$可以无界增长。

## 常数的大小

::: example ex:plp-harnack-ball (球内的界值)
设$u \ge 0$在$B(0, R)$上调和，且设$|x| = \rho < R$。对每个$s < R - \rho$，都有$B(x, s) \subseteq B(0, s + \rho)$。如同在@lem:plp-harnack-step中一样，这给出$u(x) \le \big( \frac{s + \rho}{s} \big)^n u(0)$。令$s \to R - \rho$：
$$ u(x) \le \Big( \frac{R}{R - \rho} \Big)^n u(0) . $$ {#eq:plp-harnack-simple}
对于$n = 3$和$\rho = \frac{R}{2}$，因子是$8$。最佳因子是$6$，最佳下界是$\frac29 u(0)$。

第4章用球的泊松核证明了最佳界。对于$n = 3$，它们是
$$ \frac{R(R - \rho)}{(R + \rho)^2} \, u(0) \le u(x) \le \frac{R(R + \rho)}{(R - \rho)^2} \, u(0) . $$ {#eq:plp-harnack-r3}
我们这里不用它们。它们不能再改进：对于$|e| = 1$，函数$\frac{R(R^2 - |x|^2)}{|x - Re|^3}$在球内为正且调和，并且在$0$处等于$1$。它在$x = -\rho e$和$x = \rho e$处分别达到这两个界。@fig:plp-harnack比较了这些界。
:::

::: figure fig:plp-harnack {fig=n9-plp-harnack width=0.75}
对于在$\mathbb{R}^3$中半径为$R$的球上满足$u(0) = 1$的正调和函数，最佳界@eq:plp-harnack-r3随$\rho/R$变化。在$\rho = \frac{R}{2}$处，这两个界是$\frac29$和$6$。虚线是简单界@eq:plp-harnack-simple。上界在边界处趋于$\infty$，下界趋于$0$。
:::

在平面中，这两个界是$\frac{R - \rho}{R + \rho}$和$\frac{R + \rho}{R - \rho}$（@thm:harm-harnack）。

## 单调数列

::: corollary cor:plp-harnack-principle (哈纳克原理) {lean="none: Mathlib has no Harnack inequality and no Harnack principle"}
设$U$为开连通集，$u_1 \le u_2 \le \dots$是$U$上的调和函数。若某一点$x_0 \in U$处的数值$u_k(x_0)$有界，则$u_k$在$U$的每个紧子集上一致收敛到一个调和函数。否则，$u_k \to \infty$在$U$的每个紧子集上一致成立。
:::

::: proof
设$K \subset U$为紧集。我们可以把$x_0$加到$K$上。设$C$为@thm:plp-harnack对$K$的常数。对于$m > k$，函数$u_m - u_k$是调和的，且至少为$0$，因此
$$ \max_K (u_m - u_k) \le C \big( u_m(x_0) - u_k(x_0) \big) , \qquad \min_K (u_m - u_k) \ge \frac1C \big( u_m(x_0) - u_k(x_0) \big) . $$
若$(u_k(x_0))$有界，则它收敛，因为它是单调的。于是，第一个不等式表明$(u_k)$在$K$上一致柯西。所以它在$K$上一致收敛（@prop:nsp-uniformly-cauchy），而由@prop:plp-limits可知极限是调和的。若$(u_k(x_0))$无界，则它趋于$\infty$。结合$k = 1$使用第二个不等式可得$\min_K u_m \to \infty$，因为$u_1$在$K$上有界。
:::

一个点决定了整个集合。第4章用这个原理把狄利克雷问题的解构造为递增函数的极限。

::: check chk:plp-harnack
1. $B(0, 1) \subset \mathbb{R}^3$上的正调和函数满足$u(0) = 2$。当$|x| = \frac13$时，$u(x)$介于哪两个数之间？
2. 设$u_k = k x_1$在$\mathbb{R}^n$上。数列在$0$处有界，但不收敛。哈纳克原理的哪个假设不成立？
3. 对于区间$U \subset \mathbb{R}$，调和函数就是仿射函数。求满足$U = (-1, 1)$和$K = [-\frac12, \frac12]$时@eq:plp-harnack中的最佳$C$。
:::
