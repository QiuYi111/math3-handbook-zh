---
title: 线性规划的几何性质
---

饮食区域的顶点，是五条直线$2x_1 + x_2 = 4$、$x_1 + x_2 = 3$、$x_1 + 3x_2 = 6$、$x_1 = 0$、$x_2 = 0$中某两条的交点，且还满足其余三条约束。在标准形式下，只需将$n - m$个变量设为零，解出其余$m$个变量，就能得到一个顶点。本节把这一对应关系说清楚，并证明存在某个顶点是最优点。

## 基本解

我们用$A_j$表示$A$的第$j$列。对于由$m$个不同列索引组成的列表$B = (B(1), \dots, B(m))$，$A_B$是由列$A_{B(1)}, \dots, A_{B(m)}$组成的$m \times m$矩阵，并记$x_B = (x_{B(1)}, \dots, x_{B(m)})$。其余索引组成集合$N$。

::: definition def:lpsx-basic-solution (基与基本解)
$A$的一个*基*是由$m$个列指标组成的一个列表$B$，相应的$A_B$可逆。其**基本解**是点$x$，满足
$$ x_B = A_B^{-1} b , \qquad x_j = 0 \ \text{for } j \in N . $$ {#eq:lpsx-basic}
满足$j$的变量$x_j$在$B$中是基本变量，其他变量是非基本变量。
:::

::: lean def:lpsx-basic-solution
:::

基本解满足$Ax = A_B x_B = b$，但它可能有负数项。

::: definition def:lpsx-basic-feasible (基本可行解)
满足$x_B \ge 0$的基本解是**基本可行解**，此时称$B$为可行基。
:::

::: lean def:lpsx-basic-feasible
:::

饮食问题@eq:lpsx-diet-standard有$\binom53 = 10$个三列的列表。所有十个都给出可逆矩阵，其中四个给出基本可行解：

| 基 | $(x_1, x_2)$ | 其他基本变量 | 成本 |
| --- | --- | --- | --- |
| $x_2, s_2, s_3$ | $(0, 4)$ | $s_2 = 1$, $s_3 = 6$ | $8$ |
| $x_1, x_2, s_3$ | $(1, 2)$ | $s_3 = 1$ | $7$ |
| $x_1, x_2, s_1$ | $(\frac32, \frac32)$ | $s_1 = \frac12$ | $\frac{15}2$ |
| $x_1, s_1, s_2$ | $(6, 0)$ | $s_1 = 8$, $s_2 = 3$ | $18$ |

这些是@fig:lpsx-opening的四个顶点。其余六个基给出区域外的点。例如，$x_1, x_2, s_2$给出$(\frac65, \frac85)$，且$s_2 = -\frac15$：在该点，第一和第三个需求恰好满足，第二个需求差$\frac15$。

::: proposition prop:lpsx-bfs-extreme (基本可行解是极点。) {lean="none: Mathlib has no link between basic feasible solutions and extreme points, and the proof needs long linear algebra"}
设 $x \in P$，并设 $S = \{ j : x_j > 0 \}$为其支撑集。下列条件等价。

1. $x$是某个基对应的基本可行解。
2. 满足$j \in S$的列$A_j$线性无关。
3. $x$是$P$的一个极点。
:::

::: proof
*1 推出 2。* 如果$x$是$B$的基本解，那么$S$包含于$B$，且$A_B$的各列线性无关。

*2 推出 1。* 列$A_j$、$j \in S$线性无关，且$A$的秩为$m$。因此我们可以不断添加$A$的列，直到得到$m$个线性无关的列。它们的索引构成一个基$B$，包含$S$。由于当$j \notin B$时$x_j = 0$，由方程$Ax = b$可得$A_B x_B = b$，所以$x_B = A_B^{-1} b$，且$x$是$B$的基本解。因为$x \ge 0$，它是可行的。

*2 等价于 3。将$P$表示为多面体$\{ x : Ax \le b , \ -Ax \le -b , \ -x \le 0 \}$。在$x$处，活动约束是$A$和$-A$的所有行，以及$-e_j^{\mathsf T}$的行对应$j \notin S$。由@prop:cvxs-extreme-active可知，$x$是极值点当且仅当这些行张成$\mathbb{R}^n$，即当且仅当与它们都正交的唯一$d$是$d = 0$。若向量$d$与它们都正交，则$Ad = 0$且$d_j = 0$对所有$j \notin S$成立，即$\sum_{j \in S} d_j A_j = 0$。因此，$x$是极值点当且仅当这迫使$d = 0$，这就是陈述 2。
:::

一个基确定其基本解，但一个基本可行解可能属于多个基。当$x_B$有零分量时，就会出现这种情况，这正是@sec:lpsx-degeneracy的情形。每个基至多给出一个点，所以$P$至多有$\binom{n}{m}$个极点。对于$n = 2m$，这约为$4^m / \sqrt{\pi m}$，多于$m = 40$时的$10^{23}$。

## 闵可夫斯基与韦伊

多面体是有界的多面形（@prop:cvxs-minkowski-weyl-bounded）。线性规划问题的可行集常常无界，例如饮食区域。对于这类集合，我们需要定理的一般形式，说明集合可以沿哪些方向延伸到无穷。对于向量$d_1, \dots, d_l$，令$\operatorname{cone} \{ d_1, \dots, d_l \} = \{ \sum_j \mu_j d_j : \mu \ge 0 \}$，即它们生成的锥，并约定$\operatorname{cone} \emptyset = \{ 0 \}$。这种锥是有限生成的。

::: lemma lem:lpsx-cone-generated (多面锥是有限生成的) {lean="none: Mathlib has no proof that a polyhedral cone is finitely generated"}
设$M$是$k \times n$矩阵。锥$K = \{ z \in \mathbb{R}^n : Mz \le 0 \}$是有限生成的。
:::

::: proof
设$L = \{ z : Mz = 0 \}$是一个子空间，且设$K' = K \cap L^\perp$。每个$z \in K$都可以写成$z = u + w$，其中$u \in L$且$w \in L^\perp$；这是因为$Mw = Mz \le 0$。所以$K = L + K'$。子空间$L$由$\pm u_1, \dots, \pm u_r$作为锥生成，其中$u_1, \dots, u_r$是$L$的一组基。还需证明$K'$是有限生成的。

设 $g = -M^{\mathsf T} \mathbf 1$，其中 $\mathbf 1$是全1向量。对于 $z \in K'$，当 $z \ne 0$时，有 $z \notin L$，因此 $Mz \ne 0$，且 $Mz \le 0$的某一项为负数。所以 $\langle g, z \rangle = -\sum_i (Mz)_i > 0$。集合 $T = \{ z \in K' : \langle g, z \rangle = 1 \}$是一个多面体，因为 $K'$由 $Mz \le 0$和 $\langle u_i, z \rangle = 0$所截出。它是有界的。否则存在 $z_k \in T$满足 $\lVert z_k \rVert \to \infty$，且 $z_k / \lVert z_k \rVert$的一个子列收敛到一个单位向量 $w$。集合 $K'$是一个闭锥，所以 $w \in K'$，且 $\langle g, w \rangle = \lim 1 / \lVert z_k \rVert = 0$。这与 $\langle g, w \rangle > 0$矛盾。所以 $T$是一个有界的多面体，且由 @prop:cvxs-minkowski-weyl-bounded可知，$T = \operatorname{conv} \{ g_1, \dots, g_N \}$对某些点 $g_i$成立（或 $T$为空）。每个 $z \in K'$满足 $z \ne 0$的是 $z = \langle g, z \rangle \, (z / \langle g, z \rangle)$，即某个 $T$的正倍数。因此 $K' = \operatorname{cone} \{ g_1, \dots, g_N \}$，且 $K = \operatorname{cone} \{ \pm u_1, \dots, \pm u_r , g_1, \dots, g_N \}$。
:::

