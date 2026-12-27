---
title: 等距变换
---

平面的平移使所有点移动的距离相同。旋转有一个不动点，其他点离不动点越远，移动的距离越大。函数$x \mapsto d(x, gx)$能区分这两种情形。

::: definition def:catz-translation-length (平移长度)
设$g$是度量空间$X$的一个等距变换。它的**平移长度**是$\ell(g) = \inf_{x \in X} d(x, gx)$，而$\operatorname{Min}(g)$是所有满足$d(x, gx) = \ell(g)$的$x$的集合。
:::

若$h$是另一个等距变换，则$d(hx, hgh^{-1}hx) = d(x, gx)$。所以
$$ \ell(hgh^{-1}) = \ell(g) , \qquad \operatorname{Min}(hgh^{-1}) = h \operatorname{Min}(g) . $$ {#eq:catz-conjugate}
如果$h$与$g$可交换，则$h$将$\operatorname{Min}(g)$映射到自身。在CAT(0)空间中，$g$将测地线映射为测地线，因此由@eq:catz-convex可知，$x \mapsto d(x, gx)$在每条测地线上是凸的。故$\operatorname{Min}(g)$是闭且凸的。

::: definition def:catz-semisimple (半单等距变换)
一个等距变换$g$若$\operatorname{Min}(g) \neq \emptyset$，则称为**半单等距变换**。若它有一个不动点，则称为椭圆等距变换；若它是半单等距变换且具有$\ell(g) > 0$，则称为双曲等距变换。
:::

::: example ex:catz-isometries (三个等距变换的例子)
1. 平面的滑动反射$g(x, y) = (x + 1, -y)$满足：对$p = (x, y)$，$d(p, gp) = \sqrt{1 + 4y^2}$。所以$\ell(g) = 1$，而$\operatorname{Min}(g)$是直线$y = 0$（@fig:catz-axis）。
2. 设 $g(z) = 2z$ 在 $\mathbb{H}^2$ 上。由 @eq:qiso-half-plane 得，$\cosh d(z, 2z) = 1 + \frac{|z|^2}{4 (\operatorname{Im} z)^2}$。这在虚轴上取最小值，其值为 $\frac54 = \cosh \log 2$。所以 $\ell(g) = \log 2 = 0.693$。
3. 对于$\mathbb{H}^2$上的$g(z) = z + 1$，我们有$\cosh d(z, z + 1) = 1 + \frac{1}{2(\operatorname{Im} z)^2}$。所以$\ell(g) = 0$，但$g$没有不动点，也不是半单的。
:::

::: figure fig:catz-axis {fig=g17-catz-axis width=1.0}
(a) 一个滑移反射，$\ell(g) = 1$。点$x$移动了$1.887$。从$[x, gx]$的中点$m$经过$gx$到$gm$的路径有一个拐角，所以$m$移动得更少。(b)$\mathbb{H}^2$的映射$z \mapsto 2z$把$i$沿轴移动$0.693$，把$1 + i$移动$0.962$。
:::

如果一条线$g$沿自身正向移动正距离，$g c(t) = c(t + a)$，则它是$g$的轴。

::: proposition prop:catz-axis (轴)
设$g$是CAT(0)空间$X$的等距变换。

1. 如果$g$是双曲的，则$\operatorname{Min}(g)$中的每个点都在一条测地线$c$上，且对所有$t$都有$g c(t) = c(t + \ell(g))$。
2. 如果测地线$c$对所有$t$都满足$g c(t) = c(t + a)$，且$a > 0$，则$g$是双曲的，$\ell(g) = a$，并且$c$在$\operatorname{Min}(g)$中。
3. 如果$g$是半单的，则$g^n$也是半单的，并且对每个$n \in \mathbb{Z}$都有$\ell(g^n) = |n|\,\ell(g)$。
:::

::: proof
1. 设$x \in \operatorname{Min}(g)$，$\ell = \ell(g)$。测地线$g^n[x, gx]$（$n \in \mathbb{Z}$）接在一起成为一条路径$c \colon \mathbb{R} \to X$，满足$c(0) = x$和$gc(t) = c(t + \ell)$。设$m = c(\frac{\ell}{2})$是$[x, gx]$的中点。$c$从$m$经过$gx$到$gm$的部分由两条长度为$\frac{\ell}{2}$的测地线组成。因为$d(m, gm) \geq \ell$，这里三角不等式取等号，所以$c$的这一部分是一条测地线。所以$c$在参数$\ell$附近保持距离；而对于$g$的幂，它在$\ell$的所有倍数附近保持距离。在两者之间，$c$按定义就是测地线。所以$c$是局部测地线，由@prop:catz-geodesics可知它是一条测地线。
2. 设$y \in X$，$n \geq 1$。则
$$ n\, d(y, gy) \geq d(y, g^n y) \geq d(c(0), g^n c(0)) - 2d(y, c(0)) = na - 2d(y, c(0)) . $$
两边除以$n$，再令$n \to \infty$。于是$d(y, gy) \geq a$，且在$c$上取等号。
3. 如果$g$有不动点，那么$g^n$有同一个不动点。设$g$是双曲的，$c$是第1部分中的那条线。对$n > 0$，有$g^n c(t) = c(t + n\ell)$，并且第2部分适用于$g^n$。对$n < 0$，用线$t \mapsto c(-t)$。情形$n = 0$是平凡的。
:::

::: lemma lem:catz-invariant (不变子集)
设$g$是CAT(0)空间$X$的等距变换，且$C \subseteq X$是凸的、完备的、非空的，并满足$gC = C$。$g$限制在$C$上的平移长度是$\ell(g)$。如果$g$是半单的，那么它的限制也是半单的。
:::

::: proof
设$\pi$是到$C$上的投影。$gC = C$中离$gx$最近的点是$g\pi(x)$，所以$\pi(gx) = g\pi(x)$。由@prop:catz-projection得$d(\pi(x), g\pi(x)) \leq d(x, gx)$。因此$C$的下确界不超过$\ell(g)$，并且$\pi$把$\operatorname{Min}(g)$映到$\operatorname{Min}(g) \cap C$。
:::

::: proposition prop:catz-geometric (几何作用中的元素)
设群$G$几何地作用在CAT(0)空间$X$上。那么每个$g \in G$都是半单的。它有不动点当且仅当它的阶有限。所以对每个无限阶元素$g$，有$\ell(g) > 0$。
:::

::: proof
设$X = \bigcup_{h \in G} hK$，其中$K$是紧集。取$x_n$使$d(x_n, gx_n) \to \ell(g)$，取$h_n \in G$使$y_n = h_n^{-1}x_n \in K$。对$g_n = h_n^{-1}gh_n$，有$d(y_n, g_n y_n) = d(x_n, gx_n)$。所以存在一个球$B$，包含所有的$y_n$和所有的$g_n y_n$，并且$g_n$中只有有限多个元素出现在$G$中。我们取一个子列，使得$g_n = g'$为常数，且$y_n$收敛到点$y \in K$。那么由@eq:catz-conjugate得$d(y, g'y) = \ell(g) = \ell(g')$，所以$g'$是半单的。由于$g$与$g'$共轭，它也是半单的。

如果$g$的阶有限，那么由@thm:catz-fixed-point可知$g$有不动点，因为$X$是完备的（@lem:catz-proper）。反之，设$gx = x$。所有幂$g^n$都固定$x$。这些幂是有限多个元素，因为该作用是几何的。所以$g$的阶有限。
:::

::: check chk:catz-isometries
1. 求平面绕$0$旋转$90$度时的$\ell(g)$和$\operatorname{Min}(g)$，以及螺位移$g(x, y, z) = (-y, x, z + 1)$的$E^3$。
2. 设$g(z, t) = (z + 1, t + 1)$作用在$\mathbb{H}^2 \times \mathbb{R}$上。$g$是半单的吗？
:::
