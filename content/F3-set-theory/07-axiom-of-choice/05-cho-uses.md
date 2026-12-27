---
title: Zorn引理的实际应用
---

本节三次应用Zorn引理。每个证明的结构都相同：把一族部分对象按包含关系排序，证明一个链的并仍是部分对象，再证明极大的部分对象是完整的。

## 线性扩展

集合$A$上的偏序$\le$的线性扩展，是指$A$上一个包含该偏序的全序$\preceq$，即$x \le y$蕴含$x \preceq y$。对有限集合，下面的算法无需选择公理就能构造出线性扩展。

::: algorithm alg:cho-linear-extension (有限偏序集的一个线性扩展)
1. 输入：有限偏序集$(A, \le)$
2. 设$L$为空列表
3. 当$A$中还有点不在$L$中时：在$L$之外的点中选一个极小的点，添加到$L$
4. 返回 $L$
:::

每个有限的非空偏序集都有极小元，所以第3步总能找到点。若$x < y$，则$y$不是极小元而$x$还没有进入列表，所以$x$会排在前面。程序包`examples/F3/zorn`在每一步都取最小的极小元，因此每次运行结果相同：

```go file=examples/F3/zorn/zorn.go region=linext
left := make([]bool, p.N) // the points not yet listed
for x := range left {
    left[x] = true
}
var out []int
for len(out) < p.N {
    for x := 0; x < p.N; x++ {
        if left[x] && minimalIn(p, left, x) {
            out = append(out, x) // x is minimal among the points left
            left[x] = false
            break
        }
    }
}
return out
```

@fig:cho-szpilrajn展示了在$12$的因数上的结果。同一个程序包还能计算有$n$个点的偏序集的线性扩展数，最多$2^n$个。而$12$的因数共有$5$个。对无限集合，用Zorn引理代替这个循环。

::: figure fig:cho-szpilrajn {fig=f3-cho-szpilrajn width=0.55}
$12$的因数按整除关系排序，以及@alg:cho-linear-extension给出的线性扩展$1, 2, 3, 4, 6, 12$。可除序一共有$5$个线性扩展。
:::

::: theorem thm:cho-szpilrajn (Szpilrajn的扩展定理)
假设选择公理。集合$A$上的每个偏序都有线性扩展。
:::

::: proof
设$R$是$A$上的偏序。设$P$是$A$上包含$R$的偏序所成的集合，按包含关系排序。它包含$R$。设$C$是$P$中的一个非空链，并设$S = \bigcup C$。由于$C$是链，$S$中的任意两对都同属于$C$的某个成员。所以$S$是自反的、反对称的、传递的，且$S \in P$是$C$的上界。由Zorn引理，$P$有极大元$M$。

假设$M$不是全序。取$a$、$b$，使得$a \mathrel{M} b$和$b \mathrel{M} a$都不成立。设

$$
M' = M \cup \{(x, y) : x \mathrel{M} a \text{ and } b \mathrel{M} y\}.
$$

则$M'$包含$(a, b)$，所以它比$M$大。@exr:cho-szpilrajn-step要求我们验证$M'$是一个偏序。这与$M$的极大性矛盾。因此$M$是全序，并且是$R$的线性扩展。
:::

::: lean thm:cho-szpilrajn
:::

爱德华·什皮拉因在1930年证明了这个定理[@szpilrajn1930]。

## 有限特征

许多集合族都有这种形式：一个集合属于这个族，恰好当它的每个有限子集也属于这个族。

::: definition def:cho-finite-character (有限特征)
一个集合族$\mathcal{F}$具有**有限特征**，当且仅当对每个集合$X$，$X \in \mathcal{F}$当且仅当$X$的每一个有限子集都在$\mathcal{F}$中。
:::

::: lean def:cho-finite-character
:::

偏序集的链构成一个具有有限特征的族，因为一个集合是链，当且仅当它的每个二元子集都是链。图的独立集、向量空间的线性无关集也是如此。非空的有限特征族包含$\emptyset$，因为$\emptyset$是每个成员的有限子集。

