---
title: 函数项级数与M判别法
---

级数$\sum_{k \ge 1} x^k/k^2$在每个$x \in [-1, 1]$处收敛，依据@thm:comparison-test，因为$|x^k/k^2| \le 1/k^2$且$\sum 1/k^2$收敛（@prop:p-series）。其和是定义在$[-1, 1]$上的一个函数。它是否连续？每一项部分和都是多项式，因此问题转化为部分和是否一致收敛。

::: definition def:fs-series-of-functions (函数项级数)
设对$k \ge 1$有$u_k : D \to \mathbb{R}$。**函数项级数**$\sum_{k \ge 1} u_k$是它的部分和$s_n = u_1 + \cdots + u_n$构成的数列。当$(s_n)$在$D$上逐点收敛或一致收敛时，它就逐点收敛或一致收敛，其和为极限$f = \lim s_n$，写作$f(x) = \sum_{k=1}^\infty u_k(x)$。
:::

这在每一点上重复了@def:series-converges，并加入了一致收敛。Cauchy准则@prop:uniform-cauchy变成了只需一个数项级数的判别法。

::: theorem thm:weierstrass-m-test (Weierstrass M判别法)
设$u_k : D \to \mathbb{R}$，并设$M_k$为数，满足
$$ |u_k(x)| \le M_k \quad\text{for all } x \in D \text{ and all } k , \qquad \sum_{k=1}^\infty M_k \text{ convergent} . $$
则$\sum u_k$在$D$上一致收敛，它在每个$x \in D$处绝对收敛，且其和$f$满足
$$ |f(x) - s_n(x)| \le \sum_{k = n+1}^\infty M_k \quad\text{for all } x \in D . $$ {#eq:fs-m-tail}
:::

::: proof
对于$m > n$和$x \in D$，
$$ |s_m(x) - s_n(x)| = \left| \sum_{k=n+1}^m u_k(x) \right| \le \sum_{k=n+1}^m M_k . $$
取$\varepsilon > 0$。由@prop:ser-cauchy，存在$N$，使得对所有$m > n \ge N$，都有$\sum_{k=n+1}^m M_k < \varepsilon$。于是部分和满足@eq:fs-uniform-cauchy，由@prop:uniform-cauchy知它们一致收敛。每个$x$处的绝对收敛，由@thm:comparison-test和$|u_k(x)| \le M_k$得到。对于@eq:fs-m-tail，在上式中令$m \to \infty$，并用@prop:limit-preserves-le。
:::

::: lean thm:weierstrass-m-test
:::

字母M代表控制函数，即一个上界。借助前两节的定理，M判别法能从各项的性质推出级数的性质。

::: corollary cor:fs-termwise (级数的连续性、积分与导数)
设$u_k$在$[a, b]$上连续，且$|u_k| \le M_k$在$[a, b]$上成立，$\sum M_k$收敛。则：

1. 和$f = \sum u_k$在$[a, b]$上连续，且$\int_a^b f = \sum_{k=1}^\infty \int_a^b u_k$。
2. 若此外每个$u_k$在$[a, b]$上有连续导数，且$|u_k'| \le M_k'$在$[a, b]$上成立，$\sum M_k'$收敛，则$f$可导，且$f'(x) = \sum_{k=1}^\infty u_k'(x)$对$x \in [a, b]$成立。
:::

::: proof
每个部分和$s_n$由@thm:continuity-algebra知连续，且由@thm:weierstrass-m-test知$s_n \to f$一致。第一条由@thm:uniform-limit-continuous和@thm:uniform-limit-integral推出，因为由积分的线性性，$\int_a^b s_n = \sum_{k=1}^n \int_a^b u_k$。对于第二条，级数$\sum u_k'$由M判别法知一致收敛，所以$s_n' = \sum_{k \le n} u_k'$一致收敛，且$(s_n(a))$收敛。由@thm:uniform-limit-derivative即得其余结论。
:::

::: example ex:fs-m-test (运用M判别法)
1. $\sum_{k \ge 1} x^k/k^2$在$[-1, 1]$上成立，并取$M_k = 1/k^2$。和$f$在$[-1, 1]$上连续。由于对$k \ge 2$有$\dfrac{1}{k^2} < \dfrac{1}{k(k-1)} = \dfrac{1}{k - 1} - \dfrac1k$，@eq:fs-m-tail中的尾项可裂项相消：
$$ \lVert f - s_n \rVert_{[-1, 1]} \le \sum_{k=n+1}^\infty \frac{1}{k^2} < \sum_{k=n+1}^\infty \left( \frac{1}{k - 1} - \frac1k \right) = \frac1n . $$
@fig:fs-m-test展示了部分和与误差。
2. 几何级数$\sum_{k \ge 0} x^k$在$[-r, r]$上一致收敛，其中$0 < r < 1$，取$M_k = r^k$。由@cor:fs-termwise的第二条，取$M_k' = k r^{k-1}$，由比值判别法（@thm:ratio-test）知其和收敛，因此可逐项求导：$\sum_{k \ge 1} k x^{k-1} = 1/(1 - x)^2$对$|x| \le r$成立，从而对所有$|x| < 1$成立。
3. 同一个几何级数在$(-1, 1)$上不一致收敛。其部分和满足$s_n(x) - \dfrac{1}{1 - x} = -\dfrac{x^n}{1 - x}$。固定$n$，当$x \to 1^-$时，分子趋于1，分母趋于0，所以对任何$n$，$s_n - 1/(1 - x)$在$(-1, 1)$上都无界。由@prop:fs-uniform-norm知收敛不一致。
:::

::: figure fig:fs-m-test {fig=n1-m-test width=1}
(a) $\sum_{k \ge 1} x^k/k^2$在$[-1, 1]$上的部分和$s_1$、$s_2$、$s_4$与和$f$（灰色实线）。它们在0附近吻合得很好，在$x = 1$附近彼此散开。(b) $n = 1, \dots, 10$的一致误差$\lVert f - s_n \rVert$（实心点），每个都低于M判别法的界$1/n$（空心点）。最大误差出现在$x = 1$，那里所有项都为正。
:::

M判别法是充分条件，不是必要条件。级数$\sum_{k \ge 1} (-1)^{k+1} x^k/k$在$[0, 1]$上一致收敛：对每个$x$，它是各项递减的交错级数，因此由@thm:alternating-series-test知，其前$n$项之后的余项至多为$x^{n+1}/(n+1) \le 1/(n+1)$。但最优的$M_k$是$\sup_{[0, 1]} x^k/k = 1/k$，而$\sum 1/k$发散，所以M判别法不适用。

::: pitfall pit:fs-m-test-bound
对每个$x \in D$，界$M_k$都必须用同一个数成立。在$(-1, 1)$上有$|x^k| \le |x|^k$，且对每个$x$，$\sum |x|^k$收敛；但$|x|^k$不是数$M_k$，它依赖于$x$。最好的常数界是$M_k = \sup_{(-1, 1)} |x^k| = 1$，而$\sum 1$发散。@ex:fs-m-test的第3条说明结论不成立。
:::

::: check chk:fs-m-test
1. 证明$\sum_{k \ge 1} \dfrac{1}{k^2 + x^2}$在$\mathbb{R}$上一致收敛，且其和连续。
2. 求$\sum_{k \ge 1} x^k/k^2$在$[-1, 1]$上的部分和$s_{10}$的误差界。
3. M判别法适用于$\sum_{k \ge 1} x^k/k$在$[-\tfrac12, \tfrac12]$上吗？在$[-1, 1]$上呢？
:::
