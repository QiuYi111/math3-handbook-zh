---
title: 系统中的计算
---

## 检验解

像$\frac n2 \big( 1 - \frac{1}{\sqrt{(2n-2)^2+1}} \big)$这样的指数容易出现符号错误。程序可以在不使用导数公式的情况下进行检验。

::: algorithm alg:esy-residual (差分法求系统的残差)
输入：一个给出系数$A \xi = \xi + (B : \xi) B$的矩阵函数$B$，一个场$u$，一个点$x \ne 0$和一个步长$h$。输出：$\operatorname{div}(A \nabla u)(x)$的近似值，每条方程得到一个数。
1. 用$\frac{1}{12h} \big( g(y - 2he_i) - 8 g(y - he_i) + 8 g(y + he_i) - g(y + 2he_i) \big)$近似求每个导数$\partial_i g(y)$。对光滑的$g$，其误差不超过$C h^4$。
2. 用此法则计算$\nabla u(y)$及在点$y = x \pm he_i$和$y = x \pm 2he_i$处的通量$\nabla u + (B : \nabla u) B$。
3. 再次使用通量的散度规则。
:::

```go file=examples/N11/systems/systems.go region=residual
// stencil is the difference quotient of order 4: points and weights.
var stencil = [4][2]float64{{-2, 1. / 12}, {-1, -8. / 12}, {1, 8. / 12}, {2, -1. / 12}}

func shifted(x []float64, j int, d float64) []float64 {
    y := append([]float64(nil), x...)
    y[j] += d
    return y
}

// Gradient has the entry d_i u^a in the row a and the column i.
func Gradient(u Field, x []float64, h float64) [][]float64 {
    g := zero(len(x))
    for i := range x {
        for _, s := range stencil {
            for a, v := range u(shifted(x, i, s[0]*h)) {
                g[a][i] += s[1] * v / h
            }
        }
    }
    return g
}

// Flux is A grad u = grad u + (B : grad u) B.
func Flux(b Coupling, u Field, x []float64, h float64) [][]float64 {
    g, m := Gradient(u, x, h), b(x)
    c := dot(m, g)
    for a := range g {
        for i := range g[a] {
            g[a][i] += c * m[a][i]
        }
    }
    return g
}

// Residual is the divergence of the flux at x, one number for each equation.
func Residual(b Coupling, u Field, x []float64, h float64) []float64 {
    r := make([]float64, len(x))
    for i := range x {
        for _, s := range stencil {
            for a, row := range Flux(b, u, shifted(x, i, s[0]*h), h) {
                r[a] += s[1] * row[i] / h
            }
        }
    }
    return r
}
```

