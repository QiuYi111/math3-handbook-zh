---
title: 答案与解法
---

## 自我检测

::: answer chk:ie-two-three
1. 根据@prop:ie-two-sets，$25 + 20 - 10 = 35$人喜欢茶或咖啡，所以$40 - 35 = 5$人两者都不喜欢。
2. 有15个4的倍数，10个6的倍数。公倍数是12的倍数，共有5个。所以 $15 + 10 - 5 = 20$。
3. 由@eq:ie-three，$\lvert A \cup B \cup C \rvert = 30 - 12 + 2 = 20$。
:::

::: answer chk:ie-general
1. 对于$n = 4$，@eq:ie-general写成$\lvert U \rvert - \sum_i \lvert A_i \rvert + \sum_{i < j} \lvert A_i \cap A_j \rvert - \sum_{i < j < k} \lvert A_i \cap A_j \cap A_k \rvert + \lvert A_1 \cap A_2 \cap A_3 \cap A_4 \rvert$。它有$1 + 4 + 6 + 4 + 1 = 16 = 2^4$项。
2. 设$A_i$为不含字母$i$的词。则$\lvert A_J \rvert = (3 - \lvert J \rvert)^4$，且@cor:ie-symmetric得出$3^4 - 3 \cdot 2^4 + 3 \cdot 1^4 - 0 = 81 - 48 + 3 = 36$。
3. 对于它的 5 个性质中的每一个，$J$的$2^5 = 32$个子集中的$A_J$都成立。其贡献之和为$(1 - 1)^5 = 0$。
:::

::: answer chk:ie-derangements
1. 231 和 312。
2. $D_7 = 7 \cdot D_6 - 1 = 7 \cdot 265 - 1 = 1854$，如表所示。
3. 由@ex:ie-fixed-points，$\binom{5}{2} D_3 = 10 \cdot 2 = 20$。
:::

::: answer chk:ie-surjections
1. $\operatorname{Sur}(4, 2) = 2^4 - 2 \cdot 1^4 + 0 = 14$。直接来数：从$[4]$到$[2]$的$2^4 = 16$个函数中，只有两个常值函数不是满射。
2. $\operatorname{Sur}(5, 3) = 3^5 - 3 \cdot 2^5 + 3 \cdot 1^5 - 0 = 243 - 96 + 3 = 150$，和 $S(5, 3) = 150 / 3! = 25$。
3. 按名称分组相当于将5人映射到3个名称上的满射，因此共有$\operatorname{Sur}(5, 3) = 150$种方法。
:::

::: answer chk:ie-totient
1. $\varphi(36) = 36 \cdot \frac12 \cdot \frac23 = 12$，$\varphi(49) = 49 \cdot \frac67 = 42$，和$\varphi(210) = 210 \cdot \frac12 \cdot \frac23 \cdot \frac45 \cdot \frac67 = 48$。
2. 这样的$n$有一个因数$d$，具有$1 < d < n$。则$d$和$n$是$[n]$中的两个与$n$不互素的数，所以$\varphi(n) \le n - 2$。对于$n = 4$等式成立。
3. 分数$m/60$恰好在最简形式当且仅当$\gcd(m, 60) = 1$，因此共有$\varphi(60) = 60 \cdot \frac12 \cdot \frac23 \cdot \frac45 = 16$个。
:::

::: answer chk:ie-bonferroni
1. 在@ex:ie-none-of-three、$S_0 = 100$、$S_1 = 103$、$S_2 = 32$和$S_3 = 3$中。对于$t = 1$的界限是$100 - 103 = -3 \le 26$，对于$t = 2$则是$-3 + 32 = 29 \ge 26$。
2. 对于错排$S_j = \binom{5}{j} (5 - j)! = 5!/j!$，部分和除以$5!$得到$\sum_{j \le t} (-1)^j / j!$。对于$t = 2$，这是$1 - 1 + \frac12 = \frac12$，是一个上界；对于$t = 3$，它是$\frac12 - \frac16 = \frac13$，是一个下界。确实如此$\frac13 < \frac{44}{120} < \frac12$。
3. 对于每个 $t \ge 2$，@thm:bonferroni 证明中的错误是 $\binom{m(x) - 1}{t}$ 与 $1 \le m(x) \le 2$ 的和，而这些在 $t \ge 2$ 时为 0。
:::

