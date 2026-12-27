---
title: 练习
---

::: exercise exr:ie-survey {level=1}
在一项对50人的调查中，有28人喝咖啡，20人喝茶，12人同时喝咖啡和茶。

1. 有多少人两种都不喝？
2. 有多少人喝咖啡但不喝茶？
3. 有多少人恰好喝其中一种饮料？
:::

::: exercise exr:ie-divisible-120 {level=1}
在下列数字$1, \dots, 120$中：

1. 有多少个能被 2、3 或 5 整除？
2. 有多少个能被 4 或 6 整除？
3. 有多少个能被 6、10 或 15 整除？（先求每个交集，如@pit:ie-intersections所示。）
:::

::: exercise exr:ie-small-derangements {level=1}
1. 列出$[4]$的所有恰好有一个不动点的排列，并验证共有$4 D_3$个。
2. 从$D_8 = 14833$出发，用@prop:ie-derangement-step计算$D_9$和$D_{10}$。
3. 用@eq:ie-derangements验证$D_5$。
:::

::: exercise exr:ie-totient-values {level=1}
用@thm:totient-formula计算 $\varphi(45)$、$\varphi(97)$、$\varphi(360)$、$\varphi(1001)$ 和 $\varphi(1024)$。（注意 $1001 = 7 \cdot 11 \cdot 13$。）
:::

::: exercise exr:ie-none-of-235 {level=2}
在下列数字$1, \dots, 1000$中：

1. 有多少个不能被 2、3 和 5 整除？
2. 有多少个能被 2 或 3 整除，但不能被 5 整除？
3. 有多少个恰好能被 2、3 和 5 中的一个整除？
:::

::: exercise exr:ie-derangement-recurrence {level=2}
通过计数证明对于$n \ge 2$有$D_n = (n - 1)(D_{n-1} + D_{n-2})$，不使用@eq:ie-derangements。（提示：设$\sigma$是$[n]$的一个错排，并记$i = \sigma(n)$。分两种情况：$\sigma(i) = n$和$\sigma(i) \ne n$。）
:::

::: exercise exr:ie-secret-santa {level=2}
六个朋友每人写上自己的名字在一张卡片上，然后每人随机抽取一张卡片，所有顺序的可能性相等。

1. 没有人抽到自己名字的概率是多少？
2. 抽到自己名字的人恰好有一个人的概率是多少？
3. 证明对于$n \ge 1$位朋友，这两种概率相差$1/n!$。
:::

::: exercise exr:ie-digit-strings {level=2}
1. 有多少个六位十进制数字串包含数字1、2和3至少各一次？
2. 有多少个数包含数字 1、2 或 3 中的至少一个？
:::

::: exercise exr:ie-surjection-small {level=2}
1. 用@eq:ie-surjections计算$\operatorname{Sur}(7, 3)$。
2. 一个将$[7]$划分为三个非空块的划分，其块的大小为 5, 1, 1 或 4, 2, 1 或 3, 3, 1 或 3, 2, 2。计算每种类型划分的数量，并验证它们的总和为$S(7, 3) = \operatorname{Sur}(7, 3) / 3!$。
3. 7个不同的工作分配给4名工人，使得每名工人至少得到一个工作，共有多少种方法？
:::

::: exercise exr:ie-derangements-compute {level=2 compute=true}
编写一个程序，通过列出所有排列，计算$[n]$在$n \le 9$时的错排数，例如使用第2章的“下一个排列”规则。

1. 将数量与@eq:ie-derangements和@prop:ie-derangement-step进行比较。
2. 也计算恰好有$k$个不动点的$[n]$的排列，并与@ex:ie-fixed-points比较。
3. 你的程序对$n = 9$、$10$和$11$分别需要多长时间？解释其增长情况。
:::

::: exercise exr:ie-totient-lean {level=2 lean=true}
在 Lean 的 Mathlib 里，`Nat.totient n`是$\varphi(n)$，而`Nat.totient_prime_pow`说明：对于素数`p`和`0 < n`，有`φ (p ^ n) = p ^ (n - 1) * (p - 1)`。

1. 由`Nat.totient_prime_pow`和`Nat.prime_two`证明`Nat.totient 8 = 4`。
2. 在 Lean 中，对于素数$p$和$a \ge 1$，陈述@ex:ie-totient-values的公式$\varphi(p^a) = p^a - p^{a-1}$，并由`Nat.totient_prime_pow`证明它。
:::

::: lean exr:ie-totient-lean
:::

::: exercise exr:ie-exactly-k {level=3}
沿用第6节的记号，设$N_k$为$U$中恰好具有$k$个性质的元素的个数。

