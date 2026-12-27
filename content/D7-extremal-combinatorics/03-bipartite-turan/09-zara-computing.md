---
title: 计算
---

计算机搜索可以求出@fig:zara-reiman中小规模的$z(n, n; 2, 2)$值。8行8列的0-1矩阵共有$2^{64}$个，所以搜索需要两个办法：利用对称性，及早停止。

## 搜索

*对称性。* 行或列的重新排列不会改变结果。因此，我们可以假设行中1的个数从上到下不增加。所有行中完全相同的列构成一个类，我们可以在同一类内的列之间进行交换。因此，我们可以假设下一行的1都位于每个类的起始位置。该行会将每个类最多分割成两个较小的类。

*上界。* 假设还缺$r$行。一行有$c$个1，就用$\binom{c}{2}$对列，而任何一对列都不能用两次。设$P$为至今还没有被任何行用过的列对数，设$c$为最后一行的1的个数。缺少的各行每行至多有$c$个1，它们的1的个数之和$\binom{c_i}{2}$至多为$P$。我们计算$\sum c_i$的最大可能值。如果这个值不足以超过目前最好的矩阵，我们就停止。

为了求这个最大和，从空行开始，逐个添加1。一行从$c - 1$个1增加到$c$个1，会增加$c - 1$对新的列对。代价随$c$的增大而增大，所以最好逐层把所有行填到同一高度，一层一层地填。下面几行就是这样做的，其中`top`是$c$，`pairs`是$P$。

```go file=examples/D7/zarankiewicz/zarankiewicz.go region=rest
sum := 0
for c := 1; c <= top; c++ {
    // a row with c-1 ones gets one more and uses c-1 new pairs of columns
    k := r
    if c > 1 && pairs/(c-1) < k {
        k = pairs / (c - 1)
    }
    sum += k
    pairs -= k * (c - 1)
    if k < r {
        break
    }
}
return sum
```

::: algorithm alg:zara-search (没有矩形的最优矩阵)
输入：数字$m, n \ge 1$。状态包括：行的列表、相同列构成的类、空闲列对数$P$，以及1的个数。开始时，最优矩阵为空。

1. 如果列表有$m$行，将其记录为最佳矩阵并返回。
2. 遍历所有这样的行：它与前面每一行至多有一列同时为1。只取那些1都位于各类开头的行，且1的个数不超过最后一行。对每个这样的行执行步骤3和步骤4，然后返回。
3. 计算此行之后仍缺失的行的界限。
4. 如果目前已有的1、本行的1以及这个上界合起来能超过最优矩阵，就加上该行，划分类，转到步骤1，之后再移除该行。
5. 返回最佳矩阵。
:::

这个算法是正确的：关于顺序的两个假设在对称意义下不会漏掉任何矩阵，而停止的分支不会有更好的矩阵。因为行只有有限多个，算法一定会结束。Go 语言中的主要步骤是这样的。

```go file=examples/D7/zarankiewicz/zarankiewicz.go region=search
s.Nodes++
r := s.M - len(s.rows)
if r == 0 {
    s.Ones, s.Best = ones, append([]uint32(nil), s.rows...)
    return
}
s.eachRow(cut, func(row uint32, next []int) {
    c := bits.OnesCount32(row)
    p := pairs - c*(c-1)/2
    if c <= top && p >= 0 && ones+c+rest(r-1, p, c) > s.Ones {
        s.rows = append(s.rows, row)
        s.place(ones+c, c, p, next)
        s.rows = s.rows[:len(s.rows)-1]
    }
})
```

::: example ex:zara-search-run (搜索会找到什么)
表格显示了结果。一个节点是对函数`place`的一次调用。

| $n$ | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $z(n, n; 2, 2)$ | 6 | 9 | 12 | 16 | 21 | 24 | 29 | 34 |
| @thm:zara-reiman的界 | 6 | 9 | 12 | 16 | 21 | 25 | 30 | 35 |
| 节点数 | 7 | 10 | 14 | 27 | 43 | 322 | 486 | 12297 |

