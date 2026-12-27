---
title: 像是代数的
---

一个嵌入给出了$\mathbb{P}^n$的一个紧子集$\varphi_D(X)$。现在我们来证明它是若干个多项式的公共零点集。首先我们说明$\mathbb{P}^n$中的曲线是什么。

## 光滑射影曲线

$X_0, \dots, X_n$中的齐次多项式$G$在$\mathbb{P}^n$中有定义明确的零点集。它在点$q$处的梯度$\nabla G = (\partial G/\partial X_0, \dots, \partial G/\partial X_n)$，由$q$的坐标选取决定到相差一个非零因子。

::: definition def:acrv-projective-curve (光滑射影代数曲线)
设$n \geq 1$。$\mathbb{P}^n$中的**光滑射影代数曲线**是包含多于一个点的连通子集$C \subseteq \mathbb{P}^n$，且满足：

1. $C$是若干个齐次多项式的公共零点集，这些多项式可以一个也没有；
2. 对于每一个$q \in C$，都有$n - 1$个在$C$上消失且在$q$处梯度线性无关的齐次多项式。
:::

::: lean def:acrv-projective-curve
:::

当$n = 1$时，第二个条件为空，$C = \mathbb{P}^1$是唯一的情形。@def:rsurf-projective-curve中$n = 2$的一个光滑射影平面曲线是一个例子，因为由@prop:brc-plane-curve-genus可知它是连通的。

::: lemma lem:acrv-curve-surface (一条光滑曲线是一个曲面) {lean="none: the proof needs charts on a smooth projective curve by the implicit function theorem, and Mathlib has no complex manifold structure on projective space"}
光滑射影代数曲线$C$是一个紧黎曼面，在其上每一点附近，坐标的某个商$X_j/X_k$是一个坐标图。包含映射$C \to \mathbb{P}^n$是一个嵌入。
:::

::: proof
设$q \in C$，并选取$k$满足$X_k(q) \neq 0$。我们使用仿射坐标$x_j = X_j/X_k$、$j \neq k$。设$G_1, \dots, G_{n - 1}$如条件2所述。由欧拉公式@eq:rsurf-euler，每个$\nabla G_i(q)$都与坐标向量$(X_0(q), \dots, X_n(q))$正交，即在$q$处有$\sum_j X_j \, \partial G_i/\partial X_j = 0$。因此，$X_k$的导数是其他导数的组合，且对所有$i$具有相同的系数。故函数$G_1, \dots, G_{n - 1}$在$n$仿射坐标下的雅可比矩阵在$q$处的秩为$n - 1$。

由@thm:implicit-function可知，其在@thm:rsurf-affine-curve证明中的用法表明，$G_1, \dots, G_{n - 1}$在$q$附近的公共零点是映射$\psi$将一个圆盘的像$Z$。其中一个坐标$x_j$是该圆盘的参数。在$q$附近有$C \subseteq Z$，且$\psi(t)$处的点构成$C$，其中函数$H \circ \psi$满足$0$，对应条件1中的多项式$H$。若这些全纯函数中有一个在$q$的参数附近不满足$0$，则$q$是$C$的一个孤立点。这不可能，因为$C$是连通的且包含多个点。因此$C = Z$在$q$附近成立，且$x_j$是一个坐标图。坐标变换是全纯的，因为在$Z$上，任一坐标的商都是参数的全纯函数。作为$\mathbb{P}^n$的闭子集，$C$是紧致的、Hausdorff空间且具有可数基。其中一个坐标构成一个坐标图，因此包含关系是一个浸入。
:::

## 投影到一条直线上

设$\varphi \colon X \to \mathbb{P}^n$全纯且不是常数，设$C = \varphi(X)$，设$L_0, L_1$是$X_j$中的两个线性形式。若$L_0$在$C$上不恒为零，则商$L_1/L_0$是$X$上的亚纯函数$f = (L_1/L_0) \circ \varphi$。它是从子空间$L_0 = L_1 = 0$出发，将$C$投影到$\mathbb{P}^1$上得到的。若$C$不与该子空间相交，则该投影满足一个次数尽可能小的方程。

