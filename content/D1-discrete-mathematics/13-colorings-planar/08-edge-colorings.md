---
title: 边着色
---

八支队伍参加一个比赛，每两队之间比赛一次，每轮中每队恰好进行一场比赛。需要多少轮？把队伍看作$K_8$的顶点，把比赛看作它的边。一轮是没有队伍比赛两次的一组比赛，即一个匹配（@def:matching），所以赛程把$K_8$的28条边分成若干个匹配。每队要参加7场比赛，每轮一场，所以至少需要7轮。我们来证明7轮就够了。

## 边的着色

::: definition def:edge-coloring (边着色)
设$G$为图，$k \ge 1$。 $G$的**边着色**（用$k$种颜色）是从$G$的边到$\{1, \dots, k\}$的函数，使得有公共端点的两条边颜色不同。**色指数**$\chi'(G)$是使$G$有$k$种颜色的边着色的最小$k$。
:::

::: lean def:edge-coloring
:::

在度为$d$的顶点处，$d$条边需要$d$种不同的颜色。所以
$$ \chi'(G) \ge \Delta(G) . $$ {#eq:col-index-lower}
贪心法给每条边染上它的两个端点都没用过的最小颜色。一条边至多与$2\Delta(G) - 2$条其他边共用一个端点，所以至多用$2\Delta(G) - 1$种颜色。实际结果离下界要近得多，这一点由V. G. 维津在1964年证明。

::: theorem thm:col-vizing (Vizing定理) {lean="none: this library has only the lower bound, not the upper bound of the theorem"}
每个图$G$都有$\Delta(G) \le \chi'(G) \le \Delta(G) + 1$。
:::

证明见[@west2001, 第7.1节]。两个值都能取到。偶环有$\chi' = 2 = \Delta$。奇环$C_n$有$\chi' = 3 = \Delta + 1$，因为每个颜色类都是一个匹配，至多包含$n$条边中的$(n - 1)/2$条，所以两个颜色类不能包含所有边。

## 循环赛

::: proposition prop:col-round-robin (完全图的边着色)
设$n \ge 2$。当$n$是偶数时，$\chi'(K_n) = n - 1$；当$n$是奇数时，$\chi'(K_n) = n$。
:::

::: proof
设$n$为偶数，$m = n - 1$为奇数。把顶点记为$0, 1, \dots, m - 1$和$\infty$。对每一轮$r \in \{0, \dots, m - 1\}$，令$M_r$由满足$i \ne j$、$i, j < m$和$i + j \equiv 2r \pmod{m}$的边$\{i, j\}$，以及边$\{r, \infty\}$组成。

我们证明 $M_r$ 是一个完美匹配。因为 $m$ 是奇数，所以 2 在模 $m$ 下有逆元。任取顶点 $i < m$。它在 $M_r$ 中的配对伙伴是满足 $j \equiv 2r - i \pmod m$ 的 $j$，而这个 $j$ 是唯一的。它恰好等于 $i$ 当且仅当 $2i \equiv 2r$，即当 $i = r$ 时。于是每个 $i \ne r$ 在小于 $m$ 的数中恰好有一个伙伴 $j \ne i$，而 $r$ 一个也没有；$r$ 与 $\infty$ 配对。每条边恰好属于一个 $M_r$，因为 $r$ 被 $2r \equiv i + j$ 固定，而对边 $\{i, \infty\}$ 则被 $r = i$ 固定。因此，这 $m$ 轮给出了一个用 $m = n - 1$ 种颜色的边着色。由 @eq:col-index-lower 得 $\chi'(K_n) \ge \Delta = n - 1$。

设 $n$ 是奇数。图 $K_n$ 中的匹配至多有 $(n - 1)/2$ 条边，因此 $k$ 个匹配至多覆盖 $k(n - 1)/2$ 条边。全部 $n(n - 1)/2$ 条边都必须被覆盖，所以 $k \ge n$。至于上界，添加一个顶点得到 $K_{n+1}$，用 $n$ 种颜色给它的边着色，然后再把这个新顶点删去。
:::

::: lean prop:col-round-robin
:::

下面的 Go 函数构造这个赛程表。它用到了 $(m + 1)/2$ 是 2 在模 $m$ 下的逆元，因为 $2 \cdot (m + 1)/2 = m + 1 \equiv 1$。

```go file=examples/D1/coloring/coloring.go region=roundrobin
m := n - 1 // the number of rounds; n is even
col := make([][]int, n)
for i := range col {
    col[i] = make([]int, n)
}
for i := 0; i < m; i++ {
    for j := i + 1; j < m; j++ {
        r := (i + j) * (m + 1) / 2 % m // the r with 2r = i + j mod m
        col[i][j], col[j][i] = r, r
    }
    col[i][m], col[m][i] = i, i // i meets m in round i, the one round without a partner
}
return col
```

对于开赛阶段八支队伍的情形，有 $m = 7$，第 7 队扮演 $\infty$ 的角色。在第 0 轮中，第 0 队对阵第 7 队，其余比赛是 $\{1, 6\}$、$\{2, 5\}$ 和 $\{3, 4\}$，也就是和为 7 的配对，而 7 模 7 等于 0。

::: example ex:col-index-examples (染色指数)
1. 有 $d$ 片叶子的星图满足 $\chi' = d$：它的所有边都共用中心，而且 $d$ 种颜色就够了。
2. 完全二部图 $K_{3,3}$ 满足 $\chi' = 3$。把它的两部分记作 $\{u_0, u_1, u_2\}$ 和 $\{w_0, w_1, w_2\}$，并给边 $u_i w_j$ 涂上颜色 $i + j \bmod 3$。
:::

第二个例子是 D. Kőnig 1916 年一个定理的特例：每个二部图都满足 $\chi'(G) = \Delta(G)$。@exr:col-konig-edge 要求你对正则二部图证明这个结论。

::: pitfall pit:col-index-not-chromatic (色指数不等于色数)
符号 $\chi(G)$ 和 $\chi'(G)$ 看起来相似，但刻画的是不同的东西。有 $d$ 片叶子的星图满足 $\chi = 2$ 和 $\chi' = d$。完全图 $K_4$ 满足 $\chi = 4$ 和 $\chi' = 3$。适用于其中一个的界不能直接搬到另一个上。
:::

::: check chk:col-edge
1. $\chi'(K_6)$ 是多少？写出证明中所构造赛程表的第 0 轮。
2. 求 $\chi'(C_7)$ 和 $\chi'(K_7)$。
3. 一个图有一个度数为 5 的顶点。关于它的色指数，你能得出什么结论？
:::
