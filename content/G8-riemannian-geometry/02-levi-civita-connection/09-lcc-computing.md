---
title: 计算平行移动
---

平行移动程序需要两部分：由公式给出的度量的克里斯托费尔符号，以及求解线性方程@eq:lcc-parallel-equation的方法。软件包是`examples/G8/connection`。

## 克里斯托费尔符号

这些符号需要$g_{ij}$的一阶导数。一个双数$a + \sum_i a_i \varepsilon_i$满足$\varepsilon_i \varepsilon_j = 0$，它携带一个值及其全部偏导数。双数的乘法规则就是乘积法则，函数$h$的作用方式为$h(a) + h'(a) \sum_i a_i \varepsilon_i$。在$x^i + \varepsilon_i$处计算公式$g_{ij}$时，所得结果包含$g_{ij}(x)$以及全部$\partial_l g_{ij}(x)$，除舍入误差外没有误差。

::: algorithm alg:lcc-christoffel (度量的克里斯托费尔符号)
输入：双数上的度量$g$，以及一个点$x$。

1. 计算$h = g(x^1 + \varepsilon_1, \dots, x^n + \varepsilon_n)$。
2. 计算由$h$的值构成的矩阵的逆矩阵$(g^{kl})$。
3. 返回@eq:lcc-christoffel中的和，其中$\partial_l g_{ij}$从$h$中读取。
:::

```go file=examples/G8/connection/connection.go region=christoffel
// Christoffel returns the symbols G[k][i][j] of the Levi-Civita connection of the metric g at the point x.
func Christoffel(g Metric, x []float64) [][][]float64 {
    n := len(x)
    at := make([]Dual, n)
    for i, v := range x {
        at[i] = Var(v, i)
    }
    h := g(at) // h[i][j].D[l] is the derivative of g_ij in the direction l
    inv := inverse(h)
    G := make([][][]float64, n)
    for k := range G {
        G[k] = make([][]float64, n)
        for i := range G[k] {
            G[k][i] = make([]float64, n)
            for j := range G[k][i] {
                for l := range n {
                    G[k][i][j] += inv[k][l] * (h[j][l].D[i] + h[i][l].D[j] - h[i][j].D[l]) / 2
                }
            }
        }
    }
    return G
}
```

## 龙格-库塔步长

::: algorithm alg:lcc-transport (沿曲线的平行移动)
输入：度量$g$，曲线$c$，$c(a)$处的向量$v$，以及步数$n$。

1. 令$F(t, v)^k = -\Gamma^k_{ij}(c(t)) \, \dot{c}^i(t) \, v^j$，如@eq:lcc-along-chart。
2. 在每一步长为$h = (b - a)/n$的步骤中，按龙格-库塔法则计算$F$四次，并把加权平均值乘以$h$后加到$v$上。
3. 经过$n$步后返回$v$。
:::

软件包中的函数`Transport`实现这一计算。走完整条曲线后的误差约为常数乘以$h^4$。取$60^\circ$的圆是一个测试，因为精确结果为$-v$。@fig:lcc-error显示了步数从$4$到$256$时的误差。步长减半时，误差缩小为原来的 1/$16.0$。

::: figure fig:lcc-error {fig=g8-lcc-error width=0.8}
程序在球面上沿$60^\circ$的圆绕行一周时的误差，随步数$n$的变化关系，两个坐标轴都取对数刻度。误差在$n = 4$时为$9.9 \cdot 10^{-3}$，在$n = 256$时为$5.9 \cdot 10^{-10}$。直线的斜率为$-4$。
:::

## 两个测试

在定向曲面上，沿简单区域正向边界运输每个向量会使其旋转$\int K \, dA$，最多为$2\pi$的倍数（@thm:lgb-holonomy）。在球面上这是@eq:lcc-latitude-angle。在@fig:lcc-transport的椭球上取曲线$(\varphi, \theta) = (1.2 + r \cos t, \, 0.5 + r \sin t)$。该程序通过$300$步的运输计算角度，并通过单独求和计算$K$在盘上的积分。

| $r$ | 平行移动得到的角 | $K$的积分 |
| --- | --- | --- |
| 0.1 | 0.040584 | 0.040584 |
| 0.4 | 0.656210 | 0.656210 |
| 0.5 | 1.016184 | 1.016184 |

平行向量的分量即使向量长度不变也会发生变化。因此应通过$g_{ij} v^i v^j$检验长度，而不是通过$\sum_i (v^i)^2$。

::: check chk:lcc-computing
1. 计算$\sin(x + \varepsilon)$和$1/(x + \varepsilon)$，其中$\varepsilon^2 = 0$。
2. 误差为$3.9 \cdot 10^{-5}$，步数为$16$时。步数为$160$时，误差大约有多大？
:::