## 练习题

::: solution exr:ie-survey
1. 由@prop:ie-two-sets知，$28 + 20 - 12 = 36$人喝咖啡或茶，因此$50 - 36 = 14$人既不喝咖啡也不喝茶。
2. $28 - 12 = 16$.
3. 咖啡但非茶，16，加上茶但非咖啡，$20 - 12 = 8$，等于 24。
:::

::: solution exr:ie-divisible-120
1. 有 60、40 和 24 个是 2、3 和 5 的倍数；有 20、12 和 8 个是 6、10 和 15 的倍数；有 4 个是 30 的倍数。由 @eq:ie-three，$(60 + 40 + 24) - (20 + 12 + 8) + 4 = 88$。
2. 有30个4的倍数，20个6的倍数。公倍数是12的倍数，共有10个。所以 $30 + 20 - 10 = 40$。
3. 6、10 和 15 的倍数分别有 20、12 和 8 个。6、10 和 15 中任意两个的最小公倍数是 30，三者的最小公倍数也是 30。因此每个交集都是 30 的 4 个倍数的集合，个数为 $(20 + 12 + 8) - (4 + 4 + 4) + 4 = 32$。
:::

::: solution exr:ie-small-derangements
1. 选择一个不动点，然后将其余三个元素错排：1342、1423、3241、4213、2431、4132、2314 和 3124。共有 $8 = 4 \cdot D_3$ 种，如 @ex:ie-fixed-points 所示。
2. $D_9 = 9 \cdot 14833 - 1 = 133496$ 和 $D_{10} = 10 \cdot 133496 + 1 = 1334961$，如同程序的输出所示。
3. $D_5 = 120 - 120 + 60 - 20 + 5 - 1 = 44$.
:::

::: solution exr:ie-totient-values
- $45 = 3^2 \cdot 5$，所以 $\varphi(45) = 45 \cdot \frac23 \cdot \frac45 = 24$。
- 97 是质数，所以 $\varphi(97) = 96$。
- $360 = 2^3 \cdot 3^2 \cdot 5$，所以 $\varphi(360) = 360 \cdot \frac12 \cdot \frac23 \cdot \frac45 = 96$。
- $\varphi(1001) = 1001 \cdot \frac67 \cdot \frac{10}{11} \cdot \frac{12}{13} = 6 \cdot 10 \cdot 12 = 720$.
- $1024 = 2^{10}$，所以 $\varphi(1024) = 512$。
:::

::: solution exr:ie-none-of-235
设$A$、$B$、$C$分别为$[1000]$中2、3和5的倍数。则$\lvert A \rvert = 500$、$\lvert B \rvert = 333$、$\lvert C \rvert = 200$、$\lvert A \cap B \rvert = 166$、$\lvert A \cap C \rvert = 100$、$\lvert B \cap C \rvert = 66$和$\lvert A \cap B \cap C \rvert = 33$。

1. $\lvert A \cup B \cup C \rvert = 1033 - 332 + 33 = 734$，所以 $1000 - 734 = 266$。这是第2节程序的计数。
2. $\lvert A \cup B \rvert = 500 + 333 - 166 = 667$。在$A \cup B$中，能被5整除的数构成$(A \cap C) \cup (B \cap C)$，共有$100 + 66 - 33 = 133$个元素。所以答案是$667 - 133 = 534$。
3. $A$里的数字只有$500 - 166 - 100 + 33 = 267$。同样地，$B$只有$333 - 166 - 66 + 33 = 134$，而$C$只有$200 - 100 - 66 + 33 = 67$。总数是$267 + 134 + 67 = 468$。
:::

