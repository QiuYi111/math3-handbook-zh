---
title: 求导法则
---

定义给出了几个函数的导数。本节的法则能求由这些函数经和、积、商和复合得到的一切函数的导数，不必为每个函数重新求极限。

::: theorem thm:derivative-rules (和、积与商的求导法则)
设$f$和$g$在$a$处可导，$c$是一个数。则$f + g$、$cf$和$fg$在$a$处可导，且
$$ (f + g)'(a) = f'(a) + g'(a) , \qquad (cf)'(a) = c f'(a) , \qquad (fg)'(a) = f'(a) g(a) + f(a) g'(a) . $$
若还有$g(a) \ne 0$，则$f/g$在$a$附近有定义，并在$a$处可导，且
$$ \Big( \frac fg \Big)'(a) = \frac{f'(a) g(a) - f(a) g'(a)}{g(a)^2} . $$
:::

::: proof
$f + g$的差商是$f$和$g$的差商之和，$cf$的差商是$f$的差商的$c$倍。因此前两条法则由@prop:cont-limit-algebra推出。对乘积，我们在分子中加上再减去$f(a) g(a + h)$：
$$ \frac{f(a + h) g(a + h) - f(a) g(a)}{h} = \frac{f(a + h) - f(a)}{h} \, g(a + h) + f(a) \, \frac{g(a + h) - g(a)}{h} . $$
当$h \to 0$时，两个商分别趋于$f'(a)$和$g'(a)$，且$g(a + h) \to g(a)$，因为由@thm:differentiable-continuous知$g$在$a$处连续。由极限法则得到$f'(a) g(a) + f(a) g'(a)$。

对商，$g$在$a$处连续且$g(a) \ne 0$，所以由@prop:cont-sign存在一个$\delta > 0$，使得当$|x - a| < \delta$时$g(x) \ne 0$。在这个区间上$1/g$有定义，并且当$0 < |h| < \delta$时
$$ \frac1h \Big( \frac{1}{g(a + h)} - \frac{1}{g(a)} \Big) = - \frac{g(a + h) - g(a)}{h} \cdot \frac{1}{g(a + h) \, g(a)} . $$
该式趋于$-g'(a)/g(a)^2$。所以$(1/g)'(a) = -g'(a)/g(a)^2$。再对乘积$f \cdot (1/g)$用乘积法则，得到
$$ \Big( \frac fg \Big)'(a) = \frac{f'(a)}{g(a)} - \frac{f(a) g'(a)}{g(a)^2} = \frac{f'(a) g(a) - f(a) g'(a)}{g(a)^2} . $$
:::

::: lean thm:derivative-rules
:::

乘积法则有几何图示。设$f$和$g$为正数，把$f(x) g(x)$看作边长为$f(x)$和$g(x)$的矩形面积。当$x$增加$h$时，两条边分别增加$\Delta f = f(a + h) - f(a)$和$\Delta g = g(a + h) - g(a)$，@fig:der-product-rule-area表示新的面积。面积的增量为$\Delta f \, g(a) + f(a) \, \Delta g + \Delta f \, \Delta g$。除以$h$，前两项给出乘积法则，角落一项$\Delta f \, \Delta g / h$趋于0。

::: figure fig:der-product-rule-area {fig=n1-product-rule-area width=0.7}
乘积$f(a) g(a)$是一个矩形的面积。当$x$从$a$增大到$a + h$时，面积增加了两个长条$\Delta f \, g(a)$和$f(a) \, \Delta g$，以及一个小角$\Delta f \, \Delta g$。每个长条的大小为$h$，小角的大小为$h^2$。
:::

::: proposition prop:power-rule (幂法则)
对每个整数$n \ge 1$，函数$x^n$在$\mathbb{R}$上可导，且$(x^n)' = n x^{n - 1}$。
:::

::: proof
对$n$用数学归纳法。当$n = 1$时，由@ex:der-from-definition得$(x)' = 1 = 1 \cdot x^0$。设$(x^n)' = n x^{n - 1}$。因为$x^{n + 1} = x \cdot x^n$，乘积法则给出
$$ (x^{n + 1})' = 1 \cdot x^n + x \cdot n x^{n - 1} = (n + 1) x^n . $$
:::

由和法则，每个多项式在$\mathbb{R}$上可导，且导数仍是多项式：对$p(x) = \sum_{k=0}^{n} c_k x^k$，得到$p'(x) = \sum_{k=1}^{n} k c_k x^{k - 1}$。由商法则，每个有理函数$p/q$在$q \ne 0$成立的每一点处可导。@exr:der-integer-powers把幂法则推广到所有整数$n$。

::: example ex:der-rules (运用法则)
1. $p(x) = 3x^4 - 5x^2 + 7$有$p'(x) = 12x^3 - 10x$。
2. 对于$x \ne 1$，
$$ \Big( \frac{x^2 + 1}{x - 1} \Big)' = \frac{2x(x - 1) - (x^2 + 1) \cdot 1}{(x - 1)^2} = \frac{x^2 - 2x - 1}{(x - 1)^2} . $$
3. 对于$x > 0$，乘积法则给出$(x \sqrt x)' = \sqrt x + x \cdot \frac{1}{2\sqrt x} = \frac32 \sqrt x$。所以幂法则对$x^{3/2}$也成立；@sec:der-inverse对每个有理数幂证明了它。
:::

最有用的法则是复合函数的求导法则。对于$h(x) = (1 + x^2)^{10}$，我们可以把幂展开成20次多项式，但**链式法则**能直接给出导数。其思想见@fig:der-chain-rule-gears：在$a$附近，函数$g$把很短的长度大约拉伸$g'(a)$倍；在$g(a)$附近，函数$f$把它们大约拉伸$f'(g(a))$倍。所以$f \circ g$大约把它们拉伸为两倍之积。

::: figure fig:der-chain-rule-gears {fig=n1-chain-rule-gears width=0.9}
链式法则：设$g(x) = x^2$在$a = 1$处、且$f(u) = u^{3/2}$在$b = g(1) = 1$处，其中$g'(1) = 2$，$f'(1) = \tfrac32$。长为$0.1$的区间$[1, 1.1]$经$g$变为$[1, 1.21]$，长度约为$2 \cdot 0.1$，再经$f$变为$[1, 1.331]$，长度约为$\tfrac32 \cdot 2 \cdot 0.1 = 0.3$。复合函数是$x^3$，它在1处的导数为3。
:::

::: theorem thm:chain-rule (链式法则)
设$g$在包含$a$的开区间上定义，并且在$a$处可导。设$f$在开区间$J$上定义，且包含$b = g(a)$，并在$b$处可导。则$f \circ g$在包含$a$的开区间上定义，它在$a$处可导，且
$$ (f \circ g)'(a) = f'(g(a)) \, g'(a) . $$
:::

::: proof
由@thm:differentiable-continuous知，函数$g$在$a$处连续，并且$J$包含区间$(b - r, b + r)$，其中$r > 0$。因此存在$\delta > 0$，使得当$|x - a| < \delta$时$|g(x) - b| < r$成立，且$f \circ g$在$(a - \delta, a + \delta)$上有定义。

由@prop:linear-approximation可知，存在一个函数$\varepsilon$，使得
$$ f(b + k) = f(b) + f'(b) k + k \, \varepsilon(k) , $$
其中$\varepsilon$在 0 处连续，且$\varepsilon(0) = 0$。对$|h| < \delta$，令$k(h) = g(a + h) - g(a)$。则$g(a + h) = b + k(h)$，且
$$ f(g(a + h)) - f(g(a)) = f'(b) \, k(h) + k(h) \, \varepsilon(k(h)) = \big( f'(b) + \varepsilon(k(h)) \big) \, k(h) . $$
对于$h \ne 0$我们除以$h$：
$$ \frac{f(g(a + h)) - f(g(a))}{h} = \big( f'(b) + \varepsilon(k(h)) \big) \, \frac{g(a + h) - g(a)}{h} . $$
当$h \to 0$时，最后一个商趋于$g'(a)$。函数$h \mapsto k(h)$在 0 处连续，且$k(0) = 0$，而$\varepsilon$在 0 处连续，所以由@thm:composition-continuous得$\varepsilon(k(h)) \to \varepsilon(0) = 0$。极限运算法则给出极限$f'(b) \, g'(a)$。
:::

在莱布尼茨的记号下，以$y = f(u)$和$u = g(x)$表示时，链式法则可写为
$$ \frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx} , $$
看起来像是$du$的约分。这种表象是良好的记忆辅助，但证明还需要更多内容，如下述陷阱所示。

