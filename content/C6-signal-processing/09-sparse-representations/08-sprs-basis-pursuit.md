---
title: 基追踪
---

数字$\lVert x \rVert_0$在$x$中不具备凸性。1-范数是凸的，且倾向于选择稀疏向量。@fig:sprs-balls说明了原因：我们将一个范数的球体逐渐扩大，直到其与某一方程解的直线相切。1-范数的球体顶点位于坐标轴上，通常会在顶点处相切。

::: figure fig:sprs-balls {fig=c6-sprs-balls width=0.95}
1-范数、欧几里得范数和最大范数的最小球分别触及直线$x_1 + 2x_2 = 2$。它们在$(0, 1)$、$(0.4, 0.8)$和$(\frac23, \frac23)$处相切。只有第一个点有标记$0$。
:::

::: definition def:sprs-basis-pursuit (基追踪)
设$A$为一个字典，$y \in \mathbb{K}^m$。**基追踪**问题是
$$ \text{minimize } \lVert x \rVert_1 \quad \text{subject to} \quad Ax = y . $$ {#eq:sprs-basis-pursuit}
:::

::: lean def:sprs-basis-pursuit
:::

对每一个$y$都有解：存在某种表示$z$，且搜索可以限制在$x$的紧集内，该紧集满足$Ax = y$和$\lVert x \rVert_1 \le \lVert z \rVert_1$。对于$\mathbb{K} = \mathbb{R}$，这是一个线性规划问题。用$u, v \ge 0$表示$x = u - v$，并求解。
$$ \text{minimize } \sum_j (u_j + v_j) \quad \text{subject to} \quad Au - Av = y , \ \ u, v \ge 0 . $$ {#eq:sprs-lp}
在解中，$u_j$和$v_j$不能同时为正数，因为我们可将较小的一个从两边相减。所以有$\sum_j (u_j + v_j) = \lVert x \rVert_1$（@exr:sprs-lp）。单纯形法终止于一个极点，在该极点处，属于正项的列是线性无关的（@prop:lpsx-bfs-extreme）。因此，它返回一个解$x$，其中非零项最多为$m$个。

## 一张证明

如何证明一个给定的$x$解决了基追踪问题？一个向量$\nu \in \mathbb{R}^m$就足够了。对于实数$x$，设$\operatorname{sign}(x_S)$为索引在$S$中的分量的符号构成的向量。

::: proposition prop:sprs-dual-certificate (对偶证书) {lean="none: the dual certificate needs the optimality conditions of basis pursuit as a linear program with the subgradient of the 1-norm, which Mathlib does not have"}
设 $\mathbb{K} = \mathbb{R}$，$y = Ax$ 和 $S = \operatorname{supp} x$。假设矩阵 $A_S$ 的列向量相互独立，且存在一个向量 $\nu \in \mathbb{R}^m$ 使得
$$ A_S^{\mathsf T} \nu = \operatorname{sign}(x_S) \quad \text{and} \quad |\langle a_j, \nu \rangle| < 1 \ \text{ for } j \notin S . $$ {#eq:sprs-certificate}
则$x$是$y$的基追踪的唯一解。
:::

这样的向量是$x$的**对偶证书**。证明的思路很简单。每一个$z$满足$Az = y$都满足$\langle \nu, y \rangle = \sum_j z_j \langle a_j, \nu \rangle \le \lVert z \rVert_1$，且对于$z = x$，两边相等。@exr:sprs-certificate要求给出细节并证明唯一性。以$\le$代替$<$后，$x$仍然是一个解，但可能不是唯一的。

::: example ex:sprs-certificate (两个具有相同支撑集的向量)
设$A$的列分别为$a_1 = (1, 0)$、$a_2 = (0, 1)$和$a_3 = \frac15 (3, 4)$。

首先令 $x = (1, 0, 1)$。我们需要 $\langle a_1, \nu \rangle = 1$ 和 $\langle a_3, \nu \rangle = 1$。所以有 $\nu_1 = 1$ 和 $\frac35 + \frac45 \nu_2 = 1$，由此得到 $\nu = (1, \frac12)$。然后有 $\langle a_2, \nu \rangle = \frac12 < 1$。因此 $\nu$ 是一个对偶证书，且 $x$ 是 basis pursuit 对 $y = Ax = (\frac85, \frac45)$ 的唯一解。

现在设 $x = (-1, 0, 1)$。我们需要 $\nu_1 = -1$ 和 $-\frac35 + \frac45 \nu_2 = 1$，所以 $\nu = (-1, 2)$，而 $\langle a_2, \nu \rangle = 2$ 太大。事实上，$y = Ax = (-\frac25, \frac45)$ 可以表示为 $(-\frac25, \frac45, 0)$，其 1-范数为 $\frac65$，且 $\lVert x \rVert_1 = 2$。基追踪无法找到这个 $x$。
:::

符号很重要，不仅仅在于支撑。

## 由相干性恢复

::: theorem thm:sprs-basis-pursuit (基追踪的精确恢复) {lean="none: the exact recovery by basis pursuit with the coherence needs the null space property from the bound on null vectors, which the Lean files state only in part"}
设$A$是定义在$\mathbb{R}$或$\mathbb{C}$上的字典，其相干性为$\mu > 0$，且设$k = \lVert x \rVert_0 < \frac12 \big( 1 + \frac1\mu \big)$。则$x$是$y = Ax$的基追踪问题的唯一解。它也是$y$的唯一最稀疏表示。
:::

::: proof
设$Az = Ax$与$z \ne x$，且设$h = z - x$。则$Ah = 0$和$h \ne 0$。设$S = \operatorname{supp} x$。对于$j \in S$，有$|x_j + h_j| \ge |x_j| - |h_j|$，对于$j \notin S$，有$|x_j + h_j| = |h_j|$。所以
$$ \lVert z \rVert_1 \ge \lVert x \rVert_1 - \sum_{j \in S} |h_j| + \sum_{j \notin S} |h_j| = \lVert x \rVert_1 + \lVert h \rVert_1 - 2 \sum_{j \in S} |h_j| . $$ {#eq:sprs-bp-step}
由@lem:sprs-null-vector，得$\sum_{j \in S} |h_j| \le \frac{k\mu}{1 + \mu} \lVert h \rVert_1$。关于$k$的条件说明了$k\mu < \frac12 (1 + \mu)$。因此，该和小于$\frac12 \lVert h \rVert_1$，且$\lVert z \rVert_1 > \lVert x \rVert_1$。最后的结论是@thm:sprs-uniqueness。
:::

证明只需说明：零空间中每一个非零元素$h$在$S$上的1范数小于其一半。第10章将此作为定义，并验证对随机矩阵成立。

@fig:sprs-recovery展示了在$\mathbb{R}^{64}$中使用$128$个尖峰和余弦波的实验。对每个$k$，我们生成$50$个随机向量，这些向量有$k$个非零项，符号随机，大小在$1$和$2$之间，并把$y = Ax$交给两种方法。

::: figure fig:sprs-recovery {fig=c6-sprs-recovery width=0.72}
每种方法找到的$50$随机向量所占比例，随非零项数量$k$的变化情况，针对$64$个尖峰和$64$个余弦。虚线表示$k = 3$，即两个定理的极限。
:::

两种方法都能找到所有$k \le 9$的向量，这是定理极限的三倍。在$k = 20$处，贪心法找到$50$个向量中的$23$个，而基追踪仍能找到全部。在$k = 25$处，两个数字分别为$0$和$26$。这种顺序并不是一条规律。当项的大小为$1, \frac45, (\frac45)^2, \dots$和$k = 25$时，贪心法找到全部$50$个向量，而基追踪找到$31$个（@exr:sprs-compute）。

如果$y$存在噪声，约束$Ax = y$就过于严格。用惩罚项代替约束，问题便变为套索回归（@def:prox-lasso）。@sec:cpsr-stable以约束$\lVert Az - y \rVert \le \varepsilon$对误差形式进行界定，并展示了两种形式之间的关系。

::: check chk:sprs-basis-pursuit
1. 如果$A$的列向量构成一个正交归一基，基追踪法会返回什么？
2. 设$\nu$对$x$满足@eq:sprs-certificate。它还能作为哪些向量的证书？
3. 设 $\mathbb{K} = \mathbb{R}$，设 $x$是$y = Ax$的基追踪问题的唯一解。证明$A_S$的包含$S = \operatorname{supp} x$的列向量线性无关。
:::
