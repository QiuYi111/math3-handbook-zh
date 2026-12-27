---
title: 答案与解法
---

## 自我检测

::: answer chk:dliu-opening
1. 它是$\frac{110001}{10^6}$，前三个项的和。误差是级数的其余部分，即$10^{-24} + 10^{-120} + \dots$，因此略大于$10^{-24}$。
2. 次数为$d$的无理代数数，根据该定理有$\mu(\xi) \leq d$。所以次数$2$被排除，次数$1$也被排除，因为有理数有$\mu = 1$。从$3$起的次数则未作说明。
3. 仅当$(0, 0)$时成立。如果$a_0 + a_1\xi_1 = 0$且$a_1 \neq 0$，那么$\xi_1$就是有理数，而由$a_1 = 0$得$a_0 = 0$。
:::

::: answer chk:dliu-set
1. Liouville 数的定义要求$0 < \lvert\xi - p/q\rvert$。如果以每个有理数为中心，那么每个有理数都会属于所有$U_n$。
2. 一个区间含有有理数，而有理数$a/b$对所有$p/q \neq \frac ab$都满足$\lvert\frac ab - \frac pq\rvert \geq \frac{1}{bq}$，所以它不是 Liouville 数。第二个理由：一个区间有正测度。
3. 两个问题都回答是。对于三个数，将定理应用于$x - L$。对于差，写成$x = u + v = u - (-v)$。如果$v$是 Liouville 数，那么$-v$也是。
:::

::: answer chk:dliu-measure
1. 它取满足$r^{n(1-\varepsilon)} \leq \frac{1}{2q}$的最小$n$。当$q$较大时，这个$n$大于$n_0$，而在那里$\lvert l_n\rvert$的下界$r^{n(1+\varepsilon)}$为正。
2. $\mu(\xi) \leq 1 + \frac{\log1000}{\log10} = 4$.
3. 设 $\lvert\sqrt2 - p/q\rvert < 1$。则 $\lvert\sqrt2 + p/q\rvert < 2\sqrt2 + 1 < 4$。两个数的乘积是 $\lvert2q^2 - p^2\rvert/q^2 \geq 1/q^2$，因为 $\sqrt2$是无理数。所以误差大于 $\frac{1}{4q^2}$。如果误差至少为 $1$，这也成立。因此 $c = \frac14$成立。
:::

::: answer chk:dliu-hermite
1. $F(x) = x^2 + 2x + 2$，且$I(t) = 2e^t - t^2 - 2t - 2$。
2. 这里 $f(x) = x - 1$ 和 $F(x) = x$。所以 $Q = 0$ 和 $P_1 = 1$，以及 $Qe - P_1 = -1$。第3部分的界是 $e$。一个很小的 $s$ 没有实际意义。
3. 当$m = 2$时，模$s$有$Q \equiv 2^s$。所以$s \nmid Q$当且仅当$s \nmid 2^s$，即当且仅当$s$有一个奇素因子。如果$s$是$2$的幂，那么$s \mid Q$。
:::

::: answer chk:dliu-e
1. 条件$p > m$得出$p \nmid m!$，而$p > \lvert a_0\rvert$得出$p \nmid a_0$。两者均用于“$N$不是$0$”。
2. 除以$e$。新的关系$a_1 + a_2e + \dots + a_me^{m-1} = 0$的常数项是$a_1 \neq 0$。如果$m = 1$，它就给出$a_1 = 0$，这是错的。
3. 是的。$e^2$的关系就是$e$的关系，且只含偶次幂。所以$e^2$不是代数数。
:::

::: answer chk:dliu-pi
1. 空子集的和是$0$，所以$A \geq 1$。整数$J/(p-1)!$模$p$等于$-A\,l^{np-1}h(0)^p$。若$A = 0$，它就会是$0$，就什么也推不出了。
2. 第 3 步。数$F(i\pi)$只是关于$i\pi$的整系数多项式，一般不是整数。对所有$\beta_j$的对称和等于 1。
3. 两者都是超越数。如果$\sqrt\pi$是代数数，则其平方$\pi$也是代数数。如果$\pi^2 + \pi = a$是代数数，则$\pi$是$x^2 + x - a$的根。它的系数是代数数，因此它的根也是代数数。
:::

