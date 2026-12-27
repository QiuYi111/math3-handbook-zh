---
title: 图特的弹簧画法
---

D1 把边画成折线。本节说明：直线段就够了，而且每个3-连通平面图甚至还有一种画法，使每个面都是凸多边形。这个方法由 W. T. Tutte 提出 [@tutte1963]。把某一个面的顶点固定在一个凸多边形上，并把边看成弹簧。于是其余的每个顶点都停在它各邻点的平均位置。

## 凸画法

::: definition def:kur-convex-drawing (凸画法) {lean="none: needs the faces of straight-line drawings, which Mathlib does not have"}
图$G$的**凸画法**是指这样一种画法：每条边都是直线段，每个内部面都是凸多边形的内部。外侧面必须是凸多边形的外部。
:::

设$G$是连通图，设$C$是$G$的一个环$c_1 c_2 \dots c_k$。把$c_1, \dots, c_k$按顺序放在凸多边形的各个顶点$q_1, \dots, q_k$上，且没有三个顶点共线。我们把其余的顶点称为内顶点，并寻找平面上的点$p_v$，使每个顶点$v$对应一个点，且满足$p_{c_i} = q_i$和
$$ \deg(v)\, p_v = \sum_{w \in N(v)} p_w \qquad \text{for each inner vertex } v . $$ {#eq:kur-barycentre}
因此，每个内部顶点位于其邻点的质心处。两个坐标给出两个具有相同矩阵的线性方程组。

::: proposition prop:kur-barycentre-solution (弹簧方程有唯一解) {lean="none: needs the spring equations and the faces of a drawing; the proof is long"}
设$G$连通。则@eq:kur-barycentre恰有一个解。若$G$是3-连通的，则每个内顶点都严格位于多边形内部。
:::

::: proof
设 $I$ 为内顶点集合，设 $M$ 为 $x$ 坐标系的系统矩阵，按 $I$ 索引。元素 $(v, v)$ 为 $\deg(v)$，若 $vw$ 是一条边，则元素 $(v, w)$ 为 $-1$，否则为 $0$。对于 $\mathbf{x} \in \mathbb{R}^I$，如同在 @eq:gmx-laplacian-form 中所示，
$$ \mathbf{x}^{\mathsf T} M \mathbf{x} = \sum_{vw \in E(G[I])} (x_v - x_w)^2 + \sum_{v \in I} d_C(v)\, x_v^2 , $$
其中$d_C(v)$是$v$在$C$上的邻点数。若这个数为0，则$\mathbf{x}$在$G[I]$的每个连通分量$D$上为常数，且当$v$在$C$上有一个邻点时，$x_v = 0$。每个$D$都有这样的顶点，因为$G$是连通的。所以$\mathbf{x} = 0$，矩阵$M$是正定且可逆的，方程组有唯一解。

现在设$G$是3-连通的，设$\ell$是平面上的线性函数，它在多边形上的最大值为$\mu$。至多有两个顶点使$\ell = \mu$成立，因为没有三个顶点共线。假设某个内顶点使$\ell(p_v) \ge \mu$成立，并设$\nu \ge \mu$是所有顶点上$\ell(p_v)$的最大值。设$D$是$G[I]$的一个连通分量，它含有取值为$\nu$的顶点。取值为$\nu$的顶点等于其邻点的平均位置，因此它的所有邻点也都取值为$\nu$。于是$D$中的所有顶点以及$D$在$C$上的所有邻点都取值为$\nu$。这些邻点都是多边形的顶点，所以$\nu = \mu$，且$D$在$C$上至多有两个邻点。它们把$D$与$C$的其他顶点分开，这与3-连通性矛盾。因此，对所有内顶点$v$和所有$\ell$，都有$\ell(p_v) < \mu$，这就是说$p_v$严格位于多边形内部。
:::

图特定理的其余部分需要对每个顶点周围邻点的顺序作更长的论证，我们只陈述它。

::: theorem thm:kur-tutte-embedding (图特定理) {lean="none: Tutte's embedding theorem is not in Mathlib, and it needs the faces of drawings"}
设$G$是3-连通平面图，设$C$是$G$的某个画法中一个面的边界。把$C$的顶点按顺序放在一个凸多边形上，并求解@eq:kur-barycentre。那么，边$vw$对应的线段$p_v p_w$构成$G$的一个凸画法，其中$C$是外侧面。
:::

证明见@tutte1963和@diestel2017第4章。例如取立方体$Q_3$，画成外正方形，它的四个顶点$u_1, \dots, u_4$构成一个中心为$0$的正方形。每个内顶点$v_i$的邻点是$u_i$、$v_{i-1}$和$v_{i+1}$。试取$p_{v_i} = t u_i$。则$u_{i-1} + u_{i+1} = 0$，而@eq:kur-barycentre变为$3 t u_i = u_i$，所以$t = 1/3$。内正方形是外正方形按$1/3$缩放的，如图@fig:kur-tutte-embedding所示。

::: algorithm alg:kur-tutte-embedding (图特的画法)
输入：一个3-连通平面图$G$，以及$G$的某个画法中的一个面环$c_1 \dots c_k$。

1. 在凸多边形的各个顶点处放置$c_1, \dots, c_k$，按此顺序。
2. 对于每一个其他顶点$v$，写出@eq:kur-barycentre中关于$p_v$坐标的两个方程。
3. 解两个线性方程组
4. 画出每条边$vw$，作为从$p_v$到$p_w$的线段。
:::

`examples/D3/planarity`中的函数`Tutte`把外顶点放在点$(k, k^2)$上，其中$k = 0, 1, 2, \dots$。这些点在一条抛物线上，因此构成凸多边形。它在有理数范围内精确求解该方程组：

```go file=examples/D3/planarity/planarity.go region=tutte
idx, free := map[int]int{}, []int{}
for v := 0; v < n; v++ {
    if !fixed[v] {
        idx[v] = len(free)
        free = append(free, v)
    }
}
k := len(free)
// row i: deg(v) x_v - (sum of x_w over free neighbours w) = sum of x_w over fixed neighbours w
a := make([][]*big.Rat, k)
for i, v := range free {
    a[i] = make([]*big.Rat, k+2)
    for j := range a[i] {
        a[i][j] = new(big.Rat)
    }
    a[i][i].SetInt64(int64(g.Degree(v)))
    for _, w := range g.Neighbors(v) {
        if fixed[w] {
            a[i][k].Add(a[i][k], pt[w].X)
            a[i][k+1].Add(a[i][k+1], pt[w].Y)
        } else {
            a[i][idx[w]].Sub(a[i][idx[w]], big.NewRat(1, 1))
        }
    }
}
solve(a)
for i, v := range free {
    pt[v] = Point{a[i][k], a[i][k+1]}
}
```

测试用精确运算验证：对200个顶点数不超过20的随机三角剖分，以及立方体和十二面体，都没有两条边相交。

::: figure fig:kur-tutte-embedding {fig=d3-kur-tutte-embedding width=0.8}
图特的画法。(a) 立方体：内正方形是外正方形按$1/3$缩放的。(b) 十二面体，外五边形：内顶点向中心聚集，但每个面都是凸的。
:::

## 每个平面图都有直边画法

::: theorem thm:kur-fary (法里定理) {lean="none: Fáry's theorem is not in Mathlib, and it needs straight-line drawings"}
每一个平面图都有一个画法，使得每一条边都是直线段。
:::

::: proof
顶点数不超过三个的图都有这样的画法。设$G$是平面图，有$n \ge 4$个顶点。由@prop:kur-triangulation-edges，$G$是某个极大平面图$T$的生成子图，且$T$是3-连通的。$T$的每个画法都是三角剖分，所以它的一个面由三角形$C$围成。@thm:kur-tutte-embedding用直线段画出$T$，并以$C$为外三角形。删去$T$中不在$G$里的边。
:::

I. Fáry 于 1948 年用直接归纳法证明了这一点 [@fary1948]。图特的方法给出了更多：画法来自一个线性方程组，并且它的面是凸的。它的缺点在于数字的大小。远离外侧面的顶点会靠得很近，如@fig:kur-tutte-embedding中的十二面体所示。

## 每个3-连通图都只有一种画法

对3-连通平面图来说，面与画法无关。3-连通平面图中的环$C$是一个面的边界，当且仅当$C$是诱导环且$G - V(C)$是连通的 [@diestel2017第4章]。这个条件不涉及画法，由此得到 H. Whitney 的以下定理。

::: theorem thm:kur-whitney-unique (惠特尼关于画法唯一的定理) {lean="none: needs the faces of plane drawings, which Mathlib does not have"}
3-连通平面图的所有画法中，界定各个面的是同样的那些环。
:::

所以一个3-连通平面图只有一套面，也只有一个对偶图。2-连通图则可能有很多：把2-分离的一侧翻转过来，有些面就会改变。立方体在每种画法中都有6个面，图特的方法可以用其中任意一个作为外侧面。

::: check chk:kur-tutte
1. 按@alg:kur-tutte-embedding来画$K_4$，并以三角形作为外侧面。第四个顶点在哪里？
2. 为什么外侧面必须是@thm:kur-tutte-embedding的某个画法中的面？
3. 轮图$W_5$由一个中心和一个长度为5的环组成，中心连接到环上的每个顶点。哪些环界定它的面？
:::
