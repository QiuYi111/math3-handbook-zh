---
title: 态射
---

仿射代数簇之间的多项式映射把多项式函数拉回为多项式函数。对拟射影代数簇，我们就把这一性质作为定义。用开集上的函数代替坐标环，因为射影代数簇在整个空间上的函数可能太少。

::: definition def:mrat-morphism (簇的态射)
设$X$和$Y$是拟射影代数簇。**代数簇的态射**$\varphi : X \to Y$是一个连续映射，它具有如下性质：对每个开集$V \subseteq Y$和每个$f \in \mathcal{O}_Y(V)$，函数$\varphi^*f = f \circ \varphi$在$\varphi^{-1}(V)$上是正则的。如果映射的逆映射也是态射，就称它为*同构*。
:::

::: lean def:mrat-morphism
:::

恒等映射和态射的复合都是态射。子代数簇的包含映射是态射。到子代数簇$Y \subseteq \mathbb{P}^m$的映射是到$Y$的态射，当且仅当它是到$\mathbb{P}^m$的态射。原因是：在$Y$的开子集上的正则函数，在每一点附近都是一个齐次式的商限制到该开子集。态射性是局部性质：如果$X$有一个开覆盖，使得$\varphi$在每个覆盖集上的限制都是态射，那么$\varphi$是态射。

## 映射到仿射簇

若目标是$\mathbb{A}^m$的闭子集，则只需检验坐标。

::: proposition prop:mrat-to-affine (映射到仿射簇) {lean="none: the Lean files define morphisms of quasi-projective varieties, but Mathlib has no regular functions on them that would give the bijection with homomorphisms of rings"}
设$X$是拟射影代数簇，$Y \subseteq \mathbb{A}^m$是闭子集，$\varphi : X \to Y$是一个映射，其坐标为$\varphi_1, \dots, \varphi_m : X \to k$。

1. $\varphi$是态射当且仅当所有$\varphi_i$都是$X$上的正则函数。
2. $\varphi \mapsto \varphi^*$是从态射$X \to Y$到$k$-代数同态$k[Y] \to \mathcal{O}_X(X)$的双射。
:::

证明是@exr:mrat-to-affine。当$X$是仿射的，我们有$\mathcal{O}_X(X) = k[X]$。所以由第1部分，仿射代数簇之间的态射就是@def:avar-polynomial-map中的多项式映射，第2部分就是@thm:avar-pullback。

"在某个$\mathbb{A}^n$中闭"这一性质取决于嵌入。从现在起，如果拟射影代数簇与某个$\mathbb{A}^n$的闭子集同构，就称它是*仿射的*。对这样的$X$，我们记$k[X] = \mathcal{O}_X(X)$。

::: proposition prop:mrat-affine-basis (仿射开集) {lean="none: Mathlib has no affine open subsets of quasi-projective varieties, so the basis of the topology has no statement there"}
1. 设$X$是仿射的且$f \in k[X]$。则开集$D(f)$是仿射的。
2. 在每个拟射影代数簇中，仿射开集构成拓扑的一组基。
:::

::: proof
1. 设$X \subseteq \mathbb{A}^n$是闭的。由@prop:avar-principal，$p \mapsto (p, 1/f(p))$是从$D(f)$到@eq:avar-xf的闭子集$X_f \subseteq \mathbb{A}^{n + 1}$的双射。它的坐标在$D(f)$上是正则的，所以由@prop:mrat-to-affine它是态射。逆映射丢掉最后一个坐标，所以它也是态射。
2. 设$X$是射影代数簇$Z$中的开集。集合$X \cap U_i$覆盖$X$，并且$X \cap U_i$是仿射代数簇$Z \cap U_i$中的开集。所以它的开子集是$Z \cap U_i$的主开集之并，而由第1部分，这些主开集是仿射的。
:::

## 由齐次式给出的映射

::: proposition prop:mrat-forms (映射到射影空间) {lean="none: Mathlib has no morphisms of quasi-projective varieties given by forms, so the local description of a morphism to P^m has no statement there"}
设$X \subseteq \mathbb{P}^n$为一个拟射影簇。

1. 设$F_0, \dots, F_m$是次数相同的齐次式，在$X$上没有公共零点。则$p \mapsto [F_0(p) : \dots : F_m(p)]$是一个态射$X \to \mathbb{P}^m$。
2. 设$\varphi : X \to \mathbb{P}^m$是一个态射。则$X$的每一点在$X$中都有一个开邻域，使$\varphi$在该邻域上由第1部分中那样的一族齐次式给出。
:::

::: proof
1. $p$的坐标中有一个因子$\lambda$，它在所有$F_i(p)$中给出相同的因子$\lambda^d$，所以映射是良定义的。开集$X_i = X \setminus V(F_i)$覆盖$X$。这个映射把$X_i$送到$\mathbb{P}^m$的那一块$U_i \cong \mathbb{A}^m$，坐标为$F_j/F_i$。这些坐标在$X_i$上是正则的，所以该映射在每个$X_i$上都是态射。
2. 设$\varphi(p) \in U_i$。$\varphi$在$U_i$中的坐标是$\varphi^{-1}(U_i)$上的正则函数。所以在$p$附近，对$j \ne i$，它们是分式$G_j/H_j$，其中$\deg G_j = \deg H_j$。设$H$是所有$H_j$的乘积。那么在$p$附近，分式$F_i = H$和$F_j = HG_j/H_j$次数相同，并且都给出$\varphi$。
:::

