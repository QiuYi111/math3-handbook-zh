---
title: 在哈达玛流形中计算
---

在$\mathbb{H}^2$中，所有距离都有闭式公式。我们使用双曲面，其形式为$\langle p, q \rangle_L = p_1 q_1 + p_2 q_2 - p_3 q_3$和$\cosh d(p, q) = -\langle p, q \rangle_L$（@ex:rmet-hyperbolic-distance）。对接近的点，这个公式会丢失全部有效数字，因为$\cosh d - 1 \approx \frac{1}{2} d^2$。用差的表达式更好：$\langle p - q, p - q \rangle_L = 2 \cosh d - 2 = 4 \sinh^2 \frac{d}{2}$。

## 三角形

令$z = (0, 0, 1)$，并设$x$和$y$到原点的距离分别为$a$和$b$，夹角为$\gamma$。那么$-\langle x, y \rangle_L$为
$$ \cosh c = \cosh a \cosh b - \sinh a \sinh b \cos \gamma . $$ {#eq:chad-law}
两边减去$\cosh(a - b)$，并使用$\cosh u - 1 = 2 \sinh^2 \frac{u}{2}$和$1 - \cos \gamma = 2 \sin^2 \frac{\gamma}{2}$。结果中没有负项：
$$ \sinh^2 \tfrac{c}{2} = \sinh^2 \tfrac{a - b}{2} + \sinh a \sinh b \sin^2 \tfrac{\gamma}{2} . $$ {#eq:chad-half}
对于角，设$s = \frac{1}{2}(a + b + c)$。由@eq:chad-law得$2 \sin^2 \frac{\gamma}{2} \sinh a \sinh b = \cosh c - \cosh(a - b) = 2 \sinh(s - a) \sinh(s - b)$。同理，$2 \cos^2 \frac{\gamma}{2} \sinh a \sinh b = \cosh(a + b) - \cosh c = 2 \sinh s \sinh(s - c)$。二者的商是
$$ \tan^2 \tfrac{\gamma}{2} = \frac{\sinh(s - a) \sinh(s - b)}{\sinh s \sinh(s - c)} . $$ {#eq:chad-tangent}
在平面中，同一公式成立，只是没有字母$\sinh$。

::: algorithm alg:chad-triangle (双曲三角形)
输入：两条边$a, b > 0$及它们之间的角$\gamma \in (0, \pi)$。

1. 由@eq:chad-half计算$c$。
2. 其余两个角由@eq:chad-tangent计算，字母作相应交换。
3. 比较三角形用@eq:chad-tangent的平面形式，且$a, b, c$相同。
:::

```go file=examples/G8/hadamard/hadamard.go region=triangle
// ThirdSide returns the side opposite the angle gamma between the sides a and b.
func ThirdSide(a, b, gamma float64) float64 {
    u, v := math.Sinh((a-b)/2), math.Sin(gamma/2)
    return 2 * math.Asinh(math.Sqrt(u*u+math.Sinh(a)*math.Sinh(b)*v*v))
}

// Angles returns the angles opposite the sides a, b, c, which satisfy the strict triangle inequalities. With f = sinh
// they belong to the hyperbolic triangle, and with f(x) = x to the plane triangle.
func Angles(f func(float64) float64, a, b, c float64) [3]float64 {
    s := (a + b + c) / 2
    fs, fa, fb, fc := f(s), f(s-a), f(s-b), f(s-c)
    half := func(x, y, z float64) float64 { return 2 * math.Atan(math.Sqrt(y*z/(fs*x))) }
    return [3]float64{half(fa, fb, fc), half(fb, fc, fa), half(fc, fa, fb)}
}
```

对于$a = b = 1$和$\gamma = 60°$，程序给出$c = 1.11633$。测试取$1000$个随机三点组，去掉其中$16$个几乎位于同一测地线上的组，并在其余每个三角形中取十条弦。测试检验：没有哪个角或哪条弦比比较三角形中的相应值大。

## 有限集合的中心

@prop:chad-ball的中心是使最大距离最小的点。函数$F$不光滑，但有一个简单的规则收敛：朝最远点走，步长越来越小。

::: algorithm alg:chad-centre (最远点规则)
输入：非空的有限集$A \subset H$，一个点$c_1 \in H$，以及误差$\varepsilon > 0$。

1. 设$R$是$c_1$到$A$中各点距离的最大值。
2. 对$i = 1, 2, \dots$，找出$A$中距$c_i$最远的点$a_i$。令$c_{i+1}$为从$c_i$到$a_i$的测地线上比例为$\frac{1}{i + 1}$处的点。
3. 一旦$i \ge (R/\varepsilon)^2$，就停止，并返回$c_i$。
:::

::: proposition prop:chad-rate (误差)
设$c$为$A$的中心，$r$为其半径。@alg:chad-centre上的点满足
$$ d(c_i, c)^2 \le \frac{d(c_1, c)^2 + (i - 1) r^2}{i^2} . $$ {#eq:chad-rate}
所以返回的点满足$d(c_i, c) \le \varepsilon$。若$c_1 \in A$，则$d(c_i, c)^2 \le r^2/i$。
:::

::: proof
令$e_i = d(c_i, c)$和$t = \frac{1}{i + 1}$。我们有$d(c, a_i) \le r$，由@eq:chad-centre得$d(c_i, a_i)^2 = F(c_i) \ge r^2 + e_i^2$。因此，对点$c$和从$c_i$到$a_i$的测地线应用@eq:chad-cat0可得
$$ e_{i+1}^2 \le (1 - t) e_i^2 + t r^2 - t(1 - t)(r^2 + e_i^2) = (1 - t)^2 e_i^2 + t^2 r^2 . $$
乘以$(i + 1)^2$，得$(i + 1)^2 e_{i+1}^2 \le i^2 e_i^2 + r^2$。对$i$求和，得@eq:chad-rate。由@eq:chad-centre得$r^2 + e_1^2 \le F(c_1) = R^2$。所以$e_i^2 \le \frac{R^2}{i}$，它在停止时至多为$\varepsilon^2$。若$c_1 \in A$，则$e_1 \le r$。
:::

```go file=examples/G8/hadamard/hadamard.go region=walk
// Farthest returns the index of a point of A with the greatest distance from c, and this distance.
func Farthest(A []Point, c Point) (k int, r float64) {
    for i, a := range A {
        if d := Dist(c, a); d > r {
            k, r = i, d
        }
    }
    return k, r
}

// Walk returns c and the next n steps of the farthest point rule for A. The step i goes the
// fraction 1/(i+1) of the way to a farthest point of A.
func Walk(A []Point, c Point, n int) []Point {
    out := []Point{c}
    for i := 1; i <= n; i++ {
        k, _ := Farthest(A, c)
        c = Along(c, A[k], 1/float64(i+1))
        out = append(out, c)
    }
    return out
}
```

该规则只需要距离和测地线，因此在任何一个已知距离和测地线的哈达玛流形上都可用。对误差$\varepsilon$，约需$(R/\varepsilon)^2$步。`Walk`把步数作为输入。在@fig:chad-centre(b) 中，真实误差远低于上界，但仍缓慢下降。在$\mathbb{H}^2$中还有一种有限方法。

::: proposition prop:chad-support (固定球的点)
设$A \subset \mathbb{H}^2$为有限集，且至少有两个点。那么$A$中有两个或三个点与$A$决定同一个最小球。
:::

::: proof
设$c$为球心，$r > 0$为半径。对每个$a \in A$满足$d(c, a) = r$，令$u_a$为在$c$处指向$a$的单位向量。假设$0$不在这些向量的凸包中，令$w \ne 0$为凸包中离$0$最近的点。由@eq:chad-projection（在$T_c\mathbb{H}^2$中）得$|u_a|^2 \ge |w|^2 + |w - u_a|^2$，所以对所有这些点有$\langle w, u_a \rangle \ge |w|^2 > 0$。由一阶变分，当$c$沿方向$w$移动时，到这些点的距离都减小，而其余各点的距离仍小于$r$。这与$c$的选择矛盾。

所以$0$在凸包中。这个凸包是线段，或是以向量$u_a$为顶点的多边形。多边形可以剖分成以这些点为顶点的三角形。因此$0$是两个或三个向量的正系数线性组合。一个向量不够，因为$|u_a| = 1$。设$S$是这两个或三个点组成的集合。对$z \ne c$，令$w = \exp_c^{-1}(z)$。存在$a \in S$使$\langle w, u_a \rangle \le 0$，于是由@thm:chad-cosine得$d(z, a)^2 \ge d(z, c)^2 + r^2 > r^2$。所以$c$也是$S$的中心，且半径相同。
:::

对两个点，中心是中点，等于$p + q$除以它的长度。三个位于边界上的点$p, q, s$的中心$x$满足$\langle x, p \rangle_L = \langle x, q \rangle_L = \langle x, s \rangle_L$。所以$x$是与$p - q$和$p - s$在形式$\langle , \rangle_L$下都正交的向量的倍数。程序包中的函数`Ball`从集合$S$开始，其中只有$A$的一个点。每一轮中，它把一个距$S$的中心最远的$A$中的点加入$S$，然后保留固定这个球的同样两个或三个点。旧球不包含新点，所以半径每轮都增大。因此没有集合$S$会再次出现，方法必然停止。@exr:chad-hundred-centres把它与@alg:chad-centre作比较。

::: check chk:chad-computing
1. 若$c$趋近于$a + b$，@eq:chad-tangent中的$\gamma$会怎样？
2. 当$R = 1$和$\varepsilon = 0.01$时，@alg:chad-centre需要多少步？
3. 设$A$有两个点，令$c_1$为其中一点。$c_2$是中心吗？$c_3$呢？
:::
