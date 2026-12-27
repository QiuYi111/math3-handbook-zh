---
title: 范德科普引理
---

## 一个一阶导数的界

@thm:hos-nonstationary中的常数依赖于$\varphi$的许多导数。若相位含有参数，则一个固定常数的界可能比快速衰减更有价值。在直线上，一个导数的下界就足够了。

::: theorem thm:hos-van-der-corput (范德科普引理) {lean="none: new; Mathlib has no van der Corput lemma"}
设 $k \ge 1$，且设 $\varphi \colon [a, b] \to \mathbb{R}$在 $[a, b]$上具有 $k$阶连续导数，并满足 $|\varphi^{(k)}| \ge 1$。若 $k = 1$，则 $\varphi'$也单调。则
$$ \Big| \int_a^b e^{i\lambda\varphi(x)} \, dx \Big| \le c_k \, \lambda^{-1/k} , \qquad c_k = 5 \cdot 2^{k-1} - 2 \qquad (\lambda > 0) . $$
:::

所以$c_1 = 3$、$c_2 = 8$和$c_3 = 18$。关于$\varphi$和$[a, b]$的其他事实都不重要。这就是**范德科普引理**。对于$k \ge 2$，证明去掉一个导数阶为$k - 1$且很小的短区间（@fig:hos-van-der-corput）。

::: figure fig:hos-van-der-corput {fig=n13-hos-van-der-corput width=0.8}
从$k = 1$到$k = 2$的步骤适用于具有$\varphi'' \ge 1$的相位。在最低点$c$（阴影部分）附近的长度为$2\delta$的区间上，我们将积分有界地限制为$2\delta$。在区间之外，有$|\varphi'| \ge \delta$，且适用情况$k = 1$。
:::

::: proof
*$k = 1$的情形。* 函数$\varphi'$连续且永不$0$，因此保持一个符号。故$g = \frac{1}{\varphi'}$在$|g| \le 1$上单调，其变化为$|g(b) - g(a)| \le 1$。令$H = \frac{1}{i\lambda} \, e^{i\lambda\varphi}$。则$H' = \varphi' \, e^{i\lambda\varphi}$且$|H| = \frac1\lambda$。由@thm:bv-parts对$H$的实部与虚部分别成立。
$$ \int_a^b e^{i\lambda\varphi} \, dx = \int_a^b g \, H' \, dx = g(b) H(b) - g(a) H(a) - \int_a^b H \, dg . $$
每一项最多为$\frac1\lambda$。这得到$c_1 = 3$。

从$k$到$k + 1$。设$|\varphi^{(k+1)}| \ge 1$。我们可以假设$\varphi^{(k+1)} \ge 1$，因为$-\varphi$会给出取复共轭后的积分。于是$\varphi^{(k)}$递增，且对$x \ge y$有$\varphi^{(k)}(x) - \varphi^{(k)}(y) \ge x - y$。设$c$是$[a, b]$上使$|\varphi^{(k)}|$最小的点。要么$\varphi^{(k)}(c) = 0$，要么$c$是端点，且$\varphi^{(k)}$在$[a, b]$上保持同一符号。两种情形下，对所有$x \in [a, b]$都有$|\varphi^{(k)}(x)| \ge |x - c|$。

设$\delta > 0$。在$[a, b]$中满足$|x - c| \ge \delta$的点至多组成两个区间，且在这些点上有$|\varphi^{(k)}| \ge \delta$。我们在每个区间上对相位$\frac\varphi\delta$取参数$\lambda\delta$应用情形$k$。当$k = 1$时，函数$\varphi'$单调，符合该情形的条件。$[a, b]$的其余部分长度至多为$2\delta$，在其余部分上我们利用$|e^{i\lambda\varphi}| = 1$。综合起来，在$[a, b]$上的积分至多为$2 c_k \, (\lambda\delta)^{-1/k} + 2\delta$。当$\delta = \lambda^{-1/(k+1)}$时，两项同阶。于是$\lambda\delta = \lambda^{k/(k+1)}$，且两个幂都是$\lambda^{-1/(k+1)}$。因此情形$k + 1$成立，其中$c_{k+1} = 2 c_k + 2$。

*这个常数。* 我们有$5 - 2 = 3$和$2 (5 \cdot 2^{k-1} - 2) + 2 = 5 \cdot 2^k - 2$。
:::

