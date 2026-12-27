---
title: 一般映射的形状
---

做微小推动后，映射可能有哪些奇点？由喷流定理可知，答案取决于维数的计数，先从矩阵开始。

## 给定秩的矩阵

行分别为$(a, b)$和$(b, d)$的对称$2 \times 2$矩阵构成一个$3$维空间。秩不超过$1$的矩阵满足$ad = b^2$。如@fig:trnv-rank所示，这是一个锥面。一般位置的曲线与锥面只相交于孤立点，并且不经过零矩阵。

::: figure fig:trnv-rank {fig=g9-trnv-rank width=0.8}
对称$2 \times 2$矩阵空间中的锥面$ad = b^2$。它去掉尖点后的点集是秩为$1$的矩阵，构成一个曲面。尖点是零矩阵。经过尖点的实线曲线可以被推离尖点：虚线曲线就是推开后的曲线，它从尖点前方经过。另一条曲线以一定角度穿过锥面，稍微推开后它仍然穿过锥面。
:::

图中只画出了对称矩阵。所有$2 \times 2$矩阵构成一个$4$维空间。其中秩为$1$的矩阵构成$3$维子集，零矩阵的余维数为$4$。

::: proposition prop:trnv-rank (秩为 i 的矩阵) {lean="none: Mathlib has no statement that the matrices of a given rank form a manifold"}
设$0 \leq i \leq \min(m, n)$。秩为$i$的$n \times m$矩阵在$\mathbb{R}^{nm}$中构成余维数为$(m - i)(n - i)$的子流形。满足$\operatorname{rank} L = i$的 1 阶喷流$(x, y, L)$在$J^1(M, N)$中构成子流形$L_i(M, N)$，其余维数相同。
:::

