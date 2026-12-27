---
title: 初等区域
---

在第十章中，我们对两条曲线之间的区域积分，曲线既可以表示为$x$的函数，也可以表示为$y$的函数。上一节的证明对这两类区域都适用。

::: definition def:elementary-region (初等区域)
如果一个集合$D \subseteq \mathbb{R}^2$具有以下三个性质，那么它称为**初等区域**。

1. 其中$D = \{ (x, y) : a \le x \le b, \ \varphi_1(x) \le y \le \varphi_2(x) \}$，连续函数$\varphi_1 \le \varphi_2$定义在$[a, b]$上。
2. 其中$D = \{ (x, y) : c \le y \le d, \ \psi_1(y) \le x \le \psi_2(y) \}$，连续函数$\psi_1 \le \psi_2$定义在$[c, d]$上。
3. $D$的边界是一条分段$C^1$的闭合曲线。
:::

::: lean def:elementary-region
:::

圆盘、三角形、矩形，以及$y = x^2$与$y = x$的图像之间$0 \le x \le 1$上的区域，都是初等区域。@fig:green-elementary用两种方式描绘了最后一个区域。环形区域不是初等区域，因为穿过其空洞的竖直线与它交于两条线段。

::: figure fig:green-elementary {fig=n2-green-elementary width=0.95}
$D$是$y = x^2$与$y = x$之间$0 \le x \le 1$上的区域，用两种方式描绘。左图中，它是$\varphi_1(x) = x^2$与$\varphi_2(x) = x$的图像之间的区域，用竖直条带划分。右图中，它是$\psi_1(y) = y$与$\psi_2(y) = \sqrt{y}$的图像之间沿$y$轴的区域，用水平条带划分。两幅图中，边界都沿逆时针方向。
:::

::: theorem thm:green-elementary (格林公式在基本区域上的应用) {lean="none: the proof needs line integrals over the graphs that bound an elementary region, and it is long"}
设$D$为一个基本区域，设$U$为包含$D$的开集，设$\mathbf{F} = (P, Q)$为在$U$上属于类$C^1$的向量场。则
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$
:::

::: proof
与矩形情形一样，我们用$D$代替$R$来证明@eq:green-two-halves中的两个公式。

我们用$D$的第一种描述来计算$P \, dx$的积分。正向边界由四部分组成。先是从左到右的曲线$C_1$，即$\varphi_1$的图像，然后是沿直线$x = b$向上的线段$C_2$。接着是从右到左的曲线$C_3$，即$\varphi_2$的图像，然后是沿直线$x = a$向下的线段$C_4$。线段可以缩成一个点，如@fig:green-elementary中两端的情形，这时它不贡献积分。在$C_2$和$C_4$上，坐标$x$不变，所以它们贡献 0。

设$(x(t), y(t))$，$\alpha \le t \le \beta$，是$C_1$的分段$C^1$参数化，其中$x(\alpha) = a$，$x(\beta) = b$。这些点位于$\varphi_1$的图像上，所以$y(t) = \varphi_1(x(t))$。函数$g(u) = P(u, \varphi_1(u))$在$[a, b]$上连续。将 N1（@thm:substitution）中的代换法则用于参数化为$C^1$的每一段，得到
$$ \int_{C_1} P \, dx = \int_\alpha^\beta g(x(t)) \, x'(t) \, dt = \int_a^b P(u, \varphi_1(u)) \, du . $$
同样地，$C_3$从$u = b$到$u = a$，得到$-\int_a^b P(u, \varphi_2(u)) \, du$。对每个$u$，$y$中的微积分基本定理给出$P(u, \varphi_2(u)) - P(u, \varphi_1(u)) = \int_{\varphi_1(u)}^{\varphi_2(u)} \partial P / \partial y \, (u, y) \, dy$。因此，由区域上的富比尼定理（@thm:fubini-region），
$$ \int_{\partial D} P \, dx = -\int_a^b \int_{\varphi_1(u)}^{\varphi_2(u)} \frac{\partial P}{\partial y}(u, y) \, dy \, du = -\iint_D \frac{\partial P}{\partial y} \, dA . $$

对于$Q \, dy$的积分，我们用第二种描述。此时边界由$\psi_2$的图像向上的一段、$y = d$处的水平线段、$\psi_1$的图像向下的一段以及$y = c$处的水平线段组成。这是同一条闭合曲线，方向也相同，只是分成了不同的段，所以线积分相同。水平线段对$\int Q \, dy$贡献 0，将$x$和$y$互换后，上面的计算给出
$$ \int_{\partial D} Q \, dy = \int_c^d \big( Q(\psi_2(v), v) - Q(\psi_1(v), v) \big) \, dv = \iint_D \frac{\partial Q}{\partial x} \, dA . $$
把两个公式相加，就得到这个定理。
:::

@def:elementary-region的第三个条件保证$\partial D$上的线积分存在。证明只用到了$\varphi_1$和$\varphi_2$的连续性，没有用到它们的导数。这对圆盘很重要：下半圆是$-\sqrt{r^2 - x^2}$的图像，它在$x = \pm r$处没有导数，但整个圆是一条$C^1$曲线。

::: example ex:green-parabola-region (两条曲线之间的区域)
设$D$为@fig:green-elementary中$\mathbf{F} = (xy, x^2)$的区域。则$\operatorname{curl} \mathbf{F} = 2x - x = x$，且
$$ \iint_D x \, dA = \int_0^1 \int_{x^2}^{x} x \, dy \, dx = \int_0^1 (x^2 - x^3) \, dx = \frac{1}{3} - \frac{1}{4} = \frac{1}{12} . $$
为了验证这一点，我们计算线积分。在下侧曲线$(t, t^2)$上，$0 \le t \le 1$，有$dx = dt$，$dy = 2t \, dt$，因此它给出$\int_0^1 (t^3 + 2t^3) \, dt = 3/4$。上侧曲线是$(t, t)$，从$t = 1$走到$t = 0$，给出$\int_1^0 (t^2 + t^2) \, dt = -2/3$。总和是$3/4 - 2/3 = 1/12$。
:::

::: example ex:green-triangle (沿三角形的线积分)
设三角形$T$的三个顶点为$(0, 0)$、$(1, 0)$和$(0, 1)$，其边界为逆时针方向。要直接计算$\int_{\partial T} (x + y^2) \, dx + (3x + \sin y) \, dy$，需进行三个积分。由格林公式可知它等于
$$ \iint_T (3 - 2y) \, dA = 3 \cdot \frac{1}{2} - 2 \int_0^1 \int_0^{1 - x} y \, dy \, dx = \frac{3}{2} - \int_0^1 (1 - x)^2 \, dx = \frac{3}{2} - \frac{1}{3} = \frac{7}{6} . $$
$\sin y$这一项没有影响，因为它对$x$的偏导数为 0。
:::

::: check chk:green-elementary
1. 用@def:elementary-region中的两种方式描述以原点为圆心、半径为 2 的闭圆盘。
2. 用格林公式计算$\int_{\partial D} y^3 \, dx - x^3 \, dy$，其中$D$是单位圆盘。
:::
