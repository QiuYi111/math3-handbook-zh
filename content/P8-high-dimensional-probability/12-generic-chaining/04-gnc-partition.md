---
title: 切割一个集合
---

本节中，$T$是带有距离$d$、且直径$\Delta = \Delta(T)$有限的集合；$F$是满足增长条件的泛函，其常数为$c_0$和$r$。我们来构造一些划分，使@eq:gnc-partitions的和不超过$F(T) + \Delta$的某常数倍。这里不涉及随机变量。

分三步进行。

1. 切割一次。从集合$A$中取出$2^{2^n} - 1$个半径为$a$的球，每次取中心附近$F$最大的那个。此时由增长条件可知，在其余部分的每个点附近，$F$都小于$F(A)$，差为$a 2^{n/2}$的量级。
2. *所有切割。* 在每一层，都用这种方法切割每一块。球内的一点会落入一个小得多的部分。对于其余部分中的点，$F$已经减小。
3. 沿一个分支。沿着包含点$t$的那些部分往下走。直径的总和由几何级数控制，或者由$F$的下降来控制。

## 一刀

::: lemma lem:gnc-cut (贪心切割) {lean="none: a step of thm:gnc-partition"}
设$F(T) < \infty$，设$A \subseteq T$非空，$a > 0$、$n \ge 0$、$N = 2^{2^n}$。则$A$是不超过$N$个互不相交的非空集合的并，这些集合属于下面两类。

