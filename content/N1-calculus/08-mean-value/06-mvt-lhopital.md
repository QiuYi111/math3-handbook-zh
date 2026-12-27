---
title: 洛必达法则
---

第五章通过代数计算了诸如$\lim_{x \to 0} \big(\sqrt{1 + x} - 1\big)/x = \tfrac12$这样的极限：乘以$\sqrt{1 + x} + 1$。当分子和分母都趋于0时，极限取决于它们趋于零的速度，而导数可以衡量这种速度。在0附近，分子大约是$\tfrac12 x$，分母是$x$，因此商大约是$\tfrac12$。柯西中值定理使这一结果精确化。

::: theorem thm:lhopital (洛必达法则)
设$f$和$g$在$(a, b)$上可导，且对所有$x \in (a, b)$有$g'(x) \ne 0$。假设$f(x) \to 0$和$g(x) \to 0$在$x \to a^+$处成立，且
$$ \frac{f'(x)}{g'(x)} \to L \quad \text{as } x \to a^+ . $$
然后 $g(x) \ne 0$ 对于 $x \in (a, b)$，且 $f(x)/g(x) \to L$ 等于 $x \to a^+$。同样的结论适用于 $x \to b^-$，对于内点处的双边极限，以及 $L = \infty$ 或 $L = -\infty$。
:::

::: proof
令$f(a) = g(a) = 0$。那么对每个$x \in (a, b)$，$f$和$g$都在$[a, x]$上连续，在$(a, x)$上可导，且在那里$g' \ne 0$。由@thm:cauchy-mean-value，$g(x) = g(x) - g(a) \ne 0$，并且存在$c_x \in (a, x)$使
$$ \frac{f(x)}{g(x)} = \frac{f(x) - f(a)}{g(x) - g(a)} = \frac{f'(c_x)}{g'(c_x)} . $$
设$\varepsilon > 0$，取$\delta > 0$满足：对$a < t < a + \delta$有$|f'(t)/g'(t) - L| < \varepsilon$。对于$a < x < a + \delta$，点$c_x$在$(a, a + \delta)$内，因此$|f(x)/g(x) - L| < \varepsilon$。对于$x \to b^-$，证明相同，只需用$[x, b]$，且双边极限等于两个单边极限（@prop:cont-two-sides）。对于$L = \infty$，把$\varepsilon$的条件换成$f'(t)/g'(t) > M$。
:::

::: lean thm:lhopital
:::

@fig:mvt-lhopital展示了$f(x) = \sqrt{1 + x} - 1$和$g(x) = x$在0附近的规则。

::: figure fig:mvt-lhopital {fig=n1-lhopital width=1}
（a）函数$f(x) = \sqrt{1 + x} - 1$和$g(x) = x$在0附近的情况。两者都趋于0，且在0附近，$f$的图像接近虚线$\tfrac12 x$。（b）商$f(x)/g(x)$（在0处无定义），以及导数之商$f'(x)/g'(x) = 1/\big(2\sqrt{1 + x}\big)$，用彩色画出。当$x \to 0$时，两者都趋于$\tfrac12$。
:::

::: example ex:mvt-lhopital (利用洛必达法则求极限)
1. $\displaystyle\lim_{x \to 1} \frac{x^5 - 1}{x^3 - 1} = \lim_{x \to 1} \frac{5x^4}{3x^2} = \frac53$。该法则适用于1附近不含0的区间，那里$g'(x) = 3x^2 \ne 0$。
2. 对于$\displaystyle\lim_{x \to 0} \frac{\sqrt{1 + x} - 1 - x/2}{x^2}$，该法则给出商$\dfrac{\frac12 (1 + x)^{-1/2} - \frac12}{2x}$，其形式再次为$0/0$。对其再应用一次法则：导数之商为$-\tfrac14 (1 + x)^{-3/2} / 2$，其趋于$-\tfrac18$。因此，第二个商趋于$-\tfrac18$，由该法则可知，第一个商也趋于相同值。
3. 利用第16章的导数$\sin' = \cos$和$\cos' = -\sin$，以及同一章的极限$\sin x / x \to 1$，可得$\displaystyle\lim_{x \to 0} \frac{1 - \cos x}{x^2} = \lim_{x \to 0} \frac{\sin x}{2x} = \frac12$。
:::

在第二个例子中，该法则用了两次。每一步都需要满足条件：两个函数都趋于0，且分母的导数在该点附近不为0。然后从后往前推：最后一个商的极限给出前一个商的极限。

该法则还有其他形式。对于$x \to \infty$，对小的$t > 0$令$F(t) = f(1/t)$，$G(t) = g(1/t)$。由@thm:chain-rule，$F'(t)/G'(t) = f'(1/t)/g'(1/t)$，所以$0^+$处关于$F$和$G$的法则，给出$\infty$处关于$f$和$g$的法则。若用$|g(x)| \to \infty$代替$f(x), g(x) \to 0$，该法则也成立，证明思路相同，但需要更细心；@exr:mvt-lhopital-infinity证明了这一形式。用它和第16章的导数，可得对每个$r > 0$，当$x \to \infty$时$\ln x / x^{r} \to 0$。

::: pitfall pit:mvt-lhopital-hypotheses
该法则需要$0/0$（或$\infty/\infty$）的形式。对于$\lim_{x \to 1} (x^2 + 1)/(x + 1)$，导数之商为$2x/1 \to 2$，但由连续性，极限是$2/2 = 1$。另外，若$f'/g'$没有极限，该法则不提供信息。对于$f(x) = x^2 \sin(1/x)$和$g(x) = x$，商$f(x)/g(x) = x \sin(1/x)$趋于0，但$f'(x)/g'(x) = 2x \sin(1/x) - \cos(1/x)$在0处没有极限（第16章）。
:::

::: check chk:mvt-lhopital
1. 计算 $\lim_{x \to 0} \big((1 + x)^{1/3} - 1\big)/x$。
2. 计算 $\lim_{x \to 2} (x^4 - 16)/(x^3 - 8)$。
3. 用该法则三次计算$\lim_{x \to 0} \big((1 + x)^{1/2} - 1 - x/2 + x^2/8\big)/x^3$。
:::
