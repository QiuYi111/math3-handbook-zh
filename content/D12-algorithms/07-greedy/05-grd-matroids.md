---
title: 拟阵
---

## 独立与交换

克鲁斯卡尔算法与最早完成时间规则有相同的模式。两者都按固定顺序扫描元素，并在已选集合仍保持“好”的情况下保留该元素。对克鲁斯卡尔算法来说，一个边集是“好”的，当且仅当它是森林。为什么这个模式对森林能给出最优解，却不能对任意一族“好”集合都给出最优解？答案是一条交换公理，而森林满足它。惠特尼在1935年于向量的线性无关和图上的森林中发现了这条公理 [@whitney1935]。

::: definition def:grd-matroid (拟阵)
一个**拟阵**是一个二元组$M = (E, \mathcal{I})$，由有限集$E$（称为基集）和$E$的一个子集族$\mathcal{I}$（称为独立集）组成，满足以下三条性质：

1. $\emptyset \in \mathcal{I}$;
2. 如果$J \in \mathcal{I}$和$I \subseteq J$，那么$I \in \mathcal{I}$；
3. 若$I, J \in \mathcal{I}$且$|I| < |J|$，则存在元素$e \in J \setminus I$满足$I \cup \{e\} \in \mathcal{I}$。

满足性质1和性质2的二元组称为独立系统。性质3是交换公理。
:::

::: lean def:grd-matroid
:::

矩阵的列构成一个拟阵，其独立集是线性无关的列集。此时的交换公理就是线性代数中的施泰尼茨交换引理。第二个例子完全没有结构。均匀拟阵$U_{k,n}$有$n$个元素，它的独立集是元素个数不超过$k$的集合。交换公理成立，因为当$|I| < |J| \le k$时，$J \setminus I$中的任一元素都可以加入$I$。

::: definition def:grd-graphic-matroid (图拟阵)
图$G = (V, E)$的**图拟阵**$M(G)$以$E$为基础集；一个边集是独立的，当且仅当它是森林，也就是不含环。
:::

::: lean def:grd-graphic-matroid
:::

::: proposition prop:grd-graphic-is-matroid (森林构成拟阵) {lean="none: the exchange axiom for forests needs a count of the components of a forest, and the proof is long"}
对每个图$G$，图拟阵$M(G)$都是一个拟阵。
:::

::: proof
空集是一片森林，每个森林的子集也是一片森林。对于交换公理，设$I$和$J$是森林，且满足$|I| < |J|$。一个有$k$条边、在$n$个顶点上的$G$，有$n - k$棵树。假设$J$的每条边的两个端点都在$I$的一棵树内。那么$(V, J)$的每棵树都包含在$(V, I)$的一棵树内，因此$(V, J)$的树的数量不少于$(V, I)$。即$n - |J| \ge n - |I|$，这与$|I| < |J|$矛盾。所以存在一条边$e \in J$连接$I$的两棵不同的树。这条边不在$I$中，$I \cup \{e\}$是一个森林。
:::

@fig:grd-matroid-exchange展示了六个顶点上的证明。$J$中每一条与$I$构成环的边都位于$I$的一棵树内，而$J$中某些边并不在其中。

::: figure fig:grd-matroid-exchange {fig=d12-grd-matroid-exchange width=0.95}
森林的交换公理。（a）一个包含两条边的森林$I$，共有四棵树。（b）一个包含四条边的森林$J$。其边$04$与$I$构成一个环，因此被虚化。边$12$、$34$和$45$将森林$I$中的两棵树连接起来。（c）边$e = 12$对应的森林$I + e$。
:::

并非每一个独立系统都是拟阵。在路径$a, b, c, d$中，以没有公共端点的边的集合（即匹配）作为独立集。匹配$I = \{bc\}$和$J = \{ab, cd\}$满足$|I| < |J|$，但$ab$和$cd$都不能添加到$I$中。

## 基与秩

::: definition def:grd-matroid-base (基与秩)
**拟阵的基**是极大的独立集：不能向它添加任何元素。集合$A \subseteq E$的秩$r(A)$是$A$的独立子集的最大大小。
:::

::: lean def:grd-matroid-base
:::

一个拟阵的所有基大小相同。事实上，若$B$和$B'$是基且$|B| < |B'|$，则交换公理给出一个属于$B'$的元素，它可以加入$B$，于是$B$就不是极大的。对集合$A$内部作同样的论证可知，$A$的所有极大独立子集都恰有$r(A)$个元素。在连通图的图拟阵中，基是生成树，$E$的秩是$n - 1$。在$U_{k,n}$中，基是由$k$个元素组成的集合。

## 拟阵的贪心算法

每个元素$e$都有一个权重$w(e) \ge 0$，一个集合的权重是其所有元素权重之和。我们寻找权重最大的独立集。由于权重非负，我们可以寻找权重最大的基。贪心算法按权重从大到小的顺序尝试元素。

