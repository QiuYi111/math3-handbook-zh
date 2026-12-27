---
title: 平行四边形法则
---

取平面中的$x = (2, 0)$和$y = (1, \frac32)$，并赋予其欧几里得范数。它们张成@fig:hilb-parallelogram中的平行四边形，其对角线为$x + y = (3, \frac32)$和$x - y = (1, -\frac32)$。两条对角线的平方和等于$\frac{45}{4} + \frac{13}{4} = \frac{29}{2}$。四条边的平方和也等于$2 \cdot 4 + 2 \cdot \frac{13}{4} = \frac{29}{2}$。此等式对平面中的每一个平行四边形成立，它决定了哪些范数来自内积。

::: figure fig:hilb-parallelogram {fig=n7-hilb-parallelogram width=0.6}
以$x = (2, 0)$和$y = (1, \frac32)$为边的平行四边形，及其对角线$x + y$和$x - y$（虚线）。两条对角线的平方和$\frac{29}{2}$等于四条边的平方和。
:::

::: definition def:hilb-parallelogram-law (平行四边形法则)
设$X$是定义在$\mathbb{K}$上的赋范空间。其范数满足**平行四边形法则**，如果
$$ \lVert x + y \rVert^2 + \lVert x - y \rVert^2 = 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2 \qquad \text{for all } x, y \in X . $$
:::

::: lean def:hilb-parallelogram-law
:::

如果范数来自内积，则$\lVert x \pm y \rVert^2 = \lVert x \rVert^2 \pm 2 \operatorname{Re} \langle x, y \rangle + \lVert y \rVert^2$。把两种符号的等式相加，含有$\operatorname{Re} \langle x, y \rangle$的项相互抵消。因此，每个内积空间（无论标量是实数还是复数）的范数都满足该法则。在以$0$、$x$和$y$为顶点的三角形中，该法则给出了从$0$出发的中线长度：
$$ \Big\lVert \frac{x + y}{2} \Big\rVert^2 = \frac12 \lVert x \rVert^2 + \frac12 \lVert y \rVert^2 - \frac14 \lVert x - y \rVert^2 . $$
在N6中证明投影定理时，使用了这条法则的这种形式。

## 由范数导出的内积

在实内积空间中，由上面的展开式可得$\langle x, y \rangle = \frac14 \big( \lVert x + y \rVert^2 - \lVert x - y \rVert^2 \big)$。在复内积空间中，A2的极化恒等式（@prop:cip-polarization）给出
$$ \langle x, y \rangle = \frac14 \sum_{k=0}^{3} i^k \lVert i^k x + y \rVert^2 . $$
所以范数决定了内积。下一个例子利用这一点从范数恢复出内积。

::: example ex:hilb-polarization-plane (由范数导出内积)
在$\mathbb{R}^2$上定义$\lVert (a, b) \rVert = (a^2 + a b + b^2)^{1/2}$。实极化给出
$$ \langle e_1, e_2 \rangle = \frac14 \big( \lVert (1, 1) \rVert^2 - \lVert (1, -1) \rVert^2 \big) = \frac14 (3 - 1) = \frac12 , $$
且$\langle e_1, e_1 \rangle = \langle e_2, e_2 \rangle = 1$。所以该范数来自$\langle u, v \rangle = u^{\mathsf T} G v$，其中$G = \begin{pmatrix} 1 & 1/2 \\ 1/2 & 1 \end{pmatrix}$是正定的。单位球面是椭圆$a^2 + a b + b^2 = 1$。其半轴分别沿$(1, 1)$和$(1, -1)$方向，长度分别为$\sqrt{2/3} \approx 0.816$和$\sqrt2 \approx 1.414$。
:::

这个法则一次只涉及两个向量。乔丹和冯·诺依曼证明了，仅此也足够[@jordanvonneumann1935]。

::: theorem thm:hilb-jordan-von-neumann (乔丹与冯·诺依曼)
设$X$是定义在$\mathbb{K}$上的赋范空间。$X$上存在内积，使得对所有$x$都有$\langle x, x \rangle = \lVert x \rVert^2$，当且仅当该范数满足平行四边形法则。此时，内积由上面的极化公式给出。
:::

