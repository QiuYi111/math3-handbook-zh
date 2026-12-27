---
title: 一元的隐函数
---

方程$F(x, y) = 0$表示平面上的一条曲线。在曲线上某一点附近，这条曲线何时是某个函数的图像$y = \varphi(x)$？对于少数方程，你可以解出$y$。对于大多数方程，例如$x^2 y + y^3 = 2$或$y^5 + y = x$，没有简单的公式，但每一个$x$恰好给出一个$y$。本节用图形和介值定理证明两个变量的情形。下一节从反函数定理出发证明一般情形。

## 定理

圆$F(x, y) = x^2 + y^2 - 1 = 0$显示了预期的情形。在点$(0.6, 0.8)$附近，圆是函数$\varphi(x) = \sqrt{1 - x^2}$的图像。在$(1, 0)$附近，它不是$x$的函数：每个围绕$(1, 0)$的框中，对应某个$x < 1$上有两个圆上的点，而没有对应$x > 1$上的点。在$(1, 0)$处，切线是竖直的，偏导数$F_y = 2y$为零。图@fig:inv-implicit-curve展示了这两种情形。

::: theorem thm:implicit-function-two-variables (二元隐函数定理)
设$U \subseteq \mathbb{R}^2$为开集，设$F \colon U \to \mathbb{R}$为$C^1$类函数，并设$(a, b)$是$U$中的一点，满足
$$ F(a, b) = 0 \qquad \text{and} \qquad F_y(a, b) \ne 0 . $$
那么存在包含$I$的开区间$a \in I$，存在包含$J$的开区间$b \in J$，并满足$I \times J \subseteq U$；还存在$C^1$类函数$\varphi \colon I \to J$，使得对$I \times J$中所有$(x, y)$，都有：
$$ F(x, y) = 0 \iff y = \varphi(x) . $$
$\varphi$的导数是
$$ \varphi'(x) = -\frac{F_x\big(x, \varphi(x)\big)}{F_y\big(x, \varphi(x)\big)} \quad \text{for all } x \in I . $$ {#eq:inv-implicit-derivative}
:::

::: lean thm:implicit-function-two-variables
:::

::: figure fig:inv-implicit-curve {fig=n2-implicit-curve width=0.95}
（a）单位圆。在包含$(0.6, 0.8)$或$(0.6, -0.8)$的小框内，圆是$x$的函数的图像。在包含$(1, 0)$的每个小框内，它不是，因为弧线会折返。（b）@thm:implicit-function-two-variables的证明。在该小框上，$F_y > 0$，因此$F$在每条竖直线段上单调递增。它在底部为负，在顶部为正，因此在每条竖直线段上恰好有一个点处为零。
:::

::: proof
必要时把$F$换成$-F$，于是可设$F_y(a, b) > 0$。

*小框。* 因为$F_y$连续，$U$又是开集，所以存在$\delta > 0$和$K > 0$，使得闭框$Q = [a - \delta, a + \delta] \times [b - K, b + K]$落在$U$内，并且在$Q$上$F_y > 0$。在$Q$的每条竖直线段上，函数$y \mapsto F(x, y)$的导数为正，所以严格递增。特别地，$F(a, b - K) < 0 < F(a, b + K)$，因为$F(a, b) = 0$。函数$x \mapsto F(x, b - K)$和$x \mapsto F(x, b + K)$连续，所以存在$D$，满足$0 < D \le \delta$，使得
$$ F(x, b - K) < 0 < F(x, b + K) \quad \text{for } |x - a| < D . $$
令$I = (a - D, a + D)$，$J = (b - K, b + K)$。

*函数。* 设$x \in I$。函数$y \mapsto F(x, y)$在$[b - K, b + K]$上连续，在下端为负，在上端为正。由介值定理（@thm:intermediate-value），它在$J$内有零点；又因为严格递增，所以只有一个零点。记这个零点为$\varphi(x)$。那么，$I \times J$中满足$F = 0$的点恰好是形如$(x, \varphi(x))$的点。

*连续性。* 设$x_0 \in I$，并取$\varepsilon > 0$足够小，使得$[\varphi(x_0) - \varepsilon, \varphi(x_0) + \varepsilon] \subseteq J$。因为$F(x_0, \cdot)$严格递增，且它在$\varphi(x_0)$处取零，所以
$$ F\big(x_0, \varphi(x_0) - \varepsilon\big) < 0 < F\big(x_0, \varphi(x_0) + \varepsilon\big) . $$
由$F$对$x$的连续性，对$x_0$附近的$I$中所有$x$，同样的两个不等式成立。对这些$x$，$F(x, \cdot)$的零点$\varphi(x)$位于$\varphi(x_0) - \varepsilon$与$\varphi(x_0) + \varepsilon$之间。因此$\varphi$在$x_0$处连续。

*导数。* 设$x$和$x + h$都在$I$中，且$h \ne 0$，令$k = \varphi(x + h) - \varphi(x)$。小框$I \times J$是凸的，所以从$(x, \varphi(x))$到$(x + h, \varphi(x) + k)$的线段在小框内。线段的两端都是$F$的零点。由多元中值定理（@prop:chain-mvt-scalar），线段上存在一点$\mathbf{c}$，使得
$$ 0 = F\big(x + h, \varphi(x) + k\big) - F\big(x, \varphi(x)\big) = F_x(\mathbf{c}) \, h + F_y(\mathbf{c}) \, k . $$
所以$k/h = -F_x(\mathbf{c})/F_y(\mathbf{c})$。当$h \to 0$时，由$\varphi$的连续性还有$k \to 0$，因此$\mathbf{c} \to (x, \varphi(x))$。偏导数连续，且在小框上$F_y \ne 0$，所以$k/h$趋于@eq:inv-implicit-derivative的右端。右端是$x$的连续函数，所以$\varphi$是$C^1$类函数。
:::

