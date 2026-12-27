---
title: 复群与实型
---

A9发现了两个具有同一复化形式（@cor:kill-real-forms）的实李代数。这里新引入的是复群、作为$\mathfrak{sl}(2, \mathbb{C})$中矩阵集合的这两个代数，以及一个解释为何紧群不是复群的定理。

从$\mathbb{C}^m$到$\mathbb{C}^n$的光滑映射若在每一点的微分是复线性的，则称为全纯的。

::: definition def:gliea-complex-lie-group (复李群)
**复李群**是一个李群$G$，它有到$\mathbb{C}^n$中开集的坐标图覆盖$G$，并且坐标图之间的变换、乘法和求逆都是全纯的。
:::

::: lean def:gliea-complex-lie-group
:::

然后 $\mathfrak{g} = T_eG$ 是一个复向量空间。每个 $C_g$ 都是全纯的，因此 $\operatorname{Ad}(g)$ 是复线性的。由 @eq:gliea-ad，括号 $[X, Y]$ 在 $Y$ 上是复线性的，因而也在 $X$ 上是复线性的。所以 $\mathfrak{g}$ 是一个复李代数。

群 $GL(n, \mathbb{C})$、$SL(n, \mathbb{C})$、$O(n, \mathbb{C})$ 和 $Sp(2n, \mathbb{C})$都是复群。更一般地，设 $G$是 $GL(n, \mathbb{C})$的一个闭子群，其李代数 $\mathfrak{g}$是 $M(n, \mathbb{C})$的复子空间。在 $\mathfrak{g}$中靠近 $0$的点 $h \in G$和 $X$处，映射 $X \mapsto he^X$是坐标图的逆。坐标变换是 $X \mapsto \log(h'^{-1}he^X)$。它是全纯的，因为 $\exp$是幂级数，而 $\log$是它在 $I$附近的逆。同样的论证适用于乘积和逆运算。对于 $U(n)$，其李代数不是复子空间：如果 $X$和 $iX$都是反厄米特矩阵，则 $X = 0$。

::: definition def:gliea-real-form (实形式)
设$\mathfrak{h}$为复李代数。$\mathfrak{h}$的一个**实形式**是实李子代数$\mathfrak{g}$，并满足$\mathfrak{h} = \mathfrak{g} \oplus i\mathfrak{g}$（作为实向量空间）。
:::

::: lean def:gliea-real-form
:::

那么$X + iY \mapsto X + iY$是从复化$\mathfrak{g}_{\mathbb{C}}$到$\mathfrak{h}$的同构。例如，$\mathfrak{u}(n)$是$\mathfrak{gl}(n, \mathbb{C})$的一个实形式，因为
$$ X = \tfrac12 (X - X^*) + i \cdot \tfrac{1}{2i} (X + X^*) , $$ {#eq:gliea-skew-hermitian}
并且$X - X^*$和$\frac1i(X + X^*)$都是斜厄米特的。$\mathfrak{gl}(n, \mathbb{R})$是同一代数的另一个实形式。

::: proposition prop:gliea-two-real-forms ($\mathfrak{sl}(2, \mathbb{C})$的两个实形式) {lean="none: this library has the definition of a real form, but not this result"}
$\mathfrak{su}(2)$和$\mathfrak{sl}(2, \mathbb{R})$是$\mathfrak{sl}(2, \mathbb{C})$的实形式，并且它们不同构。它们的基灵形式的符号差分别为$(0, 3)$和$(2, 1)$。
:::

::: proof
一个迹为$0$的复矩阵，其实部和虚部的迹都为$0$，因此$\mathfrak{sl}(2, \mathbb{R})$是实形式。如果$\operatorname{tr} X = 0$，那么@eq:gliea-skew-hermitian中的两部分的迹都为$0$，又因$\mathfrak{su}(2) \cap i\mathfrak{su}(2) = 0$，和是直和。所以$\mathfrak{su}(2)$是实形式。

一个实形式$\mathfrak{g}$的基也是复空间$\mathfrak{h}$的复基，在这个基中，$\operatorname{ad} X$在两处的矩阵相同。因此，$\mathfrak{g}$的Killing形式是$\mathfrak{sl}(2, \mathbb{C})$的Killing形式的限制。由@prop:kill-sl-n可知，它等于$\kappa(X, Y) = 4\operatorname{tr}(XY)$。对于分别属于第一个代数和第二个代数的$X$，
$$ X = \begin{pmatrix} ix & y + iz \\ -y + iz & -ix \end{pmatrix} , \; \kappa(X, X) = -8(x^2 + y^2 + z^2) ; \qquad X = \begin{pmatrix} x & y + z \\ y - z & -x \end{pmatrix} , \; \kappa(X, X) = 8(x^2 + y^2 - z^2) . $$
同构的实李代数有符号相同的Killing形式（@prop:kill-iso）。@fig:gliea-real-forms给出了这两个形式。
:::

::: figure fig:gliea-real-forms {fig=g12-gliea-real-forms width=1.0}
在证明所用的坐标$x, y, z$下，Killing形式的水平集。(a) $\mathfrak{su}(2)$：$\kappa = -8$是一个球面，值大于$0$的水平集不存在。(b) $\mathfrak{sl}(2, \mathbb{R})$：$\kappa = 8$是单叶双曲面，$\kappa = -8$是双叶双曲面，$\kappa = 0$是它们之间的锥面。
:::

@exr:gliea-sl2-real-forms表明，在相差同构的意义下没有其他实形式。这些群也有同样的区别：$SU(2)$是紧致的，而$SL(2, \mathbb{R})$不是。紧致实形式将是第10章的主要工具。

::: proposition prop:gliea-compact-complex (紧致复李群是阿贝尔群) {lean="none: the proof needs the adjoint representation of a Lie group, which Mathlib does not have"}
一个连通紧复李群是阿贝尔群。
:::

::: proof
设$G$是这样的群，设$X \in \mathfrak{g}$，并令$D = \operatorname{ad} X$。对于$z \in \mathbb{C}$，有$\operatorname{ad}(zX) = zD$。因此@thm:gliea-ad给出
$$ f(z) = \operatorname{Ad}(\exp zX) = e^{zD} = \sum_{k=0}^\infty \frac{z^k}{k!} D^k . $$
$f(z)$的值都在紧集$\operatorname{Ad}(G)$内。因此，对所有的$z$，常数$M$都界住了$f(z)$所有矩阵元的绝对值。在圆周$z = re^{i\theta}$上，级数一致收敛，可以逐项积分：
$$ \frac{1}{2\pi} \int_0^{2\pi} f(re^{i\theta}) \, e^{-i\theta} \, d\theta = rD . $$
对每一个$r > 0$和$D = 0$，$rD$各元素的绝对值都不超过$M$。因此$\mathfrak{g}$是阿贝尔的，由@cor:gliea-center可知$G$也是阿贝尔的。
:::

对于$n \ge 2$，$U(n)$是紧致的、连通的，且不是阿贝尔群。因此，无论如何选取坐标图，都不能使它成为复李群。圆周的维数是奇数$1$。环面$\mathbb{C}/(\mathbb{Z} + i\mathbb{Z})$是紧致复李群。

::: check chk:gliea-complex
1. $\{ X \in \mathfrak{sl}(2, \mathbb{C}) : X \text{ is upper triangular} \}$是$\mathfrak{sl}(2, \mathbb{C})$的实形式吗？
2. $\mathfrak{gl}(1, \mathbb{C}) = \mathbb{C}$的哪个实形式是$U(1)$的李代数？$\mathbb{C}$作为集合有多少个实形式？在相差同构的意义下又有多少个？
3. 在证明@prop:gliea-compact-complex时，哪一步对$SL(2, \mathbb{C})$不成立？
:::
