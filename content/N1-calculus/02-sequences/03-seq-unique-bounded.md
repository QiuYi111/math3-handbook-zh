---
title: 唯一性与有界性
---

$\lim a_n = L$的记号将极限视为一个数。在使用它之前，我们必须知道一个数列不可能趋向于两个不同的数。

::: theorem thm:limit-unique (极限是唯一的)
如果$a_n \to L$且$a_n \to M$，那么$L = M$。
:::

::: proof
假设 $L \neq M$，且 $\varepsilon = \lvert L - M \rvert / 2 > 0$。由于 $a_n \to L$，存在某个 $N_1$，使得 $\lvert a_n - L \rvert < \varepsilon$对 $n \ge N_1$成立。由于 $a_n \to M$，存在某个 $N_2$，使得 $\lvert a_n - M \rvert < \varepsilon$对 $n \ge N_2$成立。取 $n = \max(N_1, N_2)$。由三角不等式，
$$ \lvert L - M \rvert \le \lvert L - a_n \rvert + \lvert a_n - M \rvert < 2 \varepsilon = \lvert L - M \rvert , $$
这不可能。所以 $L = M$。
:::

::: lean thm:limit-unique
:::

@fig:seq-limit-unique说明了这一思路。半宽为$\lvert L - M \rvert / 2$的两个区间不相交，数列的尾部不可能同时落在两个区间里。

::: figure fig:seq-limit-unique {fig=n1-limit-unique width=1}
两个候选极限$L = 1$和$M = 2$，周围有半宽为$\tfrac12$的开带；这些带仅在直线$1.5$处相交，而该直线既不属于其中任何一个。数列$a_n = 1 + 1/n$从$n = 3$项起位于围绕$L$的带内，因此它的后段不落在围绕$M$的带内。
:::

## 有界数列

::: definition def:bounded-sequence (有界数列)
如果存在数$M$使得对所有$n$都有$\lvert a_n \rvert \le M$，则数列$(a_n)$是**有界数列**。如果存在$B$使得对所有$n$都有$a_n \le B$，则它有上界；如果存在$b$使得对所有$n$都有$a_n \ge b$，则它有下界。
:::

所以$(a_n)$有界，当且仅当它的值域是@def:reals-bounded意义下的有界集。数列$1/n$和$(-1)^n$有界，且$M = 1$。数列$n^2$有下界 0，但无上界。

::: proposition prop:convergent-bounded (收敛数列有界)
每一个收敛序列都是有界的。
:::

::: proof
设$a_n \to L$。在定义中取$\varepsilon = 1$：存在某个$N$，使得对所有$n \ge N$成立$\lvert a_n - L \rvert < 1$。对这些$n$，
$$ \lvert a_n \rvert = \lvert (a_n - L) + L \rvert \le \lvert a_n - L \rvert + \lvert L \rvert < 1 + \lvert L \rvert . $$
只剩下有限多项$a_1, \dots, a_{N-1}$。令
$$ M = \max \bigl( \lvert a_1 \rvert, \dots, \lvert a_{N-1} \rvert, \; 1 + \lvert L \rvert \bigr) . $$
对所有$n$都有$\lvert a_n \rvert \le M$。
:::

::: example ex:seq-bound-numbers (数值例子中的界)
设$a_n = 1 + 6(-1)^n/n$。它的项为$-5, 4, -1, 2.5, -0.2, 2, \dots$和$a_n \to 1$，因为$\lvert a_n - 1 \rvert = 6/n$。取$\varepsilon = 1$时需$6/n < 1$，所以$N = 7$，从此以后$\lvert a_n \rvert < 2$。前六项的绝对值是$5, 4, 1, 2.5, 0.2, 2$，所以证明给出$M = 5$。@fig:seq-bounded-sequence画出了区间和界。
:::

::: figure fig:seq-bounded-sequence {fig=n1-bounded-sequence width=1}
@prop:convergent-bounded对$a_n = 1 + 6(-1)^n/n$给出的界如下。从$N = 7$起，每一项都落在$L - 1 = 0$到$L + 1 = 2$的区间内。前六项逐一处理，其中绝对值最大的是 5，由此得到界$M = 5$。
:::

逆命题不成立：$(-1)^n$有界但发散（@ex:seq-alternating-diverges）。逆否命题可作为检验工具。无界数列发散，因此$n^2$、$2^n$和$(-1)^n n$均发散。

::: check chk:seq-unique-bounded
1. @thm:limit-unique的证明在哪里用到了$\varepsilon > 0$？
2. 用证明中的方法，取$L = \tfrac12$，求$a_n = (n + 10)/(2n - 1)$的界$M$。
3. 给出一个有界、不收敛、且取三个值的数列。
:::
