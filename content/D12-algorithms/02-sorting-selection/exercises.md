---
title: 练习
---

::: exercise exr:srt-heapsort-hand {level=1}
对数组$6, 14, 3, 25, 9, 18, 21, 7, 2$执行堆排序（@alg:srt-heapsort）。写出建堆完成后得到的堆，以及每次移除最大元素后数组的变化，并统计比较次数。
:::

::: exercise exr:srt-partition-hand {level=1}
将 $7, 15, 4, 11, 2, 13, 9, 10$ 分成 @alg:srt-partition，然后以每部分的最后一个关键字作为枢轴完成快速排序。统计比较次数。
:::

::: exercise exr:srt-count-inversions {level=1}
列出$4, 7, 2, 9, 1, 5$的逆序对，并验证插入排序的移动次数正是这个数。然后证明：一个排列和它的逆排列的逆序数相同。
:::

::: exercise exr:srt-stability {level=1}
插入排序、归并排序、堆排序、快速排序和计数排序中，哪些是稳定的？对每个不稳定的算法，给出一个含两个相等键的输入，使它们的顺序被改变。
:::

::: exercise exr:srt-inversions-repeated {level=2}
设$a_1, \dots, a_n$独立且在$\{1, \dots, k\}$上均匀分布。证明$\mathbb{E}[\operatorname{inv}(a)] = n(n-1)(k-1)/(4k)$。
:::

::: exercise exr:srt-heap-size {level=2}
证明高度为$h$的堆包含的键数在$2^h$和$2^{h+1} - 1$之间，因此含有$n$个键的堆的高度为$\lfloor \log_2 n \rfloor$。
:::

::: exercise exr:srt-sorted-input {level=2}
1. 证明：当以最后一个键作为枢轴的快速排序在已排序输入上进行时，会进行$n(n-1)/2$次比较。
2. 证明：当所有键都相等时，随机快速排序进行$n(n-1)/2$次比较。三路分区如何解决这个问题？
3. 证明：当键互不相同时，随机快速排序的平均比较次数与输入无关。
:::

::: exercise exr:srt-min-max {level=2}
证明@prop:srt-min-max的配对方法对每个$n \ge 2$恰好进行$\lceil 3n/2 \rceil - 2$次比较。
:::

::: exercise exr:srt-groups {level=2}
分别用每组3个和每组7个重新证明@thm:srt-linear-select。说明归纳对每组3个不成立，而对每组7个成立。
:::

::: exercise exr:srt-quicksort-recurrence {level=3}
设$C(n)$为随机快速排序对$n$个不同关键字进行比较的平均次数。证明$C(n) = n - 1 + \frac2n \sum_{k=0}^{n-1} C(k)$。解这个递推式，从而再次证明@thm:srt-quicksort-expected。（将关于$n$和$n - 1$的等式分别乘以$n$和$n - 1$后相减。）
:::

::: exercise exr:srt-randomized-lower {level=3}
一个随机比较排序使用随机位来选择其比较操作。证明对于某些包含$n$个不同关键字的输入，其期望的比较次数至少为$\log_2 n!$。（固定随机位并使用@thm:srt-average-lower-bound。）
:::

::: exercise exr:srt-merge-unequal {level=3}
证明每一种合并长度为$m$和$n$的已排序列表的比较方法，在最坏情况下至少需要$\lceil \log_2 \binom{m+n}{m} \rceil$次比较。证明二分搜索在$m = 1$时达到此下限。将该下限与@prop:srt-merge-lower-bound在$m = n$中的值进行比较。
:::

::: exercise exr:srt-quickselect-4n {level=3}
设$T(n)$为算法@alg:srt-randomized-select在$n$个关键字上所有输入和排名下的最大平均比较次数。证明$T(n) \le n - 1 + \frac2n \sum_{k = \lfloor n/2 \rfloor}^{n-1} T(k)$，并由归纳法推导出$T(n) \le 4n$。
:::

::: exercise exr:srt-k-way-merge {level=3}
给出一个算法，用装有$k$个键的堆，在$O(n \log k)$步内合并$k$个已排序的列表，这些列表共有$n$个键。用它说明：每一步分成$k$部分的归并排序仍然只进行$O(n \log n)$次比较。
:::

::: exercise exr:srt-find {level=4 source=hoare1961}
Hoare的算法65：查找@hoare1961，它用两个相互靠近的索引进行分区，并且只保留包含目标秩的那一部分。用Go编写它，写出其循环的不变量，并在随机输入上把它的比较次数与@alg:srt-randomized-select比较。
:::

::: exercise exr:srt-group-size {level=4 source=blum1973}
对$\alpha + \beta < 1$，证明$T(n) = an/(1 - \alpha - \beta)$解出$T(n) = T(\alpha n) + T(\beta n) + an$。用大小为$g = 2r + 1$的组，用插入排序排好各组，并忽略取整。求出每个$g$对应的线性界的常数，以及最优的$g$。然后与@blum1973中给出的界$5.4305n$比较。
:::

::: exercise exr:srt-floyd-heights {level=4 source=floyd1964}
Floyd的树排序3@floyd1964按@prop:srt-build-heap的方式建堆。证明含有$n$个键的堆中，各节点的高度之和为$n - \nu(n)$，其中$\nu(n)$是$n$的二进制表示中1的个数。因此，建堆至多进行$2(n - \nu(n))$次比较。
:::

::: exercise exr:srt-quicksort-exact {level=2 compute=true}
用@exr:srt-quicksort-recurrence的递推式和精确分数，计算$C(n)$在$n \le 20$时的精确平均值，并与$2(n+1)H_n - 4n$比较。然后对$n = 20$，在1000次运行中测量例子examples/D12/sorting中`Quicksort`的平均值。
:::