::: solution exr:ie-derangement-recurrence
设$\sigma$是$[n]$和$i = \sigma(n)$的一个错排。则$i \ne n$，因此$i$有$n - 1$种选择。固定$i$。

若$\sigma(i) = n$，则$\sigma$交换$i$与$n$，且对其他$n - 2$个元素构成一个错排。每个这些元素的错排都对应一个这样的$\sigma$，因此此情形有$D_{n-2}$个成员。

若 $\sigma(i) \ne n$，令 $k = \sigma^{-1}(n)$，则有 $k \ne i$ 和 $k \ne n$。在 $[n-1]$ 上定义 $\tau$ 由 $\tau(k) = i$ 和 $\tau(j) = \sigma(j)$ 对 $j \ne k$ 给出。则 $\tau$ 是 $[n-1]$ 的双射：$\sigma$ 在 $[n-1]$ 处的值 $n$ 被替换为值 $i$，而 $\sigma$ 仅在 $n$ 处取该值。它没有不动点，因为 $\tau(k) = i \ne k$。反之，从 $[n-1]$ 的一个错排 $\tau$ 可得 $\sigma$：令 $k = \tau^{-1}(i)$，且设 $\sigma(k) = n$，其余情况设为 $\sigma(n) = i$ 和 $\sigma(j) = \tau(j)$。则 $\sigma(i) = \tau(i) \ne n$。因此该情形有 $D_{n-1}$ 个成员。

对$i$的$n - 1$种选择求和得到$D_n = (n - 1)(D_{n-1} + D_{n-2})$。例如$D_5 = 4 (9 + 2) = 44$。
:::

::: solution exr:ie-secret-santa
1. 抽签是$6! = 720$的排列，且没有人抽到自己名字的错排。概率是$D_6 / 6! = 265/720 \approx 0.368$。
2. 由@ex:ie-fixed-points可知，$6 D_5 = 264$个排列恰好有一个不动点。概率为$264/720 \approx 0.367$。
3. 概率是$D_n / n!$和$n D_{n-1} / n!$。由@prop:ie-derangement-step、$D_n - n D_{n-1} = (-1)^n$可知，概率相差$1/n!$。当$n$为偶数时，前者较大。
:::

::: solution exr:ie-digit-strings
1. 如同@ex:ie-digits，以$A_i$表示不含数字$i$的字符串：$10^6 - 3 \cdot 9^6 + 3 \cdot 8^6 - 7^6 = 1\,000\,000 - 1\,594\,323 + 786\,432 - 117\,649 = 74\,460$。
2. 不含这三个数字的字符串使用其余7个数字，因此$10^6 - 7^6 = 882\,351$至少包含其中一个。
:::

::: solution exr:ie-surjection-small
1. $\operatorname{Sur}(7, 3) = 3^7 - 3 \cdot 2^7 + 3 \cdot 1^7 - 0 = 2187 - 384 + 3 = 1806$.
2. 尺寸 5, 1, 1：选择大小为 5 的块，有 $\binom{7}{5} = 21$ 种方法。尺寸 4, 2, 1：$\frac{7!}{4! \, 2! \, 1!} = 105$，因为各块大小不同。尺寸 3, 3, 1：$\frac{7!}{3! \, 3! \, 1!} = 140$ 种有序选择，且两个大小为 3 的块可以互换，因此为 70。尺寸 3, 2, 2：$\frac{7!}{3! \, 2! \, 2!} / 2 = 105$。总和为 $21 + 105 + 70 + 105 = 301$，且为 $1806 / 6 = 301$。
3. 一个分配是将7个任务映射到4名工人上的满射，因此有$\operatorname{Sur}(7, 4) = 4^7 - 4 \cdot 3^7 + 6 \cdot 2^7 - 4 = 16384 - 8748 + 768 - 4 = 8400$种方法。
:::