函数$\varphi$是方程$F(x, y) = 0$在$(a, b)$附近定义的**隐函数**。定理没有给出它的公式，但用$F$给出了它的导数。一旦知道$\varphi$可微，不用该定理也能求出公式@eq:inv-implicit-derivative。用链式法则对恒等式$F(x, \varphi(x)) = 0$求导，如@eq:chain-implicit所示：
$$ F_x\big(x, \varphi(x)\big) + F_y\big(x, \varphi(x)\big) \, \varphi'(x) = 0 . $$
该定理保证$\varphi$存在且可微，因此此计算成立。

$x$与$y$的地位可以对调。如果$F_x(a, b) \ne 0$，那么把变量对调后，同一定理说明：在$(a, b)$附近，曲线是函数$x = \psi(y)$的图像。所以在满足$\nabla F \ne \mathbf{0}$的点附近，零集是$x$的函数图像，或是$y$的函数图像。

## 例题

::: example ex:inv-circle (圆)
对$F(x, y) = x^2 + y^2 - 1$，有$F_x = 2x$和$F_y = 2y$。在$(0.6, 0.8)$处，$F_y = 1.6 \ne 0$。定理给出$\varphi$，使$\varphi(0.6) = 0.8$，即$\sqrt{1 - x^2}$，并且
$$ \varphi'(0.6) = -\frac{2 \cdot 0.6}{2 \cdot 0.8} = -0.75 . $$
公式$\varphi'(x) = -x/\sqrt{1 - x^2}$给出相同的值。在$(1, 0)$处，$F_y = 0$，定理不能用来把曲线表示成$y$的函数。但是$F_x = 2 \ne 0$，所以在$(1, 0)$附近，圆是$y$的函数图像，即$x = \sqrt{1 - y^2}$。只有当两个偏导数都为零时，定理才在两个方向上都失效；而圆上没有这样的点。
:::

::: example ex:inv-cubic-curve (没有公式的曲线)
设 $F(x, y) = x^2 y + y^3 - 2$。则
$$ F_x = 2xy, \qquad F_y = x^2 + 3y^2 . $$
在$(1, 1)$处，$F = 0$，并且$F_y = 4 \ne 0$。所以在$(1, 1)$附近，曲线是$C^1$函数$\varphi$的图像，满足$\varphi(1) = 1$，并且
$$ \varphi'(1) = -\frac{F_x(1, 1)}{F_y(1, 1)} = -\frac{2}{4} = -\frac12 . $$
切线是$y = 1 - \tfrac12(x - 1)$，如@fig:inv-implicit-slope所示，它可用来估计$\varphi(1.1) \approx 0.95$。三次方程$y^3 + 1.21 y = 2$的根是$0.94824$。这里$\varphi$在整个数轴上有定义。对每个$x$，函数$y \mapsto y^3 + x^2 y$严格递增，并且趋于$\pm\infty$，所以它恰好一次取到值$2$。例如$\varphi(0) = 2^{1/3}$。
:::

::: figure fig:inv-implicit-slope {fig=n2-implicit-slope width=0.6}
曲线$x^2 y + y^3 = 2$是隐函数$\varphi$的图像。在$(1, 1)$处，梯度$(F_x, F_y) = (2, 4)$垂直于曲线，切线的斜率为$-F_x/F_y = -\tfrac12$。
:::

图中的梯度$\nabla F(1, 1) = (2, 4)$垂直于切向$(1, -\tfrac12)$。这就是第五章的事实：梯度与等值线正交（@prop:chain-gradient-level-set）。公式@eq:inv-implicit-derivative表达了同样的意思：切线方向向量$(1, \varphi'(x))$满足$F_x \cdot 1 + F_y \cdot \varphi'(x) = 0$。

::: pitfall pit:inv-vertical-tangent
条件$F_y(a, b) \ne 0$是充分的，但不是必要的。对$F(x, y) = y^3 - x$，在$(0, 0)$处有$F_y = 3y^2 = 0$，但曲线仍是$\varphi(x) = x^{1/3}$的图像，它在$0$处连续但不可导。对$F(x, y) = (y - x)^2$，也有$F_y(0, 0) = 0$，而零集是函数$\varphi(x) = x$的图像，它是可导的。当$F_y(a, b) = 0$时，定理无法判断，必须直接研究方程。对$F(x, y) = x^2 - y^2$，原点处的零集是两条直线$y = \pm x$，它在$(0, 0)$附近不能表示成坐标轴上任一变量的函数图像。
:::

::: check chk:inv-implicit-two
1. 证明方程$y^5 + y = x$在$\mathbb{R}$上把$y$表示为关于$x$的$C^1$函数$\varphi$，并求$\varphi'(2)$，其中$\varphi(2) = 1$。
2. 方程$e^{y} + xy = 1$在$(0, 0)$处成立。求该曲线在此处的斜率。
:::
