---
title: 趋于无穷大
---

发散数列没有极限，但发散的方式各不相同。@fig:seq-divergent-gallery展示了三种。数列$(-1)^n$有界，只在两个值之间往返。对偶数$n$取$n$、对奇数$n$取0的数列是无界的，但它一次又一次回到0。数列$\sqrt{n}$会越过每一个高度，并且一直保持在它上面。只有最后一种才是按下面意义上趋于无穷大。

::: figure fig:seq-divergent-gallery {fig=n1-divergent-gallery width=1}
$n = 1$从 1 到 20 的三个发散数列。(a) $(-1)^n$有界，但没有极限。(b) $n$为偶数时等于$n$、$n$为奇数时等于 0 的数列无界，但不趋于无穷。(c) $\sqrt{n}$趋于无穷：对$M = 3$（虚线），所有$n > 9$的项都在$M$上方。
:::

## 定义

::: definition def:tends-to-infinity (趋于无穷大)
若对任意$M \in \mathbb{R}$，都存在$N$，使得对所有$n \ge N$都有$a_n > M$，则称数列$(a_n)$**趋于无穷大**。记作$a_n \to \infty$或$\lim_{n \to \infty} a_n = \infty$。若$-a_n \to \infty$，则称该数列趋于$-\infty$。
:::

这个定义与@def:sequence-limit的形式相同。带状区域$\lvert a_n - L \rvert < \varepsilon$变成半直线$a_n > M$；挑战者现在选一个高度$M$，而不是一个宽度$\varepsilon$。趋于无穷大的数列无界，所以由@prop:convergent-bounded可知它发散。记号$\lim a_n = \infty$并不表示$\infty$是实数；它只是简写发散的类型。

::: example ex:seq-infinity-proofs (用“高度”做的证明)
1. $\sqrt{n} \to \infty$。给定$M$，取$N > M^2$（且$N \ge 1$）。当$n \ge N$且$M \ge 0$时，有$\sqrt{n} \ge \sqrt{N} > M$；当$M < 0$时，每一项都在$M$上方。对$M = 3$，满足条件的最小$N$是 10，如图 (c) 所示。
2. $(n^2 + 1)/(n + 5) \to \infty$。当$n \ge 5$时，有$n + 5 \le 2n$，所以$(n^2 + 1)/(n + 5) > n^2/(2n) = n/2$。给定$M$，取$N > \max(5, 2M)$。
3. $r^n \to \infty$对$r > 1$成立。由@prop:geometric-sequence-limit的证明可得$r^n \ge 1 + nh$，其中$h = r - 1$；当$n > M/h$时，这超过$M$。
:::

::: pitfall pit:seq-unbounded-not-infinity (无界并不等同于趋于无穷。)
无界数列的项可以超过每一个$M$，但只是部分项。趋于无穷大要求从某个$N$开始，所有项都在$M$上方。@fig:seq-divergent-gallery的图 (b) 中，每一项都可以超过任意高的高度，同时有无穷多个项等于 0。它不趋于无穷大。
:::

## 法则

::: proposition prop:seq-reciprocal-infinity (倒数)
1. 若$a_n \to \infty$，则$1/a_n \to 0$。
2. 若$a_n \to 0$和$a_n > 0$对所有$n$成立，则$1/a_n \to \infty$。
:::

::: proof
1. 设$\varepsilon > 0$。取$N$，使得当$n \ge N$时都有$a_n > 1/\varepsilon$。则当$n \ge N$时，有$0 < 1/a_n < \varepsilon$。
2. 设$M > 0$。取$N$，使得当$n \ge N$时都有$\lvert a_n \rvert < 1/M$。则$0 < a_n < 1/M$，因此当$n \ge N$时$1/a_n > M$。当$M \le 0$时，每一项$1/a_n$都在$M$上方。
:::

::: lean prop:seq-reciprocal-infinity
:::

第 2 条中的条件$a_n > 0$是必需的。数列$(-1)^n/n$趋于 0，但$1/a_n = (-1)^n n$取很大的正数和很大的负数，既不趋于$\infty$，也不趋于$-\infty$。

::: proposition prop:seq-infinity-rules (无穷极限的法则)
设$a_n \to \infty$。

1. 若$(b_n)$有下界，则$a_n + b_n \to \infty$。特别地，若$b_n \to \infty$或$(b_n)$收敛，此结论也成立。
2. 若存在$c > 0$和$N_0$，使得对所有$n \ge N_0$都有$b_n \ge c$，则$a_n b_n \to \infty$。特别地，若$b_n \to b > 0$或$b_n \to \infty$，此结论也成立。
3. 若对所有$n$都有$b_n \ge a_n$，则$b_n \to \infty$。
:::

::: proof
1. 设对所有$n$都有$b_n \ge K$。给定$M$，取$N$，使得当$n \ge N$时都有$a_n > M - K$。则当$n \ge N$时，$a_n + b_n > M$。收敛数列有界（@prop:convergent-bounded），而趋于无穷大的数列只有有限多项小于 0，所以这两种情况下$(b_n)$都有下界。
2. 给定$M > 0$，取$N \ge N_0$，使得当$n \ge N$时都有$a_n > M/c$。则$a_n b_n > (M/c) c = M$。若$b_n \to b > 0$，取$\varepsilon = b/2$；从某个$N_0$开始，有$b_n > b/2 = c$。
3. 给定$M$，对$(a_n)$有效的$N$对$(b_n)$也同样有效。
:::

对$\infty - \infty$和$0 \cdot \infty$都没有一般法则。取$a_n = n$，差$(n + c) - n = c$、$n^2 - n$和$n - n^2$分别趋于$c$、$\infty$和$-\infty$。积$(1/n) \cdot n^2$、$(1/n^2) \cdot n$和$(c/n) \cdot n$分别趋于$\infty$、0 和$c$。这类形式称为不定式：各部分的极限不能决定结果的极限。

::: check chk:seq-infinity
1. 根据定义证明$n^2 - 10n \to \infty$。
2. 给出一个序列，包含$a_n \to \infty$和$b_n \to \infty$，使得$a_n - b_n$没有极限，无论是有限还是无限。
3. （这里用中学学过的$\sin$和$\pi$；第 16 章会给出它们的定义。）$n \sin(n\pi/2)$趋于无穷大吗？它有界吗？
:::
