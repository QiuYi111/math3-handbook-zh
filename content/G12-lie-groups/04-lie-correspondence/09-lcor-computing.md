---
title: 提升的计算
---

计算机只有一条在有限个点处给出的路径。我们逐步提升它，每一步都必须足够小。程序包为 `examples/G12/lifting`。

## 旋转路径的提升

转角小于 $180°$ 的旋转满足 $\operatorname{tr} A > -1$。在由这些旋转组成的开集 $U$ 上，令 $\sigma(A) = (a, b, c, d)$ 为 @eq:lgp-section 的单位四元数，其中
$$ a = \tfrac12\sqrt{1 + \operatorname{tr} A} , \qquad (b, c, d) = \frac{1}{4a}(A_{32} - A_{23}, \; A_{13} - A_{31}, \; A_{21} - A_{12}) . $$ {#eq:lcor-section}
在 $A$ 上方有两个四元数，它是其中实部为正的那个。

::: algorithm alg:lcor-lift (旋转路径的提升)
输入：旋转 $A_0 = I, A_1, \dots, A_m$，使得每个 $A_{k-1}^TA_k$ 的迹都大于 $-1$。输出：单位四元数 $q_0, \dots, q_m$，满足 $\rho(q_k) = A_k$。

1. 令 $q_0 = 1$。
2. 对 $k = 1, \dots, m$，计算 $s = \sigma(A_{k-1}^TA_k)$ 并令 $q_k = q_{k-1}s$。
3. 返回 $q_0, \dots, q_m$。
:::

::: proposition prop:lcor-lift-correct (该算法给出提升）{lean="none: 该陈述使用了从 SU(2) 到 SO(3) 的覆叠映射), which this library has not defined yet"}
设 $A \colon [0, 1] \to SO(3)$ 是满足 $A(0) = I$ 的连续路径，并设 $\tilde A$ 是它从 $1$ 出发、提升到 $SU(2)$ 中的提升。设 $0 = t_0 < \dots < t_m = 1$ 满足：对 $t_{k-1} \le t \le t_k$ 和每个 $k$，都有 $\operatorname{tr}(A(t_{k-1})^TA(t)) > -1$。则 @alg:lcor-lift 连同 $A_k = A(t_k)$ 给出 $q_k = \tilde A(t_k)$。对每条路径都存在这样的细分。
:::

::: proof
假设 $q_{k-1} = \tilde A(t_{k-1})$。在 $[t_{k-1}, t_k]$ 上，路径 $q_{k-1}\sigma(A(t_{k-1})^TA(t))$ 是连续的，它从 $q_{k-1}$ 出发，且 $\rho$ 把它映到 $A(t_{k-1})A(t_{k-1})^TA(t) = A(t)$。因此，在 $\tilde A$ 处它是存在的，因为提升是唯一的（@prop:covr-unique-lift）。函数 $(s, t) \mapsto \operatorname{tr}(A(s)^TA(t))$ 是一致连续的，并且在 $s = t$ 上为 $3$。所以所有足够小的步长都是允许的。
:::

```go file=examples/G12/lifting/lifting.go region=lift
// Section returns the unit quaternion with positive real part over a rotation by less than 180 degrees.
func Section(m Mat3) (Quat, error) {
    t := 1 + m[0][0] + m[1][1] + m[2][2]
    if t < 1e-12 {
        return Quat{}, errStep
    }
    a := math.Sqrt(t) / 2
    return Quat{a, (m[2][1] - m[1][2]) / (4 * a), (m[0][2] - m[2][0]) / (4 * a), (m[1][0] - m[0][1]) / (4 * a)}, nil
}

// Lift returns the lift of a path of rotations that starts at the identity.
func Lift(path []Mat3) ([]Quat, error) {
    q := []Quat{{1, 0, 0, 0}}
    for k := 1; k < len(path); k++ {
        s, err := Section(TransposeMul(path[k-1], path[k]))
        if err != nil {
            return nil, err
        }
        q = append(q, QuatMul(q[k-1], s))
    }
    return q, nil
}
```

::: example ex:lcor-lift-turns (转一圈和转两圈)
绕轴 $\mathbf{e}_3$ 旋转，每步转 $30°$。每一步给出 $s = \cos 15° + \sin 15° \, k \approx 0.9659 + 0.2588k$。从 $0°$ 到 $360°$ 共有 $12$ 步，且 $q_{12} = s^{12} = \cos 180° + \sin 180° \, k = -1$。所以提升是一条从 $1$ 到 $-1$ 的路径。从 $0°$ 到 $720°$ 共有 $24$ 步，且 $q_{24} = 1$：提升是闭合的。
:::

::: pitfall pit:lcor-coarse (步长过大)
该算法无法识别过大的步长。把一圈分成两步，每步转 $180°$：此时 $\operatorname{tr} = -1$，而 $\sigma$ 没有定义。把 $450°$ 分成一步转完：算法会识别为转过 $90°$，并给出 $\cos 45° + \sin 45° \, k$。提升的终点是 $\cos 225° + \sin 225° \, k$，即负的那个。
:::

## $SL(2, \mathbb{R})$ 中的绕数

设 $g = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \in SL(2, \mathbb{R})$，并设 $g = R(\theta)P$，其中 $P$ 是对称正定矩阵。对 $P = \begin{pmatrix} x & y \\ y & z \end{pmatrix}$，计算乘法可得
$$ a + d = (x + z)\cos\theta , \qquad c - b = (x + z)\sin\theta . $$ {#eq:lcor-polar-angle}
由于 $x + z > 0$，极坐标因子的角 $\theta$ 就是向量 $(a + d, c - b)$ 的角度，它绝不会是 $0$。于是 $SL(2, \mathbb{R})$ 中的闭合路径 $\gamma$ 给出去掉原点后平面中的一条闭合路径。设 $w(\gamma)$ 是该路径绕原点的绕数。

由 @thm:gsub-polar 和 @cor:gsub-components，$[\gamma] \mapsto w(\gamma)$ 是同构 $\pi_1(SL(2, \mathbb{R})) \cong \mathbb{Z}$，它把从 $0$ 到 $2\pi$ 的转角路径映为 $1$。所以，在 $I$ 处的两条闭合路径能在 $SL(2, \mathbb{R})$ 中相互变形，当且仅当它们有相同的绕数。由 @prop:lcor-pi1-abelian
$$ w(t \mapsto \gamma(t)\delta(t)) = w(\gamma) + w(\delta) . $$ {#eq:lcor-winding-sum}

::: algorithm alg:lcor-winding (闭合路径的绕数)
输入：矩阵 $g_0, g_1, \dots, g_m = g_0$ 位于 $SL(2, \mathbb{R})$ 中，使得每相邻两个矩阵之间的角度 $\theta$ 的变化小于 $\pi$。输出：绕数。

1. 对每个 $k$，由 $g_k$ 的元素计算 $z_k = (a + d) + i(c - b)$。
2. 设 $\delta_k$ 是 $z_k\bar z_{k-1}$ 在 $(-\pi, \pi)$ 中的辐角。
3. 返回 $(\delta_1 + \dots + \delta_m)/(2\pi)$。
:::

```go file=examples/G12/lifting/lifting.go region=winding
// Winding returns the winding number of a closed path in SL(2, R).
func Winding(path []Mat2) (int, error) {
    sum, prev := 0.0, complex(0, 0)
    for k, g := range path {
        z := complex(g.A+g.D, g.C-g.B)
        if k > 0 {
            sum += cmplx.Phase(z * cmplx.Conj(prev))
        }
        prev = z
    }
    w := sum / (2 * math.Pi)
    if math.Abs(w-math.Round(w)) > 1e-6 {
        return 0, errors.New("lifting: the path is not closed")
    }
    return int(math.Round(w)), nil
}
```

::: example ex:lcor-winding (有两个因子的路径)
设 $D = \operatorname{diag}(3, \frac13)$，并设 $\gamma(t) = R(4\pi t) \, D R(-2\pi t)D^{-1}$，其中 $0 \le t \le 1$。若沿 $\operatorname{diag}(s, 1/s)$ 把 $D$ 移到 $I$，第二个因子就能变形为 $R(-2\pi t)$。所以 @eq:lcor-winding-sum 给出 $w(\gamma) = 2 - 1 = 1$。@fig:lcor-winding 画出了这条路径。取 $24$ 步的算法也给出 $1$。
:::

::: figure fig:lcor-winding {fig=g12-lcor-winding width=1.0}
(a) 闭合路径 @ex:lcor-winding 对应点 $\frac12(a + d, c - b)$。这些点都在单位开圆盘外，因为 $(a + d)^2 + (c - b)^2 = (a - d)^2 + (b + c)^2 + 4$。(b) 沿路径的角度 $\theta$，提升到 $\mathbb{R}$。它从 $0$ 变到 $2\pi$，所以绕数为 $1$，尽管这个角度一开始是减小的。
:::

::: check chk:lcor-computing
1. 一条旋转路径绕某一轴从 $0°$ 转到 $1080°$。它的提升终点在哪里？
2. 求 $\begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$ 的极坐标因子的角 $\theta$。
3. 设 $\gamma$ 是 $SL(2, \mathbb{R})$ 中的一条闭合路径，由对称正定矩阵组成。它的绕数是多少？
:::
