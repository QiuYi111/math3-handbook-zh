---
title: 练习
---

::: exercise exr:pig-direct {level=1}
对每一小题，说出其中的物体和盒子。

1. 一个抽屉里有10只黑袜、10只白袜和10只红袜。在黑暗中至少拿出多少只袜子，才能保证有两只同色？要保证有两只黑袜呢？
2. 在一次测试中，30名学生每人获得0到10分的分数。证明至少有3名学生的分数相同。
3. 证明：任意5个整数中，必有两个数的差能被4整除。
4. 在任意三个整数中，总有两个数的和是偶数。
:::

::: exercise exr:pig-ceiling {level=1}
1. 计算 $\lceil 5/5 \rceil$、$\lceil 26/5 \rceil$、$\lceil -0.5 \rceil$ 和 $\lceil \pi \rceil$。
2. 证明对每个实数 $x$都成立 $\lceil x \rceil = -\lfloor -x \rfloor$。
3. 证明：对整数$m \ge 0$和$n \ge 1$，$\lceil m/n \rceil = \lfloor (m + n - 1)/n \rfloor$成立。
4. 证明$\lceil m/n \rceil$是满足$kn \ge m$的最小整数$k$。说明为什么@thm:pigeonhole-general以这种形式使用。
:::

::: exercise exr:pig-patience-hand {level=1}
1. 按@alg:patience-sorting将序列$5, 2, 8, 6, 3, 6, 9, 7, 1, 4$分成若干堆。写出这些堆，并沿后向链接找出最长递增子序列。
2. 把每一项变号，再重新分堆。堆的个数能告诉你关于原来序列的什么信息？
3. $1, \dots, N$的哪些排列只得到一堆？哪些得到$N$堆？
:::

::: exercise exr:pig-party {level=2}
在一场有$n \ge 2$人的聚会上，有些两人之间是朋友，且友谊是相互的。证明：至少有两人在聚会上的朋友数相同。（提示：朋友数在$\{0, 1, \dots, n - 1\}$中，但0和$n - 1$不能同时出现。）
:::

::: exercise exr:pig-sum-pairs {level=2}
1. 证明：从$\{1, \dots, 2n\}$中任取$n + 1$个数，必有两个数之和为$2n + 1$。说明取$n$个数不够。
2. 证明：从$\{1, \dots, 2n\}$中任取$n + 2$个数，必有两个数之和为$2n$。说明取$n + 1$个数不够。
3. 在任意7个整数中，必有两个数的和或差能被10整除。（提示：将余数$r$和$10 - r$放入同一个盒子中。）
:::

::: exercise exr:pig-triangle-points {level=2}
1. 将5个点放入一个边长为1的等边三角形内。证明其中有两个点之间的距离不超过$1/2$。
2. 一般地，证明在三角形内的$n^2 + 1$个点中，必有两个点之间的距离不超过$1/n$。
3. 5 是能迫使至少有一对点距离不超过$1/2$的最少点数吗？（提示：观察三个顶点和中心。）
:::

::: exercise exr:pig-lattice-midpoint {level=2}
平面上的格点是指坐标均为整数的点。

1. 证明：任意5个格点中，必有两个点的中点也是格点。
2. 给出4个格点，使得其中任意两个点的中点都不是格点。
3. 空间中至少需要多少个格点，才能保证存在这样的一对点？
:::

::: exercise exr:pig-decimal-period {level=2}
设$0 < a < b$为整数。用$a$除以$b$做长除法，依次得到余数$r_0 = a$和$r_{k+1}$，也就是$10 r_k$除以$b$的余数；同时得到$a/b = 0.d_1 d_2 d_3 \ldots$的数字$d_{k+1} = \lfloor 10 r_k / b \rfloor$。

1. 证明：如果没有余数为 0，那么$r_0, \dots, r_{b-1}$中有两个相等。
2. 由此推出：$a/b$的十进制展开要么终止，要么从某一位起重复一个至多含$b - 1$位数字的数块。
3. 找出$1/7$和$1/13$的循环节。证明在$b = 7$时达到上界$b - 1$。
:::

::: exercise exr:pig-rational-dirichlet {level=2}
设$\alpha = a/b$为有理数，且满足$b \ge 1$。

1. 证明：对分数$p/q \ne a/b$，若$q \ge 1$，则$\lvert \alpha - p/q \rvert \ge 1/(bq)$。
2. 由此推出：只有有限多个最简分数$p/q$满足$\lvert \alpha - p/q \rvert < 1/q^2$。
3. 利用第2部分和@cor:pig-dirichlet-infinite，证明：实数$\alpha$是无理数，当且仅当有无穷多个有理数$p/q$满足$\lvert \alpha - p/q \rvert < 1/q^2$。
:::

::: exercise exr:pig-patience-code {level=2 compute=true}
为@alg:patience-sorting编写程序，如同`Patience`在`examples/D1/lis`中所做的那样。

1. 对$1, \dots, 7$的所有排列以及随机序列，用Seidenberg标签的$O(N^2)$规则来检验它。
2. 修改一处比较，使程序在数列有重复项时找出一个最长的不递减子序列。
3. 在$10^6$个数的随机排列上计算时间。将所得长度与$2\sqrt{10^6} = 2000$比较。
:::

