---
title: 辅助多项式
---

我们构建计划中第一步的多项式，对于次数为$n \geq 2$、具有首一最小多项式$f$的实代数整数$\alpha$。我们写出$D = d_1 + \dots + d_m$和$N = (d_1 + 1)\cdots(d_m + 1)$。由$d_h + 1 \leq 2^{d_h}$得到$N \leq 2^D$。

## 代数整数的幂

每一个$\alpha$的幂都是$1, \alpha, \dots, \alpha^{n-1}$的整数线性组合：
$$ \alpha^k = \sum_{l=0}^{n-1}a_{kl}\,\alpha^l, \qquad a_{kl} \in \mathbb{Z}, \qquad \lvert a_{kl}\rvert \leq (1 + H(f))^k . $$ {#eq:drot-powers}
对$k < n$，在$l = k$时取$a_{kl} = 1$，否则取$0$。设$f = x^n + f_{n-1}x^{n-1} + \dots + f_0$。由对$k$和$\alpha^n = -\sum_lf_l\alpha^l$成立的@eq:drot-powers，我们得到$a_{k+1,l} = a_{k,l-1} - f_la_{k,n-1}$，其中$a_{k,-1} = 0$。所以$\lvert a_{k+1,l}\rvert \leq (1 + H(f))\max_{l'}\lvert a_{kl'}\rvert$，而该界的证明可由归纳完成。数$1, \alpha, \dots, \alpha^{n-1}$在$\mathbb{Q}$上线性无关，因此一个带有理数$b_l$的组合$\sum_lb_l\alpha^l$只有当所有$b_l$都为$0$时才是$0$。

## 该命题

::: proposition prop:drot-polynomial (辅助多项式) {lean="none: for this chapter only"}
设$\alpha$为一个次数为$n \geq 2$的实代数整数，其首一最小多项式为$f$，且设$c = 4(1 + H(f))$。设$0 < \varepsilon < \frac12$，设$m$为一个整数，且
$$ m > \frac{\log(2n)}{\varepsilon^2} , $$ {#eq:drot-m}
且设$d_1, \dots, d_m$为正整数。则存在$P \in \mathbb{Z}[x_1, \dots, x_m]$、$P \neq 0$，具有这些性质。

1. $P$在$x_h$中关于$h$的次数最多为$d_h$。
2. $H(P) \leq c^D$，其中 $D = d_1 + \dots + d_m$。
3. $P$在$(\alpha, \dots, \alpha)$中的索引，以权重$1/d_1, \dots, 1/d_m$计算，至少为$(\frac12 - \varepsilon)m$。
:::

::: proof
*未知数。* 写出$P = \sum_{I\in B}p_Ix^I$，为盒子$B$的每一个$N$个点写出一个未知整数$p_I$。性质1对每一种选择都成立。

*方程。*性质3要求对每个权低于$(\frac12 - \varepsilon)m$的$J$有$\partial_JP(\alpha, \dots, \alpha) = 0$。对于$J$，反正位于盒子$\partial_JP = 0$之外，因此只有$J \in B$计入。由@lem:drot-counting，它们至多有$e^{-2\varepsilon^2m}N$个。对于这样的$J$，由@eq:drot-divided-monomial和@eq:drot-powers，
$$ \partial_JP(\alpha, \dots, \alpha) = \sum_{I\in B}p_I\binom IJ\alpha^{\lvert I\rvert - \lvert J\rvert} = \sum_{l=0}^{n-1}\Bigl(\sum_{I\in B}p_I\binom IJa_{\lvert I-J\rvert,l}\Bigr)\alpha^l , $$
其中$\binom IJ = \binom{i_1}{j_1}\cdots\binom{i_m}{j_m}$，在每个坐标上为$0$，除非$I \geq J$。这即是$0$，如果$n$的内层求和是$0$。因此性质3由$M$个具有整数系数的线性方程得出，其中$M \leq n\,e^{-2\varepsilon^2m}N < n\,e^{-2\log(2n)}N = \frac N{4n} \leq \frac N2$由@eq:drot-m得到。点$J = 0$的权重为$0 < (\frac12 - \varepsilon)m$，所以$M \geq n \geq 1$。

*系数的大小。* 我们有 $\binom IJ \leq 2^{\lvert I\rvert} \leq 2^D$ 和 $\lvert I - J\rvert \leq D$，因此每个系数的绝对值最多为整数 $A = (2(1 + H(f)))^D$。

*西格尔引理.* 由@lem:dgsc-siegel可知存在一个非零整数解，使得
$$ \max_I\lvert p_I\rvert \leq (NA)^{M/(N-M)} \leq NA \leq 2^D\,(2(1 + H(f)))^D = c^D , $$
因为 $M \leq N - M$ 和 $NA \geq 1$。这给出了性质 2。
:::

常数$c$仅依赖于$\alpha$，通过$H(f)$。它不依赖于$\varepsilon$、$m$或$d_h$，而这正是第8.7节所需要的。$d_h$不必很大。

## 导数

::: corollary cor:drot-derivatives (导数) {lean="none: for this chapter only"}
设$P$如@prop:drot-polynomial所述，且$J$具有权重$w$。则$\partial_JP$的系数为整数，关于$x_h$$H(\partial_JP) \leq (2c)^D$的次数最多为$d_h$，在$(\alpha, \dots, \alpha)$处的索引至少为$(\frac12 - \varepsilon)m - w$。
:::

::: proof
使用第8.2节中的@eq:drot-divided-monomial的两个推论以及@prop:drot-index-rules的规则3。
:::

## 手工制作一个小盒子

::: example ex:drot-root-two (二的平方根的多项式)
设 $\alpha = \sqrt2$，带 $f = x^2 - 2$，$m = 2$ 和 $d = (2, 2)$。我们寻找每个变量次数不超过 $2$ 的 $P \in \mathbb{Z}[x, y]$，其索引至少为 $1 = \frac m2$ 在 $(\sqrt2, \sqrt2)$ 处。权重低于 $1$ 的泰勒系数属于 $J = (0, 0)$、$(1, 0)$ 和 $(0, 1)$，每类权重为 $0$ 或 $\frac12$。因此，$P$、$\partial_xP$ 和 $\partial_yP$ 必须在 $(\sqrt2, \sqrt2)$ 处消失。这些是 $3$ 个系数在 $\mathbb{Q}(\sqrt2)$ 中的条件，故得到 $6$ 个关于 $9$ 个未知系数的有理方程。程序发现这些方程的秩为 $6$，所以解构成一个维数为 $3$ 的空间。一组基是 $(x - y)^2$、$(x - y)(xy - 2)$、$(xy - 2)^2$。每个基元都是两个因子的乘积，这两个因子在 $(\sqrt2, \sqrt2)$ 处消失。因此，根据 @prop:drot-index-rules 的规则 2，其索引至少为 $\frac12 + \frac12 = 1$。对 $\{-1, 0, 1\}$ 中的所有系数进行搜索未找到解，所以 $H(P)$ 的最小值为 $2$，由 $(x - y)^2$ 达到。
:::

这里 $M = 6$ 和 $N = 9$，所以塞尔格尔引理的指数 $M/(N - M)$ 是 $2$，而不是至多 $1$：当 $m = 2$ 时，索引 $\frac m2$ 会带来太多条件。对于 $\varepsilon = \frac1{10}$ 和一个二次型 $\alpha$，@eq:drot-m 要求 $m \geq 139$。

::: check chk:drot-polynomial
1. 写出$\alpha^4$和$\alpha^5$作为$1, \alpha, \alpha^2$对$\alpha = \sqrt[3]2$的组合，并与@eq:drot-powers的界进行比较。
2. 求 $c$ 对 $\alpha = \sqrt[3]2$ 和 对 $\alpha = \frac{1 + \sqrt5}2$ 的导数。
3. 验证$(x - y)(xy - 2)$的索引是$1$，而非在$(\sqrt2, \sqrt2)$处更多于$d = (2, 2)$。
:::
