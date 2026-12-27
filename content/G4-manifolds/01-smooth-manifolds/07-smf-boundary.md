---
title: 有边界的流形
---

闭合盘不是流形：其边界圆上的一个点没有邻域与$\mathbb{R}^2$的一个开集同胚。在边界点附近，它看起来像半平面的一段。第九章的斯托克斯定理需要这样的空间，因为它将区域上的积分与该区域边界的积分联系起来。

## 半空间

::: definition def:smf-half-space (闭上半空间)
**闭上半空间**的维度为$n \ge 1$是
$$ \mathbb{H}^n = \{ (x^1, \dots, x^n) \in \mathbb{R}^n : x^n \ge 0 \} , $$
带有子空间拓扑。它在$\mathbb{R}^n$中的内部是集合$x^n > 0$，其边界是超平面$x^n = 0$，我们记为$\partial \mathbb{H}^n$，并将其识别为$\mathbb{R}^{n-1}$。
:::

::: lean def:smf-half-space
:::

$\mathbb{H}^n$的开集是$O \cap \mathbb{H}^n$中$O$在$\mathbb{R}^n$内为开集的集合。这样的集合可能包含$\partial \mathbb{H}^n$的点，例如半圆盘$\{ \lVert \mathbf{x} \rVert < 1, x^n \ge 0 \}$。在此定义域上，映射在这些点需要有光滑性的含义，因为在这些点处无法放入一个小球。

一个从集合$A \subseteq \mathbb{R}^n$到$\mathbb{R}^k$的映射$F$是光滑的，当且仅当$A$中的每一点都有一个在$\mathbb{R}^n$内的开邻域$O$，以及一个与$F$在$O \cap A$上一致的光滑映射$\tilde F \colon O \to \mathbb{R}^k$。对于$\mathbb{R}^n$的一个开集$A$，这是通常的意义。对于定义在$\mathbb{H}^n$的一个开集上的映射，$\tilde F$在$\partial \mathbb{H}^n$点的偏导数是$F$从$\mathbb{H}^n$内部出发的差商的极限。因此，它们不依赖于扩展。

## 有边的图表

::: definition def:smf-manifold-with-boundary (有边的流形)
维数为 $n$ 的拓扑**带边流形**是一个豪斯多夫、第二可数的空间 $M$，它在局部看起来像 $\mathbb{H}^n$。也就是说，对 $M$ 的每个点，都有一个开邻域 $U$，连同从 $U$ 到 $\mathbb{H}^n$ 的某个开集上的同胚 $\varphi$。这样的对 $(U, \varphi)$ 是 $M$ 的一个坐标卡。 $M$ 的一个光滑图册是一族覆盖 $M$ 的坐标卡，其转移映射按上述意义是光滑的。带边光滑流形就是带有极大光滑图册的这种空间。
:::

::: lean def:smf-manifold-with-boundary
:::

每个$n$维流形上的点都有一个映射到$\mathbb{R}^n$中开球的坐标图，平移可将该球移到$\mathbb{H}^n$的开集$x^n > 0$中。因此，每个流形都是有边界的流形。@sec:smf-atlases的结果在相同的证明下仍然成立：每个光滑坐标图都恰好属于一个最大的坐标图族。

::: definition def:smf-boundary (边界与内部)
设 $M$ 是带边流形。若 $p$ 处有某个坐标卡把点 $p \in M$ 映到 $\mathbb{H}^n$ 的内部 $x^n > 0$，则称它是内点；若某个坐标卡把它映到 $\partial \mathbb{H}^n$，则称它是边界点。流形 $M$ 的**边界**是它的边界点组成的集合 $\partial M$。流形 $M$ 的**内部**是它的内点组成的集合 $\operatorname{Int} M$。
:::

::: lean def:smf-boundary
:::

这些说法不同于拓扑学中子集的边界和内部，后者依赖于子集所处的空间。开圆盘作为$\mathbb{R}^2$的子集，其拓扑边界是圆周。作为流形，它的边界为空，因为恒等映射就是映入$\mathbb{R}^2$的坐标图。对于闭圆盘$\bar D$，这两种定义给出相同的圆周，但原因需要证明：@ex:smf-closed-ball。

一个点能否既是内点又是边界点？如果可以，那么一张坐标图会把它映入$x^n > 0$，另一张坐标图会把它映入$\partial \mathbb{H}^n$。转移映射就将是$\mathbb{R}^n$的一个开集到$\mathbb{H}^n$中$\partial \mathbb{H}^n$上某点邻域的同胚。这是不可能的。对于光滑流形，第2章用反函数定理证明这一点；对于拓扑流形，G5用维数不变性的工具证明这一点。我们现在就使用这一结论。

::: theorem thm:smf-boundary-manifold (边界是一个流形) {lean="none: Mathlib has the interior and the boundary of a manifold, but not the smooth structure of the boundary"}
设$M$为光滑的带边$n$维流形，$n \ge 2$。则$M = \operatorname{Int} M \cup \partial M$，且为不相交并。内部$\operatorname{Int} M$在$M$中是开集，且是光滑的$n$维流形。边界$\partial M$在$M$中是闭集，且是无边界的$n - 1$维光滑流形，其坐标图如下：
$$ \big( U \cap \partial M, \ \varphi|_{U \cap \partial M} \big) $$
对$M$的坐标图$(U, \varphi)$，我们约定$\varphi(U \cap \partial M) \subseteq \partial \mathbb{H}^n = \mathbb{R}^{n-1}$。
:::

