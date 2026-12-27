---
title: 加法与乘法
---

两个自然数之和计算两个不相交集合的元素总数，两个自然数之积计算配对（有序对）的个数。同样的定义对任意两个基数都适用。本节给出这些定义，证明它们的运算规律，并说明$\aleph_0 + \aleph_0 = \aleph_0 \cdot \aleph_0 = \aleph_0$，且给出一个显式的双射。

## 定义

两个集合$A$和$B$可能有公共元素，因此我们首先使它们互不相交。集合$A \times \{0\}$和$B \times \{1\}$是集合$A$和$B$的副本，二者没有公共元素，如@fig:crd-disjoint-union所示。

::: figure fig:crd-disjoint-union {fig=f3-crd-disjoint-union width=0.85}
和$\kappa + \lambda$是不相交并集的大小（元素个数）。集合$A$和$B$都有点$c$，所以它们的并集有6个点。副本$A \times \{0\}$和$B \times \{1\}$不相交，它们的并集有$3 + 4 = 7$个点。
:::

::: definition def:crd-sum (两个基数之和)
对于基数$\kappa$和$\lambda$，其和是

$$
\kappa + \lambda = |(\kappa \times \{0\}) \cup (\lambda \times \{1\})|.
$$

此运算称为**基数加法**。
:::

::: lean def:crd-sum
:::

::: definition def:crd-product (两个基数的乘积)
对于基数$\kappa$和$\lambda$，其乘积是$\kappa \cdot \lambda = |\kappa \times \lambda|$。这个运算称为**基数乘法**。
:::

::: lean def:crd-product
:::

两个集合都有不依赖选择公理的良序。集合$(\kappa \times \{0\}) \cup (\lambda \times \{1\})$是第5章的有序和，它把$\kappa$的副本放在前面。乘积$\kappa \times \lambda$具有@prop:wo-lex-product中的字典序。所以这两个基数存在。作为序数，这些良序的类型分别是第5章中的$\kappa + \lambda$和$\lambda \cdot \kappa$，而这两个基数就是这些序数的大小。

::: pitfall
本章中，基数之间的$+$和$\cdot$指的是@def:crd-sum和@def:crd-product所定义的运算，而$\kappa^\lambda$是@def:crd-power所定义的幂。第5章的序数运算对同样的集合给出不同的结果。作为序数，$\omega + 1 \ne 1 + \omega$；而作为基数，$\aleph_0 + 1 = 1 + \aleph_0 = \aleph_0$。公式中使用序数运算时，文中会说明。
:::

这些定义与我们所用的集合无关。若$A \approx \kappa$且$B \approx \lambda$，并且$A$和$B$不相交，那么在每一部分上取双射就得到$A \cup B \approx (\kappa \times \{0\}) \cup (\lambda \times \{1\})$。所以$|A \cup B| = \kappa + \lambda$。同样地，$|A \times B| = \kappa \cdot \lambda$。

对有限基数，这两种运算就是自然数的加法和乘法。证明对$n$归纳：$m + 0 = m$，再向大小为$m + n$的集合中添加一个元素，就得到大小为$m + n + 1$的集合。积可由和推出，因为$m \times (n + 1)$是$m \times n$与$m \times \{n\}$的不相交并集。

## 运算律

::: proposition prop:crd-laws (基数算术的运算律)
对所有基数 $\kappa$、$\lambda$ 和 $\mu$：

1. $\kappa + \lambda = \lambda + \kappa$ 和 $\kappa \cdot \lambda = \lambda \cdot \kappa$；
2. $(\kappa + \lambda) + \mu = \kappa + (\lambda + \mu)$ 和 $(\kappa \cdot \lambda) \cdot \mu = \kappa \cdot (\lambda \cdot \mu)$；
3. $\kappa \cdot (\lambda + \mu) = \kappa \cdot \lambda + \kappa \cdot \mu$;
4. $\kappa + 0 = \kappa$，$\kappa \cdot 1 = \kappa$和$\kappa \cdot 0 = 0$；
5. 如果$\kappa \le \kappa'$和$\lambda \le \lambda'$，那么$\kappa + \lambda \le \kappa' + \lambda'$和$\kappa \cdot \lambda \le \kappa' \cdot \lambda'$。
:::

::: proof
每一部分都给出了定义中两个集合之间的一个双射或单射。

