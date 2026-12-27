---
title: “趋近于一个数”是什么意思
---

“各项靠近1”只是描述，不是定义。我们需要一个不用图、不用表的判别标准，来判断一个数列是否满足它。这正是S20在@def:inf-sum中判定级数和时使用的判别标准。无论给定的容差多么小，从某项起，每一项都必须落在极限的这个容差范围内。

## 定义

::: definition def:sql-limit (数列的极限)
一个数$L$是数列$a_1, a_2, a_3, \dots$的**极限**，如果对于每一个容差$\varepsilon > 0$，都存在一个整数$N$，使得
$$ |a_n - L| < \varepsilon \quad \text{for every } n \ge N. $$
那么我们就说数列*趋于*$L$，或*收敛于*$L$，并记作
$$ \lim_{n \to \infty} a_n = L \qquad \text{or} \qquad a_n \to L. $$
一个有极限的数列称为收敛的，没有极限的数列称为发散的。
:::

符号$\varepsilon$是希腊字母epsilon。由@sec:ieq-absolute，不等式$|a_n - L| < \varepsilon$表示$a_n$位于从$L - \varepsilon$到$L + \varepsilon$的开区间内。在点图中，这个区间是围绕高度$L$的一条水平带。这个定义是说：对$L$周围的每一条水平带，无论多窄，从某个下标起，所有点都落在带内。下标$N$可以依赖于$\varepsilon$，带越窄，通常需要的$N$越大。$\lim_{n \to \infty}$中的符号$\infty$不是数，它是“当$n$无限增大时”这一说法的一部分。

不妨将定义看作是两位玩家之间的游戏。一位玩家选择一个容差$\varepsilon$，可以小到她喜欢的程度。另一位玩家必须作出一个$N$来应对。当第二位玩家总能作出回应时，就说这个极限是$L$。

::: example ex:sql-one-over-n (数列 1/n)
我们证明$\frac{1}{n} \to 0$。设$\varepsilon > 0$。取整数$N > \frac{1}{\varepsilon}$。对每个$n \ge N$，
$$ \left|\frac1n - 0\right| = \frac1n \le \frac1N < \varepsilon. $$
当$\varepsilon = 0.001$时，$N = 1001$可行；当$\varepsilon = 10^{-6}$时，$N = 1\,000\,001$可行。
:::

同样地，$\frac{1}{\sqrt n} \to 0$：选取$N > \frac{1}{\varepsilon^2}$，使得$\sqrt{n} \ge \sqrt N > \frac{1}{\varepsilon}$对$n \ge N$成立。且常数列$a_n = c$趋近于$c$，对每一个$\varepsilon$都有$N = 1$。

::: example ex:sql-rational (一个趋于 2 的商)
设$a_n = \frac{2n + 1}{n + 3}$。前几项是$0.75$，$1$，$1.17$，$1.29$；当$n$很大时，分子约为分母的两倍。我们证明$a_n \to 2$。先计算它与2的距离：
$$ a_n - 2 = \frac{2n + 1 - 2(n + 3)}{n + 3} = -\frac{5}{n + 3}, \qquad \text{so} \qquad |a_n - 2| = \frac{5}{n + 3}. $$
设$\varepsilon > 0$。则$\frac{5}{n + 3} < \varepsilon$当且仅当$n + 3 > \frac{5}{\varepsilon}$。所以任何整数$N > \frac{5}{\varepsilon} - 3$都可以。当$\varepsilon = 0.1$时，我们需要$n > 47$，所以$N = 48$，如@fig:sql-band所示。
:::

::: figure fig:sql-band {fig=s24-sql-band width=0.9}
项 $a_n = \frac{2n + 1}{n + 3}$ 以及从 $1.9$ 到 $2.1$ 的区间。项 $a_{47} = 1.9$ 位于该区间的边缘，而从 $N = 48$ 起的所有项都位于该区间内部。
:::

