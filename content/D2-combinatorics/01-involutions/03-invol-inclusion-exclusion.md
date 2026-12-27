---
title: 容斥原理作为一种对合运算
---

D1通过计数每个元素被公式算了多少次来证明容斥原理，二项式定理完成了抵消（@thm:inclusion-exclusion）。在证明末尾，D1指出集合配对可以代替二项式定理。本节把这个注记变成一个带符号集合上的符号反转对合。同一个对合进而用来计数错排和满射，并证明二项式反演背后的恒等式。

## 一个用于整个公式的符号集合

设$U$为有限集，设$A_1, \dots, A_n \subseteq U$，其中$A_J = \bigcap_{i \in J} A_i$和$A_\varnothing = U$如D1所述。对于$x \in U$，设$P(x) = \{ i : x \in A_i \}$为$x$的性质集合。

::: proposition prop:invol-inclusion-exclusion (通过一个对合的包含与排除) {lean="none: this library has only the value of the signed sum, not the involution"}
设$\Omega$为满足$x \in U$和$T \subseteq P(x)$、符号为$(-1)^{\lvert T \rvert}$的数对$(x, T)$的集合。映射
$$ \iota(x, T) = \begin{cases} (x, T \triangle \{\min P(x)\}) & \text{if } P(x) \neq \varnothing , \\ (x, T) & \text{if } P(x) = \varnothing \end{cases} $$
是$\Omega$上的符号反转对合。它的不动点是满足$(x, \varnothing)$、其中$x$不在任何$A_i$中的数对，并且
$$ \Bigl\lvert U \setminus \bigcup_{i=1}^n A_i \Bigr\rvert = \sum_{J \subseteq [n]} (-1)^{\lvert J \rvert} \lvert A_J \rvert . $$
:::

::: proof
数对$(x, T)$属于$\Omega$当且仅当$x \in A_T$。因此对每个$J \subseteq [n]$，满足$T = J$的数对就是$A_J$的元素，$\Omega$的带符号和等于右边。该映射保持$x$，因此也保持$P(x)$及其最小元素$i_0$。集合$T \triangle \{i_0\}$仍然是$P(x)$的子集。对$i_0$翻转两次会得到$T$，所以$\iota$是对合，并且在不动点之外把$\lvert T \rvert$改变1。若$P(x) \neq \varnothing$，则$(x, T)$不是不动点。若$P(x) = \varnothing$，则$T = \varnothing$是唯一的选择。因此不动点是满足$(x, \varnothing)$且$P(x) = \varnothing$的数对，全为正，而@thm:invol-signed-sum给出该公式。
:::

证明使用了@sec:invol-signed-sets的模式。元素$x$确定一个位置，即它的最小性质，而对合在该位置改变$T$。改变$T$不会移动这个位置，因为位置只取决于$x$。@fig:invol-toggle展示了三个元素的数对。

::: figure fig:invol-toggle {fig=d2-invol-toggle width=0.95}
数对$(x, T)$针对一个元素$x$，画成按包含关系排列的$T$的子集$P(x)$。左：$x$没有性质，$(x, \varnothing)$是不动点。中：$P(x) = \{2, 3\}$，对2的切换沿彩色边把四个集合两两配对。右：$P(x) = \{1, 2, 3\}$，对1的切换沿立方体的四条彩色边把八个集合两两配对。
:::

