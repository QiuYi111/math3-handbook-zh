---
title: 基本群
---

两个以$x_0$为基点的环路的乘积仍是以$x_0$为基点的环路。因此，@prop:fgrp-path-laws中的法则使同一点的环路类构成一个群。本节定义这个群，说明它在同构意义下不依赖于基点，并计算凸集的这个群。

## 环路群

::: definition def:fgrp-fundamental-group (基本群)
设$x_0 \in X$。**基本群**$\pi_1(X, x_0)$是$x_0$处闭路$f$的道路类$[f]$的集合，其乘积为$[f] [g] = [f \cdot g]$。
:::

::: theorem thm:fgrp-group (基本群是一个群)
$\pi_1(X, x_0)$是一个群。它的单位元是常值环路$c_{x_0}$的类，$[f]$的逆元是$[\bar{f}]$。
:::

::: proof
由@lem:fgrp-product-classes可知，乘积是良定义的；当$f$和$g$都是环路时，$f \cdot g$是以$x_0$为基点的环路。@prop:fgrp-path-laws的第1部分给出结合律，第2部分说明$[c_{x_0}]$是单位元，第3部分说明$[\bar{f}]$是$[f]$的逆元。
:::

环路类的幂是把环路重复若干次得到的环路类。例如当$n \ge 1$时，由@exr:fgrp-power-degree可得$[\omega_1]^n = [\omega_n]$在$\pi_1(S^1, (1, 0))$中。该群不一定是阿贝尔群。第3章表明，八字形空间的群中，两个圆给出的类不交换。

::: example ex:fgrp-convex (凸集)
设$C \subseteq \mathbb{R}^n$为凸集，且$x_0 \in C$。由@sec:fgrp-path-homotopy的直线同伦可知，任意两个以$x_0$为基点的环路都是路径同伦的。因此$\pi_1(C, x_0)$是平凡群。这对$\mathbb{R}^n$和圆盘$D^n$都成立。
:::

## 换基点

设$h$是从$x_0$到$x_1$的一条路径。以$x_0$为基点的环路$f$给出以$x_1$为基点的环路$\bar{h} \cdot f \cdot h$：沿$h$回到$x_0$，走$f$，再沿$h$返回（@fig:fgrp-basepoint）。由@prop:fgrp-path-laws的第1部分可知，多条路径乘积中的括号不改变路径类，因此我们省略括号。

::: figure fig:fgrp-basepoint {fig=g5-fgrp-basepoint width=0.7}
沿从$x_0$到$x_1$的道路$h$改变基点。圆环上$x_0$处的闭路$f$绕洞一周。$x_1$处的闭路$\bar{h} \cdot f \cdot h$先沿$\bar{h}$从$x_1$到$x_0$，再走$f$，然后沿$h$回到$x_1$。它画在$h$的一侧稍偏处，以便能看清沿$h$的两次走法。
:::

::: theorem thm:fgrp-basepoint (换基点)
设$h$是从$x_0$到$x_1$的一条路径。该规则
$$ \beta_h [f] = [\bar{h} \cdot f \cdot h] $$
是一个良定义的同构 $\beta_h \colon \pi_1(X, x_0) \to \pi_1(X, x_1)$。它仅依赖于 $h$的路径类。
:::

::: proof
由@lem:fgrp-product-classes可知，类$[\bar{h} \cdot f \cdot h]$只依赖于$[f]$和$[h]$。由@prop:fgrp-path-laws，
$$ \beta_h [f] \, \beta_h [g] = [\bar{h} \cdot f \cdot h \cdot \bar{h} \cdot g \cdot h] = [\bar{h} \cdot f \cdot c_{x_0} \cdot g \cdot h] = [\bar{h} \cdot f \cdot g \cdot h] = \beta_h ([f] [g]) , $$
所以$\beta_h$是一个同态。相同的法则给出$\beta_{\bar{h}} \beta_h [f] = [h \cdot \bar{h} \cdot f \cdot h \cdot \bar{h}] = [f]$，同样$\beta_h \beta_{\bar{h}}$是$\pi_1(X, x_1)$的单位元。因此$\beta_h$是与$\beta_{\bar{h}}$互为逆映射的同构。
:::

**换基点**是同构$\beta_h$。如果$X$是路径连通的，那么所有点处的群$\pi_1(X, x_0)$都同构，我们常把其中任何一个记作$\pi_1(X)$。这个同构依赖于$h$的路径类。如果$h'$是另一条从$x_0$到$x_1$的路径，且$\gamma = [\bar{h} \cdot h']$是$x_1$处的一个环路类，那么$\beta_{h'}[f] = \gamma^{-1} \, \beta_h[f] \, \gamma$。因此$\beta_h$和$\beta_{h'}$相差一个共轭；当群是阿贝尔群时，这个共轭是恒等映射（@exr:fgrp-abelian-basepoint）。

## 单连通空间

::: definition def:fgrp-simply-connected (单连通空间)
**单连通空间**是路径连通的空间$X$，并且对某个点$x_0$，$\pi_1(X, x_0)$是平凡的；于是由@thm:fgrp-basepoint可知，对每个点都是平凡的。
:::

由@ex:fgrp-convex可知凸集是单连通的，星形集也是（@exr:fgrp-star-shaped）。在单连通空间中，端点相同的任意两条路径都是路径同伦的（@exr:fgrp-simply-connected-paths）。第2.4节说明每个可缩空间都是单连通的，第2.6节指出当$n \ge 2$时球面$S^n$也是。圆和环面不是单连通的，第2.5节将证明这一点。

这个群只看到基点所在的路径分量。设$C$是$X$中与$x_0$有路径相连的点的集合。以$x_0$为基点的环路像也是路径连通的，且包含$x_0$，所以像在$C$中。这样的环路的路径同伦也是一样，因为$I \times I$是路径连通的。所以以$x_0$为基点的每个环路都在$C$中，在$X$中可缩的环路也在$C$中可缩。因此，$C$的包含映射诱导了从$\pi_1(C, x_0)$到$\pi_1(X, x_0)$的同构。例如，设$X$是一个圆与其外一点$y$的并集。则$\pi_1(X, y)$是平凡群，而第2.5节表明，当$x_0$是圆上的点时，$\pi_1(X, x_0) \cong \mathbb{Z}$。

空间中所有点对之间的所有道路类，在@eq:fgrp-product的乘积与@prop:fgrp-path-laws之下构成一个广群。它称为$X$的基本广群，F6 将其作为广群的例子。群$\pi_1(X, x_0)$由从$x_0$到$x_0$的箭头组成，而$\beta_h$是由箭头$[h]$给出的共轭。广群同时保留所有基点的信息，第3章用它来证明 van Kampen 定理。

::: check chk:fgrp-group
1. 当$X$是一个点时，$\pi_1(X, x_0)$是什么？当$X = \mathbb{R}^2 \setminus \{ (x, 0) : x \le 0 \}$时呢？
2. 设$h$为在$x_0$处的常路径。$\beta_h$是什么？
3. 设$X$是平面上两个不相交的闭圆盘的并集。$X$是否单连通？$\pi_1(X, x_0)$在每一点是否平凡？
:::
