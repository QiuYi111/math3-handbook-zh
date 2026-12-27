---
title: 素理想避让与高度
---

环是可交换的，且$1$在其中。本章的许多证明常需要一个理想中的元素，它不在有限多个素理想中。**素理想避让引理**说明了这样的元素何时存在。

::: proposition prop:kpit-avoidance (素理想避让)
设$\mathfrak{p}_1, \dots, \mathfrak{p}_n$是环$A$的素理想，$I$是理想，且$I \subseteq \mathfrak{p}_1 \cup \dots \cup \mathfrak{p}_n$。则对某个$i$有$I \subseteq \mathfrak{p}_i$。等价地，若对每个$i$都有$I \not\subseteq \mathfrak{p}_i$，则存在$a \in I$不在任何$\mathfrak{p}_i$中。
:::

::: proof
我们对$n$归纳证明第二种形式。$n = 1$时无需证明。设$n \ge 2$，并假设对每个$i$都有$I \not\subseteq \mathfrak{p}_i$。对除$\mathfrak{p}_i$以外的其余$n - 1$个素理想应用归纳法，可知存在$a_i \in I$，它不在任何$\mathfrak{p}_j$中（$j \neq i$）。若某个$a_i$也不在$\mathfrak{p}_i$中，则结论成立。否则，对每个$i$都有$a_i \in \mathfrak{p}_i$。令
$$ a = a_1 + a_2 a_3 \cdots a_n \in I . $$
乘积$a_2 \cdots a_n$位于素因子$\mathfrak{p}_1$之外，因为没有任何因数在其中，而$a_1 \in \mathfrak{p}_1$。所以$a \notin \mathfrak{p}_1$。对于$j \ge 2$，乘积位于$\mathfrak{p}_j$中，而$a_1$不在其中，所以$a \notin \mathfrak{p}_j$。
:::

::: lean prop:kpit-avoidance
:::

证明用到了$\mathfrak{p}_i$都是素理想。若理想不是素理想，命题不成立（@exr:kpit-avoidance-fails）。@fig:kpit-avoidance展示了这两种情形。

::: figure fig:kpit-avoidance {fig=a7-kpit-avoidance width=0.75}
素理想避让。若理想$I$包含在三个素理想的并集中，则它包含在其中一个里。在（a）中，$I$不在三个素理想中的任何一个里，所以它不在它们的并集中：于是$I$中有元素$a$避开它们全部。在（b）中，$I$包含在$\mathfrak{p}_2$中。
:::

## 理想的高度

第一章定义素理想的高度为以它为终点的素理想链的长度的上确界（@def:prsp-height，@fig:kpit-height）。我们把它推广到所有理想。

::: figure fig:kpit-height {fig=a7-kpit-height width=0.6}
设素数$\mathfrak{p}$。一条以$\mathfrak{p}$结尾的链$\mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \mathfrak{p}_2 = \mathfrak{p}$的长度为$2$，即步数。左边的链$\mathfrak{p}_0' \subsetneq \mathfrak{p}$的长度为$1$。高度就是这类长度的最大值。
:::

::: definition def:kpit-ideal-height (理想的高度)
设$I$是环$A$的理想。理想$I$的**高度**是
$$ \operatorname{ht}(I) = \inf \{ \operatorname{ht}(\mathfrak{p}) : \mathfrak{p} \text{ prime}, \ I \subseteq \mathfrak{p} \} , $$
一个数$0, 1, 2, \dots$或$\infty$。当$I = A$时，这个集合为空，且$\operatorname{ht}(A) = \infty$。
:::

::: lean def:kpit-ideal-height
:::

若$\mathfrak{p} \subseteq \mathfrak{q}$都是素理想，则当$\mathfrak{p} \neq \mathfrak{q}$时，以$\mathfrak{p}$结尾的链可再加上$\mathfrak{q}$，所以$\operatorname{ht}(\mathfrak{p}) \le \operatorname{ht}(\mathfrak{q})$。因此对素理想$I$，该定义给出的就是@def:prsp-height的高度。由@prop:prsp-minimal-exist知，每个包含$I$的素理想都包含一个在$I$上极小的素理想。所以下确界可以对$I$的极小素理想来取。对真理想，下确界就是最小值，因为非空的取值集合$0, 1, \dots, \infty$有最小元素。在诺特环中，$I$上只有有限多个极小素理想（@thm:prsp-components及其后的说明）。

::: example ex:kpit-two-components (两个分支)
在域$k$上的$P = k[x, y, z]$中，理想$I = (xy, xz)$等于$(x) \cap (y, z)$。由@cor:nlst-polynomial-dimension和@prop:nlst-catenary知，它的极小素理想是$(x)$（高度$1$）和$(y, z)$（高度$2$）。所以$\operatorname{ht}(I) = 1$。零点集是一个平面和一条直线，高度反映的是较大的那个分支。
:::

