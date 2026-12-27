---
title: 高斯积分
---

正态曲线$y = e^{-x^2}$没有公式形式的原函数，正如@sec:tech-table所说。但它的总面积有闭式：是$\sqrt \pi$。@fig:tech-gaussian展示了这块面积。我们给出一个只用一元微积分的证明，方法是把一个积分对参数$t$求导。

::: figure fig:tech-gaussian {fig=n1-gaussian width=0.9}
钟形曲线$y = e^{-x^2}$在$[-3, 3]$上，其下方区域涂有阴影。总面积是$\sqrt \pi \approx 1.77245$。在$[-3, 3]$上的部分约为$1.77241$，所以在$\pm 3$之外的两个尾部加起来小于$10^{-4}$。虚线曲线$e^{-x}$在$x \ge 1$时位于钟形曲线上方，并给出了右尾的上界。
:::

积分收敛。在$[0, 1]$上函数连续，在$[1, \infty)$上它至多为$e^{-x}$，如同@ex:tech-comparisons的第一部分所述。因此$\int_0^\infty e^{-x^2} \, dx$收敛；又因为$e^{-x^2}$是偶函数，$\int_{-\infty}^{0}$也收敛，且值相同。

## 积分号下的微分

设$h(t, x)$是二元实值函数。对于固定的$x$，用$\dot h(t, x)$和$\ddot h(t, x)$分别表示函数$t \mapsto h(t, x)$的一阶和二阶导数。

::: lemma lem:tech-differentiate-under (积分号下的微分)
设$J$为开区间，并设$h : J \times [a, b] \to \mathbb{R}$。假设

1. 对于每一个$x \in [a, b]$，函数$t \mapsto h(t, x)$在$J$上二阶可导；
2. 对于每一个$t \in J$，函数$x \mapsto h(t, x)$和$x \mapsto \dot h(t, x)$在$[a, b]$上连续；
3. 存在常数$M$，使得对所有$t \in J$和$x \in [a, b]$，都有$\lvert \ddot h(t, x) \rvert \le M$。

那么$H(t) = \int_a^b h(t, x) \, dx$在$J$上可导，且$H'(t) = \int_a^b \dot h(t, x) \, dx$。
:::

::: proof
固定$t \in J$和$x \in [a, b]$，并令$s \ne 0$满足$t + s \in J$。令$g(\tau) = h(\tau, x)$。由中值定理（@thm:mean-value）可知，存在一个$\tau$介于$t$和$t + s$之间，使得$g(t + s) - g(t) = s \, g'(\tau)$。导数$g'$的导数为$g''$，且$\lvert g'' \rvert \le M$，因此由@prop:mvt-lipschitz可得$\lvert g'(\tau) - g'(t) \rvert \le M \lvert \tau - t \rvert \le M \lvert s \rvert$。于是
$$ \big\lvert h(t + s, x) - h(t, x) - s \, \dot h(t, x) \big\rvert = \lvert s \rvert \, \lvert g'(\tau) - g'(t) \rvert \le M s^2 . $$
这对每个$x \in [a, b]$都成立。$x$的三个函数都连续，因此可积；再由@thm:integral-properties的顺序性质可得
$$ \Big\lvert H(t + s) - H(t) - s \int_a^b \dot h(t, x) \, dx \Big\rvert \le M s^2 (b - a) . $$
两边除以$\lvert s \rvert$。差商$\frac{H(t + s) - H(t)}{s}$与$\int_a^b \dot h(t, x) \, dx$之差至多为$M \lvert s \rvert (b - a)$，而当$s \to 0$时它趋于 0。
:::

::: lean lem:tech-differentiate-under
:::

## 积分的值

