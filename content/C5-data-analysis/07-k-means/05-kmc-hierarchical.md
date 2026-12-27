---
title: 层次聚类
---

k-means需要事先知道$k$，而且它对$k = 3$和$k = 4$的结果不一定一致。**层次聚类**构建一族嵌套的划分，每个$k$对应一个划分，每个划分都由下一层更细的划分合并两个簇得到。我们学习凝聚式层次聚类。它从$n$个单点簇开始，合并最近的两个簇，共合并$n - 1$次，直到只剩一个簇。

## 链接准则

为了合并最近的簇，我们需要一个由簇中各点间距离构成的簇间不相似度$d(A, B)$。记$a = |A|$，$b = |B|$，并记$\bar a$和$\bar b$分别为$A$和$B$中各点的均值。

::: definition def:kmc-linkage (链接准则)
**链接准则**给出两个不相交的非空簇之间的不相似度$d(A, B)$。令$e_{il} = \lVert x_i - x_l \rVert$：

1. 单链接：$d(A, B) = \min \{ e_{il} : i \in A, \; l \in B \}$；
2. 完全连接：$d(A, B) = \max \{ e_{il} : i \in A, \; l \in B \}$；
3. 平均连接：$d(A, B) = \frac{1}{ab} \sum_{i \in A} \sum_{l \in B} e_{il}$；
4. Ward链接：$d(A, B) = W(A \cup B) - W(A) - W(B)$，即$A$和$B$合并时簇内平方和的增加量。
:::

::: lean def:kmc-linkage
:::

单链接关注最近的一对点，所以当一串点把两个簇连起来时，它们就算接近。全链接关注最远的一对点，所以能使每个簇的直径保持较小。平均链接介于两者之间。Ward链接采用k-means的目标，合并后使$W$增加最少的两个簇。每次合并都有一个高度，即被合并的两个簇之间的不相似度$d(A, B)$。

