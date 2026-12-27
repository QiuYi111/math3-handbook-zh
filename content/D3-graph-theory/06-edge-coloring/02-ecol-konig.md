---
title: Kőnig 的线染色定理
---

D1 用三种颜色给$K_{3,3}$的边着色（@ex:col-index-examples），第3章把每个$k$-正则二部图的边分成$k$个完美匹配（@thm:fctr-regular-bipartite）。D. Kőnig 在1916年证明了每个二部图只需要$\Delta$种颜色[@konig1916]。我们给出两个证明。第一个每次给一条边着色，是一种算法。第二个归约到正则情形。

## 部分着色与自由颜色

一种使用$k$种颜色的部分边着色，会给某些边赋予$\{1, \dots, k\}$中的颜色，使得共享一个端点的两条着色边具有不同的颜色。若某顶点$v$上没有着色边使用该颜色，则称该颜色在$v$处是自由的。如果$v$的度数至多为$k$，且$v$上的某条边未被着色，那么在$v$处至少存在一种自由颜色。

设$\alpha$和$\beta$是两种颜色。具有这两种颜色的边构成一个子图，其中每个顶点的度数至多为2，所以每个连通分支都是颜色交替的路径或圈。这些连通分支就是D1（@def:col-kempe-chain）中的凯姆佩链，现在用于边。如果$\beta$在$v$处是自由的，而$\alpha$不是，那么包含$v$的连通分支是一条路径，以$v$为一个端点，称为从$v$出发的*$\alpha\beta$-路径*。在这条路径上交换$\alpha$和$\beta$，又得到一个部分边着色。路径的每个内部顶点仍保留每种颜色各一条边，两个端点则各失去一种颜色、得到另一种颜色。交换后，$\alpha$在$v$处是自由的。

## 定理

::: theorem thm:ecol-konig (Kőnig 的线染色定理) {lean="none: Mathlib has no chromatic index; the swap along alternating paths is long"}
每个二部图$G$都满足$\chi'(G) = \Delta(G)$。
:::

::: proof
下界$\chi'(G) \ge \Delta(G)$由@eq:col-index-lower给出。为上界，设$\Delta = \Delta(G)$。我们用颜色$1, \dots, \Delta$逐条给边着色，并保持部分着色合法。设$uv$是一条还没有颜色的边。顶点$u$至多有$\Delta - 1$条已着色的边，所以有某种颜色$\alpha$在$u$处是自由的。同样，有某种颜色$\beta$在$v$处是自由的。如果$\alpha$在$v$处也是自由的，就把颜色$\alpha$给$uv$。

否则，设$P$是从$v$出发的$\alpha\beta$-路径。从$v$起，它的边的颜色依次为$\alpha, \beta, \alpha, \dots$。记$P = x_0 x_1 \dots x_r$，其中$x_0 = v$。当$i$为偶数时，顶点$x_i$在$v$这一侧；当$i$为奇数时，它在$u$这一侧。如果$u = x_i$，那么$i$是奇数，并且边$x_{i-1} x_i$的颜色是$\alpha$，因为$i - 1$是偶数。但$\alpha$在$u$处是自由的。所以$u$不在$P$上。在$P$上交换$\alpha$和$\beta$。现在$\alpha$在$v$处是自由的，并且它在$u$处仍然是自由的。把颜色$\alpha$给$uv$。
:::

@fig:ecol-konig展示了其中一个步骤。该证明对二部多重图也成立，因为它仅使用每个顶点的颜色。

::: figure fig:ecol-konig {fig=d3-ecol-konig width=0.85}
证明的一个步骤。颜色1在$u$处是自由的，颜色2在$v$处是自由的。从$v$出发、在颜色1和颜色2中的路径无法到达$u$，交换使颜色1在$v$处变为自由。
:::

::: algorithm alg:ecol-bipartite (Kőnig 的边着色)
1. 对每条边$uv$依次处理：设$\alpha$是$u$处的一个自由颜色，$\beta$是$v$处的一个自由颜色，来自$1, \dots, \Delta$
2. 如果$\alpha$在$v$处不自由，则在从$v$出发的$\alpha\beta$路径上交换$\alpha$与$\beta$。
3. 把颜色$\alpha$给$uv$
:::

在`examples/D3/edgecolor`中，着色是一个矩阵`c`，其中`c[u][v]`表示边$uv$的颜色，0表示无颜色。函数`swapPath`沿着从`v`的路径进行。

```go file=examples/D3/edgecolor/edgecolor.go region=bipartite
u, v := e[0], e[1]
a := freeColor(g, c, u, k) // free at u, since uv has no color yet
b := freeColor(g, c, v, k) // free at v
if !free(g, c, v, a) {
    swapPath(g, c, v, a, b) // the ab-path from v cannot reach u
}
c[u][v], c[v][u] = a, a
```

一条路径最多有 $n$ 个顶点。一个表格给出每个顶点和每种颜色对应的边，每步耗时 $O(n)$，整个算法耗时 $O(mn)$。测试对最多包含 120 个顶点的随机二分图着色，并用 `Proper` 验证结果。

## 另一个通过正则超图的证明

::: proof
我们用第二种方法证明$\chi'(G) \le \Delta$。设$G$是二部图，其两部分为$X$和$Y$。在较小的一侧添加孤立顶点，使得$|X| = |Y|$。每条边有一个端点在$X$，另一个端点在$Y$，所以
$$ \sum_{x \in X} d(x) = m = \sum_{y \in Y} d(y) . $$
假设 $X$ 中某个顶点的度小于 $\Delta$。那么 $X$ 的和小于 $\Delta |X|$，因此 $Y$ 的和也小于 $\Delta |Y|$，且 $Y$ 中某个顶点的度小于 $\Delta$。用一条新边连接这两个顶点，这条新边可能与已有边平行。重复此过程，直到每个顶点的度都达到 $\Delta$。结果得到一个包含 $G$ 的 $\Delta$-正则二部多重图 $H$。由 @thm:fctr-regular-bipartite（对多重图成立），$H$ 的边被划分为 $\Delta$ 个完美匹配。它们在 $G$ 上的限制是 $\Delta$ 个匹配，这些匹配覆盖了 $G$ 的所有边。
:::

第二个证明通过@thm:fctr-regular-bipartite使用霍尔定理。第一个证明给出一个算法，且不需要匹配相关的定理。每个证明都作为副产品得出一个关于匹配的事实。

::: corollary cor:ecol-regular-bipartite (经过最大度顶点的匹配) {lean="none: rests on Kőnig's line coloring theorem"}
每个至少有一条边的二部图$G$，都有一个覆盖所有度数为$\Delta(G)$的顶点的匹配。它的边可以分成$\Delta(G)$个这样的匹配。
:::

::: proof
由@thm:ecol-konig，用$\Delta = \Delta(G)$种颜色给边着色。度数为$\Delta$的顶点连着$\Delta$条颜色互不相同的边，所以它接触每一种颜色类。因此，这$\Delta$个颜色类中的每一个，都是覆盖所有度数为$\Delta$的顶点的匹配。
:::

对于一个$k$-正则二部图，该推论给出@thm:fctr-regular-bipartite：每个染色类都是一个完美匹配。

::: check chk:ecol-konig
1. 在证明@thm:ecol-konig时，为何$u$处的颜色是自由的，尽管$u$可能有度数$\Delta$？
2. 为什么这个证明对三角形$K_3$不成立？哪里用到了二部性？
3. 用三种颜色给立方体$Q_3$的边着色。
:::
