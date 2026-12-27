---
title: 无理性的度量
---

无理数不等于任何分数。它至少距离每一个分数有多远？一个包含明确常数的答案说明，要将该数与分母为给定值的分数区分开来，需要计算多少位小数。

::: definition def:dliu-irrationality-measure (无理数的测度)
设$\xi$为无理数。$\xi$的**无理数测度**（指数为$\nu$）是一个下界
$$ \Bigl\lvert\xi - \frac pq\Bigr\rvert > \frac{c}{q^{\nu}} \qquad\text{for all integers } p \text{ and } q \geq 1 , $$ {#eq:dliu-measure}
，其中的常数$c > 0$只依赖于$\xi$和$\nu$。
:::

“测度”一词在这里与勒贝格测度无关。这个界是$q$的函数，它衡量分数的逼近能力。如果一个证明让我们计算出$c$，我们就称这个测度是有效的。对所有$q \geq q_0$给出一个界就足够了：有限个$q$仍然存在，对于每一个$\lvert\xi - p/q\rvert$都有一个大于$0$的最小值。因此，一个更小的$c$可以覆盖它们。

第二章把无理数指数$\mu(\xi)$定义为$0 < \lvert\xi - p/q\rvert < q^{-\nu}$的上确界，该指数是使$\nu$有无穷多个最简分数解（@def:dcfr-irrationality-exponent）的那个指数。这两个概念相互契合。

::: proposition prop:dliu-measure-exponent (测度与指数) {lean="none: Mathlib has LiouvilleWith, but no irrationality exponent"}
设$\xi$为无理数。

1. 如果$\xi$有无理数测度，其指数为$\nu$，那么$\mu(\xi) \leq \nu$。
2. 对每个$\nu > \mu(\xi)$，都存在指数为$\nu$的无理数测度。
3. $\xi$是刘维尔数，当且仅当$\mu(\xi) = \infty$，也就是说，它没有无理数测度。
:::

::: proof
(1) 假设 $\mu(\xi) > \nu$，并选取 $\nu'$ 满足 $\nu < \nu' < \mu(\xi)$。对于无穷多个 $p/q$，误差小于 $q^{-\nu'}$。对每个 $q$，都只有有限个这样的 $p$，因此 $q$ 在其中是无界的。但当 $q^{\nu'-\nu} \geq 1/c$ 时，$c q^{-\nu} < q^{-\nu'}$ 不成立。

(2) 我们有$\nu > \mu(\xi) \geq 2$。只有有限个最简分数，其误差小于$q^{-\nu}$。取$c_0 > 0$为$1$与这些分数对应的$q^{\nu}\lvert\xi - p/q\rvert$值中的最小值。于是对每个最简分数都有$\lvert\xi - p/q\rvert \geq c_0q^{-\nu}$。若取某个倍数$(kp)/(kq)$，左边不变，右边更小。取$c = c_0/2$即可。

(3) 若$\mu(\xi) = \infty$，则对每个$n$，无穷多个分数有小于$q^{-n}$的误差，其中有一个满足$q \geq 2$。所以$\xi$是刘维尔数。反之，设$\xi$是刘维尔数，假设@eq:dliu-measure对某个$c$和$\nu$成立。对每个$n > \nu$，存在一个分数满足$q \geq 2$和$c q^{-\nu} < q^{-n}$。所以对一切$n > \nu$，都有$2^{n-\nu} \leq q^{n-\nu} < 1/c$，这是不成立的。故$\xi$没有测度，由(2)得$\mu(\xi) = \infty$。
:::

有理数$\xi = a/b$有$\mu(\xi) = 1$，并对所有$p/q \neq \xi$满足$\lvert\xi - p/q\rvert \geq \frac{1}{bq}$。但它没有无理数测度，因为当$p/q = \xi$时误差为$0$。

对于$e$每一个高于$2$的指数都是可能的。对于一个实代数无理数，其次数为$d$，利奥维尔定理给出指数$d$以及一个可以计算的常数。

## 从分数序列到测度

我们如何找到一个数的度量，而这个数的连分数部分商是未知的？下一个引理是主要工具。它需要一个良好的分数序列。这些分数的误差既不能太大，也不能太小。在引理中，$o(1)$表示一个趋近于$0$的序列。

::: lemma lem:dliu-sequence (一个序列的度量) {lean="none: not in Mathlib"}
设$\xi$为实数，并设$0 < r < 1 < R$。对$n \geq 1$，设$a_n$和$b_n \neq 0$为整数，且满足
$$ \lvert b_n\xi - a_n\rvert = r^{n(1+o(1))}, \qquad \lvert b_n\rvert \leq R^{n(1+o(1))} \qquad (n \to \infty) . $$
那么$\xi$是无理数，且
$$ \mu(\xi) \leq 1 + \frac{\log R}{\log(1/r)} . $$
:::

证明思路：给定$p/q$，取第一个使形式$b_n\xi - a_n$小于$\frac{1}{2q}$的$n$。若$a_n/b_n \neq p/q$，则这两个分数与$p/q$的距离至少保持为$\xi$。若两者相等，则形式的下界就能给出结论。

::: proof
记 $l_n = b_n\xi - a_n$。首先，$\xi$ 是无理数：若 $\xi = a/b$，其中 $b \geq 1$，则 $bl_n = ab_n - ba_n$ 是整数。对大的 $n$，它不是 $0$，却趋于 $0$，矛盾。

设$0 < \varepsilon < \frac12$。先作此选择，以下所有常数都可以依赖于$\varepsilon$。存在$n_0$，使得对所有$n \geq n_0$都有
$$ r^{n(1+\varepsilon)} \leq \lvert l_n\rvert \leq r^{n(1-\varepsilon)}, \qquad \lvert b_n\rvert \leq R^{n(1+\varepsilon)} . $$ {#eq:dliu-two-sided}
特别地，对$n \geq n_0$有$l_n \neq 0$。

现在设$p/q$是一个满足$2q > r^{-n_0(1-\varepsilon)}$的分数。设$n$是满足$r^{n(1-\varepsilon)} \leq \frac{1}{2q}$的最小整数。则$n > n_0$且$\lvert l_n\rvert \leq \frac{1}{2q}$。由于$n - 1$不满足该条件，
$$ r^{(n-1)(1-\varepsilon)} > \frac{1}{2q} . $$ {#eq:dliu-least-n}

我们证明
$$ \lvert b_n\rvert\Bigl\lvert\xi - \frac pq\Bigr\rvert \geq r^{n(1+\varepsilon)} . $$ {#eq:dliu-both-cases}
*情形 1：*$a_nq \neq b_np$。则$\bigl\lvert b_n\frac pq - a_n\bigr\rvert \geq \frac1q$，且
$$ \lvert b_n\rvert\Bigl\lvert\xi - \frac pq\Bigr\rvert = \Bigl\lvert l_n - \Bigl(b_n\frac pq - a_n\Bigr)\Bigr\rvert \geq \frac1q - \frac{1}{2q} = \frac{1}{2q} \geq r^{n(1-\varepsilon)} \geq r^{n(1+\varepsilon)} . $$
*情况2：* $a_nq = b_np$。则 $\xi - \frac pq = l_n/b_n$，且 @eq:dliu-both-cases是$\lvert l_n\rvert$的下界。

放入$\kappa = \log R/\log(1/r)$，使得$R = r^{-\kappa}$。由@eq:dliu-both-cases和@eq:dliu-two-sided，
$$ \Bigl\lvert\xi - \frac pq\Bigr\rvert \geq r^{n(1+\varepsilon)}R^{-n(1+\varepsilon)} = r^{n(1+\kappa)(1+\varepsilon)} . $$
由@eq:dliu-least-n，$r^n > r\,(2q)^{-1/(1-\varepsilon)}$。因此
$$ \Bigl\lvert\xi - \frac pq\Bigr\rvert > \frac{c}{q^{\nu}}, \qquad \nu = (1+\kappa)\frac{1+\varepsilon}{1-\varepsilon} , $$
对所有大的$q$成立，其中$c > 0$依赖于$r$、$R$和$\varepsilon$。由@prop:dliu-measure-exponent得$\mu(\xi) \leq \nu$。这对每个$\varepsilon \in (0, \frac12)$都成立，并且当$\varepsilon \to 0$时$\nu \to 1 + \kappa$。
:::

$\lvert l_n\rvert$的上界和下界有相同的底数$r$。如果下界的底数更小，情形 2 就更不利，指数随之增大（@exr:dliu-two-bases）。

::: example ex:dliu-root-two (二的平方根)
设$l_n = (\sqrt2 - 1)^n$。$\sqrt2 - 1$的幂具有形式$b_n\sqrt2 - a_n$，其中系数为整数，且$\lvert b_n\rvert \leq (1+\sqrt2)^n$。这里$r = \sqrt2 - 1$和$R = 1 + \sqrt2 = 1/r$。引理给出$\mu(\sqrt2) \leq 2$，所以$\mu(\sqrt2) = 2$。
:::

这是最好的情况：分母增长得和形式缩小的速度一样快。在@sec:dliu-zeta-two中，分数起初满足$R = 1/r$，但它们的分子不是整数。通分时，$r$和$R$都乘以同一个大于$1$的因子，这样指数就从$2$增加到$24.7$。

::: pitfall pit:dliu-form-or-fraction
底数$r$属于形式$\lvert b_n\xi - a_n\rvert$，而不属于分数的误差$\lvert\xi - a_n/b_n\rvert$。对$\sqrt2$，分数的误差约为$(3 - 2\sqrt2)^n$。若取$r = 3 - 2\sqrt2$，引理会给出$\frac32$，它小于$2$，这是错的。
:::

::: check chk:dliu-measure
1. 对给定的$q$，@lem:dliu-sequence的证明取哪个$n$，以及为什么会有$l_n \neq 0$？
2. 设 $r = \frac1{10}$ 和 $R = 1000$。哪一个关于 $\mu(\xi)$ 的界成立？
3. 找出一个$c$，使得对所有$p$都有$\lvert\sqrt2 - p/q\rvert > c/q^2$，且$q \geq 1$。 （乘以$\lvert\sqrt2 + p/q\rvert$。）
:::
