---
title: 射影变换
---

设$F$为一个域，$V$为$F$上的有限维向量空间。$V$上的可逆线性映射将$1$维子空间映射到$1$维子空间。因此它移动了$\mathbf{P}(V)$中的点。

::: definition def:pmap-projective-transformation (射影变换)
设$A \colon V \to V$为可逆线性映射。映射$f_A \colon \mathbf{P}(V) \to \mathbf{P}(V)$（即$[v] \mapsto [Av]$）是$A$的**射影变换**。在$\mathbf{P}^n(F)$上，该映射就是可逆的$(n + 1) \times (n + 1)$矩阵$A$。
:::

::: lean def:pmap-projective-transformation
:::

这个映射是良定义的。若$[v] = [w]$，则$w = \lambda v$，其中$\lambda \ne 0$，因此$Aw = \lambda Av$，从而$[Aw] = [Av]$。另外，由$v \ne 0$可得$Av \ne 0$，所以$[Av]$是一个点。

射影变换把直线映到直线，因为$A$把$2$维子空间映到$2$维子空间。它保持关联关系，因为$U \subseteq W$蕴含$AU \subseteq AW$。它是双射，逆映射为$f_{A^{-1}}$，并且$f_A \circ f_B = f_{AB}$。因此，一般线性群$\mathrm{GL}(V)$按$A \cdot [v] = [Av]$作用于$\mathbf{P}(V)$，这里所说的作用按@def:act-action的定义。

::: example ex:pmap-chart-map (坐标图中的射影映射)
矩阵
$$A = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 1 & 0 & 1 \end{pmatrix}$$
该矩阵将$[x : y : 1]$映射到$[x : y : x + 1]$。在坐标图$z \ne 0$中，这就是映射$(x, y) \mapsto (x / (x + 1), y / (x + 1))$。它把直线$x = -1$映到无穷远直线，把无穷远直线$z = 0$映到直线$z = x$，这条直线在坐标图中是$x = 1$。该映射并非在$F^2$上处处有定义，但它在$\mathbf{P}^2(F)$上处处有定义。
:::

第五章的仿射变换（@def:afg-affine-map）是保持无穷远线的射影变换。

::: proposition prop:pmap-affine-maps (仿射映射即射影映射) {lean="none: this library has not stated it yet"}
$\mathbf{P}^2(F)$的射影变换$f_A$把直线$z = 0$映到自身，当且仅当$A$是某个矩阵的非零倍数
$$\begin{pmatrix} M & t \\ 0 & 1 \end{pmatrix}$$
其中$M \in \mathrm{GL}_2(F)$且$t \in F^2$。在坐标图$z \ne 0$中，这个映射是仿射映射$x \mapsto Mx + t$。
:::

::: proof
直线$z = 0$是由$e_1$和$e_2$张成的子空间。映射$A$保持该直线不变，当且仅当$Ae_1$和$Ae_2$的第三坐标都是$0$，也就是当矩阵$A$的最后一行是$(0, 0, c)$时。这时$c \ne 0$，因为$A$可逆，所以可以把$A$除以$c$。该矩阵将$(x, 1)$映射到$(Mx + t, 1)$。
:::

## 作用的核

不同的矩阵可以给出相同的映射。矩阵$\lambda I$满足$\lambda \ne 0$，它把$v$送到$\lambda v$，所以$f_{\lambda I}$是恒等映射。

::: proposition prop:pmap-pgl-kernel (给出相同映射的矩阵) {lean="none: this library has the centre of the general linear group, but not this statement"}
设$\dim V \ge 2$。则$f_A = f_B$当且仅当存在$F$中的某个$\lambda \ne 0$，使得$B = \lambda A$成立。
:::

::: proof
因为$f_A = f_B$当且仅当$f_{A^{-1}B}$是恒等映射，所以可以取$A = I$，并证明：若对所有$v \ne 0$都有$[Bv] = [v]$，则$B$是$I$的倍数。于是每个$v \ne 0$都是$B$的特征向量，对应特征值$Bv = c_v v$。设$u$和$w$线性无关，则
$$c_{u + w}(u + w) = B(u + w) = c_u u + c_w w,$$
再由线性无关性得$c_u = c_{u + w} = c_w$。因此所有$c_v$都等于同一个$\lambda$，从而$B = \lambda I$。
:::

::: definition def:pmap-pgl (射影线性群)
**射影线性群** $\mathrm{PGL}(V)$是$\mathrm{GL}(V)$对$\{\lambda I : \lambda \ne 0\}$的商群。我们记$\mathrm{PGL}_{n+1}(F)$为$\mathrm{PGL}(F^{n+1})$。
:::

::: lean def:pmap-pgl
:::

映射$A \mapsto f_A$是从$\mathrm{GL}(V)$到$\mathbf{P}(V)$的射影变换群的满同态。由@prop:pmap-pgl-kernel可知，它的核是数量矩阵群。根据第一同构定理（@thm:hom-first-isomorphism），射影变换群与$\mathrm{PGL}(V)$同构。因此，我们把$\mathrm{PGL}_3(F)$中的元素视为只差一个非零倍数的矩阵，就像点的坐标一样。

对于有限域$\mathbb{F}_q$，群$\mathrm{GL}_3(\mathbb{F}_q)$有$(q^3 - 1)(q^3 - q)(q^3 - q^2)$个元素：第一列是任一非零向量，第二列避开第一列的倍数，第三列避开前两列张成的空间。核有$q - 1$个元素，所以
$$|\mathrm{PGL}_3(\mathbb{F}_q)| = q^3(q^3 - 1)(q^2 - 1).$$
对于$q = 2$而言，这是$168$，即芬诺平面对称群的阶数。

## 共线变换

射影变换保持直线。下面我们来命名具有这一性质的映射。

::: definition def:pmap-collineation (共线变换)
射影平面的一个**共线变换**是它点集上的双射，它把每条直线映到一条直线。
:::

::: lean def:pmap-collineation
:::

$\mathbf{P}^2(F)$的每个射影变换都是共线变换。但有些域上逆命题不成立。在$\mathbf{P}^2(\mathbb{C})$上，映射$[x : y : z] \mapsto [\bar{x} : \bar{y} : \bar{z}]$是共线变换，因为直线$ax + by + cz = 0$的共轭是直线$\bar{a}x + \bar{b}y + \bar{c}z = 0$。它不是射影变换（@exr:pmap-conjugation）。@sec:pmap-frames表明，在$\mathbb{R}$上逆命题成立。

::: check chk:pmap-transformations
1. 求点$[2 : 3 : 1]$在@ex:pmap-chart-map中映射下的像，以及它在坐标图$z \ne 0$中的点。
2. 矩阵$\begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{pmatrix}$和$I$是否给出相同的射影变换？矩阵$\operatorname{diag}(1, 1, -1)$和$\operatorname{diag}(-1, -1, 1)$呢？
3. $\mathrm{PGL}_3(\mathbb{F}_3)$有多少个元素？
:::
