---
title: 水平集与管状集
---

对于实值函数$u$，雅可比行列式为$|Du|$。此时余面积公式是关于*水平集*$\{u = t\}$的陈述，最常以这种形式使用。

::: proposition prop:arco-level-sets (几乎每一个水平集)
设$u \colon \mathbb{R}^n \to \mathbb{R}$满足利普希茨条件。

1. 对于每一个可测集 $A \subset \mathbb{R}^n$
$$ \int_A |Du| \, dx = \int_{-\infty}^\infty \mathcal{H}^{n-1} \big( A \cap \{u = t\} \big) \, dt . $$ {#eq:arco-level-sets}
2. 对几乎每一个$t$，集合$\{u = t\}$在每个球内的$\mathcal{H}^{n-1}$测度都有限。若$\int |Du| < \infty$，则对几乎每一个$t$，$\mathcal{H}^{n-1}(\{u = t\}) < \infty$。
3. 对几乎每一个$t$，以下结论在$\{u = t\}$的$\mathcal{H}^{n-1}$几乎处处成立的每个点$x$处成立：$u$在$x$处可微，且$Du(x) \ne 0$。若$\{u = t\}$中的点$x_j \ne x$趋于$x$，且方向$\frac{x_j - x}{|x_j - x|}$趋于$v$，则$Du(x) \cdot v = 0$。
:::

::: proof
第一部分是取$k = 1$时的@thm:arco-coarea。第二部分对球$A = B(0, j)$（$j \in \mathbb{N}$，其中$|Du| \le \operatorname{Lip}(u)$）应用它，或对$A = \mathbb{R}^n$应用它。第三部分令$Z$为$u$不可微或$Du = 0$的点的集合。则$\int_Z |Du| = 0$。所以对几乎每一个$t$，$\mathcal{H}^{n-1}(Z \cap \{u = t\}) = 0$。在其他点处，$0 = u(x_j) - u(x) = Du(x) \cdot (x_j - x) + o(|x_j - x|)$。再除以$|x_j - x|$。
:::

所以单位向量$\frac{Du}{|Du|}$是几乎每一个水平集在几乎每一个点处的法向量。两处都不能省略“几乎每一个”。对于$u = d(\cdot, F)$，其中$F$是闭集，水平集$\{u = 0\}$就是$F$本身；它可以是任何非空闭集，可以有无限测度，也可以没有法向量。

## 距离函数

设$F \subset \mathbb{R}^n$是闭集且非空，令$d(x)$为$x$到$F$的距离。集合$\{d \le r\}$是围绕$F$、半径为$r$的*管状集*。

::: proposition prop:arco-tubes (管状集的体积)
设$F \subset \mathbb{R}^n$是闭集且非空，令$d(x) = d(x, F)$。

1. 在$\mathbb{R}^n \setminus F$的几乎每个点处，函数$d$可微，且$|Dd| = 1$。对每个可测的$g \ge 0$
$$ \int_{\mathbb{R}^n \setminus F} g \, dx = \int_0^\infty \Big( \int_{\{d = t\}} g \, d\mathcal{H}^{n-1} \Big) dt . $$ {#eq:arco-tube-integral}
2. 设$F$是紧集，且$V(r) = |\{ d \le r \}|$。则对所有$r \ge 0$
$$ V(r) = |F| + \int_0^r \mathcal{H}^{n-1}(\{d = t\}) \, dt < \infty . $$ {#eq:arco-tube}
所以$V$在每个区间$[0, R]$上绝对连续，且对几乎每个$r > 0$，$V'(r) = \mathcal{H}^{n-1}(\{d = r\})$。这尤其适用于每个$r > 0$，只要$t \mapsto \mathcal{H}^{n-1}(\{d = t\})$在该点连续。
3. 对于每一个$r > 0$，集合$\{d = r\}$是开集$\{d < r\}$的边界。
:::

::: proof
函数$d$具有常数$1$。它几乎处处可导，且由@ex:lipf-distance可知，在这样的点上$x \notin F$的梯度是一个单位向量。因此@cor:arco-coarea-change是函数$g \, 1_{\mathbb{R}^n \setminus F}$的第一部分。第二部分取$g$为集合$\{0 < d \le r\}$的指示函数，这是一个有界集合。然后使用@thm:ldiff-ftc，并在连续点处应用通常的基本定理。

对于第3部分，设$d(x) = r > 0$。则$x$不在开集$\{d < r\}$中。设$p \in F$是距$x$最近的点。满足$0 < \tau \le 1$的点$x + \tau (p - x)$到$p$的距离至多为$(1 - \tau) r$。所以$x$是满足$d < r$的点的极限。反之，$d = r$在$\{d < r\}$的边界上，因为$d$连续。
:::

集合$\{d = r\}$不一定是闭管状集$\{d \le r\}$的边界。对于平面中的单位圆$F$，$\{d = 1\}$由半径为$2$的圆和原点组成。原点是$\{d \le 1\}$的内点。在下一个例子中，这样的点构成一条线段。

::: example ex:arco-slot (填满的槽)
设$F$为矩形$[0, 3] \times [0, 2]$去掉槽$(1, 2) \times (\frac12, 2]$后得到的图形（见@fig:arco-tubes）。它的面积是$\frac92$。设$P(r)$为$\{d = r\}$的长度。当$0 < r < \frac12$时，水平线由六个半径为$r$的四分之一圆弧和八条线段组成。当$r > \frac12$时，槽已填满，两条弧在槽的上方相接：
$$ P(r) = \begin{cases} 13 + (3\pi - 4) r , & 0 < r < \frac12 , \\ 9 + 2 \pi r + 2r \arcsin \frac{1}{2r} , & r > \frac12 . \end{cases} $$ {#eq:arco-slot}
当$r \to \frac12$时，左极限是$11 + \frac{3\pi}{2}$，右极限是$9 + \frac{3\pi}{2}$。在$r = \frac12$处，槽的两侧在从$(\frac32, 1)$到$(\frac32, 2)$的线段上相接，该线段长为$1$。它属于$\{d = \frac12\}$，也在闭管状集中，但除了上端点外，不在闭管状集的边界上。所以$P(\frac12) = 10 + \frac{3\pi}{2}$。函数$V$在$\frac12$处的两个单侧导数不相等，且都不等于$P(\frac12)$。
:::

::: figure fig:arco-tubes {fig=n20-arco-tubes width=0.95}
(a) $F$的区域（见@ex:arco-slot）及其水平线$d = r$，分别对应$r = \frac14$、$\frac12$和$1$。(b) 水平线的长度$P(r)$。在槽填满的$r = \frac12$处，它向下跳跃$2$。图中该点标出$r = \frac12$处的值。
:::

对于$\mathbb{R}^3$中$C^\infty$类的紧致曲面和小的$r$，@exr:arco-weyl可算出$V$。

## 再看极坐标

设 $F = \{0\}$。则 $d(x) = |x|$，且 $\{d = r\}$是半径为 $r$的球面。@prop:arco-tubes的第一部分是
$$ \int_{\mathbb{R}^n} g \, dx = \int_0^\infty \Big( \int_{\{|x| = r\}} g \, d\mathcal{H}^{n-1} \Big) dr = \int_0^\infty \Big( \int_{S^{n-1}} g(r \xi) \, d\mathcal{H}^{n-1}(\xi) \Big) r^{n-1} \, dr , $$ {#eq:arco-polar}
因为按$r$缩放会使$\mathcal{H}^{n-1}$乘以$r^{n-1}$（见@prop:haus-scaling）。结合@prop:arco-surfaces的第3部分，这就是N6的极坐标公式。第一种形式不需要对球面参数化，而且对任何非空闭集都成立，只要求其测度为$0$，不用$\{0\}$。

::: check chk:arco-level-sets
1. 设$u(x) = |x|^2$在$\mathbb{R}^3$的单位球上。计算@eq:arco-level-sets两边的值。
2. 若$\mathbb{R}^n$中由$q$个点组成的有限集$F$和$r > 0$取得较小，$V(r)$是多少？
3. 为什么@prop:arco-tubes的第二部分从$|F|$开始，而不是从$0$开始？
:::
