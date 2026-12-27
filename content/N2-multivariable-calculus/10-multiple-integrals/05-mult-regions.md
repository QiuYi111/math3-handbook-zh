---
title: 图形之间的区域
---

我们在实践中遇到的平面区域大多位于两个图形之间。@fig:mult-region-type-1显示了一个区域$D$，它在区间$[a, b]$上方，下方由$g$的图形界定，上方由$h$的图形界定。在点$x$处，$D$中的点构成从$(x, g(x))$到$(x, h(x))$的线段。

::: figure fig:mult-region-type-1 {fig=n2-region-type-1 width=0.45}
第一类区域，$D = \{(x, y) : a \le x \le b, \ g(x) \le y \le h(x)\}$。对固定的$x$，内层积分沿从$g(x)$到$h(x)$的线段进行。
:::

::: definition def:mult-region-types (两类区域)
设$g, h \colon [a, b] \to \mathbb{R}$连续，且$g \le h$。集合
$$ D = \{ (x, y) : a \le x \le b, \ g(x) \le y \le h(x) \} $$
是第一类区域。设$p, q \colon [c, d] \to \mathbb{R}$连续，且$p \le q$。集合
$$ D = \{ (x, y) : c \le y \le d, \ p(y) \le x \le q(y) \} $$
是第二类区域。
:::

::: lean def:mult-region-types
:::

第一类区域的边界由两条曲线和至多两条竖直线段组成。由@prop:content-zero-graph可知，这些边界内容为零，所以该区域乔丹可测，而由@prop:mult-continuous-region可知，该区域上的每个连续函数都可积。第二类区域也一样，见@fig:mult-region-type-2。

::: figure fig:mult-region-type-2 {fig=n2-region-type-2 width=0.45}
第二类区域，$D = \{(x, y) : c \le y \le d, \ p(y) \le x \le q(y)\}$。对固定的$y$，内积分沿从$p(y)$到$q(y)$的线段进行。
:::