这个例子的方法适用于许多数列：把$|a_n - L|$写成简短形式，用一个容易变小的表达式从上界控制它，再解出$n$。$N$不必是最小的可行值。任何可行的$N$都是正确答案，而且更大的值往往更容易找到。

::: pitfall pit:sql-closer (只是靠近，还不够)
$\frac1n$的各项在每一步都趋近于$-1$，因为$\frac1n + 1$在减小。然而$-1$并不是极限：它到$-1$的距离从未低于1。定义要求距离必须低于任意一个容许误差，而不只是逐渐缩小。此外，极限不必一步步地接近。序列$\frac{1 + (-1)^n}{n}$是$0, 1, 0, \frac12, 0, \frac13, \dots$，它趋向于0，尽管在每一个偶数步都远离0，并在每一个奇数步达到0。
:::

## 极限是唯一的

一个数列能同时靠近两个数吗？从图上看不能：两个不同高度对应的水平带不相交，点不可能同时在两条带里。用三角不等式，就能给出证明。

::: proposition prop:sql-unique (一个数列至多有一个极限)
如果$a_n \to L$和$a_n \to M$，那么$L = M$。
:::

::: proof
假设$L \ne M$，且设$\varepsilon = \frac{|L - M|}{2} > 0$。存在一个$N_1$，对$n \ge N_1$满足$|a_n - L| < \varepsilon$，以及一个$N_2$，对$n \ge N_2$满足$|a_n - M| < \varepsilon$。取$n$大于两者。由@thm:ieq-triangle，
$$ |L - M| = |(L - a_n) + (a_n - M)| \le |a_n - L| + |a_n - M| < 2\varepsilon = |L - M|, $$
这不可能。所以 $L = M$。
:::

所以我们可以说*那个*极限。同样的论证还说明，有些数列没有极限。

::: example ex:sql-alternating (数列 (-1)^n 没有极限)
假设$(-1)^n \to L$。取$\varepsilon = 1$。从某个$N$起，每一项与$L$的差都小于1。这些项中有1和$-1$，所以$|1 - L| < 1$和$|-1 - L| < 1$都成立。再由@thm:ieq-triangle，
$$ 2 = |(1 - L) + (L + 1)| \le |1 - L| + |L + 1| < 2, $$
这不可能。所以$(-1)^n$是发散的。
:::

## 收敛数列是有界的。

如果存在一个数$B$，使得对每个$n$都有$|a_n| \le B$，就称这个数列*有界*，也就是说它的所有点都落在一条绕轴的带内。

::: proposition prop:sql-bounded (收敛数列是有界的。)
每个收敛数列都是有界的。
:::

::: proof
设 $a_n \to L$。取 $\varepsilon = 1$：存在一个 $N$，使得对 $n \ge N$ 有 $|a_n - L| < 1$。对于这些 $n$，@thm:ieq-triangle 给出 $|a_n| \le |a_n - L| + |L| < 1 + |L|$。只剩有限项 $a_1, \dots, a_{N-1}$。令 $B$ 为数 $|a_1|, \dots, |a_{N-1}|$ 和 $1 + |L|$ 中的最大者。则对每一个 $n$，$|a_n| \le B$ 成立。
:::

逆命题不成立：$(-1)^n$有界，界为 1，但没有极限。不过该命题能快速判断发散。数列 $\sqrt{n}$无界，因此没有极限。

::: check chk:sql-tends
1. 对于$a_n = \frac{3}{n}$，找出一个$N$，使得$|a_n| < 0.01$对每一个$n \ge N$成立。
2. 证明 $\frac{n}{n + 1} \to 1$。对于 $\varepsilon = 0.05$，哪一个是最小的 $N$？
3. 序列$1, 0, 1, 0, \dots$有极限吗？使用论证@ex:sql-alternating。
4. 给出一个没有极限的有界数列，再给出一个无界的数列。
:::
