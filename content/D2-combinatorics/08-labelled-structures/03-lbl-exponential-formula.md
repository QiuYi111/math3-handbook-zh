---
title: 指数公式
---

许多有标号对象可以分成不能再分的部分：图分成连通分量，排列分成循环，集合划分分成块。这些部分所在的标签集互不相交，而且部分之间没有顺序。所以这个对象是若干部分组成的集合，集合构造由各部分的级数得到它的级数。这就是**指数公式**，而且正反两个方向都成立。

## 由连通部分组成的对象

::: theorem thm:lbl-exponential-formula (指数公式) {lean="none: same, plus the decomposition into parts"}
设$\mathcal{G}$和$\mathcal{C}$为有标号类，满足$c_0 = 0$和$\mathcal{G} \cong \operatorname{SET}(\mathcal{C})$，级数分别为$G(x)$和$C(x)$。

1. $G(x) = \exp C(x)$.
2. 对于$n \ge 1$，
$$ g_n = \sum_{k=1}^{n} \binom{n-1}{k-1} c_k \, g_{n-k} . $$ {#eq:lbl-exp-recurrence}
3. $C(x)$是唯一一个常数项为0、且指数为$G(x)$的级数。
4. 设$g_{n,k}$为$\mathcal{G}$中大小为$n$、有$k$个部分的对象个数。那么
$$ \sum_{n, k \ge 0} g_{n,k} \, u^k \frac{x^n}{n!} = \exp \bigl( u \, C(x) \bigr) . $$ {#eq:lbl-exp-bivariate}
:::

::: proof
第一部分是@thm:lbl-set-cycle。对于第二部分，对$G = \exp C$求导。由@lem:smb-exp-log的第二部分可知，$G' = C' G$。$x^{n-1}/(n-1)!$在$G'$中的系数是$g_n$，而在$C' G$中是$\sum_{j} \binom{n-1}{j} c_{j+1} g_{n-1-j}$，由@thm:lbl-product得出。代入$k = j + 1$。

对于第3部分，设$D$是满足$d_0 = 0$和$\exp D = G$的级数。第2部分的证明只用了这两个事实，所以把$c_k$换成$d_k$后，@eq:lbl-exp-recurrence仍然成立。其中$k = n$的那一项是$d_n g_0 = d_n$，所以递推关系由$g_1, \dots, g_n$和$d_1, \dots, d_{n-1}$给出$d_n$。对$n$归纳，可得对所有$n$，都有$d_n = c_n$。

对于第4部分，有$k$个部分的对象组成$\operatorname{SET}_k(\mathcal{C})$，由@thm:lbl-set-cycle得它的级数是$C(x)^k/k!$。乘以$u^k$，再对$k$求和。
:::

递推式@eq:lbl-exp-recurrence也有直接证明。在大小为$n$的对象中，考察带有标签$n$的部分。若其有$k$个标签，则其余标签有$\binom{n-1}{k-1}$种选择，该部分本身有$c_k$种选择，其余部分有$g_{n-k}$种选择。由第3部分可知，可将$C(x)$称为$G(x)$的对数，并写作$C = \log G$。当$G = 1/(1 - A)$时，这与@eq:smb-exp-log一致，由@lem:smb-exp-log的第3部分得出。

这些部分通常称为该对象的连通部分。该定理并不使用“连通”的含义。它只需要$\mathcal{G}$中的每个对象都能以唯一方式表示为$\mathcal{C}$中若干部分的集合。

## 连通图

**带标签的连通图**是定义在顶点集$[n]$上的连通图，其中$n \ge 1$。我们用$\mathcal{C}$表示这类图的类。定义在$[n]$上的图是其各个连通分量的集合，每个分量是定义在其自身顶点集上的连通图，@fig:lbl-components展示了其中一种拆分。每个分量将标签简化为$1, \dots, k$后，就是$\mathcal{C}$中的一个对象。

::: figure fig:lbl-components {fig=d2-lbl-components width=0.9}
一个在标签1到12上的图，包含四个连通分量，每个分量各用一种颜色。它的各部分分别位于标签集$\{1, 5, 9, 12\}$、$\{2, 6, 7\}$、$\{3, 8, 10, 11\}$和$\{4\}$上，这些标签集将$[12]$划分开。
:::

::: theorem thm:lbl-connected-graphs (连通标记图) {lean="none: rests on the exponential formula"}
设$c_n$为定义在$[n]$上的连通带标签图的数量，其中$c_0 = 0$。则
$$ \sum_{n \ge 1} c_n \frac{x^n}{n!} = \log \sum_{n \ge 0} 2^{\binom{n}{2}} \frac{x^n}{n!} , $$ {#eq:lbl-connected}
且$c_n = 2^{\binom{n}{2}} - \sum_{k=1}^{n-1} \binom{n-1}{k-1} c_k \, 2^{\binom{n-k}{2}}$，其中$n \ge 1$。
:::

::: proof
按连通分量拆分，是定义在$[n]$上的图与“将$[n]$划分成若干标签集、并在每个标签集上各取一个连通图”所得集合之间的双射。因此$\mathcal{G} \cong \operatorname{SET}(\mathcal{C})$，由@thm:lbl-exponential-formula的第2部分和第3部分可得出这两个结论，其中$g_n = 2^{\binom{n}{2}}$。
:::

递推关系给出$c_3 = 8 - (1 \cdot 1 \cdot 2 + 2 \cdot 1 \cdot 1) = 4$，三条路径以及三角形，和$c_4 = 64 - (8 + 6 + 12) = 38$，如@fig:lbl-opening所示。下面的算法执行该过程。

::: algorithm alg:lbl-connected-graphs (连通标记图)
1. 一个数 $N \ge 1$
2. 对于$n = 0, \dots, N$：$g_n \gets 2^{n(n-1)/2}$
3. 对于$n = 1, \dots, N$：
4. | $c_n \gets g_n$
5. | 兰兰：$k = 1, \dots, n - 1$: $c_n \gets c_n - \binom{n-1}{k-1} c_k \, g_{n-k}$
6. 返回 $c_1, \dots, c_N$
:::

第5行删除了顶点$n$的分量中仅有$k < n$个顶点的图。该算法在最多$N^2/2$位的整数上使用约$N^2$次运算。在`examples/D2/labelled`处循环读取：

```go file=examples/D2/labelled/labelled.go region=connected
for n := 1; n < size; n++ {
    c[n].Set(g[n])
    for k := 1; k < n; k++ {
        t.Mul(binom(n-1, k-1), c[k])
        c[n].Sub(c[n], t.Mul(t, g[n-k])) // remove the graphs where the part of n has k vertices
    }
}
```

同一个程序包用函数`Log`（位于`examples/D2/series`）计算所有图的级数的对数，并检验两种方法的结果在$n = 29$以内一致。前几项为
$$ 1, \ 1, \ 4, \ 38, \ 728, \ 26704, \ 1866256, \ 251548592 \qquad (n = 1, \dots, 8) . $$
@fig:lbl-connected-table将它们与所有图比较。大多数图是连通的，其余图所占的比例迅速下降。含有孤立顶点的图不连通，这样的图最多有$n \, 2^{\binom{n-1}{2}}$个。其比例至多为$n/2^{n-1}$；当$n$较大时，这是它们不连通的主要原因。

::: figure fig:lbl-connected-table {fig=d2-lbl-connected-table width=0.85}
定义在$[n]$上的所有图与连通图的数量，其中$n \le 8$。图中用两条不同颜色的点列表示，纵轴以10的幂为刻度。两条曲线逐渐靠拢：当$n = 8$时，连通图占所有图的93.7%。
:::

## 再看排列与划分

排列的循环是它的连通部分，@fig:lbl-permutation-cycles将循环画出。这里$\mathcal{C} = \mathcal{K}$，即循环排列的类，而指数公式就是@sec:lbl-constructions中$\exp \log \frac{1}{1 - x} = \frac{1}{1 - x}$这个恒等式。递推式@eq:lbl-exp-recurrence写成$n! = \sum_k \binom{n-1}{k-1} (k - 1)! \, (n - k)!$：$n$所在循环有$k$个元素，共有$\binom{n-1}{k-1} (k - 1)!$种取法，求和中的每一项都是$(n - 1)!$。

::: figure fig:lbl-permutation-cycles {fig=d2-lbl-permutation-cycles width=0.9}
排列$4 7 1 3 9 6 2 5 8$是对$[9]$的排列，用一行记法表示，其循环为$(1 4 3)$、$(2 7)$、$(5 9 8)$和$(6)$。每个循环都画成一圈箭头，并用各自的颜色表示。这些循环就是该排列的连通部分。
:::

集合划分的块是它的连通部分，其中$\mathcal{C} = \mathcal{U}_{\ge 1}$，对应的公式为@eq:lbl-bell-egf。取$c_k = 1$时，递推式@eq:lbl-exp-recurrence就是$B_n = \sum_k \binom{n-1}{k-1} B_{n-k}$，即D1中贝尔数的递推式。下一节将计算各部分大小受限的排列和划分。

::: check chk:lbl-exponential
1. 使用递推关系@thm:lbl-connected-graphs由$c_1, \dots, c_4$计算$c_5$。
2. 定义在$[n]$上的森林是一组树。使用递推式@eq:lbl-exp-recurrence，取$c_k = k^{k-2}$，即卡莱公式中的情形，计算定义在$[3]$和$[4]$上的森林数量。
3. 使用@eq:lbl-exp-bivariate写出定义在$[n]$上且恰好有两个分量的图的级数。
:::
