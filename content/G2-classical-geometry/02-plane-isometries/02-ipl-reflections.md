---
title: 反射生成
---

设$\ell$为一条直线，$P$为$\ell$上的一个点，$\mathbf{n}$为垂直于$\ell$的单位向量。数$(x - P) \cdot \mathbf{n}$是点$x$到$\ell$的有向距离。它不依赖于$\ell$上$P$的选择。

::: definition def:ipl-reflection (反射)
**平面**关于直线$\ell$的反射是映射
$$\sigma_\ell(x) = x - 2 \big( (x - P) \cdot \mathbf{n} \big) \mathbf{n}.$$
我们称$\ell$为反射镜。
:::

::: lean def:ipl-reflection
:::

点$\sigma_\ell(x)$位于$\ell$的另一侧，与之距离相等，且在从$x$到$\ell$的垂线上。对于$x$轴，以$P = O$和$\mathbf{n} = (0, 1)$为基准，其反射是$(x, y) \mapsto (x, -y)$。

::: proposition prop:ipl-reflection-facts (关于反射的事实)
设$\ell$为一条直线。

1. $\sigma_\ell$是一个等距变换，其不动点是$\ell$上的点。
2. $\sigma_\ell \sigma_\ell$是恒等变换，因此$\sigma_\ell$是双射，并且是它自身的逆。
3. 如果$P \ne Q$和$m$是$PQ$的垂直平分线，那么$\sigma_m$交换$P$和$Q$。
:::

::: proof
(1) 对于两点$x$和$y$，$\sigma_\ell(x) - \sigma_\ell(y) = u - 2 (u \cdot \mathbf{n}) \mathbf{n}$，其中$u = x - y$。这是把 A1 中的 Householder 反射应用于$u$，并且
$$\lVert u - 2 (u \cdot \mathbf{n}) \mathbf{n} \rVert^2 = \lVert u \rVert^2 - 4 (u \cdot \mathbf{n})^2 + 4 (u \cdot \mathbf{n})^2 = \lVert u \rVert^2.$$
点$x$是$(x - P) \cdot \mathbf{n} = 0$成立时被固定的点，即当$x$位于$\ell$上时。

(2) 点$y = \sigma_\ell(x)$满足$(y - P) \cdot \mathbf{n} = -(x - P) \cdot \mathbf{n}$，所以$\sigma_\ell(y) = y + 2 \big( (x - P) \cdot \mathbf{n} \big) \mathbf{n} = x$。

(3) 取$PQ$的中点$M$作为$m$上的点，并取$\mathbf{n} = (Q - P) / \lVert Q - P \rVert$。于是$(P - M) \cdot \mathbf{n} = -\lVert Q - P \rVert / 2$，所以$\sigma_m(P) = P + (Q - P) = Q$。由(2)，$\sigma_m(Q) = P$。
:::

::: lean prop:ipl-reflection-facts
:::

反射是所有等距变换的基本构成单元。我们从右至左书写变换的乘积：$\sigma_m \sigma_\ell$先作用于$\sigma_\ell$。

::: theorem thm:ipl-three-reflections (三反射定理) {lean="none: the proof is long and is left to a later pass"}
平面内的每一个等距变换最多可以表示为三个反射的乘积。特别地，每一个等距变换都是双射，其逆变换也是等距变换。
:::

::: proof
设$f$是等距变换，固定三个不在同一直线上的点$A$、$B$、$C$。我们构造反射$r_1$、$r_2$、$r_3$，每个反射可能是恒等变换，使得$g = r_3 r_2 r_1 f$保持$A$、$B$和$C$不变。

步骤1：如果$f(A) = A$，则令$r_1 = \mathrm{id}$。否则令$r_1$为$f(A)$与$A$连线的垂直平分线反射。在这两种情况下，由@prop:ipl-reflection-facts(3)可知，$g_1 = r_1 f$固定$A$。

步骤2：如果$g_1(B) = B$，则令$r_2 = \mathrm{id}$。否则，令$r_2$为$g_1(B)$与$B$的垂直平分线$m$的反射。由于$g_1$固定$A$，所以$|A g_1(B)| = |AB|$。依据@lem:ipl-bisector，$A$位于$m$上。于是$g_2 = r_2 g_1$固定$A$和$B$。

步骤3：如果$g_2(C) = C$，则令$r_3 = \mathrm{id}$。否则，令$r_3$为$g_2(C)$与$C$的垂直平分线$n$的反射。由于$g_2$固定$A$和$B$，所以它们都在$n$上，因此$r_3$固定它们。于是$g = r_3 g_2$固定$A$、$B$和$C$。

由@thm:ipl-three-point可知，$g$是恒等变换。将$r_3 r_2 r_1 f = \mathrm{id}$依次在左侧乘以$r_3$、$r_2$、$r_1$，并利用$r_i r_i = \mathrm{id}$。由此得到$f = r_1 r_2 r_3$。有限个双射的乘积仍是双射，且$f^{-1} = r_3 r_2 r_1$是等距变换。
:::

@fig:ipl-three-reflections的证明过程同样适用于三角形$ABC$与全等三角形$A'B'C'$（方向相反）。存在一个等距变换，使$A \mapsto A'$、$B \mapsto B'$和$C \mapsto C'$对应，其步骤与从$ABC$到$A'B'C'$的三步相同。

::: figure fig:ipl-three-reflections {fig=g2-ipl-three-reflections width=1}
三次反射把三角形$ABC$映到与之全等的三角形$A'B'C'$。第一块镜面$m_1$是$AA'$的垂直平分线。第二块镜面$m_2$经过$A'$，并把$B$的像映到$B'$。第三块镜面$m_3$是直线$A'B'$，它把$C$的像映到$C'$。
:::

::: corollary cor:ipl-triangles (全等三角形) {lean="none: the proof needs the three reflections theorem, which this library has not stated yet"}
设$ABC$和$A'B'C'$为三角形，且$|AB| = |A'B'|$、$|BC| = |B'C'|$和$|CA| = |C'A'|$。则存在唯一的等距变换$f$，满足$f(A) = A'$、$f(B) = B'$和$f(C) = C'$。
:::

::: proof
执行@thm:ipl-three-reflections的证明步骤，把$A'$、$B'$、$C'$分别代替$f(A)$、$f(B)$、$f(C)$。第二步需要$|A'B'| = |AB|$；第三步需要$C$和移动后的点$C'$到$A$的距离等于到$B$的距离。题设已给出这两点。反射的乘积将$A'$、$B'$、$C'$映射到$A$、$B$、$C$，其逆映射是$f$。由@thm:ipl-three-point可知，它是唯一的。
:::

所以，中学几何以及第一章中的SSS判定，还有另一种含义。具有相等边长的两个三角形在“全等”的意义上是相同的，即一个等距变换可以将一个三角形映射到另一个上。

::: check chk:ipl-reflections
1. 将关于直线 $y = 1$ 的反射表示为公式 $(x, y) \mapsto (\ldots, \ldots)$。
2. 求把$(0, 0)$映射到$(2, 2)$的反射的镜面。
3. 在@thm:ipl-three-reflections的证明中，为何第二块镜面经过$A$？
:::
