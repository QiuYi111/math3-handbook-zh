---
title: 练习
---

::: exercise exr:ptn-small-stirling {level=1}
1. 把$[4]$分为 2 块和分为 3 块的划分列出来，用加竖线的词表示。与@fig:ptn-set-partitions比较。
2. 计算@fig:ptn-stirling-triangle的第8行，并验证其和为$B_8 = 4140$。
:::

::: exercise exr:ptn-small-bell {level=1}
1. 计算贝尔三角形的第7行，并读出$B_7$和$B_8$。
2. 由@eq:ptn-bell-rule和$B_0, \dots, B_5$计算$B_6$。
3. 一个五行诗有多少种押韵方案？其中恰好使用两个押韵的有多少种？
:::

::: exercise exr:ptn-cycle-notation {level=1}
1. 将排列$2\,3\,1\,5\,4$和$6\,5\,4\,3\,2\,1$用循环表示，并写成标准形式。
2. 将$[6]$的排列$(1\,5\,2)(3\,6)(4)$写成一个词。
3. 对于$\sigma$的@fig:ptn-cycles，将$\sigma^{-1}$和$\sigma^2$用文字表示，并以循环形式写出。
:::

::: exercise exr:ptn-conjugates {level=1}
1. 求$6 + 4 + 1$、$3 + 3 + 3$和$5 + 1 + 1 + 1 + 1$的共轭划分。
2. 找出 6 的所有自共轭划分，以及 9 的所有自共轭划分。
:::

::: exercise exr:ptn-falling-powers {level=2}
1. 使用@eq:ptn-powers，将$x^4$表示为下降阶乘之和。
2. 使用@thm:hockey-stick，把$\sum_{j=0}^{m-1} j^4$写成$m$的下降阶乘之和。在$m = 4$时检验结果。
3. 再用关于$n$的数学归纳法证明@eq:ptn-powers，从@eq:ptn-second-rule和$x \cdot x^{\underline{k}} = x^{\underline{k+1}} + k \, x^{\underline{k}}$出发。
:::

::: exercise exr:ptn-one-cycle {level=2}
1. 用两种方法证明：对$n \ge 1$，$c(n, 1) = (n - 1)!$成立。方法一用@eq:ptn-first-rule；方法二数出把长度为$n$的一个循环写成标准形式的方法数。
2. 通过计数证明$c(n, n - 1) = \binom{n}{2}$和$S(n, n - 1) = \binom{n}{2}$对于$n \ge 1$成立。
3. 证明 $c(n, n - 2) = 2\binom{n}{3} + 3\binom{n}{4}$ 对于 $n \ge 2$。
:::

::: exercise exr:ptn-second-column {level=2}
1. 利用@eq:ptn-second-rule，用数学归纳法证明$S(n, 2) = 2^{n-1} - 1$对$n \ge 1$成立。
2. 证明$c(n, 2) = (n - 1)! \bigl( 1 + \frac12 + \dots + \frac{1}{n-1} \bigr)$对于$n \ge 2$成立。将@eq:ptn-first-rule除以$(n - 1)!$。
3. 对照$n = 5$时的表格验证两个公式。
:::

::: exercise exr:ptn-parts-small {level=2}
1. 证明：当$n \ge 2$时$p_{n-1}(n) = 1$成立，当$n \ge 4$时$p_{n-2}(n) = 2$成立。
2. 证明当$n \ge 2m$时$p_{n-m}(n) = p(m)$成立。从图的每一行中去掉一个格子。
3. 使用@eq:ptn-parts-rule计算当$n \le 12$时的$p_3(n)$，并与最接近$n^2/12$的整数比较。
:::

::: exercise exr:ptn-no-singletons {level=2}
设$N_n$为$[n]$的不含单元素块的划分个数，并规定$N_0 = 1$。

1. 通过列出块的大小，计算当$n \le 5$时的$N_n$。一首诗有五行，每行至少与另一行押韵。它可能有多少种押韵方案？
2. 证明$B_n = \sum_{j=0}^{n} \binom{n}{j} N_{n-j}$。先选出单元素块。
:::

::: exercise exr:ptn-compute {level=2 compute=true}
使用包`examples/D1/stirling`，或自己编写使用大整数的程序。

1. 打印$n \le 10$时$S(n, k)$和$c(n, k)$的三角形。检查各行的和是否为$B_n$和$n!$。
2. 求满足$B_n \ge 2^{64}$的最小$n$，以及满足$c(n, 2) \ge 2^{64}$的最小$n$。
3. 对$n \le 100$，计算$B_n$模 2 和模 3 的结果。求出每个序列的最小周期。
:::

::: exercise exr:ptn-lean {level=2 lean=true}
在 Mathlib 中，有限类型`α`上的排列是`σ : Equiv.Perm α`，而`σ.cycleType : Multiset ℕ`是`σ`中长度至少为 2 的循环的长度组成的多重集。Mathlib 不计不动点。数$S(n, k)$和$c(n, k)$分别是`Nat.stirlingSecond n k`和`Nat.stirlingFirst n k`。