::: example ex:mrat-circle (圆是一条射影直线)
设$\operatorname{char} k \ne 2$，且设$C \subseteq \mathbb{P}^2$为圆锥曲线$x^2 + y^2 = z^2$。形式$s^2 - t^2$、$2st$、$s^2 + t^2$无公共零点，因此给出一个态射$\psi : \mathbb{P}^1 \to C$。在另一方向上
$$ \varphi : C \to \mathbb{P}^1 , \qquad \varphi([x : y : z]) = [x + z : y] = [y : z - x] . $$
这两个表达式在 $C$ 上一致，因为 $(x + z)(z - x) = y^2$。若 $x + z = y = z - x = 0$，则 $x = y = z = 0$。所以两者总有一个有定义，从而 $\varphi$ 是态射。复合都是恒等映射。首先，若 $s \ne 0$，则 $\varphi(\psi([s : t])) = [2s^2 : 2st] = [s : t]$。反向地，若 $x + z \ne 0$，则由 $y^2 = (x + z)(z - x)$ 得 $\psi([x + z : y]) = [2x(x + z) : 2y(x + z) : 2z(x + z)] = [x : y : z]$。其余的点 $[0 : 1]$ 和 $[-1 : 0 : 1]$ 互相对应。所以 $C$ 同构于 $\mathbb{P}^1$。
:::

@prop:pvar-conic-line给出了从$\mathbb{P}^1$到圆锥曲线$xz = y^2$的双射。在任意特征下（@exr:mrat-conic），它都是同构。

::: pitfall pit:mrat-bijective (一个双射态射不必是同构。)
从$\mathbb{A}^1$到尖点三次曲线的映射$t \mapsto (t^2, t^3)$是一个双射态射。它是同胚，因为在两条曲线上，除整条曲线外，闭集都是有限集（@prop:avar-plane-closed）。但它的逆映射不是态射（@ex:avar-cusp）。要证明一个同构，就要写出逆映射，并验证它在每一点处都是正则的。
:::

## 不含原点的平面

$\mathbb{A}^1$中去掉一个点后剩下的部分是仿射的。在平面上，这不再成立。

::: proposition prop:mrat-punctured (去掉原点的平面) {lean="none: the regular functions on the punctured plane need Hartogs-type extension over the ring k[x, y], which Mathlib does not have for varieties"}
设$U = \mathbb{A}^2 \setminus \{ (0, 0) \}$。$U$上的每个正则函数都是$k[x, y]$中某个多项式的限制。$U$不是仿射的。
:::

::: proof
集合 $U$ 是 $D(x)$ 和 $D(y)$ 的并（@fig:mrat-punctured）。设 $f \in \mathcal{O}_U(U)$。由 @thm:mrat-affine-regular，我们有 $f = g/x^m$ 在 $D(x)$ 上成立，$f = h/y^n$ 在 $D(y)$ 上成立，其中 $g$ 和 $h$ 是多项式。在 $D(xy)$ 上两者都成立，所以那里有 $y^ng = x^mh$。这个集合在 $\mathbb{A}^2$ 中稠密，所以 $y^ng = x^mh$ 在 $k[x, y]$ 中成立。由唯一分解，$x^m$ 整除 $g$。因此 $f$ 在 $D(x)$ 上等于多项式 $g/x^m$，再由 @lem:mrat-continuous，在 $U$ 上也成立。

设$j : U \to \mathbb{A}^2$为包含映射。我们已证明$j^* : k[x, y] \to \mathcal{O}_U(U)$是同构。若$U$是仿射的，则$j$是仿射簇间的态射，其拉回是同构。于是由@thm:avar-pullback，$j$是同构。但$j$不是满射。
:::

::: figure fig:mrat-punctured {fig=g7-mrat-punctured width=0.95}
去掉竖直轴的平面、去掉水平轴的平面，以及它们的并集$U$。前两个集合是仿射的。在$D(x)$上允许分母$x^m$，在$D(y)$上允许分母$y^n$，而在并集上两者都不允许。
:::

因此，平面上在某点附近正则的函数，在该点也正则。在复分析中，两个变量的全纯函数也是如此。

::: check chk:mrat-morphisms
1. $[x : y] \mapsto [x^2 : xy]$如所写是否为$\mathbb{P}^1$上的态射？它在$x \ne 0$上给出的映射，是否为$\mathbb{P}^1$上某个态射的限制？
2. 证明$[x : y : z] \mapsto [y : x]$是从$\mathbb{P}^2 \setminus \{ [0 : 0 : 1] \}$到$\mathbb{P}^1$的态射。
3. 哪个态射$\mathbb{A}^1 \setminus \{ 0 \} \to \mathbb{A}^2$的像是双曲线$xy = 1$？为什么它到其像上是同构？
:::
