---
title: 稀疏集合
---

假设对稀疏集$S$（@def:npcr-tally）有$\mathrm{SAT} \le_p S$。那么该归约把长度为$n$的指数多个可满足公式映射到多项式多个词上。所以它常常给不同公式相同的词，而且取值相同的两个公式要么都可满足，要么都不可满足。

::: theorem thm:npcr-mahaney (马哈尼) {lean="none: not in Mathlib"}
如果$\mathrm{P} \neq \mathrm{NP}$，那么没有稀疏集是NP难的。也就是说，如果对稀疏集$S$有$\mathrm{SAT} \le_p S$，那么$\mathrm{P} = \mathrm{NP}$。
:::

这是**马哈尼定理**[@mahaney1982]。我们采用M. 大仓和O. 渡边的更短证明[@ogiwarawatanabe1991]。集合$S$不必属于$\mathrm{NP}$。只要它的多项式存在就够了。

## 关于左边的问题

含有$m$个变量的公式$\varphi$的赋值是$\{0, 1\}^m$中的词，我们按数字从左到右给它们排序。对$\varphi$问一个问题，得到的只是$S$中的一个词，或者不在$S$中，我们没有东西可比较。所以我们对每个赋值各问一个问题。

::: definition def:npcr-left-set (左集) {lean="none: not in Mathlib"}
$\mathrm{SAT}$的**左集**$\mathrm{Left}$由满足以下条件的对$\langle \varphi, a \rangle$组成：使$\varphi$有满足赋值$b \leq a$。这里$\varphi$是一个含$m$个变量的公式，$a, b \in \{0, 1\}^m$按二进制数比较。
:::

集合$\mathrm{Left}$属于$\mathrm{NP}$，因为$b$是证书。设$\varphi$是可满足的，并设$a^*$是它最左的满足赋值。那么$\langle \varphi, a \rangle \in \mathrm{Left}$当且仅当$a \geq a^*$。所以$a^*$左边的答案都是“否”，从$a^*$起答案都是“是”，如@fig:npcr-left-set所示。我们想找出这个分界点。

::: figure fig:npcr-left-set {fig=d14-npcr-left-set width=0.95}
@ex:npcr-pruning的公式（示例$32$）的赋值。满足的赋值带圆环。左集由实心点组成，答案为“是”：从最左的满足赋值$a^* = 01101$起的所有赋值。
:::

现在设$S$是稀疏的，对应的多项式为$p$，并且设$\mathrm{SAT} \le_p S$。那么$\mathrm{Left} \le_p S$可由函数$f$实现，满足$|f(w)| \leq q(|w|)$，其中$q$是多项式，我们取它单调不减。对固定的$\varphi$，称$f(\langle \varphi, a \rangle)$为$a$的*标签*。对$\varphi$，所有标签的长度不超过$q(N)$，其中$N$是$\langle \varphi, a \rangle$的长度。所以$a \geq a^*$的标签至多是$B = p(q(N))$个不同的词，都在$S$中。$a < a^*$的标签不在$S$中。我们无法判断一个标签是否在$S$中，但能比较标签。

## 剪枝搜索

我们为$a^*$的前$l$个字母建立候选表，其中$l = 0, 1, \dots, m$。含$l$个字母的词$u$对应所有以$u$开头的赋值。这个区间的右端是$u1^{m-l}$，我们给$u$标上其右端点的标签。

::: algorithm alg:npcr-pruning (寻找满足条件的最左侧赋值)
从仅包含空词的列表开始。对于$l = 1, \dots, m$执行以下操作。

1. *拆分。* 将列表中的每个$u$替换为$u0$和$u1$。
2. *标签相同的情况*。如果列表中的几个词具有相同的标签，仅保留最左边的那个。
3. 太多。如果剩余单词数超过$B$个，仅保留最右边的$B$个。

最后检查列表中的每个赋值。如果有一个满足$\varphi$，回答“是”，否则回答“否”。
:::

::: lemma lem:npcr-pruning (剪枝永远不会丢失最左的赋值) {lean="none: tested in the program"}
设$\varphi$可满足。每一轮$l$之后，列表中都包含$a^*$的前$l$个字母组成的词$u^*$。
:::

::: proof
我们对$l$作归纳。拆分后，$u^*$在列表中。$u^*$的右端至少是$a^*$，所以它的标签在$S$中。

*标签相同。* 假设第2步删掉了$u^*$。那么列表中有词$u' < u^*$与它有相同的标签，所以$u'$的标签在$S$中。由归约，$u'$的右端至少是$a^*$。但$u'$的区间在$u^*$的区间左边，而后者包含$a^*$。所以$u'$的右端小于$a^*$，矛盾。

