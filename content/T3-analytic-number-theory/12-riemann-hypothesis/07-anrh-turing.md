---
title: 检查到某一高度的零点
---

程序在高度 1000 以内找到$Z(t)$的 649 次变号。我们如何证明没有其他零点？由@thm:anxf-riemann-von-mangoldt，我们必须知道整数$N(T) = 1 + \frac{\vartheta(T)}{\pi} + S(T)$。在第7.9节中，我们沿着一条路径跟随了$\zeta$的论证。图灵找到了一种方法，只需要$Z(t)$的符号，因为$S(t)$的均值很小[@turing1953]。

## 格拉姆点

函数$\vartheta$在$t \ge 7$上递增。对$n \ge -1$，**格拉姆点**$g_n$是满足$\vartheta(t) = \pi n$的数$t \ge 7$。于是$\zeta(\tfrac12 + i g_n) = (-1)^n Z(g_n)$。格拉姆在1903年注意到，这个数通常为正[@gram1903]。如果它在$g_n$和$g_{n+1}$处为正，那么它们之间有一个零点。规则$(-1)^n Z(g_n) > 0$称为*格拉姆定律*，但它在$n = 126$处首次失效。

| $n$ | 0 | 1 | 125 | 126 | 127 | 128 |
| --- | --- | --- | --- | --- | --- | --- |
| $g_n$ | 17.8456 | 23.1703 | 280.8024 | 282.4547 | 284.1045 | 285.7517 |
| $Z(g_n)$ | 2.3402 | $-1.4574$ | $-7.0032$ | $-0.0276$ | $-1.4283$ | 1.9804 |

在$g_{126}$处符号应为正，但零点已略微移出格拉姆点（@fig:anrh-gram）。

::: figure fig:anrh-gram {fig=t3-anrh-gram width=0.95}
函数$Z(t)$及其零点（圆圈）和格拉姆点（垂直虚线）。在$g_{125}$与$g_{126}$之间没有零点，而在$g_{126}$与$g_{127}$之间有两个零点。
:::

## S(t) 的积分