::: solution exr:ie-derangements-compute
`examples/D1/sieve`的测试在Go中完成第一部分：它们列出$[n]$对于$n \le 9$的所有排列，统计其中没有不动点的排列，并与`Derangements`进行比较。按不动点数量$k$来计数时，保持一个$n + 1$计数器数组，并为每个排列增加$k$的计数器。对于$n = 5$，$k = 0, \dots, 5$的计数分别为44、45、20、10、0和1，这些数字是$\binom{5}{k} D_{5-k}$的@ex:ie-fixed-points。

该程序在平均情况下每种排列只需常量工作量，因此其时间复杂度为 $n!$。从 $n = 9$ 到 $n = 11$ 会使时间乘以 $10 \cdot 11 = 110$。该公式仅需 $n$ 步。
:::

::: solution exr:ie-totient-lean
一个证明如下。

```lean
import Mathlib

example : Nat.totient 8 = 4 := by
  simpa using Nat.totient_prime_pow Nat.prime_two (show 0 < 3 by norm_num)

example (p a : ℕ) (hp : p.Prime) (ha : 1 ≤ a) :
    Nat.totient (p ^ a) = p ^ a - p ^ (a - 1) := by
  rw [Nat.totient_prime_pow hp ha, Nat.mul_sub_one, pow_sub_one_mul (by omega : a ≠ 0)]
```

在第一个证明中，引理得到`φ (2 ^ 3) = 2 ^ (3 - 1) * (2 - 1)`，而`simpa`将两边计算为`φ 8 = 4`。在第二个证明中，重写将`p ^ (a - 1) * (p - 1)`变为`p ^ (a - 1) * p - p ^ (a - 1)`，再变为`p ^ a - p ^ (a - 1)`。
:::

::: solution exr:ie-exactly-k
1. 提示：具有$m$性质的元素位于$\binom{m}{j}$个集合$A_J$中，且具有$\lvert J \rvert = j$。因此它向右边增加$\sum_j (-1)^{j-k} \binom{j}{k} \binom{m}{j} = \binom{m}{k} \sum_{i} (-1)^i \binom{m-k}{i}$，乘以$i = j - k$。这是$\binom{m}{k} (1 - 1)^{m-k}$，当$m = k$成立时为1，否则为0。
2. 这里 $S_j = \binom{n}{j} (n - j)! = n!/j!$。然后 $N_k = \sum_{j \ge k} (-1)^{j-k} \frac{j!}{k! \, (j-k)!} \cdot \frac{n!}{j!} = \frac{n!}{k!} \sum_{i=0}^{n-k} \frac{(-1)^i}{i!}$，并且由 @eq:ie-derangements可知，这是 $\frac{n!}{k! \, (n-k)!} D_{n-k} = \binom{n}{k} D_{n-k}$。
:::

::: solution exr:ie-surjection-formula
1. 提示：像集大小为$j$的函数，相当于对像集进行选择，共有$\binom{k}{j}$种方式，并且是其上的满射。
2. $\operatorname{Sur}(n, 0) = 0$对于$n \ge 1$和$\operatorname{Sur}(n, 1) = 1$。然后$2^n = 2 + \operatorname{Sur}(n, 2)$给出$\operatorname{Sur}(n, 2) = 2^n - 2$，而$3^n = 3 + 3 (2^n - 2) + \operatorname{Sur}(n, 3)$给出$\operatorname{Sur}(n, 3) = 3^n - 3 \cdot 2^n + 3$。
3. 提示：$n$个元素分布在$n - 1$个非空块中，仅能形成一个两元素块，而这对元素决定了该划分。对于$n = 4$，$\operatorname{Sur}(4, 3) / 3! = 36/6 = 6 = \binom{4}{2}$。
:::

