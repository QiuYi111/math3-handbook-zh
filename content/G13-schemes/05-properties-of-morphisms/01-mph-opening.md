---
title: 哪些图像可以出现
---

## 平面的地图

设$k$是一个域，$f : \mathbb{A}^2_k \to \mathbb{A}^2_k$是映射$(x, y) \mapsto (x, xy)$。它对应同态$k[u, v] \to k[x, y]$，把$u \mapsto x$和$v \mapsto xy$作为它的对应元素。在@exr:fpr-chart-of-blowup中，对目标空间上的每个点$P$（无论闭或不闭），你都能找到它上面的纤维。设$a$和$b$分别是$u$和$v$在$\kappa(P)$处所取的值。纤维是$\operatorname{Spec}\kappa(P)[x, y]/(x - a, xy - b)$。

- 当$a \ne 0$时，纤维是一个点，由$y = b/a$给出。
- 对于$a = 0$和$b \ne 0$，纤维是空的。
- 当$a = b = 0$时，纤维是直线$\operatorname{Spec} k[y]$。

所以像就是
$$ f(\mathbb{A}^2_k) = D(u) \cup V(u, v) . $$ {#eq:mph-opening-image}

::: example ex:mph-opening (一个既不是开集也不是闭集的像)
集合@eq:mph-opening-image包含稠密开集$D(u)$。它不是整个平面，所以不是闭集。它是开集吗？它的补集包含点$(u)$，即直线$V(u)$的生成点：在$a = 0$处，$b$是该直线的坐标。这个点的闭包是$V(u)$，其中包含原点。原点在像中。所以补集不是闭集，像也不是开集。

它也不是开集$U$与闭集$Z$的交。这样的$Z$包含稠密集$D(u)$。所以$Z$是整个平面，像就会是$U$。但它是两个这样的交之并，即$D(u)$和$V(u, v)$。
:::

形如$U \cap Z$的集合，其中$U$开，$Z$闭，称为*局部闭集*。因此这里的像是一些局部闭集的并。

我们可以数有限域上的像。对$k = \mathbb{F}_p$而言，$f(\mathbb{A}^2_k)$的$\mathbb{F}_p$值点就是满足$a \ne 0$的点对$(a, b)$，以及点对$(0, 0)$。这样共有$(p - 1)p + 1 = p^2 - p + 1$个点对。把所有$p^2$个点对都用$f$计算一遍的程序得到同样的结果。

| $p$ | $2$ | $3$ | $5$ | $7$ | $11$ | $13$ |
| --- | --- | --- | --- | --- | --- | --- |
| 像中的点对 | $3$ | $7$ | $21$ | $43$ | $111$ | $157$ |

## 一个真实图像背后隐藏着什么

@fig:mph-opening显示的是具有实坐标的点。对映射$f$，这给出了正确的答案。对映射$g : \mathbb{A}^1_{\mathbb{R}} \to \mathbb{A}^1_{\mathbb{R}}$，即$t \mapsto t^2$，则不然。实数中的平方数构成一条射线。由多项式方程及其否定所描述的$\mathbb{R}$的子集要么有限，要么其补集有限，而射线两者都不是。但$g$作为概形的映射是满射。$-1$上的纤维是$\operatorname{Spec}\mathbb{R}[t]/(t^2 + 1) = \operatorname{Spec}\mathbb{C}$，即一个点。

::: pitfall pit:mph-rational-image (点的像与像的点)
设$f : X \to Y$是域$k$上概形间的态射。当纤维$X_y$非空时，点$y$属于$f(X)$。它只在$X_y$非空时才来自一个$k$值点。本章中“像”一词指的是$f(X)$，即所有满足$X_y \ne \varnothing$的$y$组成的集合。
:::

## 整数上的图像

同样的问题在$\mathbb{Z}$上也成立。我们考察三个指向$\operatorname{Spec}\mathbb{Z}$的态射。

1. 环$\mathbb{Z}[x]/(2x - 1)$是$\mathbb{Z}[1/2]$。它在奇素数$p$上的纤维是一个点，在$(0)$上的纤维也是一个点。在$2$上的纤维是$\mathbb{F}_2[x]/(-1) = 0$的谱，所以是空的。像是开集$D(2)$。它不是闭的，因为它包含生成点。
2. 环$\mathbb{Z}/6$给出两个点，分别在$2$和$3$上。像是闭的。
3. 环$\mathbb{Q}$给出一个点，在$(0)$上。像是$\{(0)\}$。$\operatorname{Spec}\mathbb{Z}$的非空开集包含除有限多个素数外的所有素数。所以包含$(0)$的局部闭集是无限的，因此这个像不是局部闭集的有限并。

$\mathbb{Z}[1/2]$和$\mathbb{Q}$的区别是什么？对$\mathbb{Z}[1/2]$，一个新元素就够了。对$\mathbb{Q}$，有限个新元素不够：有限多个分数只有有限多个素数出现在分母中。这就是@sec:mph-finite-type的条件，我们在那里证明它是我们需要的唯一条件。

::: check chk:mph-opening
1. 求$(x, y) \mapsto (x, x^2y)$及$(x, y) \mapsto (xy, xy^2)$的像，如@eq:mph-opening-image所示。
2. 设$k = \mathbb{F}_p$，其中$p$为奇数。$\mathbb{F}_p^2$中有多少点对是点对在$(x, y) \mapsto (x, y^2)$下的像？这个概形态射的像是什么？
3. 求$\operatorname{Spec}\mathbb{Z}[x]/(6x^2 - 2x) \to \operatorname{Spec}\mathbb{Z}$的像。
4. $\operatorname{Spec}\mathbb{Z}_{(2)} \to \operatorname{Spec}\mathbb{Z}$的像是否是局部闭集的有限并？
:::
