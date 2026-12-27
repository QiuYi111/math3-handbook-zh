---
title: $L^2$与投影定理
---

在$L^2[0, 1]$中，哪个常数$c$最接近$f(x) = x$？我们有$\lVert x - c \rVert_2^2 = \int_0^1 (x - c)^2 \, dx = \frac13 - c + c^2$，它在$c = \frac12$处（即$f$的均值）取最小值。误差$x - \frac12$满足$\int_0^1 (x - \frac12) \cdot 1 \, dx = 0$：它与常数正交，就像平面中的垂足。本节解释这一几何意义。

## $L^2$的内积

对于$f, g \in L^2(\mu)$，界$|f g| \le \frac12 (f^2 + g^2)$表明$f g$是可积的。置
$$ \langle f, g \rangle = \int f g \, d\mu . $$
这是$L^2(\mu)$上的内积（@def:inner-product）：它是对称的、线性的，且当且仅当$L^2$中的零函数时$\langle f, f \rangle = \lVert f \rVert_2^2$等于$0$。其柯西–施瓦茨不等式$|\langle f, g \rangle| \le \lVert f \rVert_2 \lVert g \rVert_2$是$p = 2$时的 Hölder 不等式。

一个**希尔伯特空间**是内积空间（@def:inner-product-space），且对距离$\lVert x - y \rVert = \langle x - y, x - y \rangle^{1/2}$完备。由@thm:lsp-riesz-fischer可知，$L^2(\mu)$是希尔伯特空间。$\ell^2$也是希尔伯特空间，它来自$\mathbb{N}$上的计数测度；$\mathbb{R}^n$配上点积也是希尔伯特空间。

