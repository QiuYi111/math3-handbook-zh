---
title: 子空间链与 q-计数
---

$[n]$的一个排列，就是把它的元素排成一个次序。一个排列$a_1 a_2 \cdots a_n$中，由前几个元素组成的子集$\varnothing \subset \{a_1\} \subset \{a_1, a_2\} \subset \dots \subset [n]$构成一条子集链，而且可以从这条链读出这个排列。本节用同样的方法数子空间链，并把本章的类比收进一本词典。

## 最长链

$\mathbb{F}_p^n$的子空间按包含关系排列，构成一个偏序。它的 [Hasse 图]{.idx} 中，每个维数占一行；当$U \subset V$且$\dim V = \dim U + 1$时，从$U$向上画一条边连到$V$。子空间的[极大链]{.idx}又叫完全[旗]{.idx}，它是一个序列
$$ \{\mathbf{0}\} = U_0 \subset U_1 \subset U_2 \subset \dots \subset U_n = \mathbb{F}_p^n \qquad \text{with } \dim U_i = i . $$
这是哈斯图从底部到顶部的一条路径。@fig:qan-chains画出了$\mathbb{F}_2^3$的哈斯图，中间两行是@fig:qan-fano的7条直线和7个平面。

::: figure fig:qan-chains {fig=d2-qan-chains width=1.0}
按包含关系排序的$\mathbb{F}_2^3$的子空间。第二行是各个非零向量张成的直线$\langle \mathbf{v} \rangle$，第三行是平面$\mathbf{a}^{\perp} = \{\mathbf{x} : a_1 x_1 + a_2 x_2 + a_3 x_3 = 0\}$。每条直线都在3个平面内。彩色路径是$7 \cdot 3 = 21$条极大链中的一条。
:::

$[n]$的子集有$n!$条极大链，每种顺序对应一条。对子空间来说，阶乘变成了$q$-阶乘。

::: theorem thm:qan-maximal-chains (子空间的最大链) {lean="none: rests on thm:qan-subspace-count"}
$\mathbb{F}_p^n$的子空间的极大链条数是$[n]_p!$。
:::

::: proof
$\mathbb{F}_p^n$的每个有序基$(\mathbf{v}_1, \dots, \mathbf{v}_n)$都给出极大链$U_i = \operatorname{span}(\mathbf{v}_1, \dots, \mathbf{v}_i)$。每条极大链都这样得到：对每个$i$，在$U_i$中选一个不在$U_{i-1}$里的$\mathbf{v}_i$。我们来数一数能产生给定链的有序基。向量$\mathbf{v}_i$必须在$U_i$中（其中有$p^i$个向量），而不能在$U_{i-1}$中（其中只有$p^{i-1}$个）。只要这样选，就都能得到这条链，所以每条链由
$$ \prod_{i=1}^{n} (p^i - p^{i-1}) = p^{\binom{n}{2}} (p - 1)^n $$
个有序基。用有序基的总数@eq:qan-gl-order除以这个数。
:::

还可以沿链一步步往上数。先数$\mathbb{F}_p^n$的直线，有$[n]_p$种方式选$U_1$。选定$U_i$后，包含它的$i + 1$维子空间有$[n - i]_p$个（@exr:qan-containing-line要求你证明这一点）。所以链的条数是$[n]_p [n - 1]_p \cdots [1]_p$。对$\mathbb{F}_2^3$来说，三个因子分别是$7$、$3$和$1$，如@fig:qan-chains所示。

## q-多重组合数

多重组合数$\binom{n}{k_1, \dots, k_r}$统计的是含有$k_j$个字母$j$的词（@thm:multinomial-count）。下面给出它的$q$-类比。