该证明仅使用了@prop:cvxs-minkowski-weyl-bounded的第一部分，第一章已完整证明了这部分内容。

该引理给出**闵可夫斯基-韦伊定理**：每个多面体都是一个多面形与一个有限生成锥的和，而每个这样的和都是多面体。

::: theorem thm:lpsx-minkowski-weyl (闵可夫斯基-韦伊尔定理) {lean="none: Mathlib has no Minkowski Weyl theorem"}
非空集合$Q \subseteq \mathbb{R}^n$是凸多面体当且仅当存在点$v_1, \dots, v_k$满足$k \ge 1$，以及向量$d_1, \dots, d_l$满足$l \ge 0$。
$$ Q = \operatorname{conv} \{ v_1, \dots, v_k \} + \operatorname{cone} \{ d_1, \dots, d_l \} . $$ {#eq:lpsx-minkowski-weyl}
:::

::: proof
设$Q = \{ x : Ax \le b \}$为一个非空多面体。锥$C = \{ (x, t) \in \mathbb{R}^{n+1} : Ax - tb \le 0 , \ -t \le 0 \}$由@lem:lpsx-cone-generated有限生成。每个生成元具有$t \ge 0$。将每个生成元乘以$t > 0$得到$t = 1$，并称这些为$(v_i, 1)$。称具有$t = 0$的生成元为$(d_j, 0)$。现在$x \in Q$当且仅当$(x, 1) \in C$，即
$$ (x, 1) = \sum_i \alpha_i (v_i, 1) + \sum_j \beta_j (d_j, 0) , \qquad \alpha, \beta \ge 0 . $$
最后一项给出$\sum_i \alpha_i = 1$，因此这是@eq:lpsx-minkowski-weyl。至少有一个$v_i$，因为$Q$非空。

反之，设$Q$由@eq:lpsx-minkowski-weyl给出。该集合
$$ Q^\circ = \{ (a, \beta) \in \mathbb{R}^{n+1} : \langle a, v_i \rangle - \beta \le 0 \ \text{for all } i , \ \langle a, d_j \rangle \le 0 \ \text{for all } j \} $$
是一个形如@lem:lpsx-cone-generated的锥，因此由有限多对$(a_1, \beta_1), \dots, (a_r, \beta_r)$生成。我们要证明$Q = \{ x : \langle a_k, x \rangle \le \beta_k , \ k = 1, \dots, r \}$，而这是一个多面体。若$x = \sum_i \alpha_i v_i + \sum_j \mu_j d_j$在$Q$中，则对每个$k$有$\langle a_k, x \rangle \le \sum_i \alpha_i \beta_k + 0 = \beta_k$。现在设$x \notin Q$。这时方程组
$$ \sum_i \alpha_i (v_i, 1) + \sum_j \mu_j (d_j, 0) = (x, 1) , \qquad \alpha, \mu \ge 0 , $$
无解。由Farkas引理（@thm:cvxs-farkas），存在某个$(a', \beta') \in \mathbb{R}^{n+1}$，使得$\langle a', v_i \rangle + \beta' \ge 0$对所有$i$成立，$\langle a', d_j \rangle \ge 0$对所有$j$成立，且$\langle a', x \rangle + \beta' < 0$。令$a = -a'$和$\beta = \beta'$。则$(a, \beta) \in Q^\circ$和$\langle a, x \rangle > \beta$。将$(a, \beta) = \sum_k \gamma_k (a_k, \beta_k)$用$\gamma \ge 0$表示。若$x$满足所有不等式$\langle a_k, x \rangle \le \beta_k$，则也满足$\langle a, x \rangle \le \beta$。因此$x$违反其中一项。
:::

对于饮食区域，可以取四个顶点$v_i$，再加上两个方向$d_1 = (1, 0)$和$d_2 = (0, 1)$：该区域就是这四个顶点构成的四边形加上一个象限。对于多面形，不存在$d_j$，定理又回到@prop:cvxs-minkowski-weyl-bounded的形式。

## 某个顶点是最优的

::: theorem thm:lpsx-fundamental (线性规划的基本定理) {lean="none: Mathlib has no fundamental theorem of linear programming"}
考虑问题@eq:lpsx-standard，其中$A$的秩为$m$。

1. 如果$P$非空，则$P$有一个基本可行解。
2. 若最优值$p^*$有限，则必可达，且存在一个基本可行解为最优解。
:::

::: proof
1. 集合$P$不含直线：若对一切实数$t$都有$x + td \in P$，则对一切$t$和一切$j$都有$x_j + t d_j \ge 0$，所以$d = 0$。由@prop:cvxs-pointed，$P$有极点；由@prop:lpsx-bfs-extreme，该极点就是基本可行解。

2. 按@eq:lpsx-minkowski-weyl写出$P$。若对某个$j$有$\langle c, d_j \rangle < 0$，则对一切$t \ge 0$有$v_1 + t d_j \in P$，成本趋于$-\infty$。所以对一切$j$有$\langle c, d_j \rangle \ge 0$。对$P$中的$x = \sum_i \alpha_i v_i + \sum_j \mu_j d_j$，
$$ \langle c, x \rangle \ge \sum_i \alpha_i \langle c, v_i \rangle \ge \min_i \langle c, v_i \rangle . $$
所以，$P$上的最小值在点$v_i$处取得。最优解集合$F = \{ x \in P : \langle c, x \rangle = p^* \}$是一个非空多面体，且不含直线，所以由@prop:cvxs-pointed，它有极点$x^*$。这个点在$P$中也是极点。事实上，设$x^* = (1 - t) y + t z$，其中$y, z \in P$且$0 < t < 1$。则$\langle c, y \rangle \ge p^*$，$\langle c, z \rangle \ge p^*$，而它们以权重$1 - t$和$t$取的平均值是$p^*$，所以两者都有$p^*$。因此$y, z \in F$，且$y = z = x^*$。由@prop:lpsx-bfs-extreme，$x^*$是基本可行解。
:::

所以，标准形式的线性规划问题原则上可以用有限次搜索求解。对至多$\binom{n}{m}$个基，逐一计算其基本解，保留可行的那些，取成本最低的。用基的语言说，这就是第 1 章的@alg:cvxs-vertices。该搜索能判断$P$是否为空，却不能判断$p^*$是否有限。单纯形法能回答这两个问题，而且考察的基要少得多。

::: check chk:lpsx-geometry
对于饮食问题，计算基$x_2, s_1, s_2$的基本解。它是否可行？它对应平面中的哪个点？
:::