::: proposition prop:kmc-ward (一个沃德合并的成本)
设$A$和$B$为不相交的非空聚类。则
$$ W(A \cup B) - W(A) - W(B) = \frac{a b}{a + b} \, \lVert \bar a - \bar b \rVert^2 . $$ {#eq:kmc-ward}
:::

::: proof
$A \cup B$的平均值是$m = (a \bar a + b \bar b)/(a + b)$。将@eq:kmc-mean应用于$A$的点，以$c = m$为基准，以及应用于$B$的点，并相加：
$$ W(A \cup B) = W(A) + W(B) + a \lVert \bar a - m \rVert^2 + b \lVert \bar b - m \rVert^2 . $$
这里 $\bar a - m = \frac{b}{a + b} (\bar a - \bar b)$ 和 $\bar b - m = -\frac{a}{a + b} (\bar a - \bar b)$。所以最后两项是 $\frac{a b^2 + b a^2}{(a + b)^2} \lVert \bar a - \bar b \rVert^2 = \frac{ab}{a + b} \lVert \bar a - \bar b \rVert^2$。
:::

::: lean prop:kmc-ward
:::

所以Ward链接只需要各簇的大小和均值。对于两个点，它为$\frac12 e_{il}^2$。一般地，因子$ab/(a + b)$介于$\frac12 \min(a, b)$和$\min(a, b)$之间，所以距离相同时，大簇合并的代价比小簇高。所有合并的高度之和等于一个簇的$W$，即总$T$的@eq:kmc-total。

## Lance-Williams更新

合并之后，程序需要计算新聚类与其他每个聚类之间的不相似度。兰兰和威廉斯发现，常用链接方法可从三个旧值@lance1967中得到该不相似度。

::: theorem thm:kmc-lance-williams (Lance-Williams更新)
设$A$、$B$、$C$为互不相交的非空簇，分别含$a$、$b$、$c$个点。对@def:kmc-linkage中的每种链接，
$$ d(A \cup B, C) = \alpha_A \, d(A, C) + \alpha_B \, d(B, C) + \beta \, d(A, B) + \gamma \, \lvert d(A, C) - d(B, C) \rvert , $$ {#eq:kmc-lance-williams}
以下为系数：单链接法：$\alpha_A = \alpha_B = \frac12$，$\beta = 0$，$\gamma = -\frac12$。全链接法：$\alpha_A = \alpha_B = \frac12$，$\beta = 0$，$\gamma = \frac12$。平均链接法：$\alpha_A = \frac{a}{a + b}$，$\alpha_B = \frac{b}{a + b}$，$\beta = \gamma = 0$。沃德链接法：$\alpha_A = \frac{a + c}{a + b + c}$，$\alpha_B = \frac{b + c}{a + b + c}$，$\beta = -\frac{c}{a + b + c}$，$\gamma = 0$。
:::

::: proof
我们证明单链接和Ward链接的情形，@exr:kmc-lance-williams要求证明另外两种。记$s = d(A, C)$，$t = d(B, C)$。

单链接：$A \cup B$与$C$之间的点对，就是$A$与$C$之间的点对加上$B$与$C$之间的点对。所以$d(A \cup B, C) = \min(s, t) = \frac12 s + \frac12 t - \frac12 \lvert s - t \rvert$。

Ward 连接：设$m$是$A \cup B$的均值，$\bar c$是$C$的均值。把$a$个$\bar a$的副本和$b$个$\bar b$的副本放入@eq:kmc-mean，其均值为$m$，点为$\bar c$。按照@prop:kmc-ward证明中的计算，由此得到
$$ a \lVert \bar a - \bar c \rVert^2 + b \lVert \bar b - \bar c \rVert^2 = \frac{ab}{a + b} \lVert \bar a - \bar b \rVert^2 + (a + b) \lVert m - \bar c \rVert^2 . $$
由@prop:kmc-ward、$(a + c) \, s = a c \lVert \bar a - \bar c \rVert^2$、$(b + c) \, t = b c \lVert \bar b - \bar c \rVert^2$和$c \, d(A, B) = c \frac{ab}{a + b} \lVert \bar a - \bar b \rVert^2$。所以@eq:kmc-lance-williams右边的分子是
$$ (a + c) s + (b + c) t - c \, d(A, B) = c (a + b) \lVert m - \bar c \rVert^2 . $$
除以$a + b + c$，由@prop:kmc-ward可知，这是$\frac{(a + b) c}{a + b + c} \lVert m - \bar c \rVert^2 = d(A \cup B, C)$。
:::

::: lean thm:kmc-lance-williams
:::

该更新还表明，高度从不下降。设$A$和$B$是相似性最低的一对，因此有$s, t \ge d(A, B)$。那么$\min(s, t)$、$\max(s, t)$以及$s$和$t$的加权均值都至少为$d(A, B)$。对 Ward 连接，右边至少为$\frac{(a + c) + (b + c) - c}{a + b + c} \, d(A, B) = d(A, B)$。因此，后面的合并不会低于上一次合并，这些合并可以画成一棵带高度的树。

::: algorithm alg:kmc-agglomerative (用 Lance-Williams 更新进行凝聚聚类)
1. 使簇$\{1\}, \dots, \{n\}$成为活跃簇，使用$d(\{i\}, \{l\}) = e_{il}$，或者对 Ward 连接使用$\frac12 e_{il}^2$
2. 对于$t = 1, \dots, n - 1$：
3. | 找出两个活跃簇$A$和$B$，使$d(A, B)$最小
4. | 记录$A$和$B$在高度$h_t = d(A, B)$处的合并
5. | 对每个其他活跃簇$C$：用@eq:kmc-lance-williams计算$d(A \cup B, C)$
6. | 将$A$和$B$替换为活跃簇$A \cup B$
7. 返回这些合并及其高度
:::

包`cluster`的函数`Agglomerative`完成这些行，函数`LanceWilliams`完成第 5 行。第 3 行的搜索检查所有点对，所以程序需要$O(n^3)$次运算和$O(n^2)$内存。

```go file=examples/C5/cluster/hier.go region=kmc-lance-williams
switch link {
case Single:
    return 0.5*dAC + 0.5*dBC - 0.5*math.Abs(dAC-dBC)
case Complete:
    return 0.5*dAC + 0.5*dBC + 0.5*math.Abs(dAC-dBC)
case Average:
    return (a*dAC + b*dBC) / (a + b)
default: // Ward, with half squared distances
    return ((a+c)*dAC + (b+c)*dBC - c*dAB) / (a + b + c)
}
```

分成$k$个簇，是从前$n - k$次合并之后的状态。@fig:kmc-linkage显示了两个长条带和一个圆形组。单连接沿每个条带追踪邻近点链，找到三个组。全连接和 Ward 连接偏好紧凑的簇，所以它们横切条带。当少数点位于两组之间时，这些点链正是单连接的弱点。它们形成的链可能把两组并成一个簇，这种现象称为链式效应。

::: figure fig:kmc-linkage {fig=c5-kmc-linkage width=0.95}
两条各含 50 个点的条带和一个含 25 个点的圆形组，分别用单连接（上）、全连接（中）和 Ward 连接（下）分成三个簇。单连接找到三个组。各方法相对真实分组的调整兰德指数分别为 1、0.206 和 0.298，平均连接为 0.322。
:::

## 单链接与最小生成树

两个簇的单连接不相似度，是点的完全图中连接它们的最短边，以距离$e_{il}$为权重。Kruskal 算法每一步也添加两个连通分量之间的最短边（@alg:kruskal）。Gower 和 Ross 发现这两种方法是相同的[@gower1969]。

::: theorem thm:kmc-single-mst (戈弗和罗斯) {lean="none: Mathlib has no minimum spanning trees and no Kruskal algorithm, so no comparison with the merges of single linkage"}
设点对的距离$e_{il}$互不相同。令$e_1, \dots, e_{n-1}$为 Kruskal 算法在以$e_{il}$为权重的点的完全图上按此顺序添加的边。由@thm:kruskal-correct，它们构成一棵最小生成树$F_{n-1}$。那么单连接的第$t$次合并所合并的两个簇，正是$e_t$所连接的两个簇，高度为其长度。所以单连接的这$k$个簇，是$F_{n-1}$去掉其$k - 1$条最长边后的连通分量。
:::

::: proof
克鲁斯卡尔算法按边长顺序添加边。写$F_t = \{e_1, \dots, e_t\}$。我们对$t$进行归纳，证明在$t$次合并之后，单链接的簇就是森林$F_t$的连通分量。对于$t = 0$，两者都是单个点。

假设对$t - 1$成立。单连接把被$F_{t-1}$的两个不同连通分量之间的最短边$e$连接的两个簇合并，高度为该边的长度。由$e$的选取，每条比$e$短的边，两端都在$F_{t-1}$的同一个连通分量里。另外，$e$排在$e_{t-1}$之后：否则，Kruskal 算法在连通分量更细时就遇到$e$，其两端分开，并把它加入。连接$e_{t-1}$和$e$的边在$F_{t-1}$中形成回路，所以算法舍弃它们，加入$e = e_t$。因此，$t$次合并后的簇就是$F_t$的连通分量。

$n - k$次合并后，簇是$F_{n-k}$的连通分量，它是树$F_{n-1}$去掉其$k - 1$条最长边$e_{n-k+1}, \dots, e_{n-1}$后剩下的部分。
:::

所以单连接的开销不超过一棵最小生成树。在完全图上，Prim 算法（@alg:prim）需要$O(n^2)$次运算，函数`MSTCut`使用了它。@fig:kmc-mst展示了割树。

::: figure fig:kmc-mst {fig=c5-kmc-mst width=0.95}
三十六个点，围绕$(0, 0)$、$(4, 0.5)$和$(2, 3.5)$各 12 个。左图：以欧几里得距离为权重的完全图的最小生成树。右图：两条最长边画成虚线，长度分别为 2.201 和 2.019，剩下的三个分量各带一个标记。下一条边的长度为 0.934。这些分量就是三个组，也是单连接的三个簇。
:::

## 树状图

**树状图**把合并画成一棵树。点是底部的叶子。合并$t$在高度$h_t$处画一条横杠，连接它合并的两棵子树。在高度$h_{n-k}$和$h_{n-k+1}$之间的水平线把树切成$k$个簇。两个相邻高度之间较长的垂直空隙，提示一个自然的簇数。

@fig:kmc-dendrogram展示了 Fisher 的 150 朵鸢尾花上的 Ward 连接，有四个以厘米为单位的测量值[@fisher1936;@anderson1935]。最后五个高度是 7.33、11.75、20.48、75.65 和 526.42。在三个簇处切分，得到下表。

| 簇 | setosa | versicolor | virginica | 个数 |
| --- | --- | --- | --- | --- |
| 1 | 50 | 0 | 0 | 50 |
| 2 | 0 | 49 | 15 | 64 |
| 3 | 0 | 1 | 35 | 36 |

::: figure fig:kmc-dendrogram {fig=c5-kmc-dendrogram width=0.95}
150 朵鸢尾花上 Ward 连接的树状图。纵轴是高度的平方根，使低处的合并仍然清楚。每片叶子下方标出它所属的种：setosa 为实心，versicolor 为空心，virginica 为十字。虚线把树切成三个簇，分别有 50、64 和 36 朵花。各高度之和为 681.37，即总平方和。
:::

所以有 16 朵花分错了。其他连接分错 48 朵（单连接）、24 朵（全连接）和 14 朵（平均连接）。k-means 的 20 次运行中最好的一次也分错 16 朵，其$W = 78.85$。Ward 的切分有$W = 681.37 - 75.65 - 526.42 = 79.30$。Ward 连接的每次合并都是该步中最好的，但贪心地逐步选最好的合并，不一定得到最好的划分。

::: check chk:kmc-hierarchical
1. 直线上有四个点，位于 0、1、3 和 7。手算单连接和全连接，并给出各次合并的高度。
2. 两个聚类分别有 2 个和 3 个点，其均值为 $(0, 0)$ 和 $(5, 0)$。求 Ward 不相似性。
3. 由@thm:kmc-single-mst，单连接树状图中的最大高度是多少？
:::
