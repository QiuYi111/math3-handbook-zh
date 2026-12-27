---
title: 光滑映射
---

第一章给流形配上坐标图，从而能在它上面做微积分。第一个应用是判断流形上的函数何时光滑，以及两个流形之间的映射何时光滑。两种情况下的规则相同：通过坐标图看映射，看结果是否按 N2 的意义光滑。

## 坐标图中的光滑映射

设$M$是光滑$m$维流形，$N$是光滑$n$维流形。映射$F \colon M \to N$只是一组点，没有公式。取$M$的坐标图$(U, \varphi)$和$N$的坐标图$(V, \psi)$，就把它变成$\mathbb{R}^m$与$\mathbb{R}^n$的开集之间的映射，可以求导。

::: definition def:tgt-smooth-map (光滑映射)
设$M$和$N$为维数分别为$m$和$n$的光滑流形。当每个点$p \in M$都有一个在$p$处的光滑坐标图$(U, \varphi)$，以及一个在$F(p)$处的光滑坐标图$(V, \psi)$，且满足$F(U) \subseteq V$时，映射$F \colon M \to N$称为**光滑映射**，其局部表示为
$$ \hat{F} = \psi \circ F \circ \varphi^{-1} \colon \varphi(U) \to \psi(V) $$ {#eq:tgt-local-rep}
是光滑的映射，从$\mathbb{R}^m$到$\mathbb{R}^n$的开集之间。一个光滑映射$f \colon M \to \mathbb{R}$，其中$\mathbb{R}$具有坐标图$\mathrm{id}$，称为**流形上的光滑函数**。在$M$上的光滑函数构成集合$C^\infty(M)$。
:::

::: lean def:tgt-smooth-map
:::

@fig:tgt-smooth-in-charts画出了@eq:tgt-local-rep中的映射方图。映射$F$横在上方，坐标图竖着向下，$\hat{F}$横在下方。对于函数$f$，$\mathbb{R}$的坐标图是恒等映射，局部表示是$\hat{f} = f \circ \varphi^{-1}$。

::: figure fig:tgt-smooth-in-charts {fig=g4-tgt-smooth-in-charts width=1.0}
图册中的光滑映射。（a）$S^2$上点$p$附近的一个坐标片$U$，带一族曲线网格。（b）它在球极投影图册$\varphi_N$中的像$\varphi(U)$。（c）网格在局部表示$\hat{F} = \psi \circ F \circ \varphi^{-1}$下的像，其中$F$是$S^2$绕$x$轴旋转$\pi/3$再经$\psi = \varphi_N$的结果。（d）球面上的像$F(U)$。映射$F$是光滑的，因为从（b）到（c）的映射是光滑的。
:::

定义要求在每一点给出一对坐标图。答案会依赖于这对坐标图吗？不会，原因在于坐标图的相容性。设$(U', \varphi')$和$(V', \psi')$是另外在$p$和$F(p)$处的光滑坐标图，且与$F(U') \subseteq V'$相容。在$\varphi'(p)$附近，
$$ \psi' \circ F \circ \varphi'^{-1} = (\psi' \circ \psi^{-1}) \circ (\psi \circ F \circ \varphi^{-1}) \circ (\varphi \circ \varphi'^{-1}) . $$
外侧的两个映射是光滑图册的转移映射，而且它们是光滑的。由N2的链式法则，欧氏空间开集之间光滑映射的复合是光滑的。所以，局部表示在$p$处的一对图册中光滑，当且仅当它在每一对图册中都光滑。这就是第1章坚持图册要光滑相容的原因。

条件$F(U) \subseteq V$需要小心处理。如果$F$连续，我们可以把$U$缩小为开集$U \cap F^{-1}(V)$，条件就成立。光滑映射是连续的：在$p$附近它是$\psi^{-1} \circ \hat{F} \circ \varphi$，是连续映射的复合。实际上先检验$F$连续，再检验局部表示。

::: proposition prop:tgt-composition (光滑映射的复合)
设$F \colon M \to N$和$G \colon N \to P$是光滑映射，则$G \circ F$是光滑的。$M$上的恒等映射是光滑的，每个光滑坐标图$\varphi \colon U \to \varphi(U)$也是光滑映射，且其逆光滑。
:::

::: proof
设$p \in M$。取$G(F(p))$处的坐标图$(W, \chi)$、满足$G(V) \subseteq W$的$F(p)$处的坐标图$(V, \psi)$，以及满足$F(U) \subseteq V$的$p$处的坐标图$(U, \varphi)$。如上所述，由连续性这些坐标图都存在。于是
$$ \chi \circ (G \circ F) \circ \varphi^{-1} = (\chi \circ G \circ \psi^{-1}) \circ (\psi \circ F \circ \varphi^{-1}) $$
是欧氏空间开集之间光滑映射的复合，因此是光滑的。对于恒等映射，在坐标图$\varphi$和$\varphi$下的局部表示是$\varphi(U)$上的恒等映射。对于坐标图$\varphi$，给$U$配坐标图$\varphi$，给$\varphi(U)$配坐标图$\mathrm{id}$。于是$\varphi$和$\varphi^{-1}$的局部表示都是$\varphi(U)$上的恒等映射。
:::

::: lean prop:tgt-composition
:::

最后一条说明，在新语言中，光滑坐标图是一个具有光滑逆的光滑映射。我们现在将该定义应用于第一章中的各个空间。

## 四个例子

::: example ex:tgt-height (球面的高度函数)
高度函数$h(x, y, z) = z$在$S^2$上是光滑的。在立体投影坐标图$\varphi_N$中，令$\varphi_N^{-1}(\mathbf{u}) = \big( 2\mathbf{u}, s - 1 \big)/(s + 1)$，$s = \lVert \mathbf{u} \rVert^2$（@ex:smf-stereographic），局部表示为
$$ \hat{h}(\mathbf{u}) = h \circ \varphi_N^{-1}(\mathbf{u}) = \frac{s - 1}{s + 1} . $$ {#eq:tgt-height-north}
这是分母至少为$1$的多项式之商，所以在$\mathbb{R}^2$上光滑。坐标图$\varphi_N$不含北极点$N$。在$\varphi_S$中，取$\varphi_S^{-1}(\mathbf{u}) = (2\mathbf{u}, 1 - s)/(1 + s)$，得到$\hat{h}(\mathbf{u}) = (1 - s)/(1 + s)$，它在$\mathbf{0} = \varphi_S(N)$附近光滑。
:::

$\hat{h}$在@eq:tgt-height-north中的等值集是圆周$s = \text{const}$：也就是平面上看到的纬线圈。同样的论证适用于每个多项式$f(x, y, z)$，更一般地，适用于包含$S^2$的$\mathbb{R}^3$的开集上的每个光滑函数$f$。局部表示$f \circ \varphi^{-1}$是$f$与映入$\mathbb{R}^3$的光滑映射$\varphi^{-1}$的复合。因此$\mathbb{R}^3$上的光滑函数限制到$S^2$上是光滑的。对$S^n$、空间中的$SO(3)$乘以矩阵的情形，以及图象逆映射光滑地映入所在空间的每个流形，结论同样成立。

::: example ex:tgt-inclusion (球体的包含)
包含映射$\iota \colon S^2 \to \mathbb{R}^3$是光滑的。用$\mathbb{R}^3$的坐标图$\mathrm{id}$，它在$\varphi_N$中的局部表示就是$\varphi_N^{-1}$本身，这是光滑的。它的像不是开集，所以$\iota$不是到任何开集上的微分同胚。第三章把这样的映射称为嵌入。
:::

::: example ex:tgt-quotient (射影平面的商映射)
设$\pi \colon S^2 \to \mathbb{R}P^2$（$\pi(\mathbf{x}) = [\mathbf{x}]$）为@def:smf-real-projective-space的商映射。它是光滑的。取$U_3 = \{ z \ne 0 \}$上的仿射坐标图$\varphi_3[x : y : z] = (x/z, y/z)$（@eq:smf-affine-chart），以及$S^2$的坐标图$\varphi_N$。在开集$\{ s \ne 1 \}$上，其中$z \ne 0$，
$$ \hat{\pi}(\mathbf{u}) = \varphi_3 \circ \pi \circ \varphi_N^{-1}(\mathbf{u}) = \frac{2\mathbf{u}}{s - 1} . $$ {#eq:tgt-quotient-local}
这在$s \ne 1$处是光滑的。一般来说，$\varphi_i \circ \pi$是光滑映射$\mathbf{x} \mapsto (x^j/x^i)_{j \ne i}$在$\{ x^i \ne 0 \}$上到$S^2$的限制，所以$\pi$的每个局部表示都是光滑的。
:::

::: example ex:tgt-column (作用于北极点的旋转群)
设$F \colon SO(3) \to S^2$（$F(A) = A\mathbf{e}_3$）表示北极点的像。它的第三列是单位向量，所以$F$落在$S^2$上。它是矩阵上线性映射的限制。在$SO(3)$的凯莱坐标图$c$（@prop:smf-cayley）中，$F \circ c^{-1}(\mathbf{w}) = (I - \hat{\mathbf{w}})(I + \hat{\mathbf{w}})^{-1}\mathbf{e}_3$光滑地映入$\mathbb{R}^3$，因为矩阵的逆是其元素的光滑函数。再与立体投影坐标图复合，就得到光滑的局部表示。所以$F$是光滑的。@sec:tgt-differential计算它在$I$处的微分。
:::

## 微分同胚

::: definition def:tgt-diffeomorphism (微分同胚)
**流形的微分同胚** 是光滑映射$F \colon M \to N$，且它是双射，其逆映射$F^{-1} \colon N \to M$也光滑。若两个流形之间存在微分同胚，就称它们是**微分同胚的**。
:::

::: lean def:tgt-diffeomorphism
:::

对于$\mathbb{R}^n$的开集及其恒等图册，这就是N2中的微分同胚。在微积分看来，微分同胚的流形是相同的。微分同胚是同胚，而@prop:tgt-composition表明两个微分同胚的复合以及微分同胚的逆仍是微分同胚。由@prop:tgt-composition，每个光滑图册$\varphi \colon U \to \varphi(U)$都是微分同胚。

以下是一些初步的例子。$S^2$的旋转是$S^2$的微分同胚，因为旋转$A$及其逆映射$A^{\mathsf T}$都是$\mathbb{R}^3$上的线性映射。对径映射$\mathbf{x} \mapsto -\mathbf{x}$也是$S^2$的微分同胚，原因相同。在球极投影坐标图中，它写成$\varphi_S \circ (-\mathrm{id}) \circ \varphi_N^{-1}(\mathbf{u}) = -\mathbf{u}$。$S^1 \times S^1 \subseteq \mathbb{R}^4$中的环面与$\mathbb{R}^3$中的旋转环面微分同胚，所用的映射把前者的两个角映到后者的两个角。

第一章留下了关于直线的一个问题。坐标图$\varphi(t) = t$和$\psi(t) = t^3$给出了集合$\mathbb{R}$上两个不同的极大图册（@prop:smf-cube-root）。设$\mathbb{R}_\psi$是带有图册$\psi$的直线，$\mathbb{R}$是带有通常图册的直线。

::: proposition prop:tgt-cube-root (这两条直线是微分同胚的。) {lean="none: this library has not stated it yet"}
映射$F \colon \mathbb{R}_\psi \to \mathbb{R}$，即$F(t) = t^3$，是微分同胚。所以，同一个集合上的两个不同的光滑结构可以给出微分同胚的流形。
:::

::: proof
映射$F$是双射，其逆映射为$F^{-1}(t) = t^{1/3}$。在坐标图$\psi$和$\mathrm{id}$中，它的局部表示是$\mathrm{id} \circ F \circ \psi^{-1}(s) = (s^{1/3})^3 = s$。在坐标图$\mathrm{id}$和$\psi$中，$F^{-1}$的局部表示是$\psi \circ F^{-1}(t) = (t^{1/3})^3 = t$。两者都是$\mathbb{R}$的恒等映射，且光滑。
:::

请注意，$F$不是集合$\mathbb{R}$上的恒等映射。恒等映射$\mathbb{R}_\psi \to \mathbb{R}$的局部表示为$s \mapsto s^{1/3}$，它在$0$处不光滑。因此，恒等映射是同胚，但不是微分同胚，而映射$t \mapsto t^3$是微分同胚。两个图册不同，但这两个流形具有相同的性质。

一个空间上的任意两个光滑结构，都能以这种方式相互微分同胚吗？在低维情形下，答案往往是肯定的。米尔诺在1956年证明，一般情况下答案是否定的[@milnor1956]。他构造了与$S^7$同胚但不与它微分同胚的光滑$7$维流形，这就是第一批奇异球面。凯尔韦尔在1960年发现了一个$10$维拓扑流形，它根本没有任何光滑结构[@kervaire1960]。因此，一个拓扑流形可能没有光滑结构，也可能有一个或多个互不微分同胚的光滑结构。这些结果需要的工具远远超出本书的范围，我们只陈述这些结论。

::: check chk:tgt-smooth-maps
1. 写出高度函数$h(x, y, z) = z$在立体投影坐标系$\varphi_S$中的表达式，并求其梯度为零的点。
2. 映射$\mathbb{R}_\psi \to \mathbb{R}_\psi$、$t \mapsto 2t$是否光滑？使用两侧的图表$\psi(t) = t^3$来判断。
3. 为什么映射$S^2 \to \mathbb{R}P^2$是连续的？使用@def:smf-real-projective-space的拓扑。
:::