::: solution exr:ie-totient-product
1. 提示：当$\gcd(m, n) = 1$成立时，$mn$的素因子是$m$的素因子和$n$的素因子，且两个列表中没有共同的素因子。因此，@eq:ie-totient中的乘积可分解为$m$和$n$各自的乘积。若一个素因子$p$同时整除$m$和$n$，则因子$1 - 1/p$在$\varphi(mn)$中出现一次，但在$\varphi(m) \varphi(n)$中出现两次。
2. 提示：具有$m \in [n]$的$\gcd(m, n) = d$是具有$m = d m'$的$m' \in [n/d]$和$\gcd(m', n/d) = 1$。因此共有$\varphi(n/d)$个，当$d$遍历$n$的因数时，$n/d$也相应遍历。
3. 30的因数是1、2、3、5、6、10、15和30，以及$1 + 1 + 2 + 4 + 2 + 4 + 8 + 8 = 30$。
:::

::: solution exr:ie-no-successions
1. 提示：在$A_J$的排列中，每个$i \in J$都与$i + 1$相连。相连的数字序列形成$n - \lvert J \rvert$个块，而$A_J$的排列则是这些块的顺序。
2. 由@cor:ie-symmetric可知，答案是$\sum_j (-1)^j \binom{n-1}{j} (n - j)!$。对于$n = 4$：$24 - 3 \cdot 6 + 3 \cdot 2 - 1 = 11$。对于$n = 5$：$120 - 4 \cdot 24 + 6 \cdot 6 - 4 \cdot 2 + 1 = 53$。
:::

::: solution exr:ie-union-bounds
1. 提示：$\lvert B \cup A_{n+1} \rvert \le \lvert B \rvert + \lvert A_{n+1} \rvert$与$B = A_1 \cup \dots \cup A_n$。
2. 提示：写出 $\lvert B \cup A_{n+1} \rvert = \lvert B \rvert + \lvert A_{n+1} \rvert - \lvert B \cap A_{n+1} \rvert$。对 $\lvert B \rvert$ 使用归纳假设，对 $B \cap A_{n+1} = \bigcup_{i \le n} (A_i \cap A_{n+1})$ 使用第1部分。
3. 提示：集合中$m$的元素使边界增加$m - \binom{m}{2}$，对于$m = 1, 2$其值为1，对于$m = 3$其值为0。四个$\{1\}$集合构成$4 - 6 = -2$。
:::

::: solution exr:ie-menage
1. 提示：一旦女性就座，$n$个空椅子便被固定。将女性按顺序编号为$1, \dots, n$，使得女性$i$两侧的两个空椅子分别是男性坐的椅子$i$和$i + 1$。女性$i$的丈夫可能不坐。
2. 提示：在一条有$r$个点的直线上，可以选出$k$组互不相邻的点对，共有$\binom{r - k}{k}$种方法：将每组点对收缩为一个点。在圆上，根据是否使用点对$\{2n, 1\}$进行分类，并加上$\binom{2n - k}{k} + \binom{2n - k - 1}{k - 1} = \frac{2n}{2n - k} \binom{2n - k}{k}$。
3. 提示：共有$2n$个禁止条件，$\sigma(i) = i$个和$\sigma(i) = i + 1$个。将它们按顺序$\sigma(1) = 1$、$\sigma(1) = 2$、$\sigma(2) = 2$、$\sigma(2) = 3$等排列成一个圆圈。圆上相邻的两个条件不能同时成立，且一组$k$个条件中若没有两个相邻，则有$(n - k)!$种排列方式。这样的集合对应于第2部分中$k$组互不相邻的邻接对，通过将每个选定的点与下一个点连接实现。然后使用@thm:inclusion-exclusion。数值分别为$U_3 = 1$、$U_4 = 2$、$U_5 = 13$和$M_4 = 2 \cdot 4! \cdot 2 = 96$。
:::
