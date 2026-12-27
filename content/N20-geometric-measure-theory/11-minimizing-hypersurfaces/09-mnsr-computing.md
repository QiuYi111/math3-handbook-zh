---
title: 计算
---

## 极小图上的牛顿法

我们寻找正方形上满足给定边界值、并求解下式的函数$u$
$$ R(u) = (1 + u_y^2) \, u_{xx} - 2 u_x u_y u_{xy} + (1 + u_x^2) \, u_{yy} = 0 . $$ {#eq:mnsr-residual}
在步长为$h$的网格上，我们用中心差分代替导数。函数$R$在点$u$沿方向$d$的导数是
$$ (1 + u_y^2) \, d_{xx} - 2 u_x u_y d_{xy} + (1 + u_x^2) \, d_{yy} + 2 (u_x u_{yy} - u_y u_{xy}) \, d_x + 2 (u_y u_{xx} - u_x u_{xy}) \, d_y . $$ {#eq:mnsr-linearized}

::: algorithm alg:mnsr-newton (极小曲面方程的牛顿法)
输入：正方形网格边界上的数值，以及$\tau > 0$。输出：具有这些数值的网格函数$u$，以及$R$的近似零点。

1. 设$u$为具有给定值的离散调和函数。
2. 解线性方程组，使得在每个内部网格点上@eq:mnsr-linearized等于$-R(u)$，边界上满足$d = 0$。
3. 将$u$替换为$u + d$。如果$\max |d| < \tau$，停止。否则进入步骤2。
:::

```go file=examples/N20/minimizers/minimizers.go region=stencil
// stencil returns the numbers w[a+1][b+1] with which the change of u at
// (i+a, j+b) enters the linear equation at (i, j).
func (f *Film) stencil(i, j int, k Kind) (w [3][3]float64) {
    h := 2 * f.L / float64(f.N)
    p, q, r, s, t := f.Jet(i, j)
    a, b, c, d, e := 1+q*q, -2*p*q, 1+p*p, 0.0, 0.0
    if k == Harmonic {
        a, b, c = 1, 0, 1
    }
    if k == Newton { // the derivatives of the residual in p and in q
        d, e = 2*p*t-2*q*s, 2*q*r-2*p*s
    }
    w[1][1] = -2 * (a + c) / (h * h)
    w[2][1], w[0][1] = a/(h*h)+d/(2*h), a/(h*h)-d/(2*h)
    w[1][2], w[1][0] = c/(h*h)+e/(2*h), c/(h*h)-e/(2*h)
    w[2][2], w[0][0] = b/(4*h*h), b/(4*h*h)
    w[2][0], w[0][2] = -b/(4*h*h), -b/(4*h*h)
    return w
}
```

`Jet` 返回 $u_x$、$u_y$、$u_{xx}$、$u_{xy}$ 和 $u_{yy}$ 的差。类型 `Frozen` 略去 @eq:mnsr-linearized 的后两项。这是一个系数冻结的迭代，类似 @alg:eql-frozen。测试算例是 $[-1, 1]^2$ 上的 Scherk 曲面，其梯度有界。当 $\tau = 10^{-10}$ 时停止。

| $h$ | 最大误差 | 商 | 牛顿步数 | 冻结步数 |
| --- | --- | --- | --- | --- |
| $1/4$ | $0.000691$ | | $4$ | $10$ |
| $1/8$ | $0.000182$ | $3.80$ | $4$ | $11$ |
| $1/16$ | $0.000047$ | $3.84$ | $4$ | $12$ |

如果将$h$减半，误差缩小约$4$倍，因此阶数约为$2$。对于$h = \frac1{16}$，牛顿步的变化为$4 \cdot 10^{-2}$、$9 \cdot 10^{-4}$、$4 \cdot 10^{-7}$，最后小于$10^{-12}$。冻结步得到相同的函数，但每步只获得一个常数因子的改进。

对于没有公式的数据，如@fig:mnsr-newton，我们仅有程序。

::: figure fig:mnsr-newton {fig=n20-mnsr-newton width=0.95}
在$[-1, 1]^2$上求解极小曲面方程，边界值取$x^2 - y^2$，用$h = \frac{1}{16}$计算。（a）曲面。（b）等高线。薄膜比鞍面更平坦：在$(\frac12, 0)$处，其高度为$0.167$，而鞍面的高度为$0.25$。
:::

## 最小割中的角点

最小割（@alg:fper-min-cut）在网格上找到代价最小的集合。四邻域和八邻域时，单位长度边的代价约为$\varphi_4(\nu)$或$\varphi_8(\nu)$，见@eq:fper-grid-norms。最小代价割会切掉数据的角吗？我们用这些价格重复11.1节的比较。角的两条边方向为$0°$和$\theta$。

```go file=examples/N20/minimizers/minimizers.go region=saving
// Saving returns what a cut through a corner saves per unit of the distance
// from the vertex. The sides have the directions phi and phi + theta.
func Saving(price Norm, phi, theta float64) float64 {
    a, b := math.Cos(phi), math.Sin(phi)
    c, d := math.Cos(phi+theta), math.Sin(phi+theta)
    return price(a, b) + price(c, d) - price(c-a, d-b)
}
```

| $\theta$ | 真实长度 | 四邻域 | 八邻域 |
| --- | --- | --- | --- |
| $45°$ | $1.23463$ | $1.41421$ | $1.17157$ |
| $90°$ | $0.58579$ | $0$ | $0.58579$ |
| $135°$ | $0.15224$ | $0$ | $0$ |
| $157.5°$ | $0.03843$ | $0$ | $0$ |

节省量$0$是精确的。沿两条边的路径，方向从$180°$变为$\theta$。价格$\varphi_4$在每个方向象限上线性，而$\varphi_8$在相邻$45°$倍数之间的每个扇区内线性。如果两个方向位于同一个这样的扇区内，则沿边的路径与弦的代价相同，并且由价格的三角不等式，没有路径更便宜。因此四邻域时，两边沿坐标轴的直角会保留；八邻域时，一边沿坐标轴、角度为$135°$的角会保留，但直角不会。*最小割可能有极小化子没有的角*。更细的网格不能消除它们，因为价格不依赖于$h$。

::: check chk:mnsr-computing
1. @eq:mnsr-linearized中哪些项在满足$\nabla u = 0$的点处为零？
2. 将直角旋转$45°$，使它的两边方向为$45°$和$135°$。四邻域的最小割节省多少？
3. 为什么我们在$[-1, 1]^2$上检验阶，而不在@ex:mnsr-scherk的整个正方形$Q$上检验？
:::
