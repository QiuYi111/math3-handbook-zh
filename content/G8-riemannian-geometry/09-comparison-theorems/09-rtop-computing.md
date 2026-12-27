---
title: 计算与比较
---

我们在一个曲率非常数的椭球面上检验这些定理。对于铰链，我们需要从一点出发的两条测地线（这是初值问题），以及这两条测地线终点之间的距离（这是边值问题）。后一个问题我们用“射击法”来求解。

::: algorithm alg:rtop-hinge (曲面上的铰链)
输入：$\mathbb{R}^3$中的曲面$F = 0$，点$p$，方向$u$，两条边$a$、$b$，夹角$\alpha$，以及步长$h$。

1. 沿从$p$出发、方向分别为$u$和$\cos\alpha \, u + \sin\alpha \, Ju$的测地线，分别在时间$a$和$b$内向前推进，使用阶数为$4$的方法，步长不超过$h$。这里$Ju$是将$u$旋转四分之一圈后得到的向量。两条测地线的终点为$x$和$y$。
2. 从$v$出发，取从$x$到$y$的弦的长度$t$。
3. 从$x$出发，沿方向$v$走测地线，时间为$t$，所用的解$j$满足$j'' + Kj = 0$、$j(0) = 0$、$j'(0) = 1$。根据@prop:jac-dexp，把$v$转动$\beta$，终点会向侧面移动$\beta j(t)$，误差不超过$O(\beta^2)$。用牛顿法修正$t$和$v$，重复这一步，直到终点到达$y$。
:::

```go file=examples/G8/comparison/hinge.go region=hinge

// Shoot looks for a geodesic from x to y by Newton's method, from the unit vector v at x and the length t.
func (s Surface) Shoot(x, y, v [3]float64, t, h float64) (float64, [3]float64, bool) {
    for range 30 {
        q := s.flow(x, v, t, h)
        d := add(y, -1, q.x)
        along, across := dot(d, q.v), dot(d, s.turn(q.x, q.v))/q.j
        if math.Abs(along)+math.Abs(across) < 1e-11 {
            return t, v, dot(d, d) < 1e-10
        }
        a := max(-0.5, min(0.5, across))
        v = s.tangent(x, add(add([3]float64{}, math.Cos(a), v), math.Sin(a), s.turn(x, v)))
        t = max(t/2, t+max(-0.5, min(0.5, along)))
    }
    return 0, v, false
}

// Hinge returns the ends x and y of the hinge at p with the sides a, b and the angle g, and the length d of a geodesic
// from x to y. The first side has the direction u.
func (s Surface) Hinge(p, u [3]float64, a, b, g, h float64) (x, y [3]float64, d float64, ok bool) {
    u = s.tangent(p, u)
    w := add(add([3]float64{}, math.Cos(g), u), math.Sin(g), s.turn(p, u))
    x, y = s.flow(p, u, a, h).x, s.flow(p, w, b, h).x
    c := add(y, -1, x)
    d, _, ok = s.Shoot(x, y, s.tangent(x, c), math.Sqrt(dot(c, c)), h)
    return x, y, d, ok
}
```

射击法找到一条从$x$到$y$的测地线，但它是最短的吗？在半轴为$1$、$1.2$、$1.5$的椭球面上，最大曲率是$1.5625$，因此根据@thm:rtop-klingenberg，单射半径至少为$\frac{\pi}{1.25} = 2.5133$。若$a + b < 2.5133$，则$d(x, y) < 2.5133$。而从$x$出发、长度小于$2.5133$的测地线，是到达其终点的唯一最短线。

::: example ex:rtop-ellipsoid (椭球面上的铰链)
取点$p = (0.7821, 0.5127, 0.6804)$，其处$K(p) = 0.44812$，并取边长为$1$、$1$、夹角为$60°$的铰链，其第一条边沿$\operatorname{grad} z$的方向出发。从外部看，第二条边位于第一条边的左侧。取$h = 0.01$，程序求出三角形@fig:rtop-toponogov。表格把它与最小曲率和最大曲率的模型作比较。每一行中，真实值都介于两个模型之间。最小曲率的情形是托普诺戈夫定理；最大曲率的情形是@cor:rtop-ball，各个角由@lem:rtop-equivalent得出。

| | $k = 0.30864$ | 椭球面 | $k = 1.5625$ |
| --- | --- | --- | --- |
| 铰链的末端距离 | $0.96071$ | $0.92143$ | $0.79102$ |
| 三角形在$p$处的角 | $57.37°$ | $60°$ | $70.04°$ |
| $x$处的角 | $65.07°$ | $69.60°$ | $77.54°$ |
| $y$处的角 | $65.07°$ | $68.15°$ | $77.54°$ |
:::

::: check chk:rtop-computing
1. 在第3步中，为什么$a + b < 2.5133$是$j(t) \ne 0$的情形？
2. 表格中的模型三角形与真实三角形的边长相同。为什么其中有两个角相等？
3. 在椭球面上取一个两边都很长的铰链。第3步可能出现什么问题？
:::