::: proof
设$A_0$的秩为$i$。经过行和列的置换后，其左上角的$i \times i$块可逆。对于$A_0$附近的$A$，将$A$分块，其中$P$的大小为$i \times i$。下面的第一个矩阵可逆，因此$A$的秩与下面乘积的秩相同
$$ \begin{pmatrix} I & 0 \\ -RP^{-1} & I \end{pmatrix} \begin{pmatrix} P & Q \\ R & S \end{pmatrix} = \begin{pmatrix} P & Q \\ 0 & S - RP^{-1}Q \end{pmatrix} . $$ {#eq:trnv-block}
由于$P$可逆，秩为$i$当且仅当$S - RP^{-1}Q = 0$。到大小为$(n - i) \times (m - i)$的矩阵的映射$A \mapsto S - RP^{-1}Q$是浸没，因为$S$可以自由改变。因此结论由@thm:sie-regular-level-set得出。在坐标图中，对$(x, y, L)$的条件只取决于$L$的矩阵，而换坐标图时该矩阵乘以可逆矩阵。
:::

## 浸入与临界点

::: corollary cor:trnv-generic (浸入与一般位置的函数) {lean="none: Mathlib has no topology on the smooth maps between manifolds that sees derivatives"}
设$M$为无边界的$m$维紧致流形。

1. 若$n \geq 2m$，则浸入$M \to N$在$C^1$拓扑下是开集，并且在每种距离$d_q$下，每个光滑映射附近都存在浸入。
2. 在每个临界点处 Hessian 都可逆的函数$f \colon M \to \mathbb{R}$在$C^2$拓扑中是开集，并且在每个光滑函数的任意距离$d_q$内都存在这样的函数。这样的函数只有有限多个临界点。
:::

::: proof
1. 由@thm:trnv-stability可知该集合是开集。对$i = m - k$，其中$k \geq 1$，$L_i(M, N)$的余维数为$k(n - m + k) \geq k(m + k) \geq m + 1$。这大于$\dim M$。因此，满足对每个$i < m$都有$j^1 g \pitchfork L_i(M, N)$的映射$g$没有秩小于$m$的点。由@thm:trnv-jet可知，这样的映射在每一映射附近都存在。

2. 对$N = \mathbb{R}$，集合$L_0(M, \mathbb{R})$是闭集，余维数为$m$。在坐标图中，$j^1 f(x) \in L_0(M, \mathbb{R})$意味着$\nabla f(x) = \mathbf{0}$，而$j^1 f$在该处与$L_0(M, \mathbb{R})$横截当且仅当$x \mapsto \nabla f(x)$的导数为满射。该导数就是黑塞矩阵。因此这两个结论都是@thm:trnv-jet的特例。由@thm:trnv-preimage-boundary可知，临界点构成一个$0$维紧致子流形，它是有限点集。
:::

@sec:trnv-opening中的函数$f = xy$的黑塞矩阵的两行分别为$(0, 1)$和$(1, 0)$。因此$j^1 f \pitchfork L_0$，这就是它的临界点保持不变的原因。

当$m = 2$时，界$n \geq 2m$是精确的。映射$w(x, y) = (x, xy, y^2)$满足$m = 2$和$n = 3$。其导数的两列分别为$(1, y, 0)$和$(0, x, 2y)$，所以只在$\mathbf{0}$处秩为$1$。由@eq:trnv-block可得$S - RP^{-1}Q = (x, 2y)$，其导数可逆。所以$\mathbf{0}$处有$j^1 w \pitchfork L_1$，并且$w$附近每个映射都在$\mathbf{0}$附近有这样的点。

## 曲面：折痕与尖点

设$M$和$N$为曲面。$L_0(M, N)$的余维数为$4$，因此一般位置的映射没有秩为$0$的点。$L_1(M, N)$的余维数为$1$，所以秩为$1$的点在$M$中构成曲线$S(f)$。在曲线上的每一点$p$处，$\ker df_p$是一条直线，它可能与$S(f)$相切，也可能不相切。@fig:trnv-fold-cusp展示了这两种情形。

::: definition def:trnv-fold-cusp (折迭与尖点) {lean="none: a definition of this chapter; Mathlib has no singularity theory of smooth maps"}
设$f \colon M \to N$是两个曲面之间的光滑映射，设$p \in M$满足$\operatorname{rank} df_p = 1$和$j^1 f \pitchfork L_1(M, N)$，且$p$。在$p$附近，秩为$1$的点构成的集合$S(f)$是一条曲线。

- 如果$\ker df_p$不与$S(f)$相切，则$p$是一个**折点**。
- 若$\ker df_p$与$S(f)$相切，则限制$f|_{S(f)}$在$p$处的速度为$\mathbf{0}$。若它在$p$处的二阶导数不等于$\mathbf{0}$，则$p$是一个**尖点**。由于速度为$\mathbf{0}$，此条件与$S(f)$的参数选择以及$N$的坐标图选择都无关。
:::

$f$在$p$处导数非零的一个分量可作为坐标$x$，因此存在坐标图，其中$p = \mathbf{0}$，$f(x, y) = (x, g(x, y))$，$g(\mathbf{0}) = 0$。在这些坐标图里，定义就是对$g$在$\mathbf{0}$处提出的条件。集合$S(f)$为$\{ g_y = 0 \}$，核是$y$方向，横截性是指$g_{xy}$和$g_{yy}$不同时等于$0$。在折点处有$g_{yy} \neq 0$。若$g_{yy} = 0$，则$S(f)$是一条曲线$x = x(y)$，满足$x'(0) = 0$和$x''(0) = -g_{yyy}/g_{xy}$。$f|_{S(f)}$的二阶导数为$x''(0) \cdot (1, g_x)$。因此，$p$是尖点，当且仅当$g_y = g_{yy} = 0$、$g_{xy} \neq 0$和$g_{yyy} \neq 0$。

::: figure fig:trnv-fold-cusp {fig=g9-trnv-fold-cusp width=1.0}
一般位置下曲面间映射的两种奇点。（a）折点：曲面$Y = y^2$及其沿$y$方向的投影。像中曲线上方的点有两个原像，下方的点没有原像。（b）映射$f(x, y) = (x, y^3 - xy)$的曲线$S(f)$。（c）$S(f)$的像，以及两侧的原像个数。
:::

::: example ex:trnv-cusp (尖点)
设$f(x, y) = (x, y^3 - xy)$，如图@fig:trnv-fold-cusp(b)和(c)所示。则$g_y = 3y^2 - x$，所以$S(f)$是抛物线$x = 3y^2$。我们有$g_{yy} = 6y$、$g_{xy} = -1$和$g_{yyy} = 6$。由于$g_{xy} \neq 0$，$j^1 f$在$S(f)$的每一点处都与秩为$1$的射流集合横截。所以$\mathbf{0}$是尖点，而$S(f)$上的其他点都是折点。在$S(f)$上，映射为$y \mapsto (3y^2, -2y^3)$，其像是带尖点的曲线$4X^3 = 27Y^2$。$(X, Y)$的原像是方程$y^3 - Xy - Y$的根：当$4X^3 > 27Y^2$时有三个根，当$4X^3 < 27Y^2$时有一个根。
:::

折叠和尖点就够了吗？称光滑映射$f$是稳定的，如果$C^\infty$拓扑中靠近$f$的每个映射都可以写成$\psi \circ f \circ \varphi$的形式，其中$\varphi$是$M$的微分同胚，$\psi$是$N$的微分同胚。

::: theorem thm:trnv-whitney-surfaces (惠特尼关于曲面映射的定理) {lean="none: Mathlib has no singularity theory of smooth maps"}
设$M$和$N$为无边界的曲面，$M$为紧致的。

1. 在$C^\infty$拓扑下，若映射$M \to N$中秩小于$2$的点都是折点或尖点，则这样的映射构成一个开且稠密的集合。
2. 在折点附近，存在坐标使得映射为$(x, y^2)$。在尖点附近，存在坐标使得它为$(x, y^3 - xy)$。
3. 每一条稳定映射$M \to N$的秩小于$2$的点仅包含折点和拐点。
:::

*陈述1*只在此处引用。惠特尼对平面映射证明了它 [@whitney1955]，而 [@golubitsky1973, 第VI章] 讨论了曲面情形。

*陈述2中的折点形式*证明很短。取$f(x, y) = (x, g(x, y))$如上，其中$g_y = 0$和$g_{yy} \neq 0$在$\mathbf{0}$处成立。由隐函数定理，$g_y = 0$在$\mathbf{0}$附近的解是满足$y = y_0(x)$的点，其中$y_0$是光滑函数。令$a(x) = g(x, y_0(x))$。对$y_0(x)$这一点在$y$中应用泰勒公式，得到
$$ g(x, y) = a(x) \pm (y - y_0(x))^2 \, k(x, y) $$
其中有光滑的$k > 0$，并用到$g_{yy}(\mathbf{0})$的符号。在源中取坐标$x' = x$和$y' = (y - y_0(x)) \sqrt{k(x, y)}$，使$\partial y'/\partial y > 0$在$\mathbf{0}$处成立。在靶中取$X' = X$和$Y' = \pm(Y - a(X))$，符号相同。则$f$是映射$(x', y'^2)$。

*陈述2中的尖点形式*可由一个关于除法的定理推出，该定理由@exr:trnv-cusp-form中的计算给出。

*陈述3*由陈述1推出。稳定的$f$是$\psi \circ g \circ \varphi$的形式，其中映射$g$附近只有折点和尖点，而微分同胚保持这些点不变。

::: check chk:trnv-generic
1. 秩为$1$的$3 \times 3$矩阵，余维数是多少？处于一般位置的映射$M^3 \to N^3$有秩为$1$的点吗？
2. 对$(x, y^2 + xy)$、$(x, y^4 + xy)$和$(x, y^3)$，$\mathbf{0}$是折点、尖点，还是都不是？
3. 单位球面投影到$(x, y)$平面，在赤道处的秩为$1$。这些点是什么类型的点？
:::
