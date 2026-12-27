---
title: Zorn 引理
---

代数中用到选择公理的大多数证明并不构造良序。它们取一个极大对象：极大理想、极大无关集、序的极大扩张。Zorn 引理给出这样的对象。我们先为全序的子集下定义。

::: definition def:cho-chain (链)
设$(P, \le)$为一个偏序集。$P$中的一个**链**是子集$C \subseteq P$，使得对任意$x, y \in C$，都有$x \le y$或$y \le x$。
:::

::: lean def:cho-chain
:::

空集是链，只有一个元素的集合也是链。在全序中，每个子集都是链。@fig:cho-chain展示了$\{1, 2, 3\}$的子集中的一个链，以及它的两个上界。

::: figure fig:cho-chain {fig=f3-cho-chain width=0.55}
$\{1, 2, 3\}$的子集按包含关系排序。链$\emptyset \subseteq \{1\} \subseteq \{1, 2\}$用颜色标出。它的上界是$\{1, 2\}$和$\{1, 2, 3\}$，并用环标示。顶元是唯一的极大元。
:::

::: theorem thm:cho-zorn (Zorn 引理)
假设选择公理成立。设$(P, \le)$是偏序集，其中每个链都有上界。则$P$有极大元。
:::

我们称这个命题为 **Zorn 引理**。A2 第 1 章把它当作公理使用。空链也有上界，所以这个条件保证了$P$非空。

::: proof
假设 $P$ 没有极大元。设 $C$ 为一个链，$u$ 是 $C$ 的上界。由于 $u$ 不是极大元，存在 $v$ 使得 $u < v$，且 $v$ 是 $C$ 的严格上界：$c < v$，对每个 $c \in C$。因此，对每个链 $C$，$C$ 的严格上界集合 $U(C)$ 非空。

设$g$是$P$的非空子集上的选择函数。只要$\{x_\beta : \beta < \alpha\}$是链，就按超限递归取$x_\alpha = g(U(\{x_\beta : \beta < \alpha\}))$。对$\alpha$归纳可知它始终是链：每个$x_\alpha$都是前面各点的严格上界，所以对$\beta < \gamma$有$x_\beta < x_\gamma$。因此递归不会停止，$\alpha \mapsto x_\alpha$是单射。限制到 Hartogs 数$h(P)$上，就得到$h(P)$到$P$的单射，这与@thm:crd-hartogs矛盾。
:::

::: lean thm:cho-zorn
:::

@fig:cho-zorn-proof展示了证明中的攀升过程。它是@thm:cho-well-ordering的证明的另一种呈现：选择函数做出所有选择，递归依次跟随，Hartogs 定理使攀升停止。

::: figure fig:cho-zorn-proof {fig=f3-cho-zorn-proof width=0.75}
@thm:cho-zorn证明中的攀升过程。每个$x_\alpha$都是它前面各点的严格上界。在$\omega$处，点$x_n$构成链，$x_\omega$在它们上方。如果$P$没有极大元，攀升会一直进行到$h(P)$以下的所有序数。
:::

使用 Zorn 引理时，要验证每个链都有上界。对于按包含关系排序的集合族，链的并集通常是合适的候选。然后证明极大元就是你要的对象。对有限偏序集，不需要选择公理：下一个算法按某个顺序读入各点，并保留每个与已保留的所有点都可比的点。

::: algorithm alg:cho-maximal-chain (有限偏序集的极大链)
1. 输入：有限偏序集$(P, \le)$
2. 列出$P$中的点作为$p_1, \dots, p_n$
3. 令$C = \emptyset$
4. 对$i = 1, \dots, n$：若$p_i$与$C$中每个点可比，就把$p_i$加入$C$
5. 返回$C$
:::

结果是链，因为每个加入的点都与之前的点可比。它是极大的：循环拒绝的点$p_i$在第$i$步时与$C$中某点不可比，而该点一直留在$C$中。程序包`examples/F3/zorn`按线性扩张的顺序读入各点，即按第 7.5 节的@alg:cho-linear-extension：

```go file=examples/F3/zorn/zorn.go region=chain
var chain []int
for _, x := range LinearExtension(p) {
    ok := true
    for _, c := range chain {
        if !p.Comparable(x, c) {
            ok = false // x is not comparable to a point kept
            break
        }
    }
    if ok {
        chain = append(chain, x)
    }
}
return chain
```

在无穷偏序集中，同样的循环沿$P$的一个良序进行，而这个良序需要选择公理。这就是第 7.5 节的 Hausdorff 极大原理。

::: check chk:cho-zorn
1. 求集合$\{2, 3, 4, 5, 6, 7, 8, 9\}$按整除关系排序时的极大元。给出一个含三个元素的链。
2. 在$\omega$的通常序下，每个链都是自然数集合。哪些链在$\omega$中有上界？为什么 Zorn 引理不能应用？
3. 设$P$为$\omega$的有限子集构成的集合族，按包含关系排序。Zorn引理中的哪个假设不成立？
:::
