---
title: 方向导数与Gâteaux导数
---

弗雷歇导数要求对所有方向同时给出余项的一个界。较弱的概念则一次只看一个方向。沿直线$t \mapsto a + t v$，映射$f$成为$Y$中的一条曲线，它在$t = 0$处的导数是$Y$中的一个向量。

## 沿直线的导数

设 $U \subseteq X$ 为开集，设 $f \colon U \to Y$，且设 $a \in U$ 和 $v \in X$。函数 $f$ 在点 $a$ 沿方向 $v$ 的方向导数是极限
$$ \partial_v f(a) = \lim_{t \to 0} \frac{f(a + t v) - f(a)}{t} $$ {#eq:bder-directional}
在$Y$中，当它存在时。这里$t$是实数且$t \ne 0$。对于$X = \mathbb{R}^n$和$v = e_i$，它是偏导数。

::: definition def:bder-gateaux (Gâteaux 导数)
映射$f$在$a$处 Gâteaux 可微，是指对每个$v \in X$，$\partial_v f(a)$都存在，且映射$v \mapsto \partial_v f(a)$是线性有界的。这个有界线性映射就是$f$在$a$处的**Gâteaux 导数**。
:::

::: lean def:bder-gateaux
:::

有些书籍不要求线性性或有界性。我们同时要求两者，使得Gâteaux导数是$L(X, Y)$中的元素，如同Fréchet导数。

::: proposition prop:bder-frechet-gateaux (Fréchet 导数蕴含 Gâteaux 导数)
设$f$在$a$处可微。则$f$在$a$处 Gâteaux 可微，且对每个$v \in X$有$\partial_v f(a) = Df(a) v$。
:::

::: proof
对于$v = 0$两边都是$0$。对于$v \ne 0$将$h = t v$代入@eq:bder-frechet。然后
$$ \Big\lVert \frac{f(a + t v) - f(a)}{t} - Df(a) v \Big\rVert = \frac{\lVert r(t v) \rVert}{\lVert t v \rVert} \, \lVert v \rVert , $$
且右边趋于$0$，当$t \to 0$时。
:::

::: lean prop:bder-frechet-gateaux
:::

所以 Fréchet 导数可以逐个方向来计算。实际做法是：把$\partial_v f(a)$看作实变量$t$的导数来计算，检查所得结果关于$v$是线性有界的，再估计余项。@sec:bder-examples中的导数就是这样得到的。对于$F(f) = \int_0^1 f^2$，
$$ \frac{d}{dt} \Big|_{t = 0} \int_0^1 (f + t h)^2 \, dx = \frac{d}{dt} \Big|_{t = 0} \Big( \int_0^1 f^2 + 2 t \int_0^1 f h + t^2 \int_0^1 h^2 \Big) = 2 \int_0^1 f h . $$

## 一个不是 Fréchet 导数的 Gâteaux 导数

@prop:bder-frechet-gateaux的逆命题不成立，即使在平面上也是如此。一个映射可以在某点有Gâteaux导数，却在该点不连续。

::: proposition prop:bder-gateaux-not-frechet (有 Gâteaux 导数但没有 Fréchet 导数)
设 $f(x, y) = x^3 y / (x^6 + y^2)$ 对于 $(x, y) \ne (0, 0)$，且 $f(0, 0) = 0$。则 $f$ 在原点处具有 Gâteaux 导数 $0$，但 $f$ 在该点不连续，因此它在该点不可微。
:::

::: proof
设 $v = (u, w) \ne 0$。对于 $t \ne 0$，
$$ \frac{f(t u, t w)}{t} = \frac{t u^3 w}{t^4 u^6 + w^2} . $$
对于$w = 0$，商是$0$。对于$w \ne 0$，当$t \to 0$时，它趋近于$0 / w^2 = 0$。因此，对每个$v$都有$\partial_v f(0) = 0$，零映射是线性的且有界。在曲线$y = s x^3$上，具有$x \ne 0$，
$$ f(x, s x^3) = \frac{s x^6}{x^6 + s^2 x^6} = \frac{s}{1 + s^2} . $$
对于$s = 1$，这个值是$\frac12$，而且可以取离原点任意近的点。所以$f$在$0$处不连续，由@prop:bder-unique可知它在该处不可微。
:::

::: lean prop:bder-gateaux-not-frechet
:::

@fig:bder-gateaux-fail展示了等值线。函数$f$在每条三次曲线$y = s x^3$上是常值。斜率为$m \ne 0$的直线上的点$(x, m x)$落在截距为$s = m / x^2$的三次曲线上，且$s / (1 + s^2) \to 0$当$x \to 0$时。所以$f$沿每条直线趋于$0$，但这些三次曲线在原点处与$x$轴相切，并把值$\frac12$带到原点。

::: figure fig:bder-gateaux-fail {fig=n3-bder-gateaux-fail width=0.95}
函数$f(x, y) = x^3 y / (x^6 + y^2)$。（a）曲线$y = s x^3$，其上$f = s/(1 + s^2)$；在$y = x^3$上值为$\frac12$，在$y = -x^3$上值为$-\frac12$。（b）沿直线$y = x$的值在$t = 0$处趋于$0$，且沿曲线$y = x^3$恒为$\frac12$。
:::

方向导数也可以存在但不具备线性性质。对于$f(x, y) = x^2 y / (x^4 + y^2)$与$f(0, 0) = 0$，可得$\partial_v f(0) = u^2 / w$，其中$v = (u, w)$与$w \ne 0$（@exr:bder-gateaux-examples）。该函数在所有方向上都有方向导数，但没有Gâteaux导数。

::: pitfall
Gâteaux 导数没有链式法则。映射$g(t) = (t, t^3)$是光滑的，且@prop:bder-gateaux-not-frechet的$f$在原点处有 Gâteaux 导数$0$。但对$t \ne 0$和$f(g(0)) = 0$，有$f(g(t)) = \frac12$，所以$f \circ g$在$0$处甚至不连续。@sec:bder-rules中的链式法则需要外层映射的 Fréchet 导数。
:::

Gâteaux 导数仍然有用。当它在$a$附近存在，并且随点连续变化时，它就是 Fréchet 导数。我们在@sec:bder-c1中用中值不等式证明这一点。

::: check chk:bder-gateaux
1. 设$f(x, y) = x y^2 / (x^2 + y^2)$对于$(x, y) \ne 0$和$f(0) = 0$。计算$\partial_v f(0)$对于$v = (u, w)$。它关于$v$是线性的吗？
2. 证明范数$f(x) = \lVert x \rVert$在范数空间$X \ne \{0\}$中于$0$处没有Gâteaux导数。
3. 设$\delta(f) = f(0)^2$在$C[0, 1]$上。计算$\partial_h \delta(f)$。
:::
