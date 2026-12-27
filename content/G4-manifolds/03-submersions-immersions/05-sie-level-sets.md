---
title: 正则值与水平集
---

N2 证明了：光滑映射在$\mathbb{R}^m$上的水平集$\mathbf{G} = \mathbf{c}$在每个正则点附近都是光滑曲面（@def:regular-value，@prop:tangent-space-kernel）。本节对流形之间的光滑映射证明同样的结论：水平集是嵌入子流形。这是例子主要来源：球面、正交群和特殊线性群都可由它几句话得到。

## 临界点与正则值

::: definition def:sie-critical-point (临界点与临界值)
设$F \colon M \to N$是光滑映射。点$p \in M$称为光滑映射$F$的**临界点**，当$dF_p \colon T_pM \to T_{F(p)}N$不满射时；称为$F$的正则点，当$dF_p$满射时。点$c \in N$称为光滑映射$F$的**临界值**，当水平集$F^{-1}(c)$包含临界点时。
:::

::: lean def:sie-critical-point
:::

::: definition def:sie-regular-value (正则值)
一个点$c \in N$是光滑映射$F \colon M \to N$的**正则值**，当且仅当$F^{-1}(c)$中的每一个点都是$F$的正则点。正则值的水平集$F^{-1}(c)$称为**正则水平集**。
:::

::: lean def:sie-regular-value
:::

所以$F$是淹没当且仅当$M$中每点都是正则点。若点$c$不在像$F(M)$中，则它是正则值，因为$F^{-1}(c) = \varnothing$上的条件为空。若$\dim M < \dim N$，则没有$dF_p$是满射，所以$M$中每点都是临界点，正则值是$F(M)$之外的点。对函数$f \colon M \to \mathbb{R}$，点$p$是临界点当且仅当$df_p = 0$，因为到$\mathbb{R}$的线性映射只在其为零时不是满射。在@ex:sie-torus-height的环面上，高度函数有四个临界点，其临界值为$3, 1, -1, -3$。

## 正则水平集定理

