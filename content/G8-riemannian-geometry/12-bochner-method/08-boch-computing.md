---
title: 计算
---

## 球面旋转体上的特征值

设$S$为一个带有度量$W(s)^2 ds^2 + A(s)^2 d\theta^2$的球面，其中$A = 0$恰好位于两个极点处。我们使用变量$t$，其满足$dt = \frac{W}{A} \, ds$。该变量从$-\infty$变化到$\infty$，度量为$A^2(dt^2 + d\theta^2)$。对于$f = u(t) \cos m\theta$，其满足$m = 0, 1, 2, \dots$。
$$ \Delta f = \frac{1}{A^2} (u'' - m^2 u) \cos m\theta , \qquad -\Delta f = \lambda f \iff u'' = (m^2 - \lambda A^2) u . $$ {#eq:boch-shooting}
每个特征函数都是这类函数的和，且包含$\sin m\theta$，因为其在$\theta$中的傅里叶系数满足相同的方程。所以我们需要每种频率$m$对应的特征值。对于给定的$m$，最小的特征值有一个特征函数$u_m > 0$，这是斯图姆理论的一个事实。由@eq:boch-shooting可得$(\lambda - \lambda') \int A^2 u_m u_l \, dt = (m^2 - l^2) \int u_m u_l \, dt$，即$\lambda$的最小特征值属于$m$，而$\lambda'$的最小特征值属于$l$。因此它随$m$增大而增长。对于$m = 0$，其值为$0$。故$\lambda_1$是$m = 0$的第二个特征值，或是$m = 1$的第一个特征值。

::: algorithm alg:boch-eigenvalue (首特征值通过射线法求解)
函数$A$和$W$，一个步长$h$，一个频率$m$和一个索引$j$。

1. 在从靠近第一个极点到靠近第二个极点的时刻$0, \frac{h}{2}, h, \dots$内，计算$A^2$。
2. 对于一个数 $\lambda$，用 $u = 1$ 和 $u' = m$ 开始求解 @eq:boch-shooting。这是在极点处有界的解。统计它的零点个数。在最后一个点之后，$A$ 几乎等于 $0$。因此，$u$ 在那里是线性的，或是 $e^{mt}$ 与 $e^{-mt}$ 的和。若满足 $(u' + mu)u < 0$，则增加一个零点。
3. 零的个数等于小于 $\lambda$的特征值的个数。二分法求出第 $j$个特征值。
:::

```go file=examples/G8/bochner/eigenvalue.go region=below

// Below returns the number of eigenvalues less than lam for the frequency m.
// The slice a2 has A^2 at the times 0, h/2, h, ... and v is the derivative of u.
func Below(a2 []float64, h, m, lam float64) int {
    u, v, zeros := 1.0, m, 0
    for i := 0; i+2 < len(a2); i += 2 {
        q0, q1, q2 := m*m-lam*a2[i], m*m-lam*a2[i+1], m*m-lam*a2[i+2]
        u1, v1 := v, q0*u
        u2, v2 := v+h/2*v1, q1*(u+h/2*u1)
        u3, v3 := v+h/2*v2, q1*(u+h/2*u2)
        u4, v4 := v+h*v3, q2*(u+h*u3)
        old := u
        u += h / 6 * (u1 + 2*u2 + 2*u3 + u4)
        v += h / 6 * (v1 + 2*v2 + 2*v3 + v4)
        if (u < 0) != (old < 0) {
            zeros++
        }
    }
    if (v+m*u)*u < 0 {
        zeros++
    }
    return zeros
}
```

在第3步中，我们使用了该理论的第二个事实，且不作证明。如果$\lambda$增大，则$u$的零点移向第一个极点。当$\lambda$经过一个特征值时，会在第二个极点处多出一个零点。

对于单位球面，程序给出$h = 0.02$，结果为$\lambda_1 = 2$，精确到$10^{-8}$。我们取半轴为$1, 1, c$的椭球体。由@ex:rcur-spheroid可知，$K$介于$c^2$与$c^{-2}$之间，因此$nk = 2\min(c^2, c^{-2})$。

| $c$ | $m = 0$，第二 | $m = 1$，第一 | $\lambda_1$ | $nk$ |
| --- | --- | --- | --- | --- |
| $0.5$ | $3.7407$ | $2.5751$ | $2.5751$ | $0.5$ |
| $1$ | $2$ | $2$ | $2$ | $2$ |
| $2$ | $0.7288$ | $1.5336$ | $0.7288$ | $0.5$ |

在长椭球上，第一个特征函数仅依赖于高度。在扁椭球上，有两个独立的特征函数，形式为$m = 1$（@fig:boch-eigenvalue）。在三个情形中，只有球体达到边界，正如@thm:boch-obata所述。

::: figure fig:boch-eigenvalue {fig=g8-boch-eigenvalue width=1.0}
首几个球状曲面的特征函数$c = 0.5$、$1$和$2$，等值线位于$0$（粗线）及最大值的倍数$\frac14$处。函数在蓝色区域为正。数值为$\lambda_1$。
:::

## 在环面上的调和形式

现在给定一个度量张量的分量为$E, F, G$的度量，在$\mathbb{R}^2/\mathbb{Z}^2$上。我们将@prop:boch-shortest复制到网格上。

::: algorithm alg:boch-harmonic (一个类的调和形式)
度量、数值 $a, b$ 和一个 $N \times N$ 点阵。

1. 一个$1$-形式是每条边上的一个数值，其在边上的积分。一个函数在每个节点上有数值，而$df$是两端点值的差。形式$\omega_0 = a \, dx + b \, dy$是闭合的：每个正方形上的环路和为$0$。
2. 令$\|\omega\|^2$等于$\sqrt{EG - F^2} \, |\omega|^2 / N^2$各节点上的值之和，其中$|\omega|^2$是该节点处四对边的平均值。$\omega$的各分量是各条边的数乘以$N$。令$\delta$是$d$在网格上的伴随。
3. 用共轭梯度法求解$\delta \, df = -\delta\omega_0$，直到方程的误差低于给定容差。返回$\omega_0 + df$。
:::

```go file=examples/G8/bochner/harmonic.go region=harmonic

// Harmonic returns the harmonic form w + df in the class of the closed form w,
// and the number of steps. It solves delta(df) = -delta(w) by the method of
// conjugate gradients.
func (t Torus) Harmonic(w Form, tol float64) (Form, int) {
    f := make([]float64, len(w.P))
    r := t.Delta(w)
    for i := range r {
        r[i] = -r[i]
    }
    d, rr, steps := append([]float64{}, r...), dot(r, r), 0
    for ; math.Sqrt(rr) > tol; steps++ {
        q := t.Delta(t.D(d))
        a := rr / dot(d, q)
        for i := range f {
            f[i] += a * d[i]
            r[i] -= a * q[i]
        }
        old := rr
        rr = dot(r, r)
        for i := range d {
            d[i] = r[i] + rr/old*d[i]
        }
    }
    return t.Plus(w, 1, t.D(f)), steps
}
```

每个正方形周围的和保持$0$，对每一个$f$而言。结果是在网格上该类问题的最简形式，最多四舍五入。它接近于光滑度量的调和形式，我们进行测试但不证明。

作为测试，取带突起的环面@ex:hori-bump和类$dx$（@fig:boch-torus-form）。那里$\|dx\|^2 = 1.06471$。调和形式$\eta$在$N = 32$处有$\|\eta\|^2 = 1.00117$，在$N = 64$处有$1.00030$。精确值是$1$。为说明这一点，设$\eta'$为属于类$dy$的调和形式。反射$x \mapsto -x$以及$x$与$y$的交换是等距变换，因此$(\eta, \eta') = 0$且$\|\eta\| = \|\eta'\|$。形式$\star\eta$是调和的（@exr:boch-star），与$\eta$正交，只要$\eta$。所以$\star\eta = \pm\eta'$，且$\|\eta\|^2 = \int \eta \wedge \star\eta = \pm\int \eta \wedge \eta' = \pm\int dx \wedge dy = 1$。

::: figure fig:boch-torus-form {fig=g8-boch-torus-form width=0.9}
(a) 带一个隆起环面，看作单位正方形上的图。(b) $x$（虚线）和$x + f$的等值线，其中$\eta = dx + df$是与$dx$同类的调和形式。对一条直线的每个切向量$v$，都有$\eta(v) = 0$。这些等值线绕隆起转。
:::

在维度$2$中，一个$1$-形式的星算子相当于旋转$90°$。若将度量乘以$e^{2v}$，该结果不变。因此，调和$1$-形式仅依赖于角度。在其他维度中，这一性质不成立。

::: check chk:boch-computing
1. 在单位球面上 $A = 1/\cosh t$。验证 $u = 1/\cosh t$ 满足 @eq:boch-shooting 对于 $m = 1$ 和 $\lambda = 2$。
2. 哪个函数$u$属于$m = 0$和$\lambda = 2$？
3. 在@alg:boch-harmonic中，哪些形式的$\omega_0$能得到结果$0$？
:::
