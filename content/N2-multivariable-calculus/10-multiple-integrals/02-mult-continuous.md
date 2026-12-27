---
title: 连续函数可积
---

证明$[a, b]$上的连续函数可积（@thm:continuous-integrable）时，用到一个事实：紧集上的连续函数一致连续。这个事实对$\mathbb{R}^n$中的每个紧集都成立（@thm:uniform-continuity-rn），所以证明可用于盒子。还需要引入一个名词。边长为$h_1, \dots, h_n$的盒子$R$，其直径是$\operatorname{diam} R = \sqrt{h_1^2 + \dots + h_n^2}$，即最长对角线的长度。$R$中两点在坐标$i$上的差不超过$h_i$，所以它们的距离不超过$\operatorname{diam} R$。

::: theorem thm:continuous-integrable-box (盒子上的连续函数可积)
设$Q$是$\mathbb{R}^n$中的盒子，$f \colon Q \to \mathbb{R}$连续。则$f$在$Q$上可积。更具体地说，对每个$\varepsilon > 0$，存在$\delta > 0$，使得对$Q$的每个划分$P$，只要其所有子盒子的直径都小于$\delta$，就有$U(f, P) - L(f, P) \le \varepsilon \, v(Q)$。
:::

::: proof
盒子 $Q$ 是紧致的，所以 $f$ 在 $Q$ 上由 @thm:extreme-value-rn 有界，并且由 @thm:uniform-continuity-rn 一致连续。设 $\varepsilon > 0$，并选择 $\delta > 0$，使得对所有在 $Q$ 中满足 $\lVert \mathbf{x} - \mathbf{y} \rVert < \delta$ 的 $\mathbf{x}, \mathbf{y}$ 都有 $|f(\mathbf{x}) - f(\mathbf{y})| < \varepsilon$。设 $P$ 为一个子盒直径小于 $\delta$ 的划分。每个子盒 $R$ 都是紧致的，因此由 @thm:extreme-value-rn 可知，在 $R$ 中存在点 $\mathbf{x}$ 和 $\mathbf{y}$，满足 $f(\mathbf{x}) = M_R(f)$ 和 $f(\mathbf{y}) = m_R(f)$。它们的距离小于 $\delta$，所以 $M_R(f) - m_R(f) < \varepsilon$。因此
$$ U(f, P) - L(f, P) = \sum_R \big( M_R(f) - m_R(f) \big) v(R) \le \varepsilon \sum_R v(R) = \varepsilon \, v(Q) , $$
由@lem:mult-volume-sum知，具有小子盒子的划分是存在的：把每条边分成$k$等份，取$k$足够大，使$\operatorname{diam} Q / k < \delta$。由于$\varepsilon$是任意的，由@prop:mult-riemann-criterion知$f$可积。
:::

::: lean thm:continuous-integrable-box
:::

这个证明得到的还不止是可积性。对于$P$，每个黎曼和$S$与积分都介于$L(f, P)$和$U(f, P)$之间，所以
$$ \Big| S - \int_Q f \Big| \le \varepsilon \, v(Q) $$ {#eq:mult-riemann-sum-error}
只要所有子盒子的直径都小于$\delta$，就有上式成立。也就是说：对连续函数，当子盒子变小时，不管在子盒子中取哪些点，黎曼和都趋于积分。@sec:mult-cubature利用这一点来计算积分。

## 积分的规则

N1（@thm:integral-properties）的规则在方块上成立，证明相同。

::: theorem thm:mult-integral-properties (盒子上的积分性质)
设$f$和$g$在盒$Q$上可积，且$c$为一个实数。

1. 函数$f + g$和$cf$可积，且$\int_Q (f + g) = \int_Q f + \int_Q g$和$\int_Q cf = c \int_Q f$成立。
2. 若在$Q$上$f \le g$，则$\int_Q f \le \int_Q g$。
3. 函数$|f|$可积，且$\big| \int_Q f \big| \le \int_Q |f|$。
4. 若在$Q$上$m \le f \le M$，则$m \, v(Q) \le \int_Q f \le M \, v(Q)$。
5. 若$P$是$Q$的一个划分，则$f$在每个子盒$R$上关于$P$可积，且$\int_Q f = \sum_R \int_R f$。
:::

::: proof
第1到3部分的证明与@thm:integral-properties的证明相同，只需把区间换成子盒。第4部分由第2部分和@chk:mult-boxes的第2部分推出。对于第5部分，令$\varepsilon > 0$，并选取划分$P'$，使$U(f, P') - L(f, P') < \varepsilon$成立。由@lem:mult-refinement可知，可将$P'$替换为它与$P$的公共加细，因此可取$P'$为$P$的加细。位于$P$的某个子盒$R$内的$P'$的子盒构成$R$的一个划分$P'_R$，并且
$$ L(f, P') = \sum_R L(f, P'_R) , \qquad U(f, P') = \sum_R U(f, P'_R) . $$
每一项$U(f, P'_R) - L(f, P'_R)$都至少为0，且这些项的和小于$\varepsilon$，所以每一项都小于$\varepsilon$，故$f$在$R$上可积。$\int_Q f$和$\sum_R \int_R f$这两个数都介于$L(f, P')$与$U(f, P')$之间，因此它们之差小于$\varepsilon$。由于$\varepsilon$可以任意小，所以它们相等。
:::

::: lean thm:mult-integral-properties
:::

::: pitfall pit:mult-bounded-needed
函数必须有界，@eq:mult-sums的和才是数，但有界并不足以保证可积。在$Q = [0, 1]^2$上，当$x$和$y$都是有理数时，令$f(x, y) = 1$；其他情形令$f(x, y) = 0$。每个小方块都含有这两类点，所以对每个划分都有$L(f, P) = 0$和$U(f, P) = 1$，因此$f$不可积。这就是@prop:ri-dirichlet中的函数在两个变量下的情形。
:::

::: example ex:mult-midpoint-sum (一个黎曼和)
设$f(x, y) = e^{x + y}$在$Q = [0, 1]^2$上，切成边长为$\frac12$的四个正方形，取每个正方形的中心。这些中心的值分别为$x + y$、$\frac12$、1、1和$\frac32$，因此黎曼和为
$$ \tfrac14 \big( e^{1/2} + 2e + e^{3/2} \big) \approx 2.892 . $$
正如@sec:mult-fubini将说明的，这个积分是$(e - 1)^2 \approx 2.952$，所以这个粗略的和与它相差不到$0.07$。
:::

::: check chk:mult-continuous
1. 设$f$在$Q$上连续，$f \ge 0$，并假设在$Q$的某点$\mathbf{a}$处$f(\mathbf{a}) > 0$成立。证明$\int_Q f > 0$。
2. 设$f(x, y) = x^2 + y^2$在$Q = [0, 1]^2$上。要使$U(f, P) - L(f, P) \le 0.01$成立，小方块必须多小？使用$Q$上的界$|f(\mathbf{x}) - f(\mathbf{y})| \le 2\sqrt2 \lVert \mathbf{x} - \mathbf{y} \rVert$。
:::