::: theorem thm:anrh-turing (辐角积分的界)
对于 $14 \le T_1 < T_2$
$$ \Big| \int_{T_1}^{T_2} S(t) \, dt \Big| \le 2 + \tfrac15 \log T_2 . $$ {#eq:anrh-turing}
:::

::: proof
*第1步：利特尔伍德引理。* 对$T \ge 14$，设$J(T) = \int_{1/2}^\infty \log|\zeta(\sigma + iT)| \, d\sigma$。在@eq:anrh-littlewood-real中取$f = \zeta$，$a = \frac12$，并令$b \to \infty$。则
$$ \pi \int_{T_1}^{T_2} S(t) \, dt = J(T_2) - J(T_1) , $$ {#eq:anrh-turing-j}
先假设没有零点的高度为$T_1$或$T_2$，然后再讨论一般情形，因为两边都是连续的。因此只需对所有不是零点高度的$T \ge 14$证明。
$$ - \tfrac12 \log T - 3.37 \le J(T) \le \tfrac18 \log T + 2.70 . $$ {#eq:anrh-turing-bounds}
由于$\frac{3.37 + 2.70}{\pi} < 2$和$\frac58 \cdot \frac1\pi < \frac15$，这就证明了定理。

*第2步：上界。* 在$\sigma \ge 1$上，积分至多为$\int_1^\infty \log \zeta(\sigma) \, d\sigma < 1.798$。对满足$0 < u \le \frac12$的$\sigma = 1 - u$，使用$K = 0$时的@thm:anzf-zeta-em，以及满足$T \le N < T + 1$的整数$N$。该和至多为$\frac{N^u}{u}$。其余三项分别至多为$0.072 N^u$、$0.036 N^u$和$0.057 N^u$。所以$|\zeta(s)| \le 1.085 \, \frac{N^u}{u}$，并且
$$ \int_{1/2}^1 \log|\zeta(\sigma + iT)| \, d\sigma \le \tfrac18 \log(T + 1) + \tfrac12 \log 1.085 + \tfrac12 (1 + \log 2) < \tfrac18 \log T + 0.897 . $$

*第3步：平移 1。* 令$s = \sigma + iT$。我们有
$$ -J(T) = \int_{1/2}^{3/2} \log \Big| \frac{\zeta(s + 1)}{\zeta(s)} \Big| \, d\sigma - \int_{3/2}^{5/2} \log|\zeta(s)| \, d\sigma - \int_{3/2}^\infty \log|\zeta(s)| \, d\sigma . $$
欧拉乘积给出：当$\sigma > 1$时$-\log|\zeta(s)| \le \log \frac{\zeta(\sigma)}{\zeta(2\sigma)}$成立。因此后两项之和小于$1.218$。在第一项中代入@eq:anzf-xi中的函数$\xi$：
$$ \log \Big| \frac{\zeta(s + 1)}{\zeta(s)} \Big| = \log \Big| \frac{\xi(s + 1)}{\xi(s)} \Big| - \log \Big| \frac{s + 1}{s - 1} \Big| + \tfrac12 \log \pi - \log \Big| \frac{\Gamma(\frac{s + 1}{2})}{\Gamma(\frac s2)} \Big| . $$
第二项是负数。由@thm:anzf-product和@eq:anzf-b-sum可知，第一项是$\sum_\rho \log \big| \frac{s + 1 - \rho}{s - \rho} \big|$。

*第4步：一个零点。* 我们断言，对每个$\rho$，
$$ \int_{1/2}^{3/2} \log \Big| \frac{s + 1 - \rho}{s - \rho} \Big| \, d\sigma \le 2 \operatorname{Re} \frac{1}{\frac32 + iT - \rho} . $$ {#eq:anrh-turing-zero}
设 $a = \beta_\rho - \frac12$, $c = 1 - a$, $q = (T - \gamma_\rho)^2$ 和 $f(v) = \frac{v}{v^2 + q}$。对数是 $\int_0^1 f(\sigma + w - \beta_\rho) \, dw$。因此左边是 $\int_{-a}^{2 - a} k(v + a) f(v) \, dv$ 与 $k(w) = \min(w, 2 - w)$，右边是 $2 f(c)$。对于 $v > 0$ 我们有 $f(v) \le f(c) \max(\frac vc, \frac cv)$。

$v \ge c$部分至多贡献$f(c) \int_0^1 (1 - y)(1 + \frac yc) \, dy = f(c) \big( \frac12 + \frac{1}{6c} \big)$。函数$f$是奇函数。若$a \ge 0$，则$|v| \le a$部分为$\int_0^a 2v f(v) \, dv \le 2ac \, f(c)$。从$a$到$c$的部分至多为$f(c) \int_a^c (v + a) \frac cv \, dv$。这两个上界之和为$f(c) \big( c + ac \log \frac ca \big)$。由于$c = 1 - a \le 1$，此值至多为$f(c) (1 - a - a \log a) \le f(c)(1 + e^{-2})$。加上$c \ge \frac12$后，总和低于$1.97 f(c)$。若$a = -b < 0$，则至$c = 1 + b$的部分至多为$f(c) \int_b^c (v - b) \frac cv \, dv = f(c) \big( c - bc \log \frac cb \big) \le f(c)$，因为$\log \frac cb \ge \log 3 > 1$。总和至多为$\frac53 f(c)$。

第五步：对零点求和。@eq:anzf-log-derivative在$s_1 = \frac32 + iT$处的实部，带入@eq:anzf-b-sum，是
$$ \sum_\rho \operatorname{Re} \frac{1}{s_1 - \rho} = \operatorname{Re} \frac{\zeta'}{\zeta}(s_1) + \operatorname{Re} \frac{1}{s_1 - 1} - \tfrac12 \log \pi + \tfrac12 \operatorname{Re} \frac{\Gamma'}{\Gamma} \Big( \frac74 + \frac{iT}{2} \Big) . $$
这里 $\operatorname{Re} \frac{\zeta'}{\zeta}(s_1) \le -\frac{\zeta'}{\zeta}(\frac32) < 1.506$。函数 @eq:anzf-stirling 的导数表明，当 $\operatorname{Re} z > 0$ 时，$\frac{\Gamma'}{\Gamma}(z)$ 与 $\log z - \frac{1}{2z}$ 的差至多为 $\frac14 \int_0^\infty \frac{dr}{|r + z|^3} \le \frac{1}{4|z|^2}$。对于 $z = x + \frac{iT}{2}$ 满足 $x > 0$ 的情形，这给出
$$ \log \frac T2 - \frac{2x + 1}{T^2} \le \operatorname{Re} \frac{\Gamma'}{\Gamma}(z) \le \log \frac T2 + \frac{2x^2 + 1}{T^2} . $$ {#eq:anrh-turing-digamma}
用$x = \frac74$处的上界来控制这个和。用$x \le \frac54$处的下界，在长度为$\frac12$的区间上积分，可知步骤3中的最后一项至多为$-\frac12 \log \frac T2 + \frac{2}{T^2}$。合起来
$$ -J(T) \le 2 \cdot 1.506 + 1.218 + \tfrac12 \log \frac{T}{2\pi} + \frac{11}{T^2} < \tfrac12 \log T + 3.37 . $$
:::

@eq:anrh-turing-digamma中的下界结合$x = \frac14$也表明了$\vartheta'(t) > 0$对于$t \ge 7$成立。图灵本人对$T_1 > 168\pi$所给出的常数为$2.07$和$0.128$。莱曼修正了证明并得到$1.7$和$0.114$[@lehman1970]，特鲁迪安则得到了$2.067$和$0.059$[@trudgian2011]。

## 图灵的方法

::: corollary cor:anrh-turing-method (零点个数的上界)
设$14 \le x_0 < x_1 < \dots < x_m$，并设$Z$在任意两个相邻点$x_{j-1}, x_j$处的符号相反。则
$$ N(x_0) \le \frac{1}{x_m - x_0} \Big( 2 + \tfrac15 \log x_m + \int_{x_0}^{x_m} \Big( 1 + \frac{\vartheta(t)}{\pi} \Big) \, dt - \sum_{j=1}^m (x_m - x_j) \Big) . $$ {#eq:anrh-turing-method}
:::

::: proof
每个区间$(x_{j-1}, x_j)$都包含一个零。所以$N(t) \ge N(x_0) + \#\{ j \ge 1 : x_j \le t \}$在$[x_0, x_m]$上，且$\int_{x_0}^{x_m} N(t) \, dt \ge (x_m - x_0) N(x_0) + \sum_j (x_m - x_j)$。另一方面$N(t) = 1 + \frac{\vartheta(t)}{\pi} + S(t)$。现在使用@thm:anrh-turing。
:::

如果列表在$x_0$下方遗漏了零，则$S(t)$将在一段较长区间内大出一个整数，其积分也会过大。

::: algorithm alg:anrh-turing (证明零点列表是完整的)
**输入：** 一个高度$T \ge 14$，以及$(0, T)$中$K$个互不相交的区间，这些区间上已证明$Z$有符号变化。

1. 选择$x_0 = T < x_1 < \dots < x_m$使得误差界能证明$Z(x_j)$的交错正负号。
2. 计算@eq:anrh-turing-method中右边的$U$。
3. 若$U < K + 1$，返回“完成”。若不然，将更多点$x_j$添加在$x_m$上方，并回到步骤2。若列表遗漏了零点，此过程将永不结束。

**输出：** “完整”证明$N(T) = K$，所有满足$0 < \gamma_\rho \le T$的零点都在临界线上，且都是单零点。
:::

输出正确，因为$K \le N(T) \le U < K + 1$，且$K = N(T)$使每个区间只剩下一个零点。Platt 和 Trudgian 曾用区间算术做过这类论证 [@platttrudgian2021]。他们 2021 年的结果是：*前$12\,363\,153\,437\,138$个零点（高度不超过$3\,000\,175\,332\,800$）的实部都是$\frac12$。*

::: check chk:anrh-turing
1. 在$S(g_n) = 0$时求$N(g_n)$。
2. 一个程序在 1000 以内找到 648 次符号变化，且@eq:anrh-turing-method给出$U = 649.65$。我们能知道什么？
3. 为什么较长的区间$[x_0, x_m]$能给出更好的界？
:::
