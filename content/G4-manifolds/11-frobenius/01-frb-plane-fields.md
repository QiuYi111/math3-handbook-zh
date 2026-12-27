---
title: 空间中的平面场
---

在$\mathbb{R}^3$的每一点$(x, y, z)$处，取满足$dz(v) = 0$的向量$v$构成的平面，即水平面。这些平面彼此相容：过该点的曲面$z = c$以它们为切平面。现在取满足$(dz - y \, dx)(v) = 0$的向量$v$构成的平面。它包含$\partial/\partial y$和$\partial/\partial x + y \, \partial/\partial z$。沿$x$轴它是水平的；沿平行于$y$轴的直线，它发生转动，在$x$方向上的斜率为$y$。@fig:frb-contact展示了两条直线。本节讨论哪些平面场能拼成曲面。

::: figure fig:frb-contact {fig=g4-frb-contact width=1.0}
平面族$\ker(dz - y \, dx)$。(a) 沿$x$轴，即在$y = 0$处，所有平面都是水平的。(b) 沿平行于$y$轴的直线$x = 0$（$z = 0$），$(0, y, 0)$处的平面包含$\partial/\partial y$，在$x$方向上的斜率为$y$。随着$y$增大，它绕该直线转动，且从不是竖直的。
:::

## 分布

::: definition def:frb-distribution (分布)
设$M$是$n$维光滑流形，且$1 \le k \le n$。流形$M$上的秩为$k$的**分布**是指：在每点$p \in M$选取一个$k$维线性子空间$\mathcal{D}_p \subseteq T_pM$，且按如下意义光滑：每点$M$有一个邻域$U$，以及$U$上的光滑向量场$X_1, \dots, X_k$，它们在每点$q \in U$处构成$\mathcal{D}_q$的一组基。这样的向量场称为$\mathcal{D}$的局部标架。开集$U$上的向量场$X$属于$\mathcal{D}$，是指对每个$q \in U$都有$X_q \in \mathcal{D}_q$。
:::

::: lean def:frb-distribution
:::

各空间$\mathcal{D}_p$的并是$TM$的秩为$k$的子丛，如@sec:vbd-constructions所示；$TM$的每个子丛都这样得到。秩为$1$的分布是线场，秩为$2$的分布是平面场。这个词与分析中的分布无关。

本章的例子涉及向量场和$1$-形式。一个没有零点的向量场$X$构成一个秩为$1$的分布。设$\theta$是$M$上的$1$-形式，且没有零点，则$\ker\theta$构成一个秩为$n - 1$的分布。证明如下：在$p$处取一个局部坐标图，将$\theta = a_1 dx^1 + \dots + a_n dx^n$写成该图中的表达式。存在$a_i(p) \ne 0$，比如$a_n$，且$a_n \ne 0$在$p$附近成立。这些场
$$ X_i = \frac{\partial}{\partial x^i} - \frac{a_i}{a_n} \frac{\partial}{\partial x^n} , \qquad 1 \le i \le n - 1 , $$ {#eq:frb-kernel-frame}
是线性无关的，因为它们在$n - 1$分量上的值分别与$\partial/\partial x^i$、$\theta(X_i) = 0$的分量相同。因此它们构成$\ker\theta$的一个局部标架。同样的论证表明，$m$个线性无关的$1$-形式的公共核是一个秩为$n - m$的分布。每点附近，它们系数矩阵的某个$m \times m$阶子式可逆，由克拉默法则可得如上所述的标架。

::: example ex:frb-four-fields (四个平面场)
1. 在$\mathbb{R}^3$上，$\ker dz$有全局标架$\partial/\partial x$、$\partial/\partial y$。
2. 在$\mathbb{R}^3$上，$\ker(dz - y \, dx)$有由@eq:frb-kernel-frame给出的全局标架，
$$ X = \frac{\partial}{\partial x} + y \frac{\partial}{\partial z} , \qquad Y = \frac{\partial}{\partial y} . $$ {#eq:frb-contact-frame}
3. 在$\mathbb{R}^3 \setminus \{0\}$上，平面$\mathcal{D}_p = p^\perp$是$x \, dx + y \, dy + z \, dz$的核，它是球面在过$p$处的切平面，法向指向$0$。在每一点附近，@prop:vff-rotation-brackets的三个旋转场$L_x$、$L_y$、$L_z$中有两个线性无关，构成一个局部标架。
4. 在$S^3$上，设$\mathcal{H}_q$是@eq:vbd-s3-frame的$X_2(q)$和$X_3(q)$张成的空间。它是$T_qS^3$中垂直于 Hopf 场$X_1$的平面，即垂直于 Hopf 映射经过$q$的圆。
:::

## 直线与平面

直线的场总能连成曲线。设$\mathcal{D}$的秩为$1$，在$p$附近，$X$是一个局部标架。由流盒定理（@thm:vff-flow-box），在$p$处有一个坐标图，其中$X = \partial/\partial x^1$。使$x^2, \dots, x^n$为常数的曲线，其切线就是$\mathcal{D}$。

平面的场不一定能连成曲面。假设过$0$的曲面$S$以这些平面$\ker(dz - y \, dx)$为切平面。这些平面不含$\partial/\partial z$，所以投影$(x, y, z) \mapsto (x, y)$在$S$的每个切平面上是一一的。由反函数定理，在$0$附近，$S$是光滑函数$z = u(x, y)$的图像。它的切平面是$dz - u_x dx - u_y dy$的核，所以$u_x = y$且$u_y = 0$。于是$u_{xy} = 1$且$u_{yx} = 0$，与二阶偏导数的对称性矛盾。因此，即使在一个点附近，也没有曲面与这些平面相切。

与这些平面相切的曲线也显示出同样的失败。从$0$沿$x$轴走到$(a, 0, 0)$，再沿$\partial/\partial y$走到$(a, b, 0)$。这两条曲线都与平面相切，因为第一条上有$dz = y \, dx = 0$，第二条上有$dz = 0$。现在先走到$(0, b, 0)$，再沿$X$走。在这条曲线上有$y = b$和$dz = b \, dx$，所以终点是$(a, b, ab)$。过$0$且与平面相切的曲面会包含这两条曲线。两个终点位于同一点$(a, b)$上方，高度差为$ab$，即矩形的面积。

::: check chk:frb-plane-fields
1. 给出$\mathbb{R}^3$上的$\ker(dz - x \, dy)$的全局框架。
2. 证明$\partial/\partial z$在任何点都不属于$\ker(dz - y \, dx)$。哪些竖直向量属于它？
3. 证明@eq:vbd-s3-frame中的$X_2(q)$和$X_3(q)$与$X_1(q)$和$q$都正交。
:::
