---
title: 计算机绘制平面曲线
---

电脑将闭合曲线存储为一个闭合多边形，即样本点$\mathbf{p}_0, \dots, \mathbf{p}_{n-1}$，并带有$\mathbf{p}_n = \mathbf{p}_0$。本节计算角度函数、有符号曲率、旋转指数、面积以及该多边形的等周比。对于多边形，本章的定理变为关于有限和的精确陈述，程序的测试则在本章的例子上验证这些陈述。

## 转向角

在顶点$\mathbf{p}_i$处，多边形沿边$\mathbf{a} = \mathbf{p}_i - \mathbf{p}_{i-1}$进入，并沿$\mathbf{b} = \mathbf{p}_{i+1} - \mathbf{p}_i$离开。其转向角是$\varepsilon_i \in (-\pi, \pi]$，即从$\mathbf{a}$到$\mathbf{b}$的有向角，是@sec:gpc-turning-tangents的外角。两个数$\mathbf{a} \cdot \mathbf{b} = \lVert\mathbf{a}\rVert\lVert\mathbf{b}\rVert\cos\varepsilon_i$和$\det(\mathbf{a}, \mathbf{b}) = \lVert\mathbf{a}\rVert\lVert\mathbf{b}\rVert\sin\varepsilon_i$确定了这个角度，两参数反正切函数$\operatorname{atan2}(\det, \cdot)$返回该角度。

::: algorithm alg:gpc-angle (角度函数与闭合多边形的有向曲率)
一个闭合多边形的顶点$\mathbf{p}_0, \dots, \mathbf{p}_{n-1}$，其中没有两个相邻的顶点相等。

1. 对每一个$i$，下标取模$n$，计算转向角$\varepsilon_i = \operatorname{atan2}(\det(\mathbf{a}, \mathbf{b}), \mathbf{a} \cdot \mathbf{b})$，使用$\mathbf{a} = \mathbf{p}_i - \mathbf{p}_{i-1}$和$\mathbf{b} = \mathbf{p}_{i+1} - \mathbf{p}_i$。
2. 设$\theta_0$为第一条边在$(-\pi, \pi]$中的方向角，且对$i = 1, \dots, n - 1$有$\theta_i = \theta_{i-1} + \varepsilon_i$。则$\theta_i$是从$\mathbf{p}_i$到$\mathbf{p}_{i+1}$的边的方向角。
3. 用$k_i = \varepsilon_i / \big( \tfrac12(\lVert \mathbf{a} \rVert + \lVert \mathbf{b} \rVert) \big)$，即单位长度的转向，估算$\mathbf{p}_i$处的有符号曲率。
4. 返回$\theta_0, \dots, \theta_{n-1}$和$k_0, \dots, k_{n-1}$。
:::

::: lean alg:gpc-angle
:::

```go file=examples/G3/planecurve/planecurve.go region=angle
// Turns returns the turning angles of the closed polygon p[0], ..., p[n-1]: turn[i] is the signed angle in
// (-pi, pi] from the edge that ends at p[i] to the edge that starts at p[i].
func Turns(p []Pt) []float64 {
    n := len(p)
    turn := make([]float64, n)
    for i := range p {
        a := p[i].Sub(p[(i+n-1)%n])
        b := p[(i+1)%n].Sub(p[i])
        turn[i] = math.Atan2(a.X*b.Y-a.Y*b.X, a.X*b.X+a.Y*b.Y)
    }
    return turn
}

// Angles returns a continuous angle function along the edges: theta[i] is an angle of the edge from p[i] to
// p[i+1], with theta[0] in (-pi, pi] and theta[i] = theta[i-1] + turn[i].
func Angles(p []Pt) []float64 {
    n := len(p)
    turn := Turns(p)
    theta := make([]float64, n)
    e := p[1%n].Sub(p[0])
    theta[0] = math.Atan2(e.Y, e.X)
    for i := 1; i < n; i++ {
        theta[i] = theta[i-1] + turn[i]
    }
    return theta
}

// Curvature returns the signed curvature at each vertex: the turning angle divided by the mean length of the
// two edges at the vertex.
func Curvature(p []Pt) []float64 {
    n := len(p)
    turn := Turns(p)
    k := make([]float64, n)
    for i := range p {
        a := p[i].Sub(p[(i+n-1)%n]).Norm()
        b := p[(i+1)%n].Sub(p[i]).Norm()
        k[i] = turn[i] / ((a + b) / 2)
    }
    return k
}
```

第二步是@thm:gpc-lifting的离散形式的提升。当采样较密时，$(-\pi, \pi)$中的转向角是自然的选择，因为此时真实切线在两个顶点之间变化很小。第三步是用差商进行@prop:gpc-angle-derivative。对于共有$n = 2000$个点的椭圆$(2\cos t, \sin t)$，它给出$k = 1.999988$在$t = 0$处和$k = 0.250000$在$t = \pi/2$处，与@eq:gpc-ellipse-curvature的精确值$2$和$\frac14$相比。$k_0, \dots, k_{n-1}$按循环顺序的局部极值点位于四个索引$0$、$n/4$、$n/2$和$3n/4$，即@ex:gpc-ellipse-vertices的四个顶点。

## 多边形的旋转指数

