---
title: 考克斯特图与丹金图
---

秩为$8$的卡坦矩阵有$64$个元素，其中大多数是$0$或$2$。图能让人一眼看出少数其他元素。

## 两种图

::: definition def:dynk-coxeter-graph (考克斯特图)
设$C$是一个有$n$个元素的基$\Delta$的卡坦矩阵。$\Delta$的**考克斯特图**顶点为$1, \dots, n$，并且对$i \neq j$，顶点$i$和$j$之间有$c_{ij}c_{ji}$条边。
:::

::: lean def:dynk-coxeter-graph
:::

由@eq:rsys-four-cos，边数为$4\cos^2\theta$，其中$\theta$是$\alpha_i$与$\alpha_j$之间的夹角。所以考克斯特图记录了夹角。

| $i$与$j$之间的边数 | $\alpha_i$与$\alpha_j$的夹角 | 长度之比 | 项$c_{ij}$和$c_{ji}$ |
| --- | --- | --- | --- |
| $0$ | $90^\circ$ | 任何 | $0$ 和 $0$ |
| $1$ | $120^\circ$ | $1$ | $-1$ 和 $-1$ |
| $2$ | $135^\circ$ | $\sqrt2$ | $-1$和$-2$，顺序可为两种之一 |
| $3$ | $150^\circ$ | $\sqrt3$ | $-1$和$-3$，顺序可为两种之一 |

图并未说明两条根中哪一条较长。如果有两条或三条边，就需要补充说明这一点。

::: definition def:dynk-diagram (Dynkin图)
$\Delta$的**Dynkin图**是Coxeter图，其每条双边和三边均带有箭头。箭头从较长的根指向较短的根。
:::

::: lean def:dynk-diagram
:::

两个图之间的同构是指顶点间的双射，它保持边的数量和箭头的方向。如果两个图同构，我们就说它们是相同的。

箭头看起来像两个长度之间的符号$>$：大端在长根处。如果箭头从$i$指向$j$，则$(\alpha_i, \alpha_i) = m(\alpha_j, \alpha_j)$，其中$m = c_{ij}c_{ji}$。因此由@eq:dynk-entry可得$c_{ij} = -m$和$c_{ji} = -1$。这是第9.1节的规则。所以，图和Cartan矩阵包含相同的信息，且@thm:dynk-cartan-determines给出以下结论：具有相同Dynkin图的根系是同构的。

由@ex:dynk-classical-matrices可知，@prop:rsys-classical的基具有@fig:dynk-opening第一列的图。在$B_n$中，箭头指向最后一个顶点，因为$\varepsilon_n$较短。在$C_n$中，箭头背离最后一个顶点，因为$2\varepsilon_n$较长。

这是程序中从矩阵到边列表的步骤。顶点从$1$开始编号，索引从$0$开始。

```go file=examples/A9/dynkin/dynkin.go region=diagram
for i := range c {
    for j := range i {
        switch lines := c[i][j] * c[j][i]; {
        case lines == 0:
        case c[i][j] < -1: // the root j+1 is shorter
            edges = append(edges, Edge{i + 1, j + 1, lines})
        default:
            edges = append(edges, Edge{j + 1, i + 1, lines})
        }
    }
}
```

::: pitfall pit:dynk-arrow
当箭头从$i$指向$j$时，$-2$位于$(i, j)$。采用矩阵的转置约定后，它位于$(j, i)$，但箭头不变。箭头的含义不受任何约定影响：它指向短根。
:::

## 连通图

::: proposition prop:dynk-connected (连通图与不可约根系) {lean="none: this library has only that the diagram of an irreducible root system is connected, not the converse and not the components"}
一个根系不可约，当且仅当其基的Dynkin图是连通的。一般而言，该图的连通分量就是$\Phi$各不可约部分的Dynkin图。
:::

::: proof
图不连通，当且仅当$\Delta$是两个非空子集的并，且这两个子集之间没有边。没有边表示正交。因此第一个论断由@prop:rsys-irreducible-base得到。

对于第二个论断，设$\Phi$是其不可约部分$\Phi_1, \dots, \Phi_m$的正交并，并令$\Delta_k = \Delta \cap \Phi_k$。根$\beta \in \Phi_k$是$\Delta$的线性组合。各部分的张成空间两两正交，所以只出现$\Delta_k$中的元素。因此$\Delta_k$是$\Phi_k$的基。由第一个论断，它的图是连通的；并且对$k \neq l$，$\Delta_k$与$\Delta_l$之间没有边。
:::

所以只需找出连通图。对于半单李代数，由@thm:rsys-simple-irreducible和@thm:kill-simple-ideals可知，图的连通分量分别属于各简单理想。

::: example ex:dynk-components (含两个连通分量的图)
取$1$与$2$之间有一条单边、另有一个顶点$3$的图。它属于$A_2$与$A_1$的正交并。该根系有$6 + 2 = 8$个根，秩为$3$。李代数$\mathfrak{sl}_3 \oplus \mathfrak{sl}_2$具有这个根系，维数为$3 + 8 = 11$。
:::

图是否依赖于基的选择？定义中使用的是$\Phi$的一个基。第9.6节通过计数证明，不可约根系的所有基都有相同的图。在此之前，我们称之为一个基的图。

::: check chk:dynk-diagrams
1. 画出$B_2$的基$\varepsilon_1 - \varepsilon_2, \varepsilon_2$和$C_2$的基$\varepsilon_1 - \varepsilon_2, 2\varepsilon_2$的Dynkin图。它们相同吗？
2. 如何从$\Phi$的Dynkin图得到对偶根系的Dynkin图？
3. 证明：秩为$n$的不可约根系的任意一个基都至少包含$n - 1$对相连的根。
:::
