---
title: 透视对应与射影对应
---

一位画篱笆桩的画家将桩子从视线投射到画布上。平面内相同的操作会将一条线上的点移动到另一条通过固定中心的线上。

::: definition def:pmap-perspectivity (透视性)
设$\ell$和$m$是射影平面中的两条不同的直线，$O$是位于这两条直线之外的一点。从$\ell$到$m$以$O$为中心的**透视**将$\ell$上的每一个点$X$映射到点$OX \cap m$。
:::

::: lean def:pmap-perspectivity
:::

透视是双射，它的逆是以同一中心从$m$到$\ell$的透视。它固定点$\ell \cap m$。

::: proposition prop:pmap-perspectivity-projective (透视是射影的) {lean="none: the proof is long and is left to a later pass"}
在$\mathbf{P}^2(F)$中，每一个透视都是直线上的射影映射。因此它保持交叉比。
:::

::: proof
设$\ell = \mathbf{P}(U)$，$m = \mathbf{P}(W)$和$O = [o]$。由于$O$不在两条直线上，故$F^3 = U \oplus Fo = W \oplus Fo$。设$\pi \colon F^3 \to W$为沿$Fo$的投影。它在$U$上的限制是线性的，且是单射，因为它的核$Fo$与$U$只在$0$处相交。因此，它给出线性双射$T \colon U \to W$。对于$u \in U$，向量$Tu = u - so$位于$o$和$u$的张成空间中，并且属于$W$。所以对$X = [u]$，有$[Tu] = OX \cap m$。由@thm:pmap-cross-ratio-invariant保持交叉比。
:::

所以，@fig:pmap-cross-ratio中四点的交叉比只取决于过$O$的四条直线。它就是这四条直线的交叉比，把这四条直线看作对偶平面中的点。

::: figure fig:pmap-cross-ratio {fig=g2-pmap-cross-ratio width=0.65}
四条过$O$的直线分别与直线$\ell$相交于$A$、$B$、$C$、$D$，并与直线$m$相交于$A'$、$B'$、$C'$、$D'$。以$O$为中心的透视关系将一组点映射到另一组点，因此$(A, B; C, D) = (A', B'; C', D')$。
:::

::: definition def:pmap-projectivity (射影变换)
从直线$\ell$到直线$m$的一个**射影变换**是有限多个中心投影$\ell = \ell_0 \to \ell_1 \to \dots \to \ell_k = m$的复合。
:::

::: lean def:pmap-projectivity
:::

由@prop:pmap-perspectivity-projective可知，每个射影变换都是直线间的射影映射。（其逆命题在下一个定理之后给出，该定理对一条直线即为@thm:pmap-frame。）

::: theorem thm:pmap-three-points (三个点确定直线间的映射) {lean="none: the proof needs the theorem that frames fix projective maps, which this library has not stated yet"}
设$A$、$B$、$C$是直线$\ell$上的三个不同点，$A'$、$B'$、$C'$是直线$m$上的三个不同点。存在唯一的射影映射$\varphi \colon \ell \to m$，满足$\varphi(A) = A'$、$\varphi(B) = B'$、$\varphi(C) = C'$。对$\ell$上的每个点$X$，$\varphi(X)$是满足$(A', B'; C', X') = (A, B; C, X)$的点$X'$。
:::

::: proof
一条直线上的三个不同点构成该直线的一个射影标架。证明@thm:pmap-frame（取$n = 1$）可得到一个线性双射$T$，把它们映射到$A'$、$B'$、$C'$，并表明$T$在相差一个因子的意义下唯一。第二个结论由@thm:pmap-cross-ratio-invariant得出，因为交比确定了第四点。
:::

特别地，将一条直线映射到自身的射影变换，若保持三个点不变，则是恒等变换。

::: theorem thm:pmap-perspectivity-product (射影映射作为中心投影的乘积) {lean="none: the proof is long and is left to a later pass"}
设$F$至少有四个元素。从$\mathbf{P}^2(F)$中两条不同直线之间的射影映射$\varphi \colon \ell \to m$是两个中心投影的乘积。一条直线到自身的射影映射是三个中心投影的乘积。
:::

::: proof
设 $X_0 = \ell \cap m$。一条直线至少有五个点，所以我们可以选取 $\ell$ 上互不相同的点 $A$、$B$、$C$，满足 $A, B, C \ne X_0$，且它们的像 $A' = \varphi(A)$、$B'$、$C'$ 都不同于 $X_0$。

设$P = A'B \cap AB'$，$Q = A'C \cap AC'$，并设$n$为直线$PQ$，如图@fig:pmap-perspectivity所示。点$P$不是$A$，因为直线$A'B$与$\ell$只相交于$B$。直线$AP = AB'$和$AQ = AC'$不同，所以$A$不在$n$上。同理，$A'$不在$n$上。设$\pi_1$为从$\ell$到$n$、中心为$A'$的中心投影，$\pi_2$为从$n$到$m$、中心为$A$的中心投影。

于是$\pi_1(B) = A'B \cap n = P$，且$\pi_2(P) = AP \cap m = AB' \cap m = B'$。同理，$C$变为$Q$，再变为$C'$。点$A$变为$A'A \cap n$，再变为直线$AA'$上属于$m$的点，即$A'$。所以$\pi_2 \circ \pi_1$与$\varphi$在$A$、$B$、$C$处一致，由@thm:pmap-three-points得$\pi_2 \circ \pi_1 = \varphi$。

对于$\varphi \colon \ell \to \ell$，取到另一条直线的中心投影$\pi \colon \ell \to m$。则$\varphi \circ \pi^{-1} \colon m \to \ell$是两个中心投影的乘积，且$\varphi = (\varphi \circ \pi^{-1}) \circ \pi$。
:::

::: figure fig:pmap-perspectivity {fig=g2-pmap-perspectivity width=0.8}
@thm:pmap-perspectivity-product的证明。从$A'$出发的中心投影把$\ell$上的$B$和$C$映射到$n$上的$P$和$Q$。从$A$出发的中心投影把$P$和$Q$映射到$m$上的$B'$和$C'$。
:::

所以，直线间的射影映射正好就是直线间的射影映射。冯·施陶特以第三种方式定义它们，即保持调和四元组的直线双射，并证明了对于实直线，三种定义是一致的 [@staudt1847]。

::: check chk:pmap-perspectivities
1. 从$\ell$到$m$的中心投影固定点$\ell \cap m$。从$\ell$到$m$且固定$\ell \cap m$的每个射影映射都是中心投影吗？试看@exr:pmap-perspectivity-fixed。
2. 在实直线上，求把$0, 1, \infty$映到$1, \infty, 0$的射影映射。
3. 设 $(A, B; C, D) = -1$。有多少个该直线的射影映射固定 $A$ 和 $B$，并交换 $C$ 与 $D$？
:::
