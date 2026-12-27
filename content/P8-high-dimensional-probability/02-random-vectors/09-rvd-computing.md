---
title: 计算
---

怎样在球面或球体内抽取随机点？立方体$[-1, 1]^n$中的点很容易抽取，可以舍去球外的点。在$3$维时，球占立方体体积的$52$%，但在$20$维时只占$2.5 \cdot 10^{-8}$。@lem:rvd-direction给出了适用于任意维的方法。

::: algorithm alg:rvd-sphere (一个球面的随机点和一个球体的随机点)
输入：维数$n \ge 1$。

1. 抽取$n$个独立的标准正态数$x = (x_1, \ldots, x_n)$，并计算$r = \lvert x \rvert$。若$r = 0$，则重新抽取。
2. 对球面，返回$\theta = x / r$。
3. 对球体，在$[0, 1]$上均匀抽取$u$，并返回$u^{1/n} \theta$。
:::

```go file=examples/P8/vectors/vectors.go region=sphere
// Sphere returns a random point of the unit sphere of dimension n - 1.
func Sphere(rng *rand.Rand, n int) []float64 {
    x := Gauss(rng, n)
    r := Norm(x)
    for r == 0 { // has the probability 0, and is possible for floats
        x = Gauss(rng, n)
        r = Norm(x)
    }
    for i := range x {
        x[i] /= r
    }
    return x
}

// Ball returns a random point of the unit ball of dimension n.
func Ball(rng *rand.Rand, n int) []float64 {
    x := Sphere(rng, n)
    r := math.Pow(rng.Float64(), 1/float64(n))
    for i := range x {
        x[i] *= r
    }
    return x
}
```

第2步由@lem:rvd-direction保证正确。第3步用极坐标（@thm:cvar-polar）。球体内均匀点的长度与方向独立，方向均匀。长度不超过$\rho$的概率为$\rho^n = \mathbb{P}(u^{1/n} \le \rho)$。当$n$较大时，$u^{1/n}$接近$1$，见@ex:rvd-ball-shell。

::: example ex:rvd-sample (一个样本的长度和角度)
函数`LengthsAndAngles`使用种子$1$绘制成对的标准高斯向量。它记录第一个向量的长度以及两个向量之间的夹角。

| $n$ | 组对 | 平均长度 | 标准差 | 最小与最大值 | 平均角度 | 标准差 |
| --- | --- | --- | --- | --- | --- | --- |
| $3$ | $200{,}000$ | $1.594$ | $0.673$ | $0.04$, $5.46$ | $90.0^\circ$ | $39.1^\circ$ |
| $100$ | $20{,}000$ | $9.974$ | $0.703$ | $7.23$, $12.93$ | $90.0^\circ$ | $5.75^\circ$ |
| $1{,}000$ | $2{,}000$ | $31.640$ | $0.716$ | $28.64$, $34.22$ | $90.0^\circ$ | $1.79^\circ$ |

平均长度与@ex:rvd-gaussian-length在抽样误差范围内一致。对$N$对数据，这个误差的量级为$0.7 / \sqrt N$，这里是$0.0016$、$0.005$和$0.016$。长度的标准差几乎不变。对两个大维数，角度的标准差接近一弧度除以$\sqrt n$。
:::

两个独立的标准高斯向量之差的长度服从$\sqrt2 \, \lvert g \rvert$的分布。所以当点数相对于$n$的指数函数较小时，点云中所有距离都接近$\sqrt{2n}$。这时一个点的最近邻几乎不比最远点更远。

::: check chk:rvd-computing
1. 为什么立方体$[-1, 1]^n$内均匀分布的点除以它的长度后，在球面上不均匀？
2. 怎样在集合$\{ x \in \mathbb{R}^n : 1 \le \lvert x \rvert \le 2 \}$上均匀地抽取一个点？
:::