1. 证明$N_k = \sum_{j=k}^{n} (-1)^{j-k} \binom{j}{k} S_j$。（提示：具有$m$个性质的元素被计入$\sum_j (-1)^{j-k} \binom{j}{k} \binom{m}{j}$次；使用$\binom{m}{j} \binom{j}{k} = \binom{m}{k} \binom{m-k}{j-k}$。）
2. 把它应用于$[n]$的排列，这时的性质$A_i$指“保持$i$不变”的排列，由此得到@ex:ie-fixed-points中的计数$\binom{n}{k} D_{n-k}$。
:::

::: exercise exr:ie-surjection-formula {level=3}
1. 按原像把从$[n]$到$[k]$的$k^n$个函数分类，并证明$k^n = \sum_{j=0}^{k} \binom{k}{j} \operatorname{Sur}(n, j)$。
2. 使用第1部分，依次计算$\operatorname{Sur}(n, 1)$、$\operatorname{Sur}(n, 2)$和$\operatorname{Sur}(n, 3)$，并与@eq:ie-surjections比较。
3. 通过计数证明当$n \ge 2$时$S(n, n - 1) = \binom{n}{2}$成立，并用$n = 4$时的情形对照@prop:ie-stirling-formula来验证。
:::

::: exercise exr:ie-totient-product {level=3}
1. 再从@thm:totient-formula证明@prop:pc-phi-multiplicative。证明中使用了条件$\gcd(m, n) = 1$的哪些地方？
2. 证明$\sum_{d \mid n} \varphi(d) = n$，其中求和遍历$n$的所有正因数$d$。（提示：按$d = \gcd(m, n)$对$m \in [n]$中的数分类，并证明每个$d$都对应$\varphi(n/d)$个这样的数。）
3. 用$n = 30$验证第2部分。
:::

::: exercise exr:ie-no-successions {level=3}
有多少个$[n]$的排列（以数字形式书写）中，$i$不会直接紧跟在$i + 1$之后？例如 2143 没有这样的情况，而 3124 有一个，即 1 后面紧跟 2。

1. 对$1 \le i \le n - 1$，设$A_i$为$i$紧跟着$i + 1$的排列组成的集合。证明$\lvert A_J \rvert = (n - \lvert J \rvert)!$。
2. 推导可知答案为$\sum_{j=0}^{n-1} (-1)^j \binom{n-1}{j} (n-j)!$，并计算$n = 4$和$n = 5$的值。
:::

::: exercise exr:ie-union-bounds {level=3}
1. 用数学归纳法对$n$证明并集上界$\lvert A_1 \cup \dots \cup A_n \rvert \le \sum_i \lvert A_i \rvert$，基础情形为@prop:ie-two-sets。
2. 同样用归纳法证明$\lvert A_1 \cup \dots \cup A_n \rvert \ge \sum_i \lvert A_i \rvert - \sum_{i < j} \lvert A_i \cap A_j \rvert$，并与$t = 2$时的@thm:bonferroni比较。
3. 证明：对于三个集合，当没有任何元素同时属于三个集合时，第2部分的界限是精确的。找出四个集合，使得该界限为负数。
:::

::: exercise exr:ie-menage {level=4 source=touchard1934}
E. Lucas 的婚宴问题 [@lucas1891]：$n$对夫妻，$n \ge 2$，坐在一张有$2n$个编号座位的圆桌旁，男女交替，且每个人都不挨着自己的配偶坐。设$M_n$为坐法的种数。

1. 先安排女性，有 $2 \cdot n!$ 种方法。证明男性可以有 $U_n$ 种方式就座，其中 $U_n$ 表示对 $[n]$ 的排列 $\sigma$，且对每个 $i$ 都有 $\sigma(i) \ne i$ 和 $\sigma(i) \ne i + 1$，其中 $n + 1$ 读作 1。
2. 证明：在圆上的$2n$个点中，选出$k$对互不相交的相邻点对，有$\frac{2n}{2n - k} \binom{2n - k}{k}$种选法。
3. 推导塔奇亚德公式
$$ U_n = \sum_{k=0}^{n} (-1)^k \frac{2n}{2n - k} \binom{2n - k}{k} (n - k)! , $$
并计算 $U_3$、$U_4$、$U_5$ 和 $M_4$。
:::

## 讨论一下

- 在展示公式之前，向朋友解释为什么@eq:ie-general中的符号正负交替，其中单个元素及其对应的集合组如@fig:ie-count所示。
- $D_n$的公式带有正负号，但$D_n$算的是一个数目。讨论本章中其他带符号的求和给出正整数的计数例子，并说明不用公式怎么能看出这一点。
- 在@thm:totient-formula中，全集是$[n]$，各性质是“能被$p_i$整除”。选本章的另一道题，把它的全集和性质告诉同伴，让同伴写出$\lvert A_J \rvert$。
- 什么时候像第6节那样提前停止求和比把全部$2^n$项都算完更好？举一个集合较大的例子来讨论。
- 没有客人拿到自己帽子的概率几乎不随宾客人数变化。讨论为什么这没有看起来那么奇怪。