把此证明与D1的证明相比较。D1先对$x$求和，并计算每个内和$\sum_{T \subseteq P(x)} (-1)^{\lvert T \rvert} = (1 - 1)^{\lvert P(x) \rvert}$。对合同时作用在整个$\Omega$上，不需要计算。它还自动给出加权形式。给每个$x$赋权重$w(x)$，给每个数对$(x, T)$赋权重$w(x)$。对合保持$x$，因此保持权重，并且
$$ \sum_{x \in U,\ P(x) = \varnothing} y^{w(x)} = \sum_{J \subseteq [n]} (-1)^{\lvert J \rvert} \sum_{x \in A_J} y^{w(x)} . $$ {#eq:invol-weighted-ie}

## 再谈错排与满射

在大多数情况下，元素$x$本身是结构，而$T$是结构不良的标记位置集合。$[n]$的一个错位排列是一个没有不动点的排列。其数量$D_n$由@eq:ie-derangements给出。

::: proposition prop:invol-derangement-involution (通过一个对合的错排) {lean="none: this library has only the formula for the number of derangements, not the involution"}
设$\Omega_n$为满足$(\sigma, T)$的数对集合，其中$\sigma$是$[n]$的一个排列，$T$是$\sigma$的不动点集，符号为$(-1)^{\lvert T \rvert}$。翻转$\sigma$在$T$中的最小不动点是一个符号反转对合，它的不动点是满足$(\sigma, \varnothing)$、其中$\sigma$为错排的数对。所以
$$ D_n = \sum_{k=0}^{n} (-1)^k \binom{n}{k} (n - k)! . $$
:::

::: proof
这就是@prop:invol-inclusion-exclusion，其中$U$是$[n]$的排列，$A_i$是固定$i$的排列。计数满足$\lvert T \rvert = k$的数对：用$\binom{n}{k}$种方式选集合$T$，再选一个固定$T$中每个点的排列，即其余$n - k$个点的排列。
:::

对于$n = 3$，带符号的和是$6 - 3 \cdot 2 + 3 \cdot 1 - 1 = 2$，两个错排是$231$和$312$。在$\Omega_3$的16个数对中，对合把其中14个配成七对。例如，恒等排列的不动点是$1, 2, 3$，对合把$(123, T)$与$(123, T \triangle \{1\})$配对，对每个$T$都如此。

满射的情况相同。设$\Omega$为满足$(f, T)$的数对集合，其中$f: [n] \to [k]$是一个映射，$T$是$f$遗漏的值的集合。翻转最小的遗漏值是一个符号反转对合，其不动点正是满射。满足$\lvert T \rvert = j$的数对有$\binom{k}{j}(k - j)^n$个，由此得到@eq:ie-surjections。

## 二项式反演的原理

一个单个的对合也可以证明矩阵恒等式。

::: example
对于$0 \le m \le n$，
$$ \sum_{k=m}^{n} (-1)^{k - m} \binom{n}{k} \binom{k}{m} = [m = n] , $$ {#eq:invol-binomial-inverse}
其中$[m = n]$在$m = n$时取1，否则取0。左边是满足$M \subseteq K \subseteq [n]$和$\lvert M \rvert = m$的数对$(K, M)$的带符号和，符号为$(-1)^{\lvert K \rvert - m}$。若$M \neq [n]$，令$i$为$[n] \setminus M$的最小元素，并翻转$K$中的$i$。集合$M$不变，所以$i$不变，而符号被反转。唯一可能的不动点是$K = M = [n]$，它恰好当$m = n$时存在。
:::

用矩阵形式来说，@eq:invol-binomial-inverse说明：行和列都对应$0, 1, \dots, N$的下三角矩阵$\bigl(\binom{n}{k}\bigr)$和$\bigl((-1)^{n-k}\binom{n}{k}\bigr)$互为逆矩阵。因此，如果对所有$n$都有$b_n = \sum_k \binom{n}{k} a_k$，那么$a_n = \sum_k (-1)^{n-k} \binom{n}{k} b_k$。这就是[二项式反演]{.idx}。例如，$n! = \sum_k \binom{n}{k} D_k$，因为一个排列可以看作在固定点处不变，在其余位置错排。二项式反演可以把它重新变成@prop:invol-derangement-involution的公式。第9章把这种反演从$[n]$的子集推广到任意有限偏序集。

::: check chk:invol-inclusion-exclusion
1. 列出$(\sigma, T)$与$\Omega_3$的配对，以及$\sigma = 132$，并在@prop:invol-derangement-involution的反自同构作用下，找出每一对的对应伙伴。
2. 通过计算和，检查@eq:invol-binomial-inverse对$n = 3$和$m = 1$是否成立。
:::
