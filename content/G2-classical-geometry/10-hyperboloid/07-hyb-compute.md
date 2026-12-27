---
title: 用计算机研究双曲几何
---

在双曲面模型中，一个点是一个由三个数构成的向量，一条直线是它的单位法向量，一个等距变换是一个$3 \times 3$矩阵。软件包 examples/G2/hyper 用浮点数计算这些内容，第11章和第12章还会用到它。

## 完全精度的距离

当两点接近时，公式$d = \operatorname{arcosh}(-\langle x, y \rangle)$会损失一半的有效数字：在$1$附近，$\operatorname{arcosh} t \approx \sqrt{2(t - 1)}$，所以$t$中$10^{-16}$的舍入误差会导致$d$中$10^{-8}$的误差。该程序使用@lem:hyb-swap的证明中的恒等式：
$$\langle x - y, x - y \rangle = 2 (\cosh d - 1) = 4 \sinh^2 \frac{d}{2}, \qquad d = 2 \operatorname{arsinh} \frac{\sqrt{\langle x - y, x - y \rangle}}{2}.$$
差值$x - y$保持完全的相对精度，$d$也是如此。程序清单还包含@def:hyb-reflection的反射和@lem:hyb-swap的法向量。

```go file=examples/G2/hyper/hyper.go region=reflection
// Form returns the Lorentz form <x, y> = x1 y1 + x2 y2 - x3 y3.
func Form(x, y Vec) float64 {
    return x[0]*y[0] + x[1]*y[1] - x[2]*y[2]
}

// Dist returns the distance of two points of the hyperboloid. It is
// arcosh(-<x, y>), computed as 2 arsinh(|x - y|/2) with |v|^2 = <v, v>,
// which keeps full accuracy when x and y are close.
func Dist(x, y Vec) float64 {
    d := Add(x, Scale(-1, y))
    return 2 * math.Asinh(math.Sqrt(math.Max(0, Form(d, d)))/2)
}

// Reflection returns the matrix of x -> x - 2 <x, n> n, the reflection in
// the line with the spacelike unit normal n.
func Reflection(n Vec) Mat {
    var r Mat
    jn := Vec{n[0], n[1], -n[2]} // <x, n> = jn . x
    for i := range 3 {
        for j := range 3 {
            r[i][j] = -2 * n[i] * jn[j]
        }
        r[i][i]++
    }
    return r
}

// Bisector returns the unit normal of the reflection that swaps the
// distinct points x and y: the vector x - y scaled to <n, n> = 1.
func Bisector(x, y Vec) Vec {
    d := Add(x, Scale(-1, y))
    return Scale(1/math.Sqrt(Form(d, d)), d)
}
```

## 三个反射

@thm:hyb-three-reflections的证明化为以下步骤。

::: algorithm alg:hyb-decompose (把等距变换写成反射)
1. 已知$\mathrm{O}^+(2,1)$中的$A$，计算$p = A e_3$
2. 若$p \ne e_3$，令$n_1 = (p - e_3) / \sqrt{\langle p - e_3, p - e_3 \rangle}$，并将$A$换成$r_{n_1} A$，它保持$e_3$不动
3. 读取$A$左上角的$2 \times 2$块$Q$
4. 若$\det Q < 0$，$Q$是关于与角度$t$的直线的反射，其中$2t$是$Q$第一列的角度；再加上法向量$(-\sin t, \cos t, 0)$
5. 否则 $Q$ 是一个角度为 $t$ 的旋转；如果 $t \ne 0$，则将法向量 $(-\sin(t/2), \cos(t/2), 0)$ 和 $(0, 1, 0)$ 相加。
:::

第5步中的法向量属于角度为$t / 2$和$0$的两条直线，它们的反射复合为旋转角为$t$的旋转（@prop:hyb-two-reflections）。

```go file=examples/G2/hyper/hyper.go region=decompose
// Decompose returns at most three unit normals n1, ..., nk such that
// A = R(n1) ... R(nk), for A in O+(2,1) and R = Reflection.
func Decompose(a Mat, tol float64) []Vec {
    var ns []Vec
    p := a.Apply(Origin)
    if Dist(p, Origin) > tol {
        n := Bisector(p, Origin) // R(n) swaps p and the origin
        ns = append(ns, n)
        a = Mul(Reflection(n), a) // now a fixes the origin
    }
    // a acts on the plane x3 = 0 by the 2 by 2 block q.
    q00, q01, q10 := a[0][0], a[0][1], a[1][0]
    if q00*a[1][1]-q01*q10 < 0 { // one reflection
        t := math.Atan2(q10, q00) / 2 // the mirror is at the angle t
        return append(ns, Vec{-math.Sin(t), math.Cos(t), 0})
    }
    t := math.Atan2(q10, q00) // a rotation by t
    if math.Abs(t) > tol {
        ns = append(ns, Vec{-math.Sin(t / 2), math.Cos(t / 2), 0}, Vec{0, 1, 0})
    }
    return ns
}
```

## 分类与求解

::: algorithm alg:hyb-classify (等距变换的种类)
1. 已知$\mathrm{O}^+(2,1)$中的$A$和容差$\varepsilon$，计算$\det A$和$\operatorname{tr} A$
2. 如果$\det A < 0$，就报告$A$反向定向
3. 如果$\operatorname{tr} A < 3 - \varepsilon$，就报告为椭圆型；如果$\operatorname{tr} A > 3 + \varepsilon$，就报告为平移
4. 否则，如果$A$与$I$相差不超过$\varepsilon$，就报告为恒等变换；如果不是，就报告为抛物型
:::

这是@thm:hyb-classification。舍入会使抛物型矩阵的迹偏离$3$，所以这个检验需要一个容差。

::: algorithm alg:hyb-solve (由三条边解三角形)
1. 已知三角形的三边$a$、$b$、$c$，求$\cos \alpha = (\cosh b \cosh c - \cosh a) / (\sinh b \sinh c)$
2. 将值限制在$[-1, 1]$，并取$\arccos$
3. 对$\beta$和$\gamma$轮换地做同样的计算
:::

函数 Solve 遵循@thm:hyb-law-cosines。对于边$1$、$1.5$和$2$，它给出角$0.3295$、$0.6264$和$1.6237$，亏量为$0.5620$。

这些测试把函数检验到$10^{-12}$的精度。它们检验每个反射都属于该群，行列式为$-1$，并且交换构造它时所用的两点。对于$1000$个随机等距变换，它们把 Decompose 得到的反射相乘，并与矩阵比较。对于随机三角形，它们放置顶点、测量角度，并与 Solve、正弦定理和@thm:hyb-angle-sum比较。

::: check chk:hyb-compute
1. 求@alg:hyb-decompose的第2步对$A = B_2$给出的法向量。
2. 对于矩阵$J$乘以$-1$，即$\operatorname{diag}(-1, -1, 1)$，@alg:hyb-classify报告什么？
3. 为什么程序不按$\operatorname{arcosh}(-\langle x, y \rangle)$来计算距离？
:::
