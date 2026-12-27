---
title: 基变换
---

同一个映射可以有许多矩阵，每选一组基就有一个。其中一些矩阵比其他矩阵简单得多，如@fig:two-bases-one-map所示。映射$A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$把标准基的两个坐标混在一起。在基$(1, 1)$、$(1, -1)$下，它只拉伸每个基向量，矩阵是对角矩阵。本节研究基改变时矩阵如何变化。第八章再寻找使矩阵最简单的基。

::: figure fig:two-bases-one-map {fig=a1-two-bases-one-map width=0.95}
同一个映射在两组基下。（a）在标准基下，$A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$把单位正方形映成一个倾斜的平行四边形。（b）在基$\mathbf{v}_1 = (1, 1)$、$\mathbf{v}_2 = (1, -1)$下，同一映射把$\mathbf{v}_1$拉伸3倍，保持$\mathbf{v}_2$不变，所以由$\mathbf{v}_1$、$\mathbf{v}_2$张成的平行四边形映成由$3\mathbf{v}_1$、$\mathbf{v}_2$张成的平行四边形。它在这组基下的矩阵是$\begin{bmatrix} 3 & 0 \\ 0 & 1 \end{bmatrix}$。
:::

## 基变换矩阵

设$\mathcal{B} = (\mathbf{v}_1, \dots, \mathbf{v}_n)$和$\mathcal{B}' = (\mathbf{v}'_1, \dots, \mathbf{v}'_n)$是$V$的两个基。我们称$\mathcal{B}$为旧基，称$\mathcal{B}'$为新基。

::: definition def:change-of-basis-matrix (基变换矩阵)
从$\mathcal{B}$到$\mathcal{B}'$的**基变换矩阵**是$n \times n$矩阵$P$，其第$j$列为$[\mathbf{v}'_j]_{\mathcal{B}}$，也就是新基向量$\mathbf{v}'_j$在旧基下的坐标。
:::

$P$的各列描述了新基在旧基下的坐标。与@def:matrix-of-map比较，$P$是恒等映射$I \colon V \to V$的矩阵，其中定义域取基$\mathcal{B}'$，目标空间取基$\mathcal{B}$：$P = [I]_{\mathcal{B}\mathcal{B}'}$。这样看，它的性质立刻可得。

::: proposition prop:change-of-coordinates (坐标变换)
设$P$为从$\mathcal{B}$到$\mathcal{B}'$的基变换矩阵。对$V$中的每个$\mathbf{v}$，
$$ [\mathbf{v}]_{\mathcal{B}} = P\,[\mathbf{v}]_{\mathcal{B}'} . $$ {#eq:change-of-coordinates}
矩阵$P$可逆，且$P^{-1}$是从$\mathcal{B}'$到$\mathcal{B}$的基变换矩阵。因此$[\mathbf{v}]_{\mathcal{B}'} = P^{-1}[\mathbf{v}]_{\mathcal{B}}$。
:::