::: answer chk:dliu-zeta-two
1. 在@lem:dliu-sequence证明的第二种情形中，分数$p/q$等于$a_n/b_n$。然后，仅有一个形式为$\zeta(2)$的下界能将$p/q$远离。极限给出了一个以$\delta$为底的上下界。
2. 我们展开$(1-2x)(1-y) = 1 - y - 2x + 2xy$。$1$、$y$、$x$和$xy$的积分，各自除以$1 - xy$，分别为$\zeta(2)$、$1$、$1$和$\zeta(2) - 1$。所以$I_1 = \zeta(2) - 1 - 2 + 2(\zeta(2) - 1) = 3\zeta(2) - 5$。
3. 这些整数的量级为$e^{-(\Lambda-D)n(1+o(1))}$，其中$D = 2 \cdot 1.1056$。只有当$D < \Lambda = 2.4060\ldots$时，它们才趋于$0$。
:::

::: answer chk:dliu-classes
1. 它是 A 数。Liouville 定理给出$\mu(\xi) \leq 2$，而每个无理数都满足$\mu(\xi) \geq 2$。所以$w_1(\xi) = 2 - 1 = 1$。
2. 不。我们有$w_1(\pi) = \mu(\pi) - 1 \leq 48.4$。这并不涉及更高次的多项式。
3. 不。如果$L + e$是$R \neq 0$的一个整系数根，那么$P(x, y) = R(x + y)$就会是$L$与$e$之间的一个多项式方程。于是两者属于同一类。但$L$是 U 数，而$e$是 S 数。
:::

## 练习题

::: solution exr:dliu-digits
取$2L = \sum_{k \geq 1}2 \cdot 10^{-k!}$。将求和截断到$k = n$。这得到一个分母为$q = 10^{n!}$的分数。误差为正且小于$3 \cdot 10^{-(n+1)!}$。由于$(n+1)! = n \cdot n! + n!$，这个误差小于$3 \cdot 10^{-n!}q^{-n} < q^{-n}$。这对每个$n \geq 1$都成立，所以$2L$是 Liouville 数。
:::

::: solution exr:dliu-linear
利用恒等式：$F(x) = x + 1$，所以 $I(t) = e^tF(0) - F(t) = e^t - t - 1$。直接通过分部积分法：
$$ \int_0^te^{t-u}u\,du = \bigl[-e^{t-u}u\bigr]_0^t + \int_0^te^{t-u}\,du = -t + (e^t - 1) . $$
:::

::: solution exr:dliu-e-squared
假设 $e^2 = a/b$，其中 $a$ 和 $b$ 为正整数。取 $m = 2$ 和一个素数 $s = p$，满足 $p > 2$ 和 $p > a$。令 $N = bP_2 - aQ$。由命题第1部分得 $p \mid P_2$，由第2部分得 $Q \equiv 2^p$ 模 $p$。因此 $N \equiv -a2^p \not\equiv 0$，且 $N \neq 0$。但 $N = b(P_2 - Qe^2)$，因为 $a = be^2$。由第3部分可知，当 $p \to \infty$ 趋于无穷时，它趋于 $0$。对于一个足够大的 $p$，得到 $0 < \lvert N\rvert < 1$，矛盾。
:::

::: solution exr:dliu-shift
设 $\xi \in \mathcal{L}$，设 $a$ 和 $b \geq 1$ 为整数。设 $N \geq 1$。选取 $n \geq N + N\log_2b$，以及一个满足 $q \geq 2$ 和 $0 < \lvert\xi - p/q\rvert < q^{-n}$ 的分数。则
$$ \Bigl\lvert\Bigl(\xi + \frac ab\Bigr) - \frac{bp + aq}{bq}\Bigr\rvert = \Bigl\lvert\xi - \frac pq\Bigr\rvert < q^{-n} \leq (bq)^{-N} , $$
因为 $q^{n-N} \geq 2^{N\log_2b} = b^N$。分母 $bq$ 至少为 $2$，且误差不是 $0$。所以 $\xi + \frac ab$ 是刘维尔数。
:::