若$|\varphi^{(k)}| \ge \mu > 0$，我们把引理应用于$\frac\varphi\mu$和$\lambda\mu$，所得上界为
$$ \Big| \int_a^b e^{i\lambda\varphi(x)} \, dx \Big| \le c_k \, (\lambda\mu)^{-1/k} . $$ {#eq:hos-mu}
对于$k = 1$，该引理对某些不单调的$\varphi'$（@exr:hos-monotone）不成立。

::: example ex:hos-constant ($x^2$对应的常数)
对于$[-1, 1]$上的$\varphi(x) = x^2$，我们有$\varphi'' = 2$。由@eq:hos-mu得$\lambda^{1/2} |I(\lambda)| \le \frac{8}{\sqrt2} = 5.657$。由@eq:hos-fresnel得$\lambda^{1/2} |I(\lambda)| = 2 |F(\sqrt\lambda)|$。计算表明最大值为$2.379$，在$\lambda = 2.30$处取得。当$\lambda \to \infty$时，极限为$\sqrt\pi = 1.772$（@fig:hos-constant）。
:::

::: figure fig:hos-constant {fig=n13-hos-constant width=0.8}
相位$x^2$在$[-1, 1]$上的数$\lambda^{1/2} \, |I(\lambda)|$。它在$\lambda = 2.30$处最大，值为$2.379$，并随着波动减弱而趋于$\sqrt\pi$（虚线）。
:::

## 带振幅的情形

::: proposition prop:hos-amplitude (带振幅的范德科普特引理) {lean="none: new; Mathlib has no van der Corput lemma"}
设$\varphi$如@thm:hos-van-der-corput所述，且设$g \colon [a, b] \to \mathbb{C}$具有有界变差$V(g)$。则
$$ \Big| \int_a^b e^{i\lambda\varphi(x)} \, g(x) \, dx \Big| \le c_k \, \lambda^{-1/k} \, \big( |g(b)| + V(g) \big) . $$
如果$g$具有连续导数，则$V(g) = \int_a^b |g'| \, dx$。
:::

证明见@exr:hos-amplitude：我们用$x \mapsto \int_a^x e^{i\lambda\varphi} \, dt$作分部积分，而这个函数由$[a, x]$上的引理有界。仅要求$g$有界是不够的。当$g = e^{-i\lambda\varphi}$时，没有任何项抵消。

## 无端点的区间

设$k \ge 2$，且设$\varphi$在$\mathbb{R}$上光滑，满足$\varphi^{(k)} \ge 1$。函数$e^{i\lambda\varphi}$在$\mathbb{R}$上的积分作为反常积分收敛。对于$x \ge 0$，有$\varphi^{(k-1)}(x) \ge \varphi^{(k-1)}(0) + x$。因此，当$u$、且$v > u$充分大时，$k - 1$阶导数在$[u, v]$上至少为$\frac u2$，且单调。由$k - 1$情形下的@eq:hos-mu可知，在$[u, v]$上的积分至多为$c_{k-1} (\frac{\lambda u}{2})^{-1/(k-1)}$，当$u \to \infty$时它趋于$0$。另一端同理。界$c_k \lambda^{-1/k}$在每个区间上都成立，因此对极限也成立。

::: example ex:hos-airy-bound (艾里函数的界)
艾里函数对每个实数$x$由反常积分定义：
$$ \operatorname{Ai}(x) = \frac1\pi \int_0^\infty \cos\big( \tfrac{t^3}{3} + xt \big) \, dt = \frac{1}{2\pi} \int_{-\infty}^\infty e^{i(t^3/3 + xt)} \, dt . $$ {#eq:hos-airy}
相位在每个$x$处的三阶导数为$2$。因此积分收敛，且对所有$x$有$|{\operatorname{Ai}(x)}| \le \frac{18}{2\pi} \, 2^{-1/3} < 2.28$。当$x < 0$时相位有两个临界点，当$x > 0$时没有临界点。该引理看不出这一区别。
:::

::: check chk:hos-van-der-corput
1. 在$k = 1$的情况下，证明$|g(a)| + |g(b)| + |g(b) - g(a)| = 2 \max(|g(a)|, |g(b)|)$。这给出了哪些常数$c_k$？
2. @eq:hos-mu为$\int_0^1 e^{i\lambda x^3} \, dx$提供了怎样的界？
3. 在$k = 2$的情形下，引理对$[-1, 1]$上的$\varphi(x) = |x|$成立吗？
:::
