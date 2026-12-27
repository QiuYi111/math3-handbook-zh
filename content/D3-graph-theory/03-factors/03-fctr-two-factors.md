---
title: 2-因子
---

一个偶度正则图可以有奇数个顶点，此时它没有1-因子。2-因子没有这种障碍。彼得森证明了每个偶度正则图都有2-因子。他的思路是把欧拉回路与柯尼希定理结合起来。

## 彼得森2-因子定理

::: theorem thm:fctr-petersen-two-factor (彼得森的2-因子定理) {lean="none: needs Euler tours and Kőnig's theorem on regular bipartite graphs; the proof is long"}
设 $k \ge 1$。每一个 $2k$-正则图都有一个 2-因子。
:::

::: proof
$G$的每个顶点度数均为偶数，因此$G$的每个连通分量都存在欧拉回路（由@thm:euler-trail）。沿这些回路行走，并将每条边朝行走方向定向。每次经过一个顶点，都会进入一次并离开一次，这一点在起点处也成立，因为回路是闭合的。因此，每个顶点有$k$条出弧和$k$条入弧。

构造一个二部图 $H$，包含每个顶点 $v$的两个副本 $v^+$ 和 $v^-$。对于每条从 $u$ 到 $v$ 的弧，连接 $u^+$ 到 $v^-$。每个顶点 $H$ 的度为 $k$，因此 $H$ 存在一个完美匹配 $N$，依据 @cor:match-regular。

对于每个顶点$u$，匹配$N$包含一条边$u^+ v^-$和一条边$w^+ u^-$。它们分别来自一个从$u$出发的弧$u v$和一个进入$u$的弧$w u$。这些是$G$的不同边：如果它们是同一条边，那么$v = w$，边$uv$将同时携带两个方向的弧。因此，来自$N$的$G$的边使每个顶点的度数恰好为2。它们构成一个2-因子。
:::

@fig:fctr-euler-split沿用八面体的证明，而@fig:fctr-two-factor展示了结果。

::: figure fig:fctr-euler-split {fig=d3-fctr-euler-split width=0.8}
左：正八面体，一个4-正则图，其欧拉回路以箭头表示为$0\,1\,3\,5\,1\,2\,3\,4\,5\,0\,2\,4\,0$。右：图$H$，每条从$u$到$v$的箭头对应一条边$u^+ v^-$。该图是2-正则的，粗线边构成它的完美匹配。
:::

::: figure fig:fctr-two-factor {fig=d3-fctr-two-factor width=0.4}
@fig:fctr-euler-split的完美匹配将$0 \to 2 \to 4 \to 0$和$1 \to 3 \to 5 \to 1$配对，因此2-因子是由两个三角形（实线）构成。其余边形成六边形$0\,1\,2\,3\,4\,5$（虚线），构成另一个2-因子。
:::

::: corollary cor:fctr-two-factorable (偶数度的正则图) {lean="none: rests on Petersen's 2-factor theorem"}
每个$2k$-正则图，若$k \ge 1$，都可分解为2-因子。
:::

::: proof
数学归纳法对$k$进行证明。取一个2-因子$F$，通过@thm:fctr-petersen-two-factor实现。则$G - F$是$2(k - 1)$-正则图。对于$k = 1$，它没有边。对于$k \ge 2$，它可通过归纳法分解为2-因子，且$F$完成了分解。
:::

## 算法

证明是一个算法，该程序复用了D1中的两个程序。

::: algorithm alg:fctr-two-factor (一个来自欧拉回路的2-因子)
1. 找出每个连通分支的一个欧拉回路，使用@alg:hierholzer
2. 对电路中从$u$到$v$每一步，向二分图$H$添加边$u^+ v^-$
3. 找出图$H$的一个完美匹配$N$，满足条件@alg:bipartite-matching
4. 返回$G$中满足$u^+ v^- \in N$的边$uv$
:::

这是函数`TwoFactor`的`examples/D3/factors`。等式$H$左边包含顶点$u^+$，右边包含顶点$v^-$。

```go file=examples/D3/factors/factors.go region=twofactor
n := g.N()
b := matching.Graph{L: n, R: n, Adj: make([][]int, n)}
for _, comp := range components(g) {
    local := make(map[int]int, len(comp)) // the number of each vertex inside its component
    for i, v := range comp {
        local[v] = i
    }
    var edges [][2]int
    for _, e := range g.Edges() {
        if i, ok := local[e[0]]; ok {
            edges = append(edges, [2]int{i, local[e[1]]})
        }
    }
    walk := euler.Circuit(len(comp), edges)
    for s := 0; s+1 < len(walk); s++ { // the step u -> v of the circuit
        u, v := comp[walk[s]], comp[walk[s+1]]
        b.Adj[u] = append(b.Adj[u], v)
    }
}
matchL, _, _ := matching.Max(b)
factor := make([][2]int, n)
for u, v := range matchL {
    factor[u] = [2]int{u, v} // u leaves by the edge uv
}
return factor
```