::: solution exr:dliu-tree
对于由数 $c_k \in \{1, 2\}$ 组成的序列 $c = (c_1, c_2, \dots)$，设 $\xi_c = \sum_kc_k10^{-k!}$。这些序列是一棵树上的无穷路径：在第 $k$ 层，每条路径向左（$1$）或向右（$2$）。如同 @exr:dliu-digits 中那样，截断到 $k = n$ 之后的误差为正，且小于 $3 \cdot 10^{-(n+1)!} < q^{-n}$。所以每个 $\xi_c$ 都是刘维尔数。

不同路径给出不同的数，因为 $\xi_c$ 的十进制数字只有 $0, 1, 2$，而一个数至多有一个不以一串 $9$ 结尾的展开式。假设 $c^{(1)}, c^{(2)}, \dots$ 是所有路径的一个列表。令 $c_k = 3 - c^{(k)}_k$。这条路径在第 $k$ 层与第 $k$ 条路径不同，所以它不在列表中。因此路径的集合是不可数的，$\mathcal{L}$ 也是不可数的。
:::

::: solution exr:dliu-product
设 $x > 0$。映射 $t \mapsto x/t$ 是 $(0, \infty)$ 上的同胚。集合 $G = \mathcal{L} \cap (0, \infty)$ 是集合 $U_n \cap (0, \infty)$ 的交集，这些集合在 $(0, \infty)$ 中既开又稠密。该映射把它们映成稠密开集，因此 $\{x/t : t \in G\}$ 也是 $(0, \infty)$ 中可数个稠密开子集的交集。由关于开区间 $(0, \infty)$ 的贝尔纲定理（它与 $\mathbb{R}$ 同胚），这两个集合有公共点 $u$。于是 $u$ 和 $v = x/u$ 是刘维尔数，且 $uv = x$。
:::

::: solution exr:dliu-rational-powers
假设 $e^{a/b}$ 是有理数。那么它的 $b$ 次幂也是有理数，于是 $e^a = C/D$，其中 $C$ 和 $D$ 是正整数。对于素数 $p$，令 $f(x) = x^{p-1}(x-a)^p$。由 @lem:dliu-hermite-identity
$$ N = \frac{C\,F(0) - D\,F(a)}{(p-1)!} = \frac{D\,I(a)}{(p-1)!} . $$
由@lem:dliu-factorials，$p!$整除$F(a)$。另外，$F(0)/(p-1)!$是整数，它模$p$同余于$(-a)^p$，正如@prop:dliu-hermite-fractions的证明中那样。所以，$N \equiv C(-a)^p$模$p$，并且当$p > a$且$p > C$时，$N \neq 0$。在$[0, a]$上，有$\lvert f\rvert \leq a^{2p-1}$，因此$\lvert N\rvert \leq Da\,e^aa^{2p-1}/(p-1)!$。当$p \to \infty$时，它趋于$0$，矛盾。
:::

::: solution exr:dliu-degree-two
令$g(x) = x(x-1)(x-2)$。用$x = 1 + y$替换后，它变为$y^3 - y$；在$[-1, 1]$上，其绝对值的最大值在$y^2 = \frac13$处取得。它是$M = \frac{2}{3\sqrt3} = 0.3849\ldots$。当$m = 2$且$s = p$时，函数为$f = g^{p-1} \cdot (x-1)(x-2)$；在$[0, 2]$上，$0 \leq \lvert(x-1)(x-2)\rvert \leq 2$。所以在那里$\lvert f\rvert \leq 2M^{p-1}$。

设 $N = a_0Q + a_1P_1 + a_2P_2$，且假设 $a_0 + a_1e + a_2e^2 = 0$。如同 @eq:dliu-e-small，但使用这个更优的界 $\lvert f\rvert$。
$$ \lvert N\rvert \leq 10(e + 2e^2)\,\frac{2M^{p-1}}{(p-1)!} . $$
第一个因子小于 $175$。右边在 $p = 5$ 时小于 $0.33$，在 $p = 7$ 时小于 $0.002$。所以两种情况下都有 $N = 0$。但 $N \equiv a_02^p$ 模 $p$，其中 $p > m = 2$。由于 $0 < \lvert a_0\rvert \leq 10$，数 $a_0$ 不能被 $35$ 整除。所以素数 $5$ 和 $7$ 中有一个不整除 $a_0$，对这个素数有 $N \neq 0$。这是矛盾。
:::

