---
title: omega 上的算术与序
---

利用递归定理，我们像F1在第11章对皮亚诺系统那样，在$\omega$上定义加法和乘法。然后，F1从皮亚诺公理推出的算术规则，在$\omega$中也以相同的证明成立。本节的新事实是关于序的关系：对于冯·诺伊曼自然数，$m < n$意味着$m \in n$。

## 加法与乘法

固定$m \in \omega$。递归定理在$X = \omega$、$a = m$和$g = s$的情形下给出一个函数$n \mapsto m + n$，满足
$$ m + 0 = m, \qquad m + S(n) = S(m + n) . $$
再用一次，取$a = 0$和$g(x) = x + m$，得到$n \mapsto m \cdot n$，满足
$$ m \cdot 0 = 0, \qquad m \cdot S(n) = m \cdot n + m . $$
对每个$m$用一次该定理，就得到关于每个$m$的函数。为了把加法合并成一个函数$\omega \times \omega \to \omega$，我们把这些函数收集起来。集合$\{((m, n), m + n) : m, n \in \omega\}$由分离原理从$(\omega \times \omega) \times \omega$中截出，所用的条件是“存在$m$的一个逼近，它在$n$处的值是$k$”。

::: example ex:zrel-two-plus-two (把 2 + 2 = 4 看作集合的等式)
因为 $1 = S(0)$ 和 $2 = S(1)$：
$$ 2 + 2 = 2 + S(1) = S(2 + 1) = S(2 + S(0)) = S(S(2 + 0)) = S(S(2)) = S(3) = 4 . $$
每一步都是加法两条规则中的一条。作为集合，$S(S(2)) = \{0, 1, 2, 3\}$，它就是@fig:zrel-opening的集合。
:::

F1 从皮亚诺公理证明了加法和乘法满足结合律、交换律，乘法对加法满足分配律，并且消去律成立（@prop:nat-add-comm，@prop:nq-add-cancel，@prop:nq-mul-rules）。这些证明只用到皮亚诺公理和这两个递归定义，所以由@thm:zrel-omega-peano，它们也是关于$\omega$的证明。这里不再重复这些证明。

## 序就是成员关系

F1 定义$m \le n$为：存在某个$k$，使得$n = m + k$；定义$m < n$为：$m \le n$且$m \ne n$（@def:nq-nat-order）。对于冯·诺伊曼自然数，有一个更简短的描述。

::: proposition prop:zrel-order-membership (顺序与成员关系)
对所有$m, n \in \omega$，

1. $m < n$ 当且仅当 $m \in n$；
2. 如果 $m \in n$，那么 $m \subsetneq n$。

因此每个自然数就是小于它的所有自然数组成的集合：$n = \{m \in \omega : m < n\}$。
:::

::: proof
先证明：$m < S(n)$当且仅当$m < n$或$m = n$。若$m < S(n)$，则由$S(n) = m + k$可得$k \ne 0$。由@ex:zrel-zero-or-successor，存在某个$j$使$k = S(j)$，所以$S(n) = m + S(j) = S(m + j)$，并且由于$s$是单射，$n = m + j$。因此$m \le n$。反过来，若$m \le n$，则$n = m + j$且$S(n) = m + S(j)$，所以$m \le S(n)$。另外，$m \ne S(n)$，因为若$m = m + S(j)$，由消去律会得到$S(j) = 0$。

现在对$n$归纳，证明第1部分。设$A$是满足以下条件的$n \in \omega$组成的集合：对每个$m \in \omega$，$m < n$成立当且仅当$m \in n$成立。则$0 \in A$：没有$m$满足$m < 0$，也没有$m$属于$0 = \emptyset$。设$n \in A$，$m \in \omega$。则
$$ m < S(n) \iff m < n \text{ or } m = n \iff m \in n \text{ or } m = n \iff m \in S(n) . $$
所以 $S(n) \in A$，而 $A = \omega$由 @thm:zrel-omega-induction得出。

对于第2部分，设$m \in n$。由于$n$是传递的，$m \subseteq n$。又因为$m \in m$不成立（@thm:zfc-no-self-member），所以$m \ne n$。因此$m \subsetneq n$。
:::

::: lean prop:zrel-order-membership
:::

第2部分的逆命题也成立：对自然数，$m \subsetneq n$蕴含$m \in n$。它的证明需要更细致，@exr:zrel-subset-member要求给出这个证明。有了它，三个关系$m < n$、$m \in n$和$m \subsetneq n$在$\omega$上一致。因此可以从集合读出序：$1 \in 3$，因为$3 = \{0, 1, 2\}$；并且$\{0\} \subsetneq \{0, 1, 2\}$。

## omega 是良序的

F1 已证明每个非空自然数集都有最小元（@thm:well-ordering）。对$\omega$来说，基础公理给出了一个简短的证明。

::: proposition prop:zrel-omega-well-ordered (omega 按成员关系是良序的)
$\omega$的每个非空子集$X$都有最小元素：即存在$m \in X$，使得对每个$k \in X$都有$m \le k$。
:::

::: proof
由基础公理（@def:zfc-foundation），$X$中有元素$m$满足$m \cap X = \emptyset$。设$k \in X$。若$k < m$，则由@prop:zrel-order-membership得$k \in m$，所以$k \in m \cap X$，但它是空集。因此$k < m$不成立，而由$\omega$上的全序（F1，@prop:nq-nat-order），$m \le k$成立。
:::

::: lean prop:zrel-omega-well-ordered
:::

所以$\omega$在关系$\in$下是良序集：序是全序，且每个非空子集都有最小元素。第三章把在$\in$下良序的传递集称为序数，于是每个自然数和$\omega$本身都是序数。它们是最初的序数，而$\omega$是最小的非自然数的序数。

::: check chk:zrel-arithmetic
1. 用乘法的两条规则，逐步计算 $2 \cdot 2$。
2. 用@prop:zrel-order-membership判断是否$2 \in 4$，以及是否$4 \in 2$。
3. 在@prop:zrel-omega-well-ordered的证明中，基础公理给出的是$X = \{2, 3, 5\}$中的哪个元素？
:::
