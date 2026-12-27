---
title: 计算指标与割点
---

## 索引形式的矩阵

我们将$I$限制在短段上呈线性的域中，并计算其在此区域的负向数量。

::: algorithm alg:svar-index (测地线的指标)
输入：在平行标准正交标架中$R_\gamma$的矩阵函数$r(t)$，长度$L$，以及分段数$N$。

1. 设$h = L/N$。这些场是连续场，在每个小段$[ih, (i+1)h]$上为线性，并且在$0$和$L$处满足$0$。它们有$(N - 1)(n - 1)$个坐标，即内部节点上的值。
2. 计算$I$在这些坐标下的矩阵。在每一段上，项$\langle V', W' \rangle$是常数。对$\langle rV, W \rangle$用取$3$个点的高斯求积法则进行积分。
3. 消去对角线以下的元素。返回负主元的个数。根据西尔维斯特定理，这个数就是负特征值的个数。若某个主元几乎为$0$，请说明。
:::

```go file=examples/G8/variation/variation.go region=index

// Index returns the number of negative eigenvalues of the matrix of I on the normal fields that vanish at 0 and at
// length and are linear on each of n equal pieces, in a parallel orthonormal frame. There r(t) is the matrix of R_c.
// The integrals over a piece use the 3 points of Gauss. If a pivot is almost 0, the second value is false.
func Index(r func(t float64) [][]float64, length float64, n int) (int, bool) {
    h, m := length/float64(n), len(r(0))
    a := make([][]float64, (n-1)*m)
    for i := range a {
        a[i] = make([]float64, len(a))
    }
    add := func(p, q, b, c int, v float64) { // the nodes 0 and n carry no field
        if p > 0 && q > 0 && p < n && q < n {
            a[(p-1)*m+b][(q-1)*m+c] += v
        }
    }
    for i := range n {
        for b := range m {
            add(i, i, b, b, 1/h)
            add(i+1, i+1, b, b, 1/h)
            add(i, i+1, b, b, -1/h)
            add(i+1, i, b, b, -1/h)
        }
        for g, x := range []float64{0.5 - math.Sqrt(0.15), 0.5, 0.5 + math.Sqrt(0.15)} {
            w, R, f := h*[]float64{5, 8, 5}[g]/18, r((float64(i)+x)*h), []float64{1 - x, x}
            for k := range 4 {
                for b := range m {
                    for c := range m {
                        add(i+k/2, i+k%2, b, c, -w*f[k/2]*f[k%2]*R[b][c])
                    }
                }
            }
        }
    }
    return negative(a, 2*m, 1e-9/h)
}
```

*这个数值所证明的内容。* 在局部呈线性的场构成$\mathcal{V}$的一个子空间。因此，对于每个$N$，精确积分下的负特征值个数是索引的一个下界。如果$r$为常数，则高斯法则完全精确，仅存在舍入误差。一般情况下，积分存在误差，该数值仅作为证据。这个下界可能过小。

在$S^3$上取$N = 200$时，程序对长度$3$、$4$、$7$和$10$分别求出$0$、$2$、$4$和$6$，与@ex:svar-sphere-index一致。第一个负特征值出现在长度$\pi + 3.23 \cdot 10^{-5}$处。对于$\mathbb{C}P^2$，当$r$为常数且等于$\operatorname{diag}(4, 1, 1)$时，程序对长度$1.5, 2, 3, 4, 5$（@exr:svar-cpn-index）求出$0, 1, 1, 4, 5$。

## 从测地线扇中剪除点

由@def:svar-cut-point可知，割点之后的$\gamma_\xi$上的点，恰好是从$p$出发有更短测地线到达的那些点。在曲面上，我们可以寻找这样一个点。*扇形*是一张表，列出许多方向$\beta$和时间$s$下的点$\exp_p(s \, u(\beta))$，其中$u(\beta)$是角度为$\beta$的单位向量。

::: algorithm alg:svar-cut (曲面上的割点)
输入：函数$F(\beta, s) = \exp_p(s \, u(\beta))$、时间步长为$h$的扇形，以及一个方向$\alpha$。

1. 对时间$t = mh$，寻找一条到$q = F(\alpha, t)$的更短测地线。在扇形上，对每个比相邻点更靠近$q$且不超过$2h$的点，以$F(\beta, s) = q$为目标启动牛顿法。其线性方程组用最小二乘法求解。接受满足$s < t$且$\beta$不接近$\alpha$的解。
2. 对$m$二分，找出第一个使解的$m$存在的值。它略在割点之后。
3. 从这个解开始，对未知量$\beta$和$c$应用牛顿法求解$F(\alpha, c) = F(\beta, c)$。返回$c$和$\beta$。
:::

`examples/G8/variation/cut.go`中的方法`Fan.Cut`执行这些步骤。所得结果是佐证，不是证明。如果扇形划分太粗，程序可能漏掉一条更短的测地线，这时$c$就会偏大。它只能找出有两条不同最短测地线的割点。

在环面$\mathbb{R}^2/\mathbb{Z}^2$上，取$72$个方向、$30$个时间，时间最大到$0.75$，$144$个方向上的割距离与$\frac{1}{2 \max(|\xi_1|, |\xi_2|)}$一致，误差在$3 \cdot 10^{-16}$以内。

## 椭球上一点的割线集

取半轴为$1$、$1.2$、$1.5$的椭球，以及@sec:jac-computing中的点$p = (0.7821, 0.5127, 0.6804)$。方向用它在切平面中的角度给出：$0$为水平向东，$\frac{\pi}{2}$向上。扇形有$90$个方向、$60$个时间，最大到$4.2$，测地线按步长$0.05$计算。对等角的$20$个方向，割距离从$2.93808$到$3.62195$（@fig:svar-cut-ellipsoid）。每个割距离都比到第一个共轭点的距离小至少$0.0128$。对方向$1$，程序给出$3.1524465$；步长减半后，结果变化小于$3 \cdot 10^{-7}$。

::: figure fig:svar-cut-ellipsoid {fig=g8-svar-cut-ellipsoid width=1.0}
(a) $p$的割迹（粗线），从对侧看，位于带四个尖角的共轭轨迹内部，并有两条等长的测地线到同一割点。(b) 割距离和到第一个共轭点的距离随方向变化。它们在方向$1.7209$和$4.8625$处相切。
:::

计算出的点构成一段弧。到同一割点的两条测地线方向为$\alpha$和$\beta$，满足$\alpha + \beta = 3.4419$模$2\pi$，因此关于角度为$1.7209$的直线对称。当$\alpha = 1.7209$及其反向时，两条测地线合为一条，割点就是第一个共轭点，距离分别为$2.92666$和$3.45612$。它们正是这段弧的两个端点。Itoh 和 Kiyohara 证明：在三轴不等的椭球面上，非脐点的割迹是过对径点$-p$的曲率线的一段弧[@itohkiyohara2004]。这与@thm:svar-cut-domain一致：球面去掉一段弧后是一个开圆盘。

::: check chk:svar-computing
1. 在$S^2$上，使用一个在$[0, L]$上有$N = 2$段的分段线性场。对于哪些$L$，它能说明指数至少为$1$？
2. 为何@alg:svar-cut在圆球面上失效？
3. 该算法只用扇形来启动牛顿法。如果扇形只有$4$个方向，会出什么问题？
:::
