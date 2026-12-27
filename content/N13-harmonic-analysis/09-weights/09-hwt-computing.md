---
title: 计算
---

## 表格的特征

本节中维数为 $1$。程序已知 $w$ 和 $v = w^{-1/(p-1)}$ 在区间等分的 $m$ 个单元格上的平均值。

::: algorithm alg:hwt-characteristic (表格的特征)
输入：把 $m$ 等分后，$v$ 在 $w_0, \dots, w_{m-1}$ 个单元格上的平均值，$v_0, \dots, v_{m-1}$ 在 $w$ 个单元格上的平均值，以及 $p > 1$。

1. 对每个起始单元格 $i$，让末尾单元格 $j$ 从 $i$ 取到 $m - 1$。
2. 保留 $w_i, \dots, w_j$ 的和以及 $v_i, \dots, v_j$ 的和。每一步给每个和加上一个数。
3. 把两个和都除以 $j - i + 1$，计算（$w$ 的平均值）（$v)^{p-1}$。所得结果是最大值。
:::

```go file=examples/N13/weights/weights.go region=characteristic
for i := range w {
    sumW, sumV := 0.0, 0.0
    for j := i; j < len(w); j++ {
        sumW += w[j]
        sumV += v[j]
        cells := float64(j - i + 1)
        c := sumW / cells * math.Pow(sumV/cells, p-1)
        if c > best {
            best, from, to = c, i, j
        }
    }
}
return best, from, to
```

对全部 $\frac12 m(m+1)$ 个区间，代价是 $O(m^2)$。所得结果是 $[w]_{A_p}$ 的一个下界；把每个单元格等分后，它不会下降。对 $[0, 1]$ 上的 $|x|^{1/2}$，程序得到 $\frac43$；对 $[-1, 1]$ 上取 $2000$ 个单元格的情形，得到 $1.500000$。其中一个最优区间是 $[-0.070, 0.975]$，其两部分的商是 $0.0718$，如 @ex:hwt-half 所示。对 $t = 9$ 的跳跃权重，程序得到 $\frac{100}{36} = 2.778$。

有限表格永远不能显示 $w \in A_p$，因为 $[w]_{A_p}$ 是对所有尺度取的上确界。对 $|x|$ 和 $p = 2$，$\frac{1}{|x|}$ 在第一个单元格上的平均值是无穷大。若用中点的值代替平均值，程序得到有限的数，它们按 $\log m$ 的速度增长。

## $A_1$ 中的控制函数

::: algorithm alg:hwt-algorithm (表格的 Rubio de Francia 算法)
输入：表格 $h \ge 0$，满足 $\lVert Sh \rVert_2 \le B \lVert h \rVert_2$ 的表格上的次线性算子 $S$，以及项数 $N$。

1. 从$g = h$和项$h$开始。
2. 重复 $N$ 次：将项替换为 $\frac{1}{2B} S(\text{term})$，并加到 $g$ 上。
:::

```go file=examples/N13/weights/weights.go region=algorithm
g := append([]float64(nil), h...)
term := h
for k := 1; k <= terms; k++ {
    term = s(term)
    for i := range term {
        term[i] /= 2 * b
        g[i] += term[i]
    }
}
return g
```

对 $S$，我们取表格的最大函数：$(Mh)_i$ 是包含单元格 $i$ 的所有单元格块上 $h$ 的平均值中的最大值。有限个区间的并集可以写成其中一部分区间的并，使每个点至多被覆盖两次。因此 $h$ 在 $\{Mh > \alpha\}$ 上的和至少是这个集合中单元格数的 $\frac\alpha2$ 倍。像 @thm:hmx-dyadic 的证明中那样，这给出 $\lVert Mh \rVert_2 \le 2 \cdot 2 \lVert h \rVert_2$，我们取 $B = 4$。由 $Mh \le \max h$，第 $k$ 项至多为 $8^{-k} \max h$。所以 $N = 20$ 项给出 @lem:hwt-algorithm（舍入意义下）。

对 $20$ 个含 $256$ 个单元格的随机表格，检验给出 $h \le g$、$\lVert g \rVert_2 \le 1.2 \lVert h \rVert_2$ 和 $Mg \le 8g$。

## 范数如何增长

对于直线上的 $w = |x|^a$，取 $p = 2$ 和 $|a| < 1$ 时，二进区间上两个平均值的乘积的最大值在 $[0, 1)$ 上取得，等于 $\frac{1}{1 - a^2}$。程序计算 $M_d$ 在 $L^2(w)$ 上的范数的下界。它使用在区间 $[2^{-j-1}, 2^{-j})$（$0 \le j < 1500$）上为常数的函数。它把 $M_d$ 换成在每一点使用最优区间的线性算子，做一步幂法，并重复这一过程。

| $a$ | $0.5$ | $0.8$ | $0.9$ | $0.95$ | $-0.5$ | $-0.9$ | $-0.95$ |
|---|---|---|---|---|---|---|---|
| $\frac{1}{1 - a^2}$ | $1.333$ | $2.778$ | $5.263$ | $10.256$ | $1.333$ | $5.263$ | $10.256$ |
| $M_d$的范数 | $3.142$ | $7.463$ | $14.65$ | $28.91$ | $1.394$ | $2.351$ | $3.213$ |

这些是 @fig:hwt-growth 中的点。在 $a = 0.95$ 处，范数是特征常数的 $2.8$ 倍。对 $a > 0$，这些数与公式 $\frac{1}{2 - 2^{(a+1)/2}}$ 相符；由此，当 $a \to 1$ 时这个商趋于 $\frac{2}{\log 2} = 2.89$。@thm:hwt-buckley 对二进立方体给出 $4$ 倍。对 $a \to -1$，同样的特征常数给出的范数小得多，它按平方根增长。所以 $[w]_{A_2}$ 对整个类 $A_2$ 给出最好的界，但对每个权重并非如此。

关于希尔伯特变换，请参见 @exr:hwt-compute-hilbert。在 $a$ 和 $-a$ 中，范数相同，由对偶性可知。

::: check chk:hwt-computing
1. 手算 @alg:hwt-characteristic 在 $p = 2$ 下的结果，表格为 $w = 1, 4$，每个单元格中 $v = \frac1w$。
2. 为什么把每个单元格等分成相同份数后，@alg:hwt-characteristic 的结果不会下降？
3. 在@alg:hwt-algorithm中，如果$B$远大于$S$的范数会怎样？
:::