::: proposition prop:cho-tukey (Tukey 的引理)
假设选择公理。每个非空的有限特征族在包含关系下都有极大元。
:::

我们称这条陈述为**Tukey引理**。

::: proof
按包含关系给$\mathcal{F}$排序。空链的上界是$\emptyset \in \mathcal{F}$。设$C$是$\mathcal{F}$中的非空链，并设$U = \bigcup C$。对$U$的任一有限子集$\{u_1, \dots, u_k\}$，每个$u_j$都属于某个$X_j \in C$。由于集合$X_1, \dots, X_k$彼此嵌套，其中最大的一个包含所有$u_j$。所以$U$的每个有限子集都是$C$中某个成员的子集，由有限特征可知它属于$\mathcal{F}$。所以$U \in \mathcal{F}$。由Zorn引理，$\mathcal{F}$有极大元。
:::

::: lean prop:cho-tukey
:::

::: proposition prop:cho-hausdorff (Hausdorff 最大原理)
假设选择公理。在任意偏序集中，每条链都包含在一条极大链中。
:::

我们称这条陈述为**Hausdorff极大原理**。

::: proof
设$C$是$P$中的一条链。设$\mathcal{F}$是由满足“$C \cup X$是链”的集合$X \subseteq P \setminus C$所成的族。它包含$\emptyset$，并且具有有限特征，因为对每个有限的$X_0 \subseteq X$，若$C \cup X_0$是链，则$C \cup X$是链。由Tukey引理，$\mathcal{F}$有极大元$X$，而$C \cup X$是包含$C$的极大链。
:::

::: lean prop:cho-hausdorff
:::

::: example ex:cho-independent-set (最大独立集)
图的顶点集如果不含连接其中两个顶点的边，就称为独立集。一个集合是独立集，当且仅当它的每个二元子集都是独立集，所以独立集具有有限特征。由Tukey引理，每个图都有极大独立集。对有限图，把@alg:cho-maximal-chain的贪心循环中的“可比”换成“不相邻”，就能在不用选择公理的情况下找到一个极大独立集。
:::

Hausdorff于1914年在其集合论著作中陈述了极大原理[@hausdorff1914]。Kuratowski于1922年给出了关于集合族的极大原理[@kuratowski1922]，Zorn于1935年为他关于代数的证明提出了自己的原理[@zorn1935]。Tukey在其1940年的书中使用了“Zorn引理”这个名字[@tukey1940]。

## 向量空间的基 {#sec:cho-hamel link=A2}

A2第1章证明每个向量空间都有基，并把佐恩引理作为公理使用。图基引理用两行就能给出同一个证明。设$V$是域$F$上的向量空间。集合$S \subseteq V$线性无关，当且仅当$S$的每个有限子集都线性无关，因为线性关系只用到有限多个向量。因此，线性无关集族具有有限特征，于是图基引理给出一个极大线性无关集$B$。如果向量$v$不在$B$的张成空间里，那么$B \cup \{v\}$就会线性无关且更大。所以$B$张成$V$，$B$就是一组基。

把$\mathbb{R}$看作$\mathbb{Q}$上的向量空间，A2把这样的基称为哈梅尔基。第6章给出了它的大小。每个实数都是$B$中元素的有限线性组合，系数为有理数，因此由@thm:crd-union-bound可得$\mathfrak{c} \le |B| \cdot \aleph_0$。由于$B$是无限的，由@prop:crd-max可得$|B| = \mathfrak{c}$。这样的基存在，但没有人能列出它：它的存在来自选择公理。

::: check chk:cho-uses
1. 在集合 $\{a, b, c, d\}$ 上，以 $a < c$、$b < c$ 和 $b < d$ 为参数运行 @alg:cho-linear-extension。这个顺序有多少个线性扩展？
2. $\omega$ 的有限子集族具有有限特征吗？至多包含 $3$ 个元素的集合族呢？
3. @fig:cho-chain中哪些极大链包含链$\emptyset \subseteq \{1\}$？
:::
