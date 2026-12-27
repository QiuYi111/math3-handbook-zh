---
title: 射影平面中的二次曲线
---

在仿射平面中，椭圆、抛物线和双曲线是三种曲线。在射影平面中，它们变成同一条曲线，只是从三个仿射坐标图中看。本节中$F$是一个域，满足$1 + 1 \ne 0$。

::: definition def:pmap-projective-conic (射影圆锥曲线)
设 $S$ 是 $F$ 上的可逆对称 $3 \times 3$ 矩阵。若集合 $C_S = \{[x] \in \mathbf{P}^2(F) : x^{\mathsf T} S x = 0\}$ 非空，则称它是**射影二次曲线**。称 $S$ 为该二次曲线的矩阵。
:::

::: lean def:pmap-projective-conic
:::

条件$x^{\mathsf T} S x = 0$不依赖于$x$在同伦类中的选取，因为$(\lambda x)^{\mathsf T} S (\lambda x) = \lambda^2 x^{\mathsf T} S x$。矩阵$S$和$\lambda S$表示同一个二次曲线。实矩阵$\operatorname{diag}(1, 1, -1)$给出圆$x^2 + y^2 = z^2$，在图表$z = 1$中即为单位圆。

射影变换 $[A]$将 $C_S$映为二次曲线。事实上，由$y = Ax$得$x^{\mathsf T} S x = y^{\mathsf T} S' y$，其中$S' = A^{-\mathsf T} S A^{-1}$，因此$[A](C_S) = C_{S'}$。矩阵$S'$仍是对称且可逆的。

::: theorem thm:pmap-conic-normal-form (在射影变换下只有一条二次曲线) {lean="none: the proof is long and is left to a later pass"}
在$F$上，每条射影二次曲线都是二次曲线$xz = y^2$在射影变换下的像。
:::

::: proof
设$C = C_S$，并设$f(x) = x^{\mathsf T} S x$。在$C$上取一点$P$，用射影变换把它移到$[1:0:0]$。则$f$中没有$x^2$项，所以$f = x L(y, z) + g(y, z)$，其中$L$是线性的，$g$是二次的。若$L = 0$，则$S$的第一行为零，这不对。取$(y, z)$满足$L(y, z) \ne 0$，并令$x = -g(y, z)/L(y, z)$。这给出$C$的第二个点$Q \ne P$。用固定$[1:0:0]$的射影变换把$Q$移到$[0:0:1]$。

现在$f$中既没有$x^2$项，也没有$z^2$项，所以$f = s\,xz + t\,xy + u\,yz + v\,y^2$。这里$s \ne 0$，否则$S$的第一行是$(0, t/2, 0)$，第三行是$(0, u/2, 0)$，它们线性相关。展开乘积
$$(sx + uy)\Big(z + \frac{t}{s}y\Big) = s\,xz + t\,xy + u\,yz + \frac{ut}{s}y^2.$$
取$X = sx + uy$、$Y = y$、$Z = z + (t/s)y$和$w = v - ut/s$，得$f = XZ + wY^2$。该坐标变换是可逆的。若$w = 0$，则二次型$XZ$的矩阵是奇异的，中间行为零，这不对。所以$w \ne 0$，取$X' = -X/w$时，该二次曲线为$X'Z = Y^2$。
:::

在$\mathbb{R}$上，圆$x^2 + y^2 = z^2$是二次曲线，所以它与$xz = y^2$射影等价。代入$x \mapsto z - x$、$z \mapsto z + x$可直接看出这一点。西尔维斯特惯性定律（@thm:form-sylvester）从另一侧给出同样结果：实的可逆$S$若使$C_S$非空，则其符号为$(2, 1)$或$(1, 2)$。所以$S$或$-S$与$\operatorname{diag}(1, 1, -1)$合同。

在坐标图$z = 1$中，圆是椭圆。其他坐标图显示其他曲线。二次曲线$xz = y^2$在坐标图$z = 1$中是抛物线$x = y^2$，在坐标图$y = 1$中是双曲线$xz = 1$。一般来说，一条二次曲线与坐标图的无穷远直线相交于$0$、$1$或$2$个点时，它在那个坐标图中是椭圆、抛物线或双曲线。你可以在@exr:pmap-affine-types中看到作圆的像的抛物线和双曲线。

::: proposition prop:pmap-conic-parametrization (有理参数化) {lean="none: this library has not stated it yet"}
映射$[s:t] \mapsto [s^2 : st : t^2]$是从$\mathbf{P}^1(F)$到二次曲线$xz = y^2$的双射。所以$\mathbb{F}_q$上的二次曲线恰有$q + 1$个点。
:::

::: proof
像落在二次曲线上，因为$s^2 t^2 = (st)^2$。设$[x:y:z]$在二次曲线上。若$x \ne 0$，则$[x:y:z] = [x^2 : xy : xz] = [x^2 : xy : y^2]$，它是$[x:y]$的像。若$x = 0$，则$y = 0$，该点是$[0:0:1]$，它是$[0:1]$的像。像决定$[s:t]$：当$s \ne 0$时它是$[s^2 : st]$，当$t \ne 0$时它是$[st : t^2]$。计数由@thm:pmap-conic-normal-form得出，因为$\mathbf{P}^1(\mathbb{F}_q)$有$q + 1$个点。
:::

过点$P$的直线束是对偶平面中的一条直线。所以，从过$P$的直线束到过$Q$的直线束的射影映射是有意义的。

::: theorem thm:pmap-steiner (施泰纳作图) {lean="none: the proof is long and is left to a later pass"}
设$P \ne Q$为$\mathbf{P}^2(F)$中的点，$\varphi$为从过$P$的直线束到过$Q$的直线束的射影映射，且$\varphi(PQ) \ne PQ$。则点$\ell \cap \varphi(\ell)$构成一条经过$P$和$Q$的射影二次曲线。经过$P$和$Q$的每条二次曲线都以这种方式得到。
:::

::: proof
取坐标使$P = [1:0:0]$、$Q = [0:0:1]$。过$P$的直线是$[0:b:c]$，过$Q$的直线是$[a:b:0]$，而$PQ$是$[0:1:0]$，即直线$y = 0$。把$\varphi$写成$(b, c) \mapsto M(b, c)^{\mathsf T}$，其中$M = (m_{ij})$是可逆的$2 \times 2$矩阵。

点$[x:y:z]$在过$P$、参数为$[b:c] = [z:-y]$的直线$[0:b:c]$上，也在过$Q$、参数为$[a:b] = [y:-x]$的直线$[a:b:0]$上。所以它落在某一对$\ell$、$\varphi(\ell)$上，当且仅当$M(z, -y)^{\mathsf T}$和$(y, -x)^{\mathsf T}$线性相关：
$$m_{11}\,xz - m_{12}\,xy + m_{21}\,yz - m_{22}\,y^2 = 0.$$
这种形式的矩阵$S$满足$\det S = \tfrac14 m_{11} \det M$，而$\varphi(PQ) = PQ$表示$M(1, 0)^{\mathsf T} \in F(0, 1)^{\mathsf T}$，即$m_{11} = 0$。所以该轨迹是二次曲线当且仅当$\varphi(PQ) \ne PQ$。它包含$P$和$Q$。

反过来，经过$P$和$Q$的圆锥曲线，在这些坐标下，其方程中没有$x^2$项，也没有$z^2$项。它具有上述形式，对应某个$M$。由于$\det S \ne 0$，$m_{11}$和$\det M$均不为零，因此$M$给出一个射影映射$\varphi$，具有$\varphi(PQ) \ne PQ$。
:::

在@fig:pmap-steiner中，直线$PX$与直线$QX$配对。将直线的斜率视为射影直线上的点：斜率之间的映射是一个分式线性映射。施泰纳将这一构造作为圆锥曲线的定义[@steiner1832]。它不需要度量，且能从两个射影束及它们之间的射影映射出发得到圆锥曲线。

::: figure fig:pmap-steiner {fig=g2-pmap-steiner width=0.6}
斯坦纳构造。每条通过$P$的直线，由射影映射与通过$Q$的某条直线配对，且每一对直线相交于椭圆上的一个点。
:::

::: check chk:pmap-conics
1. 写出二次曲线$xz = y^2$的矩阵$S$，并验证$\det S \ne 0$。
2. 在$\mathbb{R}$上，$x^2 + y^2 + z^2 = 0$是射影圆锥吗？
3. 二次曲线 $x^2 + y^2 = z^2$ 在 $\mathbb{F}_5$ 上有多少个点？把它们列出来。
:::
