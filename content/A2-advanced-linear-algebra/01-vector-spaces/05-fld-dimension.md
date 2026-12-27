---
title: 维数
---

A1证明了有限维空间的两组基所含向量个数相同（@thm:dimension-well-defined）。该证明用到了交换引理（@thm:exchange），它只做加法、减法和除以非零标量的运算，所以在任何域上都成立。本节把这一结果推广到无限基：用基数代替向量个数；然后计算有限域上各空间的子空间个数。

## 两组基的大小相同

::: theorem thm:fld-dimension-invariant (维数不变性)
任何一个向量空间的两个基都具有相同的基数。
:::

::: proof
设$(b_i)_{i \in I}$和$(c_j)_{j \in J}$是$V$的基。如果其中一个是有限的，那么$V$是有限维的；由交换引理，另一个基所含向量的个数至多为前者的个数，再由A1即得结论。所以下面设$I$和$J$都是无限的。

每一个$c_j$都是有限个$b_i$的组合。设$I_j$为其中出现的所有$i$组成的有限集。我们要证明：所有$I_j$的并集就是整个$I$。设$i_0$是并集之外的一个指标。每个$c_j$都是满足$i \neq i_0$的那些$b_i$的线性组合。因此，所有$c_j$所张成的空间也是如此，而该空间就是$V$，于是$b_{i_0}$也是这样。于是$b_{i_0}$成了基中其他向量的线性组合，这与线性无关性矛盾。

所以$I$是有限个集合$I_j$的并集，其中$j$取遍$J$。把每个$I_j$的元素编号为$1, 2, \dots$。对每个$i$∈$I$，选取一个$j$，使$i$∈$I_j$，并令$m$为$I_j$中$i$的个数。映射$i \mapsto (j, m)$从$I$到$J \times \mathbb{N}$是单射，所以$I$的基数不超过$J \times \mathbb{N}$的基数。对无限集$J$来说，集合$J \times \mathbb{N}$与$J$的基数相同。对可数集$J$来说，这就是 F1 中的@prop:card-product-countable。对更大的集合，集合论中有一个定理，同样用到选择公理，我们直接引用它。所以$|I| \le |J|$。由对称性$|J| \le |I|$，再由施罗德-伯恩斯坦定理（@thm:schroeder-bernstein）得出$|I| = |J|$。
:::

::: lean thm:fld-dimension-invariant
:::

这个公共的维数就是$V$的维数$\dim V$，如@def:dimension所示。当基是无限集时，称该空间是**无限维**的。于是$\dim V$是一个无限基数：$F[x]$的维数是可数的，等于$\mathbb{N}$的基数；而由@prop:fld-sequences-no-countable-basis，空间$\mathbb{Q}^{\mathbb{N}}$不是。本卷的大部分内容在有限维中展开，那里的维数是数$n$，并且$V$是$F^n$的一个复制品。

维数依赖于数域。作为$\mathbb{C}$上的空间，$\mathbb{C}$以$1$为基，所以维数是 1。作为$\mathbb{R}$上的空间，它以$1$、$i$为基，维数是 2。当需要强调数域时，我们把它写成下标：
$$ \dim_{\mathbb{C}} \mathbb{C} = 1 , \qquad \dim_{\mathbb{R}} \mathbb{C} = 2 , \qquad \dim_{\mathbb{Q}} \mathbb{Q}(\sqrt{2}) = 2 . $$

## 有理数域上的实数空间

空间$\mathbb{R}$在$\mathbb{Q}$上是无限维的，而且还有更强的结论。

::: proposition prop:fld-r-over-q (实数在有理数域上的维数是不可数的)
$\mathbb{R}$在$\mathbb{Q}$上的每一个基都是不可数的。
:::

::: proof
假设$\mathbb{R}$在$\mathbb{Q}$上有一个有限或可数的基。那么@prop:fld-sequences-no-countable-basis的证明将表明$\mathbb{R}$是可数的。前$n$个向量的组合，对每个$n$都构成一个可数集，于是$\mathbb{R}$将是这些集合的可数并。但由康托尔对角线论证（@thm:cantor-diagonal），$\mathbb{R}$是不可数的。
:::

::: lean prop:fld-r-over-q
:::

有限的几个实数只能张成$\mathbb{R}$的一小部分，但这一小部分可以是稠密的。@fig:fld-q-span展示了$1$和$\sqrt{2}$所张成的空间的情况。