由@eq:esy-dg-divergence和@eq:esy-dg-polynomial可知，德吉奥尔体系中$x \, |x|^{-p}$的精确残差为
$$ |\operatorname{div}(A \nabla u)| = |x|^{-p-1} \, \big| (n - 1)^2 (n - 2p)^2 - p (n - p) \big| . $$ {#eq:esy-residual}
所以我们把计算出的残差乘以$|x|^{1+p}$。结果与$x$无关。

::: example ex:esy-residual-table (指数附近的残差)
利用$h = 10^{-3} |x|$及$\frac14 \le |x| \le 1$中的随机点，程序得到$p = \gamma + t$的下列数值。

| $n$ | $t = -0.05$ | $t = -0.02$ | $t = 0$ | $t = 0.02$ | $t = 0.05$ |
| --- | --- | --- | --- | --- | --- |
| $3$ | $0.6610$ | $0.2542$ | 下方 $10^{-6}$ | $0.2406$ | $0.5760$ |
| $4$ | $1.3091$ | $0.5014$ | 下方 $10^{-6}$ | $0.4718$ | $1.1241$ |
| $5$ | $2.1781$ | $0.8322$ | 下方 $10^{-6}$ | $0.7802$ | $1.8531$ |

当$p \le \frac n2$时，残差仅在$p = \gamma$处为$0$，而在$\gamma$附近，两侧的残差几乎呈线性增长。同一程序对$n = 3, \dots, 6$验证了性质@prop:esy-giusti-miranda，其残差低于$10^{-6}$。
:::

::: pitfall pit:esy-zero-residual (残差为零尚不构成弱解。)
程序只看到满足$x \ne 0$的点。场$x \, |x|^{-(n - \gamma)}$在这些点处的残差也为$0$，因为$n - \gamma$是@eq:esy-dg-identity的另一个根。但该场的能量为无穷大，所以它不是$B_1$中的弱解。
:::

## 小球中的能量

第二个要计算的量是$E(x, r)$在@eq:esy-scaled-energy中的值。当$n = 3$时，程序在以$x$为中心的球坐标网格上对$|\nabla u|^2$求和。

::: example ex:esy-energies (正规点与奇点)
对于兰兰场$\frac{x}{|x|}$在$0$处的值、兰兰场在某点$e$（满足$|e| = 1$）处的值，以及德吉奥尔吉场在$0$处的值，精确值如下，已四舍五入。

| $r$ | 兰兰场（$E(0, r)$） | 兰兰场（$E(e, r)$） | 德吉奥尔吉场（$E(0, r)$） |
| --- | --- | --- | --- |
| $\frac12$ | $25.13$ | $2.212$ | $42.11$ |
| $\frac14$ | $25.13$ | $0.530$ | $50.86$ |
| $\frac18$ | $25.13$ | $0.131$ | $61.43$ |

计算值与前三列的一致，精确到三位数字。在第二列中，当半径减半时，能量除以$4$，与$r^2$的规律一致。最后一列的值为$E(0, r) = 4\pi \, \frac{2 + (1 - \gamma)^2}{3 - 2\gamma} \, r^{2 - 2\gamma}$，它趋于无穷大。
:::

## 一块弹性板

在平面线弹性问题中，我们使用线性单元，如同第3章所述。未知量是每个节点处位移的两个分量，且@thm:esy-korn表明该矩阵为正定。

::: algorithm alg:esy-elastic (平面弹性问题的线性单元)
输入：数值$\lambda$和$\mu$，一个载荷$f$，以及$N$。将单位正方形分成$N^2$个边长为$h = \frac1N$的小正方形，再把每个小正方形分成两个三角形。输出：如果边界固定，则为各节点处的位移。
1. 对每个三角形，由其三个节点处的$u$值求出常值梯度，再求出应变和应力$\sigma = \lambda (\operatorname{div} u) I + 2\mu e(u)$。
2. 节点$k$处的力是$k$处所有三角形上$|T| \, \sigma \nabla \psi_k$的总和，其中$\psi_k$是帽子函数。在边界上将其设为$0$。
3. 用共轭梯度法求解外力$=$载荷$h^2 f$的方程组。每一步只需用到第2步算出的力。
:::

```go file=examples/N11/systems/systems.go region=elastic
// element adds the forces of one triangle to w. Its nodes are k, v is the
// displacement, and g has the gradients of the three hat functions times h.
func (p Body) element(w, v [][2]float64, k [3]int, g [3][2]float64) {
    var d [2][2]float64
    for c := 0; c < 3; c++ {
        for a := 0; a < 2; a++ {
            d[a][0] += v[k[c]][a] * g[c][0]
            d[a][1] += v[k[c]][a] * g[c][1]
        }
    }
    tr, sh := p.Lambda*(d[0][0]+d[1][1]), p.Mu*(d[0][1]+d[1][0])
    s := [2][2]float64{{tr + 2*p.Mu*d[0][0], sh}, {sh, tr + 2*p.Mu*d[1][1]}}
    for c := 0; c < 3; c++ {
        for a := 0; a < 2; a++ { // the area is h^2/2, the factors h cancel
            w[k[c]][a] += (s[a][0]*g[c][0] + s[a][1]*g[c][1]) / 2
        }
    }
}
```

::: example ex:esy-elastic-error (一个已知解的测试题)
设$\lambda = 1.5$和$\mu = 1$。对于位移$u = (\sin \pi x_1 \sin \pi x_2, 0)$，荷载是
$$ f = \pi^2 \big( (\lambda + 3\mu) \sin \pi x_1 \sin \pi x_2 , \ -(\lambda + \mu) \cos \pi x_1 \cos \pi x_2 \big) . $$
需要在第二个方向上施加一个力，尽管该方向上没有发生移动。节点处的最大误差是

| $N$ | $8$ | $16$ | $32$ | $64$ |
| --- | --- | --- | --- | --- |
| 误差 | $0.0250$ | $0.00627$ | $0.00157$ | $0.00039$ |

每步都以因子$4$递减，如同一个具有光滑解的方程。在内节点处进行随机位移测试显示，对于这些单元，柯尔尼不等式成立：能量$\int |\nabla v|^2 \, dx$永远不会超过$2 \int |e(v)|^2 \, dx$。
:::

::: check chk:esy-computing
1. 为什么@ex:esy-residual-table中的步长$h$随$|x|$增大而增大？
2. 当$n = 3$时，由@eq:esy-residual推导出$t = 0$处的残差斜率，并与表中结果比较。
3. 由$\frac18$处的值计算德吉奥尔吉场的$E(0, \frac{1}{16})$。
:::
