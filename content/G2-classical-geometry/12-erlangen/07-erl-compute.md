---
title: 计算机上的反射
---

examples/G2/erlangen 包把本章的证明变成了程序。它使用第10章 hyper 包中的向量和矩阵。对角形式是一个数列，反射是一个矩阵，每个平面的等距变换是一个$3 \times 3$矩阵。

## 对角形式的反射

对于对角型$B = \operatorname{diag}(d_1, \ldots, d_n)$，@alg:erl-form-reflection的第 3 步的矩阵元素为$\delta_{ij} - 2 v_i d_j v_j / q$。函数 Decompose 采用@sec:erl-beyond中较短的证明：对$i = n, \ldots, 1$，它把$e_i$的像反射回$e_i$。该函数需要符号为$(n, 0)$或$(n - 1, 1)$的型，且负项放在最后，从而它所用的每个反射向量$v$都是各向异性的。

```go file=examples/G2/erlangen/erlangen.go region=form
// A Form is the diagonal form B(x, y) = d1 x1 y1 + ... + dn xn yn.
type Form []float64

// Apply returns B(x, y).
func (b Form) Apply(x, y []float64) float64 {
    s := 0.0
    for i, d := range b {
        s += d * x[i] * y[i]
    }
    return s
}

// Reflection returns the matrix of r_v(x) = x - 2 B(x, v)/B(v, v) v, the
// reflection of B in a vector v with B(v, v) != 0.
func (b Form) Reflection(v []float64) [][]float64 {
    n, q := len(b), b.Apply(v, v)
    r := make([][]float64, n)
    for i := range n {
        r[i] = make([]float64, n)
        for j := range n {
            r[i][j] = -2 * v[i] * b[j] * v[j] / q
        }
        r[i][i]++
    }
    return r
}
```

```go file=examples/G2/erlangen/erlangen.go region=cartan
// Decompose returns vectors v1, ..., vk with k <= n and A = r_v1 ... r_vk,
// for A in O(B). At most one entry of B may be negative, and it must be the
// last. Step i makes the product fix e_i, for i = n, ..., 1.
func (b Form) Decompose(a [][]float64, tol float64) [][]float64 {
    n := len(b)
    var vs [][]float64
    for i := n - 1; i >= 0; i-- {
        v := make([]float64, n) // v = A e_i - e_i
        for k := range n {
            v[k] = a[k][i]
        }
        v[i]--
        if norm(v) <= tol {
            continue // A fixes e_i already
        }
        vs = append(vs, v)
        a = mul(b.Reflection(v), a) // r_v maps A e_i to e_i
    }
    return vs
}
```

检验$A$是否固定$e_i$时，要比较$v$与一个容差。对于$B$是不定的$\mathrm{O}(B)$，该群不是紧的，一个元素若其各分量接近$1000$，则会因舍入而损失六位数字。测试所用的元素，其各分量都不超过$30$。

## 三个平面的一个算法

::: algorithm alg:erl-three-reflections (平面的等距变换作为反射)
1. 给定$\{1, 0, -1\}$中的$\varepsilon$以及$S^2$、$\mathrm{E}^2$或$\mathbf{H}^2$的一个等距变换的矩阵$A$，计算$w = A e_3$
2. 若$w \ne e_3$，则$m = (w_1, w_2, \varepsilon (w_3 - 1))$；若$w_3 > 0$，则将$m_3$替换为$-(w_1^2 + w_2^2)/(1 + w_3)$；加上$m$，并将$A$替换为$r_m A$，这解决了$e_3$。
3. 读取$A$左上角的$2 \times 2$块$Q$
4. 若$\det Q < 0$，加上余向量$(-\sin t, \cos t, 0)$，其中$2t$是$Q$第一列的角度
5. 否则 $Q$ 是一个角度为 $t$ 的旋转；如果 $t \ne 0$，则加上 $(-\sin(t/2), \cos(t/2), 0)$ 和 $(0, 1, 0)$
:::

这是@thm:erl-three-reflections的证明，第二步中使用了@sec:erl-three-reflections中的公式$(\ast)$。对于接近$e_3$的$w$，差值$w_3 - 1$会丢失有效数字，而$(\ast)$则不会。对于$\varepsilon = 1$和$w = -e_3$，公式$(\ast)$会除以零，第二步保留了$m = (0, 0, -2)$。第3至第5步是@alg:hyb-decompose的步骤，因为三个平面具有相同的稳定子。

