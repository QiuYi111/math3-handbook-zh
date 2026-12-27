---
title: 等距变换
---

本章中的平面是$\mathbb{R}^2$。它的点是数对$P = (p_1, p_2)$，我们像向量一样把它们相加，并把它们乘以数。两点之间的距离是$|PQ| = \lVert Q - P \rVert$，其中$\lVert x \rVert = \sqrt{x \cdot x}$是由点积得到的长度。我们用$O$表示原点$(0, 0)$。

::: definition def:ipl-isometry (等距变换)
一个平面的**等距变换**是映射 $f \colon \mathbb{R}^2 \to \mathbb{R}^2$，使得 $|f(P) f(Q)| = |PQ|$ 对所有点 $P$ 和 $Q$ 成立。
:::

::: lean def:ipl-isometry
:::

沿向量$\mathbf{v}$的平移是映射$\tau_{\mathbf{v}}(x) = x + \mathbf{v}$。它是等距变换，因为$\tau_{\mathbf{v}}(Q) - \tau_{\mathbf{v}}(P) = Q - P$。绕原点旋转角度$\theta$的旋转是$x \mapsto R_\theta x$，其中
$$R_\theta = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}.$$
绕点$P$旋转角度$\theta$的旋转是$\rho_{P, \theta}(x) = P + R_\theta (x - P)$。它是等距变换，因为$R_\theta$是正交矩阵，所以保持长度。关于直线的反射见@sec:ipl-reflections。两个等距变换的复合$g f$，即映射$x \mapsto g(f(x))$，也是等距变换。定义并未要求它是双射；我们在@thm:ipl-three-reflections中证明每个等距变换都是双射。

第一个工具是三角不等式的等号情况。对于三个点 $A$、$B$、$C$，我们有 $|AC| \le |AB| + |BC|$。等号成立当且仅当 $B$位于线段 $AC$上，即 $B = A + t(C - A)$，其中 $0 \le t \le 1$。这可由柯西-施瓦茨不等式的等号情况推得，应用于 $B - A$ 和 $C - B$。

::: lemma lem:ipl-lines-to-lines (等距变换保持直线)
设$f$是平面的等距变换。

1. 如果$B$位于线段$AC$上，则$f(B)$位于线段$f(A) f(C)$上，且$f$将$AC$的中点映射到$f(A) f(C)$的中点。
2. 三个点共线当且仅当它们的像点也共线。
3. $f$将每条直线映射为一条直线。
:::

::: proof
(1) 等式$|AB| + |BC| = |AC|$说明$B$在线段$AC$上，且$f$保持这三个距离。中点$M$是线段上满足$|AM| = |MC|$的点，而$f$也保持这一点。

三个点共线当且仅当其中一点位于另外两点所确定线段上。由（1）及对逆命题的相同论证可知，这对$A$、$B$、$C$成立当且仅当对其像点成立。

(3) 设$\ell$是过$A$和$B$的直线，其中$A \ne B$。于是$f(A) \ne f(B)$，因为$|f(A) f(B)| = |AB| > 0$。由(2)，$\ell$上每一点都映到过$f(A)$和$f(B)$的直线上。
:::

::: lean lem:ipl-lines-to-lines
:::

第二个工具是垂直平分线。

::: lemma lem:ipl-bisector (垂直平分线)
设$P \ne Q$。满足$|XP| = |XQ|$的点$X$构成一条直线：过$PQ$的中点且垂直于$PQ$的直线。
:::

::: proof
方程 $\lVert X - P \rVert^2 = \lVert X - Q \rVert^2$展开为 $2 X \cdot (Q - P) = \lVert Q \rVert^2 - \lVert P \rVert^2$。由于 $Q - P \ne 0$，这是法向量为 $Q - P$的直线方程。中点 $(P + Q)/2$满足该方程。
:::

::: lean lem:ipl-bisector
:::

这条线是$PQ$的垂直平分线。现在我们证明三个点的像确定一个等距变换。

::: theorem thm:ipl-three-point (三个点确定一个等距变换)
设$A$、$B$、$C$为三个不在同一直线上的点。

1. 一个保持$A$、$B$和$C$不变的等距变换是恒等变换。
2. 两个等距变换$f$和$g$，如果满足$f(A) = g(A)$、$f(B) = g(B)$和$f(C) = g(C)$，则它们相等。
:::

::: proof
我们证明(2)；(1)是$g = \mathrm{id}$的情形。设$X$是一个点，并假设$f(X) \ne g(X)$。$f(X)$到$f(A)$、$f(B)$、$f(C)$的距离分别是$|XA|$、$|XB|$、$|XC|$，$g(X)$到$g(A) = f(A)$、$g(B) = f(B)$、$g(C) = f(C)$的距离也是这样。所以点$f(A)$、$f(B)$、$f(C)$中的每一个到$f(X)$和到$g(X)$的距离都相等。由@lem:ipl-bisector，它们都在$f(X)$和$g(X)$的垂直平分线上。这与@lem:ipl-lines-to-lines(2)矛盾，因为$A$、$B$、$C$不共线。
:::

::: lean thm:ipl-three-point
:::

@fig:ipl-three-point展示了这个论证。第四点$X$的像位于三个圆上，圆心分别为$f(A)$、$f(B)$、$f(C)$。两个圆至多交于两点，这两点关于圆心连线对称，第三个圆从中选出一点。

::: figure fig:ipl-three-point {fig=g2-ipl-three-point width=0.55}
三个点的像$A'$、$B'$、$C'$确定了第四点$X$的像$X'$。以$A'$和$B'$为圆心、半径分别为$|AX|$和$|BX|$的两个圆交于$X'$及其关于直线$A'B'$的对称点$X''$。以$C'$为圆心、半径为$|CX|$的圆只经过$X'$。
:::

等距变换在已知三个不共线点的像时是确定的。两个点是不够的。恒等变换和关于$x$轴的反射都固定了$(0, 0)$和$(1, 0)$，但二者不同。

::: check chk:ipl-isometries
1. 这个映射$(x, y) \mapsto (x, 2y)$是等距映射吗？它满足@lem:ipl-lines-to-lines的哪一部分？
2. 一个等距变换 $f$ 固定点 $(0, 0)$、$(1, 0)$ 和 $(0, 1)$。$f(3, 5)$ 是什么？
3. 求$P = (1, 1)$和$Q = (3, 5)$的垂直平分线，写成方程$ax + by = c$的形式。
:::