::: solution exr:dliu-sine
假设 $\sin1$ 是代数数。那么 $\cos1 = \sqrt{1 - \sin^21}$ 是代数数，$e^i = \cos1 + i\sin1$ 也是代数数。所以存在关系式 $\sum_{k=0}^{m}a_ke^{ik} = 0$ 满足 $a_k$。我们有 $m \geq 1$，且如同 @thm:dliu-e 的证明中那样，可以取 $a_0 \neq 0$。

对于一个素数 $p$，满足 $p > m$ 和 $p > \lvert a_0\rvert$ 的情况，设
$$ f(x) = x^{p-1}\prod_{k=1}^{m}(x - ik)^p, \qquad Q = \frac{F(0)}{(p-1)!}, \qquad P_k = \frac{F(ik)}{(p-1)!} . $$
$f$ 的系数是高斯整数。@lem:dliu-factorials 的证明对它们及点 $ik$ 都适用。因此 $Q$ 和 $P_k$ 是高斯整数，$p$ 整除每个 $P_k$，且 $Q$ 等于 $\bigl((-i)^mm!\bigr)^p$ 加上 $p$ 的倍数。从而 $N = a_0Q + \sum_ka_kP_k$ 在 $\mathbb{Z}[i]$ 中等于 $a_0(-i)^{mp}(m!)^p$ 加上 $p$ 的倍数。如果 $p$ 整除 $N$，那么 $p$ 会整除整数 $a_0(m!)^p$，因为 $(-i)^{mp}$ 是单位。这不成立，所以 $N \neq 0$。数 $\lvert N\rvert^2$ 是正整数，从而 $\lvert N\rvert \geq 1$。

另一方面 $N = \sum_ka_k(P_k - Qe^{ik}) = -\sum_ka_kI(ik)/(p-1)!$。在从 $0$ 到 $ik$ 的线段上，$f$ 的每个一次因子的绝对值至多为 $m$。由 @lem:dliu-hermite-identity 得 $\lvert I(ik)\rvert \leq ke^km^{(m+1)p-1}$。所以当素数 $p$ 充分大时，$\lvert N\rvert$ 小于 $1$，矛盾。
:::

::: solution exr:dliu-chebyshev-quotient
由 @thm:cheb-legendre-formula，素数 $p$ 在商中的指数为 $\sum_{k \geq 1}s(30n/p^k)$，其中
$$ s(x) = \lfloor x\rfloor - \Bigl\lfloor\frac x2\Bigr\rfloor - \Bigl\lfloor\frac x3\Bigr\rfloor - \Bigl\lfloor\frac x5\Bigr\rfloor + \Bigl\lfloor\frac x{30}\Bigr\rfloor . $$
数 $\lfloor x/i\rfloor$ 计数不超过 $x$ 的 $i$ 的倍数。于是得到 $s(x) = \sum_{j \leq x}\varepsilon_j$，其符号取自 @lem:dliu-lcm 的证明。非零的符号交替出现，且从 $1$ 开始，从 $1$ 到 $30$ 的一个周期之和为 $0$。所以对每个 $x > 0$，$s(x)$ 是 $0$ 或 $1$。所有指数都至少为 $0$，且商是整数。
:::

::: solution exr:dliu-maximum
设$w$是该函数。它在开正方形内为正。当$y < 1$时，有$1 - xy \geq 1 - y$，所以$w \leq x(1-x)y \leq 1 - x$，并且也有$w \leq x$。由对称性，$w \leq 1 - y$且$w \leq y$。因此，$w$在边界上趋于$0$，在角点$(1, 1)$处也如此。所以$w$在开正方形内取得最大值，且该点是临界点。