::: theorem thm:gaussian-integral (高斯积分)
$$ \int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt \pi . $$ {#eq:tech-gaussian}
:::

::: proof
对实数$t$，令
$$ G(t) = \Big( \int_0^t e^{-x^2} \, dx \Big)^2 , \qquad H(t) = \int_0^1 \frac{e^{-t^2 (1 + x^2)}}{1 + x^2} \, dx . $$
我们证明$G + H$为常数，然后令$t \to \infty$。

由基本定理的第一形式（@thm:ftc-first）和链式法则，得$G'(t) = 2 e^{-t^2} \int_0^t e^{-x^2} \, dx$。

对$H$，令$h(t, x) = e^{-t^2 (1 + x^2)}/(1 + x^2)$。由@thm:exp-derivative和链式法则，
$$ \dot h(t, x) = -2t \, e^{-t^2 (1 + x^2)} , \qquad \ddot h(t, x) = \big( 4t^2 (1 + x^2) - 2 \big) e^{-t^2 (1 + x^2)} . $$
在$J = (-T, T)$上且对$x \in [0, 1]$有$\lvert \ddot h \rvert \le 8T^2 + 2$，因为指数因子至多为 1。@lem:tech-differentiate-under的其他条件都满足，因为$h$和$\dot h$都由连续函数构成。由于$T$任意，该引理对每个实数$t$给出
$$ H'(t) = -2t \int_0^1 e^{-t^2} e^{-t^2 x^2} \, dx = -2 e^{-t^2} \int_0^1 t \, e^{-(tx)^2} \, dx = -2 e^{-t^2} \int_0^t e^{-u^2} \, du . $$
最后一步是在$t \ne 0$时作代换$u = tx$（@cor:ftc-linear-substitution），而在$t = 0$时两边都为 0。因此$G'(t) + H'(t) = 0$对所有$t$成立，且由@prop:zero-derivative-constant知$G + H$为常数。在$t = 0$时得到
$$ G(t) + H(t) = G(0) + H(0) = 0 + \int_0^1 \frac{dx}{1 + x^2} = \arctan 1 = \frac\pi4 , $$
其中$\arctan 1 = \pi/4$来自第 16 章。

现在令$t \to \infty$。由于$e^{-t^2 (1 + x^2)} \le e^{-t^2}$，有$0 \le H(t) \le e^{-t^2} \cdot \frac\pi4$，它趋于 0。所以$G(t) \to \frac\pi4$。积分$\int_0^t e^{-x^2} \, dx$在$t > 0$时为正，且等于$\sqrt{G(t)}$，由平方根函数的连续性，它趋于$\frac{\sqrt \pi}{2}$。因此$\int_0^\infty e^{-x^2} \, dx = \frac{\sqrt \pi}{2}$。由对称性，在$(-\infty, 0]$上的积分值相同，两者之和为$\sqrt \pi$。
:::

多变量微积分讲义的体积分用通常的极坐标证明，其中$\big( \int e^{-x^2} \, dx \big)^2$变成$e^{-(x^2 + y^2)}$在平面上的积分。

::: example ex:tech-normal-density (标准正态密度)
标准正态分布的密度是$\varphi(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2}$。对$b > 0$，代换$x = \sqrt 2 \, u$（@cor:ftc-linear-substitution）给出$\int_0^b e^{-x^2/2} \, dx = \sqrt 2 \int_0^{b/\sqrt 2} e^{-u^2} \, du$。当$b \to \infty$时，它趋于$\sqrt 2 \cdot \frac{\sqrt \pi}{2}$。所以$\int_{-\infty}^{\infty} e^{-x^2/2} \, dx = \sqrt{2\pi}$，且$\int_{-\infty}^{\infty} \varphi = 1$。总概率为 1，这是应当的。概率论讲义的体积分以此为基础。
:::

::: example ex:tech-gaussian-numbers (尾部有多大？)
3 之后的尾部很小。对$x \ge 3$，有$x^2 \ge 3x$，所以由@prop:improper-comparison得
$$ \int_3^\infty e^{-x^2} \, dx \le \int_3^\infty e^{-3x} \, dx = \frac{e^{-9}}{3} \approx 4.1 \times 10^{-5} . $$
所以$\int_{-3}^{3} e^{-x^2} \, dx$与$\sqrt \pi$之差小于$8.3 \times 10^{-5}$。实际差值约为$3.9 \times 10^{-5}$。
:::

::: check chk:tech-gaussian
1. 计算$\int_{-\infty}^{\infty} e^{-4x^2} \, dx$。
2. 用原函数计算$\int_0^\infty x e^{-x^2} \, dx$。为什么这个积分比@eq:tech-gaussian更容易？
3. 在@thm:gaussian-integral的证明中，哪里用到了$t$可以为负？这个证明能否避开这一点？
:::