::: algorithm alg:grd-matroid-greedy (独立系统的贪心算法)
输入：一个独立系统$(E, \mathcal{I})$，含独立性测试，以及权重$w(e) \ge 0$。

1. 将元素排序，使得 $w(e_1) \ge w(e_2) \ge \dots \ge w(e_m)$
2. 设 $A = \emptyset$
3. 对$i = 1, \dots, m$：
4. $\quad$ 如果 $A \cup \{e_i\} \in \mathcal{I}$：将 $e_i$ 加到 $A$
5. 返回 $A$
:::

```go file=examples/D12/greedy/matroid.go region=matroid-greedy
var chosen []int
for _, x := range order { // the elements by decreasing weight
    if indep(append(slices.Clone(chosen), x)) { // keep x if the set stays independent
        chosen = append(chosen, x)
    }
}
```

兰兰的函数`MatroidGreedy`把独立性测试作为函数接收。对于图拟阵，函数`Forest`用并查集检验一组边。用于求最小生成树的 Kruskal 算法，就是在$M(G)$上以权重$c - w(e)$运行本贪心算法，其中常数$c$大于每个$w(e)$。所有生成树都有$n - 1$条边，因此最大权重的基$c(n - 1) - w(T)$就是总权重最小的生成树$w(T)$。对于$U_{2,5}$，权重为$3, 9, 1, 7, 5$时，该算法保留权重为 9 和 7 的两个最重元素。

下一个定理说明，交换公理正是贪心算法所需要的条件。

::: theorem thm:grd-rado-edmonds (拉多与埃德蒙兹) {lean="none: this library has matroids, but not the greedy algorithm on a set system with weights"}
设$(E, \mathcal{I})$是一个独立系统。对任意非负权重$w \ge 0$，算法@alg:grd-matroid-greedy都返回权重最大的独立集，当且仅当$(E, \mathcal{I})$是一个拟阵。
:::

::: proof
设$(E, \mathcal{I})$是一个拟阵，$G = \{g_1, \dots, g_k\}$是算法的输出，按算法添加元素的顺序排列。集合$G$是独立的，且是基。假设$G \cup \{e\}$是独立的。算法检验$e$时所用的集合$A \cup \{e\}$是它的子集，因此由性质 2 可知它独立，$e$本应被加入。设$B = \{b_1, \dots, b_k\}$是任意基，且$w(b_1) \ge \dots \ge w(b_k)$。我们证明对每个$r$都有$w(g_r) \ge w(b_r)$，即贪心始终领先。

假设不然，设$r$是使$w(g_r) < w(b_r)$成立的最小下标。对$I = \{g_1, \dots, g_{r-1}\}$和$J = \{b_1, \dots, b_r\}$应用交换公理，得到元素$b_j \in J \setminus I$，使$I \cup \{b_j\}$独立，且$w(b_j) \ge w(b_r) > w(g_r)$。于是算法先尝试$b_j$，后尝试$g_r$。当时$A$是$I$的子集，所以$A \cup \{b_j\}$独立，算法加入了$b_j$。于是$b_j$是某个$g_s$，满足$w(g_s) > w(g_r)$，故$s < r$且$b_j \in I$。矛盾。因此对每个基$B$都有$w(G) \ge w(B)$。每个独立集都包含于某个基中，而由于$w \ge 0$，该基的权重不小于它。所以$G$权重最大。

现在设该独立系统不满足交换公理。存在独立集$I$和$J$，满足$|I| < |J|$，使得对每个$e \in J \setminus I$，$I \cup \{e\}$都依赖。设$k = |I|$，则$k \ge 1$，因为由性质 2，集合$\{e\} \subseteq J$是独立的。在$I$上令$w(e) = k + 2$，在$J \setminus I$其余元素上令$w(e) = k + 1$，在其他元素上令$w(e) = 0$。算法先尝试$I$中的元素，并全部加入。然后尝试$J \setminus I$中的元素，并全部拒绝。其输出权重为$k(k + 2) = k^2 + 2k$。但$J$的权重至少为$(k + 1)^2 = k^2 + 2k + 1$。因此对这些权重，贪心不是最优的。
:::

对于路径$a, b, c, d$的匹配，利用$I = \{bc\}$、$J = \{ab, cd\}$和$k = 1$的证明得到权重$w(bc) = 3$和$w(ab) = w(cd) = 2$。贪心算法仅保留$bc$，其权重为3，而$\{ab, cd\}$的权重为4。权重最大的匹配需要其他方法，第九章和D13有所涉及。

::: check chk:grd-matroids
1. $E$的所有子集构成的族是拟阵吗？它的基是什么？
2. 在$K_4$中，图拟阵有多少个基？它的秩是多少？
3. 运行 @alg:grd-matroid-greedy 在 $U_{2,4}$ 上，权重为 $4, 1, 3, 2$。
:::
