---
title: 基数族的和与积
---

两个基数的和与积可以推广到任意一族基数。一族基数的和等于一个不相交并的基数，积等于一个集合乘积的基数。本节用它们来给出并集基数的上界，并说明选择公理在何处起作用。

## 族的和与积

设$(\kappa_i)_{i \in I}$是按集合$I$索引的基数族，如第二章所述。

::: definition def:crd-family-sum (一个族的和与积)
基数族$(\kappa_i)_{i \in I}$的和与积是

$$
\sum_{i \in I} \kappa_i = \Bigl|\bigcup_{i \in I} \kappa_i \times \{i\}\Bigr|, \qquad \prod_{i \in I} \kappa_i = \Bigl|\prod_{i \in I} \kappa_i\Bigr|.
$$

在右边的乘积中，$\prod_{i \in I} \kappa_i$是定义在$I$上的函数$f$的集合，对每个$i$满足$f(i) \in \kappa_i$。
:::

::: lean def:crd-family-sum
:::

当$I = \{0, 1\}$时，它们就是$\kappa_0 + \kappa_1$和$\kappa_0 \cdot \kappa_1$。如果每个$\kappa_i$都是同一个基数$\kappa$，那么和是$|I \times \kappa| = |I| \cdot \kappa$，积是$\kappa^{|I|}$。由选择公理@def:zfc-choice，非空集合族的乘积非空。所以非零基数的乘积非零。

::: proposition prop:crd-sum-sup (和的大小)
设$(\kappa_i)_{i \in I}$是一族非零基数，其中$I$是无穷集，或者某个$\kappa_i$是无穷基数。设$\kappa = \sup_{i \in I} \kappa_i$。则

$$
\sum_{i \in I} \kappa_i = |I| \cdot \kappa = \max(|I|, \kappa).
$$
:::

::: proof
每个$\kappa_i \times \{i\}$都是$\kappa \times I$的子集，所以和至多是$|I| \cdot \kappa$。另一方面，由单射$i \mapsto (0, i)$，和至少是$|I|$；它也至少是每个$\kappa_i$。所以对每个$i$，和至少是$\max(|I|, \kappa_i)$。基数集合的上确界仍是基数。它要么是该集合中的最大元，要么是无穷多个阿列夫的上确界；由@prop:crd-alephs，后者仍是阿列夫。所以和至少是$\max(|I|, \kappa)$。由@prop:crd-max，$\max(|I|, \kappa) = |I| \cdot \kappa$。
:::

::: lean prop:crd-sum-sup
:::

## 并集的大小

并集未必不相交，它只会比不相交并集小（或不大于它）。证明这一点需要选择公理。

::: theorem thm:crd-union-bound (并集的上界)
设$(A_i)_{i \in I}$是一族集合，对每个$i \in I$有$|A_i| \le \kappa$。则

$$
\Bigl|\bigcup_{i \in I} A_i\Bigr| \le |I| \cdot \kappa.
$$
:::

::: proof
去掉空集$A_i$，它们没有贡献。对每个$i$，由$0 < |A_i| \le \kappa$，从$\kappa$到$A_i$的满射所成的集合$S_i$非空。由选择公理，存在函数$i \mapsto f_i$，使对每个$i$都有$f_i \in S_i$。

映射$F(i, \xi) = f_i(\xi)$将$I \times \kappa$映到并集$U$上。在$I \times \kappa$上取一个良序。让每个$u \in U$对应满足$F(p) = u$的最小对$p$。从$U$到$I \times \kappa$的映射是单射，因此$|U| \le |I \times \kappa| = |I| \cdot \kappa$。
:::

::: lean thm:crd-union-bound
:::

@fig:crd-union-bound给出可数个可数集合的情形下的证明。选择出现在第一步。每个$A_i$都有许多种枚举方式，而定理需要为每个$i$同时指定一种枚举。F1 在@prop:card-countable-union中做了同样的选择，@rem:card-axiom-of-choice说明了这一点。没有选择公理，ZF 不能证明可数情形@jech2003。第七章用佐恩引理重新证明了这个定理。

::: figure fig:crd-union-bound {fig=f3-crd-union-bound width=0.6}
可数多个可数集合的并集可以画成一个网格。第$n$行用枚举$f_n$列出集合$A_n$。第$n$行第$k$列的圆点是$f_n(k)$。圆环标出了需要选择的步骤：为每一行同时固定一个枚举$f_n$。
:::

## 基数 $\aleph_\omega$

阿列夫数$\aleph_0 < \aleph_1 < \aleph_2 < \dots$的上确界是$\aleph_\omega$，由@def:crd-aleph的情形3可得。作为一个集合，$\omega_\omega$是各集合$\omega_n$（其中$n < \omega$）的并集。所以，大小为$\aleph_\omega$的集合是可数多个更小集合的并集。

由@prop:crd-sum-sup可知，$\sum_{n < \omega} \aleph_n = \aleph_0 \cdot \aleph_\omega = \aleph_\omega$。对任何有限数$n \ge 1$，$\aleph_n$都不具有这个性质。如果$\aleph_{n + 1}$是可数多个大小不超过$\aleph_n$的集合的并集，则并集的界给出其大小不超过$\aleph_0 \cdot \aleph_n = \aleph_n$，而这是不成立的。第八章为这一差别命名。基数$\aleph_{n + 1}$都是正则的，而$\aleph_\omega$是奇异的，其共尾数为$\aleph_0$。

::: example ex:crd-product-naturals (自然数的乘积)
乘积$\prod_{n \ge 1} n = 1 \cdot 2 \cdot 3 \cdots$是具有$a_n < n$的序列集合$(a_1, a_2, \dots)$的大小。从$n = 2$开始的每个因子至少为$2$，因此该乘积至少为$\prod_{n \ge 2} 2 = 2^{\aleph_0}$。每个因子最多为$\aleph_0$，所以该乘积至多为$\aleph_0^{\aleph_0} = 2^{\aleph_0}$。因此它等于$\mathfrak{c}$。
:::

::: check chk:crd-sums-products
1. 计算 $\sum_{n < \omega} n$ 和 $\sum_{n < \omega} \aleph_1$。
2. @thm:crd-union-bound的证明中何处使用了选择公理？
3. 证明 $\prod_{n < \omega} 2 = 2^{\aleph_0}$。
:::
