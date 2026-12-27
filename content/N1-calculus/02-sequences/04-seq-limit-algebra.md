---
title: 极限的运算法则
---

从定义出发证明每个极限都很慢。本节的法则由已知极限推出新极限，所以$\varepsilon$和$N$只在证明这些法则时各出现一次。

::: theorem thm:limit-algebra (极限的运算法则)
设$a_n \to a$和$b_n \to b$，且设$c \in \mathbb{R}$。则

1. $a_n + b_n \to a + b$;
2. $c\, a_n \to c\, a$;
3. $a_n b_n \to a b$;
4. 如果$b \neq 0$且对所有$n$都有$b_n \neq 0$，那么$a_n / b_n \to a / b$。
:::

::: proof
1. 设$\varepsilon > 0$。选$N_1$，使当$n \ge N_1$时$\lvert a_n - a \rvert < \varepsilon/2$成立；选$N_2$，使当$n \ge N_2$时$\lvert b_n - b \rvert < \varepsilon/2$成立。对$n \ge \max(N_1, N_2)$，
$$ \lvert (a_n + b_n) - (a + b) \rvert \le \lvert a_n - a \rvert + \lvert b_n - b \rvert < \varepsilon . $$

2. 如果$c = 0$，数列就是常数 0。否则，选$N$，使当$n \ge N$时$\lvert a_n - a \rvert < \varepsilon / \lvert c \rvert$成立；于是$\lvert c a_n - c a \rvert = \lvert c \rvert \lvert a_n - a \rvert < \varepsilon$。

3. 写
$$ a_n b_n - a b = a_n (b_n - b) + b (a_n - a) . $$ {#eq:seq-product-split}
由@prop:convergent-bounded，存在$M > 0$使得对所有$n$都有$\lvert a_n \rvert \le M$。令$\varepsilon > 0$。选$N_1$，使当$n \ge N_1$时$\lvert b_n - b \rvert < \varepsilon / (2M)$成立；选$N_2$，使当$n \ge N_2$时$\lvert a_n - a \rvert < \varepsilon / (2 \lvert b \rvert + 1)$成立。对$n \ge \max(N_1, N_2)$，
$$ \lvert a_n b_n - a b \rvert \le M \lvert b_n - b \rvert + \lvert b \rvert \lvert a_n - a \rvert < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon . $$

4. 由第 3 条，只需证明$1/b_n \to 1/b$。在定义中取$\varepsilon = \lvert b \rvert / 2$：存在$N_1$，使得对所有$n \ge N_1$成立$\lvert b_n - b \rvert < \lvert b \rvert / 2$，从而$\lvert b_n \rvert \ge \lvert b \rvert - \lvert b - b_n \rvert > \lvert b \rvert / 2$。对这些$n$，
$$ \left\lvert \frac{1}{b_n} - \frac{1}{b} \right\rvert = \frac{\lvert b - b_n \rvert}{\lvert b_n \rvert \lvert b \rvert} < \frac{2}{\lvert b \rvert^2} \lvert b_n - b \rvert . $$
给定$\varepsilon > 0$，选$N_2$，使当$n \ge N_2$时$\lvert b_n - b \rvert < \varepsilon \lvert b \rvert^2 / 2$成立。对$n \ge \max(N_1, N_2)$，左边小于$\varepsilon$。
:::

::: lean thm:limit-algebra
:::

第 3 部分的证明把乘积的误差分成两块，每块都是一个有界因子与一个很小的因子之积。@fig:seq-limit-product把@eq:seq-product-split画成面积。

::: figure fig:seq-limit-product {fig=n1-limit-product width=0.62}
@eq:seq-product-split作为面积的分拆，取$a = 2$、$b = 1.5$、$a_n = 2.3$、$b_n = 1.7$。差值$a_n b_n - a b = 0.91$等于顶部的条带$a_n (b_n - b) = 0.46$加上右侧的条带$b (a_n - a) = 0.45$。当$a_n$接近$a$、且$b_n$接近$b$时，这两条带都很窄。
:::

对$k$进行归纳，由第3部分可知，对每个$k \ge 1$都有$a_n^k \to a^k$成立。结合第1、第2部分，对每个多项式$p$都有$p(a_n) \to p(a)$成立；再结合第4部分，对分母在$a$处不为0的多项式之商，同样成立。

::: example ex:seq-rational-limit (多项式的商，其中含$n$)
设 $a_n = (3n^2 + n)/(n^2 + 5)$。分子与分母均不收敛，因此第4部分不适用。两边同除以 $n^2$：
$$ a_n = \frac{3 + 1/n}{1 + 5/n^2} . $$
现在$1/n \to 0$，所以由第3部分得$1/n^2 = (1/n)(1/n) \to 0$。分子趋于3，分母趋于$1 \neq 0$。由第4部分得$a_n \to 3$。各项数值也说明了这一点：$a_{10} = 310/105 \approx 2.952$和$a_{100} = 30100/10005 \approx 3.0085$。
:::

同样的方法适用于每个关于$n$的多项式之商：用它除以分母中$n$的最高次幂。当次数相等时，极限是首项系数之商；当分子的次数较小时，极限为0。

::: pitfall pit:seq-algebra-needs-limits
这些法则要求极限存在。数列$a_n = (-1)^n$和$b_n = -(-1)^n$都发散，但$a_n + b_n = 0$收敛；所以不能由和数列的收敛推出$a_n$的收敛。当数列无界时，这些法则不适用：$n \cdot (1/n) = 1$、$n \cdot (1/n^2) \to 0$和$n^2 \cdot (1/n) = n$都发散，所以“$\infty$乘0”没有固定的值。第4部分需要$b \neq 0$：当$a_n = 1/n$和$b_n = 1/n^2$时，两者的极限都是0，而$a_n/b_n = n$发散。
:::

::: check chk:seq-limit-algebra
1. 求 $\lim (2n^3 - n)/(5n^3 + 4n^2 + 1)$ 和 $\lim (n + 7)/(n^2 - 3)$。
2. 设$a_n \to 2$，且对所有$n$有$a_n > 0$。求$(a_n^2 + 1)/(a_n + 1)$的极限，并说明在@thm:limit-algebra中用了哪些部分。
3. 找出数列$a_n$和$b_n$，使它们都发散，但$a_n b_n \to 1$。
:::
