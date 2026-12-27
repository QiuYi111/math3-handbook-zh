---
title: 练习
---

::: exercise exr:anzf-zeta-half {level=2}
数$S = \sum_{n \ge 1} (-1)^{n + 1} n^{-1/2}$等于$(1 - \sqrt2) \, \zeta(\frac12)$乘以@eq:gz-eta。对$j \ge 0$取$a_j = (10 + j)^{-1/2}$，并令$\Delta a_j = a_j - a_{j + 1}$，$\Delta^2 a_j = \Delta a_j - \Delta a_{j + 1}$，以此类推。这些差值都是正数，并且随着$j$增大而递减。

1. 证明 $a_0 - a_1 + a_2 - \cdots = \frac12 a_0 + \frac12 (\Delta a_0 - \Delta a_1 + \Delta a_2 - \cdots)$。
2. 使用四次，然后由满足$n \le 14$的项求出$S$，并给出误差的界。
3. 求$\zeta(\frac12)$，误差小于$2 \cdot 10^{-5}$。
:::

::: exercise exr:anzf-factor-line {level=1}
证明对所有实数$t$成立$|X(\frac12 + it)| = 1$。使用@eq:anzf-factor-symmetric。
:::

::: exercise exr:anzf-minus-one-line {level=1}
找出两个正数$c$和$C$，使得对每个$\varepsilon > 0$和所有足够大的$t$，$|\zeta(-1 + it)|$与$t^{3/2}$的商都介于$c - \varepsilon$和$C + \varepsilon$之间。
:::

::: exercise exr:anzf-negative-odd {level=1}
设$k \ge 1$。使用@thm:anzf-zeta-em，取$N = 1$和$K = k$，并在$s = 1 - 2k$处。为什么余数为$0$？由此推出$\zeta(1 - 2k)$的值，并与@prop:gz-zeta-bernoulli比较。
:::

