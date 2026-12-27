---
title: 诺特整环中的因式分解
---

## 因式分解存在

第四章证明了每个主理想整环都是唯一分解整环，分为两个步骤。第一步表明可以将元素分解为不可约元的乘积，这一步利用了@lem:ufd-ascending-principal的链条件。只有这一步使用了链条件，因此它在每个诺特环中都成立。

::: proposition prop:noeth-factorization-exists (因式分解存在)
设$R$为诺特整环。$R$中每一个非零非单位元素都是不可约元素的乘积。
:::

::: proof
设$\mathcal{S}$是由这样的主理想$(a)$组成的集合：$a$是非零非单位，且不是不可约元的乘积。假设$\mathcal{S}$非空。由@thm:noeth-equivalent，它有极大元$(a)$。则$a$不是不可约的，所以$a = bc$，其中$b$和$c$都不是单位。两者都非零，且$(a) \subseteq (b)$。这个包含关系是严格的：若$(a) = (b)$，则由@prop:ufd-associates-ideal，$a$和$b$相伴，而$c$会是单位。同理$(a) \subsetneq (c)$。由$(a)$的极大性，理想$(b)$和$(c)$不在$\mathcal{S}$中。所以$b$和$c$都是不可约元的乘积，因而$a = bc$也是。这与$(a) \in \mathcal{S}$矛盾。
:::

::: lean prop:noeth-factorization-exists
:::

这个证明是用极大元的语言重述第4章的证明。它只用到主理想，所以在任何主理想升链会中止的整环中都成立。

## 诺特环与唯一分解整环是不同的条件。

该命题只给出存在性，别无其他。由@ex:noeth-algebras，环$\mathbb{Z}[\sqrt{-5}] \cong \mathbb{Z}[x]/(x^2 + 5)$是诺特环。因此，其中每个非零非单位元素都是不可约元的乘积，无需第4章的范数论证。但由@prop:ufd-sqrt-minus-five，$6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$有两种不同的因式分解，所以$\mathbb{Z}[\sqrt{-5}]$不是唯一分解整环。

反过来，设$R = F[x_1, x_2, \dots]$，其中$F$是域，且变量有无穷多个。由@ex:noeth-infinitely-many，它不是诺特环。但它是唯一分解整环。每个多项式$f$只涉及有限多个变量，所以它属于某个$F[x_1, \dots, x_n]$，而由@cor:pring-z-ufd，这是一个唯一分解整环。若$f = gh$在$R$中，且$x_k$出现在$g$或$h$中，其中$k > n$，就把$g$和$h$看作以其他变量的多项式环为系数环的$x_k$中的多项式。由@prop:pring-degree，它们在$x_k$中的次数相加，所以$f$会涉及$x_k$。因此$f$在$R$中的每个因式分解都在$F[x_1, \dots, x_n]$中进行。这两个环的单位都是非零常数。所以$f$在$R$中的因式分解就是它在唯一分解整环$F[x_1, \dots, x_n]$中的因式分解，因而是唯一的。

在唯一分解整环中，主理想升链会中止：严格包含$(a) \subsetneq (b)$会使不可约因子的个数减少。但其他理想可能形成不中止的链，例如$R$中的$(x_1) \subsetneq (x_1, x_2) \subsetneq \cdots$。下表比较了一些环。

| 环 | 诺特环 | 唯一分解整环 | 主理想整环 |
|---|---|---|---|
| $\mathbb{Z}$, $F[x]$, $\mathbb{Z}[i]$ | 是 | 是 | 是 |
| $\mathbb{Z}[x]$, $F[x, y]$ | 是 | 是 | 否 |
| $\mathbb{Z}[\sqrt{-5}]$ | 是 | 否 | 否 |
| $F[x_1, x_2, \dots]$ | 否 | 是 | 否 |

## 不用佐恩引理的极大理想

@prop:rquo-maximal-exists用佐恩引理证明了每个真理想都包含于某个极大理想中。在诺特环中，链条件可以完成这项工作。

::: proposition prop:noeth-maximal-ideal (诺特环中的极大理想)
设$R$是一个诺特环，$I \neq R$是其一个理想，则$I$包含于$R$的一个极大理想中。
:::

::: proof
包含$I$的真理想集合非空，因为它包含$I$。由@thm:noeth-equivalent可知，该集合有最大元$M$。若存在一个理想$J$满足$M \subsetneq J \subsetneq R$，则它将是该集合中的更大元素。因此$M$是一个极大理想。
:::

::: lean prop:noeth-maximal-ideal
:::

@thm:noeth-equivalent的证明通过依赖选择公理作了一列选择。这比佐恩引理所需的选择公理弱。

::: check chk:noeth-factorization
1. 环 $\mathbb{Z}[x]/(x^2)$ 是诺特环。@prop:noeth-factorization-exists 是否适用于它？
2. 在$F[x_1, x_2, \dots]$中，链$(x_1) \subsetneq (x_1, x_2) \subsetneq \cdots$永远不会终止。为什么它不与因式分解的存在相矛盾？
3. 求$\mathbb{Z}[x]$的一个包含$(6, x)$的极大理想。
:::
