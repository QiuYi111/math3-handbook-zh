---
title: 计算
---

面积公式把参数化曲面的面积化为平坦区域上的积分。余面积公式则无需参数化就能给出水平集的面积。

## 由参数化求面积

下面的程序在网格的单元格上求和$\sqrt{|a|^2 |b|^2 - (a \cdot b)^2}$。向量$a$和$b$是$f$在单元格对边中点之间的差值。因此每一项都是一个几乎与表面相切的平行四边形的面积。

```go file=examples/N20/areaformula/areaformula.go region=area
// Area integrates the Jacobian of f over the rectangle [a, b] x [c, d] by the
// midpoint rule with n x n cells. Difference quotients replace the derivative.
func Area(f func(s, t float64) [3]float64, a, b, c, d float64, n int) float64 {
    h, k := (b-a)/float64(n), (d-c)/float64(n)
    sum := 0.0
    for i := range n {
        for j := range n {
            s, t := a+(float64(i)+0.5)*h, c+(float64(j)+0.5)*k
            u := sub(f(s+h/2, t), f(s-h/2, t))
            v := sub(f(s, t+k/2), f(s, t-k/2))
            sum += Jacobian2(u, v)
        }
    }
    return sum
}
```

对于具有@ex:arco-torus个$R = 2$和$a = 1$及$100 \times 100$个胞的环面，其返回值为$78.93$，而$8 \pi^2 = 78.96$。结果是*带重数的*面积。当参数在矩形$[0, 4\pi] \times [0, 2\pi]$上变化时，程序返回约两倍的面积。

## 水平集的面积

设$u \colon \mathbb{R}^n \to \mathbb{R}$为利普希茨连续的，设$\varphi_\delta(\tau) = \frac1\delta \max \big( 0, 1 - \frac{|\tau|}{\delta} \big)$为一个帽函数，其积分为$1$。符号$g(x) = \varphi_\delta(u(x) - t)$下的公式@eq:arco-coarea-change是
$$ \int_{\mathbb{R}^n} \varphi_\delta(u(x) - t) \, |Du(x)| \, dx = \int_{-\infty}^\infty \varphi_\delta(\tau - t) \, \mathcal{H}^{n-1}(\{u = \tau\}) \, d\tau . $$ {#eq:arco-strip}
右边是$t - \delta$与$t + \delta$之间各水平集面积的平均值。左边是空间上的积分，网格求和可以近似它。

::: algorithm alg:arco-level-area (利用网格求水平集的面积)
输入：边长为$h$的网格立方体各角点处$u$的值，水平$t$，以及数$\delta > 0$。输出：网格区域内$\mathcal{H}^{n-1}(\{u = t\})$的估计值。

1. 对每个立方体，设$\bar u$为其各角点处$2^n$个值的平均数。
2. 若$|\bar u - t| < \delta$，设$D_i$为沿$i$方向的$2^{n-1}$条边上的$u$的差值之和的平均值，再除以$h$。
3. 返回这些立方体上$\varphi_\delta(\bar u - t) \, \big( D_1^2 + \dots + D_n^2 \big)^{1/2} \, h^n$的总和。
:::

```go file=examples/N20/areaformula/areaformula.go region=level
// LevelArea estimates the area of the level set {u = t} in the cube [-r, r]^n
// from the values of u on a grid with N cells on each edge. The weight of a
// cell is a hat function of the width delta.
func LevelArea(u func(x []float64) float64, n int, r, t, delta float64, N int) float64 {
    h := 2 * r / float64(N)
    x, cell := make([]float64, n), make([]int, n)
    val := make([]float64, 1<<n)
    sum := 0.0
    for {
        mean := 0.0
        for c := range val {
            for i := range x {
                x[i] = -r + h*float64(cell[i]+c>>i&1)
            }
            val[c] = u(x)
            mean += val[c] / float64(len(val))
        }
        if w := 1 - math.Abs(mean-t)/delta; w > 0 {
            grad := 0.0
            for i := range n {
                g := 0.0
                for c := range val {
                    g += val[c] * float64(2*(c>>i&1)-1)
                }
                grad += g * g
            }
            sum += w * math.Sqrt(grad) / (h * float64(len(val)/2))
        }
        i := 0
        for ; i < n; i++ {
            if cell[i]++; cell[i] < N {
                break
            }
            cell[i] = 0
        }
        if i == n {
            return sum * math.Pow(h, float64(n)) / delta
        }
    }
}
```

对于$u(x) = |x|$，取$t = 1$，$\delta = 2h$，精确值在平面中为$2\pi = 6.283$，在空间中为$4\pi = 12.566$。在立方体$[-\frac32, \frac32]^n$上，程序给出（四舍五入后）的结果如下：

| $h$ | $n = 2$ | $n = 3$ |
| --- | --- | --- |
| $\frac1{10}$ | 6.277 | 12.593 |
| $\frac1{20}$ | 6.295 | 12.581 |
| $\frac1{40}$ | 6.281 | 12.563 |

::: pitfall pit:arco-thin-strip (过窄的条带)
条带$|u - t| < \delta$的宽度约为$\frac{2\delta}{|Du|}$。若它小于$h$，则条带的某些部分不含立方体中心，总和会不稳定。对于$[-4, 4]^2$上的$u = (x^2 - 1)^2 + y^2$，取$t = 9$，水平线长为$17.67$。取$h = \frac1{25}$，$\delta = \frac1{20}$，程序返回$11.48$。在直线上，$|Du|$最高可达$24$。在水平集附近，$\delta$应至少取为$2h \max |Du|$；若误差$\delta$过大，则将$h$调小。
:::

该方法无需列出水平集的各个部分。它在各部分相接处的水平上也能用，但此时误差更大。对于几乎每个$t$，若$|Du|$可积，则当$\delta \to 0$时，@eq:arco-strip的右边趋于$\mathcal{H}^{n-1}(\{u = t\})$。这是勒贝格微分定理（@thm:ldiff-lebesgue-differentiation）。

## 平均影子

凸多面体的影子是其各顶点投影的凸包。根据@ex:arco-archimedes，在高度$z$和角度$\theta$上取均匀网格，得到的方向可均匀分布在球面上。取$50$个高度和$100$个角度时，本章的程序对单位立方体的平均影子返回$1.501$。根据@ex:arco-cube，精确值为$\frac32$。

::: check chk:arco-computing
1. 为什么第一个程序不需要$f$的精确导数？
2. 在平面中，对于$u(x) = |x|$和$\delta < t$，@eq:arco-strip右边的精确值是多少？
3. 若没有值$\bar u$与$t$的距离小于$\delta$，@alg:arco-level-area返回什么？
:::
