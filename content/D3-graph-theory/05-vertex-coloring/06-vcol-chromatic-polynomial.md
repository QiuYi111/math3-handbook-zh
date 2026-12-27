---
title: 图的染色多项式
---

G. D. Birkhoff 在1912年 [@birkhoff1912] 数出了用$k$种颜色对地图作正常着色的方法数。他希望证明当$k = 4$时这个数为正。这一计划没有成功，但这个数有丰富的结构。

::: definition def:vcol-chromatic-polynomial (染色多项式)
设$G$是一个图，$k \ge 0$是一个整数。则$P(G, k)$是用集合$\{1, \dots, k\}$中的颜色对$G$作正常着色的方法数。不必用到全部$k$种颜色。
:::

::: lean def:vcol-chromatic-polynomial
:::

所以$\chi(G)$是使$P(G, k) > 0$成立的最小$k$。没有边的图$\overline{K_n}$满足$P(\overline{K_n}, k) = k^n$。对于$K_n$，顶点依次取不同的颜色，因此
$$ P(K_n, k) = k (k - 1) (k - 2) \cdots (k - n + 1) . $$
下面的递推表明，对每个$G$，这个数都是关于$k$的次数为$n$的多项式。我们称它为$G$的**染色多项式**，并记它在实数$x$处的值为$P(G, x)$。

## 删除与收缩

基本工具是对边的递归处理。对于一条边$e = uv$，图$G/e$是第一章中所述的收缩操作：$u$和$v$合并为一个顶点，该顶点与$u$和$v$的所有邻接顶点相邻。若两条边变为平行边，则保留为一条边。

