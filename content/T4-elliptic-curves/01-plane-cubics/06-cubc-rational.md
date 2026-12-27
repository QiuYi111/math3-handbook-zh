---
title: 有理三次曲线与非有理三次曲线
---

T1用一族直线找出了圆上的全部有理点（@prop:dio-conic-line）。过$(-1, 0)$的直线的斜率$t$给出了点$\left( \frac{1 - t^2}{1 + t^2}, \frac{2t}{1 + t^2} \right)$，其余每个有理点都由此得到。若一个曲线的点由单参数的有理函数给出，则称该曲线为有理曲线。节点曲线和尖点曲线是有理曲线；$y^2 = x^3 - x$不是，这回答了A5中的一个问题。

## 用经过奇点的直线进行参数化

过奇点$R$的直线与三次曲线相交，在$R$处重交一次，再交于另一点；当直线是有理的时，这第三个点也是有理的。在节点$y^2 = x^3 + x^2$处，直线$y = tx$给出$t^2x^2 = x^3 + x^2$，即$x^2\bigl(x - (t^2 - 1)\bigr) = 0$。第三个点是$(x, y) = (t^2 - 1,\ t^3 - t)$，它是@prop:cubc-node-cusp的像，其中$t = y/x$。在尖点处，同样的直线给出$(t^2, t^3)$。图@fig:cubc-parametrize展示了过节点的四条直线。

::: figure fig:cubc-parametrize {fig=t4-cubc-parametrize width=0.8}
节点$y^2 = x^3 + x^2$以及过它的四条直线$y = tx$。斜率$t = 1/2$、$-1/2$、$3/2$、$2$分别给出点$(-3/4, -3/8)$、$(-3/4, 3/8)$、$(5/4, 15/8)$和$(3, 6)$。直线$y = x$和$y = -x$是节点处的切线，给出节点本身。
:::

用 A5 的语言（@sec:aclo-luroth）来说，节点$\mathbb{Q}(x, y)$的函数域等于$\mathbb{Q}(t)$，其中$t = y/x$，所以它是纯超越的（@def:aclo-pure），就像圆（@prop:aclo-circle）一样。

## 一个三次曲线有四个有理点

$y^2 = x^3 - x$的有理点很少，这由费马降次法可知。T1 用降次法证明了$x^4 + y^4 = z^2$（@thm:dio-fermat-four）和$x^4 - y^4 = z^2$（@lem:dio-four-minus）在正整数范围内无解。由此可知，不存在边长为有理数、面积为平方数的直角三角形（@thm:dio-right-triangle）。

::: proposition prop:cubc-e3-points (第三条曲线的有理点)
$y^2 = x^3 - x$的有理点为$O$、$(0, 0)$、$(1, 0)$和$(-1, 0)$。
:::

::: proof
这四个点位于曲线上。设$(x, y)$为一个有理点，其坐标为$y \neq 0$。则$x \neq 0$和$x \neq \pm 1$，因为存在$x^3 - x = 0$。令$a = (x^2 - 1)/y$、$b = 2x/y$和$c = (x^2 + 1)/y$。这些均为非零有理数，且
$$ a^2 + b^2 = \frac{(x^2 - 1)^2 + 4x^2}{y^2} = \frac{(x^2 + 1)^2}{y^2} = c^2 . $$
所以$|a|$、$|b|$、$|c|$是直角三角形的三边。它的面积是$\frac{|ab|}{2} = \frac{|x^3 - x|}{y^2} = 1 = 1^2$，是一个有理数的平方。这与@thm:dio-right-triangle相矛盾。因此每一个有理点都有$y = 0$，然后$x^3 - x = 0$。
:::

每个仿射点$P$的四个点都有竖直切线，所以$P + P = O$。

::: theorem thm:cubc-not-rational (第三条曲线不是有理的)
不存在有理函数$\varphi, \psi \in \mathbb{Q}(t)$（两者不都是常数），使得$\psi^2 = \varphi^3 - \varphi$。
:::

::: proof
假设$\varphi$和$\psi$存在。如果$\varphi$是常数，那么$\psi^2$也是常数，于是$\psi$；因为$g^2 = ch^2$且$g$、$h$互素，所以次数为 0。因此$\varphi = g/h$不是常数，且$g$、$h$互素。对每个$c \in \mathbb{Q}$，非零多项式$g - ch$至多有$\max(\deg g, \deg h)$个根。所以在有限多个极点之外，无穷多个$t_0 \in \mathbb{Q}$给出有理点$(\varphi(t_0), \psi(t_0))$，它们的$x$坐标有无穷多个。这与@prop:cubc-e3-points矛盾。
:::

在任意域上，非奇异的平面三次曲线都不是有理的，但一般证明需要用到曲线的亏格。

::: corollary cor:cubc-function-field (一个不是单纯超越的函数域)
设$\mathbb{Q}(x, y)$为$y^2 = x^3 - x$的函数域，即$\mathbb{Q}[x, y]/(y^2 - x^3 + x)$的分式域。它不是$\mathbb{Q}$上的纯超越域：不存在$t$，使得$\mathbb{Q}(x, y) = \mathbb{Q}(t)$。
:::

::: proof
多项式$y^2 - (x^3 - x)$不可约，且商环中的每个元素都可唯一地写成$u(x) + v(x)y$，所以$x$关于$\mathbb{Q}$是超越的。假设$\mathbb{Q}(x, y) = \mathbb{Q}(t)$，则$t$是超越的，且有$x = \varphi(t)$、$y = \psi(t)$，其中$\varphi$、$\psi$是有理函数，满足$\psi^2 = \varphi^3 - \varphi$。函数$\varphi$不是常数，因为$x \notin \mathbb{Q}$。这与@thm:cubc-not-rational矛盾。
:::

这回答了 A5：该域的超越次数为 1（@def:aclo-basis），但没有单个生成元。由吕罗特定理（@thm:aclo-luroth），它甚至不能嵌入$\mathbb{Q}(t)$。在有理点处有节点或尖点的不可约三次曲线是有理的，其上的点由一个参数给出。非奇异三次曲线则不是，其上的点由弦与切线法则给出：这些就是本书其余部分所讲的椭圆曲线。

::: check chk:cubc-rational
1. 在节点$y^2 = x^3 + x^2$处，$t$给出点$(3, 6)$，而$t = 3$给出哪个点？
2. 验证$(-3, 9)$位于$y^2 = x^3 - 36x$上，并且$(x^2 - 36)/y$、$12x/y$、$(x^2 + 36)/y$在差一个符号的意义下，给出边长为 3、4、5 的直角三角形的三边。它的面积是多少？
3. 为什么非常数的$\varphi \in \mathbb{Q}(t)$在有理数$t$处会取无穷多个值？
:::