::: proof
在恒等映射上使用@eq:matrix-coordinates，得到$[\mathbf{v}]_{\mathcal{B}} = [I]_{\mathcal{B}\mathcal{B}'}[\mathbf{v}]_{\mathcal{B}'}$，即@eq:change-of-coordinates。设$Q = [I]_{\mathcal{B}'\mathcal{B}}$为反方向的基变换矩阵。由@thm:composition-matrix，$PQ = [I \circ I]_{\mathcal{B}\mathcal{B}} = [I]_{\mathcal{B}}$。其第$j$列是$[\mathbf{v}_j]_{\mathcal{B}} = \mathbf{e}_j$，所以$PQ$是单位矩阵。由@thm:one-sided-inverse，$P$可逆，且$P^{-1} = Q$。
:::

公式的方向很容易弄错。矩阵$P$由用旧基表示的新向量构成，它将新坐标转换为旧坐标。要从旧坐标转换到新坐标，需要矩阵$P^{-1}$。

在$\mathbb{R}^n$中，以标准基为旧基时，向量的坐标就是它的分量，因此$P$的列是新基向量本身。那么@eq:change-of-coordinates就是$\mathbf{x} = P[\mathbf{x}]_{\mathcal{B}'}$，即第五章的公式@eq:coordinates-inverse。

## 算子在两组基下的矩阵

现在设$T \colon V \to V$为一个算子。它在旧基下的矩阵是$A = [T]_{\mathcal{B}}$，在新基下的矩阵是$A' = [T]_{\mathcal{B}'}$。

::: theorem thm:change-of-basis (基变换)
设$P$为从$\mathcal{B}$到$\mathcal{B}'$的基变换矩阵，设$T$是$V$上的算子。则
$$ [T]_{\mathcal{B}'} = P^{-1}\,[T]_{\mathcal{B}}\,P . $$ {#eq:change-of-basis}
:::

::: proof
写出$T = I \circ T \circ I$，并依次取基$\mathcal{B}'$、$\mathcal{B}$、$\mathcal{B}$、$\mathcal{B}'$。由@thm:composition-matrix，
$$ [T]_{\mathcal{B}'\mathcal{B}'} = [I]_{\mathcal{B}'\mathcal{B}}\,[T]_{\mathcal{B}\mathcal{B}}\,[I]_{\mathcal{B}\mathcal{B}'} = P^{-1}\,[T]_{\mathcal{B}}\,P , $$
因为由@prop:change-of-coordinates可知，$[I]_{\mathcal{B}\mathcal{B}'} = P$，且$[I]_{\mathcal{B}'\mathcal{B}} = P^{-1}$。
:::

从右往左读@eq:change-of-basis，它就是作用在坐标向量$[\mathbf{v}]_{\mathcal{B}'}$上的步骤。首先，$P$把新坐标变为旧坐标。然后，$A$在旧坐标下作用$T$。最后，$P^{-1}$把结果变回新坐标。@fig:similarity-diagram把这些步骤画成绕正方形的两条路径。两条路径都得到$[T\mathbf{v}]_{\mathcal{B}'}$。

::: figure fig:similarity-diagram {fig=a1-similarity-diagram width=0.7}
从$[\mathbf{v}]_{\mathcal{B}'}$到$[T\mathbf{v}]_{\mathcal{B}'}$的两条路径。沿底边，新矩阵$A' = [T]_{\mathcal{B}'}$一步作用。另一条路径先用$P$向上变到旧坐标，再用$A = [T]_{\mathcal{B}}$横向作用，最后用$P^{-1}$向下变回。两条路径结果相同，所以$A' = P^{-1}AP$。
:::

::: example ex:diagonal-basis (对角矩阵)
考虑$\mathbb{R}^2$上的$A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$和新基$\mathbf{v}_1 = (1, 1)$、$\mathbf{v}_2 = (1, -1)$。则
$$ P = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}, \qquad P^{-1} = \frac12\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}, \qquad P^{-1}AP = \frac12\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}\begin{bmatrix} 3 & 1 \\ 3 & -1 \end{bmatrix} = \begin{bmatrix} 3 & 0 \\ 0 & 1 \end{bmatrix} . $$
中间的乘积$AP$的第1列和第2列分别是$A\mathbf{v}_1 = 3\mathbf{v}_1$和$A\mathbf{v}_2 = \mathbf{v}_2$。这就是数字形式的@fig:two-bases-one-map。
:::

这个定理常反过来用：映射在适合它的基下容易描述，再由@eq:change-of-basis得到它的标准矩阵$A = PA'P^{-1}$。

::: example ex:reflection-matrix (反射)
求平面关于直线$y = 2x$的反射$T$的标准矩阵。取沿直线的$\mathbf{u}_1 = (1, 2)$和垂直于直线的$\mathbf{u}_2 = (-2, 1)$为基，有$T\mathbf{u}_1 = \mathbf{u}_1$和$T\mathbf{u}_2 = -\mathbf{u}_2$。所以$[T]_{\mathcal{B}'}$是对角矩阵，对角元为$1$和$-1$。取$P = \begin{bmatrix} 1 & -2 \\ 2 & 1 \end{bmatrix}$和$P^{-1} = \frac15\begin{bmatrix} 1 & 2 \\ -2 & 1 \end{bmatrix}$，得
$$ A = P\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}P^{-1} = \begin{bmatrix} 1 & 2 \\ 2 & -1 \end{bmatrix}\cdot\frac15\begin{bmatrix} 1 & 2 \\ -2 & 1 \end{bmatrix} = \frac15\begin{bmatrix} -3 & 4 \\ 4 & 3 \end{bmatrix} . $$
作为检验，$A(1, 2) = \frac15(5, 10) = (1, 2)$；而$A^2 = I$，这正是反射两次应有的结果。
:::

对于两个空间之间的映射$T \colon V \to W$，每个空间有自己的基变换。若$P$改变$V$的基，$Q$改变$W$的基，同样的证明给出$[T]_{\mathcal{C}'\mathcal{B}'} = Q^{-1}\,[T]_{\mathcal{C}\mathcal{B}}\,P$。两个基可以自由选择，所以秩为$r$的线性映射都有一个矩阵，对角线上有$r$个1，其余位置都是0，如@exr:rank-normal-form所示。算子更难，因为同一个基要同时用在两边。

