---
title: 黎曼问题与大时间
---

问题@eq:pcs-law，其数据为
$$ g(x) = u_- \ \text{ for } x < 0 , \qquad g(x) = u_+ \ \text{ for } x > 0 $$ {#eq:pcs-riemann-data}
两个数$u_-$和$u_+$构成**黎曼问题**。数据在每个尺度上都相同，因此解只依赖于$\frac xt$。它是更长解的基本组成部分，也是@sec:pcs-godunov中数值方法的基本组成部分。

::: theorem thm:pcs-riemann (黎曼问题) {lean="none: needs the entropy solution theory with jumps and fans, which Mathlib does not have"}
设$f \in C^1(\mathbb{R})$严格凸。数据为@eq:pcs-riemann-data的熵解是

1. 常数，若$u_- = u_+$；
2. 速度为$s = \frac{f(u_+) - f(u_-)}{u_+ - u_-}$的冲击波$u = u_-$（当$x < st$时）、$u = u_+$（当$x > st$时），若$u_- > u_+$；
3. @prop:pcs-fan的扇形，若$u_- < u_+$。

若$f$严格凹，则冲击波对应$u_- < u_+$，扇形对应$u_- > u_+$。
:::

::: proof
由@cor:pcs-unique可知，熵解至多有一个。所以我们只需验证这些函数都是熵解。每种情况下都有$u = g$，其中$C$为常数，这对$|x| \ge Ct$成立，因此$|u(x, t) - g(x)|$的积分至多为$2C|u_+ - u_-|t$，且数据取到了。第1部分显然成立。

第2部分。对于$u_- > u_+$，弦条件@eq:pcs-chord成立，因为凸函数的图像位于其弦的下方。将$\sigma(t) = st$和$D = \mathbb{R} \times (0, \infty)$代入@prop:pcs-entropy-jump得@eq:pcs-entropy。

第3部分。设$u = \varphi(\frac xt)$为扇形，设$k$为一个数。则$\max(\varphi, k)$是@prop:pcs-fan在取值$\max(u_-, k)$和$\max(u_+, k)$处的函数，或为常数。$\min(\varphi, k)$也是如此。因此$\max(u, k)$和$\min(u, k)$都满足$t > 0$的积分方程。由@eq:pcs-max-min可知，两个方程之差为@eq:pcs-entropy，且两边相等。

若$f$严格凹，令$v(x, t) = -u(x, t)$、$F(v) = -f(-v)$。则$F$严格凸，且$u$是$f$的熵解当且仅当$v$是$F$的熵解：$u$和$k$的不等式就是$v$和$-k$的不等式。两个值的顺序相反。
:::

## 冲击波相遇

从黎曼问题出发，我们可以手工构造更长的解。两列波相遇时，就重新开始。

::: example ex:pcs-merge (两道冲击波合并)
对 burgers 方程，令$g = 2$在$x < 0$上，$g = 1$在$0 < x < 1$上，$g = 0$在$x > 1$上。第一个冲击波的速度是$\frac{2 + 1}{2} = \frac32$，第二个是$\frac{1 + 0}{2} = \frac12$。它们在$\frac32 t = 1 + \frac12 t$时相遇，位置为$t = 1$和$x = \frac32$。从那时起，数据变为一个 riemann 问题，左侧为$2$，右侧为$0$。因此有一道冲击波$x = \frac32 + (t - 1) = t + \frac12$，速度为$1$（@fig:pcs-merge）。所有跃变都向下，因此@prop:pcs-entropy-jump在$(\frac32, 1)$以外成立，而单个点没有影响（@sec:pcs-integral）。

在时间$1$之后，数据$2$（当$x < \frac12$时）与数据$0$（当$x > \frac12$时）给出相同的解。中间状态消失得无影无踪。
:::

::: figure fig:pcs-merge {fig=n9-pcs-merge width=0.7}
@ex:pcs-merge在$(x, t)$平面中的解，其值分布在三个区域及细特征线上。激波（粗线）在$(\frac32, 1)$处汇合。
:::

::: example ex:pcs-box (冲击波遇到扇形波)
对 burgers 方程，令$g = 1$在$[0, 1]$上，其他位置为$g = 0$。在$x = 0$处数据上升，$x = 0$和$x = t$之间出现扇形$u = \frac xt$。在$x = 1$处数据下降，一个冲击波以速度$\frac12$开始。扇形的前沿$x = t$与冲击波$x = 1 + \frac t2$在$t = 2$和$x = 2$处相遇。

此后，冲击波左侧的值为$\frac{\sigma}{t}$，右侧的值为$0$。因此冲击波满足
$$ \sigma'(t) = \frac{\sigma(t)}{2t} , \qquad \sigma(2) = 2 , \qquad \text{which gives } \sigma(t) = \sqrt{2t} . $$ {#eq:pcs-box-shock}
解为$\frac xt$（当$0 < x < \sqrt{2t}$时），其他位置为$0$（@fig:pcs-box）。总量保持不变：$\int_0^{\sqrt{2t}} \frac xt \, dx = 1$。最大值是$\sqrt{2/t}$。
:::

::: figure fig:pcs-box {fig=n9-pcs-box width=0.75}
数据为$1$（当$[0, 1]$时）时的解。扇形用阴影表示。冲击波（粗线）从$x = 1$开始，速度为$\frac12$，在$(2, 2)$处遇到扇形的边缘，此后沿$x = \sqrt{2t}$前进。
:::

::: example ex:pcs-sine-shock (破裂后的正弦波)
设$u_t + uu_x = 0$，其中$g(x) = \sin x$。由@ex:pfo-breaking-sine知，解在$t = 1$之前是光滑的，在$x = \pi$处破裂。设$t > 1$。由对称性$u(2\pi - x, t) = -u(x, t)$，我们寻找位于$x = \pi$的冲击波，其左侧值为$w$，右侧值为$-w$。它的速度是$\frac{w - w}{2} = 0$，符合预期。

从$\xi = \pi - z$出发的特征线携带值$\sin z$，它在时间$t$到达$x = \pi$，若
$$ z = t \sin z . $$ {#eq:pcs-sine-shock}
对于$t > 1$，这恰好有一个解$z \in (0, \pi)$，因为$\frac{z}{\sin z}$从$1$增加到$\infty$。映射$\xi \mapsto \xi + t\sin \xi$是从$|\xi| \le \pi - z$到$|x| \le \pi$的双射：其导数$1 + t\cos \xi$至少为$1 - t\cos z = 1 - z\cot z > 0$。因此$u$在冲击波之间是光滑的，并以$2\pi$为周期。跃变向下，其高度为$2w = 2\sin z = \frac{2z}{t}$。对于$t = \frac\pi2$，得到$z = \frac\pi2$，最大高度为$2$。对于$t = 2$，得到$z = 1.8955$和$w = 0.9477$。当$t$很大时，$z$接近$\pi$，高度按$\frac{2\pi}{t}$衰减。
:::

## 长时间

在@ex:pcs-box中，高度按$\frac{1}{\sqrt t}$衰减。这是一个普遍事实。

::: proposition prop:pcs-decay (衰减) {lean="none: needs the Lax-Oleinik formula, which Mathlib does not have"}
设$f \in C^2(\mathbb{R})$，且$f'' \ge \theta > 0$；设$g$有界且可积；设$u$为解@eq:pcs-lax-oleinik。则对所有$t > 0$和$x \notin N_t$，
$$ |u(x, t)| \le \Big( \frac{2}{\theta t} \int_{-\infty}^\infty |g(y)| \, dy \Big)^{1/2} . $$ {#eq:pcs-decay}
:::

证明思路：若$u(x, t) = w > 0$，则由@eq:pcs-one-sided可知，紧邻$x$左侧的$u$不可能很小。那里的值至少构成一个高为$w$、底为$\theta tw$的三角形。其面积$\frac12 \theta tw^2$至多为$\int |u(y, t)| \, dy \le \int |g| \, dy$。@exr:pcs-decay-proof要求给出细节。对于数据$1$（在$[0, 1]$上），上界为$\sqrt{2/t}$，因此该常数是最优的。

对于紧支集数据，Burgers 方程的解在很长时间后，几乎在两冲击波之间为$\frac xt$，在外部为$0$。图像像字母 N，该函数称为[N波]{.idx}。@fig:pcs-n-wave给出了一个例子，@exr:pcs-lax1957中你将证明它。只有数据中的两个数保留下来。

::: figure fig:pcs-n-wave {fig=n9-pcs-n-wave width=0.9}
$u_t + uu_x = 0$的解：在$(-1, 0)$处取$g = -1$，在$(0, 1)$处取$g = 2$，其他位置为$g = 0$，时间分别为$t = 0$、$2$和$8$。从$t = 2$起，当$-\sqrt{2t} < x < 2\sqrt t$时$u = \frac xt$，外部为$u = 0$。两个三角形的面积保持为$1$和$2$。
:::

::: check chk:pcs-riemann
1. 求解$f(u) = u^4$的黎曼问题：先取$u_- = 1$、$u_+ = 0$，再取$u_- = 0$、$u_+ = 1$。
2. 在什么时刻，@ex:pcs-box中解的最大值等于$\frac12$？
3. 对于数据$g = 1$（在$[0, 1]$上），到时间$t = 8$时数据还剩下什么：这些值来自哪些点$y$？
:::
