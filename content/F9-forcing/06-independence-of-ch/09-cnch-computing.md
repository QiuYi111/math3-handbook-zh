---
title: 计算
---

本章有两个有限的部分，程序可以检验它们：在有限族中寻找Δ-系统，以及对两行的密度论证。这些程序在`examples/F9/cohen`中。无限部分，即 ccc 性质和基数的保持，在任何有限偏序集中都看不出来。在有限偏序集中，每条反链都是有限的。

## 找一个Δ-系统

如何在许多集合中找出三个有共同根的集合？我们可以检验所有三元组。但知道Δ-系统的两个成员后，Δ-系统就确定了：它们的交集就是根。所以我们遍历所有数对。

::: algorithm alg:cnch-delta (找一个Δ-系统)
输入：一个由不同有限集合组成的有限列表$F$，以及一个数$k \ge 2$。输出：$F$中构成Δ-系统的$k$个成员，或回答“无”。

1. 对$F$中每一对不同的成员$A, B$：
   1. 设 $R = A \cap B$；
   2. 设$F_R$为包含$R$的$F$的成员列表；
   3. 寻找$F_R$中的$k$个成员，使它们的剩余部分$X \setminus R$两两不相交：依次选取成员，跳过剩余部分与已用点相交的成员，没有可选成员时返回；
   4. 如果有这样的成员，就输出它们并停止。
2. 输出“无”。
:::

*为何正确。* 如果第1.4步输出$k$个集合，则它们都包含$R$，且其余部分两两不相交。所以任意两个集合的交集是$R$。反之，设$F$中的$k$个成员构成以$S$为根的Δ-系统。当数对$A, B$由其中两个集合组成时，则$R = S$。所有$k$个集合都在$F_R$中，且它们的剩余部分互不相交。第1.3步的搜索遍历了所有选择，所以能找到这些集合或其他集合。

在程序中，位于$0, \dots, 63$中的点集用一个64位的词表示。交集是操作`&`。下面，第一个循环是步骤1，函数`petals`是步骤1.3。它的参数`used`保存根以及所有被选集合的点。

```go file=examples/F9/cohen/cohen.go region=delta
// Delta looks for k members of the family that form a Δ-system. The members of the family must be
// pairwise different, and k is at least 2. It returns the members and true, or nil and false.
func Delta(family []Set, k int) ([]Set, bool) {
    for i, a := range family {
        for _, b := range family[i+1:] {
            root := a & b
            var with []Set
            for _, s := range family {
                if s&root == root {
                    with = append(with, s)
                }
            }
            if found, ok := petals(with, root, root, k); ok {
                return found, true
            }
        }
    }
    return nil, false
}

// petals picks k sets from the list whose rests outside the root are pairwise disjoint.
// The set used contains the root and all points of the sets that are already picked.
func petals(list []Set, root, used Set, k int) ([]Set, bool) {
    if k == 0 {
        return nil, true
    }
    for i, s := range list {
        if s&used != root {
            continue
        }
        if rest, ok := petals(list[i+1:], root, used|s, k-1); ok {
            return append(rest, s), true
        }
    }
    return nil, false
}
```

寻找两两不相交的集合通常是困难的问题，步骤1.3可能耗时随$k$指数增长。对于本节中小规模的$k$，这并不重要。

## 族可以有多大？

对于点对，第6.2节的第一页曾经手动给出了答案：六个点对可以不含由三个成员组成的Δ-系统，七个点对则不行。程序验证了这两点。对于两个三角形，程序回答“无”。对于七个点对，程序在忽略点的名称的情况下逐个构造所有族，三代成员一旦构成Δ-系统就停止。没有族能达到七个点对。

