---
title: 自由模
---

## 基

A1 中的说法可以照搬过来。设$(e_i)_{i \in I}$是$R$-模$M$中的一族元素。若每个元素都是其中有限多个元素的组合$r_1 e_{i_1} + \dots + r_k e_{i_k}$，就说这族元素生成$M$。若取互不相同的$e_i$的这种组合只有在所有系数都是$0$时才等于$0$，就称这族元素线性无关。既是线性无关又生成$M$的一族元素称为基。

::: definition def:modh-free (自由模)
有基的$R$-模称为**自由模**。
:::

::: lean def:modh-free
:::

若$(e_i)$是$M$的基，则每个$m \in M$都是$e_i$的组合，且表示方式唯一，和 A1 一样。所以$M$同构于$R$的若干个副本的直和，每个$i$对应一个。当基有$n$个元素时，$M \cong R^n$。

::: example ex:modh-free (自由与非自由)
1. $R^n$是自由模，以标准列为基$e_1, \dots, e_n$。$R[x]$是自由模，基为$1, x, x^2, \dots$。
2. A3 第8章中的自由阿贝尔群就是自由$\mathbb{Z}$-模，反之亦然。
3. 当$n \geq 2$时，$\mathbb{Z}/n$在$\mathbb{Z}$上不是自由的。每个元素$m$都满足$nm = 0$，其中$n \neq 0$，所以没有元素是线性无关的；而唯一具有空基的模是$0$。
4. 环$\mathbb{Z}/6$作为它自己上的模是自由的，基为$1$。它的子模$\{0, 2, 4\}$在$\mathbb{Z}/6$上不是自由的：其中每个元素$m$都满足$3m = 0$，其中$3 \neq 0$属于$\mathbb{Z}/6$。
:::

所以自由模的子模不一定是自由模。但在主理想整环上，子模是自由的（见第9章）。

::: pitfall pit:modh-basis (生成集与无关集)
在向量空间中，每个生成集都包含一个基，每个无关集都包含在某个基中。但在$\mathbb{Z}$上，这两条都不成立。集合$\{2, 3\}$生成$\mathbb{Z}$，因为$3 - 2 = 1$，但它不是无关集，因为$3 \cdot 2 - 2 \cdot 3 = 0$。它的任何子集都不是基：$\{2\}$和$\{3\}$都不能生成。集合$\{2\}$是无关集，但不包含在任何基中。$\mathbb{Z}$只有两个基：$\{1\}$和$\{-1\}$。
:::

## 泛性质

基的要点在于：从自由模出发的映射可以随意构造。

::: theorem thm:modh-free-universal (从自由模出发的映射)
设$M$是自由$R$-模，基为$(e_i)_{i \in I}$，$N$是$R$-模。对$N$中的任意一族元素$(n_i)_{i \in I}$，存在唯一的同态$\varphi: M \to N$，使得对所有$i$都有$\varphi(e_i) = n_i$。
:::

::: proof
每个$m \in M$都恰好能写成$\sum_i r_i e_i$，其中只有有限多个$r_i \neq 0$的$(r_i)$。令$\varphi(m) = \sum_i r_i n_i$。由$r_i$的唯一性，这是良定义的。它是同态，因为$m + m'$与$rm$的系数分别是$r_i + r'_i$与$r r_i$。它把$e_i$送到$n_i$。任何满足$\psi(e_i) = n_i$的同态$\psi$都满足$\psi(m) = \sum_i r_i \psi(e_i) = \varphi(m)$，所以$\varphi$是唯一的。
:::

::: lean thm:modh-free-universal
:::

这个定理表明，每个模都是某个自由模的商。

::: proposition prop:modh-quotient-of-free (每个模都是自由模的商)
设$(m_i)_{i \in I}$是生成$R$-模$M$的族，设$F$是具有基$(e_i)_{i \in I}$的自由模。同态$\pi: F \to M$满足$\pi(e_i) = m_i$，且为满射，且$M \cong F / \ker \pi$。若$M$由$n$个元素张成，则对$K$的子模$R^n$有$M \cong R^n / K$。
:::

::: proof
映射$\pi$由@thm:modh-free-universal得到。它的像包含每个$m_i$，所以它满射到$M$。应用第一同构定理（@thm:modh-isomorphism-theorems）。
:::

::: lean prop:modh-quotient-of-free
:::

## 矩阵

同态$\varphi: R^m \to R^n$由$R^n$中元素的像列$\varphi(e_1), \dots, \varphi(e_m)$决定。把它们并排，得到一个$R$上的$n \times m$阶矩阵$A$。于是对每个列向量$v$，有$\varphi(v) = Av$。

::: proposition prop:modh-free-matrices (自由模之间的同态就是矩阵)
映射$A \mapsto (v \mapsto Av)$是从$R$上的$n \times m$矩阵到$\operatorname{Hom}_R(R^m, R^n)$的$R$-模同构。$v \mapsto Bv$和$v \mapsto Av$的复合是$v \mapsto ABv$。在$R^n$上，映射$v \mapsto Av$是同构，当且仅当$\det A$是$R$中的单位。
:::

::: proof
由@thm:modh-free-universal，每个同态都恰好来自一个矩阵，即列矩阵$\varphi(e_j)$。加法、数乘和复合都对应一致，如A1中所述。最后一部分：行列式和伴随矩阵在任意交换环上都用与域上相同的公式定义。恒等式$\det(AB) = \det A \det B$和$A \operatorname{adj}(A) = \operatorname{adj}(A) A = (\det A) I$在那里也成立。两边的每个元素都是$A$和$B$的元素的整系数多项式。两边对所有实数值的元素都相等，所以作为多项式相等，于是对任意交换环中的元素也相等。如果$\det A = u$是单位，那么$u^{-1}\operatorname{adj}(A)$是$A$的逆。如果$AB = I$，那么$\det A \det B = 1$，所以$\det A$是单位。
:::