展开$\langle x \pm y, x \pm y \rangle$得到平行四边形法则
$$ \lVert x + y \rVert^2 + \lVert x - y \rVert^2 = 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2 . $$ {#eq:lsp-parallelogram}
对于$p \ne 2$，只要存在两个互不相交、测度有限且为正的集合，范数$\lVert \cdot \rVert_p$就不满足该法则。在$L^1(\mathbb{R})$中的$f = \mathbf{1}_{[0, 1]}$和$g = \mathbf{1}_{[1, 2]}$，左边是$2^2 + 2^2 = 8$，右边是$2 + 2 = 4$。因此，$L^1$的范数不来自任何内积。

## 最近点

集合$C$包含其任意两点之间的线段时，称为凸集。@fig:lsp-projection展示了平面内一个闭凸集中的一个点$x$，以及它在这个闭凸集中的最近点。

::: figure fig:lsp-projection {fig=n6-lsp-projection width=0.6}
平面内的闭凸集$C$、其外的一点$x$，以及$C$中到$x$的最近点$y_0$。对每个$y \in C$，$y_0$处由$x - y_0$和$y - y_0$构成的角至少是直角。虚线弧是以$x$为圆心、经过$y_0$的圆，$C$在该圆外。
:::

::: theorem thm:lsp-projection (投影定理)
设$H$为希尔伯特空间，$C \subseteq H$为非空闭凸集，且$x \in H$。

1. 存在唯一的$y_0 \in C$，满足$\lVert x - y_0 \rVert = \inf_{y \in C} \lVert x - y \rVert$。
2. 它是对所有$y \in C$都满足$\langle x - y_0, y - y_0 \rangle \le 0$的$C$中唯一的点。
3. 如果$C$是闭子空间$M$，那么$y_0$是$M$中满足$x - y_0 \in M^{\perp}$的唯一一点，其中$M^\perp = \{ z \in H : \langle z, u \rangle = 0 \text{ for all } u \in M \}$。
:::

::: proof
1. 设$d$为下确界，选取$y_n \in C$满足$\lVert x - y_n \rVert^2 < d^2 + \frac1n$。对$x - y_n$和$x - y_m$应用@eq:lsp-parallelogram。中点$\frac12 (y_n + y_m)$属于$C$，因此$\lVert x - \frac12 (y_n + y_m) \rVert \ge d$。
$$ \lVert y_n - y_m \rVert^2 = 2 \lVert x - y_n \rVert^2 + 2 \lVert x - y_m \rVert^2 - 4 \big\lVert x - \tfrac12 (y_n + y_m) \big\rVert^2 < \tfrac2n + \tfrac2m . $$
所以$(y_n)$是柯西序列。因为$H$完备，它收敛于某个$y_0 \in C$；又因为$C$是闭集，$\lVert x - y_0 \rVert = d$。如果$y_0'$是另一个最近点，用$y_0$和$y_0'$代替$y_n$和$y_m$代入同一恒等式，可得$\lVert y_0 - y_0' \rVert^2 \le 0$。
2. 设$y \in C$且$0 < t \le 1$。点$y_0 + t (y - y_0)$属于$C$，因此它到$x$的距离至少为$d$：
$$ \lVert x - y_0 \rVert^2 - 2t \langle x - y_0, y - y_0 \rangle + t^2 \lVert y - y_0 \rVert^2 \ge \lVert x - y_0 \rVert^2 . $$
除以$t$，再令$t \to 0$。反之，若$z \in C$对所有$y \in C$都满足$\langle x - z, y - z \rangle \le 0$，则$\lVert x - y \rVert^2 = \lVert x - z \rVert^2 - 2 \langle x - z, y - z \rangle + \lVert y - z \rVert^2 \ge \lVert x - z \rVert^2$，所以$z$是最近点。
3. 当$C = M$时，满足$u \in M$的点$y = y_0 \pm u$都属于$M$，第2部分给出$\langle x - y_0, u \rangle = 0$。
:::

在第3部分，$y_0$是$x$在$M$上的正交投影，$x = y_0 + (x - y_0)$把$x$写成一个$M$中的向量加一个$M^\perp$中的向量。在第一个例子中，$M$是常数构成的直线，且$y_0 = \frac12$。

## 在$L^2$上的线性泛函

固定$g \in L^2$。则$\Lambda f = \langle f, g \rangle$关于$f$是线性的，且$|\Lambda f| \le \lVert g \rVert_2 \lVert f \rVert_2$。例如，$\Lambda f = \int_0^{1/2} f$在$L^2[0, 1]$上来自$g = \mathbf{1}_{[0, 1/2]}$。每个有界线性泛函都以这种方式出现。

::: proposition prop:lsp-l2-functional ($L^2$上的里斯表示)
设$H$为希尔伯特空间，设$\Lambda : H \to \mathbb{R}$为线性算子，且对所有$x$有$|\Lambda x| \le A \lVert x \rVert$。则存在唯一的$g \in H$，使得对所有$x \in H$有$\Lambda x = \langle x, g \rangle$。对于$H = L^2(\mu)$，这表示$\Lambda f = \int f g \, d\mu$。
:::

::: proof
若$\Lambda = 0$，则取$g = 0$。否则，核$M = \{\Lambda = 0\}$是闭子空间，因为$\Lambda$连续，且$M \ne H$。取$x_1 \notin M$，令$y_0$为其在$M$上的投影（@thm:lsp-projection）。则$z = x_1 - y_0$与$M$正交，且$z \notin M$，所以$\Lambda z \ne 0$。对每一个$x$，向量$x - \frac{\Lambda x}{\Lambda z} z$属于$M$，因此它与$z$正交：
$$ \langle x, z \rangle = \frac{\Lambda x}{\Lambda z} \lVert z \rVert^2 , \qquad \text{that is,} \qquad \Lambda x = \Big\langle x, \frac{\Lambda z}{\lVert z \rVert^2} z \Big\rangle . $$
若$g$和$g'$均成立，则$\langle x, g - g' \rangle = 0$对所有$x$成立。取$x = g - g'$。
:::

这是**函数在$L^2$上的雷兹表示**。第九章利用它来构建测度的密度。

::: check chk:lsp-hilbert
1. 找出最接近$x^2$的$L^2[0, 1]$中的常数，以及该距离。
2. 验证@eq:lsp-parallelogram对$x = (1, 0)$和$y = (0, 1)$不成立，其中$\mathbb{R}^2$配范数$\lVert \cdot \rVert_\infty$。
3. 哪一个$g$代表$\Lambda f = \int_0^1 x f(x) \, dx$在$L^2[0, 1]$上？找出这个$\Lambda$的最佳$A$。
:::