1. 定理`Equiv.Perm.card_fixedPoints`说明`Fintype.card (Function.fixedPoints σ) = Fintype.card α - σ.cycleType.sum`。解释如何从`σ.cycleType`和`Fintype.card α`得到本章的循环类型。对@fig:ptn-cycles中的$\sigma$也这样做。
2. 用`Equiv.Perm.cycleType_one`证明`(1 : Equiv.Perm (Fin 5)).cycleType = 0`，并说明其含义。
3. 用`Nat.stirlingSecond_succ_succ`在Lean中陈述@thm:stirling-second-recurrence，并证明`Nat.stirlingSecond 6 3 = 90`和`Nat.stirlingFirst 5 2 = 50`。
4. 定理`Equiv.Perm.isConj_iff_cycleType_eq`说明$\sigma$和$\tau$具有相同的循环类型，当且仅当存在排列$\pi$使$\tau = \pi \sigma \pi^{-1}$成立。在纸上证明一个方向：若$\tau = \pi \sigma \pi^{-1}$，且$(a_1 \; \cdots \; a_\ell)$是$\sigma$的一个循环，则$(\pi(a_1) \; \cdots \; \pi(a_\ell))$是$\tau$的一个循环。
:::

::: lean exr:ptn-lean
:::

::: exercise exr:ptn-stirling-binomial {level=3}
1. 证明$S(n + 1, k + 1) = \sum_{j=0}^{n} \binom{n}{j} S(j, k)$的方法是计数。考察$n + 1$所在的块。
2. 同理证明$c(n + 1, k + 1) = \sum_{j=0}^{n} \binom{n}{j} (n - j)! \, c(j, k)$。
3. 将第一个恒等式在 $k$ 上求和，并与 @eq:ptn-bell-rule 比较。
:::

::: exercise exr:ptn-at-most {level=3}
1. 在$n$的恰好分成$k$部分的划分与$n - k$的至多分成$k$部分的划分之间给出双射。
2. 从这个双射、@thm:conjugate-partition的第3部分以及@eq:gf-partitions-at-most再次推导出@eq:ptn-parts-series。
3. 证明：$n$分成$k$个不同部分的划分与$n - \binom{k}{2}$分成$k$个部分的划分一样多。
:::

::: exercise exr:ptn-self-conjugate {level=3}
证明：$n$的自共轭划分与$n$分成互不相同的奇数部分的划分一样多。使用@ex:ptn-self-conjugate中的勾（hook）：对称图中单元格$(i, i)$的勾，由满足$j \ge i$的单元格$(i, j)$和满足$j \ge i$的单元格$(j, i)$组成。对$n = 8$和$n = 12$检验结果。
:::

::: exercise exr:ptn-cycle-types {level=3}
设$m_1, m_2, \dots, m_n \ge 0$，且满足$\sum_i i \, m_i = n$。

1. 证明：$[n]$的排列中，对每个$i$，长度为$i$的循环有$m_i$个。
$$ \frac{n!}{\prod_{i} i^{m_i} \, m_i!} . $$
以固定模式的括号写出循环，并填入一个长度为$n$的词。
2. 列出 $n = 4$ 的五种循环类型，统计每种类型的个数，并验证总数是否等于 $4! = 24$。
3. 错排（@def:derangement）是满足$m_1 = 0$的排列。把第1部分中这些类型在$n = 4$时的计数相加，并验证总和为$D_4 = 9$。
:::

::: exercise exr:ptn-dobinski {level=4 source=dobinski1877}
本题证明 G. Dobiński 的公式 [@dobinski1877]
$$ B_n = \frac{1}{e} \sum_{m \ge 0} \frac{m^n}{m!} . $$
它使用了 N1 微积分中的级数 $e = \sum_{m \ge 0} \frac{1}{m!}$，以及两个收敛级数可以逐项相加的事实。

1. 证明：对每个$k \ge 0$，$\sum_{m \ge 0} \frac{m^{\underline{k}}}{m!} = e$成立。
2. 将$x = m$代入@eq:ptn-powers，除以$m!$，并对$m$求和。证明结果为$e \sum_k S(n, k)$。
3. 用30项级数数值验证公式$n = 5$。
4. 证明 $B_n$ 是均值为 1 的泊松分布的 $n$ 阶矩 $\sum_m m^n \, \frac{e^{-1}}{m!}$。从公式中求出该分布的一阶和二阶矩。
:::

## 谈谈它

- $S(n, k)$、$c(n, k)$和$p_k(n)$的递推关系都出自同一个问题：最后一个元素，或最小的部分，会怎样？再找一个第四种计数，它也能用同样的问题来研究。
- $[n]$的一个集合划分有一个块大小列表，它是$n$的一个整数划分。$n$的哪些整数划分来自最多的集合划分？试试$n = 6$。
- @prop:powers-by-falling-factorials的证明只在正整数处检验了一个多项式恒等式。在数学中，还有哪些地方能从整数推出关于所有数的结论？
- 在十二种情形中，哪些格子有闭式公式，哪些只有递推关系或表格？这是否说明了问题本身的某些特点？
- 一家商店出售没有标签的盒子。为本章的四个格子各找一个日常问题。