## 相似矩阵

同一个算子在不同基下的矩阵之间通过@eq:change-of-basis关联。这个关系有一个名称。

::: definition def:similar (相似矩阵)
两个$n \times n$矩阵$A$和$B$是**相似**的，如果存在一个可逆$n \times n$矩阵$P$，使得$B = P^{-1}AP$。
:::

所以，同一个算子在两组基下的矩阵是相似的。反过来也成立：如果$B = P^{-1}AP$，那么由@thm:invertible-matrix，$P$的各列是$\mathbb{R}^n$的一组基$\mathcal{B}'$，而$B$是$A$的映射在这组基下的矩阵。相似矩阵就是同一个算子的矩阵，只是从不同的基来看。

::: proposition prop:similar-equivalence (相似是等价关系)
每一个方阵都与自身相似。如果$A$相似于$B$，则$B$相似于$A$。如果$A$相似于$B$，且$B$相似于$C$，则$A$相似于$C$。
:::

::: proof
首先，$A = I^{-1}AI$。其次，如果$B = P^{-1}AP$，则$A = PBP^{-1} = (P^{-1})^{-1}B\,P^{-1}$，其中可逆矩阵为$P^{-1}$。第三，如果$B = P^{-1}AP$且$C = Q^{-1}BQ$，则$C = Q^{-1}P^{-1}APQ = (PQ)^{-1}A(PQ)$，且$PQ$可逆。
:::

由于算子的性质与基无关，因此它所有的矩阵都必须具有这一性质。下个命题找出两个这样的数。第七章通过其乘积法则引入行列式，第八章引入特征值。

::: proposition prop:similar-trace (相似性的不变量)
相似矩阵具有相同的迹和相同的秩。
:::

::: proof
设$B = P^{-1}AP$。由第3章的@exr:trace-ab，对$X$和$Y$这两个方阵，有$\operatorname{tr}(XY) = \operatorname{tr}(YX)$。取$X = P^{-1}A$和$Y = P$，得$\operatorname{tr} B = \operatorname{tr}(PP^{-1}A) = \operatorname{tr} A$。关于秩，$P$的映射是满射，所以向量$AP\mathbf{x}$取遍所有向量$A\mathbf{y}$，从而$\operatorname{im}(AP) = \operatorname{im} A$。$P^{-1}$的映射是单射。限制到子空间$\operatorname{im} A$上，它的核是$\{\mathbf{0}\}$，所以由@thm:rank-nullity-maps，它的像$\operatorname{im} B$的维数与$\operatorname{im} A$相同。
:::

所以，有限维空间上算子的迹是明确定义的：取它在任意一组基下矩阵的迹。秩也是如此；在任何情况下，秩都是$\dim \operatorname{im} T$。

::: pitfall pit:similar-invariants
迹相同、秩相同，并不能使两个矩阵相似。单位矩阵$I$和$N = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$的迹都是2，秩也都是2。但与$I$相似的矩阵只有$P^{-1}IP = I$本身，而$N \neq I$。所以$N$与$I$不相似。
:::

::: pitfall pit:direction-of-p
各本书对$P$的方向规定不同。在本书中，$P$的列是旧坐标系下的新基向量，且$[T]_{\mathcal{B}'} = P^{-1}[T]_{\mathcal{B}}P$。如果用$P$与旧向量在新坐标下的表示相乘，就会得到$P[T]_{\mathcal{B}}P^{-1}$。使用其他来源的公式前，先检查其中一列。
:::

本书的Lean库以列的形式定义基变换矩阵，并证明它等于Mathlib中的`Basis.toMatrix`。基变换定理则由Mathlib中的`basis_toMatrix_mul_linearMap_toMatrix_mul_basis_toMatrix`推出。该库还直接从相似矩阵的定义证明了@prop:similar-equivalence和@prop:similar-trace。

::: lean thm:change-of-basis
:::

::: check chk:change-of-basis
1. 求从标准基$\mathbb{R}^2$到基$(2, 1)$、$(1, 1)$的基变换矩阵，并求向量$(3, 4)$在新基下的坐标。
2. 算子$T$在标准基下的矩阵为$\begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}$。求其在基$(1, 0)$、$(1, 1)$下的矩阵。
3. $\begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$和$\begin{bmatrix} 1 & 0 \\ 0 & 3 \end{bmatrix}$可以相似吗？
:::
