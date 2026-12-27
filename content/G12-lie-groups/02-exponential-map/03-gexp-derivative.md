---
title: 指数映射的导数
---

对于矩阵曲线，链式法则提示有$\frac{d}{dt} e^{X(t)} = e^{X(t)} X'(t)$。这在一般情况下不成立，因为$X(t)$和$X'(t)$不一定可交换。正确的公式包含$X$与$X'$的括号。

## 左速度

曲线在$G$中的速度$g'(t)$位于$g(t)$处的切空间内。我们通过左平移把它拉回$e$。$g$的左速度是$\mathfrak{g}$中的曲线$g^{-1} g' = d(L_{g(t)^{-1}}) \, g'(t)$。对矩阵群来说，它是矩阵$g(t)^{-1}$与$g'(t)$的乘积。

::: lemma lem:gexp-left-velocity (左速度的规则) {lean="none: the statement uses the left velocity of a curve in a Lie group, which this library has not defined yet"}
设$g$和$h$是位于$G$中的光滑曲线，定义在同一个区间上。

1. $gh$的左速度是$\operatorname{Ad}(h^{-1})(g^{-1} g') + h^{-1} h'$。
2. $g^{-1}$的左速度是$-\operatorname{Ad}(g)(g^{-1} g')$。
3. 如果$g$和$h$具有相同的左速度，且$g(t_0) = h(t_0)$对一个$t_0$成立，则$g = h$。
:::

::: proof
1. 乘法的导数为 $(gh)' = d(R_h) g' + d(L_g) h'$。应用 $d(L_{(gh)^{-1}}) = d(L_{h^{-1}}) \, d(L_{g^{-1}})$。第二项变为 $h^{-1} h'$。左移和右移可交换，因此第一项变为 $d(L_{h^{-1}}) \, d(R_h) (g^{-1} g')$。这等于 $\operatorname{Ad}(h^{-1})(g^{-1} g')$。
2. 曲线$g g^{-1}$为常量。由第1部分可知，$0 = \operatorname{Ad}(g)(g^{-1} g') + u$，其中$u$是$g^{-1}$的左速度。
3. 由第1和第2部分可知，$g h^{-1}$的左速度为$\operatorname{Ad}(h)(g^{-1} g') - \operatorname{Ad}(h)(h^{-1} h') = 0$。因此$g h^{-1}$是常数。它在$t_0$时的值为$e$。
:::

## 公式

设$\beta$为幂级数
$$ \beta(z) = \frac{1 - e^{-z}}{z} = \sum_{k \ge 0} \frac{(-1)^k z^k}{(k + 1)!} = 1 - \frac{z}{2} + \frac{z^2}{6} - \frac{z^3}{24} + \cdots . $$ {#eq:gexp-beta}
它对所有$z \in \mathbb{C}$收敛，且具有$\beta(0) = 1$。对于线性映射$A \colon \mathfrak{g} \to \mathfrak{g}$，我们在$A$处的级数和记为$\beta(A)$。商$(1 - e^{-A})/A$为此名称，且$A$不必可逆。

::: theorem thm:gexp-derivative (指数映射的导数) {lean="none: Mathlib has no exponential map of a Lie group"}
设$X(t)$是$\mathfrak{g}$中的光滑曲线。$\exp X(t)$的左速度为
$$ \beta(\operatorname{ad} X) \, X' = X' - \tfrac{1}{2} [X, X'] + \tfrac{1}{6} [X, [X, X']] - \cdots . $$ {#eq:gexp-derivative}
因此，**$X \in \mathfrak{g}$处指数映射的导数**是$d\exp_X = d(L_{\exp X}) \circ \beta(\operatorname{ad} X)$。
:::

::: proof
对于$Z \in \mathfrak{g}$，设$\Lambda(Z) = d(L_{\exp(-Z)}) \circ d\exp_Z$，它是从$\mathfrak{g}$到$\mathfrak{g}$的线性映射。它连续地依赖于$Z$，且$\Lambda(0) = 1$由@prop:lgp-exp-local决定。$\exp Z(t)$的左速度为$\Lambda(Z) Z'$。我们必须证明$\Lambda(X) = \beta(\operatorname{ad} X)$。

固定 $t$ 和一个整数 $m \ge 1$，并令 $h = \exp(X/m)$。其左速度为 $u = \Lambda(X/m) X'/m$。现在 $\exp X = h^m$。@lem:gexp-left-velocity的第一部分，已使用 $m - 1$ 次，给出了 $h^m$ 的左速度：
$$ \Lambda(X) X' = \sum_{i = 0}^{m - 1} \operatorname{Ad}(h^{-i}) u = \frac{1}{m} \sum_{i = 0}^{m - 1} e^{-(i/m) \operatorname{ad} X} \, \Lambda(X/m) X' , $$
因为$\operatorname{Ad}(h^{-i}) = e^{-(i/m) \operatorname{ad} X}$由@eq:gexp-ad。设$m \to \infty$。则$\Lambda(X/m) X' \to X'$，且和为各项有界的黎曼和。所以
$$ \Lambda(X) X' = \int_0^1 e^{-s \operatorname{ad} X} X' \, ds = \sum_{k \ge 0} \frac{(-1)^k}{(k + 1)!} (\operatorname{ad} X)^k X' = \beta(\operatorname{ad} X) X' . $$
:::

一个$X$作用于$h^m$的每一个$m$因子，其右侧的因子将其共轭，积分是这些共轭值的平均。如果我们通过右平移将速度移回$e$，则必须对@eq:gexp-derivative应用$\operatorname{Ad}(\exp X) = e^{\operatorname{ad} X}$。结果是
$$ \frac{e^{\operatorname{ad} X} - 1}{\operatorname{ad} X} \, X' = X' + \tfrac{1}{2} [X, X'] + \tfrac{1}{6} [X, [X, X']] + \cdots . $$ {#eq:gexp-right-derivative}

::: pitfall pit:gexp-chain-rule (指数函数的链式法则)
公式$\frac{d}{dt} e^{X(t)} = e^{X(t)} X'(t)$在$[X(t), X'(t)] = 0$成立，例如在$X(t) = tA$中成立。一般情况下存在一个修正项（@fig:gexp-derivative），其正负号取决于速度是移向哪一侧。
:::

::: figure fig:gexp-derivative {fig=g12-gexp-derivative width=1.0}
李代数中的一条曲线在映射$x \mapsto ax + b$下（左）及其在$\exp$下的像（右）。坐标$x$和$a$指向向上。在标记点处，右侧实线箭头是$\exp X(t)$的速度。虚线箭头是$d(L_{\exp X}) X'$，这是错误的链式法则会给出的结果。
:::

## exp 不是局部微分同胚的情形

::: corollary cor:gexp-regular (指数映射的正则点) {lean="none: Mathlib has no exponential map of a Lie group"}
设 $X \in \mathfrak{g}$。映射 $\exp$在 $X$处是局部微分同胚，当且仅当 $\operatorname{ad} X$在 $\mathfrak{g} \otimes \mathbb{C}$上的任一特征值都不是 $2\pi i k$，其对应的整数特征指数为 $k \ne 0$。
:::

::: proof
由定理及反函数定理（@thm:tgt-inverse-function），$\exp$在$X$处是局部微分同胚，当且仅当$\beta(\operatorname{ad} X)$可逆。在$\mathbb{C}$上存在一组基，使得$\operatorname{ad} X$为上三角矩阵，其特征值$\lambda_1, \dots, \lambda_n$位于对角线上。于是$\beta(\operatorname{ad} X)$为上三角矩阵，其对角线元素为$\beta(\lambda_1), \dots, \beta(\lambda_n)$。这里$\beta(0) = 1$，且对于$\lambda \ne 0$，有$\beta(\lambda) = 0$当且仅当$e^{-\lambda} = 1$。
:::

::: example ex:gexp-axb (映射 $ax + b$)
设$G$为映射$x \mapsto ax + b$在$a > 0$下的群，记$x \, \partial/\partial a + y \, \partial/\partial b$为$\mathfrak{g} = T_{(1, 0)} G$中的元素$(x, y)$。由@eq:lgp-affine可知，一参数子群$(a(t), b(t))$ of $(x, y)$满足$a' = ax$和$b' = ay$。因此$a = e^{tx}$，且
$$ \exp(x, y) = \Big( e^x, \; y \, \frac{e^x - 1}{x} \Big) , $$ {#eq:gexp-axb}
其中商为$1$在$x = 0$处。括号为$[(x, y), (x', y')] = (0, xy' - yx')$（@ex:gliea-ad-affine），因此$\operatorname{ad}(x, y)$的特征值为$0$和$x$。它们是实数，所以$\exp$处处是局部微同胚。
:::

::: example ex:gexp-su2 ($\mathfrak{su}(2)$中的球体)
取$\mathfrak{su}(2)$的基$X_1, X_2, X_3$，并用括号@eq:lgp-so3-brackets，令$X = \sum a_i X_i$满足$\theta = |\mathbf{a}| > 0$。则$\operatorname{ad} X$是映射$\mathbf{y} \mapsto \mathbf{a} \times \mathbf{y}$，其特征值为$0$和$\pm i\theta$。因此，$\exp$在球面$\theta = 2\pi k$上，当且仅当$k = 1, 2, \dots$时，不是局部微分同胚。矩阵满足$X^2 = -\frac{\theta^2}{4} I$，而$e^X$的级数给出
$$ \exp X = \cos\tfrac{\theta}{2} \, I + \tfrac{2}{\theta} \sin\tfrac{\theta}{2} \, X . $$ {#eq:gexp-su2}
整个球面 $\theta = 2\pi$收缩到点 $-I$（@fig:gexp-singular）。沿球面的向量位于 $d\exp_X$的核中。通过 $X$的半径是某个一参数子群的一部分，其速度不等于 $0$。因此 $d\exp_X$在该点的秩为 $1$。在开球 $\theta < 2\pi$上，该映射是一一对应到 $SU(2) \setminus \{-I\}$的。$g = \exp X$的迹给出 $\theta$。矩阵 $g - \cos\tfrac{\theta}{2} \, I$是斜埃尔米特矩阵，其迹为 $0$，由 @eq:gexp-su2可知它产生 $X$。由于它在球内每一点都是局部微分同胚，因此它是微分同胚。
:::

::: figure fig:gexp-singular {fig=g12-gexp-singular width=1.0}
(a) $\mathfrak{su}(2)$的一个截面经过$0$，其上半径为$2\pi$和$4\pi$的球面上$\exp$的秩为$1$。(b) 从$0$出发的一条射线上$\exp X$的迹。第一个球面映到$-I$，第二个球面映到$I$。
:::

这个群$SO(3)$具有相同的李代数，因此其指数映射具有相同的不良球面。在球面$\theta = 2\pi$上，它映射到$I$。在球面$\theta = \pi$上，映射$\exp \colon \mathfrak{so}(3) \to SO(3)$是局部微分同胚，尽管$\hat{\mathbf{a}}$和$-\hat{\mathbf{a}}$具有相同的像。

::: check chk:gexp-derivative
1. 设 $X(t) = X_0 + tY$与 $[X_0, Y] = 0$。$\exp X(t)$的左速度是多少？
2. 求 $\operatorname{ad} H$ 在 $H = \operatorname{diag}(1, -1)$ 关于 $\mathfrak{sl}(2, \mathbb{R})$ 的特征值。$\exp$ 在 $\pi(E - F)$ 处是否为局部微同胚？
3. 对于哪些$\theta > 0$，半径为$\theta$的$\mathfrak{su}(2)$球的像是一个点？
:::