::: exercise exr:pig-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，`Fintype.exists_ne_map_eq_of_card_lt`说明：对于满足`Fintype.card β < Fintype.card α`的`f : α → β`，存在满足`f x = f y`的`x ≠ y`。定理`Fintype.card_le_of_injective`说明，单射`f`具有`Fintype.card α ≤ Fintype.card β`。定理`Finite.exists_infinite_fiber`说明，从无限类型到有限类型的映射有一个无限纤维。

1. 在 Lean 中陈述并证明：对每个`f : Fin 13 → Fin 12`，都存在满足`f a = f b`的`a ≠ b`。也就是说，13个人中，有两人出生在同一个月份。
2. 陈述并证明：没有`f : Fin (n + 1) → Fin n`是单射。
3. 陈述并证明：对每个`f : ℕ → Fin 10`，都有某个纤维`f ⁻¹' {d}`是无限的，正如第6节中$\pi$的各位数字那样。
:::

::: lean exr:pig-lean
:::

::: exercise exr:pig-erdos-szekeres-full {level=3 source=erdos1935}
1. 设$a_1, \dots, a_N$为实数，不必互不相同，且满足$N = rs + 1$。证明：存在长度为$r + 1$的不减子序列，或长度为$s + 1$的严格递减子序列。
2. 设$a_1, \dots, a_{rs}$为互不相同的数，它没有长度为$r + 1$的递增子序列，也没有长度为$s + 1$的递减子序列。证明：每一对满足$1 \le u \le r$和$1 \le d \le s$的$(u, d)$恰好是一个位置的标签。
3. 证明：由101个不同数构成的序列中，有一个长度为11的单调子序列。举出一个由100个不同数构成的序列，它没有长度为11的单调子序列。
4. 在平面上取$rs + 1$个点，任意两点的$x$坐标不同，$y$坐标也不同。证明：其中有$r + 1$个点位于某个递增函数的图像上，或有$s + 1$个点位于某个递减函数的图像上。
:::

::: exercise exr:pig-dirichlet-full {level=3 source=hardy2008}
1. 证明：若$\alpha$是无理数，则@thm:dirichlet-approximation中的不等式是严格的：$\lvert q\alpha - p \rvert < 1/(n + 1)$。
2. 证明：上界$1/(n + 1)$不能再改进：当$\alpha = 1/(n + 1)$时，对任意满足$1 \le q \le n$的$q$和任意整数$p$，都有$\lvert q\alpha - p \rvert \ge 1/(n + 1)$。
3. 设$\alpha$和$\beta$为实数，且$n \ge 1$。证明：存在满足$1 \le q \le n^2$的整数$q$，以及满足$\lvert q\alpha - p \rvert < 1/n$和$\lvert q\beta - p' \rvert < 1/n$的整数$p$和$p'$。（提示：使用单位正方形中的点$(k\alpha - \lfloor k\alpha \rfloor, k\beta - \lfloor k\beta \rfloor)$，如@ex:pig-square-points中那样。）
:::

::: exercise exr:pig-random-lis {level=4 source=vershik1977}
设$\pi$是$1, \dots, n$的随机排列，所有$n!$个排列等可能。设$L_n$为$\pi$的最长递增子序列的长度，$D_n$为最长递减子序列的长度。使用计数的期望$\mathbb{E}$，如P1概率卷所述：若干个计数之和的平均值，等于它们各自平均值的和。

1. 设$X_k$为长度为$k$的递增子序列的个数。证明$\mathbb{E} X_k = \binom{n}{k}/k!$。
2. 证明$\Pr(L_n \ge k) \le \mathbb{E} X_k \le (e^2 n / k^2)^k$。（提示：$\binom{n}{k} \le n^k/k!$；又因为$k^k/k!$是$e^k$的级数中的一项，所以$k! \ge (k/e)^k$。）由此推出：对每个$\varepsilon > 0$，当$n$充分大时，都有$\mathbb{E} L_n \le (1 + \varepsilon) e \sqrt{n}$。
3. 证明$L_n$与$D_n$同分布，并由@thm:erdos-szekeres推出$L_n D_n \ge n$。由此推出$\mathbb{E} L_n \ge \sqrt{n}$。
4. 运行`MeanLongest`处理`examples/D1/lis`，或你按@exr:pig-patience-code编写的程序，取$n = 10^2, 10^3, 10^4, 10^5$，并将$\mathbb{E} L_n / \sqrt{n}$与Logan、Shepp、Vershik和Kerov的极限2比较。
:::

## 讨论

- 鸽笼原理证明了城市中有两个人头发根数相同，但指不出是哪两个人。一个什么也不指出的证明，算完整的证明吗？与第4节中给出算法的证明作比较。
- 本章每次应用原理，难的一步都是选盒子：余数、奇数部分、小正方形、配对标签、牌堆。选两个应用，讨论人们可能怎样找到这些盒子。
- 耐心排序既是一种纸牌游戏，也是解决该问题的最快算法之一。讨论其他隐藏着算法的游戏或谜题。
- @fig:monotone-subsequence和@exr:pig-random-lis表明，典型排列的单调子序列远长于最坏情况下的。最坏情况什么时候重要，典型情况什么时候重要？
- 无限鸽笼原理说明，在$\pi$中有某个数字出现无穷多次，但没人知道是哪一个。讨论关于$\pi$的数字，我们知道什么、不知道什么。