::: figure fig:fld-q-span {fig=a2-fld-q-span width=0.95}
$[0, 1]$中形如$a + b\sqrt{2}$的数，其中整数$a$和$b$满足$|b| \le 1$；$3$、$8$、$20$各占一行。它们彼此越来越接近。$1$和$\sqrt{2}$在$\mathbb{Q}$上张成的空间在直线上是稠密的，但它是可数的，所以几乎漏掉了每一个实数。
:::

## 有限域上的子空间计数

在含有$q$个元素的有限域$\mathbb{F}_q$上，空间$\mathbb{F}_q^n$是有限集，共有$q^n$个向量，我们可以数它的子空间。$\mathbb{F}_3$上的平面中的直线是第一个例子：$\mathbb{F}_3^2$有 4 个一维子空间。

::: proposition prop:fld-count-subspaces (子空间的数量) {lean="none: Mathlib has no count of the subspaces of a given dimension of a finite vector space, the Gaussian binomial coefficient"}
设$q$为有限域$F$中元素的个数。那么$F^n$中维数为$k$的子空间的个数是
$$ \binom{n}{k}_{q} = \frac{(q^n - 1)(q^n - q) \cdots (q^n - q^{k - 1})}{(q^k - 1)(q^k - q) \cdots (q^k - q^{k - 1})} . $$ {#eq:fld-gaussian-binomial}
:::

::: proof
用两种方法数$F^n$中线性无关向量的列表$(v_1, \dots, v_k)$。第一种是直接数。$v_1$可以是$q^n - 1$个非零向量中的任意一个。当$v_1, \dots, v_j$已经选好并且线性无关时，它们张成的空间有$q^j$个向量，$v_{j + 1}$可以取该空间之外的任意向量，所以有$q^n - q^j$种选择。这样得到分子。

第二种方法：每个含$k$个向量的线性无关列表，都是它张成的子空间的一组基，而这子空间是$k$维的。每个$k$维子空间都是$F^k$的一个复制品，所以用同样的计数方法，取$n = k$，就得到它的有序基的个数，即分母。因此，列表的个数等于子空间的个数乘以分母。
:::

数@eq:fld-gaussian-binomial称为[Gaussian binomial coefficient]{.idx}（高斯二项式系数）。它是关于$q$的多项式，在$q = 1$时变成普通的二项式系数$\binom{n}{k}$（@stanley2012，第 1.7 节）。例如当$n = 4$、$k = 2$、$q = 2$时：
$$ \binom{4}{2}_{2} = \frac{(16 - 1)(16 - 2)}{(4 - 1)(4 - 2)} = \frac{15 \cdot 14}{3 \cdot 2} = 35 . $$
所以$\mathbb{F}_2^4$有 35 个过原点的平面。Go 程序计算了这个公式，并用穷举法验证：它遍历所有由$k$个向量组成的列表，保留秩为$k$的列表，再统计它们有多少种不同的简化行阶梯形。两个列表张成同一个子空间，当且仅当它们对应的矩阵有相同的简化行阶梯形。

```go file=examples/A2/field/count.go region=gaussian
num, den := int64(1), int64(1)
qn, qk, qi := pow(q, n), pow(q, k), int64(1)
for i := 0; i < k; i++ {
    num *= qn - qi // choices for the next vector of a basis of the subspace
    den *= qk - qi // bases of one subspace of dimension k
    qi *= q
}
return num / den
```

```go file=examples/A2/field/count.go region=count
seen := map[string]bool{}
total := pow(p, n*k) // the number of lists of k vectors in F_p^n
for code := int64(0); code < total; code++ {
    a := make([][]int64, k)
    c := code
    for i := range a { // read the list from the digits of code in base p
        a[i] = make([]int64, n)
        for j := range a[i] {
            a[i][j] = c % p
            c /= p
        }
    }
    r, piv := RREF[int64](f, a)
    if len(piv) == k {
        seen[fmt.Sprint(r)] = true
    }
}
return len(seen)
```

穷举法要检查$q^{nk}$个列表，其中$2^{18}$是当$q = 2$、$n = 6$、$k = 3$时的数目；而公式只需$k$步。测试对十一组$(q, n, k)$比较了这两种方法。

::: check chk:fld-dimension
1. $\dim_{\mathbb{R}} \mathbb{C}^3$是多少？$\dim_{\mathbb{Q}} \mathbb{Q}(\sqrt{2})^2$是多少？
2. $\mathbb{F}_2^3$中过原点的直线有多少条？平面有多少个？
3. 由有理数$a$和$b$组成的数集$a + b\sqrt{2}$是可数的吗？
:::
