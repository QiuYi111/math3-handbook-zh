---
title: 交换引理
---

线性无关列表和生成列表的“长度”限制方向相反。线性无关列表不能太长，因为$\mathbb{R}^m$中超过$m$个的向量线性相关。生成列表不能太短，因为一个向量只能张成一条直线。交换引理说明，在任何向量空间中，线性无关列表都不会比生成列表长。

::: theorem thm:exchange (交换引理)
设$\mathbf{u}_1, \dots, \mathbf{u}_m$是位于$\operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_n)$中的线性无关向量。则$m \le n$。
:::

::: proof
每个$\mathbf{u}_j$都是$\mathbf{w}_i$的线性组合。写成
$$ \mathbf{u}_j = a_{1j}\mathbf{w}_1 + a_{2j}\mathbf{w}_2 + \dots + a_{nj}\mathbf{w}_n \qquad (j = 1, \dots, m), $$
并设$A$为$n \times m$矩阵，其元素为$a_{ij}$。假设$m > n$。那么$A$的列数多于行数，由@cor:more-unknowns可知，$\mathbb{R}^m$中存在非零$\mathbf{c}$，满足$A\mathbf{c} = \mathbf{0}$。对于这个$\mathbf{c}$，
$$ c_1\mathbf{u}_1 + \dots + c_m\mathbf{u}_m = \sum_{j=1}^{m} c_j \sum_{i=1}^{n} a_{ij}\mathbf{w}_i = \sum_{i=1}^{n} \Bigl( \sum_{j=1}^{m} a_{ij}c_j \Bigr) \mathbf{w}_i = \sum_{i=1}^{n} (A\mathbf{c})_i \, \mathbf{w}_i = \mathbf{0} . $$
这是$\mathbf{u}_j$之间的一个线性相关关系，其权重$c_j$不全为0。这与它们的线性无关相矛盾，所以$m \le n$。
:::

证明并不要求$\mathbf{w}_i$相互独立，也不要求空间是$\mathbb{R}^n$。它将问题转化为一个齐次方程组，包含$n$个方程，每个对应一个$\mathbf{w}_i$，以及$m$个未知数，每个对应一个$\mathbf{u}_j$。矩阵$A$在$\mathbf{w}_i$相关时不一定唯一，但任选一个$A$都可行。

::: example ex:exchange-uses (交换引理的三种应用)
1. $\mathbb{R}^n$中任意$n + 1$个向量都线性相关，因为$\mathbf{e}_1, \dots, \mathbf{e}_n$张成$\mathbb{R}^n$。这又是@cor:more-unknowns。
2. 多项式$1, x, \dots, x^n$张成$\mathcal{P}_n$。因此，任意$n + 2$个次数不超过$n$的多项式都是线性相关的。例如，$1 + x$、$x - x^2$、$x^2$和$5$在$\mathcal{P}_2$中是线性相关的，我们无需计算便知这一点。
3. 没有由$n$个向量组成的列表能张成$\mathcal{P}$。$n + 1$个单项式$1, x, \dots, x^n$线性无关（@ex:independent-polynomials），所以它们不可能落在$n$个向量的张成中。
:::

## 斯坦尼茨交换

这个引理得名于一个更早的证明，它由恩斯特·斯坦尼茨于1913年发表@steinitz1913。那个证明把向量$\mathbf{u}_j$逐个移入生成列表，每一步移出一个向量$\mathbf{w}_i$，使列表长度不变，并且仍然张成。这一步只依赖一个事实。

设$\mathbf{w}_1, \dots, \mathbf{w}_n$张成空间$W$，并设$\mathbf{u} = b_1\mathbf{w}_1 + \dots + b_n\mathbf{w}_n$，其中$b_k \neq 0$。把$\mathbf{w}_k$换成$\mathbf{u}$。新的列表仍张成$W$，因为
$$ \mathbf{w}_k = \frac{1}{b_k}\Bigl( \mathbf{u} - \sum_{i \neq k} b_i\mathbf{w}_i \Bigr) $$
它位于新列表的张成中，因此由@eq:span-extra可知，张成不变。@fig:exchange-step画出了$\mathbb{R}^3$中的一步。