1. 至多$N - 1$个*块*。每一块都包含在一个半径为$a$的开球内，且球心在该块中。
2. 可能另有一个*剩余部分*$D$。对每个$t \in D$，
$$ F\big( D \cap B(t, a/r) \big) \le F(A) - \tfrac12 c_0 \, a \, 2^{n/2} . $$ {#eq:gnc-cut}
:::

::: proof
设$D_0 = A$和$\eta = \frac12 c_0 a 2^{n/2}$。若$D_{l-1} \ne \emptyset$和$l \le N - 1$，选择$t_l \in D_{l-1}$与
$$ F\big( D_{l-1} \cap B(t_l, a/r) \big) \ge \sup_{t \in D_{l-1}} F\big( D_{l-1} \cap B(t, a/r) \big) - \eta . $$ {#eq:gnc-greedy}
这是可能的，因为上确界不超过$F(A) \le F(T) < \infty$。集合$D_{l-1} \cap B(t_l, a)$是一个块，且$D_l = D_{l-1} \setminus B(t_l, a)$。若某个$D_l$是空集，则没有剩余部分。否则剩余部分是$D = D_{N-1}$。

设$t \in D$，并令$t_N = t$。每个$t_m$都不在它前面那些点的球内，因此对$l < m \le N$有$d(t_l, t_m) \ge a$成立。对$l < N$和$H_N = D \cap B(t, a/r)$，令$H_l = D_{l-1} \cap B(t_l, a/r)$。由于$t \in D \subseteq D_{l-1}$，选择@eq:gnc-greedy可得到$F(H_l) \ge F( D_{l-1} \cap B(t, a/r) ) - \eta \ge F(H_N) - \eta$。所有$H_l$都在$A$中。由@eq:gnc-growth-condition得$F(A) \ge 2 \eta + \min_l F(H_l) \ge \eta + F(H_N)$，这正是@eq:gnc-cut。
:::

@fig:gnc-cut展示了这样一种切割。剩余部分可能很大，而@eq:gnc-cut只涉及其中的小球。所以收益要到两个尺度之后才看得出来。

::: figure fig:gnc-cut {fig=p8-gnc-cut width=0.72}
$A$中有$900$个点，位于平面上，$N = 4$。图为该集合的一次贪心切割。块 1、2、3 分别是半径为$a$的圆内的点，且这些点不在更早的圆内。圆外的点构成剩余部分，其中$14$个点在图上看不到。关于圆心的选取，$F(H)$是$H$中点的个数；图只展示了切割的形式。
:::

## 划分

::: theorem thm:gnc-partition (由增长条件得到的划分) {lean="none: a tie is possible later; the statement has no probability in it"}
设$\Delta(T) < \infty$，并设$F$以常数$c_0$和$r$满足增长条件，且$F(T) < \infty$。则$T$有一个可容许的划分序列，满足
$$ \sup_{t \in T} \sum_{n=0}^\infty 2^{n/2} \Delta(A_n(t)) \le \frac{120 \, r}{c_0} F(T) + 6 \, \Delta(T) . $$ {#eq:gnc-partition}
:::

::: proof
若$\Delta = 0$，则对所有$n$取$\mathcal{A}_n = \{T\}$。设$\Delta > 0$和$s = 2r \ge 4$。

*构造。* 每个部分得到指标$k \in \{0, 1, 2, \ldots\}$，并且
$$ \text{a part with the index } k \ge 1 \text{ lies in an open ball of radius } \tfrac12 \Delta s^{-k} . $$ {#eq:gnc-index}
所以它的直径至多为$\Delta s^{-k}$，这对$k = 0$也成立。令$\mathcal{A}_0 = \{T\}$，其中$T$的指标为$0$。给定$\mathcal{A}_n$，用@lem:gnc-cut切割每个指标为$k$的部分$A$，其中$a = \frac12 \Delta s^{-k-1}$，$N = 2^{2^n}$。切出的块得到指标$k + 1$，剩余部分保持指标$k$。所有这些集合构成$\mathcal{A}_{n+1}$。于是@eq:gnc-index再次成立，并且$\lvert \mathcal{A}_{n+1} \rvert \le 2^{2^n} \cdot 2^{2^n} = 2^{2^{n+1}}$。

*分支上的段。* 固定$t \in T$，并记$A_n = A_n(t)$。从一个层级到下一个层级，$A_n$的指标保持不变或增加$1$。设$n_k, n_k + 1, \ldots, m_k$是指标为$k$的那些层级。我们称它们为第$k$段。于是$n_0 = 0$，$n_{k+1} = m_k + 1$。若$n_k < m_k$，则$A_{m_k}$是用参数$a = \frac12 \Delta s^{-k-1}$切割$A_{m_k - 1}$时的剩余部分，而由@eq:gnc-cut得
$$ F\big( A_{m_k} \cap B(t, a/r) \big) \le F(A_{m_k - 1}) - \tfrac14 c_0 \, \Delta s^{-k-1} \, 2^{(m_k - 1)/2} . $$ {#eq:gnc-run}
一段不可能无限长。否则，把每个大的$m$换成$m_k$后，同一个不等式仍成立，于是对所有大的$m$都有$F(T) \ge \frac14 c_0 \Delta s^{-k-1} 2^{(m-1)/2}$。

令$b_k = \Delta s^{-k} \, 2^{m_k/2}$。第$k$段中的各层至多给总和贡献
$$ \Delta s^{-k} \sum_{n \le m_k} 2^{n/2} \le (2 + \sqrt2) \, b_k $$ {#eq:gnc-run-sum}
加到@eq:gnc-partition的和上。所以我们需要估计$\sum_k b_k$。

*长的段。* 设$n_k < m_k$。在@eq:gnc-run中，半径是$a/r = \frac{1}{2r} \Delta s^{-k-1} = \Delta s^{-k-2}$。部分$A_{n_{k+2}}$的指标为$k + 2$。由@eq:gnc-index，它的每个点到$t$的距离都小于$\Delta s^{-k-2}$。所以$A_{n_{k+2}} \subseteq A_{m_k} \cap B(t, a/r)$，并且
$$ F(A_{m_k - 1}) - F(A_{n_{k+2}}) \ge \frac{c_0}{4s} \, \Delta s^{-k} \, 2^{(m_k - 1)/2} = \frac{c_0}{8 \sqrt2 \, r} \, b_k . $$ {#eq:gnc-long}
设$k$和$k'$是奇偶性相同的两个长段，且$k < k'$。则$n_{k+2} \le n_{k'} \le m_{k'} - 1$。因此，对同一奇偶性的长段，从$m_k - 1$到$n_{k+2}$的区间互不重叠。由于$F(A_n)$在$n$中递减，且至少为$0$，所以对每种奇偶性，@eq:gnc-long的左端之和至多为$F(T)$。因此，长段的个数$b_k$之和至多为$16 \sqrt2 \, r F(T)/c_0$。

*短的段。* 设$n_k = m_k$。若$k = 0$，则$b_0 = \Delta$。若$k \ge 1$，则$m_k = m_{k-1} + 1$，所以$b_k = \frac{\sqrt2}{s} b_{k-1} \le \frac{\sqrt2}{4} b_{k-1}$。

*求和。* 对每个$M$，
$$ \sum_{k \le M} b_k \le \frac{16 \sqrt2 \, r}{c_0} F(T) + \Delta + \frac{\sqrt2}{4} \sum_{k \le M} b_k . $$
求和，令 $M \to \infty$ 乘以 $2 + \sqrt2$ 再乘以 @eq:gnc-run-sum。$r F(T)/c_0$ 的因子是 $(2 + \sqrt2) \, 16 \sqrt2 / (1 - \sqrt2/4) < 120$，$\Delta$ 的因子是 $(2 + \sqrt2)/(1 - \sqrt2/4) < 6$。
:::

@fig:gnc-tree展示了一条分支。在短期内，直径的减小速度快于重量$2^{n/2}$的增加。在长期中，重量在固定直径下增加，而$F$需承担最后一项费用。

::: figure fig:gnc-tree {fig=p8-gnc-tree width=0.95}
分拆树的前五个层级。每个带有下方线条的节点中，最右边的一条线指向其余部分；其他线条指向分拆的组成部分，仅部分分拆被展示。一条单点分支$t$以彩色显示，节点上的数字为其索引。该分支包含运行$0$（第$0$层至第$2$层）、$1$（第$3$层）以及$2$（从第$4$层开始）。
:::

::: check chk:gnc-partition
1. 为什么贪心选择首先取$F$的最大值？对于任何选择$t_l$，证明为何失效？
2. 设$T$为有限值。当$n$较大时，各个部分的形态如何？为何@eq:gnc-partition中的和为有限值？
:::
