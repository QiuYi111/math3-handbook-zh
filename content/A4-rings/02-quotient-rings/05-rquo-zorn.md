---
title: 存在极大理想
---

极大理想构成域，因此我们希望有众多这样的理想。在$\mathbb{Z}$中，理想$n\mathbb{Z}$包含$n \geq 2$，对每个整除$n$的素数$p$，都有$p\mathbb{Z}$。一般环没有这样的分解，我们需要采用不同的论证方法。

## 沿着整数往上走

从$\mathbb{Z}$的一个真理想$I_1$开始。如果它不是极大的，选择一个真理想$I_2$满足$I_1 \subsetneq I_2$，并继续这一过程。通过$I_k = n_k\mathbb{Z}$，这就得到了
$$ n_1\mathbb{Z} \subsetneq n_2\mathbb{Z} \subsetneq n_3\mathbb{Z} \subsetneq \cdots , $$
每一个$n_{k+1}$都是$n_k$的因数，且小于$n_k$。正整数不可能无限减小，因此这个过程会在极大理想处停止。该论证在每一个每个严格递增的理想链都是有限的环中成立。第11章研究这类环。

另一些环，例如@ex:rquo-continuous中连续函数组成的环$[0, 1]$，包含无限长的理想链。对它们，我们需要佐恩引理（@thm:fld-zorn）。

## 克鲁尔定理

::: proposition prop:rquo-maximal-exists (存在极大理想)
设$R$是一个交换环，$I \neq R$是其一个理想，则$I$包含于$R$的一个极大理想中。
:::

::: proof
设$\mathcal{S}$是由$R$中满足$I \subseteq J$和$J \neq R$的理想$J$组成的集合，并按包含关系排序。它不是空集，因为$I \in \mathcal{S}$。我们来验证$\mathcal{S}$中每个链在$\mathcal{S}$中都有上界（@def:fld-chain）。空链的上界是理想$I$。

设$\mathcal{C}$是$\mathcal{S}$中的一个非空链，设$U$是$\mathcal{C}$中所有理想之并集。则$U$是一个理想：

- 设$a, b \in U$，即$a \in J_1$和$b \in J_2$满足$J_1$、$J_2$都在$\mathcal{C}$中。因为$\mathcal{C}$是链，其中一个包含另一个，不妨设$J_1 \subseteq J_2$。于是$a - b \in J_2 \subseteq U$。
- 设$a \in U$，且$r \in R$，即$a \in J_1$。则$ra \in J_1 \subseteq U$。

同时有$I \subseteq U$，以及$1 \notin U$，因为$1$不属于任何真理想。所以$U \in \mathcal{S}$，并且$U$包含$\mathcal{C}$中的每个成员。

由佐恩引理，$\mathcal{S}$有一个极大元$M$。于是$M$是极大理想。事实上，设$J$是满足$M \subseteq J \neq R$的理想。则$J \in \mathcal{S}$，所以由$M$的选择可知$J = M$。
:::

::: lean prop:rquo-maximal-exists
:::

需要注意的是$1 \notin U$。真理想是不包含$1$的理想，而不含$1$的理想的并集也不含$1$。这正是环需要有单位元的地方。

::: corollary cor:rquo-nonunit-maximal (每个非单位都包含在某个极大理想中)
设$R$是交换环，且$1 \neq 0$。

1. $R$有一个极大理想。
2. 如果$R$中的元素$a$不是单位，那么它属于某个极大理想。
:::

::: proof
1. 将@prop:rquo-maximal-exists应用于$I = \{0\}$，这是合法的，因为$1 \neq 0$。
2. 理想$(a) = \{ra : r \in R\}$包含$1$，当且仅当对某个$r$有$ra = 1$，也就是说，当且仅当$a$是单位。因此$(a)$是真理想，且@prop:rquo-maximal-exists适用于它。
:::

::: lean cor:rquo-nonunit-maximal
:::

::: pitfall pit:rquo-no-one (没有单位元的环)
在本书中，环都含有$1$。如果没有它，定理可能不成立。给群$(\mathbb{Q}, +)$定义乘法$ab = 0$，对所有的$a$和$b$。于是每个子群都是理想。假设$H$是极大理想。那么$\mathbb{Q}/H$就是一个除了自身和$\{0\}$之外没有其他子群的群，因此它是阶为素数$p$的循环群。于是对每个有理数$a$都有$pa \in H$。但每个有理数都是$p \cdot (a/p)$，所以$H = \mathbb{Q}$，矛盾。因此这个环没有极大理想。
:::

佐恩引理证明了$M$存在，但没有说明如何找到它（@pit:fld-zorn-not-algorithm）。对于本书中的环，极大理想通常可以直接找到。在$F[x]$中，对于$f$的每个不可约因式$g$，真理想$(f)$都包含在$(g)$中，正如@sec:rquo-adjoin所示。在下一个例子中，紧性起到了佐恩引理的作用。

## 连续函数

::: example ex:rquo-continuous ($C[0, 1]$的最大理想)
设$R = C[0, 1]$为定义在$[0, 1]$上的连续实值函数环，加法与乘法都按函数值逐点进行。对每个$c \in [0, 1]$，在$c$处的求值映射将$R$满射到$\mathbb{R}$上，因此它的核
$$ M_c = \{f \in R : f(c) = 0\} $$
由@thm:rquo-first-isomorphism和@thm:rquo-prime-maximal可知，这是一个极大理想。

我们证明每一个极大理想$M$都是某个$M_c$。首先假设$M$不在任何$M_c$中。那么对每个$c$，存在$f_c \in M$使得$f_c(c) \neq 0$，且由连续性可知，$f_c$在$c$附近的某个开区间$U_c$上没有零点。区间$[0, 1]$是紧致的，因此有限多个这样的区间，比如$U_{c_1}, \dots, U_{c_k}$，可以覆盖它。设
$$ g = f_{c_1}^2 + \cdots + f_{c_k}^2 . $$
于是 $g \in M$，且对每个 $t$都有 $g(t) > 0$，因为某个 $f_{c_i}$在 $t$附近没有零点。所以 $1/g$是连续的，$g$是单位，而 $M = R$，矛盾。因此对某个 $c$有 $M \subseteq M_c$；又因 $M$是极大的，所以 $M = M_c$。

所以，$C[0, 1]$中的极大理想对应于$[0, 1]$中的点。第11章会再次探讨点与极大理想之间的这种联系。
:::

::: check chk:rquo-zorn
1. 求$\mathbb{Z}$的一个包含$(60)$的极大理想。这样的极大理想有几个？
2. 在@prop:rquo-maximal-exists的证明中，哪里用到了$\mathcal{C}$是链这一性质？
3. 理想$\{f \in C[0,1] : f(0) = f(1) = 0\}$是极大理想吗？请命名一个包含它的极大理想。
:::