::: proof
上面已经证明，内积范数满足该法则。实数情形$\mathbb{K} = \mathbb{R}$的逆命题见@exr:nsp-parallelogram：其解答表明$s(x, y) = \frac14 \big( \lVert x + y \rVert^2 - \lVert x - y \rVert^2 \big)$是对称双线性型，且满足$s(x, x) = \lVert x \rVert^2$。

设$\mathbb{K} = \mathbb{C}$。仅考虑实数标量时，$X$是实赋范空间，其范数满足该法则，所以实数情形给出了形式$s$。由于$\lVert i z \rVert = \lVert z \rVert$，$s$的公式给出$s(i x, i y) = s(x, y)$。进而$s(x, i y) = s(i (-i x), i y) = s(-i x, y) = -s(i x, y)$，且$s(i x, x) = -s(x, i x) = -s(i x, x)$，所以$s(i x, x) = 0$。设
$$ \langle x, y \rangle = s(x, y) + i \, s(i x, y) . $$
它关于$y$是加性的且是实线性的，因为$s$具有这一性质。另外，$\langle x, i y \rangle = -s(i x, y) + i \, s(x, y) = i \langle x, y \rangle$，所以它关于$y$是复线性的。接下来，$\langle y, x \rangle = s(x, y) + i \, s(x, i y) = s(x, y) - i \, s(i x, y) = \overline{\langle x, y \rangle}$，所以它关于$x$是共轭线性的。最后，$\langle x, x \rangle = s(x, x) = \lVert x \rVert^2$，并且当$x \ne 0$时它是正的。
:::

::: lean thm:hilb-jordan-von-neumann
:::

这个定理有一个几何图景。在实平面上，内积范数的单位球面是一个椭圆。因此，一个实赋范空间是内积空间，当且仅当通过$0$的每个平面上的单位球面都是椭圆。

## 不满足法则的范数

要说明一个范数不来自任何内积，只需找到一对不满足该法则的向量$x, y$。@fig:hilb-law-fails给出了$\ell^1$的这样一对向量，并与@ex:hilb-polarization-plane的椭圆并列。

::: figure fig:hilb-law-fails {fig=n7-hilb-law-fails width=0.9}
左图：平面上$\lVert \cdot \rVert_1$的单位球面，是靠在角上的一个正方形。边$e_1$和$e_2$的范数为$1$，对角线$e_1 \pm e_2$的范数为$2$，所以该法则写成$8 = 4$，因而不成立。右图：范数@ex:hilb-polarization-plane的单位球面$a^2 + a b + b^2 = 1$，是一个椭圆，其轴分别沿$(1, 1)$和$(1, -1)$方向。
:::

::: example ex:hilb-law-fails (不是希尔伯特空间的巴拿赫空间)
1. 在$\ell^p$中，其中$1 \le p < \infty$，取$e_1$和$e_2$。则$\lVert e_1 \pm e_2 \rVert_p = 2^{1/p}$，因此该法则的左边是$2 \cdot 2^{2/p}$，右边是$4$。它们仅在$p = 2$时相等。
2. 在$\ell^\infty$和$c_0$中，$\lVert e_1 \pm e_2 \rVert_\infty = 1$，两边分别是$2$和$4$。
3. 在$C[0, 1]$中以上确界范数为准，取$f = 1$和$g(x) = x$。则有$\lVert f + g \rVert_\infty = 2$、$\lVert f - g \rVert_\infty = 1$和$\lVert f \rVert_\infty = \lVert g \rVert_\infty = 1$。两边分别是$5$和$4$。
:::

这些完备空间不是希尔伯特空间。

::: check chk:hilb-parallelogram
1. 验证欧几里得平面中$x = (1, 2)$和$y = (3, -1)$的平行四边形法则。
2. 在实内积空间中，$\lVert x + y \rVert = 5$和$\lVert x - y \rVert = 3$。求$\langle x, y \rangle$。
3. $\mathbb{R}^2$上的范数$\lVert (a, b) \rVert = \max(|a|, |b|)$的单位球是椭圆吗？@thm:hilb-jordan-von-neumann对此是怎么说的？
:::
