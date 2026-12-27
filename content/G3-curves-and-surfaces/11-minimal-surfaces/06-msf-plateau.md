---
title: 普拉托问题
---

金属丝框架浸入肥皂液后取出，上面会形成一层膜，这层膜是极小曲面。本节陈述道格拉斯与拉多的定理：每条闭曲线都围成这样一个曲面；研究两个圆环之间的薄膜；陈述伯恩斯坦定理；并用松弛法计算极小图。

## 肥皂膜

肥皂膜的表面张力是作用在膜上的单位长度的力，且在各个方向上相同。膜的能量等于该张力与其面积的乘积。在平衡状态下，当框架固定时，膜的面积对所有微小变形都是临界值，因此膜是@cor:msf-critical的极小曲面。一个开口的肥皂膜两侧的压力相等。肥皂泡内部压力较高，且具有恒定的平均曲率，该曲率不是$0$。

普拉托做了许多这样的实验，并于1873年发表了这些成果 [@plateau1873]。以他命名的这个问题出现得更早；拉格朗日曾就图的情形提出过这个问题。

::: definition def:msf-plateau-problem (普拉托问题)
**普拉托问题**问：给定$\mathbb{R}^3$中的一条简单闭曲线$\Gamma$，是否存在一个以$\Gamma$为边界的、圆盘型极小曲面？
:::

::: lean def:msf-plateau-problem
:::

对于平面内的曲线，答案是该曲线所围成的平面区域。对于空间曲线，一般情况下尚无已知公式。道格拉斯与拉多于1930年和1931年以如下形式解决了这个问题[@douglas1931; @rado1930]。

::: theorem thm:msf-douglas-rado (道格拉斯与拉多)
设$\Gamma$是$\mathbb{R}^3$内的一个有限长度的简单闭合曲线。存在一个将闭单位圆盘连续映射到$\mathbb{R}^3$的映射$\mathbf{x}$，该映射将单位圆一对一地映射到$\Gamma$。其坐标在开圆盘内是调和的，并且在$E = G$和$F = 0$处成立。在所有边界为$\Gamma$的此类圆盘映射中，它具有最小面积。
:::

该映射在开圆盘的孤立点处可能不正则，在这些点处$E = G = 0$。由@eq:msf-laplace可知，除这些点外，它是一个极小曲面。后来的工作表明，面积最小的解在圆盘内部没有这样的点。道格拉斯的证明最小化的是能量$\frac12 \iint (\lVert \mathbf{x}_u \rVert^2 + \lVert \mathbf{x}_v \rVert^2) \, du \, dv$，而不是面积，@exr:msf-douglas-source解释了原因。

## 两个环