::: exercise exr:anzf-trivial-zeros {level=2}
忘记你对$\zeta$在临界带外零点的了解。仅使用@eq:anzf-log-derivative和$\frac{\Gamma'}{\Gamma}$的极点来找出$\zeta$在带外的所有零点及其阶数。
:::

::: exercise exr:anzf-theta-half {level=2}
设 $\theta_2(t) = \sum_{n \in \mathbb{Z}} e^{-\pi (n + 1/2)^2 t}$ 对于 $t > 0$。

1. 将$\theta_2(\frac1t)$写成$\sqrt t$乘以一个对$n$求的和式，其中各项都是实数。
2. 证明 $\theta(\frac t4) = \theta(t) + \theta_2(t)$。
3. 求$\sqrt t \, \theta_2(t)$当$t \to 0$时的极限。
:::

::: exercise exr:anzf-pl-strip {level=2}
设 $f(s) = \exp(-i \exp(\pi i s))$。

1. 求 $|f(\sigma + it)|$。
2. 哪些整数$k$能使$f$在直线$\sigma = k$和$\sigma = k + 1$上都被$1$界住，但在两线之间的带域中却无界？
3. 这些带域不满足@thm:anzf-phragmen-lindelof的哪一条假设？
:::

::: exercise exr:anzf-no-zero-six {level=2}
不用计算机证明$\zeta$没有满足$|\gamma_\rho| \le 6$的非平凡零点。只能使用@eq:anzf-b-sum、@eq:anzf-b-value和@prop:anzf-zeros。
:::

::: exercise exr:anzf-b-value {level=2}
由@eq:anzf-log-derivative在$s = 0$处及@prop:anzf-zeta-prime-zero中的数值求出$B$。可使用$\Gamma'(1) = -\gamma$。
:::

::: exercise exr:anzf-divergent {level=2}
证明$\sum_\rho \frac{1}{|\rho|}$发散。（将$\xi(\sigma)$的增长，与一个$\sum \frac{1}{|\rho|}$收敛的乘积的增长作比较。）
:::

::: exercise exr:anzf-unbounded {level=3}
证明 $\zeta(\frac12 + it)$在 $t \ge 1$上无界。

1. 设$\sigma > 1$和$S = \sup_{t \ge 1} |\zeta(\sigma + it)|$。当$k \ge 1$时，对$\zeta(s)^k$应用@prop:anzf-mean-dirichlet，并令$k \to \infty$，证明$S = \zeta(\sigma)$。
2. 假设$\zeta(\frac12 + it)$在$t \ge 1$上有界。在半带域中使用@thm:anzf-phragmen-lindelof，并得出矛盾。
:::

::: exercise exr:anzf-three-lines {level=3}
设$f$在$a \le \sigma \le b$上连续且有界，并在内部全纯。设$M(\sigma)$为$|f|$在通过$\sigma$的垂直线上的上确界。证明哈达玛三线定理：$M(\sigma)^{b - a} \le M(a)^{b - \sigma} M(b)^{\sigma - a}$对$a < \sigma < b$成立。
:::

::: exercise exr:anzf-xi-derivative {level=3}
证明$\xi'$的所有零点位于开带域$0 < \sigma < 1$内。
:::

::: exercise exr:anzf-fourth-moment {level=3}
令 $\sigma > 1$。证明 $|\zeta(\sigma + it)|^4$ 对 $1 \le t \le T$ 的平均值在 $T \to \infty$ 时趋近于 $\frac{\zeta(2\sigma)^4}{\zeta(4\sigma)}$。
:::

::: exercise exr:anzf-riemann-memoir {level=4 source=riemann1859}
阅读黎曼的论文，可用原文或 Edwards 书中的译本。列出其中关于$\zeta$、$\xi$和素数个数的论断。对每一项说明：黎曼是否证明了它，是本章还是 N5 证明了它，其余部分在哪里证明。
:::

::: exercise exr:anzf-siegel {level=4 source=siegel1932}
阅读 Siegel 关于黎曼笔记的记述，或 Edwards 书的第7章。

1. Siegel 从笔记中取用了$\zeta(s)$的哪两个公式？
2. 假设$\zeta(s) = \sum_{n \le m} n^{-s} + X(s) \sum_{n \le m} n^{s - 1} + r(s)$，其中$m = \lfloor \sqrt{t/2\pi} \rfloor$在临界线上。证明由此得到@eq:anzf-riemann-siegel中的和，其误差的绝对值为$|r(s)|$。
:::

::: exercise exr:anzf-compute {level=2 compute=true}
计算$\zeta(\frac12 + 1000i)$，证明其误差小于$5 \cdot 10^{-11}$（舍入除外）。对$K = 5$、$10$和$20$，分别求出使@eq:anzf-em-bound能证明这一点的最小$N$。三种选择中，哪一种工作量最小？
:::

::: exercise exr:anzf-lean {level=2 lean=true}
Mathlib 中有定理`riemannZeta_eq_zero_iff_of_re_nonpos`：对$\operatorname{Re} s \le 0$，有$\zeta(s) = 0$当且仅当存在自然数$n$使$s = -2(n + 1)$。

1. 说明并用 Lean 证明：实部不超过 $0$的零点集合等于数集 $-2(n + 1)$。
2. 在 Lean 中证明其余每个零点都满足$0 < \operatorname{Re} s < 1$。库中还有`riemannZeta_ne_zero_of_one_le_re`。
:::

## 谈谈它

- 向朋友解释：为什么函数方程能给出$\zeta$在$\sigma = -1$处的大小，却不能给出它在$\sigma = \frac12$处的大小。
- 用十枚硬币和一个钱袋来说明@prop:anzf-no-low-zero的证明。这些硬币是什么？为什么钱袋无法再容纳两枚更大的硬币？
- 项目：计算$Z(t)$直到$t = 1000$，并记录每一个大于之前所有值的$|Z(t)|$。将这些记录与$t^{1/4}$和$\log t$进行比较，并观察$n^{-it}$在这些点上的$n = 2, 3, 5$。
