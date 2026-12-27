---
title: 闭图像定理
---

要证明线性映射$T$是有界的，必须证明$x_n \to x$给出$T x_n \to T x$。闭图像定理让我们假设$T x_n$收敛，然后只需确定其极限。许多分析中的算子仅作用于一个子空间，因此我们允许定义域。

## 闭算子

设$X$和$Y$为赋范空间。乘积$X \times Y$具有范数$\lVert (x, y) \rVert = \lVert x \rVert + \lVert y \rVert$。一个序列在$X \times Y$中收敛当且仅当其两个坐标都收敛，且若$X$和$Y$是巴拿赫空间，则$X \times Y$也是巴拿赫空间。

::: definition def:omap-closed-operator (闭算子)
设$X$和$Y$为赋范空间，设$\operatorname{dom} T$是$X$的子空间，设$T \colon \operatorname{dom} T \to Y$为线性算子。$T$的图像是$\Gamma_T = \{ (x, T x) : x \in \operatorname{dom} T \} \subseteq X \times Y$。如果$\Gamma_T$在$X \times Y$中是闭集，那么算子$T$是**闭算子**。
:::

::: lean def:omap-closed-operator
:::

所以当满足以下性质时，$T$是一个闭算子：如果$x_n \in \operatorname{dom} T$，$x_n \to x$且$T x_n \to y$，则$x \in \operatorname{dom} T$且$T x = y$。在$X$上定义的所有有界算子都是闭算子。连续性要求$T x_n$收敛且具有正确的极限。闭性仅要求：若极限存在，则其必须是正确的极限。

$T$的图范数是$\lVert x \rVert_T = \lVert x \rVert + \lVert T x \rVert$，定义在$\operatorname{dom} T$上。映射$x \mapsto (x, T x)$是$\operatorname{dom} T$（配图范数）到$\Gamma_T$的等距映射。因此，如果$X$和$Y$是巴拿赫空间，那么$T$是闭算子当且仅当图范数使$\operatorname{dom} T$完备。在这个范数下，$T$的范数至多为$1$，因为$\lVert T x \rVert \le \lVert x \rVert_T$。因此，给定义域赋予更强的范数后，闭算子就变成有界算子。

::: theorem thm:omap-closed-graph (闭图像定理)
设$X$和$Y$为巴拿赫空间，设$T \colon X \to Y$为定义在$X$上的线性算子。若$T$是闭算子，则$T$是有界的。
:::

::: proof
图像$\Gamma_T$是巴拿赫空间$X \times Y$的闭子空间，因而也是巴拿赫空间。映射$\Pi (x, T x) = x$从$\Gamma_T$到$X$，是线性的、双射的且有界的，因为$\lVert x \rVert \le \lVert x \rVert + \lVert T x \rVert$。所以@thm:omap-bounded-inverse给出了其逆映射$x \mapsto (x, T x)$范数的上界$C$。于是$\lVert x \rVert + \lVert T x \rVert \le C \lVert x \rVert$，并且$\lVert T x \rVert \le C \lVert x \rVert$。
:::

::: lean thm:omap-closed-graph
:::

这是**闭图像定理**。@fig:omap-closed-graph展示了平面中的证明。

::: figure fig:omap-closed-graph {fig=n7-omap-closed-graph width=0.5}
闭图像定理的证明。图像$\Gamma_T$是$X \times Y$中的闭集，因此包含其点列的极限$(x, T x)$，且$\Gamma_T$是巴拿赫空间。投影$\Pi$将$\Gamma_T$单射映射到$X$，其逆映射$x \mapsto (x, T x)$是有界算子。
:::

## 导数

导数是第一个有界闭算子的例子。

::: proposition prop:omap-derivative-closed (导数是闭算子)
令$D f = f'$与$\operatorname{dom} D = C^1[0, 1]$，作为从$C[0, 1]$到$C[0, 1]$的算子，均以最大范数定义。

1. $D$是一个闭算子。
2. $D$不是有界算子。
3. $D$在多项式上的限制不是闭算子。
:::

::: proof
1. @exr:omap-derivative-closed请你证明这一部分。
2. 设 $f_n(x) = \sin(n x)/n$。则 $\lVert f_n \rVert_\infty \le 1/n$，且 $\lVert D f_n \rVert_\infty = \lVert \cos(n x) \rVert_\infty = 1$。
3. 设$p_n(x) = \sum_{k=0}^n x^k / k!$。则在$[0, 1]$上一致地有$p_n \to e^x$，且$p_n' = p_{n-1} \to e^x$一致成立，但$e^x$不是多项式。
:::

::: lean prop:omap-derivative-closed
:::