对于$n = 7$，搜索找到一个费诺平面，而且这个上界立刻表明没有更好的结果。对于$n = 8, 9, 10$，上界面是大了1，所以搜索还必须排除含有25、30、35个1的矩阵。对于$n = 8$，这占了大部分节点，因为最优矩阵是第59个节点。对于$n = 9$和$n = 10$，大部分节点出现在最优矩阵之前，最优矩阵分别是第467个和第12292个节点。
:::

更大的$n$需要更好的上界，也需要更好地利用对称性。@fig:zara-reiman中直到$n = 21$的数值是几组作者的工作，他们也使用了设计理论 [@oeisa072567]。

## 范数图与点和直线

范数图不需要搜索。每个顶点$(x + y \sqrt d, a)$被赋予数$(xp + y)(p - 1) + a - 1$，程序逐对检测顶点。

```go file=examples/D7/zarankiewicz/zarankiewicz.go region=norm
for u := 0; u < g.N; u++ {
    A, a := u/(p-1), u%(p-1)+1
    for v := u + 1; v < g.N; v++ {
        B, b := v/(p-1), v%(p-1)+1
        x, y := A/p+B/p, A%p+B%p
        if Norm(x, y, d, p) == a*b%p {
            g.Join(u, v)
        }
    }
}
```

为了检验@thm:zara-norm-graph，我们把每个顶点的邻域存成一个比特行。于是三个顶点的公共邻点数就是一次比特计数。

```go file=examples/D7/zarankiewicz/zarankiewicz.go region=triples
both := make([]uint64, len(g.Adj[0]))
for u := 0; u < g.N; u++ {
    for v := u + 1; v < g.N; v++ {
        for i := range both {
            both[i] = g.Adj[u][i] & g.Adj[v][i]
        }
        for w := v + 1; w < g.N; w++ {
            c := 0
            for i, x := range both {
                c += bits.OnesCount64(x & g.Adj[w][i])
            }
            count[c]++
        }
    }
}
```

::: example ex:zara-triples (三元组的公共邻居)
对于$p = 3$，共有$\binom{18}{3} = 816$个三元组。其中232个没有公共邻点，328个有一个公共邻点，256个有两个。我们可以通过数“一个顶点和它的三个邻点”这样的组合来核对这些数。由@ex:zara-norm-three，它们的个数是$8 \binom{7}{3} + 10 \binom{8}{3} = 280 + 560 = 840$，同时也是$328 + 2 \cdot 256 = 840$。对于$p = 7$，共有4 192 244个三元组，其中1 337 252个没有公共邻点，676 848个有一个，2 178 144个有两个。没有三元组有三个公共邻点。
:::

图$W_k(p)$是沿每条线行走得到的。函数`step`把一个点加上方向$\gamma(z)$。

```go file=examples/D7/zarankiewicz/zarankiewicz.go region=lines
next := q
for z := 0; z < p; z++ {
    seen := make([]bool, q)
    for start := 0; start < q; start++ {
        if seen[start] {
            continue
        }
        for x := start; !seen[x]; x = step(x, z, k, p) {
            seen[x] = true
            g.Join(x, next)
        }
        next++
    }
}
```

程序包的测试在这些图中寻找环。在@thm:zara-wenger禁止这些环的地方，测试没有发现$C_4$，也没有发现$C_6$或$C_{10}$，而每次都找到了一个$C_8$。测试还对所有顶点数不超过9的带弦环的所有着色检查了@lem:zara-ab-paths。

::: check chk:zara-computing
1. 在$n = 3$的搜索中已经放入了行111。各列分成哪些类？接下来可以放哪些行？
2. 计算还缺$r = 2$行时，$c = 3$、且$P = 4$时的上界。
3. 对于$p = 5$，程序测试了多少个三元组？
:::
