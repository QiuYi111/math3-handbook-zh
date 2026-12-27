---
title: 基本定理的第一种形式
---

@fig:ftc-strip说明了为什么$F' = f$成立。当$x$移动到$x + h$时，积分函数增加了一条带形区域
$$ F(x + h) - F(x) = \int_x^{x + h} f(t) \, dt . $$
如果$f$在$x$处连续，且$h$很小，则$f(t)$在带状区域内接近$f(x)$。该带状区域接近一个宽为$h$、高为$f(x)$的矩形，差商$\big( F(x + h) - F(x) \big)/h$接近$f(x)$。

::: figure fig:ftc-strip {fig=n1-ftc-strip width=0.8}
$f(t) = 0.6 + 0.8t - 0.15t^2$的图象下方从$x = 1.4$到$x + h = 2.1$的条带区域，$h = 0.7$足够大，可看清各部分。该条带的面积是$F(x + h) - F(x) = 1.07415$，高为$f(x) = 1.426$的虚线矩形的面积是$f(x) h = 0.9982$。两者之差是矩形上方的狭窄区域；当$h \to 0$时，它与$h$相比变得很小。
:::

::: theorem thm:ftc-first (微积分基本定理，第一形式)
设$f$在$[a, b]$上可积，令$F(x) = \int_a^x f$为其积分函数。若$f$在点$c \in [a, b]$连续，则$F$在$c$处可导且
$$ F'(c) = f(c) . $$
当$c = a$或$c = b$时，导数是@def:differentiable-on所指的单侧导数。
:::

::: proof
设$h \ne 0$且$c + h \in [a, b]$。由@eq:ri-additivity-any-order形式的可加性，得$F(c + h) - F(c) = \int_c^{c + h} f$，这对$h < 0$也成立。常数$f(c)$的积分为$\int_c^{c + h} f(c) \, dt = f(c) h$，所以
$$ \frac{F(c + h) - F(c)}{h} - f(c) = \frac1h \int_c^{c + h} \big( f(t) - f(c) \big) \, dt . $$ {#eq:ftc-quotient}
设$\varepsilon > 0$。因为$f$在$c$处连续，所以存在$\delta > 0$，使所有满足$|t - c| < \delta$的$t \in [a, b]$都有$|f(t) - f(c)| < \varepsilon$。设$0 < |h| < \delta$。介于$c$与$c + h$之间的每个$t$都满足$|t - c| \le |h| < \delta$，因此在该区间上$-\varepsilon < f(t) - f(c) < \varepsilon$。该区间长度为$|h|$，由@eq:ri-integral-bounds可得
$$ \Big| \int_c^{c + h} \big( f(t) - f(c) \big) \, dt \Big| \le \varepsilon |h| . $$
由@eq:ftc-quotient，差商与$f(c)$至多相差$\varepsilon$。这对每个满足$0 < |h| < \delta$的$h$都成立，因此当$h \to 0$时，差商的极限为$f(c)$。在$c = a$处只出现$h > 0$，在$c = b$处只出现$h < 0$，由此得到单侧导数。
:::

::: lean thm:ftc-first
:::

::: corollary cor:ftc-continuous (连续被积函数)
如果$f$在$[a, b]$上连续，则其积分函数$F$在$[a, b]$上可导，且$F' = f$。
:::

因此，积分使函数的光滑程度提高一级。可积函数的积分函数$F$连续（@prop:integral-function-continuous）；连续函数的积分函数$F$可导，且导数连续。在开区间上，属于$C^k$类的函数，其积分函数属于$C^{k+1}$类（@def:class-ck）。

## 不连续点

该定理对$f$不连续的点不适用。@fig:ftc-chain展示了跳跃点处可能出现的情况。

::: figure fig:ftc-chain {fig=n1-ftc-chain width=1}
(a) $[0, 4]$上的函数：当$t < 2$时$f(t) = 0.5 + 0.5t$，当$t \ge 2$时$f(t) = 0.5$，在 2 处有跳跃。(b) 它的积分函数$F$：当$x \le 2$时$F(x) = 0.5x + 0.25x^2$，当$x \ge 2$时$F(x) = 2 + 0.5(x - 2)$。(c) $F$的导数：除 2 外，它与$f$一致。在 2 处，左导数为$1.5$，右导数为$0.5$，所以$F'(2)$不存在。
:::

在跳跃点处，@fig:ftc-strip条带的高度在 2 的左侧接近$1.5$，在右侧接近$0.5$，所以两个单侧差商的极限不同。@exr:ftc-jumps对这一点给出了一般证明。另一方面，只在一点改变$f$，不会改变任何积分（@exr:ri-change-one-point），因此完全不改变$F$。

::: example ex:ftc-one-point (导数不是被积函数的例子)
在$[-1, 1]$上，令$f(0) = 1$，且$f(t) = 0$对$t \ne 0$。则对所有$x$都有$F(x) = \int_{-1}^x f = 0$，因此$F'(0) = 0 \ne f(0)$。函数$F$在 0 处可导，但它在 0 处的导数不是$f(0)$。第一种形式要求被积函数在该点连续。
:::

## 依赖于$x$的极限

利用链式法则（@thm:chain-rule），第一种形式也能用来求积分限是$x$的函数的积分导数。

::: example ex:ftc-variable-limit (上限为$x^2$)
设$G(x) = \int_0^{x^2} \sqrt{1 + t^4} \, dt$，其中$x \in \mathbb{R}$。被积函数在$\mathbb{R}$上连续。因此$F(u) = \int_0^u \sqrt{1 + t^4} \, dt$对所有实数$u$都有定义，并且在每个区间$[-r, r]$上，由@cor:ftc-continuous得$F'(u) = \sqrt{1 + u^4}$。由于$G(x) = F(x^2)$，由链式法则得
$$ G'(x) = F'(x^2) \cdot 2x = 2x \sqrt{1 + x^8} . $$
对于依赖于$x$的下限，先使用$\int_{u(x)}^{c} f = -\int_c^{u(x)} f$。例如，$H(x) = \int_x^1 \sqrt{1 + t^4} \, dt = -F(x) + F(1)$有$H'(x) = -\sqrt{1 + x^4}$。
:::

我们在这个例子中从未计算过$F$，也没有任何中学阶段的函数公式可以给出它。第一种形式仍然能求出$F$的导数。

::: pitfall pit:ftc-not-a-formula
第一种形式证明了连续函数具有导数为$f$的函数，即$F$。它并不保证能用多项式、根号、$F$、$\exp$、$\ln$和$\sin$表示$\cos$。对于$\sqrt{1 + t^4}$或$\exp(-t^2)$，不存在这样的公式，这是利奥维尔在1830年代提出的定理。函数$F$依然存在，其值可以用求和来计算。
:::

::: check chk:ftc-first
1. 求 $F'(x)$ 对 $F(x) = \int_0^x (1 + t^2)^5 \, dt$ 的导数，不展开幂运算。
2. 求 $G'(x)$ 对 $G(x) = \int_x^3 \frac{dt}{1 + t^4}$ 的导数。
3. 令$f(t) = -1$对$t < 0$，且$f(t) = 1$对$t \ge 0$，在$[-1, 1]$上。其积分函数$F$在哪些点可导？在这些点上$F'$是多少？使用@ex:ftc-integral-functions。
:::
