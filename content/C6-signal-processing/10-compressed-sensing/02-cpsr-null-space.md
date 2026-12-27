---
title: 零空间性质
---

两个向量数据完全相同时，当且仅当它们的差值位于$A$的零空间中。因此，零空间决定了哪种方法可行。@thm:sprs-basis-pursuit的证明使用了它的某个性质，现在我们给这个性质命名。

::: definition def:cpsr-null-space-property (零空间性质)
一个$m \times N$矩阵$A$具有**零空间性质**的阶数$k$，如果每一个向量$h \ne 0$满足$Ah = 0$。
$$ \lVert h_S \rVert_1 < \tfrac12 \lVert h \rVert_1 \quad \text{for every set } S \text{ of at most } k \text{ indices.} $$ {#eq:cpsr-nsp}
:::

::: lean def:cpsr-null-space-property
:::

只需考察$h$中$k$个最大分量构成的集合$S$。因此，该性质说明：零空间中的非零向量，其1-范数永远不会有一半落在$k$个分量上。由于$\lVert h \rVert_1 = \lVert h_S \rVert_1 + \lVert h_{S^c} \rVert_1$，等价形式为$\lVert h_S \rVert_1 < \lVert h_{S^c} \rVert_1$。

::: theorem thm:cpsr-null-space (恢复与零空间)
设$A$是$\mathbb{K}$上的$m \times N$矩阵。下列结论等价。

1. $A$具有阶数$k$的零空间性质。
2. 每个$k$-稀疏向量$x \in \mathbb{K}^N$都是$y = Ax$的基追踪的唯一解。
:::

::: proof
从1推出2。设$x$是$k$-稀疏的，支持集为$S$，且$Az = Ax$满足$z \ne x$。则$h = z - x$是零空间中的非零向量。@eq:sprs-bp-step中的计算对任意矩阵都成立，并给出
$$ \lVert z \rVert_1 \ge \lVert x \rVert_1 + \lVert h \rVert_1 - 2 \lVert h_S \rVert_1 > \lVert x \rVert_1 . $$

从2推出1。设$Ah = 0$且$h \ne 0$，又设$S$至多有$k$个元素。向量$h_S$是$k$-稀疏的，且$A h_S = A(-h_{S^c})$，因为$h_S + h_{S^c} = h$。另外$h_S \ne -h_{S^c}$，因为两边之差为$h$。由2可知，$h_S$是其数据的基追踪的唯一解。所以$\lVert h_S \rVert_1 < \lVert h_{S^c} \rVert_1$。
:::

::: lean thm:cpsr-null-space
:::

所以该性质对所有$k$-稀疏向量同时成立，正是所求的精确条件。它只依赖于零空间。我们可以把$A$的各行换成张成同一空间的其他行，基追踪恢复的向量不变。

::: example ex:cpsr-null-space (两个具有两行的矩阵)
设
$$ A = \begin{pmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \end{pmatrix} , \qquad B = \begin{pmatrix} 1 & 0 & 2 \\ 0 & 1 & 1 \end{pmatrix} . $$
$A$的零空间包含$h = (1, 1, -1)$的倍数。其中一个分量的大小为$1$，其1-范数的一半是$\frac32$。因此$A$具有阶数为$1$的零空间性质。它不具有阶数为$2$的零空间性质，因为$2 \ge \frac32$。例如，$(1, 1, 0)$和$(0, 0, 1)$具有相同的观测数据，而第二个向量的1-范数更小。

$B$的零空间包含$h = (2, 1, -1)$的倍数。第一个分量的大小是$2$，且一范数的一半也是$2$。因此严格不等式不成立，$B$不具备顺序性质$1$。向量$(2, 0, 0)$是基追踪问题的解，而$(0, -1, 1)$是另一个解。
:::

在平面上可以观察到这一性质。@fig:cpsr-null-space展示了一个具有一行的矩阵。

::: figure fig:cpsr-null-space {fig=c6-cpsr-null-space width=0.9}
矩阵 $(1 \ \ 2)$的零空间由 $(2, -1)$张成。左图：解的直线经过 $x = (0, 1)$，仅与球 $\lVert z \rVert_1 \le 1$相交于 $x$。右图：经过 $x = (2, 0)$的直线进入球 $\lVert z \rVert_1 \le 2$，因此基追踪得到另一组解 $(0, 1)$。
:::

基追踪在解的线条仅在$x$的球上接触于$x$时恢复$x$。对于矩阵$(1 \ \ 2)$，该性质在第二轴上的角点成立，而在第一轴上的角点不成立。

如同@prop:sprs-dual-certificate所示的证书，只涉及一个向量$x$。零空间性质涉及所有$k$-稀疏向量，因此难以检验。该定义要求检查$N - m$维空间中的每一个方向，以及每一组$k$个指标。我们需要一个能推出该性质、且可对某类矩阵证明的充分条件。

::: check chk:cpsr-null-space
1. 为何不存在阶数为$1$的$1 \times 2$矩阵具有空空间性质？
2. 证明：零空间性质（阶数为$k$）对$N > m$推出$\operatorname{spark}(A) > 2k$。
3. $A$的零空间由$(1, 1, 1, 1, 1)$张成。$A$对哪些阶数满足零空间性质？
:::