对于三元组，最大的数是$20$，这里有一个这种规模的家族。取这些点上的十个三元组$0, \dots, 5$：
$$ 012,\ 013,\ 024,\ 035,\ 045,\ 125,\ 134,\ 145,\ 234,\ 235 . $$ {#eq:cnch-ten}

::: example ex:cnch-twenty (二十个三元组)
我们手动检验这十个三元组：其中任意三个都不构成Δ-系统。

- *空根。* 这十个三元组中任意两个都相交：$012$的补集是$345$，而它不在列表中。对其他九组也是如此。
- *一点为根。* 包含$0$的三元组，其剩余部分是$12, 13, 24, 35, 45$。它们是循环$1 - 2 - 4 - 5 - 3 - 1$的边。在五点循环的任意三条边上，总有两条相交。在每个其他点上也同样如此。
- *两点为根。* 每一对点恰好属于十个三元组中的两个：$10 \cdot 3 = 30 = 2 \cdot 15$。

现在在六个新点上取这十个三元组的第二个副本。在这$20$个三元组中任取三个，必有两个属于同一副本，而这两个相交。所以根不是空的，于是三个都在同一副本中。所以这$20$个三元组组成的族不含由三个成员组成的Δ-系统，程序的结果与此一致。如果再加入任何其他三元组，就会出现这样一个Δ-系统。
:::

这个$20$是最大的数，由 Abbott 和 Gardner [@abbottgardner1969] 证明。对于一般的$k$和大小为$w$的集合，Paul Erdős 和 Richard Rado 给出了一个界限：超过$w!\,(k - 1)^w$个大小为$w$的集合中，必含一个由$k$个成员组成的Δ-系统 [@erdosrado1960]。其证明是我们的情形1和情形2的有限形式。当$w = 2$和$k = 3$时，界限是$8$；当$w = 3$时，界限是$48$。精确值$6$和$20$更小。

## 能察觉差异的条件

考虑$n$行$m$列上的条件偏序集$\operatorname{Fn}(n \times m, 2)$，其中$n \ge 2$。每个位置有三种可能：$0$、$1$或没有。所以共有$3^{nm}$个条件。其中有多少个能确定第$0$行和第$1$行不同？

我们数其余的。在一列中，两行有$3 \cdot 3 = 9$种可能的状态。只有状态$(0, 1)$和$(1, 0)$显示差异。如果$m$列中每一列都是其余$7$种状态之一，这个条件就不显示差异。其他行不受限制。所以我们要的数目是
$$ (9^m - 7^m) \cdot 3^{(n - 2) m} , $$ {#eq:cnch-count}
它是所有条件中的部分$1 - (7 / 9)^m$。

| 列数 $m$ | $n = 2$ 的条件 | 它们判定$g_0 \ne g_1$ | 比例 |
|---:|---:|---:|---:|
| 1 | 9 | 2 | 0.222 |
| 2 | 81 | 32 | 0.395 |
| 10 | 3486784401 | 3204309152 | 0.919 |

该程序对小$n$和小$m$把公式与所有条件的计数作比较。当$m$增大时，这个比例趋于$1$。但它永远不会等于$1$：空条件对每个$m$都不作判定。

::: pitfall
“大多数条件判定这两行不同”和“判定两行不同的条件是稠密的”是两个不同的说法。第二种说法是：*每个*条件都有这种类型的延拓。列数有限时它是错的：一个条件可以在两行里填满相同的值。只有列数无限时，才总有一列是空的。
:::

::: check chk:cnch-computing
1. 对$k = 3$和列表$\{1, 2\}, \{1, 3\}, \{2, 3\}, \{1, 4\}$手动运行@alg:cnch-delta。它在哪一对处停止？
2. 在@eq:cnch-ten中，把包含点$5$的三元组的剩余部分写成一个循环。
3. $\operatorname{Fn}(3 \times 2, 2)$中有多少个条件判定$g_0 \ne g_1$？
4. $\operatorname{Fn}(2 \times m, 2)$中有多少个条件在同一个偏序集中没有判定$g_0 \ne g_1$的延拓？
:::
