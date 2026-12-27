---
title: 秩定理
---

秩为$r$的线性映射，在适当的基下，就是映射$(x^1, \dots, x^m) \mapsto (x^1, \dots, x^r, 0, \dots, 0)$。秩定理说，对常秩为$r$的光滑映射，用坐标图代替基，也有同样的结论。其证明两次用到N2中的反函数定理。

## 该陈述

::: theorem thm:sie-rank-theorem (秩定理) {lean="none: Mathlib has no constant rank theorem"}
设$F \colon M \to N$是两个流形之间的光滑映射，两个流形的维数分别为$m$和$n$，且该映射在点$p$的某个邻域内常秩$r$。则存在流形$M$在点$p$处的坐标图$(U, \varphi)$，以及流形$N$在点$F(p)$处的坐标图$(V, \psi)$，使得$F(U) \subseteq V$，且
$$ \psi \circ F \circ \varphi^{-1}(x^1, \dots, x^r, x^{r+1}, \dots, x^m) = (x^1, \dots, x^r, 0, \dots, 0) . $$ {#eq:sie-rank-form}
:::

这个定理称为**秩定理**，也叫常秩定理。在@eq:sie-rank-form的坐标图中，$F$在$p$附近的水平集是$x^1, \dots, x^r$取定值的切片，而$U$的像则是最后$n - r$个坐标为零的切片。常秩的假设很重要。映射$F(x, y) = (x^2, y)$在@chk:sie-rank中的直线$x = 0$上秩为$1$，在其他地方秩为$2$。$(0, 0)$的每个邻域的像都位于半平面$x \ge 0$内，并包含$x > 0$接近$(0, 0)$的点，所以它既不是一条线段，也不是开集。因此，没有坐标图能使它成为形式@eq:sie-rank-form中$r = 1$的情形，也不能成为$r = 2$的情形。

## 证明

证明分四步。我们先在坐标图中调整坐标次序，使雅可比矩阵有一个可逆的$r \times r$子块。然后根据反函数定理，在$M$中作坐标变换，使$F$的前$r$个分量等于$x^1, \dots, x^r$。接着，常秩条件迫使其余分量只依赖于$x^1, \dots, x^r$。最后，在$N$中作坐标变换，消去这些分量。

::: proof
*第1步：化归到$\mathbb{R}^m$和$\mathbb{R}^n$。* 取$p$和$F(p)$处的坐标图，把$F$换成它的局部表示。于是$F$是从开集$W_0 \subseteq \mathbb{R}^m$到$\mathbb{R}^n$的光滑映射，满足$p = \mathbf{0}$、$F(\mathbf{0}) = \mathbf{0}$，且在$W_0$上满足$\operatorname{rank} DF = r$。矩阵$DF(\mathbf{0})$有一个可逆的$r \times r$子块。把$\mathbb{R}^m$和$\mathbb{R}^n$的坐标重新排序（它们都是线性坐标图），可使该子块成为左上角块。把$\mathbb{R}^m$中的点写成$(\mathbf{x}, \mathbf{y})$，其中$\mathbf{x} \in \mathbb{R}^r$，$\mathbf{y} \in \mathbb{R}^{m-r}$；再记$F = (Q, R)$，其中$Q$是前$r$个分量。那么矩阵$\partial Q / \partial \mathbf{x}$在$\mathbf{0}$处可逆。

*第2步：把$Q$变直。* 令$\varphi(\mathbf{x}, \mathbf{y}) = \big( Q(\mathbf{x}, \mathbf{y}), \mathbf{y} \big)$定义在$W_0$上。它在$\mathbf{0}$处的雅可比矩阵为
$$ D\varphi(\mathbf{0}) = \begin{pmatrix} \partial Q / \partial \mathbf{x} & \partial Q / \partial \mathbf{y} \\ 0 & I_{m-r} \end{pmatrix} , $$
它是可逆的。由反函数定理（@thm:inverse-function），$\varphi$把开集$U_0 \ni \mathbf{0}$微分同胚地映到开集$W \ni \mathbf{0}$上。因此$\varphi$是$\mathbb{R}^m$在$\mathbf{0}$附近的坐标图。其逆映射形如$\varphi^{-1}(\mathbf{u}, \mathbf{y}) = \big( A(\mathbf{u}, \mathbf{y}), \mathbf{y} \big)$，其中$Q\big( A(\mathbf{u}, \mathbf{y}), \mathbf{y} \big) = \mathbf{u}$。因此
$$ F \circ \varphi^{-1}(\mathbf{u}, \mathbf{y}) = \big( \mathbf{u}, \tilde{R}(\mathbf{u}, \mathbf{y}) \big) , \qquad \tilde{R}(\mathbf{u}, \mathbf{y}) = R\big( A(\mathbf{u}, \mathbf{y}), \mathbf{y} \big) . $$

*第3步：利用常秩条件。* $F \circ \varphi^{-1}$的雅可比矩阵是
$$ \begin{pmatrix} I_r & 0 \\ \partial \tilde{R} / \partial \mathbf{u} & \partial \tilde{R} / \partial \mathbf{y} \end{pmatrix} . $$
由链式法则，它等于$DF$乘上可逆矩阵$D\varphi^{-1}$，所以在$W$上秩为$r$。用前$r$行作行变换，可消去子块$\partial \tilde{R} / \partial \mathbf{u}$，且不改变秩。因此秩为$r + \operatorname{rank}(\partial \tilde{R} / \partial \mathbf{y})$，从而在$W$上有$\partial \tilde{R} / \partial \mathbf{y} = 0$。把$W$缩小为围绕$\mathbf{0}$的开球之积$W' \times W''$。在$\mathbf{y}$方向的每条线段上，$\tilde{R}$都保持不变，因此$\tilde{R}(\mathbf{u}, \mathbf{y}) = S(\mathbf{u})$，其中$S(\mathbf{u}) = \tilde{R}(\mathbf{u}, \mathbf{0})$是$W'$上的光滑映射。

*第4步：把$S$变直。* 令$\psi(\mathbf{v}, \mathbf{w}) = \big( \mathbf{v}, \mathbf{w} - S(\mathbf{v}) \big)$定义在$\mathbb{R}^n$的开集$V = W' \times \mathbb{R}^{n-r}$上。它是$V$到自身的微分同胚，逆映射为$(\mathbf{v}, \mathbf{w}) \mapsto \big( \mathbf{v}, \mathbf{w} + S(\mathbf{v}) \big)$，因此是一个坐标图。对于$(\mathbf{u}, \mathbf{y}) \in W' \times W''$，点$F \circ \varphi^{-1}(\mathbf{u}, \mathbf{y}) = \big( \mathbf{u}, S(\mathbf{u}) \big)$在$V$中，且
$$ \psi \circ F \circ \varphi^{-1}(\mathbf{u}, \mathbf{y}) = \big( \mathbf{u}, S(\mathbf{u}) - S(\mathbf{u}) \big) = (\mathbf{u}, \mathbf{0}) . $$
设$Z \subseteq \mathbb{R}^n$是第1步中$N$在$F(p)$处的坐标图之像。点$F \circ \varphi^{-1}(\mathbf{u}, \mathbf{y})$在$V \cap Z$中，且$\psi$限制在开集$V \cap Z$上仍是坐标图。令$U = \varphi^{-1}(W' \times W'')$，再与最初的坐标图复合，即得@eq:sie-rank-form。
:::

## 浸入与淹没

浸入常秩$m$，淹没常秩$n$。所以该定理对它们无需额外假设即可适用，并给出它们的局部形式。

::: corollary cor:sie-local-forms (浸入与淹没的局部形式) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
设$F \colon M \to N$光滑，$m = \dim M$，$n = \dim N$，设$p \in M$。

1. 若$F$在$p$处是浸入，则在$p$和$F(p)$处有坐标图，使$F$成为$(x^1, \dots, x^m) \mapsto (x^1, \dots, x^m, 0, \dots, 0)$。
2. 若$F$在$p$处是淹没，则在$p$和$F(p)$处有坐标图，使$F$成为$(x^1, \dots, x^m) \mapsto (x^1, \dots, x^n)$。
:::

::: proof
由@prop:sie-rank-semicontinuous，$F$在$p$的邻域内秩为$m$或$n$，这是可能的最大值。应用@thm:sie-rank-theorem，取$r = m$或$r = n$。当$r = n$时，无需补加零。
:::

@fig:sie-normal-forms画出了这两种形式。左图是平面上的曲线$c(s) = (s, 0.5\sin 1.5s)$，以及第4步的坐标图$\psi(x, y) = \big( x, y - 0.5\sin(1.5x) \big)$，它使曲线成为轴$y = 0$。右图是淹没$F(x, y) = y - 0.4x^2$，其水平曲线是抛物线；还有第2步的坐标图$\varphi(x, y) = (x, y - 0.4x^2)$，在该图中$F$是投影$(u, v) \mapsto v$，水平曲线是水平直线。

::: figure fig:sie-normal-forms {fig=g4-sie-normal-forms width=1.0}
@cor:sie-local-forms的局部形式。(a) 浸入$c(s) = (s, 0.5\sin 1.5s)$，叠加上坐标图$\psi$的网格，其水平线沿曲线延伸。(b) 作$\psi$后的同一网格：曲线成为坐标轴。(c) 淹没$F(x, y) = y - 0.4x^2$的水平曲线，其中$F = 0$用粗体表示。(d) 作坐标图$\varphi$后，水平曲线成为水平直线。
:::

当$m = n$时，两种情形都是反函数定理：同维流形之间的浸入或淹没是局部微分同胚。秩定理也给出常秩映射的水平集定理。若$F$在$M$上常秩$r$，则在@eq:sie-rank-form的坐标图中，每个水平集$F^{-1}(q)$与$U$相交于一个$m - r$维切片。@sec:sie-level-sets将这一结论用于$r = n$。

::: check chk:sie-rank-theorem
1. 用形如$\varphi(x, y) = (x + y^2, y)$的坐标图，把$\mathbb{R}^2$上的$F(x, y) = x + y^2$写成形式$(u, v) \mapsto u$。求$\varphi^{-1}$。
2. 映射$F(x, y) = (x + y, (x + y)^2)$常秩$1$。求第3步中的映射$S$在点$(0, 0)$处的值。
3. 为什么该定理对$F(x) = x^3$在$0$处不成立，其中$m = n = 1$？
:::
