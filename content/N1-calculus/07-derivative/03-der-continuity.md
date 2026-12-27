---
title: 可导函数是连续的
---

图像在$f$上于$a$处出现跳跃，使得差商变得很大。对于第五章的分段常数函数$H$，当$H(x) = 0$时为$x < 0$，当$H(x) = 1$时为$x \ge 0$，在0处的差商为$\big(H(h) - H(0)\big)/h = -1/h$，对于$h < 0$。它在0附近无界，因此$H$在0处不可导。下述定理说明了这种情况是普遍情形。

::: theorem thm:differentiable-continuous (可导函数是连续的)
若$f$在$a$处可导，则$f$在$a$处连续。
:::

::: proof
当$h \ne 0$接近0时，
$$ f(a + h) - f(a) = \frac{f(a + h) - f(a)}{h} \cdot h . $$
当$h \to 0$时，第一个因数趋于$f'(a)$，第二个因数趋于0。由@prop:cont-limit-algebra，乘积趋于$f'(a) \cdot 0 = 0$。所以$\lim_{h \to 0} f(a + h) = f(a)$，这正是$f$在$a$处的连续性。
:::

::: lean thm:differentiable-continuous
:::

逆命题不成立。连续函数不具有导数有三种情形，@fig:der-corner展示了其中两种。

::: figure fig:der-corner {fig=n1-corner width=1}
两个在0处没有导数的连续函数。(a)$|x|$：从右侧作的割线斜率都是1，从左侧作的割线斜率都是$-1$，没有哪条直线是切线。(b)$\sqrt[3]{x}$：过原点的割线越来越陡，图像有竖直切线，但竖直切线不是形如$y = mx + c$的直线。
:::

**角点。** 对于$f(x) = |x|$在0处，商为$|h|/h$，当$h > 0$时为$1$，当$h < 0$时为$-1$。两个单侧极限都存在但不相等，所以极限不存在（见@prop:cont-two-sides）。右导数$f'_+(0) = 1$和左导数$f'_-(0) = -1$就是图像两半的斜率。一般地，$f$在内部点$a$可导，当且仅当两个单侧导数都存在且相等，这同样由@prop:cont-two-sides得出。

**竖直切线。** 对于$f(x) = \sqrt[3]{x}$在0处，商为$\sqrt[3]{h}/h = 1/\sqrt[3]{h^2}$，当$h \to 0$时趋于$\infty$。割线趋近于竖直轴。我们说图像在0处有竖直切线，但$f$在这里不可导：导数是实数，而$\infty$不是实数。对$\sqrt x$从右侧看0处，情况相同。

**振荡。** 对于$g(x) = x \sin(1/x)$，其中$g(0) = 0$（第16章定义$\sin$；我们只用到$|\sin t| \le 1$和@ex:cont-sequential-no-limit的值），在0处的商为
$$ \frac{g(h) - g(0)}{h} = \sin\frac 1h , $$
当$h \to 0$时该式没有极限（见@ex:cont-sequential-no-limit）。所以$g$在0处连续（见@ex:cont-x-sin），但在0处不可导。再乘一个因子$x$，情况就变了。对于$k(x) = x^2 \sin(1/x)$，其中$k(0) = 0$，在0处的商为$h \sin(1/h)$，且$|h \sin(1/h)| \le |h|$。由@prop:cont-squeeze可知它趋于0，所以$k'(0) = 0$。@exr:der-x2-sin表明$k'$在每一点都存在，但在0处不连续。

这些不可导都只发生在个别点上。1872年，魏尔斯特拉斯给出了一个在$\mathbb{R}$上处处连续但在任何点都不可导的函数[@oconnor1998w]。它的图像在各个尺度上都有角点。第14章将这样的函数构造为一系列连续函数的和。

::: pitfall pit:der-formula-at-point
$f'(x)$在$x \ne a$处的公式，对$f'(a)$没有说明。设$f(x) = x^2$对$x \ne 0$成立，并设$f(0) = 1$。当$x \ne 0$时，函数在点$x$附近与$x^2$一致，所以$f'(x) = 2x$，且当$x \to 0$趋近于0时$2x \to 0$。但$f$在0处不连续，所以由@thm:differentiable-continuous可知它在0处没有导数。在特殊点处，要回到@def:derivative的商式。
:::

::: check chk:der-continuity
1. 求$f(x) = |x^2 - 4|$在 2 处的单侧导数。$f$在 2 处可导吗？
2. 设$x \le 1$时$f(x) = x^2$，$x > 1$时$f(x) = 2x - 1$。$f$在 1 处可导吗？
3. $x|x|$在 0 处可导吗？用差商判断。
:::
