---
title: 计算小规模情形
---

由@prop:esst-density-exists知，一个值$\operatorname{ex}(m, \mathcal{H})$就能给出对所有更大的$n$的上界。边数是整数，所以每一步都可以从$n - 1$向下取整到$n$。这样上界就更紧了。

::: algorithm alg:esst-average (用平均值求上界)
输入：$k$-一致超图$\mathcal{H}$，至少有一条边，以及整数$k \le m \le N$。

1. 通过搜索计算 $U_m = \operatorname{ex}(m, \mathcal{H})$
2. 对于$n = m + 1, \dots, N$：设$U_n = \left\lfloor \dfrac{n \, U_{n-1}}{n - k} \right\rfloor$
3. 返回 $U_m, \dots, U_N$ 和数 $U_N / \binom{N}{k}$
:::

那么由@eq:esst-average，用归纳法可得对一切$m \le n \le N$都有 $\operatorname{ex}(n, \mathcal{H}) \le U_n$。最后一个数是$\pi(\mathcal{H})$的上界。

```go file=examples/D7/density/density.go region=average
bound := []int{ex}
for n := m + 1; n <= last; n++ {
    ex = n * ex / (n - k)
    bound = append(bound, ex)
}
```

::: example ex:esst-chain (两条链)
对于$K_4$，从$\operatorname{ex}(4, K_4) = 5$开始。这条链是
$$ 5, \quad \left\lfloor \tfrac{5 \cdot 5}{3} \right\rfloor = 8, \quad \left\lfloor \tfrac{6 \cdot 8}{4} \right\rfloor = 12, \quad \left\lfloor \tfrac{7 \cdot 12}{5} \right\rfloor = 16, \quad \left\lfloor \tfrac{8 \cdot 16}{6} \right\rfloor = 21, \quad \left\lfloor \tfrac{9 \cdot 21}{7} \right\rfloor = 27 . $$
这些数就是$t_3(4), \dots, t_3(9)$，所以这里向下取整没有损失。

对于$K_4^{(3)}$，从$n = 4$时的 3 开始。这条链是$3, 7, 14, 24, 38, 57$，对$n = 4, \dots, 9$成立。当$n = 5$和$n = 6$时，它与 Turán 构造重合，所以$\operatorname{ex}(6, K_4^{(3)}) = 14$。当$n = 7$时，该构造只有 23 条边。搜索表明 23 是真实值。如果我们改从$\operatorname{ex}(7, K_4^{(3)}) = 23$开始，这条链是$23, 36, 54, 77$，对$n = 7, \dots, 10$成立，并且当$n = 8$和$n = 9$时与 Turán 构造重合。当$n = 10$时，该构造有 75 条边。
:::

从 23 开始的这条链也给出了超图 Turán 密度的上界。当$N = 1000$时，程序返回$U_N/\binom{N}{3} < 0.6260$。因此，在 7 个顶点（共 35 个三元组）上做一次搜索，再用整数运算，就证明了$\pi(K_4^{(3)}) < 0.6260$。这小于 de Caen 的$\frac{2}{3}$。从 3 开始的链在$n$一直到 10 000 时始终高于$\frac{2}{3}$。

## 搜索

为了求得$\operatorname{ex}(m, \mathcal{H})$，我们考察那些不存在的边。列出在$m$个顶点上的完全超图中所有$\mathcal{H}$的副本。超图是$\mathcal{H}$-自由的，当且仅当它的缺失边覆盖每一个副本。因此$\operatorname{ex}(m, \mathcal{H}) = \binom{m}{k} - \tau$，其中$\tau$是覆盖所有副本所需的最少数量的$k$集。对于$K_4^{(3)}$和$m = 7$，共有35个副本，每个包含4个三元组，且$\tau = 12$。

搜索取一个未被覆盖的副本，并尝试移除它的每一条边。试过一条边后，它在这一轮循环余下部分一直保留这条边，所以同一组缺失边不会被检查两次。一个下界可以剪枝：如果$j$个未被覆盖的副本中任意两个都不共享一条仍可移除的边，那么至少还要移除$j$条边。

```go file=examples/D7/density/density.go region=search
var search func(gone, kept uint64)
search = func(gone, kept uint64) {
    var copyLeft, taken uint64 // a copy that is not met; the union of disjoint ones
    disjoint, least := 0, 65
    for _, c := range copies {
        if c&gone != 0 {
            continue
        }
        free := c &^ kept
        if n := bits.OnesCount64(free); n < least {
            copyLeft, least = free, n
        }
        if free&taken == 0 {
            taken |= free
            disjoint++
        }
    }
    if missing := bits.OnesCount64(gone); disjoint == 0 {
        best = min(best, missing)
        return
    } else if least == 0 || missing+disjoint >= best {
        return
    }
    for s := copyLeft; s != 0; s &= s - 1 {
        e := s & -s
        search(gone|e, kept)
        kept |= e
    }
}
search(0, 0)
```

程序用同样的表示列出 Turán 构造，其中一条边是一个位集合。

```go file=examples/D7/density/density.go region=turan
class := func(v int) int { return v % 3 }
h := Hypergraph{N: n, K: 3}
for x := 0; x < n; x++ {
    for y := x + 1; y < n; y++ {
        for z := y + 1; z < n; z++ {
            var size [3]int
            size[class(x)]++
            size[class(y)]++
            size[class(z)]++
            edge := size[0] == 1 && size[1] == 1
            for i := 0; i < 3; i++ {
                edge = edge || size[i] == 2 && size[(i+1)%3] == 1
            }
            if edge {
                h.Edges = append(h.Edges, 1<<x|1<<y|1<<z)
            }
        }
    }
}
```

表格汇总了程序找到的值。测试把这些值与正文比较，并检验 Turán 构造在$n \le 12$时不含$K_4^{(3)}$。

| 超图 | $n$ | $\operatorname{ex}(n, \mathcal{H})$ 的值 |
| --- | --- | --- |
| $K_3$ | 3 至 8 | 2, 4, 6, 9, 12, 16 |
| $K_4$ | 4 至 7 | 5, 8, 12, 16 |
| $C_4$ | 4 至 7 | 4, 6, 7, 9 |
| $K_{2,2,2}$ | 6, 7 | 13, 17 |
| $K_4^{(3)}$ | 4 到 7 | 3, 7, 14, 23 |

::: pitfall pit:esst-rounding (每一步都向下取整)
向下取整必须在每一步进行，而不是在最后。对于$K_4^{(3)}$，从$n = 4$到$n = 7$这一步如果不取整，会得到$\frac{3}{4} \cdot 35 = 26.25$，即 26。每一步都取整，我们得到 24。
:::

::: check chk:esst-computing
1. 计算$K_3$从$\operatorname{ex}(3, K_3) = 2$到$n = 7$的链，并与$\lfloor n^2/4 \rfloor$比较。
2. 为什么一组覆盖每个副本的缺失边会给出不含$\mathcal{H}$的超图？
3. 对于 6 个顶点上的$K_{2,2,2}$，$K_6$中有多少个副本？$\tau$是多少？
:::
