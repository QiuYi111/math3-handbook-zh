---
title: 诱导同态
---

一个映射把环路映为环路，把路径同伦映为路径同伦。因此它诱导基本群的同态。本节证明这些同态的规则。有了它们，同伦等价的空间具有同构的基本群，乘积空间的群是各空间群的乘积。本节中，$f$和$g$是映射，$\gamma$和$\delta$是环路。

## 映射的同态性

::: definition def:fgrp-induced (诱导同态)
设$f \colon X \to Y$是映射，且$x_0 \in X$。**诱导同态** $f_* \colon \pi_1(X, x_0) \to \pi_1(Y, f(x_0))$是$f_*[\gamma] = [f \circ \gamma]$。
:::

这个规则是明确定义的：如果$H$是从$\gamma$到$\gamma'$的路径同伦，那么$f \circ H$是从$f \circ \gamma$到$f \circ \gamma'$的路径同伦。它是一个同态，因为$f \circ (\gamma \cdot \delta) = (f \circ \gamma) \cdot (f \circ \delta)$由@eq:fgrp-product得出。由$(g \circ f) \circ \gamma = g \circ (f \circ \gamma)$和$\mathrm{id} \circ \gamma = \gamma$直接可得两个结论：
$$ (g \circ f)_* = g_* \circ f_* , \qquad (\mathrm{id}_X)_* = \mathrm{id} . $$ {#eq:fgrp-functor}
在F6的语言中，$\pi_1$是从带有选定点的空间到群的函子，它把保持选定点的映射映到群同态。同胚$f$有逆映射$g$，且@eq:fgrp-functor给出$g_* f_* = \mathrm{id}$和$f_* g_* = \mathrm{id}$。因此，同胚的空间有同构的基本群。

这些规则已经表明，有些映射并不存在。设$A \subseteq X$，包含映射为$i \colon A \to X$，并设$r \colon X \to A$是一个收缩映射（@def:htpy-retraction）。那么$r \circ i = \mathrm{id}_A$，所以对每个$a_0 \in A$，在$\pi_1(A, a_0)$上都有$r_* i_* = \mathrm{id}$。因此$i_*$是单射，$r_*$是满射。第2.6节用这个结论讨论了圆盘及其边界圆周的情形。对于环面，圆周$A = S^1 \times \{ (1, 0) \}$是一个收缩核，这由投影$(z, z') \mapsto (z, (1, 0))$得到。因此，经线的包含映射诱导出一个单射同态，正如第2.5节所确认的：它是从$\mathbb{Z}$到$\mathbb{Z}^2$的映射$m \mapsto (m, 0)$。

## 同伦映射

设$F$是从$f$到$g \colon X \to Y$的同伦，且设$x_0 \in X$。路径$h(t) = F(x_0, t)$是基点的轨迹，从$f(x_0)$到$g(x_0)$。两个同态$f_*$和$g_*$分别进入两点处的群，轨迹将它们进行比较。

::: theorem thm:fgrp-homotopy-invariance (同伦不变性) {lean="none: Mathlib has the equivalence of fundamental groupoids of a homotopy equivalence, but not the isomorphism of the fundamental groups"}
1. 设$F$是从$f$到$g \colon X \to Y$的同伦，并设$h(t) = F(x_0, t)$。那么作为从$\pi_1(X, x_0)$到$\pi_1(Y, g(x_0))$的同态，有$g_* = \beta_h \circ f_*$。
2. 如果$f \colon X \to Y$是同伦等价，那么对于每个$x_0 \in X$，$f_* \colon \pi_1(X, x_0) \to \pi_1(Y, f(x_0))$是同构。
:::

::: proof
1. 设$\gamma$是点$x_0$处的环，并令$G(s, t) = F(\gamma(s), t)$。这是一个映射$I \times I \to Y$，它把正方形的底边映到$f \circ \gamma$，顶边映到$g \circ \gamma$，两条竖直边都映到$h$。在凸正方形中，沿底边再沿右边上升的路径与沿左边上升再沿顶边的路径有相同的起点$(0, 0)$和终点$(1, 1)$。因此由@def:fgrp-path-homotopy后的说明，它们是路径同伦的。与$G$复合得到$(f \circ \gamma) \cdot h \simeq_p h \cdot (g \circ \gamma)$。在左边乘以$\bar{h}$并用@prop:fgrp-path-laws，得$g \circ \gamma \simeq_p \bar{h} \cdot (f \circ \gamma) \cdot h$。这说明$g_*[\gamma] = \beta_h f_*[\gamma]$。
2. 设 $g \colon Y \to X$，并设 $g f \simeq \mathrm{id}_X$ 和 $f g \simeq \mathrm{id}_Y$。令 $x_1 = g f(x_0)$。由第1部分及 @eq:fgrp-functor，得 $g_* f_* = (g f)_* = \beta_h$ 对于路径 $h$成立，这由 @thm:fgrp-basepoint 知是同构。这里 $f_*$ 从 $x_0$ 出发，而 $g_*$ 从 $\pi_1(Y, f(x_0))$ 到 $\pi_1(X, x_1)$。因此 $g_*$ 是满射。同样地，$f_* g_* = (f g)_*$，其中 $f_*$ 现在位于点 $x_1$，是同构，所以 $g_*$ 是单射。因此 $g_*$ 是同构，且 $f_* = g_*^{-1} \beta_h$ 也是同构。
:::

第2部分需要小心处理基点。映射$g$不一定把$f(x_0)$送回$x_0$，所以$g_*$和$f_*$的逆映射位于不同的点，而$\beta_h$把它们联系起来。

::: corollary cor:fgrp-contractible (可缩空间)
一个可缩空间是单连通的。
:::

::: proof
设$X$是可缩的。由@def:htpy-contractible，存在映射$f \colon X \to \{ * \}$和$g \colon \{ * \} \to X$满足$g f \simeq \mathrm{id}_X$。设$H$是从$\mathrm{id}_X$到$g f$的同伦。对每个$x$，路径$t \mapsto H(x, t)$连接$x$与点$g(*)$，因此$X$是道路连通的。由@thm:fgrp-homotopy-invariance的第2部分，$\pi_1(X, x_0)$同构于一个点的群，而这个群是平凡的。
:::

所以第一章的每一个不变量现在都有一个群。由@prop:htpy-punctured-space，$\pi_1(\mathbb{R}^n \setminus \{ 0 \}) \cong \pi_1(S^{n-1})$。由@ex:htpy-mobius，莫比乌斯带具有圆的群，由@ex:htpy-letters，每个大写字母具有点、圆或八字形的群。

## 乘积

设$\mathrm{pr}_X \colon X \times Y \to X$和$\mathrm{pr}_Y \colon X \times Y \to Y$为两个投影。

::: proposition prop:fgrp-product (积空间的基本群) {lean="none: Mathlib has the product of fundamental groupoids, but not the isomorphism of the fundamental groups"}
设$x_0 \in X$和$y_0 \in Y$。映射
$$ \pi_1(X \times Y, (x_0, y_0)) \to \pi_1(X, x_0) \times \pi_1(Y, y_0) , \qquad [\gamma] \mapsto ((\mathrm{pr}_X)_* [\gamma], (\mathrm{pr}_Y)_* [\gamma]) $$
是一个同构。
:::

::: proof
它是同态，因为两个分量都是同态。由@thm:spq-product-universal，映入$X \times Y$的映射等价于一对映射，分别映入每个因子。所以点$(x_0, y_0)$处的环$\gamma$是一对环$(\alpha, \beta)$，分别位于点$x_0$和点$y_0$处；而$X \times Y$中的路径同伦也是一对路径同伦。环$(\alpha, \beta)$映到$([\alpha], [\beta])$，所以这个映射是满射。如果$\alpha \simeq_p c_{x_0}$通过$H$与常值环路径同伦，且$\beta \simeq_p c_{y_0}$通过$G$与常值环路径同伦，那么$(H, G)$是从$(\alpha, \beta)$到常值环的路径同伦。因此核是平凡的。
:::

该命题将环面$T^2 \cong S^1 \times S^1$简化为圆，第二章第5节对此进行了论述。

::: check chk:fgrp-functor
1. 设$f \colon X \to Y$是常值映射。$f_*$是什么？
2. 设$i \colon S^1 \to \mathbb{R}^2$是包含映射。$i_*$是什么？你能由此断定$\pi_1(S^1)$是平凡的吗？
3. 设$F(z, t) = e^{2\pi i t} z$是$S^1 \subseteq \mathbb{C}$上从$\mathrm{id}$到$\mathrm{id}$的同伦。基点$1$的轨迹$h$是什么？@thm:fgrp-homotopy-invariance的第1部分在这里说明了什么？
:::