对$k[x_1, \dots, x_n]$的单项式理想，可以找出它的极小素理想。包含一个单项式的素理想必包含它的某个变量。所以素理想$\mathfrak{p} \supseteq I$包含素理想$(T)$，其中$T$是$\mathfrak{p}$中出现的变量集合，且$T$与每个生成元相交。因此$I$的极小素理想就是$(T)$，其中$T$是满足条件的极小集合。理想$(T)$是素理想，其余环是$n - |T|$个变量的多项式环。所以由@eq:nlst-height-dim得$\operatorname{ht}((T)) = n - (n - |T|) = |T|$。

::: algorithm alg:kpit-monomial-height (单项式理想的极小素理想)
输入：$k[x_1, \dots, x_n]$中的单项式$m_1, \dots, m_r$。输出：$I = (m_1, \dots, m_r)$的极小素理想，以及$\operatorname{ht}(I)$。

1. 按大小顺序依次检查变量集合$T$。若集合$T$含有每个$m_j$的至少一个变量，且它不包含任何已保留的集合，就保留它。
2. 输出每个保留集合对应的素理想$(T)$，并把保留集合的最小大小作为$\operatorname{ht}(I)$。

若某个$m_j = 1$，则$I$是整个环，没有集合被保留，高度为$\infty$。算法要检查全部$2^n$个集合，所以只适合变量个数$n$较小的情况。
:::

```go file=examples/A7/height/height.go region=monomial-height
supp := make([]uint, len(gens)) // the variables of each generator, as a bit mask
for g, e := range gens {
    for i, a := range e {
        if a > 0 {
            supp[g] |= 1 << i
        }
    }
}
masks := make([]uint, 0, 1<<n)
for s := uint(0); s < 1<<n; s++ {
    masks = append(masks, s)
}
sort.SliceStable(masks, func(i, j int) bool { return bits.OnesCount(masks[i]) < bits.OnesCount(masks[j]) })
var found []uint
for _, s := range masks { // the sets of variables by size
    covers := true
    for _, g := range supp {
        if g&s == 0 { // the prime of s does not contain this generator
            covers = false
            break
        }
    }
    minimal := true
    for _, t := range found {
        if t&s == t { // a smaller prime lies inside
            minimal = false
            break
        }
    }
    if covers && minimal {
        found = append(found, s)
    }
}
```

`examples/A7/height/height_test.go`中的测试找出@ex:kpit-two-components的极小素理想$(x)$和$(y, z)$，以及$(xy, yz, xz)$的高度$2$。

## 高度与维数

不等式@prop:prsp-height-dim对每一个理想都成立。

::: proposition prop:kpit-height-dim (高度与维数)
对于环$A$的每一个真理想$I$，
$$ \operatorname{ht}(I) + \dim A/I \le \dim A . $$ {#eq:kpit-height-dim}
:::

::: proof
$A/I$中的素理想链$\mathfrak{q}_0 \subsetneq \dots \subsetneq \mathfrak{q}_s$对应于$A$中一条包含$I$的素理想链$\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_s$。于是$\dim A/\mathfrak{p}_0 \ge s$，且$\operatorname{ht}(I) \le \operatorname{ht}(\mathfrak{p}_0)$。由@prop:prsp-height-dim得$\operatorname{ht}(I) + s \le \operatorname{ht}(\mathfrak{p}_0) + \dim A/\mathfrak{p}_0 \le \dim A$。对所有链取上确界。
:::

::: lean prop:kpit-height-dim
:::

在域上的仿射整环$A$中，等号成立。事实上，@eq:nlst-height-dim给出每个素理想的$\operatorname{ht}(\mathfrak{p}) = \dim A - \dim A/\mathfrak{p}$。每个$A/I$中的素理想链都从一个包含$I$的极小素理想$\mathfrak{p}$的素理想开始。所以在这些$\mathfrak{p}$中，$\dim A/I$是最大的$\dim A/\mathfrak{p}$，$\operatorname{ht}(I)$是最小的$\operatorname{ht}(\mathfrak{p})$。在其他环中，不等式可能是严格的。在$A = k[x, y, z]/(xy, xz)$中，极大理想$\mathfrak{m} = (x - 1, y, z)$位于@ex:kpit-two-components的直线上，而不在平面上。所以$\operatorname{ht}(\mathfrak{m}) = 1$且$\dim A/\mathfrak{m} = 0$，而$\dim A = 2$。

::: check chk:kpit-avoidance
1. 在$k[x, y]$中，找出$(x, y)$中一个不在素理想$(x)$、$(y)$和$(x + y)$中的元素。
2. 求理想$(x^2, xy)$在$k[x, y]$中的高度。
:::