$\log w$的偏导数是
$$ \frac1x - \frac{1}{1-x} + \frac{y}{1-xy}, \qquad \frac1y - \frac{1}{1-y} + \frac{x}{1-xy} . $$
将第一个式子乘以 $x(1-x)(1-xy)$。它等于 $0$ 当且仅当 $(1-2x)(1-xy) + xy(1-x) = 0$，即 $1 - 2x + x^2y = 0$。同样地，$1 - 2y + xy^2 = 0$。两式之差为 $(x-y)(xy - 2) = 0$，且 $xy < 1$，所以 $x = y$。于是 $x^3 - 2x + 1 = (x-1)(x^2 + x - 1) = 0$，在 $(0, 1)$ 中唯一的解是 $v_0 = \frac{\sqrt5-1}{2}$。取 $1 - v_0 = v_0^2$ 和 $1 - v_0^2 = v_0$ 时，其值为 $v_0^2(1-v_0)^2/(1-v_0^2) = v_0^6/v_0 = v_0^5$。
:::

::: solution exr:dliu-binomial-sum
设 $c_j = (-1)^j\binom nj\binom{n+j}j$，则 $P_n(x) = \sum_jc_jx^j$。由 @eq:dliu-legendre 得 $P_n(1-x) = (-1)^nP_n(x)$，因为 $x^n(1-x)^n$ 不变，而每求一次导都带出一个因子 $-1$。在 $x = 0$ 处的第 $j$ 阶导数给出 $(-1)^jP_n^{(j)}(1) = (-1)^nj!\,c_j$。另一方面 $P_n^{(j)}(1)/j! = \sum_kc_k\binom kj$。所以
$$ \sum_{k=0}^{n}(-1)^k\binom nk\binom{n+k}k\binom kj = (-1)^{n+j}c_j = (-1)^n\binom nj\binom{n+j}j . $$
从一种类型中选$k$件，从另一种类型中选$n$件，再从第三种类型中选$k$件，总共得到$\binom{n+k}k = \sum_j\binom nj\binom k{k-j} = \sum_j\binom nj\binom kj$种选择。因此
$$ \sum_{k=0}^{n}(-1)^{n+k}\binom nk\binom{n+k}k^2 = \sum_{j=0}^{n}\binom nj(-1)^n\sum_{k=0}^{n}(-1)^k\binom nk\binom{n+k}k\binom kj = \sum_{j=0}^{n}\binom nj^2\binom{n+j}j = b_n . $$
:::

::: solution exr:dliu-pi-and-e
假设$\pi + e$和$\pi e$都是代数数。多项式$x^2 - (\pi+e)x + \pi e = (x - \pi)(x - e)$则具有代数系数，因此它的根也是代数数。但$\pi$由@thm:dliu-pi可知是超越数。因此，这两个数中至少有一个是超越数。该证明并未说明是哪一个。
:::

::: solution exr:dliu-two-bases
我们修改 @lem:dliu-sequence 的证明。给定 $\varepsilon \in (0, \frac12)$ 和 $n \geq n_0$，有 $s^{n(1+\varepsilon)} \leq \lvert l_n\rvert \leq r^{n(1-\varepsilon)}$ 和 $\lvert b_n\rvert \leq R^{n(1+\varepsilon)}$。因此 $\xi$ 如同之前一样是无理数。对充分大的 $q$，令 $n$ 为满足 $r^{n(1-\varepsilon)} \leq \frac{1}{2q}$ 的最小整数。在情形 1 中
$$ \lvert b_n\rvert\Bigl\lvert\xi - \frac pq\Bigr\rvert \geq \frac{1}{2q} \geq r^{n(1-\varepsilon)} \geq s^{n(1+\varepsilon)} , $$
而在情形 2 中左边是 $\lvert l_n\rvert \geq s^{n(1+\varepsilon)}$。所以两种情形下都有 $\lvert\xi - p/q\rvert \geq (s/R)^{n(1+\varepsilon)}$。令 $\lambda = \frac{\log R + \log(1/s)}{\log(1/r)}$，则 $s/R = r^{\lambda}$。由 @eq:dliu-least-n 得 $r^n > r(2q)^{-1/(1-\varepsilon)}$。因此
$$ \Bigl\lvert\xi - \frac pq\Bigr\rvert \geq r^{n\lambda(1+\varepsilon)} > c\,q^{-\lambda(1+\varepsilon)/(1-\varepsilon)} $$
其中 $c > 0$ 与 $p/q$ 无关。当 $\varepsilon \to 0$ 时，得到 $\mu(\xi) \leq \lambda$。当 $s = r$ 时，这就是该引理。
:::