::: pitfall pit:der-chain-false-proof
链式法则的一个简短证明是乘以并除以$g(a + h) - g(a)$：
$$ \frac{f(g(a + h)) - f(g(a))}{h} = \frac{f(g(a + h)) - f(g(a))}{g(a + h) - g(a)} \cdot \frac{g(a + h) - g(a)}{h} . $$
当$g(a + h) = g(a)$时，这种证法就会失败，即使步骤$h$可以任意接近 0 也不例外。常值函数$g$会出现这种情况；$g(x) = x^2 \sin(1/x)$在 0 附近也会出现这种情况，因为它在每个$x = 1/(n\pi)$处的值都是 0。上述证明从未除以$k(h)$，因此对所有情况都成立。
:::

::: example ex:der-chain (使用链式法则)
1. $\big((1 + x^2)^{10}\big)' = 10 (1 + x^2)^9 \cdot 2x = 20x(1 + x^2)^9$，其中$f(u) = u^{10}$，$g(x) = 1 + x^2$。
2. $\big(\sqrt{1 + x^2}\big)' = \dfrac{1}{2\sqrt{1 + x^2}} \cdot 2x = \dfrac{x}{\sqrt{1 + x^2}}$，其中$f(u) = \sqrt u$，它对于$u > 0$可导。
3. $\Big(\dfrac{1}{(1 + x^2)^3}\Big)' = -\dfrac{1}{(1 + x^2)^6} \cdot 3(1 + x^2)^2 \cdot 2x = -\dfrac{6x}{(1 + x^2)^4}$，其中$f(u) = 1/u$，$g(x) = (1 + x^2)^3$，并对$g$再用一次链式法则。
4. 第16章证明了$\sin' = \cos$。由此可知$\big(\sin(x^2)\big)' = 2x \cos(x^2)$。
:::

::: check chk:der-rules
1. 求$\dfrac{x^3 - 2x}{x^2 + 1}$的导数。
2. 用链式法则对$(2x + 1)^5$求导，并将$x^4$在导数中的系数与$(2x + 1)^5$的展开式进行对比。
3. 求$\sqrt{x^2 - 2x + 5}$的导数，并说明它在整个$\mathbb{R}$上为何可导。
:::