*太多了。* 第二步之后，列表中的所有标签都不同。列表中末尾为$u \geq u^*$的词，其右端至少位于$a^*$，因此它们的标签在$S$中。这样的标签最多有$B$个，所以这样的词最多有$B$个。它们是列表中最靠右的词，而$u^*$就是其中之一。所以第三步会保留它。
:::

::: proof (@thm:npcr-mahaney的)
运行@alg:npcr-pruning。每一轮它最多计算$2B$个标签，最后最多检验$B$个赋值。数$B$是$\varphi$长度的多项式，计算一个标签的时间也是。如果$\varphi$可满足，根据引理，最后一个列表包含$a^*$，于是回答为是。如果$\varphi$不可满足，没有检验会成功，于是回答为否。（如果$\varphi$没有变量，就直接检验它。）因此$\mathrm{SAT} \in \mathrm{P}$，且$\mathrm{P} = \mathrm{NP}$。
:::

::: example ex:npcr-pruning (五个变量和三个标签)
设$\varphi = (x_1 \vee x_2) \wedge (x_1 \vee x_3) \wedge (x_1 \vee x_4 \vee x_5) \wedge (\neg x_1 \vee \neg x_3) \wedge (\neg x_4 \vee \neg x_5)$。它有八个满足的赋值，最左边的是$a^* = 01101$。我们自行设定标签，并把$a$读作一个数。如果$a \geq a^*$，它的标签是带$j = a \bmod 3$的$s_j$，且这三个词在$S$中。如果$a < a^*$，它的标签是带$j = a \bmod 5$的$t_j$，而这些词不在$S$中。所以$B = 3$。

| 轮次 | 分拆后的列表（含标签） | 作为相等删除 | 作为过多删除 |
| --- | --- | --- | --- |
| $1$ | $0 : s_0$, $1 : s_1$ | | |
| $2$ | $00 : t_2$, $01 : s_0$, $10 : s_2$, $11 : s_1$ | | $00$ |
| $3$ | $010 : t_1$, $011 : s_0$, $100 : s_1$, $101 : s_2$, $110 : s_0$, $111 : s_1$ | $110$, $111$ | $010$ |
| $4$ | $0110 : s_1$, $0111 : s_0$, $1000 : s_2$, $1001 : s_1$, $1010 : s_0$, $1011 : s_2$ | $1001$, $1010$, $1011$ | |
| $5$ | $01100 : t_2$, $01101 : s_1$, $01110 : s_2$, $01111 : s_0$, $10000 : s_1$, $10001 : s_2$ | $10000$, $10001$ | $01100$ |

最后一个列表的第一个词满足$\varphi$。搜索已计算出$24$个标签，树在根节点下方有$62$个节点。@fig:npcr-pruning给出了这些列表。
:::

::: figure fig:npcr-pruning {fig=d14-npcr-pruning width=1.0}
对@ex:npcr-pruning的搜索。每一行是一轮，每个方框是分拆后列表中一个词的区间。实心方框被保留。带斜线的方框与其左边的方框标签相同，空心方框表示多出了一个。虚线位于最左边的满足赋值处。
:::

在程序中，词是$m$位二进制数，`label`是函数$f$。

```go file=examples/D14/npsets/prune.go region=prune
// Pruned looks for the least word a of m letters with ok(a). The words are numbers with m binary
// digits. The label of a word is label(a), and the search knows only this: if a0 is the least word
// with ok(a0), then the words from a0 on have at most bound different labels, and no word below a0
// has one of these.
func Pruned(m, bound int, label func(uint) string, ok func(uint) bool) (a uint, found bool, levels []Level) {
    list := []uint{0} // the prefixes of the present level, in increasing order
    for l := 1; l <= m; l++ {
        var next, kept []uint
        for _, u := range list {
            next = append(next, 2*u, 2*u+1)
        }
        seen := map[string]bool{}
        for _, u := range next {
            end := (u+1)<<(m-l) - 1 // the last word with the prefix u
            if s := label(end); !seen[s] {
                seen[s] = true
                kept = append(kept, u)
            }
        }
        list = kept[max(0, len(kept)-bound):]
        levels = append(levels, Level{next, list})
    }
    for _, a := range list {
        if ok(a) {
            return a, true, levels
        }
    }
    return 0, false, levels
}
```

@exr:npcr-compute-pruning在一个随机公式上运行它。如果我们把$\mathrm{SAT}$换成带该预言机的机器的NP完全集，这个定理的证明就可相对化。

::: check chk:npcr-sparse
1. 在@ex:npcr-pruning中，让$a^*$相同且为$B = 3$，但让所有$a < a^*$具有相同的标签$t_0$。算法仍能找出$a^*$吗？
2. 如果我们把$u$的标签取为它所在区间的*左*端$u0^{m-l}$，证明中会出什么问题？
3. $S$中长度不超过$n$的词最多有$2^{\sqrt n}$个，并且$\mathrm{SAT} \le_p S$。这能由证明得到什么？
:::
