---
title: 圆锥体
---

@eq:cvxs-diet中的饮食集合不满足缩放封闭性：一半的好饮食并不足够。但所有非负量的集合$(x, y) \ge 0$在缩放下是封闭的，矩阵各列的非负和的集合也是如此。这类集合称为锥，它们承载了本章开头最优性的证明，该证明涉及非负约束的和。

::: definition def:cvxs-convex-cone (凸锥)
非空集合$K \subseteq \mathbb{R}^n$是锥，当$x \in K$且$t \ge 0$时都有$tx \in K$。**凸锥**是既是锥又是凸的集合。$x_1, \dots, x_k$的**锥组合**是一个点$\lambda_1 x_1 + \dots + \lambda_k x_k$，其中所有系数都非负且$\lambda_i \ge 0$。
:::

::: lean def:cvxs-convex-cone
:::

锥包含$0$，因为$0 = 0 \cdot x$。锥$K$是凸的，当且仅当$x, y \in K$时就有$x + y \in K$。确实，如果$K$是凸的，则$x + y = 2 (\frac12 x + \frac12 y) \in K$。反之，如果$K$对加法封闭，那么$(1 - t) x + t y$是点$(1 - t) x$和$t y$之和，而它们属于$K$。因此，凸锥包含其所有点的锥组合；并且和凸包一样，$S$的所有点的锥组合的全体构成包含$S$的最小凸锥。记作$\operatorname{cone} S$。

前两个画在@fig:cvxs-cones中，位于一个有限生成锥的旁边。

1. 非负象限 $\mathbb{R}^n_+ = \{ x : x \ge 0 \}$。
2. 二阶锥 $\mathcal{Q}_n$ 的 @eq:cvxs-soc。
3. 半正定矩阵的锥 $\mathbb{S}^n_+$：若$X$和$Y$半正定且$t \ge 0$，则$tX$和$X + Y$也半正定。

::: figure fig:cvxs-cones {fig=c4-cvxs-cones width=0.95}
$\mathbb{R}^3$中的三个凸锥。（a）非负象限靠近其顶点处的部分。图（b）和（c）在高度1处被截取。（b）二阶锥$\mathcal{Q}_2$，其顶点是单位圆盘。（c）由四个向量$(\pm 1, 0, 1)$和$(0, \pm 1, 1)$生成的锥，其顶点是一个正方形。生成线位于锥（b）的边界上，因此锥（c）位于锥（b）内部。
:::

## 有限生成锥

