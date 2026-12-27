---
title: Bonferroni 不等式
---

@thm:inclusion-exclusion的和有$2^n$项。对于二十个性质，就意味着要计算超过一百万个交集，而且通常其中大多数都难以计算。本节说明，求和可以提前停止而仍能得到有用的答案：每个部分和都是上界或下界，符号则表明是上界还是下界。

## 部分和

沿用第2节的记号，按大小把@eq:ie-general中的项分组。对$0 \le j \le n$，令
$$ S_j = \sum_{J \subseteq [n], \; \lvert J \rvert = j} \lvert A_J \rvert , $$
所以$S_0 = \lvert U \rvert$，$S_1 = \lvert A_1 \rvert + \dots + \lvert A_n \rvert$，而$S_2$是所有两两交集大小之和。设$N_0$为不具有任何性质的元素个数。则@thm:inclusion-exclusion可写为
$$ N_0 = S_0 - S_1 + S_2 - \dots + (-1)^n S_n . $$
如果我们只计算到$(-1)^t S_t$这一项会怎样？答案基于一个二项式系数的恒等式。

::: lemma lem:ie-partial-binomial (部分交错和)
设$m \ge 1$和$t \ge 0$为整数。则
$$ \sum_{j=0}^{t} (-1)^j \binom{m}{j} = (-1)^t \binom{m - 1}{t} . $$
:::

::: proof
对$t$归纳。当$t = 0$时，两边都等于1。假设等式对$t$成立。由帕斯卡法则得$\binom{m}{t+1} = \binom{m-1}{t+1} + \binom{m-1}{t}$，所以
$$ \sum_{j=0}^{t+1} (-1)^j \binom{m}{j} = (-1)^t \binom{m-1}{t} + (-1)^{t+1} \binom{m-1}{t+1} + (-1)^{t+1} \binom{m-1}{t} = (-1)^{t+1} \binom{m-1}{t+1} . $$
对于$t \ge m$，右边为0，而整个和$(1-1)^m$也必为0。
:::

::: lean lem:ie-partial-binomial
:::

::: theorem thm:bonferroni (Bonferroni 不等式)
设$A_1, \dots, A_n$是有限集$U$的子集，且$0 \le t \le n$。则
$$ N_0 \le \sum_{j=0}^{t} (-1)^j S_j \quad \text{if $t$ is even,} \qquad N_0 \ge \sum_{j=0}^{t} (-1)^j S_j \quad \text{if $t$ is odd.} $$
:::

::: proof
如同证明@thm:inclusion-exclusion时那样，数一数部分和把每个元素$x$计了多少次。设$m$是$x$具有的性质个数。则$x$属于满足$\lvert J \rvert = j$的$A_J$中的$\binom{m}{j}$个集合，因此它对部分和贡献$\sum_{j=0}^{t} (-1)^j \binom{m}{j}$。若$m = 0$，这个贡献是1，与它对$N_0$的贡献相同。若$m \ge 1$，由@lem:ie-partial-binomial可知它是$(-1)^t \binom{m-1}{t}$，而$x$对$N_0$贡献0。所以
$$ \sum_{j=0}^{t} (-1)^j S_j - N_0 = (-1)^t \sum_{x \,:\, m(x) \ge 1} \binom{m(x) - 1}{t} , $$
其中$m(x)$是$x$具有的性质个数。右边的和至少为0，所以这个差的符号同$(-1)^t$，或为0。
:::

::: lean thm:bonferroni
:::

这个证明不仅给出不等式，还给出了误差。当很少有元素具有超过$t$个性质时，误差很小，因为对$m \le t$有$\binom{m-1}{t} = 0$。

## 例题

对于$t = 1$，定理说明$N_0 \ge \lvert U \rvert - \sum_i \lvert A_i \rvert$。以并集的形式表示，这就是
$$ \lvert A_1 \cup \dots \cup A_n \rvert \le \lvert A_1 \rvert + \dots + \lvert A_n \rvert , $$
即并集上界。当并集难以计算时，这是首先尝试的估计；P1以概率的形式使用它。对于 $t = 2$，它给出并集的一个下界：$\lvert A_1 \cup \dots \cup A_n \rvert \ge S_1 - S_2$。

::: example ex:ie-bonferroni-primes (不能被2、3、5、7中任何一个整除的数)
计算$[1000]$中不能被 2、3、5 和 7 整除的数的个数。四个质数给出
$$ S_0 = 1000, \quad S_1 = 500 + 333 + 200 + 142 = 1175, \quad S_2 = 166 + 100 + 71 + 66 + 47 + 28 = 478 , $$
$$ S_3 = 33 + 23 + 14 + 9 = 79, \quad S_4 = 4 . $$
这些部分和依次为$1000$、$-175$、$303$、$224$和$228$，最后一个就是精确的计数。@fig:ie-bonferroni展示了它们：它们依次高于和低于真值，正如@thm:bonferroni所述。
:::

::: figure fig:ie-bonferroni {fig=d1-bonferroni-bounds width=0.8}
$\sum_{j \le t} (-1)^j S_j$的部分和，针对$[1000]$中不能被2、3、5、7中任何一个整除的数。偶数$t$的部分和（实心点）是真实计数228（虚线）的上界，奇数$t$的部分和（空心点）是它的下界。
:::

例中的前几个界限效果不好：$-175$是正确的下界，但什么也说明不了。当各项$S_j$变小时，部分和就很有用，错排情形就是这样。此时$S_j = \binom{n}{j} (n - j)! = n!/j!$，因此这些界限说明$D_n / n!$位于$\sum_k (-1)^k / k!$的任意两个相邻部分和之间。停在$t = 2$可得：所有$[n]$的排列中至多有一半是错排；停在$t = 3$可得：对每个$n \ge 3$，至少有三分之一是错排。

::: example ex:ie-birthdays (生日相同：一个粗略的界限)
23个人每人写下一个365天中的某一天。在$365^{23}$种列表中，有多少种至少有一对人写下同一天？对每一对，设$B_{ab}$为第$a$人与第$b$人写下同一天的列表的集合，这样的对共有$\binom{23}{2} = 253$对。每个$B_{ab}$有$365^{22}$个列表，所以并集上界给出至多$253 \cdot 365^{22}$个列表，占全部列表的$253/365 \approx 0.69$。精确的比例由P1算出，约为$0.51$。
:::

::: check chk:ie-bonferroni
1. 计算@ex:ie-none-of-three中$t = 1$和$t = 2$的界限，并验证它们分别落在26的右侧。
2. 用@thm:bonferroni在$t = 2$和$t = 3$时的情形来界定$D_5 / 5!$，并与$44/120$比较。
3. 当没有元素具有超过两个性质时，部分和在哪些$t$下等于$N_0$？
:::
