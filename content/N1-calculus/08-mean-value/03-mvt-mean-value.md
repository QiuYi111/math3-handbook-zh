---
title: 中值定理
---

把罗尔定理的图像倾斜一下，让两个端点处在不同高度。水平切线就变成了与弦平行的切线。这就是中值定理，它的证明就是把这种倾斜还原回去。

::: theorem thm:mean-value (中值定理)
设$f$在$[a, b]$上连续，在$(a, b)$上可导，且$a < b$。则存在一个$c \in (a, b)$，使得
$$ f'(c) = \frac{f(b) - f(a)}{b - a} . $$ {#eq:mvt-mean-value}
:::

::: proof
设$m = \big(f(b) - f(a)\big)/(b - a)$为弦的斜率，设$\ell(x) = f(a) + m(x - a)$为过$(a, f(a))$和$(b, f(b))$的直线。函数$g = f - \ell$在$[a, b]$上连续，在$(a, b)$上可导，且$g'(x) = f'(x) - m$。此外$g(a) = 0$和$g(b) = f(b) - f(a) - m(b - a) = 0$。由@thm:rolle可知存在一个$c \in (a, b)$，满足$g'(c) = 0$，即$f'(c) = m$。
:::

::: lean thm:mean-value
:::

**中值定理**是@thm:mean-value的名称。用运动来说，设$f(t)$是汽车在时刻$t$的位置。那么@eq:mvt-mean-value的右边是在$[a, b]$上的平均速度，而$f'(c)$是在时刻$c$的速度。定理指出，存在一个时刻，此时速度等于平均速度。@eq:mvt-mean-value还有两种有用的形式。第一种是
$$ f(b) - f(a) = f'(c)\,(b - a) . $$
第二种令$b = a + h$，并把$c = a + \theta h$写成$0 < \theta < 1$：
$$ f(a + h) = f(a) + f'(a + \theta h)\, h . $$
与@prop:linear-approximation的线性近似相比，在那里斜率是$f'(a)$，并加上了一个误差项。在这里没有误差项，但斜率是在$a$和$a + h$之间的某个未知点处取得的。这种形式也适用于$h < 0$，根据$[a + h, a]$定理。

::: example ex:mvt-root-101 (一个根的估计)
设$f(x) = \sqrt x$在$[100, 101]$上。中值定理给出一个$c \in (100, 101)$，使得
$$ \sqrt{101} - 10 = \frac{1}{2\sqrt c} . $$
由于$10 < \sqrt c < \sqrt{101} < 11$，右边介于$\tfrac1{22}$与$\tfrac1{20}$之间。所以$10.045 < \sqrt{101} < 10.05$。事实上$\sqrt{101} = 10.0498\ldots$。这个定理给出的是一个界限，而不只是估计，因为我们知道$c$所在的区间。
:::

柯西证明了包含两个函数的定理形式。设一个点在平面上运动，在时刻$t$的位置为$\big(g(t), f(t)\big)$。从起点到终点的弦的方向为$\big(g(b) - g(a), f(b) - f(a)\big)$，在时刻$t$的速度为$\big(g'(t), f'(t)\big)$。该定理说明，在某个时刻，速度与弦平行，如图@fig:mvt-cauchy-mvt所示。

::: theorem thm:cauchy-mean-value (柯西中值定理)
设$f$和$g$在$[a, b]$上连续，在$(a, b)$上可导，且$a < b$。则存在$c \in (a, b)$，使得
$$ \big(f(b) - f(a)\big)\, g'(c) = \big(g(b) - g(a)\big)\, f'(c) . $$
若另外对所有$x \in (a, b)$都有$g'(x) \ne 0$，则$g(b) \ne g(a)$，且
$$ \frac{f(b) - f(a)}{g(b) - g(a)} = \frac{f'(c)}{g'(c)} . $$ {#eq:mvt-cauchy}
:::

::: proof
设 $h(x) = \big(f(b) - f(a)\big) g(x) - \big(g(b) - g(a)\big) f(x)$。它在 $[a, b]$上连续，在 $(a, b)$上可导。将乘积展开以求得
$$ h(a) = f(b) g(a) - f(a) g(b) = h(b) . $$
由@thm:rolle可知，存在一个$c \in (a, b)$，满足$h'(c) = 0$，这就是第一个结论。若$g' \ne 0$在$(a, b)$上成立，则$g(b) \ne g(a)$成立，否则对$g$应用@thm:rolle将得到$g'$的一个根。因此我们可以除以$g'(c)$和$g(b) - g(a)$，得到@eq:mvt-cauchy。
:::

::: figure fig:mvt-cauchy-mvt {fig=n1-cauchy-mvt width=0.75}
曲线$t \mapsto \big(g(t), f(t)\big) = (3t - t^2, t)$在$0 \le t \le 2.5$上从$(0, 0)$到$(1.25, 2.5)$的部分及其弦。在时刻$t = 1.25$，速度$\big(g'(t), f'(t)\big) = (0.5, 1)$与弦平行，该处的切线用彩色画出。曲线在$t = 1.5$处掉头，因此它不是$g$的函数图像。
:::

对于$g(x) = x$，该定理就是中值定理。不能把中值定理分别用于$f$和$g$来证明：那样会得到两个点$c_1$和$c_2$，它们一般不同，@exr:mvt-cauchy-practice给出了一个例子。柯西形式是@sec:mvt-lhopital中洛必达法则的工具。

::: check chk:mvt-mean-value
1. 求出中值定理对$x^3$在$[0, 3]$上给出的所有点$c$。
2. 用中值定理证明：当$x > 0$时，$\sqrt{1 + x} < 1 + \tfrac x2$。
3. 一辆汽车70分钟行驶了100千米。证明：在某一时刻，它的速度超过每小时85千米。
:::