::: algorithm alg:gpc-rotation-index (闭合多边形的旋转指数)
已知一个闭合多边形的顶点。计算转向角$\varepsilon_i$，如@alg:gpc-angle所示，返回$\frac{1}{2\pi}\sum_{i=0}^{n-1} \varepsilon_i$及最接近的整数。
:::

::: lean alg:gpc-rotation-index
:::

```go file=examples/G3/planecurve/planecurve.go region=rotation
// RotationIndex returns the sum of the turning angles divided by 2 pi, and the nearest integer. For a closed
// polygon the sum is an integer multiple of 2 pi, so the two agree up to rounding.
func RotationIndex(p []Pt) (float64, int) {
    sum := 0.0
    for _, a := range Turns(p) {
        sum += a
    }
    r := sum / (2 * math.Pi)
    return r, int(math.Round(r))
}
```

对于闭合多边形，总和是$2\pi$的精确整数倍。角度$\theta_0 + \varepsilon_1 + \dots + \varepsilon_{n-1}$属于最后一条边，加上$\varepsilon_0$后就回到了第一条边。因此，$\theta_0 + \sum \varepsilon_i$是第一条边的方向角，正如$\theta_0$一样。这是@thm:gpc-rotation-integer的离散形式，无需取极限。对于简单多边形，由@thm:gpc-hopf-piecewise可知总和为$\pm 2\pi$。程序进行舍入只是为了消除浮点运算中的舍入误差。

测试对具有$1000$个或$2000$个点的曲线采样。圆正向运行一次、反向运行一次、正向运行两次，分别得到$1$、$-1$和$2$。八字形曲线得到$0$，$r = \frac12 + \cos t$的蚶形线得到$2$，如@ex:gpc-index-examples所示。曲线$e^{it} + a\,e^{3it}$在$a = 0.2$和$a = 0.3$时得到$1$，在$a = 0.5$时得到$3$，其中项$a\,e^{3it}$是变化更快的那一项（@exr:gpc-epicycle-proof）。对于$a = 0.2$，计算出的和是$1.000000000000$倍的$2\pi$，精确到十二位数字。

## 面积、长度与等周比

多边形的面积是 N2 的鞋带公式@prop:shoelace，对多边形而言即为@eq:gpc-area。当多边形逆时针遍历时，面积为正。

::: algorithm alg:gpc-isoperimetric (闭合多边形的等周比)
一个闭合的简单多边形的顶点。

1. 计算有向面积 $A = \frac12 \sum_{i=0}^{n-1} (x_i y_{i+1} - x_{i+1} y_i)$。
2. 计算长度 $L = \sum_{i=0}^{n-1} \lVert \mathbf{p}_{i+1} - \mathbf{p}_i \rVert$。
3. 返回 $Q = 4\pi\lvert A \rvert/L^2$。
:::

::: lean alg:gpc-isoperimetric
:::

```go file=examples/G3/planecurve/planecurve.go region=iso
// Area returns the signed area of the closed polygon by the shoelace formula; it is positive when the polygon
// runs counterclockwise.
func Area(p []Pt) float64 {
    n := len(p)
    s := 0.0
    for i := range p {
        q := p[(i+1)%n]
        s += p[i].X*q.Y - q.X*p[i].Y
    }
    return s / 2
}

// Length returns the length of the closed polygon.
func Length(p []Pt) float64 {
    n := len(p)
    s := 0.0
    for i := range p {
        s += p[(i+1)%n].Sub(p[i]).Norm()
    }
    return s
}

// IsoRatio returns 4 pi |A| / L^2, which is at most 1 for a simple closed polygon.
func IsoRatio(p []Pt) float64 {
    l := Length(p)
    return 4 * math.Pi * math.Abs(Area(p)) / (l * l)
}
```

检验证实了@prop:gpc-polygons：正$n$边形分别给出$Q = 0.604600$、$0.785398$、$0.906900$和$0.977049$，对应$n = 3$、$4$、$6$和$12$，与@eq:gpc-polygon-ratio在前十二位数字上相同；而且$Q$从$n = 3$增至$n = 12$。以$2000$个点采样的椭圆，其半轴为$2$和$1$，面积是$6.28317497$，而$2\pi = 6.28318531$，比值为$Q = 0.841164$。它的面积略小一些，因为多边形位于椭圆内部。

最后一个测试随机生成多边形。对于$n$条边，它在$[0, 2\pi)$中随机选取$n$个角，将它们排序，并在每个方向上取一个距原点$0.5$到$1.5$之间的随机距离作为顶点。如果没有一对相邻角之间的间隔超过$\pi$，多边形关于原点就是星形的，因而是简单多边形。测试跳过其他抽样。在$1000$次抽样中，最佳比值分别为：$0.8543$（$n = 5$时）、$0.8901$（$n = 8$时）和$0.6247$（$n = 20$时）。对应的正多边形分别为$0.8648$、$0.9481$和$0.9918$。边数越多，随机多边形越参差不齐，其比值与圆的比值相差越大。

::: check chk:gpc-numeric
1. 手算顶点为$(0, 0)$、$(1, 0)$、$(1, 1)$、$(0, 1)$的正方形的转向角，以及@alg:gpc-rotation-index的输出。
2. 为何在单位圆上仅取$n = 2$个点采样时，@alg:gpc-angle会返回错误的角度函数？
3. 采样$2000$个点的椭圆面积偏小约$1.0 \times 10^{-5}$。估算$4000$个点时的误差。
:::