::: theorem thm:fubini-region (关于图形之间区域的Fubini定理) {lean="none: this library has it only for the first type of region and a function that is continuous on the whole plane"}
设$f$在第一类区域$D$上连续。则
$$ \iint_D f \, dA = \int_a^b \Big( \int_{g(x)}^{h(x)} f(x, y) \, dy \Big) dx . $$ {#eq:mult-fubini-type-1}
如果$D$属于第二种类型，则$\iint_D f \, dA = \int_c^d \int_{p(y)}^{q(y)} f(x, y) \, dx \, dy$。
:::

::: proof
选择$c$和$d$，使$c \le g$和$h \le d$在$[a, b]$上成立；它们存在，是因为$g$和$h$有界。于是$D$位于盒子$Q = [a, b] \times [c, d]$内。关于@def:integral-over-region的函数$f_D$在$Q$上可积。固定$[a, b]$中的$x$。函数$y \mapsto f_D(x, y)$在$[g(x), h(x)]$上等于$f(x, y)$，在$[c, d]$的其他地方为0。它有界，并且除了可能在两个点$g(x)$和$h(x)$处不连续外都连续，因此根据@thm:mult-integrable-content-zero，它可积，并且
$$ \int_c^d f_D(x, y) \, dy = \int_{g(x)}^{h(x)} f(x, y) \, dy . $$
所以@thm:fubini-box的假设对$f_D$成立，其中$A = [a, b]$和$B = [c, d]$分别是上下界，从而得到@eq:mult-fubini-type-1。第二种类型的情形相同，只需交换$x$和$y$的角色。
:::

对于$f = 1$，该定理给出了面积$v(D) = \int_a^b \big( h(x) - g(x) \big) dx$，即两曲线之间面积的公式 N1。

::: example ex:mult-region (两种类型的区域)
设$D$为直线$y = x$与抛物线$y = x^2$在$0 \le x \le 1$范围内的区域。它属于第一类区域，其为$g(x) = x^2$和$h(x) = x$。
$$ \iint_D xy \, dA = \int_0^1 x \Big( \int_{x^2}^{x} y \, dy \Big) dx = \int_0^1 x \, \frac{x^2 - x^4}{2} \, dx = \frac12 \Big( \frac14 - \frac16 \Big) = \frac{1}{24} . $$
它也属于第二种类型：对于$0 \le y \le 1$，$D$的点具有$y \le x \le \sqrt{y}$。按此顺序
$$ \iint_D xy \, dA = \int_0^1 y \Big( \int_y^{\sqrt y} x \, dx \Big) dy = \int_0^1 y \, \frac{y - y^2}{2} \, dy = \frac12 \Big( \frac13 - \frac14 \Big) = \frac{1}{24} . $$
:::

## 积分的顺序

两种类型的区域都可以用两种顺序描述，而@thm:fubini-region给出了两个值相等的累次积分。当一种顺序导致无法计算的积分时，另一种顺序可能会有帮助。要改变积分顺序，先画出区域，再沿另一方向读出积分限，如@fig:mult-order-swap所示。

::: figure fig:mult-order-swap {fig=n2-order-swap width=0.8}
三角形 $T = \{(x, y) : 0 \le x \le y \le 1\}$ 按两种顺序读取。 (a) 对于固定的 $x$ 在 $[0, 1]$ 中，$y$ 从 $x$ 变化到 1。 (b) 对于固定的 $y$ 在 $[0, 1]$ 中，$x$ 从 0 变化到 $y$。
:::

::: example ex:mult-order-swap (一个需要换序的积分)
我们来计算$I = \int_0^1 \int_x^1 e^{y^2} \, dy \, dx$。内层积分没有用初等函数表示的原函数，因此这种顺序无法继续。积分限表明$0 \le x \le 1$和$x \le y \le 1$，所以区域是@fig:mult-order-swap中的三角形$T$。按另一种顺序读，$T$满足$0 \le y \le 1$且$0 \le x \le y$。所以
$$ I = \int_0^1 \Big( \int_0^y e^{y^2} \, dx \Big) dy = \int_0^1 y e^{y^2} \, dy = \Big[ \tfrac12 e^{y^2} \Big]_0^1 = \frac{e - 1}{2} \approx 0.859 . $$
:::

::: pitfall pit:mult-order-bounds
改变积分顺序时，新的积分限不是由旧的积分限通过公式得到的。外层积分限必须是常数，内层积分限只能依赖于外层变量。在@ex:mult-order-swap中，错误的猜测$\int_x^1 \int_0^1 e^{y^2} \, dx \, dy$在外层积分的积分限中出现了外层变量$x$，这说不通。
:::

## 三重积分

在$\mathbb{R}^3$中，相同的证明给出了一个关于平面区域上两个曲面之间的立体的定理。设$D$为平面内的第一类或第二类区域，且$\varphi \le \psi$在$D$上连续。设
$$ E = \{ (x, y, z) : (x, y) \in D, \ \varphi(x, y) \le z \le \psi(x, y) \} . $$
然后对于每个在$E$上的连续$f$，
$$ \iiint_E f \, dV = \iint_D \Big( \int_{\varphi(x, y)}^{\psi(x, y)} f(x, y, z) \, dz \Big) dA . $$ {#eq:mult-fubini-solid}
证明与@thm:fubini-region相同，其中$\mathbf{x} = (x, y)$。需要一个新的要点：$\varphi$和$\psi$在$D$上的图形具有零内容。为了看清这一点，把包含$D$的盒子切成小正方形$S$。函数$\varphi$在紧集$D$上一致连续。因此，当小正方形足够小时，$\varphi$在每个$S \cap D$上的变化小于$\varepsilon$，其图形在$S$上的部分位于体积为$\varepsilon \, v(S)$的盒子内。取$f = 1$，得到$v(E) = \iint_D (\psi - \varphi) \, dA$。所以，$f \ge 0$在$D$上方的立体体积为$\iint_D f \, dA$，正如第一节的图所示。

我们也可以将一个立体切成水平薄片。设$E$位于高度$c$与$d$之间，设$E_z$为在高度$z$处的薄片，它是平面内的一个区域。对$1_E$应用@thm:fubini-box，其中外变量为$z$，内变量为$(x, y)$：若每个薄片$E_z$都是乔丹可测的，其面积为$a(z)$，且$E$是乔丹可测的，则
$$ v(E) = \int_c^d a(z) \, dz . $$ {#eq:mult-slices}
这是卡瓦列里原理：若两个立体在每一高度处的截面面积都相同，则它们的体积相同。

::: example ex:mult-tetrahedron (四面体的体积)
设$a, b, c > 0$，又设$E$为满足$x, y, z \ge 0$和$x/a + y/b + z/c \le 1$的点组成的四面体，如@fig:mult-tetrahedron-volume所示。它在高度$z$处的截面（其中$0 \le z \le c$）是三角形$x, y \ge 0$、$x/a + y/b \le 1 - z/c$，两条直角边为$a(1 - z/c)$和$b(1 - z/c)$。其面积为$a(z) = \frac{ab}{2} (1 - z/c)^2$，由@eq:mult-slices得
$$ v(E) = \frac{ab}{2} \int_0^c \Big( 1 - \frac{z}{c} \Big)^2 dz = \frac{ab}{2} \cdot \frac{c}{3} = \frac{abc}{6} . $$
用@eq:mult-fubini-solid也能得到同样的结果，其中$D$是三角形$x, y \ge 0$、$x/a + y/b \le 1$，$\varphi = 0$和$\psi = c(1 - x/a - y/b)$。体积是边长分别为$a$、$b$和$c$的盒子体积的六分之一。
:::

::: figure fig:mult-tetrahedron-volume {fig=n2-tetrahedron-volume width=0.5}
在第一卦限中的四面体$x/a + y/b + z/c \le 1$，其顶点为$a = 2$、$b = 1.5$、$c = 1.2$，以及位于高度$z = 0.5$处的截面。该截面是底面按比例$1 - z/c$缩放后的图形，因此其面积为$\frac{ab}{2}(1 - z/c)^2$。体积为$abc/6 = 0.6$。
:::

::: check chk:mult-regions
1. 求$y = x$与$y = x^2$之间的区域面积，用@thm:fubini-region在两种顺序下计算。
2. 交换$\int_0^1 \int_y^1 \sin(x^2) \, dx \, dy$中的积分次序并计算它。
:::
