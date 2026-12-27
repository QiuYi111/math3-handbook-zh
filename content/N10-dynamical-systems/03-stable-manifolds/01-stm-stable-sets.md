---
title: 不动点的稳定集
---

映射的鞍点吸引一些点，排斥另一些点。Hartman–Grobman定理说明了是哪些点：在鞍点附近，一个同胚把轨道趋于鞍点的点映到导数的稳定子空间上。本节为映射定义这些集合，说明全局集合如何由局部部分拼成，并计算一个例子，其中稳定集是抛物线。

## 稳定集与不稳定集

本章中，$f$是从开集$W \subseteq \mathbb{R}^n$到开集的$C^1$微分同胚，$p \in W$是$f$的不动点。与流的情形（@def:lzn-stable-set）一样，$p$的*稳定集*是
$$ W^s(p) = \{ x : f^k(x) \text{ is defined for all } k \ge 0 \text{ and } f^k(x) \to p \} , $$
而*不稳定集*$W^u(p)$是$p$关于$f^{-1}$的稳定集。对$p$的邻域$U$，*局部稳定集*$W^s_U(p)$是由满足以下条件的点$x \in U$组成的集合：对一切$k \ge 0$都有$f^k(x) \in U$。*局部不稳定集*$W^u_U(p)$是$f^{-1}$的局部稳定集。

两个集合都是不变的：若$x \in W^s(p)$，则$f(x)$以及有定义时的$f^{-1}(x)$都在$W^s(p)$中。对双曲线性映射$A$，@prop:hgr-splitting说明$W^s(0) = E^s$和$W^u(0) = E^u$。对汇点，$W^s(p)$是吸引域，包含$p$的一个邻域（@prop:hgr-sink），并且$W^u(p) = \{ p \}$。

局部集是可以在$p$附近研究的部分，全局集由它拼成。用$f^{-k}(S)$表示满足以下条件的点$x$的集合：$f(x), \dots, f^k(x)$都有定义，且$f^k(x) \in S$。

::: proposition prop:stm-global (由局部得到全局)
设$U$是$p$的邻域，且对每个$x \in W^s_U(p)$都有$f^k(x) \to p$。则
$$ W^s(p) = \bigcup_{k \ge 0} f^{-k}\big( W^s_U(p) \big) , $$ {#eq:stm-global}
且这些并集递增。对$W^u(p)$也同样成立，只需用$f^k$代替$f^{-k}$，此时对每个$x \in W^u_U(p)$都有$f^{-k}(x) \to p$。
:::

::: proof
设$x \in W^s(p)$。由于$f^k(x) \to p$，且$U$是$p$的邻域，所以存在$N$，使得对所有$k \ge N$，都有$f^k(x) \in U$，因此$f^N(x) \in W^s_U(p)$。反之，若$f^N(x) \in W^s_U(p)$，则由关于$U$的假设，得$f^{N + k}(x) \to p$，所以$x \in W^s(p)$。这个并集是递增的，因为$f$把$W^s_U(p)$映到自身，所以$f^{-k}(W^s_U(p)) \subseteq f^{-(k+1)}(W^s_U(p))$。关于$W^u(p)$的结论就是关于$f^{-1}$的结论。
:::

关于$U$的假设不能去掉：如果$U$含有另一个不动点$q$，那么$q \in W^s_U(p)$，但$q \notin W^s(p)$。对双曲不动点，@thm:stm-unstable-manifold给出满足该条件的小邻域$U$，在这些邻域上，局部集合是函数的图像。全局集合于是是这些图像的像的递增并集。它们可能弯曲、折叠，再回到$p$附近，如@fig:stm-opening所示，所以全局集合不必是任何东西上的图像。

## 是抛物线的稳定集

::: proposition prop:stm-parabola (作为稳定集的抛物线)
这个映射
$$ f(x, y) = \Big( \frac{x}{2}, \ 2y - \frac74 x^2 \Big) $$ {#eq:stm-parabola-map}
在$0$处有一个鞍点，稳定集是$W^s(0) = \{ (x, y) : y = x^2 \}$，不稳定集是$W^u(0) = \{ (0, y) : y \in \mathbb{R} \}$。
:::

::: proof
在$0$处的导数是$\operatorname{diag}(\frac12, 2)$，所以$0$是鞍点，$E^s$是$x$轴，$E^u$是$y$轴。设$w(x, y) = y - x^2$。则
$$ w(f(x, y)) = 2y - \frac74 x^2 - \frac14 x^2 = 2 (y - x^2) = 2 \, w(x, y) . $$ {#eq:stm-parabola-doubling}
若$w(x, y) \ne 0$，则$w(f^k(x, y)) = 2^k w(x, y)$无界，所以$f^k(x, y)$不趋于$0$。若$w(x, y) = 0$，则$f^k(x, y) = (x/2^k, x^2/4^k) \to 0$。所以$W^s(0)$就是这条抛物线。逆映射为$f^{-1}(x, y) = (2x, \, \frac12 y + \frac72 x^2)$。它的第一个坐标加倍，所以逆轨道只有在$x = 0$时才可能趋于$0$，并且在$y$轴上，$f^{-1}(0, y) = (0, y/2)$趋于$0$。
:::

函数$w$还有更多作用。映射$h(x, y) = (x, \, y - x^2)$是平面的微分同胚，而@eq:stm-parabola-doubling说明$h \circ f = A \circ h$，其中$A = \operatorname{diag}(\frac12, 2)$。所以$f$在整个平面上与其线性部分共轭，所用的光滑映射把抛物线映到$E^s$。抛物线在$0$处与$E^s$相切，这正是稳定流形定理所预言的，但它不是$E^s$（@fig:stm-parabola）。

::: figure fig:stm-parabola {fig=n10-stm-parabola width=0.62}
$f(x, y) = (x/2, \, 2y - \frac74 x^2)$的轨道。抛物线$y = x^2$（重音）上的点沿抛物线移动到$0$处的鞍点。位于抛物线上方和下方的点趋于$y$轴，也就是不稳定集，并且间隙$y - x^2$每走一步就加倍。
:::

在这个例子中，稳定集是一条由公式给出的整体光滑曲线。一般情形下，这两点都不成立。接下来三节证明：双曲不动点的局部稳定集是一个光滑圆盘，它与$E^s$相切。全局集合是它的所有原像的并集，而@sec:stm-homoclinic展示了这个并集可以多么复杂。

::: check chk:stm-stable-sets
1. 对于@eq:stm-parabola-map的映射，计算$(2, 4)$和$(2, 3)$的轨道的前三步，以及沿这些轨道的$y - x^2$的值。
2. 证明：汇点的稳定集是开集。
3. 设$f(x) = \frac12 x + \frac12 x^3$在$\mathbb{R}$上为微分同胚。求其不动点以及$W^s(0)$、$W^u(1)$和$W^u(-1)$。
:::
