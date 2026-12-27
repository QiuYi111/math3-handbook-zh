---
title: 有限偏序集上的计算
---

计算机无法在模型上构造一个一般滤子。但它可以完成构造的每一步；对于有限偏序集，它可以列出所有反链和所有正则开集。程序见`examples/F9/posets`。

## 一次构造过程的运行

一个条件的$\operatorname{Fn}(\omega, 2)$以三进制表示一个数字。在$k$位上的数字是$0$，如果$k$不在定义域内，是$1 + p(k)$，如果在定义域内。例如，$\{(1, 1)\}$的数字是$2 \cdot 3 = 6$。因此所有条件构成一个列表，我们可以取第一个满足所需条件的。不使用选择。

::: algorithm alg:fpos-generic (一个用于有限多个稠密集的滤子)
输入：一个条件$p_0$，以及$\operatorname{Fn}(\omega, 2)$中稠密集$D_1, \dots, D_n$的判定方法。输出：满足$p_k \in D_k$的条件$p_0 \ge p_1 \ge \dots \ge p_n$。

1. 集合 $p = p_0$。
2. 对于$k = 1, \dots, n$：
   1. 按编号顺序检查条件$q$，停在第一个满足$q \le p$且满足$q \in D_k$的条件$q$处；
   2. 令$p = q$，并输出$p$作为$p_k$。
:::

每一次搜索都会终止，因为$D_k$是稠密的。滤波器是$\{q : p_n \le q\}$。对于无穷多个稠密集，相同的步骤会产生一个没有终点的序列。在程序`Decode(n, 2)`中，条件是数字`n`。

```go file=examples/F9/posets/cohen.go region=generic
p := start
for _, d := range dense {
    n := 0
    for !Decode(n, 2).Extends(p) || !d.Has(Decode(n, 2)) {
        n++
    }
    p = Decode(n, 2)
    run = append(run, p)
}
```

对于@ex:fpos-run中的五个要求，程序给出了那里的表格，从$\emptyset$到$110001$。

## 反链与正则开集

在有限偏序集中，我们给条件编号，并把一个条件集合存储为一个数，用它的二进制位表示哪些条件属于该集合。对于每个条件$p$，令$n(p) = \{q \in \mathbb{P} : q \perp p\}$。

为了列出反链，我们按编号顺序加入条件。对于反链$a$，我们维护由所有与$a$中每个成员都不相容的条件组成的集合`free`。它是所有集合$n(p)$对$p \in a$取交集的结果。该反链是极大反链，当且仅当`free`为空。

```go file=examples/F9/posets/posets.go region=antichains
// a is an antichain, free is the set of the conditions that are incompatible with each member of a.
var grow func(a, free uint64, from int)
grow = func(a, free uint64, from int) {
    visit(a, free == 0)
    for p := from; p < P.Len(); p++ {
        if free>>p&1 == 1 {
            grow(a|1<<p, free&neg[p], p+1)
        }
    }
}
grow(0, P.All(), 0)
```

正则开集来自相同的集合 $n(p)$。

::: proposition prop:fpos-regular-open-finite (由不相容条件产生的正则开集)
设$\mathbb{P}$为强迫偏序集。集合$U \subseteq \mathbb{P}$是正则开集，当且仅当对某个$A \subseteq \mathbb{P}$有$U = \{q \in \mathbb{P} : q \perp a \text{ for all } a \in A\}$。
:::

::: proof
如果$U$是正则开集，则$U = \neg W$对$W = \neg U$成立（@lem:fpos-regular-open），且$\neg W = \{q : q \perp a \text{ for all } a \in W\}$。现在设$A$为任意集合。一个条件与所有$a \in A$都不相容，当且仅当它与$\mathord{\downarrow} A$的所有元素都不相容。所以对于$A$，其集合为$\neg \mathord{\downarrow} A$，而这是正则开集。
:::

程序从整个偏序集开始，即不取任何集合的交，然后依次对每个$p$加入它与$n(p)$的交。

```go file=examples/F9/posets/posets.go region=regular
list := []uint64{P.All()}
seen := map[uint64]bool{P.All(): true}
for p := range P.Down {
    n := P.Neg(p)
    for _, a := range list { // the sets that the conditions before p give
        if b := a & n; !seen[b] {
            seen[b] = true
            list = append(list, b)
        }
    }
}
```

| 偏序集 | 条件数 | 反链数 | 极大反链数 | 正则开集数 | 原子数 |
|---|---|---|---|---|---|
| $\{\mathbb{1}, a, b\}$与$a \perp b$ | 3 | 5 | 2 | 4 | 2 |
| $\operatorname{Fn}(1, 3)$ | 4 | 9 | 2 | 8 | 3 |
| 高度为 2 的二叉树 | 7 | 26 | 5 | 16 | 4 |
| $\operatorname{Fn}(2, 2)$ | 9 | 35 | 8 | 16 | 4 |
| $\operatorname{Fn}(3, 2)$ | 27 | 2089 | 154 | 256 | 8 |

反链的计数包括空集和单元素反链。高度为2的树与$\operatorname{Fn}(2, 2)$有相同的完备化，正如第4.7节所预言的，但它的反链不同。

每一行中，正则开集的个数是$2^a$，其中$a$是原子的个数。这对每个有限偏序集都成立，因为有限布尔代数是其原子集合的所有子集构成的代数。对于有限偏序集，每个一般滤子都属于一个原子，且所有一般滤子都在$M$中。新对象只来自无限偏序集。

::: check chk:fpos-computing
1. $\operatorname{Fn}(\omega, 2)$的哪个条件对应数字19？哪个数字对应$\{(0, 1), (2, 0)\}$？
2. 在偏序集$\{\mathbb{1}, a, b\}$且$a \perp b$中，给出集合$n(\mathbb{1})$、$n(a)$、$n(b)$及它们的全部交集。
3. 为什么在一般情况下，如果某个$D_k$不稠密，算法就不会停止？
:::