1. 映射$(x, 0) \mapsto (x, 1)$、$(y, 1) \mapsto (y, 0)$是两个不相交并集之间的双射。映射$(x, y) \mapsto (y, x)$是从$\kappa \times \lambda$到$\lambda \times \kappa$的双射。
2. 两个和都是三个互不相交的集合$\kappa$、$\lambda$、$\mu$的并集的大小。两个积都是三元组的集合的大小，因为$((x, y), z) \mapsto (x, (y, z))$是双射。
3. 对于不相交的$B$和$C$，集合$\kappa \times (B \cup C)$是$\kappa \times B$与$\kappa \times C$的不相交并集。
4. 空集不添任何元素，$\kappa \times 1 = \kappa \times \{0\}$是$\kappa$的一个副本，并且$\kappa \times \emptyset = \emptyset$。
5. 这里$\kappa \subseteq \kappa'$和$\lambda \subseteq \lambda'$，所以对$\kappa$和$\lambda$而言，每个集合都是对$\kappa'$和$\lambda'$而言的相应集合的子集。@prop:crd-compare的第2部分结束了证明。
:::

::: lean prop:crd-laws
:::

自然数的两个法则失效。没有消去律：$1 + \aleph_0 = 2 + \aleph_0$而$1 \ne 2$。严格的不等式也不成立：$1 < 2$，但$1 + \aleph_0 = 2 + \aleph_0$。因此，无限基数没有减法，也没有除法。

## 可数和与可数积

偶数与奇数是两个互不相交的$\omega$的副本，它们的并集为$\omega$。所以$\aleph_0 + \aleph_0 = \aleph_0$。对于积，我们需要从$\omega \times \omega$到$\omega$的一个双射。F1 用对角线来计数$\mathbb{N} \times \mathbb{N}$。下面的算法把这个计数写成公式。

::: algorithm alg:crd-cantor-pairing (康托尔配对函数)
1. 输入：一对自然数$(x, y)$
2. 设$d = x + y$为这对数的对角线。
3. 返回 $d(d + 1)/2 + y$
:::

对角线$0, 1, \dots, d - 1$上共有$1 + 2 + \dots + d = d(d + 1)/2$对。在对角线$d$上，数对$(x, y)$排在第二个坐标更小的$y$个数对$(d, 0), (d - 1, 1), \dots$之后。所以第3行给出$(x, y)$在@fig:crd-pairing的列举中的位置，该映射是从$\omega \times \omega$到$\omega$的双射。程序包`examples/F3/pairing`计算它，并利用$8z + 1$的平方根求逆得到$d$：

```go file=examples/F3/pairing/pairing.go region=cantor
d := x + y           // the diagonal of the pair
return d*(d+1)/2 + y // the pairs of earlier diagonals, then y
```

::: figure fig:crd-pairing {fig=f3-crd-pairing width=0.5}
在$\omega \times \omega$上的康托尔配对函数。数对逐条对角线列出，从$x$轴向上到$y$轴。对角线$x + y = d$上有$d + 1$对，$(x, y)$的位置是$d(d + 1)/2 + y$。
:::

程序包的测试检验了该映射及其逆映射对每个$z < 10^6$都互为逆运算，并在一张$1000 \times 1000$个数对的网格上做了检验。因此$\aleph_0 \cdot \aleph_0 = \aleph_0$。由这些法则，依据@prop:crd-laws的第5部分，对每个自然数$n \ge 1$都有$\aleph_0 \cdot n = \aleph_0$和$\aleph_0 + n = \aleph_0$。

::: example ex:crd-rationals (有理数)
每个有理数都可写成$\pm p/q$的形式，其中$p$和$q \ge 1$是自然数。所以$\mathbb{Q}$是$2 \times \omega \times \omega$的像，并且具有至多$2 \cdot \aleph_0 \cdot \aleph_0 = \aleph_0$个元素的良序关系。由于$\omega \subseteq \mathbb{Q}$，我们得到$|\mathbb{Q}| = \aleph_0$。
:::

::: check chk:crd-arithmetic
1. 以基数计算$3 + 4$、$3 \cdot \aleph_0$和$\aleph_0 + \aleph_1$，最后一题用$\aleph_1 \le \aleph_0 + \aleph_1 \le \aleph_1 + \aleph_1$。
2. 找出$(2, 3)$在康托尔列表中的位置，以及位置$12$对应的数对。
3. 给出一个序数$\alpha$，使序数和$\alpha + 1$与基数和$|\alpha| + 1$不同。
:::
