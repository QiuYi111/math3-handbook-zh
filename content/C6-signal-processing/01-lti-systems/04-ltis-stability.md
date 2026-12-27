---
title: 稳定性
---

机器中的滤波器长期运行，面对的输入是它以前从未见过的。什么时候有界输入总能给出有界输出？

## 有界输入，有界输出

运行和$y[n] = y[n-1] + x[n]$的脉冲响应是单位阶跃$u$。从时间$0$开始的输入$1, 1, 1, \dots$以$1$为界，但输出是$n + 1$。当$y[n] = 0.9\, y[n-1] + 0.1\, x[n]$满足$\lvert x[n] \rvert \le 1$时，界$\lvert y[n-1] \rvert \le 1$可以推出$\lvert y[n] \rvert \le 0.9 + 0.1 = 1$。因此该输出始终以$1$为界。

::: definition def:ltis-stable (稳定滤波器)
脉冲响应为$h$的滤波器称为**有界输入有界输出稳定**，简称稳定，如果对每个有界信号$x$，卷积$x * h$存在且有界。
:::

::: lean def:ltis-stable
:::

这个定义并不要求一个对所有输入都成立的常数，但这样的常数确实存在。

::: theorem thm:ltis-stability (稳定性)
滤波器稳定，当且仅当它的脉冲响应$h$属于$\ell^1$。此时映射$x \mapsto x * h$在$\ell^\infty$上有界，其范数恰好是$\lVert h \rVert_1$。
:::

::: proof
若$h \in \ell^1$，则由@prop:ltis-convolution-rules[(a)]结合$p = \infty$可知输出存在且满足$\lVert x * h \rVert_\infty \le \lVert h \rVert_1 \lVert x \rVert_\infty$。因此滤波器是稳定的，其范数至多为$\lVert h \rVert_1$。

反过来，设滤波器稳定。我们选择输入，使时间$0$处求和中的每个乘积都为正：
$$ x[k] = \frac{\overline{h[-k]}}{\lvert h[-k] \rvert} \quad \text{if } h[-k] \ne 0, \qquad x[k] = 0 \quad \text{otherwise}. $$ {#eq:ltis-worst-input}
这个信号以$1$为界，且$x[k]\, h[-k] = \lvert h[-k] \rvert$。由于$(x * h)[0]$存在，可知$\sum_k \lvert h[-k] \rvert < \infty$，即$h \in \ell^1$。对于$h \ne 0$，同样的输入满足$\lVert x \rVert_\infty = 1$和$(x * h)[0] = \lVert h \rVert_1$。因此范数至少为$\lVert h \rVert_1$。
:::

::: lean thm:ltis-stability
:::

见@fig:ltis-worst-input。

::: figure fig:ltis-worst-input {fig=c6-ltis-worst-input width=1}
最坏的有界输入。（a）$n \ge 0$时的脉冲响应$h[n] = 0.8^n \cos \frac{\pi n}{3}$。（b）取值$1$和$-1$的输入，在每个时刻$k \le 0$都与$h[-k]$同号。（c）输出在时刻$0$达到$\lVert h \rVert_1 \approx 3.525$。任何以$1$为界的输入都不能更高。
:::

::: example ex:ltis-norms (四个滤波器的范数)
三邻域的平均值和权重$\frac14, \frac12, \frac14$都满足$\lVert h \rVert_1 = 1$，递推关系也如此，因为$\sum_n 0.1 \cdot 0.9^n = 1$。对任何满足$h \ge 0$的滤波器，最坏的输入是常数。

对于$h[n] = 0.8^n \cos \frac{\pi n}{3}$，余弦依次取$1, \frac12, -\frac12, -1, -\frac12, \frac12$。因此大小每三步按因子$0.8^3 = 0.512$重复，所以$\lVert h \rVert_1 = \frac{1 + 0.4 + 0.32}{1 - 0.512} \approx 3.525$。纯音达不到此值。该滤波器对音调的最大放大值是$2.793$，出现在$\omega \approx 1.056$。
:::

递推式$y[n] = a\,y[n-1] + x[n]$在$n \ge 0$时有$h[n] = a^n$。由几何级数可知，它恰在$\lvert a \rvert < 1$时稳定，此时其范数为$\frac{1}{1 - \lvert a \rvert}$。

每一个有限冲激响应滤波器都是稳定的。下一节将求出$\ell^2$上的范数。

::: check chk:ltis-stability
1. 具有$h[n] = \frac{1}{n+1}$（$n \ge 0$）的滤波器稳定吗？给出一个有界输入来支持你的答案。
2. $\ell^\infty$在$y[n] = x[n] - x[n-1]$上的范数是多少？哪个输入能达到这个范数？
:::