由D1可知，欧拉回路和二部匹配所花的时间最多与$nm$成正比。函数`TwoFactorization`调用`TwoFactor`共$k$次，并逐个移除因子，如@cor:fctr-two-factorable所示。测试构造了300个随机的$2k$-正则图，它们是随机哈密顿圈的并，有些图有两个分量。它检查这些因子是否为2-正则，并且是否划分了边集。

## 哈密顿分解

最优的2-因子分解仅使用哈密顿回路。

::: definition def:fctr-hamiltonian-decomposition (哈密顿分解)
一个图的**哈密顿分解**是指其一个2-因子分解，其中每个2-因子都是一个哈密顿环。
:::

::: lean def:fctr-hamiltonian-decomposition
:::

完全图 $K_{2k+1}$ 是 $2k$-正则的，瓦利基在 1880 年代发现了它的哈密顿分解。把 $2k$ 个顶点放在圆周上，再把一个顶点 $\infty$ 放在圆心。一条沿圆周上的平行弦走成的锯齿形路径，经 $\infty$ 闭合，就是一个哈密顿圈。它的 $k$ 次旋转中，每条边恰好用到一次，如 @fig:fctr-walecki 所示。

::: figure fig:fctr-walecki {fig=d3-fctr-walecki width=0.85}
$K_7$ 分解为三个哈密顿圈，这就是瓦利基的构造，其中 6 充当 $\infty$。圈 $i$ 从 6 出发到 $i$，沿平行弦在六边形中来回折返到 $i + 3$，再回到 6。顶点 6 不在圆心，所以没有直径经过它。
:::

::: theorem thm:fctr-walecki (瓦列基) {lean="none: Mathlib has no Hamiltonian decompositions; the explicit construction is long"}
对每一个 $k \ge 1$，完全图 $K_{2k+1}$ 都有哈密顿分解。
:::

::: proof
取顶点 $\infty$ 和 $0, 1, \dots, 2k - 1$，所有算术都按模 $2k$ 计算。对每个 $i = 0, \dots, k - 1$，令 $P_i$ 为下面的路径：
$$ i,\ i + 1,\ i - 1,\ i + 2,\ i - 2,\ \dots,\ i - (k - 1),\ i + k . $$
它依次经过 $0 \le j \le k$ 中的 $i + j$ 和 $1 \le j \le k - 1$ 中的 $i - j$。这是模 $2k$ 下 $2k$ 个不同的数，所以 $P_i$ 是顶点集 $0, \dots, 2k - 1$ 的一条哈密顿路，两端是 $i$ 和 $i + k$。它的边是 $\{i + j, i - j\}$（和为 $2i$）和 $\{i - j, i + j + 1\}$（和为 $2i + 1$）。把 $P_i$ 用边 $\infty i$ 和 $\infty (i + k)$ 闭合，得到 $C_i$，它是一个哈密顿圈。

一条边 $ab$ 与 $a, b \ne \infty$ 共存于 $P_i$ 的条件是 $a + b \equiv 2i$ 或 $a + b \equiv 2i + 1$。$\{2i, 2i + 1\}$ 与 $i = 0, \dots, k - 1$ 这一对是不相交的，因此没有一条边同时存在于两条路径中。一条边 $\infty a$ 仅在 $a \equiv i$ 或 $a \equiv i + k$ 时存在于 $C_i$ 中，这种情况在一条 $i$ 中成立。因此这些环是边不相交的。它们共有 $k(2k + 1)$ 条边，这恰好是 $K_{2k+1}$ 的边数。因此它们划分了所有边。
:::

和 $a + b$ 相同的弦在图中互相平行，这就解释了 @fig:fctr-walecki 中的锯齿形。

::: algorithm alg:fctr-walecki (瓦利基的构造)
1. 给顶点 $0, 1, \dots, 2k$ 编号，让 $2k$ 充当 $\infty$
2. 对每个 $i = 0, \dots, k - 1$，返回圈 $2k,\ i,\ i + 1,\ i - 1,\ \dots,\ i + k$，其余顶点都按模 $2k$ 计算
:::

```go file=examples/D3/factors/factors.go region=walecki
m := 2 * k
cycles := make([][]int, k)
for i := 0; i < k; i++ {
    c := []int{m, i} // the extra vertex, then the zigzag from i
    for j := 1; j < k; j++ {
        c = append(c, (i+j)%m, (i-j+m)%m)
    }
    cycles[i] = append(c, (i+k)%m)
}
return cycles
```

该测试对 $k = 1, \dots, 15$ 检查每个圈是否都是哈密顿圈，以及各圈是否把每条边恰好用一次。它还用同样的方法检查 D1 中 $K_2, K_4, \dots, K_{20}$ 的循环赛。

::: check chk:fctr-two-factors
1. 在@fig:fctr-euler-split中，找出$H$的另一个完美匹配。它对应的2-因子是什么？
2. 设 $k = 1$，因此 $G$是若干不相交循环的并集。证明中的图 $H$是什么？证明返回的是哪一个2-因子？
3. 写出 $k = 3$ 时瓦利基构造中的圈 $C_1$，并与 @fig:fctr-walecki 比较。
:::