::: definition def:qan-q-multinomial (q-多重组合数)
设$k_1, \dots, k_r \ge 0$的和为$n$。**q-多重组合数**是
$$ \binom{n}{k_1, \dots, k_r}_q = \frac{[n]_q!}{[k_1]_q! \, [k_2]_q! \cdots [k_r]_q!} . $$ {#eq:qan-q-multinomial}
:::

::: lean def:qan-q-multinomial
:::

当$r = 2$时，它就是高斯二项系数$\binom{n}{k_1}_q$。约去高斯二项系数乘积中的阶乘：
$$ \binom{n}{k_1, \dots, k_r}_q = \binom{k_1 + k_2}{k_2}_q \binom{k_1 + k_2 + k_3}{k_3}_q \cdots \binom{n}{k_r}_q . $$ {#eq:qan-multinomial-product}
所以$q$-多重组合数是一个具有非负整数系数的多项式，其在$q = 1$处的值是多重组合数。高斯二项式系数的两种含义得以延续。

::: proposition prop:qan-multinomial-meaning (q-多重组合数的两种含义) {lean="none: rests on the words and the subspace counts with flags"}
设$k_1, \dots, k_r \ge 0$的和为$n$。

1. 在所有$u$中，恰有$k_j$个字母$j$的词的集合$j$上，$\sum_u q^{\operatorname{inv}(u)} = \binom{n}{k_1, \dots, k_r}_q$。
2. 满足对每个$j$都有$\dim V_j - \dim V_{j-1} = k_j$的子空间链$\{\mathbf{0}\} = V_0 \subset V_1 \subset \dots \subset V_r = \mathbb{F}_p^n$，共有$\binom{n}{k_1, \dots, k_r}_p$条。
:::

::: proof
两部分的证明都对$r$用归纳法，$r = 1$时是$1 = 1$。对第 1 部分，在$u$中，把最大的字母$r$所在的位置标为 1，其余位置标为 0。这得到一个词$u' \in W(n, k_r)$。再从$u$中删去所有字母$r$，得到含有$k_j$个字母$j$的词$u''$，其中$j < r$。数对$(u', u'')$决定$u$。若$u$的一个逆序的两个字母都小于$r$，它就是$u''$的逆序。若逆序中有一个字母是$r$，它就是$r$出现在一个更小的字母之前，也就是$u'$的逆序。所以$\operatorname{inv}(u) = \operatorname{inv}(u') + \operatorname{inv}(u'')$，再由@thm:qan-inversions-of-words和归纳假设得到$\binom{n}{k_r}_q \binom{n - k_r}{k_1, \dots, k_{r-1}}_q$。这就是@eq:qan-multinomial-product。

第二部分，先选$V_{r-1}$。它是$n - k_r$维子空间，由@thm:qan-subspace-count可知有$\binom{n}{n - k_r}_p = \binom{n}{k_r}_p$种选法。剩下的链是$V_{r-1}$中的一条链，它有$n - k_r$个向量的基，所以等同于$\mathbb{F}_p^{n - k_r}$的情形。由归纳假设，它的选法有$\binom{n - k_r}{k_1, \dots, k_{r-1}}_p$种。
:::

当所有$k_j = 1$时，第一部分是@eq:qan-factorial-inversions，第二部分是@thm:qan-maximal-chains。

## 词典

@fig:qan-dictionary汇集了本章的类比。左边是有限集合$[n]$及其子集，右边是空间$\mathbb{F}_q^n$及其子空间。右边的每一项计数都是$q$的多项式，在$q = 1$处它变为左边的计数。

::: figure fig:qan-dictionary {fig=d2-qan-dictionary width=1.0}
从集合到子空间的字典。每行将一个对象或集合的规则$[n]$与其在空间中的对应物$\mathbb{F}_q^n$配对。右侧的数值在$q = 1$处变为左侧的数值。
:::

各行遵循同一个模式。集合的大小变成子空间的维数。元素的个数$n$变成直线的个数$[n]_q$。集合的并变成子空间的和。规则$|A \cup B| + |A \cap B| = |A| + |B|$变成@thm:dimension-of-sum。$n!$种排列变成$[n]_q!$条极大链。

这本词典并不完美。$[n]$的子集$A$只有一个补集，即集合$[n] \setminus A$。维数为$k$的子空间$U$有很多补空间，即满足$U \cap W = \{\mathbf{0}\}$的、维数为$n - k$的子空间$W$。补空间的个数是$q^{k(n - k)}$，它是$\binom{n}{k}_q$的首项（@exr:qan-containing-line）。所以用到补集的运算（如容斥）会改变形式。第 9 章通过它们的 Möbius 函数来比较这两个偏序。

字典的阅读似乎认为左栏描述的是一个只有一个元素的域的情形，许多关于有限域的结果在这一意义上也适用于集合。不存在只有一个元素的域，但这种模式引导我们寻找$q$-类比。D5 直接使用右栏：线性码是$\mathbb{F}_q^n$的一个子空间，本章中的计数即涉及这些码。

::: check chk:qan-chains
1. $\mathbb{F}_3^3$有多少条子空间的极大链？
2. 用@eq:qan-multinomial-product计算$\binom{4}{1, 2, 1}_q$，并在$q = 1$处检验它的值。
3. 数一数满足$\dim V_1 = 2$的链$\{\mathbf{0}\} \subset V_1 \subset \mathbb{F}_2^3$有多少条，并与@prop:qan-multinomial-meaning的第二部分比较。
:::
