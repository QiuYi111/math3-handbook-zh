---
title: 更多导数与非线性项
---

## 数据光滑，解也光滑

若数据多出$k$阶导数，我们就对方程求导$k$次。解的导数满足同类方程，估计可再次应用。

::: theorem thm:esc-higher (高阶导数)
设$k \ge 0$为整数。设$L$在$U$上一致椭圆，系数属于$C^{k,\gamma}(\bar U)$，并设$f \in C^{k,\gamma}(\bar U)$。

1. 若$u \in C^2(U)$有界且$Lu = f$在$U$中，则$u \in C^{k+2,\gamma}(\bar V)$对每个开集$V \Subset U$成立。
2. 设$U$有界，且其边界属于类$C^{k+2,\gamma}$，并设$G \in C^{k+2,\gamma}(\bar U)$。若$u \in C^2(\bar U)$、$Lu = f$在$U$中，且$u = G$在$\partial U$上，则$u \in C^{k+2,\gamma}(\bar U)$。

两种情形下，$u$的范数都不超过$C \big( \sup_U |u| + \lVert f \rVert_{C^{k,\gamma}} \big)$，情形2还多一项$\lVert G \rVert_{C^{k+2,\gamma}}$。这里$C$与$u$、$f$、$G$无关。
:::

::: proof
当$k = 0$时，这些就是@eq:esc-interior-set和@thm:esc-global。设$k \ge 1$，并假设定理对$k - 1$成立。

