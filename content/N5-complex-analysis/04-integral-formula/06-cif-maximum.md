---
title: 最大模原理
---

平均值性质@eq:cif-mean-value表明：$f(a)$是$f$在以$a$为圆心的小圆上的平均值。若干个复数的平均值的模不大于其中模最大的数，且只有这些复数全都相等时才等于它。由此得到复分析中最常用的不等式。

## 原则

::: theorem thm:cif-maximum-modulus (最大模原理)
设$U$为一个区域，$f$在$U$上全纯。若$|f|$在点$a \in U$处有局部最大值，则$f$在$U$上为常数。
:::

::: proof
设对$z \in D(a, R) \subseteq U$有$|f(z)| \le |f(a)|$。对$0 < r < R$，@eq:cif-mean-value给出
$$ |f(a)| \le \frac{1}{2\pi} \int_0^{2\pi} |f(a + re^{it})| \, dt \le |f(a)| . $$
所以中间的积分等于 $|f(a)|$，连续函数 $|f(a)| - |f(a + re^{it})| \ge 0$ 的积分是 $0$。因此它在所有 $t$ 处为零，并且在每个圆 $C(a, r)$ 上满足 $|f| = |f(a)|$。于是 $|f|$ 在盘 $D(a, R)$ 上为常数，且由 @prop:hol-modulus-constant 知 $f$ 在该盘上也为常数。由 @thm:cif-identity 知 $f$ 在 $U$ 上为常数。
:::

::: lean thm:cif-maximum-modulus
:::

这就是**最大模原理**。非常数的全纯函数在其区域内部取不到模的最大值。对有界区域，这说明最大值在哪里取得：在边界上。

::: corollary cor:cif-maximum-boundary (最大值出现在边界上)
设$U$为有界区域，设$f$在闭包$\bar U$上连续、在$U$上全纯。则$|f|$在$\bar U$上的最大值必在边界$\partial U$上某点取得。若它也在$U$的某点处取得，则$f$为常数。
:::

::: proof
$\bar U$是闭且有界的，因而是紧的（@thm:cpt-heine-borel），且$|f|$在$\bar U$的某一点$b$处取得最大值（@thm:mcont-extreme-value）。若$b \in U$，则$|f|$在$b$处有局部极大值，且由@thm:cif-maximum-modulus知$f$在$U$上为常数。由连续性知它在$\bar U$上为常数，且最大值也在$\partial U$上取得，该集合非空，因为$U$有界且$\mathbb{C}$连通。
:::

::: lean cor:cif-maximum-boundary
:::

因此，边界上的界也是内部的界：若$|f| \le M$在$\partial U$上成立，则$|f| \le M$在$U$上成立。大多数全纯函数的不等式都是这样证明的，从第九章的施瓦茨引理到第十一章的增长定理。

::: example ex:cif-maximum-square (正方形上的最大值)
设$f(z) = z^2 - 1$在闭正方形$Q = [-1.5, 1.5]^2$上。@fig:cif-maximum画出了$|f|$的等高线，它们是卡西尼卵形线$|z - 1||z + 1| = c$。在边$x = 1.5$上，$|f|^2 = |2.25 - y^2 - 1 + 3yi|^2 = (1.25 - y^2)^2 + 9y^2$随$|y|$增大。在边$y = 1.5$上，$|f|^2 = (x^2 - 3.25)^2 + 9x^2$随$|x|$增大，另外两条边由对称性同理。因此$|f|$在$Q$上的最大值在四个角点取得，即$|(1.5 + 1.5i)^2 - 1| = |{-1} + 4.5i| = \sqrt{21.25} \approx 4.61$。
:::

::: figure fig:cif-maximum {fig=n5-cif-maximum width=0.45}
等高线$|z^2 - 1| = c$在正方形$[-1.5, 1.5]^2$上，对应$c = 0.5$（两个围绕$\pm 1$的小卵形线）、$c = 1$（过$0$的双纽线）以及$c = 1.5$、$2$、$3$。在正方形上，$|z^2 - 1|$的最大值$4.61$在四个角上取得，用圆点标出。最小值$0$在内部的零点$\pm 1$处取得。
:::

## 最小模原理

$|f|$的最小值可以在区域内部取得，正如@fig:cif-maximum中的零点$\pm 1$所示。如果$f$没有零点，对$1/f$应用该原理就排除了这种情况。

::: corollary cor:cif-minimum-modulus (最小模原理)
设$U$为一个区域，$f$在$U$上全纯，且在$U$内无零点。若$|f|$在$U$点处有局部极小值，则$f$为常数。
:::

::: proof
函数$1/f$在$U$上全纯，且$|1/f|$在$|f|$取局部最小值的地方取局部最大值。应用@thm:cif-maximum-modulus。
:::

::: lean cor:cif-minimum-modulus
:::

最小模原理给出定理@thm:cif-fta的另一个证明。设$p$为非常数多项式。由于当$|z| \to \infty$时$|p(z)| \to \infty$，所以$|p|$在一个大闭圆盘上的最小值必在内部取得。由@cor:cif-minimum-modulus知$p$在该处必有零点。

$f$的实部也满足同样的原理。若$u = \operatorname{Re} f$在$a$处有局部最大值，则$|e^f| = e^u$也有，从而$e^f$为常数，因此$f$在该区域上为常数。第八章将对所有调和函数证明最大值原理。

::: check chk:cif-maximum
1. 在闭合正方形$[0, 1] \times [0, 1]$上，求$|e^z|$的最大值及其取得位置。
2. 设$f$在$\bar{\mathbb{D}}$的邻域内全纯，且在圆周上满足$|f| \le 1$，并满足$f(0) = 1$。证明$f = 1$。
3. 给出一个在$\mathbb{D}$上全纯、在$\bar{\mathbb{D}}$上连续，且模在$0$处有局部极小值的函数，并解释为何这不违反@cor:cif-minimum-modulus。
:::
