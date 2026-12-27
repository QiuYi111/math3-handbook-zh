---
title: 简单集合
---

每一个创造性集合都是$K$的一个副本。Post寻找一个不可判定的可枚举集合，该集合不是创造性的。它的补集必须是无限的，但又太稀疏，无法容纳一个无限的可枚举集合。

::: definition def:tdeg-simple (简单集合)
一个递归可枚举集$S$称为**简单**的，如果$\overline{S}$是无限的且$\overline{S}$不包含任何无限的递归可枚举集。等价地，$\overline{S}$是无限的且$S$与每一个无限的$W_e$相交。
:::

::: lean def:tdeg-simple
:::

一个简单集合是不可判定的：如果它可以被判定，那么$\overline{S}$将是一个无限的可枚举集，包含于$\overline{S}$之中。设$W_{e, s}$为满足$x < s$且$P_e$在$x$上经过$s$步内停止的所有集合。对于每一个$x$，“$x \in W_{e, s}$”在$e$、$x$和$s$中都是可判定的。此外$W_{e, s} \subseteq W_{e, s + 1}$成立，且$W_e$是$W_{e, s}$的并集。

::: algorithm alg:tdeg-simple (Post的简单集合)
运行阶段的数量。初始时$S = \emptyset$，且没有$e$采取行动。

1. 在阶段$s = 1, 2, \dots$中，对于每一个尚未行动的$e < s$：若存在一个$x$带有$2e < x$且位于$W_{e, s}$内，则将其最小的这样的$x$放入$S$。然后$e$已行动。
:::

```go file=examples/F5/priority/simple.go region=pick
for x := 2*e + 1; x < s; x++ {
    if InW(progs[e], x, s) {
        picks = append(picks, Pick{E: e, X: x, Stage: s})
        done[e] = true
        break
    }
}
```

::: theorem thm:tdeg-post-simple (帖子) {lean="none: the proof is long and is left to a later pass"}
由@alg:tdeg-simple构建的集合$S$，在所有阶段运行，是简单的。
:::

::: proof
$S$是可枚举的：各阶段是一次计算，$S$就是这些阶段放入的数的集合（@thm:cenum-equivalent-forms）。每个$e$至多把一个数放入$S$，而且这个数大于$2e$。所以$S \cap \{ 0, \dots, 2e \}$中的数来自$e' < e$，至多有$e$个。因此对每个$e$，$2e + 1$个数$0, \dots, 2e$中至少有$e + 1$个属于$\overline{S}$，于是$\overline{S}$是无限的。设$W_e$是无限集。它有成员$x > 2e$，并且对某个$s$有$x \in W_{e, s}$。所以$e$在阶段$s$或更早行动，把$W_e$的一个成员放入$S$。因此$S$与$W_e$相交。
:::

@fig:tdeg-simple展示了`Simple`运行$40$个阶段的过程，其中用五个`PostList`程序代替了$P_0, \dots, P_4$。$W_0 = \mathbb{N}$在第$2$阶段丢弃$1$。$W_2$（偶数集）在第$10$阶段丢弃$6$，因为`HaltsIfEven`在$6$上运行$10$步后停止。$W_4$（奇数集）在第$14$阶段丢弃$9$。$W_1 = \emptyset$和$W_3 = \{ 0, 1, 2, 3 \}$没有大于$2e$的成员，所以它们什么也不丢弃。

::: figure fig:tdeg-simple {fig=f5-tdeg-simple width=1.0}
`Simple`运行$40$个阶段。第$e$行标出$W_e$中小于$16$的成员，竖条标出$2e$。带圈的数字是$e$放入$S$的成员，旁边是阶段号。此处$S = \{ 1, 6, 9 \}$。
:::

::: proposition prop:tdeg-simple-not-creative (简单集不具有创造性) {lean="none: the proof is long and is left to a later pass"}
一个生成集具有一个无限的可枚举子集。因此，一个简单集不是创造性的，且由@thm:tdeg-myhill-creative可知它不是m-完全的：$K \not\le_m S$。
:::

::: proof
设$p$对$Y$是产生性的，取$g$与$W_{g(e)} = W_e \cup \{ p(e) \}$如前@lem:tdeg-injective所述，并令$e_0$为空集的一个编号。则$W_{e_0} \subseteq Y$，因此$k \in \mathbb{N}$的值$p(g^k(e_0))$互不相同，且都属于$Y$。它们构成一个无限的可枚举集（@thm:cenum-equivalent-forms）。若$S$是简单的，则$\overline{S}$没有这样的子集，所以$\overline{S}$不是产生性的。
:::

一个简单的集合$S$是不可判定的且$\deg_m(S) < \deg_m(K)$。这使得波斯特关于图灵归约的问题仍然开放。

::: remark rem:tdeg-post-problem (波斯特问题)
是否存在可枚举集$A$满足$\emptyset <_T A <_T K$？简单性不能决定这个问题：每个不可判定的可枚举集都与某个简单集有相同的图灵度@soare1987，因此$K \equiv_T S$对某个简单集$S$成立。波斯特为实现同样的目的定义了更细的补集类型@post1944。答案在1956年和1957年通过一种新方法得出（@sec:tdeg-friedberg-muchnik）。
:::

::: check chk:tdeg-simple
1. 一个余有限集是简单的吗？
2. 在@fig:tdeg-simple中，为什么$W_2$不会放弃$2$或$4$？
3. 一个简单集合与一个有限集合的并集是否是简单集合？
:::