*第1部分.* 我们知道，$u$在每个紧子集上属于$C^{k+1,\gamma}$，且有界。令$v = \partial_l u$。若$v$属于$C^2$类，则
$$ L v = \partial_l f + \sum_{i,j} (\partial_l a_{ij}) \, \partial_{ij} u - (\partial_l b) \cdot \nabla u - (\partial_l c) \, u . $$ {#eq:esc-derivative-equation}
右边在每个紧子集上属于$C^{k-1,\gamma}$。由$k - 1$的定理得$v \in C^{k+1,\gamma}$，从而得$u \in C^{k+2,\gamma}$。当$k \ge 2$时，函数$v$由归纳假设属于$C^2$类。

对于$k = 1$使用差商。设$v_h = D_l^h u$，且设$g^h(x) = g(x + h e_l)$。由@lem:edq-rules
$$ L v_h = D_l^h f + \sum_{i,j} (D_l^h a_{ij}) \, (\partial_{ij} u)^h - (D_l^h b) \cdot (\nabla u)^h - (D_l^h c) \, u^h . $$
当$g \in C^{1,\gamma}$时，有$D_l^h g(x) = \int_0^1 \partial_l g(x + \tau h e_l) \, d\tau$。于是$D_l^h g$在$C^{0,\gamma}$中的范数，不超过$\partial_l g$在一个稍大集合上的范数。因此对充分小的$h$，右边在每个紧子集上关于$C^{0,\gamma}$一致有界，$\sup |v_h|$也同样有界。由@eq:esc-interior-set，函数$v_h$在$U$的每个球上关于$C^{2,\gamma}$一致有界。由@prop:esc-compact，满足$h_j \to 0$的序列$v_{h_j}$在球内关于$C^2$收敛，且极限为$\partial_l u$。所以$\partial_l u$属于$C^2$类。

*第 2 部分.* 如@thm:esc-global的证明中那样，令$G = 0$并将边界展平。系数@eq:esc-flat-operator至多含有$\Psi$的二阶导数，所以它们属于$C^{k,\gamma}$。令$w$为半球中的解。我们对$k$用归纳法证明：若$w \in C^2(\bar B_1^+)$在平直边上为$0$，且$\tilde L w = \tilde f$满足$\tilde f$，系数属于$C^{k,\gamma}(\bar B_1^+)$，则$w \in C^{k+2,\gamma}(\bar B_{1/2}^+)$，其界由$\sup |w|$和$\tilde f$的范数控制。通过尺度变换和覆盖，对每个$s < 1$，同样的结论对$\bar B_s^+$成立。对$k = 0$，这是@lem:esc-half-ball。令$k \ge 1$。对$l < n$，函数$\partial_l w$和$D_l^h w$在平直边上为$0$。因此第 1 部分的论证对它们适用，用@lem:esc-half-ball代替内部估计，用对$k - 1$的断言代替该定理。它在一个更小的半球中给出$\partial_l w \in C^{k+1,\gamma}$。@eq:esc-last右端的所有项现在都属于$C^{k,\gamma}$，所以$\partial_{nn} w$也属于。从而$w \in C^{k+2,\gamma}$。
:::

若系数、$f$、$G$以及边界都光滑，则定理对所有$k$成立，且$u \in C^\infty(\bar U)$。如同@cor:edq-smooth，每一步都没有损失：$f$的$k$阶导数给出$u$的$k + 2$阶导数。

## 爬梯子

当右边依赖于解本身时，真正的力量才显现出来。

::: proposition prop:esc-semilinear (有界解是光滑的)
设$f \in C^\infty(\mathbb{R})$，设$u \in H^1(U)$是$-\Delta u = f(u)$在$U$中的有界弱解。则（除一个零测集外）$u \in C^\infty(U)$。
:::

::: proof
*第一步.* 函数$f(u)$有界。在小球上取$A = I$和$F = 0$应用@thm:esc-divergence，得$u$在每个$V \Subset U$上属于$C^{1,\gamma}$类。由@prop:emx-classical，$u$属于$C^2$类，且方程在每一点成立。

*后续步骤.* 设对每个$V \Subset U$，在某$m \ge 1$下有$u \in C^{m,\gamma}(\bar V)$。由链式法则和@prop:esc-rules，$f(u)$具有同样性质。取$k = m$应用@thm:esc-higher，得对每个$V \Subset U$有$u \in C^{m+2,\gamma}(\bar V)$。因此可以把$m$换成$m + 2$，再次重复。
:::

这就是**自举法**：$u$的少量光滑性使右边$f(u)$更光滑，方程又给$u$增加两阶导数，这些又回到右边。整个过程就像爬梯子：
$$ L^\infty \to C^{1,\gamma} \to C^{3,\gamma} \to C^{5,\gamma} \to \dots . $$
每一步都是线性定理的应用。第一步需要特别注意，因为它从完全不光滑开始。

::: pitfall pit:esc-unbounded (第一步需要一个界)
设$n \ge 3$，且在$B_1$中$u = -2 \log |x|$。则$-\Delta u = \frac{2(n-2)}{|x|^2} = 2(n-2) \, e^u$，且$u \in H^1(B_1)$是弱解（@chk:esc-bootstrap）。函数$f(s) = 2(n-2) e^s$光滑，但$u$连有界都不成立。只有当$f(u)$落在某个空间中，使线性理论能由它得到更好的结果时，自举才会启动。第8章对$f(u) = |u|^{p-1} u$会回到这一点。
:::

对系数依赖于$\nabla u$的方程，梯子底部多了一级断掉的横档。冻结系数要求系数具有赫尔德连续性，因此$\nabla u$必须在第一步之前就是赫尔德连续的。第9章用一个新想法补上这一步，第11章把各部分整合起来。

::: check chk:esc-bootstrap
1. 证明@pit:esc-unbounded中的结论。$n \ge 3$用在哪里？
2. 设$f(s) = |s|^{1/2}$。在有界解$u$满足$u \ne 0$的点附近，以及在满足$u = 0$的点附近，爬梯子能使它多光滑？
3. 在@thm:esc-higher第2部分的证明中，为什么$D_n^h w$不能用？
4. 设$u$是$-\Delta u = \lambda u$的有界弱解。有多少步可得$C^{10}$？
:::