由第1部分，$D$的图范数$\lVert f \rVert_\infty + \lVert f' \rVert_\infty$使$C^1[0, 1]$完备，正如第5.3节所用。@fig:omap-graph展示了第2部分的函数。函数值可以很小而导数很大，所以$D$不是有界算子。但由第1部分，$D$是闭算子。闭图像定理现在表明定义域很重要。定义在整个$C[0, 1]$上的闭算子不能扩展$D$，否则闭图像定理会给出它的界，也会给出$D$的界。第3部分表明，定义域变小时可能失去闭性。$D$在多项式上的图像闭包是$D$在$C^1[0, 1]$上的图像。事实上，对$f \in C^1[0, 1]$，由@thm:sw-weierstrass可得多项式$q_n \to f'$一致收敛，且$p_n(x) = f(0) + \int_0^x q_n$满足$p_n \to f$和$p_n' = q_n \to f'$。如果图像闭包是某个算子（称为它的闭包）的图像，则称这个算子是可闭的。

::: figure fig:omap-graph {fig=n7-omap-graph width=0.95}
函数$f_n(x) = \sin(n x)/n$在$[0, \pi]$上当$n = 1, 4, 16$（左）时一致趋于$0$。其导数$\cos(n x)$（右）保持范数$1$。该图用$[0, \pi]$代替$[0, 1]$，以展示$\sin x$在$n = 1$时的整个拱形。
:::

## $\ell^2$上的矩阵

闭图像定理常用来证明某个公式给出的是有界算子。设$(a_{ij})$是无穷实矩阵，其行$r_i = (a_{i1}, a_{i2}, \ldots)$属于$\ell^2$，并设
$$ (A x)_i = \sum_{j=1}^\infty a_{ij} x_j = \langle r_i, x \rangle , \qquad x \in \ell^2 . $$
假设对每个$A x \in \ell^2$成立$x \in \ell^2$。则$A$是$\ell^2$上的有界算子。

为证明$A$是闭算子，设$x_n \to x$且$A x_n \to y$在$\ell^2$中。对每个$i$，坐标$(A x_n)_i = \langle r_i, x_n \rangle$趋于$\langle r_i, x \rangle = (A x)_i$。它也趋于$y_i$，因为对每个$z \in \ell^2$都有$|z_i| \le \lVert z \rVert$。所以$y = A x$，再由@thm:omap-closed-graph可知$A$是有界算子。直接证明必须同时估计所有$x$的$\sum_i \langle r_i, x \rangle^2$。闭图像定理逐个考察坐标，不给出$\lVert A \rVert$的界。如果$f \circ T$对分离$Y$中各点的有界泛函族中的每个$f$都是有界泛函，那么同样的证明也适用于巴拿赫空间之间的线性映射$T \colon X \to Y$。

## 对称算子

设$H$为实希尔伯特空间。线性映射$T \colon H \to H$是对称的，如果对所有$x, y \in H$都有$\langle T x, y \rangle = \langle x, T y \rangle$。

::: theorem thm:omap-hellinger-toeplitz (Hellinger–Toeplitz 定理)
定义在整个希尔伯特空间$H$上的对称线性映射$T$是有界的。
:::

::: proof
我们证明$T$是一个闭算子。设$x_n \to x$和$T x_n \to z$。对每个$y \in H$，
$$ \langle z, y \rangle = \lim_n \langle T x_n, y \rangle = \lim_n \langle x_n, T y \rangle = \langle x, T y \rangle = \langle T x, y \rangle . $$
所以 $z = T x$，而 @thm:omap-closed-graph表明 $T$是一个有界算子。
:::

::: lean thm:omap-hellinger-toeplitz
:::

这是**海林格-托普利茨定理**。有界对称算子是自伴的。该定理在物理中有重要推论。在量子力学中，位置算子$(M f)(x) = x f(x)$在$L^2(\mathbb{R})$上是对称的，其定义域为具有$x f \in L^2(\mathbb{R})$的函数，且它不是一个有界算子。根据该定理，没有一个定义在整个$L^2(\mathbb{R})$上的对称算子可以扩展它。因此，量子力学中的算子仅作用于稠密子空间。N12研究这类算子：闭算子及其稠密定义域、它们的伴随算子以及谱理论。

::: check chk:omap-closed-graph
1. 证明闭算子的核是一个闭子空间。线性映射$T \colon \ell^2 \to \ell^2$的核为$\{0\}$时，是否一定是闭算子？
2. 在$\ell^2$上定义$M x = (k x_k)$，其定义域由满足$(k x_k) \in \ell^2$的$x$组成。证明$M$是闭算子，但不是有界算子。
3. @thm:omap-hellinger-toeplitz的证明在哪一步用到了$T$的定义域是整个$H$这一条件？
:::