::: theorem thm:sie-regular-level-set (正则水平集) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
设$F \colon M \to N$是光滑映射，$m = \dim M$，$n = \dim N$。设$c \in N$是$F$的正则值，且满足$F^{-1}(c) \ne \varnothing$。那么$S = F^{-1}(c)$是$M$的闭嵌入子流形，维数为$m - n$，且对每个$p \in S$
$$ T_pS = \ker dF_p . $$ {#eq:sie-kernel}
:::

::: proof
集合$S$是闭集，因为它是连续映射下一点的原像。

设$W$是$F$的正则点集，其中$F$的秩为$n$。它是开集：由@prop:sie-rank-semicontinuous，在每一点$W$附近秩至少为$n$，且至多为$n$。所以$F|_W$是淹没，且$S \subseteq W$。设$p \in S$。由@cor:sie-local-forms，在$p$处有坐标图$(U, \varphi)$，在$c$处有坐标图$(V, \psi)$，且$U \subseteq W$，$F(U) \subseteq V$，其中$\psi \circ F \circ \varphi^{-1}(x^1, \dots, x^m) = (x^1, \dots, x^n)$。在从$\psi$减去常数$\psi(c)$，并从$\varphi$减去点$(\psi(c), \mathbf{0})$后，可以取$\psi(c) = \mathbf{0}$。于是
$$ \varphi(U \cap S) = \{ \mathbf{x} \in \varphi(U) : x^1 = \dots = x^n = 0 \} . $$
将前$n$个坐标移到末尾后，这成为$S$的维数为$m - n$的切片坐标图。由@thm:sie-slice-chart，$S$是维数为$m - n$的嵌入子流形。

映射$F \circ \iota \colon S \to N$是常数，因此根据链式法则$dF_p \circ d\iota_p = 0$，以及$T_pS \subseteq \ker dF_p$。映射$dF_p$是满射$T_cN$，维数为$n$，所以其核的维数为$m - n = \dim T_pS$。因此两个空间相等。
:::

证明只用到$S$附近的正则点。因此，若把$F^{-1}(c)$换成一个开集的交集，且该开集中水平集上的每点都是正则点，结论仍成立。

球面是第一个例子。函数$f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2$在$\mathbb{R}^{n+1}$上的微分为$df_{\mathbf{x}}(\mathbf{v}) = 2\, \mathbf{x} \cdot \mathbf{v}$，对$\mathbf{x} \ne \mathbf{0}$而言，它满射到$\mathbb{R}$。所以$1$是正则值，$S^n = f^{-1}(1)$是$n$维的闭嵌入子流形，且$T_{\mathbf{p}} S^n = \mathbf{p}^\perp$。由@thm:sie-slice-chart，这样的结构只有一个，所以它就是@thm:smf-sphere的结构，这一点@sec:sie-submanifolds用图表也展示过。

## 一个圆锥体

设$g(x, y, z) = x^2 + y^2 - z^2$在$\mathbb{R}^3$上。其微分的矩阵为$(2x, 2y, -2z)$，仅在原点处为零。因此唯一的临界点是$\mathbf{0}$，唯一的临界值是$g(\mathbf{0}) = 0$。@fig:sie-level-sets画出了三个等值线。

::: figure fig:sie-level-sets {fig=g4-sie-level-sets width=1.0}
$g(x, y, z) = x^2 + y^2 - z^2$的水平集。（a）正则水平集$g = 1$，一个单叶双曲面。（b）正则水平集$g = -1$，一个双叶双曲面。（c）临界值的水平集$g = 0$，一个双锥面，其顶点位于临界点处。
:::

对于$c \ne 0$，水平集$g^{-1}(c)$是一个嵌入表面，由@thm:sie-regular-level-set可知。锥$C = g^{-1}(0)$在$\mathbf{0}$附近不是任何维度的嵌入子流形。假设它是维度为$k$的嵌入子流形。对每个角度$u$，直线$t \mapsto t(\cos u, \sin u, 1)$是$\mathbb{R}^3$中的一个光滑曲线，其值域在$C$内。由@prop:sie-tangent-subspace可知，其速度向量$(\cos u, \sin u, 1)$位于$T_{\mathbf{0}}C$中。这些向量张成$\mathbb{R}^3$，因此$k = 3$。维度为$0$的嵌入子流形是开集，因为在切片坐标系中它占据整个坐标域。但$C$不包含任何开球。所以$C$不是嵌入子流形。

该定理给出的是充分条件，而非必要条件。函数$h(x, y) = y^2$在$\mathbb{R}^2$上具有临界值$0$，且$h^{-1}(0)$上的每一点都是临界点，但$h^{-1}(0)$是$x$轴，是一个嵌入子流形。

## 矩阵群

设$M(n, \mathbb{R})$为实$n \times n$矩阵空间，是维数为$n^2$的向量空间，$\mathrm{Sym}(n)$是对称矩阵的子空间，维数为$n(n+1)/2$。正交群$O(n)$是满足$A^{\mathsf{T}} A = I$的矩阵$A$的集合。

::: proposition prop:sie-orthogonal-group (正交群) {lean="none: the proof needs the theorem on regular level sets, which this library has not stated yet"}
正交群$O(n)$是$M(n, \mathbb{R})$中的一个紧致嵌入流形，维度为$n(n-1)/2$。其在$I$处的切空间是反对称矩阵空间，即$T_I O(n) = \{ B : B^{\mathsf{T}} = -B \}$。
:::

::: proof
设 $F \colon M(n, \mathbb{R}) \to \mathrm{Sym}(n)$, $F(A) = A^{\mathsf{T}} A$。其值具有对称性，且 $O(n) = F^{-1}(I)$。对于矩阵 $B$，
$$ dF_A(B) = \frac{d}{dt}\Big|_{t=0} (A + tB)^{\mathsf{T}} (A + tB) = B^{\mathsf{T}} A + A^{\mathsf{T}} B . $$
设$A \in O(n)$和$C \in \mathrm{Sym}(n)$，并令$B = AC/2$。则$B^{\mathsf{T}} A + A^{\mathsf{T}} B = C^{\mathsf{T}} A^{\mathsf{T}} A/2 + A^{\mathsf{T}} A C/2 = C$。因此$dF_A$是满射的，且$I$是$F$的正则值。由@thm:sie-regular-level-set知，$O(n)$是维度为$n^2 - n(n+1)/2 = n(n-1)/2$的闭合嵌入子流形，且$T_I O(n) = \ker dF_I = \{ B : B^{\mathsf{T}} + B = 0 \}$。矩阵$A \in O(n)$的列是单位向量，所以$A$的元素属于$[-1, 1]$，且$O(n)$有界。在$\mathbb{R}^{n^2}$中闭合且有界，故其为紧集。
:::

对于$n = 2$，维数是$1$。$O(2)$的矩阵是旋转$\begin{pmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{pmatrix}$和反射$\begin{pmatrix} \cos t & \sin t \\ \sin t & -\cos t \end{pmatrix}$，两个圆。在$I$处曲线旋转的切向量是$\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$，一个反对称矩阵。@fig:sie-orthogonal画出它们。

::: figure fig:sie-orthogonal {fig=g4-sie-orthogonal width=1.0}
正交群 $O(2)$。（a）在 $A \mapsto (a_{11}, a_{21}, \det A)$ 作用下的像：旋转构成高度为 $1$ 的圆，反射构成高度为 $-1$ 的圆，单位元为 $I$ 及其斜向切向量。（b）一个 $O(2)$ 矩阵的第一列为单位向量 $\mathbf{a}_1$，第二列是与之正交的两个单位向量之一。
:::

矩阵$O(n)$的行列式是$\pm 1$。因此，特殊正交群$SO(n) = \{ A \in O(n) : \det A = 1 \}$在$O(n)$中是开集且闭集，并且它是$M(n, \mathbb{R})$的一个嵌入子流形，其在$I$处的切空间相同。

::: proposition prop:sie-so3 (旋转群上的两个结构一致) {lean="none: the statement uses the Cayley atlas of the rotation group, which this library has not defined yet"}
由@thm:smf-so3中的凯莱图给出的$SO(3)$的光滑结构，是$M(3, \mathbb{R}) = \mathbb{R}^9$中一个嵌入子流形的结构。因此，它与@prop:sie-orthogonal-group中的结构一致，维度为$3$。
:::

::: proof
Cayley 图的逆，$\mathbf{w} \mapsto (I - \hat{\mathbf{w}})(I + \hat{\mathbf{w}})^{-1}$，光滑地映入$\mathbb{R}^9$。该图本身，$A \mapsto (I - A)(I + A)^{-1}$后接从斜矩阵到$\mathbb{R}^3$的映射，是定义在$M(3, \mathbb{R})$的开集$\{ \det(I + A) \ne 0 \}$上的光滑映射的限制。同样的结论也适用于图表$c_B(A) = c(B^{-1}A)$。因此，Cayley 图满足@prop:tgt-level-set的条件，且在每个$A$处，$d\iota_A$是一一对应的。第一章中的拓扑是子空间拓扑，因此包含映射是一个光滑嵌入。由@thm:sie-slice-chart中的唯一性可知，这两种结构是相等的。
:::

特殊线性群$SL(n, \mathbb{R}) = \{ A : \det A = 1 \}$是另一个规则的水平集。函数$\det$是次数为$n$的齐次函数，因此$\det\big( (1 + t)A \big) = (1 + t)^n \det A$，且$d\det_A(A) = n \det A$。在$\det A = 1$处，它等于$n \ne 0$，所以$d\det_A$是满射到$\mathbb{R}$。因此$SL(n, \mathbb{R})$是维度为$n^2 - 1$的闭合嵌入子流形。展开式$\det(I + tB) = 1 + t \operatorname{tr} B + O(t^2)$给出$d\det_I(B) = \operatorname{tr} B$，所以$T_I SL(n, \mathbb{R})$是迹为$0$的矩阵空间。

同样的方法适用于保持上方锥面形式$x^2 + y^2 - z^2$的群。设$J = \operatorname{diag}(1, 1, -1)$和$O(2, 1) = \{ A \in M(3, \mathbb{R}) : A^{\mathsf{T}} J A = J \}$。

::: proposition prop:sie-lorentz (一个圆锥的组) {lean="none: the proof needs the theorem on regular level sets, which this library has not stated yet"}
群 $O(2, 1)$是$M(3, \mathbb{R})$中一个闭合嵌入子流形，维度为$3$，且不紧致。集合$O^+(2, 1)$包含所有具有$a_{33} \ge 1$的矩阵，在$O(2, 1)$中既是开集也是闭集。
:::

::: proof
设$F(A) = A^{\mathsf{T}} J A$，由$M(3, \mathbb{R})$到$\mathrm{Sym}(3)$。则$dF_A(B) = B^{\mathsf{T}} J A + A^{\mathsf{T}} J B$。对于$A \in O(2, 1)$和$C \in \mathrm{Sym}(3)$，设$B = AJC/2$。以$J^2 = I$和$A^{\mathsf{T}} J A = J$为条件，
$$ B^{\mathsf{T}} J A + A^{\mathsf{T}} J B = \tfrac12 C J A^{\mathsf{T}} J A + \tfrac12 A^{\mathsf{T}} J A J C = \tfrac12 C J^2 + \tfrac12 J^2 C = C . $$
所以$J$是$F$的一个正则值，且$O(2, 1) = F^{-1}(J)$的维数为$9 - 6 = 3$。它在$I$处的切空间是$dF_I$的核，即矩阵空间$B$，其中满足$B^{\mathsf{T}} J + J B = 0$。这些矩阵
$$ \begin{pmatrix} \cosh s & 0 & \sinh s \\ 0 & 1 & 0 \\ \sinh s & 0 & \cosh s \end{pmatrix} $$
位于 $O(2, 1)$ 对所有 $s$ 成立，因此该群不是有界的。$A \in O(2, 1)$ 的第三列满足 $a_{13}^2 + a_{23}^2 - a_{33}^2 = -1$，所以 $a_{33}^2 \ge 1$。因此 $O(2, 1)$ 是两个不相交的闭集 $\{ a_{33} \ge 1 \}$ 和 $\{ a_{33} \le -1 \}$ 的并集，且这两个闭集在 $O(2, 1)$ 中各自都是开集。
:::

$O(2, 1)$的矩阵把@fig:sie-level-sets的每个水平集$g = c$都映到自身，而$O^+(2, 1)$保持$g = -1$的每一片不动。这个群保持$\mathbb{R}^3$上的形式$x^2 + y^2 - z^2$，G2 把它作为该形式的洛伦兹群来研究。

## 计算秩

电脑从雅可比矩阵的坐标图中计算$dF_p$的秩。在浮点运算中，矩阵的秩不是一个明确定义的整数，因为舍入会使一个秩为$1$的矩阵变为秩为$2$的矩阵。奇异值衡量矩阵与每个较小秩的矩阵之间的距离，因此我们统计超过容差的奇异值。

::: algorithm alg:sie-rank (光滑映射的数值秩)
一个光滑映射在坐标下的表达式$F$，一个点$\mathbf{x}$，一个步长$h$和一个容差$\tau$。

1. 用中心差分法计算函数$F$在点$\mathbf{x}$处的雅可比矩阵$A$，如同@alg:tgt-pushforward所示。
2. 用循环雅可比方法计算$A^{\mathsf{T}} A$的特征值，再取其平方根$\sigma_1 \ge \sigma_2 \ge \dots \ge 0$，得到$A$的奇异值。
3. 数一数$\sigma_i$和$\sigma_i > \tau \max(\sigma_1, 1)$。

计数，$F$在$\mathbf{x}$中的数值排名。
:::

```go file=examples/G4/rank/rank.go region=rank
// Rank returns the numerical rank of a: the number of its singular values above tol times the larger of 1 and the
// largest singular value.
func Rank(a [][]float64, tol float64) int {
    sv := SingularValues(a)
    r := 0
    for _, s := range sv {
        if s > tol*math.Max(sv[0], 1) {
            r++
        }
    }
    return r
}

// RankAt returns the numerical rank of the Jacobian matrix of f at x, by central differences with the step h.
func RankAt(f tangent.Map, x []float64, h, tol float64) int {
    return Rank(tangent.Jacobian(f, x, h), tol)
}
```

测试检查@chk:sie-rank的映射$(x, y) \mapsto (x^2, y)$：在$(0.5, 1)$处它的数值秩为$2$，在$(0, 1)$处为$1$。同一软件包中的函数`Critical`在角度的正方形上扫描网格，找出梯度最小的点，并用牛顿法加以细化。对于@ex:sie-torus-height的环面高度函数，它找到四个临界点$(\pm\pi/2, 0)$和$(\pm\pi/2, -\pi)$，其临界值为$-3, -1, 1, 3$。$(-3, 3)$中的每个其他值都是正则值，它在环面上的水平集是一个$1$维的紧致嵌入子流形。

::: check chk:sie-level-sets
1. $0$是$f(x, y) = x^2 - y^2$的正则值吗？$1$是吗？
2. $O(4)$的维度是什么？$SL(3, \mathbb{R})$的维度是什么？
3. 证明$T_{\mathbf{p}} S^2 = \mathbf{p}^\perp$由@eq:sie-kernel得出。
:::