::: lean prop:modh-free-matrices
:::

所以$\mathbb{Z}^n$的自同构是行列式为$\pm 1$的整数矩阵，如A3（@prop:fab-unimodular）中所述。在$F[x]$上，它们是行列式为非零常数的多项式矩阵。

## 秩

在一个域上，如果空间有一个由$m$个向量组成的基，也有一个由$n$个向量组成的基，那么$m = n$。在非零交换环上，同样的结论也成立，而且证明把问题归结到域上。

对于$R$的理想$I$和模$M$，设$IM$是由乘积$am$生成的子模，其中$a \in I$，$m \in M$。商模$M/IM$是$R/I$上的模，且$(r + I)(m + IM) = rm + IM$。这是良定义的，因为对$a \in I$有$am \in IM$。

::: theorem thm:modh-rank (秩是良定义的)
设$R$是一个非零交换环。如果$R^m \cong R^n$，那么$m = n$。所以，有着有限基的自由模，它的所有基都含有相同个数的元素。
:::

::: proof
环$R$有一个极大理想$\mathfrak{m}$（@prop:rquo-maximal-exists），而$k = R/\mathfrak{m}$是一个域（@thm:rquo-prime-maximal）。在$R^n$中，子模$\mathfrak{m}R^n$是所有元素都在$\mathfrak{m}$中的向量所组成的集合。所以，把每个元素对$\mathfrak{m}$取模，得到$k$上向量空间之间的一个同构$R^n / \mathfrak{m}R^n \cong k^n$。

设$\varphi: R^m \to R^n$是一个同构。它把$\mathfrak{m}R^m$映入$\mathfrak{m}R^n$，因为$\varphi(am) = a\varphi(m)$；它的逆映射把$\mathfrak{m}R^n$映入$\mathfrak{m}R^m$。所以$\varphi$诱导出同构$R^m/\mathfrak{m}R^m \to R^n/\mathfrak{m}R^n$，并且它是$k$-线性的。因此，作为$k$上的向量空间，$k^m \cong k^n$，从而由A1的维数得$m = n$。

如果$M$有一个含$m$个元素的基，也有一个含$n$个元素的基，那么$R^m \cong M \cong R^n$，从而$m = n$。
:::

::: lean thm:modh-rank
:::

::: definition def:modh-rank (自由模的秩)
**自由模的秩** $M$ 是它的有限基中元素的个数。
:::

::: lean def:modh-rank
:::

当$R = \mathbb{Z}$时，这个秩就是自由阿贝尔群（A3，@thm:fab-rank-invariant）的秩。那里的证明是模$2$化简，与$\mathfrak{m} = 2\mathbb{Z}$是同一个证明。

## 有理数不是自由模

无挠阿贝尔群不必是自由模。有理数就是标准的例子。

::: proposition prop:modh-q-not-free (有理数不是整数上的自由模。)
$\mathbb{Z}$-模$\mathbb{Q}$不是自由模。
:::

::: proof
$\mathbb{Q}$中任意两个非零元素$a/b$和$c/d$在$\mathbb{Z}$上线性相关：
$$ bc \cdot \frac{a}{b} - ad \cdot \frac{c}{d} = ac - ac = 0 , $$
并且$bc \neq 0$。所以，$\mathbb{Q}$的一个基至多有一个元素。它不是空的，因为$\mathbb{Q} \neq 0$。如果$\{q\}$是一个基，那么$q \neq 0$且$\mathbb{Q} = \mathbb{Z}q$。但是$q/2 \notin \mathbb{Z}q$，因为$q/2 = nq$推出$n = 1/2$。
:::

::: lean prop:modh-q-not-free
:::

@fig:modh-q-not-free展示了证明的思路。每个循环子模$\mathbb{Z}q$都不包含$q/2$，并且链$\mathbb{Z} \subset \tfrac12\mathbb{Z} \subset \tfrac14\mathbb{Z} \subset \cdots$在$\mathbb{Q}$内部永不停止。同样的证明表明，$\mathbb{Q}$在$\mathbb{Z}$上不是有限生成的（@exr:modh-q-not-free）。

::: figure fig:modh-q-not-free {fig=a4-modh-q-not-free width=0.8}
$\mathbb{Q}$的子模$\mathbb{Z}$、$\tfrac12\mathbb{Z}$、$\tfrac14\mathbb{Z}$和$\tfrac18\mathbb{Z}$，画在从$0$到$2$的区间的四个副本上。每一行都包含上一行的所有点，并在每两个相邻点之间多出一个中点。没有一行包含下一行的所有点。
:::

::: check chk:modh-free
1. 求$\mathbb{Z}^2$的子模$\{(a, b) \in \mathbb{Z}^2 : a + b \text{ is even}\}$的一个基。
2. $\begin{pmatrix} 2 & 3 \\ 1 & 2 \end{pmatrix}$是$\mathbb{Z}^2$的自同构吗？$\begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}$呢？
3. $\mathbb{Z}[x]$在$\mathbb{Z}$上是自由模吗？$\mathbb{Z}[\tfrac12]$（由分数$a/2^k$组成的集合）是自由模吗？
:::