设$a_1, \dots, a_k \in \mathbb{R}^m$为一个$m \times k$阶矩阵$A$的列向量。它们生成的锥是
$$ \operatorname{cone} \{ a_1, \dots, a_k \} = \{ A x : x \in \mathbb{R}^k , \ x \ge 0 \} . $$ {#eq:cvxs-finite-cone}
例：列 $(1, 0)$、$(1, 1)$ 和 $(0, 1)$ 生成象限 $\mathbb{R}^2_+$，列 $(1, 1)$ 不需要。列 $(1, 0)$ 和 $(-1, 0)$ 生成整个 $x$ 轴，即一条直线，它也是一个凸锥。

锥版本的卡拉斯奥多里定理指出，线性无关的生成元就足够了。

::: lemma lem:cvxs-caratheodory-cone (锥形式的卡拉斯奥多里定理) {lean="none: Mathlib has no conic form of the Caratheodory theorem"}
$\operatorname{cone} \{ a_1, \dots, a_k \}$中的每一个点都是$\{ a_1, \dots, a_k \}$的一个线性无关子集的锥组合。特别地，至多需要$m$个生成元。
:::

::: proof
设 $b = \sum_{i \in I} \lambda_i a_i$且所有 $\lambda_i > 0$，选取使$I$最小的这样的组合。假设向量 $a_i$（$i \in I$）线性相关：存在不全为0的$\mu_i$，使$\sum_{i \in I} \mu_i a_i = 0$成立。必要时把 $\mu$ 换成$-\mu$，使得至少一个$\mu_i$为正。令$t = \min \{ \lambda_i / \mu_i : \mu_i > 0 \}$。则$b = \sum_{i \in I} (\lambda_i - t \mu_i) a_i$，所有新权重都非负，且其中至少一个为0。去掉它便得到一个更短的组合，与$I$的选择矛盾。因此，向量$a_i$与$i \in I$线性无关。若$b = 0$，空集即可。
:::

证明是@thm:cvxs-caratheodory的证明，无需权重之和为1的条件。该引理提供了Farkas引理在@sec:cvxs-farkas中的证明所需的一个性质。

::: proposition prop:cvxs-cone-closed (有限生成锥是闭的。) {lean="none: Mathlib has no proof that a finitely generated cone is closed"}
对每个$m \times k$矩阵$A$，锥$\{ Ax : x \ge 0 \}$是闭的。
:::

::: proof
首先设$A$的各列线性无关。则$A^{\mathsf T} A$可逆，并且对每个$x$都有$x = (A^{\mathsf T} A)^{-1} A^{\mathsf T} (Ax)$。设$A x_j \to y$满足$x_j \ge 0$。则$x_j = (A^{\mathsf T} A)^{-1} A^{\mathsf T} (A x_j)$趋于$x = (A^{\mathsf T} A)^{-1} A^{\mathsf T} y$。极限$x$满足$\ge 0$，且$Ax = \lim A x_j = y$，所以$y$在锥中。

一般地，由@lem:cvxs-caratheodory-cone可知，该锥是所有列向量构成的线性无关集合所生成的锥的并集。这样的集合只有有限多个，由第一部分，每个这样的锥都是闭的，而有限个闭集的并集是闭集。
:::

该命题对由无穷多个向量生成的锥不成立。向量$(1, j)$满足$j = 1, 2, 3, \dots$，它们生成的锥包含点$(\frac1j, 1)$，但不包含其极限$(0, 1)$。

## 对偶锥

在本章开头，乘子$(1, 1, 0)$把三个需求变成对成本的一个界。与锥中每个点的内积都非负的向量，对锥起着同样的作用。

::: definition def:cvxs-dual-cone (对偶锥)
一个集合$K \subseteq \mathbb{R}^n$的**对偶锥**为
$$ K^* = \{ y \in \mathbb{R}^n : \langle y, x \rangle \ge 0 \text{ for all } x \in K \} . $$ {#eq:cvxs-dual-cone}
:::

::: lean def:cvxs-dual-cone
:::

对每个$x$，满足$\langle y, x \rangle \ge 0$的$y$的集合是过 0 的闭半空间；当$x = 0$时，它是整个$\mathbb{R}^n$。所以$K^*$是过 0 的闭半空间的交，因而对每个集合$K$它都是闭凸锥，即使$K$不是凸集。若$K \subseteq L$，则$L^* \subseteq K^*$：集合越大，条件越多。对于有限生成锥，只需检验其生成元：
$$ \big( \operatorname{cone} \{ a_1, \dots, a_k \} \big)^* = \{ y : \langle a_i, y \rangle \ge 0 \text{ for } i = 1, \dots, k \} = \{ y : A^{\mathsf T} y \ge 0 \} , $$ {#eq:cvxs-dual-finite}
因为$\langle y, \sum_i \lambda_i a_i \rangle = \sum_i \lambda_i \langle y, a_i \rangle$。在平面中，如果锥位于两条射线之间，那么它的对偶是由与这两条射线成直角的两条射线夹成的锥，如@fig:cvxs-dual-cone所示。锥越窄，它的对偶越宽。

::: figure fig:cvxs-dual-cone {fig=c4-cvxs-dual-cone width=0.6}
由$(2, 1)$和$(1, 2)$生成的锥$K$，以及它的对偶锥$K^*$；后者由$(2, -1)$和$(-1, 2)$生成。$K^*$的每条边都垂直于$K$的一条边，如 0 处的直角所示。这里$K$位于$K^*$内部。
:::

有些锥是它们自己的对偶。具有$K^* = K$的锥是一个**自对偶锥**。

::: proposition prop:cvxs-self-dual (三个自对偶锥) {lean="none: the parts on the semidefinite cone and the second order cone need much work that Mathlib does not have"}
非负象限$\mathbb{R}^n_+$、二阶锥$\mathcal{Q}_n$和锥$\mathbb{S}^n_+$都是自对偶的。对于$\mathbb{S}^n_+$中的$\mathbb{S}^n$，其内积是$\langle X, Y \rangle = \operatorname{tr}(XY) = \sum_{i,j} x_{ij} y_{ij}$。
:::

::: proof
非负象限。若$y \ge 0$且$x \ge 0$，则$\langle y, x \rangle = \sum_i y_i x_i \ge 0$，所以$\mathbb{R}^n_+ \subseteq (\mathbb{R}^n_+)^*$。若$y \in (\mathbb{R}^n_+)^*$，则对每个$i$都有$y_i = \langle y, e_i \rangle \ge 0$。

二阶锥。设$\lVert y \rVert \le s$且$\lVert x \rVert \le t$。由柯西-施瓦茨不等式，
$$ \langle (y, s), (x, t) \rangle = \langle y, x \rangle + st \ge -\lVert y \rVert \, \lVert x \rVert + st \ge 0 , $$
所以$\mathcal{Q}_n \subseteq \mathcal{Q}_n^*$。反过来，设$(y, s) \in \mathcal{Q}_n^*$。点$(0, 1)$在$\mathcal{Q}_n$中，所以$s \ge 0$，这就解决了$y = 0$的情形。若$y \ne 0$，则$(-y, \lVert y \rVert)$是$\mathcal{Q}_n$中的点，而$\langle (y, s), (-y, \lVert y \rVert) \rangle = -\lVert y \rVert^2 + s \lVert y \rVert \ge 0$给出$s \ge \lVert y \rVert$。

半定锥。对向量$v$，矩阵$v v^{\mathsf T}$是半正定的，且$\operatorname{tr}(X v v^{\mathsf T}) = v^{\mathsf T} X v$。若$Y \in (\mathbb{S}^n_+)^*$，则对每个$v$都有$v^{\mathsf T} Y v = \operatorname{tr}(v v^{\mathsf T} Y) \ge 0$，所以$Y$是半正定的。反过来，设$X, Y \in \mathbb{S}^n_+$。由谱定理（@thm:spectral-real），$Y = \sum_i \mu_i v_i v_i^{\mathsf T}$，其中特征值为$\mu_i \ge 0$，特征向量为$v_i$，且它们构成正交归一基。则$\operatorname{tr}(XY) = \sum_i \mu_i v_i^{\mathsf T} X v_i \ge 0$。
:::

并非每一个锥都是自对偶的。由$(1, 0)$和$(1, 1)$生成的锥，其对偶锥由$(0, 1)$和$(1, -1)$生成，且更大。过原点的直线的对偶是过原点且与其垂直的超平面，子空间$V$的对偶是其正交补$V^\perp$。

当锥是闭合且凸时，其对偶的对偶就是该锥本身。证明需要使用@sec:cvxs-separation中的分离定理，并在@prop:cvxs-bidual-cone中给出。

::: check chk:cvxs-cones
1. 下列哪些集合是凸锥：$\{ (x, y) : y \ge |x| \}$、$\{ (x, y) : xy \ge 0 \}$、$\{ (x, y) : x \ge 0 , \ y = 0 \}$？
2. 求由$(1, 3)$和$(3, 1)$生成的锥的对偶锥。
3. 将$(3, 1, 3)$表示为$(1, 0, 1)$、$(0, 1, 1)$、$(1, 1, 2)$、$(2, 0, 1)$中线性无关向量的锥组合。
:::