::: solution exr:dliu-log-two
*值。* 设 $J_k = \int_0^1\frac{x^k}{1+x}\,dx$。则 $J_0 = \log2$ 和 $J_k = \frac1k - J_{k-1}$。所以 $(-1)^kJ_k$ 等于 $\log2$ 减去形如 $\pm\frac1i$ 的分数之和，其中 $i \leq k$。因此
$$ I_n = \int_0^1\frac{P_n(x)}{1+x}\,dx = B_n\log2 - A_n, \qquad B_n = \sum_{k=0}^{n}\binom nk\binom{n+k}k, \qquad d_nA_n \in \mathbb{Z} . $$

*大小。* 分部积分 $n$ 次。边界项为 $0$，而 $\frac{1}{1+x}$ 的第 $n$ 阶导数为 $(-1)^nn!\,(1+x)^{-n-1}$。两个符号相消，且
$$ I_n = \int_0^1\Bigl(\frac{x(1-x)}{1+x}\Bigr)^n\frac{dx}{1+x} . $$
括号中的函数在 $[0, 1]$ 上取最大值，此时 $1 - 2x - x^2 = 0$，即 $x = \sqrt2 - 1$ 处。其值为 $(\sqrt2-1)^2 = 3 - 2\sqrt2$。如同 @thm:dliu-beukers 的证明中那样，$I_n^{1/n} \to 3 - 2\sqrt2$。

*分母。* 对于$t > 1$我们有
$$ B_n = \sum_{k=0}^{n}\binom nkt^k \cdot \binom{n+k}kt^{-k} \leq (1+t)^n\Bigl(1 - \frac1t\Bigr)^{-n-1} . $$
对于 $t = 1 + \sqrt2$，商 $\frac{t(1+t)}{t-1}$ 等于 $(1+\sqrt2)^2 = 3 + 2\sqrt2$。所以 $B_n \leq 2(3 + 2\sqrt2)^n$，因为 $1 - \frac1t = 2 - \sqrt2 > \frac12$。

*引理。* 设 $\Lambda_2 = \log(3+2\sqrt2) = 1.7627\ldots$，且 $D_2 = 1.1056$。由 @lem:dliu-lcm，整数 $k_n = \lceil e^{D_2n}/d_n\rceil$ 满足 $k_nd_n = e^{D_2n(1+o(1))}$。数 $k_nd_nB_n$ 和 $k_nd_nA_n$ 是整数。因此 @lem:dliu-sequence 适用于 $r = e^{-(\Lambda_2-D_2)}$ 和 $R = e^{\Lambda_2+D_2}$，并且
$$ \mu(\log2) \leq 1 + \frac{\Lambda_2+D_2}{\Lambda_2-D_2} = 5.36\ldots < 5.37 . $$
:::

::: solution exr:dliu-e-not-liouville
由于 $e$ 是无理数，$\mu(e) \geq 2$。对于 $\mu(e) \leq 2$，我们使用 $m = 1$ 的情形，并把 $Q_s$ 和 $P_s$ 记为阶为 $s$ 的整数。

*形式。* 设 $l_s = Q_se - P_s = \frac{1}{(s-1)!}\int_0^1e^{1-u}u^{s-1}(u-1)^s\,du$。被积函数不变号，且 $1 \leq e^{1-u} \leq e$。$u^{s-1}(1-u)^s$ 的积分是 $\frac{(s-1)!\,s!}{(2s)!}$。因此取 $\eta_s = \frac{s!}{(2s)!}$
$$ \eta_s \leq \lvert l_s\rvert \leq e\,\eta_s . $$

*分母。* 由 @lem:dliu-factorials 有 $Q_s = \frac{1}{(s-1)!}\sum_{j=0}^{s}(s-1+j)!\binom sj(-1)^{s-j}$。所以 $\lvert Q_s\rvert \leq 2^s\frac{(2s-1)!}{(s-1)!}$。

