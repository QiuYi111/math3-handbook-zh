---
title: 计算特征值
---

## 五点矩阵

在平面区域$h$上作步长为$U$的网格，设网格内各点上的值为$u_{i,j}$。如@sec:plp-discrete中一样，我们把$-\Delta u$替换为
$$ (A u)_{i,j} = \frac{4 u_{i,j} - u_{i+1,j} - u_{i-1,j} - u_{i,j+1} - u_{i,j-1}}{h^2} , $$ {#eq:psv-five-point}
在$U$外部的每个相邻点处取值为$0$。矩阵$A$是对称正定的。其最小特征值$\lambda_1^h$是我们对$\lambda_1$的近似值。

对于单位正方形，$h = \frac1n$的正弦乘积是特征向量，且
$$ \lambda_1^h = \frac{8}{h^2} \sin^2 \frac{\pi h}{2} = 2\pi^2 - \frac{\pi^4}{6} h^2 + O(h^4) . $$ {#eq:psv-square-discrete}
当$h = \frac{1}{10}$时，这是$19.577$；当$h = \frac{1}{20}$时，这是$19.699$，可与$2\pi^2 = 19.739$对照。当$h$减半时，误差除以$4$。

## 逆幂迭代

对于最小特征值，重复应用$A^{-1}$多次。在特征向量的坐标系中，每一步将第$k$个坐标乘以$\frac{1}{\lambda_k^h}$，因此第一个坐标最终占优，如同$t$很大时的热方程情形。

::: algorithm alg:psv-inverse-iteration (求第一个特征值的逆幂迭代)
输入：网格与步数。输出：$\lambda_1^h$及其特征向量$u$的近似值，满足$|u| = 1$。

1. 从一个长度为$1$的常数向量$u$开始。
2. 用共轭梯度法求解$A v = u$，该方法仅需计算$A$与向量的乘积。将$u$替换为$\frac{v}{|v|}$。
3. 在最后一步返回$\lambda = u \cdot Au$和$u$。
:::

```go file=examples/N9/eigen/eigen.go region=inverse
// First returns the smallest eigenvalue of the five-point matrix and its
// eigenvector of length 1, by the given number of steps of inverse iteration.
func (g *Grid) First(steps int) (float64, []float64) {
    u := make([]float64, len(g.Near))
    for i := range u {
        u[i] = 1 / math.Sqrt(float64(len(u)))
    }
    lambda := 0.0
    for ; steps > 0; steps-- {
        v := g.Solve(u, 1e-8)
        size := math.Sqrt(dot(v, v))
        for i := range u {
            u[i] = v[i] / size
        }
        lambda = dot(u, g.Apply(u))
    }
    return lambda, u
}
```

若$\lambda_1^h < \lambda_2^h$，且起始向量不与第一个特征向量正交，则每一步都将向量的误差乘以因子$\frac{\lambda_1^h}{\lambda_2^h}$。瑞利商的误差为二阶（@ex:psv-trial），因此其误差按该因子的平方减小。对于正方形，在极限$h \to 0$下，该平方为$\big( \frac25 \big)^2 = 0.16$。

## 三个区域

计算程序给出了以下第一特征值。L形区域就是@fig:psv-general中的区域。

| $h$ | 单位圆盘 | L形区域 |
|---|---|---|
| $\frac{1}{10}$ | $5.5096$ | $9.6883$ |
| $\frac{1}{20}$ | $5.6183$ | $9.6670$ |
| $\frac{1}{40}$ | $5.6902$ | $9.6525$ |
| $\frac{1}{80}$ | $5.7404$ | $9.6453$ |
| 精确值 | $5.7832$ | $9.6397$ |

对于圆盘，网格用阶梯代替圆。误差约与$h$成正比，最后一个值仍比真值小$0.7$%。对于L形区域，各边与网格吻合。困难在于朝内的凹角，那里$\varphi_1$的梯度无界。这里的数值偏大，偏差分别为$0.0486$、$0.0272$、$0.0128$和$0.0056$。这些误差下降得比方形的慢，如@fig:psv-lshape所示。

::: figure fig:psv-lshape {fig=n9-psv-lshape width=0.8}
三个区域的误差$|\lambda_1^h - \lambda_1|$随步长$h$的变化（对数坐标）。在$h = \frac{1}{10}$处，从上到下依次是单位圆盘、单位正方形和L形区域。虚线从上到下的斜率依次为$1$、$2$和$\frac43$。
:::

Fox、Henrici 和 Moler 算出了 L 形区域的第一个特征值，精确到很多位 [@foxhenricimoler1967]。他们的思路与本章接近。他们在拐角周围取贝塞尔函数与正弦函数乘积的组合。每个这样的函数都精确满足$-\Delta u = \lambda u$，因此只需拟合边界值。我们还没有证明对一般区域有$\lambda_1^h \to \lambda_1$。本章的界限仍可用来检验：由@cor:psv-monotone可知，L 形区域满足$4.93 \le \lambda_1 \le 12.34$。

::: check chk:psv-computing
1. 正方形情形下，瑞利商的误差要缩小到原来的$10^{-6}$倍，需要多少步逆幂迭代？
2. 外推：把$h = \frac{1}{10}$和$h = \frac{1}{20}$代入@eq:psv-square-discrete，以改进正方形情形的值。
:::