设两个半径为$1$的圆分别位于平面$z = -c$和$z = c$中，以$z$轴为公共轴。当$a\cosh(c/a) = 1$时，悬链线$r = a\cosh(z/a)$的旋转曲面同时包含这两个圆。令$t = c/a$，则条件变为
$$ \frac{t}{\cosh t} = c . $$ {#eq:msf-rings}
函数$t/\cosh t$从$0$开始增大，在$t\tanh t = 1$的根$t^* \approx 1.1997$处达到最大值，然后减小到$0$。其最大值为$c^* = t^*/\cosh t^* \approx 0.6627$。因此，当$c < c^*$时，有两个悬链面经过这两个圆；当$c = c^*$时有一个；当$c > c^*$时没有（见@exr:msf-critical-distance）。由@thm:msf-catenoid可知，此时没有连接这两个圆的旋转极小曲面。

::: algorithm alg:msf-catenoid (经过两个圆的悬链面)
输入：两个半径为$1$的圆的半间距$c > 0$。

1. 用二分法在$[0.5, 2]$中求$t\tanh t = 1$的根$t^*$，并记为$c^* = t^*/\cosh t^*$。
2. 若$c > c^*$，报告没有悬链面连接这两个圆。
3. 否则，在$[0, t^*]$和$[t^*, 50]$中通过二分法求@eq:msf-rings的根$t_1 \le t^* \le t_2$，并返回$a_1 = c/t_1$和$a_2 = c/t_2$。
:::

::: lean alg:msf-catenoid
:::

```go file=examples/G3/minimal/minimal.go region=catenoid
// Critical returns the root t* of t tanh t = 1 and the largest half distance c* = t*/cosh t* of two rings of
// radius 1 that a catenoid can join, by bisection.
func Critical() (t, c float64) {
    lo, hi := 0.5, 2.0
    for k := 0; k < 100; k++ {
        m := (lo + hi) / 2
        if m*math.Tanh(m) < 1 {
            lo = m
        } else {
            hi = m
        }
    }
    t = (lo + hi) / 2
    return t, t / math.Cosh(t)
}

// Catenoids returns the parameters a1 > a2 of the two catenoids r = a cosh(z/a) through the rings r = 1 at
// z = -c and z = c. It solves t/cosh t = c for t = c/a on each side of t*, by bisection. The result ok is
// false when c > c*, and then no catenoid joins the rings.
func Catenoids(c float64) (a1, a2 float64, ok bool) {
    ts, cs := Critical()
    if c <= 0 || c > cs {
        return 0, 0, false
    }
    root := func(lo, hi float64, up bool) float64 {
        for k := 0; k < 200; k++ {
            m := (lo + hi) / 2
            if (m/math.Cosh(m) < c) == up {
                lo = m
            } else {
                hi = m
            }
        }
        return (lo + hi) / 2
    }
    t1 := root(0, ts, true)
    t2 := root(ts, 50, false)
    return c / t1, c / t2, true
}

// CatenoidArea returns the area pi a (2c + a sinh(2c/a)) of the catenoid r = a cosh(z/a) for -c <= z <= c.
func CatenoidArea(a, c float64) float64 {
    return math.Pi * a * (2*c + a*math.Sinh(2*c/a))
}
```

测试得到$t^* = 1.199679$和$c^* = 0.662743$。当$c = 0.5$时，得到$a_1 = 0.848338$和$a_2 = 0.235095$，用中心差分在两个悬链面上算出的$\lvert H \rvert < 10^{-5}$。两圆之间部分的面积为$\pi a(2c + a\sinh(2c/a))$，因为在坐标图@eq:msf-revolution中$\sqrt{EG - F^2} = a\cosh^2(z/a)$。当$c = 0.5$时，宽悬链面的面积为$5.9918$，窄悬链面的面积为$6.8457$。

两个猫鼻面都是极小曲面，但只有宽的猫鼻面可以作为肥皂膜存在。该膜也可以是两个平盘，分别位于两个环上，其面积为$2\pi$。这三个面积处于@fig:msf-catenoid-break。在$c$低于$c_G \approx 0.5277$时，宽猫鼻面的面积小于两个平盘。在$c_G$与$c^*$之间，宽猫鼻面处于临界且稳定状态，但两个平盘的面积更小。当两环间距超过$c^*$后，膜在中部变薄并破裂，最终只剩下两个平盘。

::: figure fig:msf-catenoid-break {fig=g3-msf-catenoid-break width=0.7}
宽悬链面、窄悬链面和两个圆盘的面积随圆环半间距$c$的变化。当$c < c_G \approx 0.5277$时，宽悬链面的面积最小。两个悬链面在$c^* \approx 0.6627$处重合，超过该点后只剩下两个圆盘。
:::

## 伯恩斯坦定理

在整个平面上，调和函数可以以多种方式增长，例如$x^2 - y^2$或$e^x\cos y$。但极小曲面方程在整个平面上的解不能这样增长。

::: theorem thm:msf-bernstein (伯恩斯坦定理)
设$h$是定义在整个$\mathbb{R}^2$上的光滑函数，其图像为极小曲面。则$h$是仿射的，且该图像为平面。
:::

伯恩斯坦于1915年证明了这一点 [@bernstein1915]。**伯恩斯坦定理**需要整个平面。Scherk 曲面是覆盖$(-\pi/2, \pi/2)^2$的极小图，但它不是平面。在高维情形下，同样的问题是：覆盖整个$\mathbb{R}^n$的极小图是否一定是超平面？对于$n \le 7$，答案是肯定的；Bombieri、De Giorgi 和 Giusti 于1969年证明，对于$n \ge 8$，答案是否定的 [@bombieri1969]。

对于完备、嵌入且总曲率有限的极小曲面，在长达两百年的时间里，已知的例子只有平面和悬链面。1984年，科斯塔发现了一个亏格为1、有三个端的新例子@costa1984；霍夫曼和梅克斯证明了它没有自交@hoffman1985。此后，此类曲面发现了许多，@exr:msf-costa-source计算了科斯塔曲面的总曲率。

## 用松弛法计算极小图

若框架是正方形边界上的一个图，我们可以把薄膜看作一个图$z = h(x, y)$，它满足@eq:msf-minimal-equation并取给定的边界值。在步长为$d$的网格上，用中心差分代替$h_x$、$h_y$、$h_{xx}$、$h_{yy}$和$h_{xy}$。在网格点$(i, j)$处，固定其他值，对这个方程求解$h_{ij}$。记相邻点的值为$p$、$q$和$d^2 h_{xy}$，并记$A = 1 + q^2$和$C = 1 + p^2$，由此得到
$$ h_{ij} = \frac{A(h_{i+1,j} + h_{i-1,j}) + C(h_{i,j+1} + h_{i,j-1}) - 2pq \, d^2 h_{xy}}{2(A + C)} . $$ {#eq:msf-relax}
当$p = q = 0$时，这等于四个相邻点的平均值，即@prop:hder-five-point中拉普拉斯算子的五点公式。

::: algorithm alg:msf-relax (通过松弛法得到的最小图)
输入：步长为$d$的$(n + 1) \times (n + 1)$点网格边界上$h$的值，内部的初始猜测值，以及扫掠次数。

1. 每次扫描时，按顺序访问内部点，并用邻点的当前值代入@eq:msf-relax的右边，替换$h_{ij}$。
2. 记录扫描过程中数值的最大变化。
3. 返回网格和变更列表。
:::

::: lean alg:msf-relax
:::

```go file=examples/G3/minimal/minimal.go region=relax
// Relax solves the minimal surface equation (1 + h_y^2) h_xx - 2 h_x h_y h_xy + (1 + h_x^2) h_yy = 0 on the
// grid of (n+1) x (n+1) points (x0 + i d, y0 + j d) of a square of side n d. The grid h holds the boundary
// values on its edges and a first guess inside. Each sweep visits the inner points in order and sets h[i][j]
// to the value that solves the equation of central differences at that point, with h_x, h_y and h_xy taken
// from the neighbours. Relax runs the given number of sweeps and returns, after each sweep, the largest
// change of a value in that sweep.
func Relax(h [][]float64, d float64, sweeps int) []float64 {
    n := len(h) - 1
    changes := make([]float64, 0, sweeps)
    for s := 0; s < sweeps; s++ {
        worst := 0.0
        for i := 1; i < n; i++ {
            for j := 1; j < n; j++ {
                p := (h[i+1][j] - h[i-1][j]) / (2 * d)
                q := (h[i][j+1] - h[i][j-1]) / (2 * d)
                pq := (h[i+1][j+1] - h[i+1][j-1] - h[i-1][j+1] + h[i-1][j-1]) / 4
                a, c := 1+q*q, 1+p*p
                next := (a*(h[i+1][j]+h[i-1][j]) + c*(h[i][j+1]+h[i][j-1]) - 2*p*q*pq) / (2 * (a + c))
                worst = math.Max(worst, math.Abs(next-h[i][j]))
                h[i][j] = next
            }
        }
        changes = append(changes, worst)
    }
    return changes
}
```

测试取 Scherk 曲面在正方形$[-1.2, 1.2]^2$上的边界值，内部从$0$开始。当$n = 16$时，与@eq:msf-scherk相比的最大误差为$1.20 \cdot 10^{-3}$；当$n = 32$时，最大误差为$3.03 \cdot 10^{-4}$。比值$3.94$表明误差为$d^2$阶。扫掠次数随$n$增大：最大的变化量降到$10^{-10}$以下，在$n = 16$时需要$647$次扫掠，在$n = 32$时需要$1968$次扫掠。@fig:msf-relaxation中的图显示了误差如何下降。

::: figure fig:msf-relaxation {fig=g3-msf-relaxation width=0.7}
当$n = 8$、$16$和$32$时，在正方形$[-1.2, 1.2]^2$上，与 Scherk 曲面的最大误差（实线）和每次扫掠的最大变化量（虚线）随扫掠次数的变化。误差停在差分的误差处，即$d^2$阶，而变化量继续下降。
:::

::: check chk:msf-plateau
1. 普拉托问题对平面内的一个圆给出什么答案？对于两个平行平面内的圆，答案会是圆盘型的吗？
2. 当$c = 0.6$时，宽悬链面与两个圆盘哪一个面积更小？
3. 为何当$h$在该点附近为常数时，@eq:msf-relax会化为四个邻点的平均值？
:::