::: proof
每个点都落在某张坐标图中，该坐标图把它映入$x^n > 0$或$x^n = 0$。因此每个点要么是内点，要么是边界点，二者不能兼有，依据是定理之前的说明。同样地，若坐标图$(U, \varphi)$满足上述约定，它把$U$的边界点映入$\partial \mathbb{H}^n$，把内点映入$x^n > 0$：所以$U \cap \partial M = \varphi^{-1}(\partial \mathbb{H}^n)$。集合$\operatorname{Int} M \cap U = \varphi^{-1}(\{ x^n > 0 \})$在$U$中是开集。因此$\operatorname{Int} M$在$M$中是开集，而$\partial M$是闭集。把坐标图限制到$\operatorname{Int} M$上，它们就映到$\mathbb{R}^n$的开集上，所以$\operatorname{Int} M$是光滑流形。

$\varphi$ 限制在 $U \cap \partial M$ 上的像是 $\varphi(U) \cap \partial \mathbb{H}^n$，这是到 $\mathbb{R}^{n-1}$ 开集的同胚。这些坐标卡覆盖 $\partial M$，而 $\partial M$ 作为 $M$ 的子空间是豪斯多夫且第二可数的。两个限制坐标卡的转移映射，是 $M$ 的某个转移映射限制到 $\mathbb{R}^{n-1}$ 的一个开集上。该映射是光滑的，因而有光滑的局部延拓，它们限制到 $\mathbb{R}^{n-1}$ 上也是光滑的。
:::

对于$n = 1$，同样的证明表明$\partial M$是离散的点集，是$0$维流形。闭区间$[0, 1]$的边界是$\{ 0, 1 \}$。

## 例

::: example ex:smf-closed-ball (闭球)
设$\bar B^n$为$\mathbb{R}^n$中的闭单位球。在开球上使用恒等坐标图。在球面附近，用半径作为最后一个坐标。设$(W, \psi)$为球面$S^{n-1}$的一张坐标图，例如立体投影坐标图。在$\bar B^n$中满足$\mathbf{x}/\lVert \mathbf{x} \rVert \in W$的点$\mathbf{x} \ne \mathbf{0}$所成的集合上，令
$$ \varphi(\mathbf{x}) = \big( \psi(\mathbf{x}/\lVert \mathbf{x} \rVert), \ 1 - \lVert \mathbf{x} \rVert \big) \in \mathbb{R}^{n-1} \times [0, 1) \subseteq \mathbb{H}^n . $$
它的逆是$(\mathbf{u}, t) \mapsto (1 - t)\psi^{-1}(\mathbf{u})$。这两个映射都光滑，因为它们是$\mathbb{R}^n \setminus \{ \mathbf{0} \}$和$\mathbb{R}^n$的开集上光滑映射的复合。因此这些坐标图与恒等坐标图构成一个光滑坐标图册，且$\partial \bar B^n = S^{n-1}$，因为这些坐标图把单位球面映到$t = 0$。
:::

@fig:smf-boundary画出了闭圆盘$\bar B^2$在边界点处的一张坐标图，以及实心环面的一张坐标图。

::: figure fig:smf-boundary {fig=g4-smf-boundary width=1.0}
带边界流形的坐标图。闭圆盘边缘的一块阴影区域映射到半平面$\mathbb{H}^2$的一个半圆盘，其边缘落在直线$x^2 = 0$上。实心环面表面的一块区域映射到一个盒子，它放在半空间的地面$\partial \mathbb{H}^3$上。
:::

以下是更多例子，细节留作练习。

1. 闭的上半球面 $\{ \mathbf{x} \in S^2 : z \ge 0 \}$。在赤道上满足 $x > 0$ 的点附近，映射 $(x, y, z) \mapsto (y, z)$ 是到 $\mathbb{H}^2$ 的坐标卡。它的边界就是赤道。
2. 无边界流形 $M$ 与区间乘积所得的 $M \times [0, 1]$。它的坐标卡是 $M$ 的坐标卡与 $[0, 1]$ 的坐标卡的乘积。它的边界是 $M \times \{ 0 \} \cup M \times \{ 1 \}$。
3. 实心环面$S^1 \times \bar B^2$。它的边界是环面$S^1 \times S^1$。

::: pitfall
闭正方形$[0, 1]^2$是带边界的拓扑流形，因为它与闭圆盘同胚。但在$\mathbb{R}^2$中，按自然的方式它不是带边界的光滑流形。在角点处，它看起来像四分之一平面$\{ x \ge 0, y \ge 0 \}$，并且$\mathbb{R}^2$中$0$的邻域上不存在把四分之一平面映成半平面的微分同胚。它若存在，在$0$处的微分就会把四分之一平面映成半平面。但可逆线性映射把四分之一平面映成张角小于$\pi$的扇形。两个带边界流形的乘积，例如$[0, 1] \times [0, 1]$，同样会出现角点。有些书和Mathlib使用带角点的流形，其坐标图映入集合$\{ x^1 \ge 0, \dots, x^k \ge 0 \}$。G4不发展这部分内容。第9章陈述了允许角点的斯托克斯定理形式，从而适用于立方体。
:::

::: check chk:smf-boundary
1. 半开区间$[0, 1)$是否是带边界的流形？它的边界是什么？
2. 闭圆环 $\{ 1 \le \lVert \mathbf{x} \rVert \le 2 \}$ （在 $\mathbb{R}^2$ 中）的边界是什么？
3. 闭球$\bar B^3$中的哪些点是流形的内点，哪些点是边界点？
:::
