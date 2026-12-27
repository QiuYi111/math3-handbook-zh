---
title: 计算
---

## 分段函数的密度

和@eq:glim-step-density共有$k^{v(H)}$项。若按顶点逐个求和并保存部分和，效果会更好。设$H$的顶点为$1, \dots, h$。对每个$v$，令$S_v$为$u < v$中在$\{v, v+1, \dots, h\}$里有邻居的顶点组成的集合。若$1, \dots, v-1$的块已固定，则对$v, \dots, h$的块求和只依赖于$S_v$中各顶点所在的块。

::: algorithm alg:glim-density (分段常数函数的同态密度)
输入：图$H$（顶点为$1, \dots, h$），以及分段常数函数（区间长度为$\alpha_1, \dots, \alpha_k$，取值为$w_{ij}$）。计算$\Sigma(1)$，其中$\Sigma(v)$对给定的块$\theta(1), \dots, \theta(v - 1)$定义：

1. 如果 $v = h + 1$，那么 $\Sigma(v) = 1$。
2. 若$\Sigma(v)$已被保存，用于$S_v$中顶点当前的块，则取已保存的值。
3. 否则，令$\Sigma(v)$为$\alpha_i \prod_u w_{\theta(u) i} \cdot \Sigma(v + 1)$对一切$i$的和，其中$u$取遍$v$的邻居$u < v$，且$\Sigma(v+1)$按$\theta(v) = i$计算。略去乘积为0的项。保存结果。

结果是 $t(H, W) = \Sigma(1)$。
:::

由$v = h + 1$向下归纳到$1$，数$\Sigma(v)$等于对所有$\theta(v), \dots, \theta(h)$求和，其中每一项是包含这些块之一的那些因子的乘积。因此该算法是正确的。若所有集合$S_v$的元素个数都不超过$s$，则每个$v$至多有$k^s$个保存值，运行时间至多为一个依赖于$H$的常数乘以$k^{s+1}$。对于按自然顺序$s = 2$排列的圈，即具有$k$个顶点的图中的圈，每种长度大约需要$k^3$步。这就是函数`Density`：

```go file=examples/D7/limits/limits.go region=density
var sum func(v int) float64
sum = func(v int) float64 { // the sum over the blocks of v, v+1, ..., for given blocks of 0, ..., v-1
    if v == len(h.N) {
        return 1
    }
    key := 0
    for _, u := range act[v] {
        key = key*k + at[u]
    }
    if s := memo[v][key]; !math.IsNaN(s) {
        return s
    }
    s := 0.0
    for i := range k {
        p := w.Len[i]
        for _, u := range h.N[v] {
            p *= w.V[at[u]][i]
        }
        if p != 0 {
            at[v] = i
            s += p * sum(v+1)
        }
    }
    memo[v][key] = s
    return s
}
```

这里`h.N[v]`列出了$v$的前序邻居$v$，`act[v]`是$S_v$，`at[u]`是$\theta(u)$。测试将结果与小图吹胀后所有映射的数量进行比较，并验证随机步函数的界@eq:glim-sidorenko。

## 样本与割范数

由@eq:glim-cut-steps可知，有$k$个块的分段常数函数，其割范数是对$4^k$对集合取的最大值。固定$J$时，最优的$I$容易找到：取$J$上和为正的所有行，或取和全为负的所有行。$2^k$步就够了，`CutNorm`对小$k$就是这样做的。对大$k$，我们使用*局部搜索*。`CutSearch`从随机集合$J$开始，取对$J$最优的$I$，再取对$I$最优的$J$，如此继续，直到和不再增大。它对两种符号和多个随机起点都这样做，并保留最大值。每个值都对应一对集合，因此结果是割范数的下界。这并不能证明割范数很小。

我们从$W(x, y) = xy$中按点$x_1, \dots, x_n$取样，得到$G$，并把$W_G$与取值为$x_i x_j$、对角线处为0的分段常数函数$M$进行比较，如@thm:glim-sampling的证明中那样。表格是种子为1的测试的输出。

| $n$ | $t(K_2, G)$ | $t(K_3, G)$ | $t(C_4, G)$ | 搜索 $\lVert W_G - M \rVert_\square$ | $\lVert W_G - M \rVert_1$ |
| --- | --- | --- | --- | --- | --- |
| 20 | 0.3550 | 0.0570 | 0.0311 | 0.0600 | 0.3797 |
| 80 | 0.2425 | 0.0300 | 0.0109 | 0.0264 | 0.2800 |
| 320 | 0.2433 | 0.0343 | 0.0115 | 0.0123 | 0.2737 |
| 极限 | 0.2500 | 0.0370 | 0.0123 | 0 | 0.2778 |

密度趋于$\frac{1}{4}$、$\frac{1}{27}$和$\frac{1}{81}$。当$n$增大为原来的4倍时，搜索的值约减半。$L^1$范数不下降。它的极限是$\int 2 W (1 - W) = 2 \left( \frac{1}{4} - \frac{1}{9} \right) = \frac{5}{18}$，因为概率为$w$的项到$w$的平均距离为$2 w (1 - w)$。

::: check chk:glim-computing
1. 按6圈上的顶点顺序编号$1, 2, \dots, 6$，或者让一边的顶点排在前面。两种情况下，集合$S_v$有多大？
2. 设$U$为一个具有两个长度为$\frac{1}{2}$的区段的分段常数函数，其取值分别为$u_{11} = u_{22} = 1$和$u_{12} = u_{21} = -1$。若局部搜索从$J = \{1, 2\}$开始，会找到什么结果？若从$J = \{1\}$开始，又会找到什么结果？
3. $t(K_2, \mathbb{G}(20, W))$ 对 $W(x, y) = xy$ 的期望值是多少？
:::
