---
title: 本章小结
---

- 将$[n]$分成$k$个块，相当于将$[n]$划分为$k$个非空集合，且集合无顺序（@def:set-partition）。这样的划分数目是第二类斯特林数$S(n, k)$（@def:stirling-second），且等于$S(n, k) = k \, S(n - 1, k) + S(n - 1, k - 1)$（@thm:stirling-second-recurrence）。从$[n]$到$[k]$的满射函数共有$k! \, S(n, k)$个。
- 这些数将幂转换为下降阶乘：$x^n = \sum_k S(n, k) \, x^{\underline{k}}$（@prop:powers-by-falling-factorials）。利用斜线法则可得幂的和。
- 贝尔数$B_n$计算$[n]$的所有划分，因此也计算$[n]$上的所有等价关系（@def:bell-number）。它满足$B_{n+1} = \sum_k \binom{n}{k} B_k$（@prop:ptn-bell-recurrence），贝尔三角形仅通过加法计算它（@prop:ptn-bell-triangle）。
- 每个有限集合的排列会将该集合划分为循环，且其循环分解在循环的顺序及其旋转方面是唯一的（@def:cycle-decomposition，@thm:cycle-decomposition-unique）。循环的长度构成循环类型，是$n$的一个整数分拆。
- 第一类斯特林数$c(n, k)$计算$[n]$的排列中包含$k$个循环（@def:stirling-first）。它满足$c(n, k) = (n - 1) \, c(n - 1, k) + c(n - 1, k - 1)$（@thm:stirling-first-recurrence），且各行之和为$n!$。
- 上升阶乘 $x^{\overline{n}} = x (x + 1) \cdots (x + n - 1)$（@def:rising-factorial）展开为 $\sum_k c(n, k) \, x^k$（@prop:ptn-rising-expansion）。带符号的两种斯特林数互为逆数（@rem:ptn-two-kinds）。
- 将$n$分成恰好$k$部分的分法有$p_k(n)$种，其中$p_k(n) = p_{k-1}(n - 1) + p_k(n - k)$（@prop:ptn-parts-recurrence）。共轭分法$\lambda'$反映了Ferrers图（@def:conjugate-partition）。共轭是一种双射，它将部分的个数与最大部分的数值互换（@thm:conjugate-partition）。
- 有$k$个球和$n$个相同的盒子，分布情况为$S(k, n)$、$\sum_{j \le n} S(k, j)$、$p_n(k)$和$\sum_{j \le n} p_j(k)$（@prop:ptn-identical-boxes）。这些构成了十二种方式。将标号盒子的计数除以$n!$，仅当每种放置都来自$n!$个函数时才成立（@pit:ptn-divide）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $S(n, k)$ | 第二类斯特林数，即把$n$元集划成$k$个块的划分数 | @sec:set-partitions |
| $B_n$ | 贝尔数，即$n$元集的划分数 | @sec:bell-numbers |
| $c(n, k)$ | $[n]$中恰有$k$个循环的排列数 | @sec:permutation-cycles |
| $x^{\overline{n}}$ | 上升阶乘，即从$x$到$x + n - 1$这$n$个因子的乘积，从$x + 1$起依次相乘 | @sec:permutation-cycles |
| $p_k(n)$ | 将$n$分成恰好$k$部分的分拆数 | @sec:partitions-by-parts |
| $\lambda'$ | 划分$\lambda$的共轭划分 | @sec:partitions-by-parts |
