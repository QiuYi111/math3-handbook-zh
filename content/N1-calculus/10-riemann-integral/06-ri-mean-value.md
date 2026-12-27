---
title: 积分中值定理
---

$n$个数$y_1, \dots, y_n$的平均值是它们的和除以$n$。等分的黎曼和$\frac{b - a}{n} \sum f(x_k)$除以$b - a$，是$n$个$f$的值的平均值。分割越细，这些平均值越趋近于$\frac{1}{b - a} \int_a^b f$。因此，对在$[a, b]$上可积的$f$，我们称
$$ \mu = \frac{1}{b - a} \int_a^b f $$
$f$在$[a, b]$上的平均值。从面积来看，$\mu$是与曲线下方区域面积相等的矩形的高，该矩形的底为$[a, b]$，如@fig:ri-mean-value-integral所示。如果某时刻$t$房间的温度为$f(t)$，则该房间一天内的平均温度为$\mu$。

::: figure fig:ri-mean-value-integral {fig=n1-mean-value-integral width=0.8}
函数$f(x) = 1 + x - 0.3x^2$在$[0, 3]$上的积分是$4.8$，所以它的平均值是$\mu = 1.6$。高为$\mu$、底为$[0, 3]$的虚线矩形与阴影区域面积相同。图像在$c_1 \approx 0.785$和$c_2 \approx 2.549$处达到高度$\mu$。
:::

由@eq:ri-integral-bounds，平均值介于$f$的下确界与上确界之间。对连续函数，两者都是函数值，中间值定理填补了这一空缺。

::: proposition prop:mean-value-integral (积分中值定理)
设$f$在$[a, b]$上连续。则存在点$c \in [a, b]$，使得
$$ \int_a^b f = f(c) \, (b - a) . $$
:::

::: proof
由@thm:continuous-integrable可知$f$可积。根据极值定理（@thm:extreme-value），存在点$s, t \in [a, b]$，使得对所有$x \in [a, b]$都有$f(s) \le f(x) \le f(t)$。由@eq:ri-integral-bounds，
$$ f(s) \le \mu = \frac{1}{b - a} \int_a^b f \le f(t) . $$
对$s$与$t$之间的闭区间应用中间值定理（@thm:intermediate-value），可得其间一点$c$，满足$f(c) = \mu$。若$s = t$，取$c = s$。则$\int_a^b f = \mu (b - a) = f(c)(b - a)$。
:::

::: lean prop:mean-value-integral
:::

::: example ex:ri-mean-numbers (图形中的数字)
对于$[0, 3]$上的$f(x) = 1 + x - 0.3x^2$，由线性性和积分$\int_0^3 1 \, dx = 3$、$\int_0^3 x \, dx = \tfrac92$、$\int_0^3 x^2 \, dx = 9$（@exr:ri-integral-x）得
$$ \int_0^3 f = 3 + \frac92 - 0.3 \cdot 9 = 4.8 , \qquad \mu = 1.6 . $$
方程$1 + c - 0.3c^2 = 1.6$，即$0.3c^2 - c + 0.6 = 0$，的根是$c = (1 \pm \sqrt{0.28})/0.6$，约为$0.785$和$2.549$。两者都在$[0, 3]$中，所以定理中的点不一定唯一。
:::

对于$[0, 1]$上的$x^2$，平均值是$\tfrac13$，点是$c = 1/\sqrt3 \approx 0.577$。它不是中点$\tfrac12$：图像在右边更陡，右边较大的值把平均值拉高了。

::: example ex:ri-mean-fails (跳跃使定理失效)
设$f = 0$在$[0, 1)$上，$f = 1$在$[1, 2]$上。由可加性和@exr:ri-change-one-point，$\int_0^2 f = 0 + 1 = 1$，所以平均值是$\tfrac12$。函数从不取值$\tfrac12$，所以不存在点$c$。连续性不可或缺。
:::

第二种形式在积分内放入一个权。第13章用这种形式给出数值积分的误差界。

::: proposition prop:ri-weighted-mean-value (带权积分中值定理)
设$f$和$g$在$[a, b]$上连续，且对所有$x$有$g(x) \ge 0$。则存在一点$c \in [a, b]$，使得
$$ \int_a^b f g = f(c) \int_a^b g . $$
:::

::: proof
乘积$fg$是连续的，因此可积。设$f(s)$和$f(t)$分别为$f$的最小值和最大值。由于$g \ge 0$，对所有$x$都有$f(s) g(x) \le f(x) g(x) \le f(t) g(x)$，且顺序规则结合线性性给出
$$ f(s) \int_a^b g \le \int_a^b fg \le f(t) \int_a^b g . $$
若$\int_a^b g = 0$，则两端项为0，所以$\int fg = 0$，任意$c$都行。否则$\int g > 0$，且商$\int fg / \int g$属于$[f(s), f(t)]$。由@thm:intermediate-value，它等于某个介于$s$与$t$之间的$c$处的$f(c)$。
:::

取$g = 1$时，这就是@prop:mean-value-integral。去掉关于$g$的符号条件，结论就不成立：在$[-1, 1]$上取$f(x) = g(x) = x$，由@exr:ri-integral-x，$\int fg = \tfrac23$，但$\int g = 0$。

下一个事实的证明以另一种方式使用了连续性。它说明：一个在某一点为正的连续函数，其积分也为正。

::: proposition prop:ri-positive-integral (函数值取正，积分也取正)
设$f$在$[a, b]$上连续，且对所有$x$有$f(x) \ge 0$，并对某个$x_0 \in [a, b]$有$f(x_0) > 0$。则$\int_a^b f > 0$。
:::

::: proof
由@prop:cont-sign，存在$\delta > 0$，使得对所有满足$|x - x_0| < \delta$的$x \in [a, b]$，$f(x) > f(x_0)/2$。令$[p, q]$为$[a, b]$与$[x_0 - \delta/2, x_0 + \delta/2]$的交集；则$p < q$，且在$[p, q]$上$f(x) > f(x_0)/2$。在$[p, q]$上令$h = f(x_0)/2$，在$[a, b]$的其他各点令$h = 0$。则$f \ge h$。由可加性，$\int_a^b h = 0 + h \cdot (q - p) + 0 > 0$，其中@exr:ri-change-one-point处理$p$和$q$处的值。由序的规则，$\int f \ge \int h > 0$。
:::

因此，连续函数$f \ge 0$若满足$\int_a^b f = 0$，就是零函数。@exr:ri-positive表明这里需要连续性。

::: check chk:ri-mean-value
1. 求$f(x) = x$在$[a, b]$上的平均值，以及@prop:mean-value-integral中的点$c$。
2. 对$[-1, 1]$上的$f(x) = x^2$，求@prop:mean-value-integral的所有点$c$。
3. 对$g(x) = x$使用@prop:ri-weighted-mean-value，证明对每个连续函数$f$，$\int_0^1 x f(x) \, dx = \tfrac12 f(c)$对某个$c \in [0, 1]$成立。
:::