::: figure fig:exchange-step {fig=a1-exchange-step width=0.9}
一次交换。（a）向量$\mathbf{w}_1$和$\mathbf{w}_2$张成一个平面$W$，$\mathbf{u} = \mathbf{w}_1 + \mathbf{w}_2$在这个平面内。（b）$\mathbf{w}_1$的权重不是0，所以$\mathbf{u}$代替$\mathbf{w}_1$，而$\mathbf{u}$、$\mathbf{w}_2$张成同一个平面。
:::

现在取 $\mathbf{u}_1, \dots, \mathbf{u}_m$ 个在 $W$ 中的向量。将 $\mathbf{u}_1$ 表示为 $\mathbf{w}_i$ 的线性组合。并非所有系数都为 0，因为 $\mathbf{u}_1 \neq \mathbf{0}$，所以一个 $\mathbf{w}_i$ 可以离开，而 $\mathbf{u}_1$ 进入。经过 $j$ 步后，列表变为 $\mathbf{u}_1, \dots, \mathbf{u}_j$，且 $n - j$ 是 $\mathbf{w}_i$ 的一部分，并张成 $W$。将 $\mathbf{u}_{j+1}$ 表示为该列表的线性组合。如果剩余 $\mathbf{w}_i$ 上的所有系数都为 0，则 $\mathbf{u}_{j+1}$ 将是 $\mathbf{u}_1, \dots, \mathbf{u}_j$ 的线性组合，这 @prop:independence-criterion 是不允许的。因此，一个 $\mathbf{w}_i$ 保持非零系数，从而为 $\mathbf{u}_{j+1}$ 留出位置。每一步都需要一个 $\mathbf{w}_i$ 离开，因此步骤无法超过 $\mathbf{w}_i$，于是 $m \le n$。

斯坦尼茨的证明给出的不只是个数：最后一步之后，$\mathbf{u}_j$与$\mathbf{w}_i$中的$n - m$个向量一起张成$W$。这就是@sec:bases用来把列表扩充为基的引理形式。第一个证明更短，因为@cor:more-unknowns已在第2章做了这项工作。

::: example ex:exchange-run ($\mathbb{R}^3$中的交换)
设$\mathbf{w}_1, \mathbf{w}_2, \mathbf{w}_3 = \mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$，并设$\mathbf{u}_1 = (1, 1, 0)$和$\mathbf{u}_2 = (0, 1, 1)$。首先$\mathbf{u}_1 = \mathbf{e}_1 + \mathbf{e}_2$，所以$\mathbf{u}_1$代替$\mathbf{e}_1$，且$\mathbf{u}_1, \mathbf{e}_2, \mathbf{e}_3$张成$\mathbb{R}^3$。接着$\mathbf{u}_2 = 0\mathbf{u}_1 + \mathbf{e}_2 + \mathbf{e}_3$。$\mathbf{e}_2$的权重不是0，所以$\mathbf{u}_2$代替$\mathbf{e}_2$。列表$\mathbf{u}_1, \mathbf{u}_2, \mathbf{e}_3$张成$\mathbb{R}^3$，它包含给定的两个向量和一个标准向量。
:::

本书的 Lean 库通过 Mathlib 证明了@thm:exchange。该证明比较线性无关列表的长度和生成集的大小。这个命题与文中的版本一致，处理由`Fin m`和`Fin n`索引的列表。

::: lean thm:exchange
:::

::: check chk:exchange
1. $\mathbb{R}^3$中的四个向量能线性无关吗？两个向量能张成$\mathbb{R}^3$吗？
2. 向量$\mathbf{u}_1, \mathbf{u}_2, \mathbf{u}_3$位于$\mathbf{w}_1, \mathbf{w}_2$的张成中。交换引理对它们说明了什么？
3. 在@ex:exchange-run中，$\mathbf{u}_2$能代替$\mathbf{e}_2$来替代$\mathbf{e}_3$吗？它能替代$\mathbf{u}_1$吗？
:::