::: theorem thm:vcol-deletion-contraction (删除与收缩)
对于图$G$的每一条边$e$，
$$ P(G, k) = P(G - e, k) - P(G / e, k) . $$ {#eq:vcol-deletion-contraction}
:::

::: proof
设 $e = uv$。$G - e$的正常着色分为两组。在第一组中，$u$与$v$颜色不同。这些正是$G$的正常着色。在第二组中，$u$与$v$颜色相同。这样的着色给出$G/e$的一个正常着色，公共颜色赋给合并后的顶点。每个$G/e$的正常着色都恰好来自这一组中的一个着色。所以 $P(G - e, k) = P(G, k) + P(G/e, k)$。
:::

::: lean thm:vcol-deletion-contraction
:::

右边的图边数较少。没有边的图有 $k^n$ 种着色方式，因此对边数进行归纳可知 $P(G, k)$ 是 $k$ 的多项式。@fig:vcol-deletion-contraction 将递归应用于 $C_4$。

::: figure fig:vcol-deletion-contraction {fig=d3-vcol-deletion-contraction width=0.9}
删除与收缩：(a) 圈 $C_4$及边 $e = uv$的删除与收缩。(b) 图 $C_4 - e$是一条路径，有 $k (k - 1)^3$ 种正常着色。(c) 图 $C_4 / e$是三角形，有$k (k - 1) (k - 2)$种正常着色。
:::

::: example ex:vcol-four-cycle (四圈)
由@fig:vcol-deletion-contraction，
$$ P(C_4, k) = k (k - 1)^3 - k (k - 1)(k - 2) = k (k - 1)(k^2 - 3k + 3) = k^4 - 4k^3 + 6k^2 - 3k . $$
当$k = 2$时，这给出沿着圈交替取色的两种着色。
:::

::: proposition prop:vcol-tree-polynomial (树与环) {lean="none: Mathlib has no chromatic polynomial, and the D3 count of colorings is a number, not a polynomial"}
每棵有 $n$ 个顶点的树 $T$ 都满足 $P(T, k) = k (k - 1)^{n-1}$。对于 $n \ge 3$，圈 $C_n$ 满足
$$ P(C_n, k) = (k - 1)^n + (-1)^n (k - 1) . $$ {#eq:vcol-cycle-polynomial}
:::

::: proof
对于树，对 $n$ 用归纳法。$n = 1$ 的情形是显然的。对于 $n \ge 2$，设 $v$ 是$T$的叶。每个对$T - v$的正常着色都可按$k - 1$种方式扩充，因为$v$必须避开它唯一邻点的颜色。所以$P(T, k) = (k - 1) P(T - v, k)$。

对于圈，对 $n$ 用归纳法。当$n = 3$时，$P(C_3, k) = k(k - 1)(k - 2) = (k - 1)^3 - (k - 1)$。对于$n \ge 4$，取圈 $C_n$ 的边 $e$。则$C_n - e$是一条有 $n$ 个顶点的路径，而$C_n / e$是$C_{n-1}$。由@thm:vcol-deletion-contraction和归纳法，得
$$ P(C_n, k) = k (k - 1)^{n-1} - (k - 1)^{n-1} - (-1)^{n-1} (k - 1) = (k - 1)^n + (-1)^n (k - 1) . $$
:::

不同的图可以有相同的多项式：所有具有$n$个顶点的树都如此。

## 系数

::: proposition prop:vcol-polynomial-coefficients (系数) {lean="none: Mathlib has no chromatic polynomial, so its coefficients are not available"}
设$G$有$n \ge 1$个顶点和$m$条边，记作$P(G, k) = \sum_{i=0}^{n} c_i k^i$。则：

1. $c_n = 1$ 和 $c_{n-1} = -m$；
2. 系数符号交替：$(-1)^{n-i} c_i \ge 0$对所有$i$成立；
3. $c_0 = 0$.
:::

::: proof
对 $m$ 用归纳法。若$m = 0$，则$P(G, k) = k^n$，三个结论都成立。设$m \ge 1$，并取边 $e$。图 $G - e$ 有$n$个顶点和$m - 1$条边。图$G/e$有$n - 1 \ge 1$个顶点，至多$m - 1$条边。由归纳法，$P(G - e, k) = k^n - (m - 1) k^{n-1} + \dots$和$P(G/e, k) = k^{n-1} - \dots$。按 @eq:vcol-deletion-contraction 的方式相减，得$c_n = 1$和$c_{n-1} = -(m - 1) - 1 = -m$。

关于符号，$k^i$在$P(G - e, k)$中的系数的符号为$(-1)^{n-i}$，或者为零。$k^i$在$P(G/e, k)$中的系数的符号为$(-1)^{n-1-i}$，或者为零，所以它的相反数的符号为$(-1)^{n-i}$，或者为零。两个同号数相加，和的符号与它们相同。两个常数项都是零，所以$c_0 = 0$。
:::

所以色多项式没有负根。对于$x < 0$，每一项$c_i x^i$的符号为$(-1)^{n-i} (-1)^i = (-1)^n$或为零，且项$x^n$不为零。因此$(-1)^n P(G, x) > 0$。连通分支的数量是最小的$i$，满足$c_i \ne 0$（@exr:vcol-components）。

$-1$ 的值也表示某类信息。如果 $G$ 具有无有向环，则称其为 [acyclic]{.idx}。

::: theorem thm:vcol-stanley (斯坦利定理) {lean="none: needs the chromatic polynomial at a negative value and acyclic orientations, which Mathlib does not have"}
对每一张有$n$个顶点的图$G$，$(-1)^n P(G, -1)$是$G$的无环定向的个数。
:::

R. 斯坦利在1973年证明了这一点[@stanley1973]。对于$K_n$，其值为$n!$，而$K_n$的无环定向就是它顶点的一个线性序。

## 计算多项式

::: algorithm alg:vcol-chromatic-polynomial (用删除与收缩求染色多项式)
**输入：** 一张图，顶点为$0, \dots, n - 1$，由边表给出。

**输出：** 其染色多项式的系数$c_0, \dots, c_n$。

1. 若无边，返回 $k^n$。
2. 否则，取第一条边$e = uv$。通过递归，计算$G - e$的多项式和$G/e$的多项式。
3. 返回两者的差。
:::

`examples/D3/coloring`中的程序`chrom`使用精确整数。为了得到$G/e$，程序把$v$并入$u$，并给最后一个顶点自由编号$v$。

```go file=examples/D3/coloring/coloring.go region=chrompoly
p := make([]*big.Int, n+1)
for i := range p {
    p[i] = new(big.Int)
}
if len(edges) == 0 { // n vertices and no edge: k^n
    p[n].SetInt64(1)
    return p
}
u, v := edges[0][0], edges[0][1]
rest := edges[1:]
// G / e: v merges into u, and the last vertex n-1 takes the number v
merged := [][2]int{}
seen := map[[2]int]bool{}
for _, e := range rest {
    a, b := e[0], e[1]
    if a == v {
        a = u
    }
    if b == v {
        b = u
    }
    if a == n-1 {
        a = v
    }
    if b == n-1 {
        b = v
    }
    f := [2]int{min(a, b), max(a, b)}
    if !seen[f] { // two edges to the same vertex become one
        seen[f] = true
        merged = append(merged, f)
    }
}
del, con := chrom(n, rest), chrom(n-1, merged)
for i := range del {
    p[i].Set(del[i])
    if i < len(con) {
        p[i].Sub(p[i], con[i]) // P(G) = P(G - e) - P(G / e)
    }
}
return p
```

每次调用会再调用两次，且每次边数少一条，所以时间是$2^m$乘以一个多项式的上界。测试把结果与$k \le 5$时所有着色的个数比较。由于测试$P(G, 3) > 0$判断$G$是否3-可着色，而这是NP完全问题，因此不太可能有快速方法。

@fig:vcol-chromatic-poly画出了三个染色多项式在小整数附近的图像。

::: figure fig:vcol-chromatic-poly {fig=d3-vcol-chromatic-poly width=0.75}
$C_4$、$C_5$和$K_4 - e$的染色多项式，其中$-0.3 \le k \le 2.8$。三者在$k = 0$和$k = 1$处都为零。图$C_5$和$K_4 - e$需要三种颜色，所以它们的多项式在$k = 2$处也为零。$C_4$的多项式在$k = 2$处为正，因为$C_4$是二部图。
:::

用这些术语说，四色定理[@appel1977]说的是：对每一张平面图$G$，$P(G, 4) > 0$。

::: check chk:vcol-chromatic-polynomial
1. 计算 $P(K_{1,3}, k)$ 和 $P(K_4 - e, k)$。
2. $k^4 - 3k^3 + 3k^2$能否是染色多项式？
3. 由@ex:vcol-four-cycle求$C_4$的无环定向的个数。
:::
