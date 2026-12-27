---
title: 圆盘上的柯西定理
---

古尔萨定理与@sec:cint-primitives中原函数的构造正好配合。在关于某点星形的集合上，以该点为顶点的三角形边界上的积分为零，因此原函数存在。这就给出了圆盘、半平面、凸集和其他星形集上的柯西定理。

## 定理

::: theorem thm:cint-cauchy-disc (星形集上的柯西定理) {lean="none: this library has the theorem only for a disc, not for a star-shaped set"}
设$U$是关于点$c$星形的开集，例如圆盘或开凸集。设$f$在$U$上全纯；或者在$U$上连续，且在$U \setminus \{p\}$上全纯，其中只去掉了一个点$p$。那么$f$在$U$上有原函数，并且
$$ \oint_\gamma f(z) \, dz = 0 $$ {#eq:cint-cauchy}
对$U$中的每条闭的分段光滑曲线$\gamma$，都有上式成立。
:::

::: proof
设$T \subseteq U$为一个三角形，$c$为其一个顶点。由@thm:cint-goursat可知，无论其两种形式如何，$\oint_{\partial T} f = 0$成立。因此@cor:cint-primitive-star给出原始的$F(z) = \int_{[c, z]} f(w) \, dw$。接着@eq:cint-cauchy可由@thm:cint-primitive-integral得出。
:::

这就是第一种形式的**柯西定理**。@fig:cint-star画出了一个星形集合，以及从它的中心出发、用来定义原函数的线段。圆盘关于它的中心是星形的，凸集关于它的每一点都是星形的。

::: figure fig:cint-star {fig=n5-cint-star width=0.45}
一个关于点$c$星形、但不凸的集合。它的边界是极坐标方程关于$c$的曲线$r = 1 + 0.35 \cos 5\theta$，其中$r$介于$0.65$和$1.35$之间。从$c$到集合内任一点的线段都在集合内，在$z$处的原函数就是沿$[c, z]$的积分。
:::

割平面$\mathbb{C} \setminus (-\infty, 0]$关于每个正实数都是星形的。去掉圆心的圆盘$0 < |z| < 1$关于任何一点都不是星形的，因为从$c$到$-c$的线段经过$0$。函数$1/z$说明该定理在这里不成立。

::: example ex:cint-cauchy-examples (首次应用)
函数$1/z$在圆盘$D(2, \frac32)$上全纯，该圆盘包含圆周$C(2, 1)$。所以$\oint_{C(2, 1)} dz/z = 0$。函数$f(z) = \frac{\sin z}{z}$（$z \ne 0$，且规定$f(0) = 1$）在$\mathbb{C}$上连续，在$\mathbb{C} \setminus \{0\}$上全纯。由定理的第二种形式，它沿任意闭曲线的积分也是$0$。
:::

## 用格林定理的证明

柯西本人于1846年给出的证明使用了格林定理。它要求导数连续，而古尔萨的证明不需要这一条件。反过来，只要某个区域满足格林定理的适用条件，无论它是不是星形区域，该证明都适用。用维廷格导数来写，此处$\frac{\partial f}{\partial \bar z} = \frac12 \big( \frac{\partial f}{\partial x} + i \frac{\partial f}{\partial y} \big)$与@def:hol-wirtinger，其形式如下。

::: proposition prop:cint-green (用格林定理推出柯西定理) {lean="none: this library has the formula only for a rectangle, not for a region with a piecewise smooth boundary"}
设$D$为有界区域，其边界$\partial D$由有限条分段光滑的闭合曲线组成，方向如@thm:green-general所示。设$f$在包含$D$和$\partial D$的某个开集上具有连续的偏导数。则
$$ \oint_{\partial D} f(z) \, dz = 2i \iint_D \frac{\partial f}{\partial \bar z} \, dA . $$ {#eq:cint-green}
如果$f$是全纯的，则积分是$0$。
:::

::: proof
记$f = u + iv$。由@eq:cint-real-parts和格林定理，
$$ \oint_{\partial D} f \, dz = \iint_D \big( -v_x - u_y \big) \, dA + i \iint_D \big( u_x - v_y \big) \, dA . $$
右边的被积函数是$i(u_x - v_y) - (v_x + u_y) = i \big( (u_x + i v_x) + i (u_y + i v_y) \big) = i (f_x + i f_y)$。这是$2i \, \partial f / \partial \bar z$。对于全纯函数$f$，柯西-黎曼方程$u_x = v_y$和$u_y = -v_x$成立（@thm:hol-cauchy-riemann），因此$\partial f / \partial \bar z = 0$。
:::

对于$f(z) = \bar z$，有$\partial f / \partial \bar z = 1$，而@eq:cint-green给出$\oint_{\partial D} \bar z \, dz = 2i \operatorname{area}(D)$。在单位圆盘上，这就是积分@ex:cint-path-dependence的值$2\pi i$。

第4章证明每个全纯函数都有连续的导数，所以归根结底，@prop:cint-green的条件不增加任何限制。但那个证明依赖于@thm:cint-cauchy-disc，从而依赖于古尔萨定理。

::: check chk:cint-disc
1. 集合$\{ z : |z| < 2 \} \setminus [1, 2)$是星形的吗？它关于哪些点是星形的？
2. 计算 $\oint_{C(0, 3)} (z^4 + e^z) \, dz$ 和 $\oint_{C(3, 1)} \frac{dz}{z^2 + 1}$。
3. 使用@eq:cint-green计算$\oint_{C(0, 1)} z \bar z^2 \, dz$。
:::