```go file=examples/G2/erlangen/erlangen.go region=chart
// Reflect returns the matrix I - 2 (J m) m^T / (m^T J m), J = diag(1, 1, e).
// For e = 1 or e = -1 it is the reflection of the form diag(1, 1, e) in the
// vector J m. For e = 0 it is the reflection of the chart x3 = 1 in the line
// m1 u1 + m2 u2 + m3 = 0. In each case it fixes the plane m . x = 0.
func Reflect(e float64, m Vec) Mat {
    jm := Vec{m[0], m[1], e * m[2]}
    q := m[0]*jm[0] + m[1]*jm[1] + m[2]*jm[2]
    var r Mat
    for i := range 3 {
        for j := range 3 {
            r[i][j] = -2 * jm[i] * m[j] / q
        }
        r[i][i]++
    }
    return r
}

// Decompose returns at most three covectors m1, ..., mk with
// A = Reflect(e, m1) ... Reflect(e, mk). A is in O(3) for e = 1, in
// O+(2,1) for e = -1, and the matrix [[Q, t], [0, 1]] of the motion
// u -> Q u + t of the plane for e = 0.
func Decompose(e float64, a Mat, tol float64) []Vec {
    var ms []Vec
    w := a.Apply(hyper.Origin) // the image of the base point e3
    if math.Hypot(w[0], w[1]) > tol || w[2] < 0 {
        m := Vec{w[0], w[1], e * (w[2] - 1)} // J(w - e3)
        // For w3 > 0 the same value, without cancellation:
        if w[2] > 0 {
            m[2] = -(w[0]*w[0] + w[1]*w[1]) / (1 + w[2])
        }
        ms = append(ms, m)
        a = hyper.Mul(Reflect(e, m), a) // now a fixes e3
    }
    // a is diag(Q, 1) with Q in O(2): one or two lines through e3.
    q00, q01, q10 := a[0][0], a[0][1], a[1][0]
    if q00*a[1][1]-q01*q10 < 0 { // Q is the reflection in the line at angle t
        t := math.Atan2(q10, q00) / 2
        return append(ms, Vec{-math.Sin(t), math.Cos(t), 0})
    }
    if t := math.Atan2(q10, q00); math.Abs(t) > tol { // Q is a rotation by t
        ms = append(ms, Vec{-math.Sin(t / 2), math.Cos(t / 2), 0}, Vec{0, 1, 0})
    }
    return ms
}
```

## 克莱因距离

KleinDist 按@def:erl-cayley-klein-distance计算。过$p$和$q$的直线是$p + s (q - p)$，所以$P$、$Q$有$s = 0, 1$，而弦的两端$A$、$B$是二次方程的根$a < 0 < 1 < b$。程序用通常的公式计算绝对值较大的根，另一个根则由根的乘积$a b$求出，以避免相消。由@lem:pmap-cross-ratio-coordinates，交比是参数之差的比值。

```go file=examples/G2/erlangen/erlangen.go region=klein
// KleinDist returns the distance of the points p and q of the open unit
// disc in the Klein model: half of |log (A, B; P, Q)|, where A and B are the
// ends of the chord through p and q.
func KleinDist(p, q [2]float64) float64 {
    d := [2]float64{q[0] - p[0], q[1] - p[1]}
    dd := d[0]*d[0] + d[1]*d[1]
    if dd == 0 {
        return 0
    }
    // p + s d lies on the unit circle when dd s^2 + 2 pd s + pp - 1 = 0.
    pd, pp := p[0]*d[0]+p[1]*d[1], p[0]*p[0]+p[1]*p[1]
    root := math.Sqrt(pd*pd - dd*(pp-1))
    var a, b float64 // the roots, a < 0 < 1 < b, with a b = (pp - 1)/dd
    if pd >= 0 {
        a = (-pd - root) / dd
        b = (pp - 1) / (dd * a)
    } else {
        b = (-pd + root) / dd
        a = (pp - 1) / (dd * b)
    }
    // The cross ratio (A, B; P, Q) in the coordinate s, where P is 0, Q is 1.
    cr := (0 - a) * (1 - b) / ((0 - b) * (1 - a))
    return math.Abs(math.Log(cr)) / 2
}
```

测试检验了本章的每个断言，精度到$10^{-9}$。对于形式$\operatorname{diag}(1, 1, 1)$、$\operatorname{diag}(1, 1, -1)$以及$4$维和$5$维的三种形式，每个反射都在$\mathrm{O}(B)$中，其平方为$I$，把$v$映到$-v$并固定$v^{\perp}$，且@lem:erl-reflection-moves-vector成立。对每个群至少$300$个随机元素，Decompose 给出至多$n$个向量，其反射的乘积还原为该元素，而$-I$恰好需要$n$个。对每个平面的$1000$个随机等距变换，第二个 Decompose 给出至多三个余向量，而对跖映射需要三个。KleinDist 在点的提升上与 hyper 包的距离一致，且$d_K(0, \tfrac12) = \tfrac12 \log 3$成立。

::: check chk:erl-compute
1. @alg:erl-three-reflections用$\varepsilon = 0$和由$(0, 2)$给出的平移，算出的结果是什么？
2. 为什么对于函数 Decompose of a Form，形式中的负项必须排在最后？
3. 对$p = (0, 0)$和$q = (\tfrac12, 0)$，求克莱因距离函数 KleinDist 所计算的根$a$和$b$。
:::
