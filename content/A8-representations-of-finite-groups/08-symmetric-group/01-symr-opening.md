---
title: 分拆与共轭类
---

$n$的一个分拆是正整数列表$\lambda = (\lambda_1, \lambda_2, \dots, \lambda_k)$，满足$\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_k$且$\lambda_1 + \dots + \lambda_k = n$。这些$\lambda_i$称为$\lambda$的各部分。重复的部分用指数表示，例如$(2, 1^3) = (2, 1, 1, 1)$；当$i > k$时，规定$\lambda_i = 0$。排列的循环类型是$n$的一个分拆（A3，@def:alt-cycle-type）。由A3，@thm:alt-conjugacy，两个排列共轭当且仅当它们的循环类型相同。所以$S_n$的类与$n$的分拆一一对应。

## 特征的个数

::: proposition prop:symr-class-count (计算$S_n$的特征个数) {lean="none: the proof needs that the number of irreducible characters is the number of classes, which Mathlib does not have, and is left to a later pass"}
$S_n$的不可约特征个数是$n$的分拆数$p(n)$。
:::

::: proof
由@cor:chor-sum-squares，不可约特征个数等于类的个数。由A3，@thm:alt-conjugacy，类与$n$的分拆一一对应。
:::

对$n = 1, \dots, 10$，$p(n)$的值是$1, 2, 3, 5, 7, 11, 15, 22, 30$和$42$。例如，$5$的$7$个分拆是$(5)$、$(4, 1)$、$(3, 2)$、$(3, 1, 1)$、$(2, 2, 1)$、$(2, 1^3)$和$(1^5)$。它们的数量增长很快：$p(20) = 627$，$p(30) = 5604$（@fig:symr-partitions）。规模这么大时，按发现顺序排列的名称表没有什么用处。

::: figure fig:symr-partitions {fig=a8-symr-partitions width=0.95}
$p(n)$的分拆数，以$n$为规模、在$n = 1, \dots, 30$上取对数刻度。这些点从$p(1) = 1$上升到$p(30) = 5604$。每个点表示$S_n$的共轭类的数量，也就是其不可约特征的数目。
:::

## 中心化子

设$\lambda$有$m_k$个部分等于$k$，其中$k = 1, \dots, n$。令
$$ z_\lambda = \prod_{k \ge 1} k^{m_k}\, m_k! . $$
例如，$z_{(2, 2, 1)} = 2^2 \cdot 2! \cdot 1^1 \cdot 1! = 8$。

::: proposition prop:symr-centralizer-order (中心化子的大小)
设$\sigma \in S_n$的循环类型为$\lambda$。则$|C_{S_n}(\sigma)| = z_\lambda$，且$\sigma$的共轭类有$n!/z_\lambda$个元素。
:::

::: proof
对于$\tau \in S_n$，排列$\tau\sigma\tau^{-1}$对$\sigma$的每个循环$(a_1\ a_2\ \dots\ a_k)$都有循环$(\tau a_1\ \tau a_2\ \dots\ \tau a_k)$。因此，$\tau$与$\sigma$可交换当且仅当$\tau$将$\sigma$的每个循环（连同其循环顺序）映射到$\sigma$的一个相同长度的循环上。要构造这样的$\tau$，需为每个$k$选择$m_k$个长度为$k$的循环的一个排列，并为每个循环确定其第一个元素在目标循环中的像。这些选择是自由的，且决定了$\tau$。因此共有$\prod_k m_k!\, k^{m_k}$种这样的选择。该类的大小由轨道-稳定子定理（A3，@thm:act-orbit-stabilizer）得出。
:::

::: lean prop:symr-centralizer-order
:::

这与A3，@prop:alt-class-size一致。$S_n$的各共轭类填满整个群，所以
$$ \sum_{\lambda} \frac{1}{z_\lambda} = 1 , $$
其中求和遍历$n$的所有分拆。对$S_n$上的类函数$\varphi$和$\psi$，记$\varphi(\lambda)$为它在循环类型为$\lambda$的置换处的取值。于是第3章中的内积为
$$ \langle \varphi, \psi \rangle = \sum_{\lambda} \frac{\varphi(\lambda)\overline{\psi(\lambda)}}{z_\lambda} . $$

::: algorithm alg:symr-classes ($S_n$的共轭类)
输入：整数$n \ge 1$。输出：$n$的分拆，每个分拆连同$z_\lambda$和类大小$n!/z_\lambda$一起输出。

1. 按递减的字典序列出$n$的分拆：第一部分$k$从$n$递减到$1$，其后接各部分都不超过$k$的$n - k$的分拆。
2. 对每个分拆$\lambda$，对每个部分大小$k$将$k \cdot 1, k \cdot 2, \dots, k \cdot m_k$相乘。这样得到$z_\lambda$。
3. 对每个$\lambda$，输出$z_\lambda$和$n!/z_\lambda$。
:::

```go file=examples/A8/symmetric/symmetric.go region=classes
fact := new(big.Int).MulRange(1, int64(n))
var out []Class
for _, rho := range Partitions(n) {
    z := Centralizer(rho)
    out = append(out, Class{rho, z, new(big.Int).Quo(fact, z)})
}
```

对$n = 5$，类大小依次为$24, 30, 20, 20, 15, 10$和$1$，按上述列表从$(5)$到$(1^5)$的顺序给出。它们的和是$120$。

## Young 图

::: definition def:symr-young-diagram (Young 图)
设$\lambda$是$n$的一个具有$k$个部分的分拆。$\lambda$的**Young 图**是方格$(i, j)$的集合，其中$1 \le i \le k$且$1 \le j \le \lambda_i$。我们把它画成每行$\lambda_i$个方格，共$i$行，行从上到下排列，所有行都从同一列开始。
:::

::: lean def:symr-young-diagram
:::

第$j$列有$\lambda'_j = |\{i : \lambda_i \ge j\}|$个方格。这些列的长度构成$n$的共轭分拆$\lambda'$，而$\lambda'$的图是$\lambda$的图关于其主对角线的反射。例如，$(3, 1, 1)' = (3, 1, 1)$和$(3, 2)' = (2, 2, 1)$。由于反射两次会回到原图，所以$\lambda'' = \lambda$。我们常把分拆和它的图等同看待。

本章余下部分给每个分拆$\lambda$对应一个不可约特征$\chi^\lambda$。以下是$S_3$和$S_4$的结果，@sec:symr-characters将给出证明。对$S_3$，有$\chi^{(3)} = 1$、$\chi^{(1^3)} = \operatorname{sgn}$，而$\chi^{(2, 1)}$是次数为$2$的特征$2, 0, -1$。对$S_4$，沿用@sec:ctab-opening中的名称，
$$ \chi^{(4)} = 1, \quad \chi^{(3, 1)} = \chi_3, \quad \chi^{(2, 2)} = \chi_2, \quad \chi^{(2, 1, 1)} = \chi_3', \quad \chi^{(1^4)} = \operatorname{sgn} . $$
这些特征的次数$1, 3, 2, 3, 1$是如下填法的个数：把$1, 2, 3, 4$填入图中，使各行和各列都递增。这并非偶然，第9章将证明这一点。

::: check chk:symr-opening
1. 列出$6$的$11$个分拆，并为每种循环类型给出一个置换。
2. 计算$z_{(3, 1^3)}$，以及$S_6$中$(1\ 2\ 3)$所在的共轭类大小。
3. 求$(4, 2, 1)$的共轭。
:::
