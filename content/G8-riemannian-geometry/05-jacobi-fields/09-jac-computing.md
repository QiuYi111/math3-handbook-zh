---
title: 计算共轭点
---

## 沿计算出的测地线的雅可比方程

在坐标卡中，测地线方程、平行场 $E_1, \dots, E_{n-1}$ 和 @eq:jac-matrix 的矩阵 $A$ 构成一个一阶方程组。我们按 $4$ 阶步长求解，如同 @alg:rgeo-flow 中那样。

::: algorithm alg:jac-integrate (平行框架中的雅可比场)
输入：度量 $g$、点 $x$、单位向量 $v$、时间 $t$ 和步数 $N$。

1. 在 $x$ 处选取向量 $E_1, \dots, E_{n-1}$，使它们构成 $v^\perp$ 的一组标准正交基。置 $A = 0$ 和 $B = 1$。
2. 用 @alg:rcur-riemann 计算当前点处的张量 $R$，并计算对称矩阵 $r_{ab} = R(E_b, v, v, E_a)$。
3. 对该系统应用龙格–库塔法。
$$ \dot{x}^k = v^k , \quad \dot{v}^k = -\Gamma^k_{ij} v^i v^j , \quad \dot{E}_a^k = -\Gamma^k_{ij} v^i E_a^j , \quad \dot{A} = B , \quad \dot{B} = -rA . $$ {#eq:jac-program}
4. 在时间 $t$ 返回 $x, v, E_a, A, B$。
:::

```go file=examples/G8/jacobi/jacobi.go region=integrate

// State is a geodesic at one time: the point X, the velocity V, parallel fields E[a] that form an orthonormal basis
// of the complement of V, and n - 1 fields J_c = sum_a A[a][c] E[a] with the derivatives sum_a B[a][c] E[a].
type State struct {
    X, V    []float64
    E, A, B [][]float64
}

// rate returns the time derivative of s: x' = v, the equations of a parallel field for v and the E[a], A' = B, and
// B' = -R_v A with the matrix R_v = (<R(E_a, v)v, E_b>).
func rate(g Metric, s State) State {
    _, inv, R := curvature.Riemann(g, s.X)
    G := christoffel(g, s.X, inv)
    d := State{X: s.V, V: turn(G, s.V, s.V), A: s.B, B: zero(len(s.A), len(s.A[0]))}
    for a := range s.E {
        d.E = append(d.E, turn(G, s.V, s.E[a]))
        for b := range s.E {
            r := value(R, s.E[a], s.V, s.V, s.E[b])
            for c := range s.B[a] {
                d.B[a][c] -= r * s.A[b][c]
            }
        }
    }
    return d
}

// Integrate follows the state s for the time t, by n steps of order 4.
func Integrate(g Metric, s State, t float64, n int) State {
    h := t / float64(n)
    for range n {
        k1 := rate(g, s)
        k2 := rate(g, s.plus(h/2, k1))
        k3 := rate(g, s.plus(h/2, k2))
        k4 := rate(g, s.plus(h, k3))
        s = s.plus(h/6, k1).plus(h/3, k2).plus(h/3, k3).plus(h/6, k4)
    }
    return s
}
```

矩阵 $B$ 是 $A'$。恒等式 $B^{\mathsf{T}} A = A^{\mathsf{T}} B$（即 @eq:jac-lagrange）是对结果的检验，因为程序并未使用它。

::: algorithm alg:jac-conjugate (第一个共轭点)
输入：如前的 $g$、$x$、$v$，时间 $b$ 和步数 $N$。

1. 设 $h = b/N$，并计算 $A(h)$。当 $h$较小时，有 $\det A > 0$。
2. 对 $i = 1, 2, \dots$，从 $ih$ 走到 $(i+1)h$，直到 $\det A$ 变号。
3. 在这一步中二分。对每个试验时间 $m \in [0, h]$，从 $ih$ 处的状态走长度为 $m$ 的一步。当区间长度小于 $10^{-12}$ 时停止。
4. 返回时间。若到 $b$ 为止没有变号，就说明这一点。
:::

```go file=examples/G8/jacobi/jacobi.go region=conjugate

// Conjugate looks for the first t in (0, end] at which det A changes its sign, along the geodesic with the point x
// and the unit velocity v. It takes n steps, and halves the step with the change until its length is below 1e-12.
func Conjugate(g Metric, x, v []float64, end float64, n int) (float64, bool) {
    h := end / float64(n)
    s := Integrate(g, Start(g, x, v), h, 4)
    for i := 1; i < n; i++ {
        next := Integrate(g, s, h, 1)
        if det(next.A)*det(s.A) <= 0 {
            a, b := 0.0, h
            for b-a > 1e-12 {
                m := (a + b) / 2
                if det(Integrate(g, s, m, 1).A)*det(s.A) > 0 {
                    a = m
                } else {
                    b = m
                }
            }
            return float64(i)*h + b, true
        }
        s = next
    }
    return 0, false
}
```

::: pitfall pit:jac-even (偶数重数)
由 @eq:jac-order 可知，只有在重数为奇数时，行列式才会在 $t_0$ 处变号。在 $S^3$ 上有 $\det A = \sin^2 t$。算法越过了 $\pi$ 处的共轭点而没有报告，尽管程序求得 $|\det A(\pi)| < 10^{-18}$。所以，“没有变号”并不能证明没有共轭点。在维数 $2$ 中，重数总是 $1$，如果步长足够短，这个检验是可靠的。
:::

## 测验

在常曲率空间里，当维数为$2$和$3$时，矩阵$A$与$\mathrm{sn}_k(t) \cdot 1$在$t = 2$之前一致，误差小于$6 \cdot 10^{-10}$。对于半轴为@ex:jac-spheroid的椭球面，当$c = 2$时，赤道上的第一个共轭点位于$6.28318531$，即$2\pi$。在$\mathbb{C}P^2$中，行列式与$\sin^3 t \cos t$（@eq:jac-cpn）一致，直到$4 \cdot 10^{-9}$，第一个共轭点位于$1.570796$。在@lem:jac-wronskian中，当$t = 2$时，对椭球面、伯格球面和$\mathbb{C}P^2$，常数的变化小于$10^{-9}$。

## 椭球面上一点的共轭点轨迹

$\varphi, \theta$的坐标在极点处失效。因此对于椭球面$\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2} = 1$，程序沿$\mathbb{R}^3$中的测地线$\gamma = (x, y, z)$前进。加速度是$m = (\frac{x}{a^2}, \frac{y}{b^2}, \frac{z}{c^2})$的倍数，它使曲线保持在表面上：
$$ \gamma'' = -\frac{\frac{x'^2}{a^2} + \frac{y'^2}{b^2} + \frac{z'^2}{c^2}}{|m|^2} \, m , \qquad K = \frac{1}{a^2 b^2 c^2 |m|^4} , \qquad f'' + Kf = 0 . $$ {#eq:jac-ellipsoid}
椭球是紧致的，因此每条测地线在所有时间上都存在（@thm:rgeo-geodesic-flow）。由于$K$有正的最小值，$f$在其上存在零点（见@exr:jac-hundred）。方向$\alpha$中的第一个零点$\rho(\alpha)$给出了共轭点$c(\alpha)$。由@eq:jac-envelope可知，尖点是$\rho'$符号变化的地方。

```go file=examples/G8/jacobi/ellipsoid.go region=locus

// Lengths returns the lengths to the first conjugate points of x in n directions with equal angles between them.
func (e Ellipsoid) Lengths(x [3]float64, n int, h float64) []float64 {
    var rho []float64
    for i := range n {
        t, _ := e.First(x, e.Direction(x, 2*math.Pi*float64(i)/float64(n)), h)
        rho = append(rho, t)
    }
    return rho
}

// Cusps counts the cusps of the conjugate locus: the changes of sign of the differences of the lengths.
func Cusps(rho []float64) int {
    n, last, count := len(rho), 0.0, 0
    for i := range 2 * n { // the first round only finds the last difference that is not 0
        if d := rho[(i+1)%n] - rho[i%n]; d != 0 {
            if i >= n && d*last < 0 {
                count++
            }
            last = d
        }
    }
    return count
}
```

对于半轴$1, 1.2, 1.5$和点$(0.7821, 0.5127, 0.6804)$，长度的范围从$2.92683$到$4.69344$，程序数出四个尖点（@fig:jac-conjugate）。对于半轴$2, 1.5, 1$和$1, 1.1, 3$，它在非脐点处也数出四个尖点。对于脐点$(0.59330, 0, 1.20748)$，所有长度都与$3.96635990$一致，误差在舍入范围内，所有计算出的测地线都交于对侧的$10^{-9}$之内。在那里，共轭点轨迹只是一个点，就像球面上一样。

::: check chk:jac-computing
1. 对哪些$n$，@alg:jac-conjugate会在$S^n$上找到第一个共轭点？
2. $\mathbb{C}P^n$中的第一个共轭点具有重数$1$。$\det A$在$\pi$处也会改变符号吗？
3. 如何修改算法以求出超曲面的焦点？
:::
