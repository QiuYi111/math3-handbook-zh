---
title: 嵌入子流形
---

流形的一个子集可以以两种方式本身成为流形。它可以带有一种光滑结构，使得包含映射是嵌入；也可以在适当的大流形坐标图中，看起来像$\mathbb{R}^m$的一块平坦切片$\mathbb{R}^k \times 0$。本节的主要定理说明，这两种看法是一致的，并且这种光滑结构是唯一的。

## 切片图

设$M$是维数为$m$的流形，设$0 \le k \le m$。记$\pi \colon \mathbb{R}^m \to \mathbb{R}^k$为到前$k$个坐标的投影，记$\mathbb{R}^k \times 0$为最后$m - k$个坐标均为$0$的点的集合。

::: definition def:sie-slice-chart (切片图)
设$S \subseteq M$。$S$的**切片图**是$M$的一个坐标图$(U, \varphi)$，其维数为$k$，并满足
$$ \varphi(U \cap S) = \varphi(U) \cap (\mathbb{R}^k \times 0) . $$ {#eq:sie-slice}
:::

::: lean def:sie-slice-chart
:::

在切片图中，$S$是最后$m - k$个坐标为零的点的集合。单位圆$S^1 \subseteq \mathbb{R}^2$在平面去掉射线$\{(x, 0) : x \le 0\}$后，有一个切片图$\varphi(x, y) = (\theta, r - 1)$，其中$(r, \theta)$是极坐标，满足$-\pi < \theta < \pi$。该圆是集合$r - 1 = 0$。@fig:sie-slice画出了它。

::: figure fig:sie-slice {fig=g4-sie-slice width=1.0}
圆的切片图。（a）以$S^1$为中心的圆环上的极坐标网格，其中圆用粗线画出。（b）坐标图$\varphi = (\theta, r - 1)$把它映成一个矩形，把圆映成轴$r - 1 = 0$上的线段。
:::

::: definition def:sie-embedded-submanifold (嵌入子流形)
**嵌入子流形** 是 $M$ 中维数为 $k$ 的一个子集 $S \subseteq M$，配备子空间拓扑和维数为 $k$ 的光滑结构，使得包含映射 $\iota \colon S \to M$ 是一个光滑嵌入。它的余维数是 $m - k$。
:::

::: lean def:sie-embedded-submanifold
:::

其他书把这些叫做正则子流形。子空间拓扑是定义的一部分，所以包含映射自动是其像上的同胚；条件是$\iota$是浸入。

## 切片图定理

::: theorem thm:sie-slice-chart (切片图) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
设$M$为一个维度为$m$的流形，设$S \subseteq M$，且设$0 \le k \le m$。

1. 如果$S$是维数为$k$的嵌入子流形，那么$S$中的每个点都位于$S$的一个维数为$k$的切片图的定义域内。
2. 假设$S$中的每个点都位于一个维数为$k$的切片图的定义域内。那么$S$带有子空间拓扑，恰有一种光滑结构使它成为维数为$k$的嵌入子流形。这种光滑结构的坐标图包括各切片图$(U, \varphi)$所对应的映射$\pi \circ \varphi|_{U \cap S}$。
:::

::: proof
*第一部分。* 设$p \in S$。包含映射$\iota$是浸入，所以由@cor:sie-local-forms可知，存在$S$在$p$处的坐标图$(U_0, \varphi_0)$，以及$M$在$p$处的坐标图$(V, \psi)$，使得当$\mathbf{x} \in A = \varphi_0(U_0)$时，有$U_0 \subseteq V$和$\psi \circ \varphi_0^{-1}(\mathbf{x}) = (\mathbf{x}, \mathbf{0})$。由于$S$带有子空间拓扑，存在$M$的开集$W$，使$U_0 = W \cap S$。设$V' = V \cap W \cap \psi^{-1}(A \times \mathbb{R}^{m-k})$。点$q \in V' \cap S$属于$W \cap S = U_0$，所以$\psi(q) = (\varphi_0(q), \mathbf{0}) \in \mathbb{R}^k \times 0$。反之，若$(\mathbf{x}, \mathbf{0}) \in \psi(V')$，则$\mathbf{x} \in A$且$\psi^{-1}(\mathbf{x}, \mathbf{0}) = \varphi_0^{-1}(\mathbf{x}) \in S$。因此$(V', \psi|_{V'})$是切片图。

*第二部分，存在性。* 给$S$赋予子空间拓扑。它满足豪斯多夫条件且可数局部紧，因为$M$满足。对于一个切片坐标图$(U, \varphi)$，映射$\hat\varphi = \pi \circ \varphi|_{U \cap S}$是开集$U \cap S$到$S$的单射，其像集为$\hat{A} = \{ \mathbf{x} : (\mathbf{x}, \mathbf{0}) \in \varphi(U) \}$，该集合在$\mathbb{R}^k$中是开集。该映射是连续的，其逆映射$\mathbf{x} \mapsto \varphi^{-1}(\mathbf{x}, \mathbf{0})$也是连续的，因此它是同胚。对于两个切片坐标图，过渡映射是
$$ \hat\psi \circ \hat\varphi^{-1}(\mathbf{x}) = \pi \circ \psi \circ \varphi^{-1}(\mathbf{x}, \mathbf{0}) , $$
它是光滑映射的复合。所以映射$\hat\varphi$构成一个光滑图册，由@thm:smf-maximal-atlas可知，它包含在一个极大图册中。在坐标图$\hat\varphi$和$\varphi$中，包含映射的局部表示为$\mathbf{x} \mapsto (\mathbf{x}, \mathbf{0})$，秩为$k$。所以$\iota$是浸入，且是到其像上的同胚，因而是光滑嵌入。

*第 2 部分，唯一性。* 设$\mathcal{A}$是$S$上的一个光滑结构（赋予子空间拓扑），它使$\iota$成为一个$k$维嵌入。设$(U, \varphi)$是一张切片坐标卡。映射$\hat\varphi = \pi \circ \varphi \circ \iota$在$U \cap S$上是光滑的（对$\mathcal{A}$而言），因为它是光滑映射的复合。它在点$q$处的微分是$d\pi \circ d\varphi_q \circ d\iota_q$。这里$d\iota_q$是单射，$d\varphi_q$也是单射。$d(\varphi \circ \iota)_q$的像落在$\mathbb{R}^k \times 0$中，因为$\varphi \circ \iota$取值于$\mathbb{R}^k \times 0$，而$\pi$在那里是单射。因此$d\hat\varphi_q$是$k$维空间之间的同构。由反函数定理（@thm:tgt-inverse-function），$\hat\varphi$是局部微分同胚。它也是到$\hat{A}$上的同胚，所以它的逆是光滑的，从而$\hat\varphi$是$\mathcal{A}$的一张坐标卡。因此$\mathcal{A}$包含存在性部分的图册，两个极大图册相等。
:::

“嵌入子流形”是子集的性质，而非额外数据：一个子集至多具有一个结构。我们说子集$S$是嵌入子流形，当它具有切片坐标图，且使用唯一的结构。在此结构中，映射$G \colon P \to S$是光滑的，当且仅当$\iota \circ G$是映射到$M$的光滑映射，由下文@thm:sie-immersed-smooth可知。切片坐标图还表明$S$是局部闭集：在切片坐标图$(U, \varphi)$的定义域$U$中，它是集合$\varphi^{-1}(\mathbb{R}^k \times 0)$，该集合在$U$中是闭集。

## 例

嵌入的像就是基本例子。设$F \colon P \to M$为一个光滑嵌入。则$F(P)$是$M$的一个嵌入子流形，其维数与$P$相同，且$F$是$P$到$F(P)$的微分同胚。要看到这一点，通过同胚$F$将$P$的结构传输到$F(P)$。在此结构中，$F \colon P \to F(P)$是微分同胚，而$F(P)$的包含映射是$F$与微分同胚逆映射的复合，因此它是浸入且将其像作为目标的同胚。由@thm:sie-proper-embedding可知，$X(S^1 \times S^1) \subseteq \mathbb{R}^3$的环面是@sec:sie-embeddings的一个嵌入子流形。

::: proposition prop:sie-graph (图形是嵌入子流形) {lean="none: this library has not stated it yet"}
设$U \subseteq \mathbb{R}^m$是开集，$f \colon U \to \mathbb{R}^n$是光滑映射。图形$\Gamma(f) = \{ (\mathbf{x}, f(\mathbf{x})) : \mathbf{x} \in U \}$是$\mathbb{R}^{m+n}$中一个维数为$m$的嵌入子流形。
:::

::: proof
映射$\varphi(\mathbf{x}, \mathbf{y}) = (\mathbf{x}, \mathbf{y} - f(\mathbf{x}))$是$U \times \mathbb{R}^n$到自身的微分同胚，其逆映射为$(\mathbf{x}, \mathbf{z}) \mapsto (\mathbf{x}, \mathbf{z} + f(\mathbf{x}))$。它将$\Gamma(f)$映到$U \times \{\mathbf{0}\}$上。因此它是覆盖整个$\Gamma(f)$的切片坐标图，@thm:sie-slice-chart适用。
:::

图像$\hat\varphi$的坐标卡是投影$(\mathbf{x}, f(\mathbf{x})) \mapsto \mathbf{x}$，即@prop:smf-graph-charts的坐标卡。所以第 1 章的结构是唯一的嵌入结构。球面也是如此。$S^2$的上半球面$\{ z > 0 \}$是$\sqrt{1 - x^2 - y^2}$在开圆盘上的图像，所以$S^2$的每一点都有切片坐标卡，而@thm:smf-sphere的结构是嵌入结构。

开集是余维数为$0$的嵌入子流形，其切片坐标图是恒等坐标图。单点是维数为$0$的嵌入子流形，有一个以它为中心的坐标图。由@prop:sie-figure-eight得到的“8”字形$E$在任何结构下都不是维数为$1$的嵌入子流形。@exr:sie-eight-not-submanifold要求给出证明。

## 子流形的切空间

设$S \subseteq M$是嵌入子流形，且$p \in S$。微分$d\iota_p \colon T_pS \to T_pM$是单射，把$T_pS$与其像等同，它就是$T_pM$的维数为$k$的子空间。

::: proposition prop:sie-tangent-subspace (子流形的切空间) {lean="none: this library has not stated it yet"}
设$S \subseteq M$是维数为$k$的嵌入子流形，且$p \in S$。

1. 在$p$处的切片坐标卡$(U, \varphi) = (U, x^1, \dots, x^m)$中，子空间$T_pS$由$\partial/\partial x^1|_p, \dots, \partial/\partial x^k|_p$张成。
2. 向量$v \in T_pM$属于$T_pS$当且仅当存在光滑曲线$\gamma \colon (-\varepsilon, \varepsilon) \to M$，满足$\gamma(0) = p$、对所有$t$有$\gamma(t) \in S$，且$v = \gamma'(0)$。
:::

::: proof
*第一部分。* 在图表$\hat\varphi$和$\varphi$中，包含关系是$\mathbf{x} \mapsto (\mathbf{x}, \mathbf{0})$。由@prop:tgt-jacobian可知，$d\iota_p$将$\hat\varphi$的坐标向量$\partial/\partial \hat{x}^i|_p$映射到$\partial/\partial x^i|_p$，对$i \le k$成立。

*第二部分.* 若$\gamma$是取值于$S$的光滑曲线$M$，则对于小的$t$，点$\gamma(t)$位于$U \cap S$内，因此$\varphi \circ \gamma$的最后$m - k$个分量消失。由@def:tgt-velocity、$\gamma'(0) = \sum_i (x^i \circ \gamma)'(0) \, \partial/\partial x^i|_p$，以及含$i > k$的项消失，故$\gamma'(0) \in T_pS$由第一部分得出。反之，对于$v = \sum_{i \le k} a^i \, \partial/\partial x^i|_p$，曲线$\gamma(t) = \varphi^{-1}\big( \varphi(p) + t(a^1, \dots, a^k, 0, \dots, 0) \big)$由@eq:sie-slice知在小的$t$下取值于$S$，且$\gamma'(0) = v$。
:::

对于$S^2 \subseteq \mathbb{R}^3$，第二部分给出了@ex:tgt-sphere-velocities的切平面：球面上曲线在$p$处的速度向量是垂直于$p$的向量。@sec:sie-level-sets提供了第三种描述，即作为核。

::: check chk:sie-submanifolds
1. 在每个点处，给出$x$轴在$\mathbb{R}^2$上的切图。这些切图是$\hat\varphi$吗？
2. 闭半直线$\{ (x, 0) : x \ge 0 \}$是否是$\mathbb{R}^2$的嵌入子流形？
3. 设$S$为抛物线$y = x^2$。哪些在$(1, 1)$处的向量位于$T_{(1,1)}S$中？
:::
