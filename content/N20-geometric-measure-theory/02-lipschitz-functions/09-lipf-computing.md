---
title: 计算
---

对于有限个数据点，McShane 公式本身已经是一个程序。Kirszbraun 定理对每个新点给出一个关于球的小问题。

## 两个延拓

::: algorithm alg:lipf-mcshane (最大与最小的延拓)
输入：点$a_1, \dots, a_k$，实数值$f_1, \dots, f_k$，一个不小于数据常数的数$L$，以及一个点$x$。输出：$F^+(x)$和$F^-(x)$。

1. 从$p = \infty$和$q = -\infty$开始。
2. 对$i = 1, \dots, k$，用$p$和$f_i + L|x - a_i|$中较小者替换$p$，并用$q$和$f_i - L|x - a_i|$中较大者替换$q$。
3. 返回$p$和$q$。
:::

```go file=examples/N20/lipschitz/lipschitz.go region=mcshane
// Constant is the smallest Lipschitz constant of the values f at the points a.
func Constant(a [][]float64, f []float64) float64 {
    c := 0.0
    for i := range a {
        for j := range i {
            c = math.Max(c, math.Abs(f[i]-f[j])/Dist(a[i], a[j]))
        }
    }
    return c
}

// Extend returns the values at x of the largest and of the smallest extension
// with the constant l.
func Extend(a [][]float64, f []float64, l float64, x []float64) (hi, lo float64) {
    hi, lo = math.Inf(1), math.Inf(-1)
    for i := range a {
        d := l * Dist(x, a[i])
        hi = math.Min(hi, f[i]+d)
        lo = math.Max(lo, f[i]-d)
    }
    return hi, lo
}
```

如果数据来自一个常数为$L$的函数$F$，那么$F(x)$位于这两个数之间。平均值$\frac12 (F^+(x) + F^-(x))$的误差最多为$\frac12 (F^+(x) - F^-(x))$。没有其他值能有更好的界，因为$F$可以等于这两个延拓中的任意一个。对于@ex:lipf-three-points和$x = 2$中的数据，程序返回$1$和$0$，因此最佳猜测是$\frac12$。

数据的常数只是$F$的常数的下界。如果你使用一个太小的数$L$，$F$可能会离开两个延拓之间的区域。

## Kirszbraun 定理的一步

设数据为$x_i \mapsto y_i$，常数为$L$，并设$x$为一个新点。@lem:lipf-balls的证明寻找使某个最大值取最小值的点$y$。

::: algorithm alg:lipf-ball-step (一个新点处的值)
输入：平面中的点$y_1, \dots, y_k$和半径$r_i = L|x - x_i| > 0$。输出：使$M(p) = \max_i \frac{|p - y_i|}{r_i}$取最小值$\lambda$的点$p$。

1. 对于固定的$s$，令$m(s)$为$M(s, t)$在$t$上的最小值。通过每轮将区间缩短三分之一来求得它。
2. 以相同方式，在$s$中求$m$的最小值。
:::

这个方法正确，因为$M$是凸函数的最大值，所以$M$和$m$都是凸函数。如果对凸函数$g$有$g(c) \le g(d)$，其中$c < d$，那么$g$在$d$的左侧取得最小值。

```go file=examples/N20/lipschitz/lipschitz.go region=ball
// BallStep finds the point p of the plane with the smallest value lambda of
// the largest quotient |p - y[i]| / r[i], for radii r[i] > 0.
func BallStep(y [][]float64, r []float64) (p []float64, lambda float64) {
    size := 0.0
    for i := range y {
        size = math.Max(size, math.Hypot(y[i][0], y[i][1]))
    }
    value := func(p []float64) float64 {
        m := 0.0
        for i := range y {
            m = math.Max(m, Dist(p, y[i])/r[i])
        }
        return m
    }
    best := func(s float64) float64 {
        return shrink(-size, size, func(t float64) float64 { return value([]float64{s, t}) })
    }
    s := shrink(-size, size, func(s float64) float64 { return value([]float64{s, best(s)}) })
    p = []float64{s, best(s)}
    return p, value(p)
}

// shrink finds a minimum of a convex function g on [a, b]. Each round cuts off
// a third of the interval.
func shrink(a, b float64, g func(float64) float64) float64 {
    for range 90 {
        c, d := a+(b-a)/3, b-(b-a)/3
        if g(c) <= g(d) {
            b = d
        } else {
            a = c
        }
    }
    return (a + b) / 2
}
```

由@lem:lipf-balls可知，结果满足$\lambda \le 1$。对于@ex:lipf-triangle，程序返回$p = (0.75, \, 0.4)$和$\lambda = 0.85$，允许存在舍入误差。你可以逐个添加许多点。常数在每一步的误差范围内保持不变。

在@ex:lipf-bowl中，$\frac{|v|^2 + (p \cdot v)^2}{|v|^2 + (c \cdot v)^2}$在$v \ne 0$上的极值是二次方程$\det \big( I + p p^{\mathsf T} - s \, (I + c c^{\mathsf T}) \big) = 0$的两个根。程序对每个包含顶点的单元格中的网格点$p$计算它们。这样就足够了。对于固定的$v$，$(p \cdot v)^2$的最大值出现在某个顶点上。最小值要么出现在某个顶点上，要么为$0$；而且如果$p \cdot v = 0$，则该因子至多为$\sqrt{1 + |p - c|^2} \le 1.061$。

::: check chk:lipf-computing
1. 一个数据点的$F^+$和$F^-$是什么？
2. 数据具有恒定的$2$，你运行@alg:lipf-mcshane并使用$L = 1$。在数据点上发生了什么问题？
3. 如果@alg:lipf-ball-step返回$\lambda > 1$，你从数据中能知道什么？
:::