*引理的论证。* 设$p/q$为分数，记$s$为满足$s \geq 2$和$e\,\eta_s \leq \frac{1}{2q}$的最小整数。取足够大的$q$，使得$s \geq 3$成立，则$e\,\eta_{s-1} > \frac{1}{2q}$。令$G = 1/\eta_{s-1} = \frac{(2s-2)!}{(s-1)!}$，于是$G < 2eq$。我们有$Q_s \neq 0$，否则$P_s = -l_s$将是介于$-1$与$1$之间的整数，且不等于$0$。如同@lem:dliu-sequence的证明，两种情况都有$\lvert Q_s\rvert\lvert e - p/q\rvert \geq \eta_s$：情况1中它至少为$\frac{1}{2q} \geq e\,\eta_s$，情况2中它等于$\lvert l_s\rvert$。现在
$$ \frac{1}{\eta_s} = \frac{(2s)!}{s!} = 2(2s-1)G, \qquad \lvert Q_s\rvert \leq 2^s(2s-1)G , $$
因此
$$ \Bigl\lvert e - \frac pq\Bigr\rvert \geq \frac{1}{2^{s+1}(2s-1)^2G^2} . $$
数$G$是从$s$到$2s - 2$的$s - 1$个整数的乘积，因此$G \geq s^{s-1}$。对每个$\varepsilon > 0$，商$2^{s+1}(2s-1)^2/G^{\varepsilon}$在$s \to \infty$时趋于$0$。所以它有界；并且当$G < 2eq$时，误差至少为$c\,q^{-2-\varepsilon}$。这里$c > 0$只依赖于$\varepsilon$。由@prop:dliu-measure-exponent可知，对每个$\varepsilon > 0$有$\mu(e) \leq 2 + \varepsilon$。
:::

::: solution exr:dliu-least-prime
包`examples/T8/hermite`中函数`LeastPrime`依次考察满足$p > m$和$p > \lvert a_0\rvert$的素数$p$。它取第一个使@eq:dliu-e-small右边小于$1$的素数。阶乘通过对数计算。

| 多项式 | $m$ | 最小质因数 |
| --- | --- | --- |
| $x^2 - 3x + 1$ | $2$ | $29$ |
| $3x - 8$ | $1$ | $11$ |
| $7x - 19$ | $1$ | $23$ |
| $x^2 - 2x - 2$ | $2$ | $29$ |

对$3x - 8$和$7x - 19$，界很早就很小了。此时由条件$p > \lvert a_0\rvert$来决定。
:::

::: solution exr:dliu-lean
函数$G(u) = -e^{t-u}F(u)$的导数为$e^{t-u}(F(u) - F'(u)) = e^{t-u}f(u)$，因为$F = f + F'$。由微积分基本定理得$G(t) - G(0)$。

```lean
import Mathlib.Algebra.Polynomial.SumIteratedDerivative
import Mathlib.Analysis.Calculus.Deriv.Polynomial
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic
import Mathlib.Topology.Algebra.Polynomial

example (f : Polynomial ℝ) (t : ℝ) :
    ∫ u in (0 : ℝ)..t, Real.exp (t - u) * f.eval u =
      Real.exp t * f.sumIDeriv.eval 0 - f.sumIDeriv.eval t := by
  have hF (u : ℝ) :
      f.sumIDeriv.eval u = f.eval u + f.sumIDeriv.derivative.eval u := by
    rw [← Polynomial.eval_add, ← Polynomial.sumIDeriv_eq_self_add]
  have hG : ∀ u ∈ Set.uIcc 0 t,
      HasDerivAt (fun u => -(Real.exp (t - u) * f.sumIDeriv.eval u))
        (Real.exp (t - u) * f.eval u) u := by
    intro u _
    have he : HasDerivAt (fun u => Real.exp (t - u)) (Real.exp (t - u) * -1) u :=
      ((hasDerivAt_id u).const_sub t).exp
    refine (he.mul (f.sumIDeriv.hasDerivAt u)).neg.congr_deriv ?_
    rw [hF u]
    ring
  have hc : Continuous fun u => Real.exp (t - u) * f.eval u :=
    (Real.continuous_exp.comp (continuous_const.sub continuous_id)).mul
      (Polynomial.continuous f)
  rw [intervalIntegral.integral_eq_sub_of_hasDerivAt hG (hc.intervalIntegrable 0 t)]
  simp
  ring
```
:::