::: lemma lem:acrv-projection (投影的方程) {lean="none: the proof uses the degree of a holomorphic map and the symmetric functions of a fibre, which Mathlib does not have"}
设$\varphi$、$C$、$L_0$、$L_1$如上，并假设$L_0$在$C$上不恒等于$0$，且$L_0$与$L_1$在$C$上没有公共零点。则$f$不是常数。设$d$为它的次数。对每个线性形式$M$，存在一个齐次多项式
$$ G = M^d + c_1(L_0, L_1) \, M^{d - 1} + \dots + c_d(L_0, L_1) , $$ {#eq:acrv-projection}
其中$c_j$是$j$次二元齐次多项式，且在$C$上取值为零。若$L_0(q) \neq 0$对某点$q \in \mathbb{P}^n$成立，且$p_1, \dots, p_d$是$t = (L_1/L_0)(q)$上纤维$f^{-1}(t)$中的点（按重数重复计数），则
$$ \frac{G}{L_0^d}(q) = \prod_{i = 1}^d \Big( \frac{M}{L_0}(q) - \frac{M}{L_0}(\varphi(p_i)) \Big) . $$ {#eq:acrv-projection-product}
:::

::: proof
假设$f$为常数$c$。则$L_1 = c L_0$在$C$上成立，因此$L_0$在$C$上无零点。所有函数$(X_j/L_0) \circ \varphi$都在$X$上全纯，故为常数，且$\varphi$为常数。这与事实相矛盾。

设 $h = (M/L_0) \circ \varphi$。$h$ 的极点 $p$ 是 $C$ 上 $L_0$ 的零点。在那里 $L_1 \neq 0$，所以 $p$ 是 $f$ 的极点，并且 $h/f = (M/L_1) \circ \varphi$ 在 $f$ 的每个极点附近有界。由 @lem:acrv-symmetric 的第 2 部分，$h$ 在 $f$ 的各纤维上取值的对称函数是 $t$ 的多项式，次数至多为 $j$。把第 $j$ 个乘以 $(-1)^j$，记作 $\tilde{c}_j(t)$。那么 $c_j(L_0, L_1) = L_0^j \, \tilde{c}_j(L_1/L_0)$ 是 $j$ 次齐次多项式。对有限集之外的 $t$，@eq:acrv-projection-product 就是 $\tilde{c}_j$ 的定义。当 $t$ 趋于其余的点 $t_0 \in \mathbb{C}$ 之一时，由 @thm:rsurf-local-normal-form，$t$ 上纤维中的点按重数趋于 $t_0$ 上的纤维中的点。两边都连续，所以对每个 $t \in \mathbb{C}$，@eq:acrv-projection-product 成立。它在满足 $L_0(q) \neq 0$ 的点 $q \in C$ 处表明 $G = 0$，因为这时对某个 $i$ 有 $q = \varphi(p_i)$。$C$ 的其他点是 $L_0$ 的零点的有限多个像，而 $G$ 由连续性在那里为零。
:::

当某个$\varphi(p_i)$与$q$的投影相同且$M/L_0$的值相同时，其乘积为$0$。下一个证明选择$M$使得这种情况不会发生（@fig:acrv-projection）。

::: figure fig:acrv-projection {fig=g6-acrv-projection width=0.95}
投影可以产生奇点。（a）扭曲三次曲线$(s, s^2, s^3)$对于$|s| \leq 1.35$，以及穿过其两个点的虚线$s = \pm 1$。灰色曲线是它的底面投影。（b）沿这条线方向的投影。两个点有相同的像，像$y^2 = x^3 + x^2$在$x = s^2 - 1$处与$y = s^3 - s$相交，该点有两个分支。
:::

## 定理

::: theorem thm:acrv-algebraic (紧致黎曼面是代数曲线。) {lean="none: the proof uses embeddings into projective space by very ample divisors, which rest on the Riemann-Roch theorem that Mathlib does not have"}
设$X$为一个紧致黎曼面。

1. 对每个非常值的全纯映射$\varphi \colon X \to \mathbb{P}^n$，$\varphi(X)$是那些在它上面取值为零的齐次多项式的公共零点集。
2. 如果$\varphi$是嵌入，则$C = \varphi(X)$是一个光滑射影代数曲线，且$\varphi \colon X \to C$是双全纯的。
3. 若$X$的亏格为$g$，则$X$与$\mathbb{P}^{g + 1}$中的一条光滑射影代数曲线双全纯等价。
:::

::: proof
*第一部分.* 设 $C = \varphi(X)$ 和 $q \notin C$。我们需要一个齐次多项式 $G$，它在 $C$ 上消失，而在 $q$ 处不消失。我们选取三个线性形式。下面每个条件排除了线性形式空间中有限多个非零线性形式的零点，因此可以满足。

- 取$L_0$满足$L_0(q) \neq 0$，且在$C$的一个点处有$L_0 \neq 0$。则$L_0$在$C$上有有限个零点。
- 取$L_1$在这些零点处都不等于$0$。这样得到$f$、$d$和$t = (L_1/L_0)(q)$如@lem:acrv-projection所述，以及$t$上的纤维$p_1, \dots, p_d$。
- 点$\varphi(p_i)$与$q$都不同。取$M$，使它对每个$i$满足$(M/L_0)(\varphi(p_i)) \neq (M/L_0)(q)$。

对于这个$M$，@eq:acrv-projection-product右边不是$0$。所以$G(q) \neq 0$。

*第二部分。* 作为$X$的像，$C$是连通的，且包含多于一个点。@def:acrv-projective-curve的条件1即第一部分。设$q = \varphi(p)$。取$L_0$满足$L_0(q) \neq 0$。由于$\varphi$是浸入，某个函数$(X_j/L_0) \circ \varphi$在$p$处导数非零。因此可以取$L_1$，使它与$L_0$在$C$上没有公共零点，且$f$在$p$处导数非零。$f$在$f(p)$上的纤维是$p_1 = p$（重数为$1$）和不同于$p$的点$p_2, \dots, p_d$。由于$\varphi$是单射，对$i \geq 2$有$\varphi(p_i) \neq q$。设线性形式$M$满足
$$ (M/L_0)(\varphi(p_i)) \neq (M/L_0)(q) , \qquad i = 2, \dots, d . $$ {#eq:acrv-good-form}
在@eq:acrv-projection中，我们把$G$看作关于$L_0, L_1, M$的多项式求导。在$q$处，由@eq:acrv-projection-product，关于$M$的导数等于$L_0(q)^{d - 1}$乘以多项式$\prod_i (T - (M/L_0)(\varphi(p_i)))$在$T = (M/L_0)(q)$处的导数。这是一个单根，所以该导数是一个数$e \neq 0$。由链式法则，$\nabla G(q)$等于$e \nabla M$与$\nabla L_0$和$\nabla L_1$的一个线性组合之和。

形式$L_0, L_1$是独立的，因为$f$不是常数。形式$M$中带有@eq:acrv-good-form的那些，位于有限多个真子空间之外。因此我们可以依次选择$M_1, \dots, M_{n - 1}$，每一个都满足@eq:acrv-good-form，且位于$L_0, L_1$以及之前所有形式的张成空间之外。属于它们的$n - 1$多项式在$q$处的梯度是独立的。这是条件2。

由@lem:acrv-curve-surface可知，$C$是一个黎曼面，其坐标商作为图表，因此$\varphi \colon X \to C$是全纯的。它是一一对应的，所以由@thm:rsurf-local-normal-form可知它是双全纯的。

*第三部分。* 这是在$\mathbb{P}^{g + 1}$中对@thm:acrv-very-ample所作的嵌入的第二部分。
:::

该证明不涉及仿射零集的闭包。当$C$位于一个超平面内时，该证明同样成立。对于$n = 1$，第二部分无需选择。

::: corollary cor:acrv-rational-functions (曲线上的函数) {lean="none: the proof uses the theorem that a compact Riemann surface is an algebraic curve, which Mathlib does not have"}
设$X$嵌入$\mathbb{P}^n$为$C$。$C$上的每个亚纯函数都是两个同次齐次多项式的商$R/S$的限制，其中$S$在$C$上不恒等于$0$。
:::

::: proof
设$L_0$、$L_1$、$f$和$d$如某点处第2部分的证明中那样。选取$f$在$\mathbb{C}$的一个点上的纤维，它含$d$个不同的点。它们在$\mathbb{P}^n$中的像各不相同，因此存在一个线性形式$M$，使得$w = (M/L_0) \circ \varphi$在此处取$d$个不同的值。由@thm:acrv-primitive可知，每个亚纯函数都是$L_1/L_0$和$M/L_0$的有理表达式。用$L_0$的幂清除分母。
:::

对于$n = 2$方程可以显式表示。

::: lemma lem:acrv-plane-image (嵌入平面) {lean="none: the proof uses the theorem that a compact Riemann surface is an algebraic curve and the equation of a projection, which Mathlib does not have"}
设$\varphi \colon X \to \mathbb{P}^2$是紧黎曼曲面的嵌入，且$L_0, L_1$和$d$如@lem:acrv-projection所述。则$\varphi(X)$是光滑的射影平面曲线，次数为$d$。
:::

::: proof
设$M$是与$L_0, L_1$线性无关的线性形式，设$G$是次数为$d$的多项式@eq:acrv-projection。

*$G$的零点集是$C$。* 设$G(q) = 0$。若$L_0(q) \neq 0$，则由@eq:acrv-projection-product可知，存在某个$\varphi(p_i)$，其$L_1/L_0$和$M/L_0$的值与$q$相同，因此$q = \varphi(p_i)$。若$L_1(q) \neq 0$，则交换$L_0$与$L_1$的角色。这得到相同的$G$：两个多项式除以$L_1^d$后，都是纤维上$(M/L_1)(q) - (M/L_1)(\varphi(p_i))$的乘积，其中$L_0$和$L_1$均不是$0$。若$L_0(q) = L_1(q) = 0$，则$M(q) \neq 0$且$G(q) = M(q)^d \neq 0$。

*两个选择给出相同的曲线和多项式。* 设$P(x, y)$为$G$在$L_0 = 1$、$L_1 = x$、$M = y$处的值。在$f$的一个含$d$个不同点的纤维上，函数$w = (M/L_0) \circ \varphi$取$d$个不同的值，因为$L_1/L_0$和$M/L_0$确定一个点。由@thm:acrv-primitive知，关于$f$和$w$的多项式在$y$中的次数为$d$，它整除$P$，且$P$的首项为$y^d$。因此，$P$就是这个多项式乘上一个常数。设$G'$属于另一组选择$L_0', L_1', M'$。$G'$的次数是$L_0'$在$C$上的零点个数（计重数）。它等于$L_0'/L_0$的除子次数加上$L_0$的个数，因此为$d$。多项式$G'$在$C$上为零，所以由$L_0 = 1$，它是$P$的倍数，次数至多为$d$。因此$G'$是$G$的一个常数倍。

*梯度。* 设$q = \varphi(p)$。如同@thm:acrv-algebraic的第2部分中那样，存在一组选择$L_0', L_1'$，使得$f'$在$p$处的导数非零。任何与它们线性无关的$M'$都满足@eq:acrv-good-form，因为纤维中的其他点取相同的$L_1'/L_0'$值，且不同于$q$。因此$\nabla G'(q) \neq 0$，且$\nabla G(q) \neq 0$。
:::

## 两个一般定理

@thm:acrv-algebraic是关于任意维复空间的两个定理的一个特例。我们不加证明地叙述这两个定理，本章中没有任何证明用到它们。Chow定理说，$\mathbb{P}^n$中每个局部是全纯函数零点集的闭集，都是齐次多项式的零点集[@chow1949]。Serre定理因其论文题目GAGA而得名，它把射影簇上的相干层与该簇上的相干解析层作比较。这两种理论是一致的[@serre1956]。

::: check chk:acrv-algebraic
1. 对于$X = \mathbb{P}^1$和$\varphi = (1 : z : z^2)$，取$L_0 = X_0$、$L_1 = X_2$和$M = X_1$。求$d$以及多项式$G$。
2. 为何在这个例子中不能选用$L_0 = X_0$、$L_1 = X_1$？
3. 找出两个在扭曲三次曲线$(1 : z : z^2 : z^3)$上恒为零且在$(1 : 0 : 0 : 0)$处梯度线性无关的齐次多项式。
:::
