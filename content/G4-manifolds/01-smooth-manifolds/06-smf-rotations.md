---
title: 旋转群
---

空间的旋转构成群$SO(3)$，由满足$A^{\mathsf T} A = I$和$\det A = 1$的$3 \times 3$矩阵$A$组成。每个这样的$A$都是正交矩阵，旋转的乘积和逆仍是旋转（@prop:orth-matrix-group）。给$SO(3)$赋予$\mathbb{R}^9$的子空间拓扑。它是豪斯多夫、第二可数的，也是紧致的：它是连续函数的零点集，所以闭；每列都是单位向量，所以有界。本节来找它的坐标图。先说明每个旋转如何由轴和角描述。

## 轴与角度

对向量$\mathbf{w} = (w^1, w^2, w^3)$，定义
$$ \hat{\mathbf{w}} = \begin{pmatrix} 0 & -w^3 & w^2 \\ w^3 & 0 & -w^1 \\ -w^2 & w^1 & 0 \end{pmatrix} , \qquad \hat{\mathbf{w}} \mathbf{v} = \mathbf{w} \times \mathbf{v} . $$
每个$3 \times 3$反对称矩阵都可唯一写成$\hat{\mathbf{w}}$，其中$\mathbf{w}$唯一。设$\mathbf{n}$是单位向量，$\theta$是角。令$K = \hat{\mathbf{n}}$，并定义
$$ R(\mathbf{n}, \theta) = I + \sin\theta \, K + (1 - \cos\theta) \, K^2 . $$ {#eq:smf-rodrigues}
这是罗德里格斯公式。验证$R(\mathbf{n}, \theta)$绕$\mathbf{n}$转$\theta$角。因为$K\mathbf{n} = \mathbf{n} \times \mathbf{n} = \mathbf{0}$，它固定$\mathbf{n}$。对单位向量$\mathbf{a} \perp \mathbf{n}$，令$\mathbf{b} = \mathbf{n} \times \mathbf{a}$。那么$K\mathbf{a} = \mathbf{b}$，$K^2\mathbf{a} = \mathbf{n} \times \mathbf{b} = -\mathbf{a}$，所以$R(\mathbf{n}, \theta)\mathbf{a} = \cos\theta \, \mathbf{a} + \sin\theta \, \mathbf{b}$。同理可得$R(\mathbf{n}, \theta)\mathbf{b} = -\sin\theta \, \mathbf{a} + \cos\theta \, \mathbf{b}$。在正交规范基$\mathbf{a}, \mathbf{b}, \mathbf{n}$下，矩阵是$\mathbf{a}$和$\mathbf{b}$所在平面上的$\theta$角旋转，第三轴不动。所以$R(\mathbf{n}, \theta) \in SO(3)$，它的迹是$1 + 2\cos\theta$。

::: lemma lem:smf-axis (每一次旋转都有一个轴) {lean="none: this library has not stated it yet"}
每个$A \in SO(3)$都等于$R(\mathbf{n}, \theta)$，其中$\mathbf{n}$是单位向量，$\theta \in [0, \pi]$是角。角由$\operatorname{tr} A = 1 + 2\cos\theta$确定。若$0 < \theta < \pi$，轴$\mathbf{n}$由$A - A^{\mathsf T} = 2\sin\theta \, \hat{\mathbf{n}}$确定。若$\theta = \pi$，它除符号外由$A = 2\mathbf{n}\mathbf{n}^{\mathsf T} - I$确定。若$\theta = 0$，则对每个$\mathbf{n}$都有$A = I$。
:::

::: proof
首先，$1$是$A$的一个特征值。事实上，根据行列式的规则，
$$ \det(A - I) = \det(A - A A^{\mathsf T}) = \det A \, \det(I - A^{\mathsf T}) = \det(I - A) = -\det(A - I) , $$
因为$I - A$是$3 \times 3$。所以$\det(A - I) = 0$。设$\mathbf{n}$是单位向量，满足$A\mathbf{n} = \mathbf{n}$。那么$A$把平面$\mathbf{n}^\perp$映到自身，因为保持内积。在平面的一组正交规范基$\mathbf{a}, \mathbf{b} = \mathbf{n} \times \mathbf{a}$下，它的矩阵是正交矩阵，行列式为$\det A = 1$。所以它是把平面旋转某个角$\theta \in (-\pi, \pi]$的矩阵。若$\theta < 0$，就把$\mathbf{n}$换成$-\mathbf{n}$，把$\mathbf{b}$换成$-\mathbf{b}$，这样$\theta$变为$-\theta$。现在$A$和$R(\mathbf{n}, \theta)$在基$\mathbf{a}, \mathbf{b}, \mathbf{n}$上一致，所以它们相等。

迹给出$\cos\theta$，所以$\theta \in [0, \pi]$。由@eq:smf-rodrigues，$A - A^{\mathsf T} = 2\sin\theta \, K$，因为$K$是反对称的，$K^2$是对称的。若$\theta = \pi$，则$A = I + 2K^2$，$K^2 = \mathbf{n}\mathbf{n}^{\mathsf T} - I$，因为$K^2\mathbf{v} = \mathbf{n} \times (\mathbf{n} \times \mathbf{v}) = (\mathbf{n} \cdot \mathbf{v})\mathbf{n} - \mathbf{v}$。矩阵$\mathbf{n}\mathbf{n}^{\mathsf T}$在$\mathbf{n}$上至多相差一个符号。
:::

## 半径为$\pi$的球

::: proposition prop:smf-so3-ball (旋转群是一个球体) {lean="none: this library has not stated it yet"}
设$\bar B$是$\mathbb{R}^3$中半径为$\pi$的闭球，并定义$F \colon \bar B \to SO(3)$：当$F(\mathbf{v}) = R(\mathbf{v}/\lVert \mathbf{v} \rVert, \lVert \mathbf{v} \rVert)$，且$F(\mathbf{0}) = I$。

1. $F$连续且满射，且当$\mathbf{v} \ne \mathbf{w}$时$F(\mathbf{v}) = F(\mathbf{w})$恰好成立当且仅当$\lVert \mathbf{v} \rVert = \pi$和$\mathbf{w} = -\mathbf{v}$。
2. $F$诱导商空间$\bar B/{\sim}$到$SO(3)$的同胚，它把边界球面上每一点与它的对径点粘合。
3. $\bar B/{\sim}$与$\mathbb{R}P^3$是同胚的。所以$SO(3)$与$\mathbb{R}P^3$是同胚的。
:::

::: proof
1. 令$\mathbf{v} = \theta\mathbf{n}$，@eq:smf-rodrigues就写成
$$ F(\mathbf{v}) = I + \frac{\sin \lVert \mathbf{v} \rVert}{\lVert \mathbf{v} \rVert} \, \hat{\mathbf{v}} + \frac{1 - \cos \lVert \mathbf{v} \rVert}{\lVert \mathbf{v} \rVert^2} \, \hat{\mathbf{v}}^2 . $$
两个系数延拓到$\mathbf{v} = \mathbf{0}$处的连续函数，取值分别为$1$和$1/2$。因此$F$是连续的。它由@lem:smf-axis可知是满射的。若$F(\mathbf{v}) = F(\mathbf{w})$，则迹给出$\lVert \mathbf{v} \rVert = \lVert \mathbf{w} \rVert$。当这个公共长度属于$(0, \pi)$时，斜部分给出$\mathbf{v}/\lVert \mathbf{v} \rVert = \mathbf{w}/\lVert \mathbf{w} \rVert$，所以$\mathbf{v} = \mathbf{w}$。当它为$\pi$时，轴在符号上一致。且$R(\mathbf{n}, \pi) = 2\mathbf{n}\mathbf{n}^{\mathsf T} - I = R(-\mathbf{n}, \pi)$。

2. 由第1部分可知，$F$在$\sim$的等价类上为常数，因此它给出了从$\bar B/{\sim}$到$SO(3)$的连续双射。商空间是紧致的，因为它是$\bar B$的像，而$SO(3)$是豪斯多夫空间。由G1可知，从紧致空间到豪斯多夫空间的连续双射是同胚。

3. 设$G(\mathbf{v}) = \big( \sin(\lVert \mathbf{v} \rVert/2) \, \mathbf{v}/\lVert \mathbf{v} \rVert, \ \cos(\lVert \mathbf{v} \rVert/2) \big)$，其中$G(\mathbf{0}) = (0, 0, 0, 1)$。它是$\bar B$到闭上半球$\{ \mathbf{x} \in S^3 : x^4 \ge 0 \}$的同胚，其逆映射为$\mathbf{x} \mapsto 2\arccos(x^4) \, (x^1, x^2, x^3)/\lVert (x^1, x^2, x^3) \rVert$，且$(0, 0, 0, 1) \mapsto \mathbf{0}$。对于$\lVert \mathbf{v} \rVert = \pi$，它给出$G(-\mathbf{v}) = -G(\mathbf{v})$，这是赤道$x^4 = 0$上的一个点。每条通过$0$的直线在$\mathbb{R}^4$中与闭上半球相交于一点，或相交于赤道上的两个对径点。因此，$\mathbb{R}P^3$是将赤道上的对径点粘合后的闭上半球，如同$\mathbb{R}P^2$在@sec:smf-four-examples中的情形。通过$G$，这即是$\bar B/{\sim}$。
:::

@fig:smf-so3-ball展示了这个球。在旋转角小于$\pi$的附近，开球是一个良好的坐标图。在旋转角为$\pi$的附近，一个小邻域是两个半球，位于直径的两端，通过它们的平面上的面沿球心粘合在一起。因此，该区域没有坐标图，我们需要其他坐标图。

::: figure fig:smf-so3-ball {fig=g4-smf-so3-ball width=0.55}
旋转群是半径为$\pi$的闭球。中心是单位元$I$。点$R_1$表示绕竖直轴旋转$\pi/2$，点$R_2$表示绕指向读者的轴旋转$2\pi/3$。虚线直径的两个端点相差一个旋转$R_3$，即绕第一个坐标轴旋转$\pi$。
:::

## Cayley 图卡组

一个旋转$A$的角度为$\pi$，当且仅当$-1$是特征值，即当$\det(I + A) = 0$成立。设$V = \{ A \in SO(3) : \det(I + A) \ne 0 \}$，表示角度小于$\pi$的所有旋转构成的开集。

::: proposition prop:smf-cayley (Cayley 图卡) {lean="none: this library has not stated it yet"}
映射$c(A) = \mathbf{w}$，其中$\hat{\mathbf{w}} = (I - A)(I + A)^{-1}$，是$V$到$\mathbb{R}^3$的同胚，其反函数为$\mathbf{w} \mapsto (I - \hat{\mathbf{w}})(I + \hat{\mathbf{w}})^{-1}$。对于关于$\mathbf{n}$的$\theta < \pi$旋转，
$$ c\big( R(\mathbf{n}, \theta) \big) = -\tan(\theta/2) \, \mathbf{n} . $$ {#eq:smf-cayley}
:::

::: proof
设$A \in V$和$S = (I - A)(I + A)^{-1}$。矩阵$I - A$和$(I + A)^{-1}$可交换，因为$I \pm A$可交换。由$A^{\mathsf T} = A^{-1}$，
$$ S^{\mathsf T} = (I + A^{-1})^{-1}(I - A^{-1}) = (I + A)^{-1} A \, A^{-1}(A - I) = -(I + A)^{-1}(I - A) = -S , $$
所以$S$是反对称的且$c(A)$有定义。反之，设$S$是反对称的。若$(I + S)\mathbf{x} = \mathbf{0}$，则$\mathbf{x} \cdot \mathbf{x} = -\mathbf{x} \cdot S\mathbf{x} = 0$，因此$I + S$可逆。设$A = (I - S)(I + S)^{-1}$。因因子可交换且$S^{\mathsf T} = -S$，
$$ A^{\mathsf T} A = (I - S)^{-1}(I + S)(I - S)(I + S)^{-1} = I , \qquad \det A = \frac{\det(I - S)}{\det(I + S)} = \frac{\det (I + S)^{\mathsf T}}{\det(I + S)} = 1 . $$
也$I + A = 2(I + S)^{-1}$是可逆的，所以$A \in V$。方程$A(I + S) = I - S$等价于$S(I + A) = I - A$。因此这两个映射互为逆映射。两者都是连续的，其各个分量都是分子为多项式的有理函数，分母不为$0$。

对于@eq:smf-cayley，使用$\mathbf{a}, \mathbf{b}, \mathbf{n}$作为计算的基，出现在@eq:smf-rodrigues之后。$A$固定了$\mathbf{n}$，因此$S\mathbf{n} = \mathbf{0}$。在$\mathbf{a}$与$\mathbf{b}$所张成的平面上，经由$\mathbf{a} \mapsto 1$和$\mathbf{b} \mapsto i$与$\mathbb{C}$等同，$A$是乘以$e^{i\theta}$，而$K = \hat{\mathbf{n}}$是乘以$i$。所以$S$是乘以
$$ \frac{1 - e^{i\theta}}{1 + e^{i\theta}} = \frac{e^{-i\theta/2} - e^{i\theta/2}}{e^{-i\theta/2} + e^{i\theta/2}} = -i\tan(\theta/2) , $$
也就是说，$S = -\tan(\theta/2) \, K$。
:::

图表将半径为$\pi$的开球映射到整个$\mathbb{R}^3$。沿每条射线，它将长度$\theta$映射到$\tan(\theta/2)$，仅符号不同：角度为$3$的旋转对应距离$\tan 1.5 \approx 14.10$，角度为$3.14$的旋转对应约$1256$。角度为$\pi$的旋转已映射到无穷远。

为覆盖全部$SO(3)$，我们将图表按群移动。对于$B \in SO(3)$，令$V_B = \{ A : B^{\mathsf T} A \in V \}$和$c_B(A) = c(B^{\mathsf T} A)$。

::: theorem thm:smf-so3 (旋转群是一个光滑流形) {lean="none: Mathlib has no smooth manifold structure on the rotation group"}
兰兰的$(V_B, c_B)$、$B \in SO(3)$的卡利图表构成一个光滑的图册$SO(3)$。具有$B = I$和$B = R(\mathbf{e}_i, \pi)$的四个图表$i = 1, 2, 3$已经覆盖了$SO(3)$。因此，$SO(3)$是一个维度为$3$的紧致光滑流形。
:::

::: proof
集合$V_B$是开集，因为它是连续函数$\det(I + B^{\mathsf T} A)$不$0$的区域。映射$A \mapsto B^{\mathsf T} A$是$SO(3)$上的同胚，将$V_B$映射到$V$，因此$c_B$是$V_B$到$\mathbb{R}^3$的同胚。过渡映射
$$ c_{B'} \circ c_B^{-1}(\mathbf{w}) = c\big( B'^{\mathsf T} B \, c^{-1}(\mathbf{w}) \big) $$
由$\mathbf{w}$的多项式作为元素的矩阵的乘积、和与逆构成，其行列式在其定义域上不是$0$，因此它是光滑的。

设 $A \in SO(3)$。若其角度小于 $\pi$，则 $A \in V_I$。否则 $A = 2\mathbf{n}\mathbf{n}^{\mathsf T} - I$ 由 @lem:smf-axis得出。选择 $i$ 与 $n^i \ne 0$，并令 $B = R(\mathbf{e}_i, \pi) = 2\mathbf{e}_i\mathbf{e}_i^{\mathsf T} - I$。然后
$$ \operatorname{tr}(B^{\mathsf T} A) = \operatorname{tr}\big( 4 (\mathbf{e}_i \cdot \mathbf{n}) \, \mathbf{e}_i\mathbf{n}^{\mathsf T} - 2\mathbf{e}_i\mathbf{e}_i^{\mathsf T} - 2\mathbf{n}\mathbf{n}^{\mathsf T} + I \big) = 4(n^i)^2 - 1 > -1 , $$
所以$B^{\mathsf T} A$的角小于$\pi$，且$A \in V_B$。
:::

## 计算旋转

包`examples/G4/atlas`将这些公式转化为代码。轴和角度来自$A$的迹及其斜部分，除了在角度$\pi$附近，此时斜部分接近$0$，而矩阵$A + I = 2\mathbf{n}\mathbf{n}^{\mathsf T}$提供轴的信息。

::: algorithm alg:smf-axis-angle (旋转的轴和角度)
一个旋转 $A \in SO(3)$。

1. 集合$\theta = \arccos\big( (\operatorname{tr} A - 1)/2 \big)$，其参数截断至$[-1, 1]$。若$\theta$在四舍五入后等于$0$，则返回$\mathbf{0}$。
2. 如果$\theta$远离$\pi$，设$\mathbf{w}$为斜对部分$(A - A^{\mathsf T})/2$的向量，并定义$\mathbf{n} = \mathbf{w}/\sin\theta$。
3. 否则，设$\mathbf{n}$为$A + I$的最长列，并将其归一化。若$\mathbf{n}$的第一个非零项为负，则将其替换为$-\mathbf{n}$，以选择两个粘连点中的一个。
4. 返回半径为$\pi$的球的点$\theta\mathbf{n}$。
:::

```go file=examples/G4/atlas/rotation.go region=axisangle
// Identity returns the 3 by 3 identity matrix.
func Identity() Mat3 { return Mat3{{1, 0, 0}, {0, 1, 0}, {0, 0, 1}} }

// Hat returns the skew-symmetric matrix K of the vector w, with K v = w x v.
func Hat(w Vec3) Mat3 {
    return Mat3{{0, -w[2], w[1]}, {w[2], 0, -w[0]}, {-w[1], w[0], 0}}
}

// Vee returns the vector w of a skew-symmetric matrix K = Hat(w), from the part K - K^T of any matrix K.
func Vee(k Mat3) Vec3 {
    return Vec3{(k[2][1] - k[1][2]) / 2, (k[0][2] - k[2][0]) / 2, (k[1][0] - k[0][1]) / 2}
}

// Mul returns the product a b.
func Mul(a, b Mat3) (c Mat3) {
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            for k := 0; k < 3; k++ {
                c[i][j] += a[i][k] * b[k][j]
            }
        }
    }
    return c
}

// Add returns a + s b.
func Add(a Mat3, s float64, b Mat3) (c Mat3) {
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            c[i][j] = a[i][j] + s*b[i][j]
        }
    }
    return c
}

// Rotation returns the rotation by the angle theta about the unit vector n, by the formula of Rodrigues
// R = I + sin(theta) K + (1 - cos(theta)) K^2 with K = Hat(n).
func Rotation(n Vec3, theta float64) Mat3 {
    k := Hat(n)
    return Add(Add(Identity(), math.Sin(theta), k), 1-math.Cos(theta), Mul(k, k))
}

// Ball returns the point theta n of the closed ball of radius pi for a rotation R of SO(3): the angle theta in
// [0, pi] from the trace, and the axis n from the skew part of R, or from R + I when theta = pi. At theta = pi the two
// points pi n and -pi n give the same rotation; Ball returns the one whose first nonzero entry is positive.
func Ball(r Mat3) Vec3 {
    c := (r[0][0] + r[1][1] + r[2][2] - 1) / 2
    c = math.Max(-1, math.Min(1, c))
    theta := math.Acos(c)
    if theta < 1e-12 {
        return Vec3{}
    }
    var n Vec3
    if math.Pi-theta > 1e-6 {
        w := Vee(r)
        s := math.Sin(theta)
        n = Vec3{w[0] / s, w[1] / s, w[2] / s}
    } else {
        // R + I = 2 n n^T at the angle pi: take the column of largest length.
        best := -1.0
        for j := 0; j < 3; j++ {
            col := Vec3{r[0][j], r[1][j], r[2][j]}
            col[j]++
            if l := math.Sqrt(col[0]*col[0] + col[1]*col[1] + col[2]*col[2]); l > best {
                best = l
                n = Vec3{col[0] / l, col[1] / l, col[2] / l}
            }
        }
        n = canonical(n)
    }
    l := math.Sqrt(n[0]*n[0] + n[1]*n[1] + n[2]*n[2])
    return Vec3{theta * n[0] / l, theta * n[1] / l, theta * n[2] / l}
}

// canonical returns n or -n, whichever has its first entry that is not zero positive.
func canonical(n Vec3) Vec3 {
    for _, x := range n {
        if math.Abs(x) > 1e-12 {
            if x < 0 {
                return Vec3{-n[0], -n[1], -n[2]}
            }
            return n
        }
    }
    return n
}

// FromBall returns the rotation of the point v of the ball of radius pi: the angle |v| about the axis v/|v|.
func FromBall(v Vec3) Mat3 {
    t := math.Sqrt(v[0]*v[0] + v[1]*v[1] + v[2]*v[2])
    if t == 0 {
        return Identity()
    }
    return Rotation(Vec3{v[0] / t, v[1] / t, v[2] / t}, t)
}
```

测验检查$F$在球体内随机点上能逆向恢复算法，且在角度$\pi$时，两个点$\pm\pi\mathbf{n}$可得到矩阵$2\mathbf{n}\mathbf{n}^{\mathsf T} - I$。卡利表及其逆是一些额外的几行。测验检查@eq:smf-cayley在$1000$次随机旋转下的表现。例如，绕$z$轴旋转$\pi/2$的卡利向量为$(0, 0, -1)$。

```go file=examples/G4/atlas/rotation.go region=cayley
// Inverse returns the inverse of a, by the adjugate, and its determinant.
func Inverse(a Mat3) (Mat3, float64) {
    var adj Mat3
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            i1, i2 := (j+1)%3, (j+2)%3
            j1, j2 := (i+1)%3, (i+2)%3
            adj[i][j] = a[i1][j1]*a[i2][j2] - a[i1][j2]*a[i2][j1]
        }
    }
    det := a[0][0]*adj[0][0] + a[0][1]*adj[1][0] + a[0][2]*adj[2][0]
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            adj[i][j] /= det
        }
    }
    return adj, det
}

// Cayley returns the Cayley chart of a rotation A of angle less than pi: the vector of the skew-symmetric matrix
// (I - A)(I + A)^{-1}. It equals -tan(theta/2) n for the rotation by theta about n.
func Cayley(a Mat3) Vec3 {
    inv, _ := Inverse(Add(Identity(), 1, a))
    return Vee(Mul(Add(Identity(), -1, a), inv))
}

// CayleyInv returns the rotation (I - S)(I + S)^{-1} of the skew-symmetric matrix S = Hat(w), the inverse of the
// Cayley chart. It is defined for every w in R^3.
func CayleyInv(w Vec3) Mat3 {
    s := Hat(w)
    inv, _ := Inverse(Add(Identity(), 1, s))
    return Mul(Add(Identity(), -1, s), inv)
}

// Dist returns the largest entry of |a - b|.
func Dist(a, b Mat3) float64 {
    d := 0.0
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            d = math.Max(d, math.Abs(a[i][j]-b[i][j]))
        }
    }
    return d
}
```

::: check chk:smf-rotations
1. 求旋转的角度和轴线 $A = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}$。
2. 半径为$\pi$的球上，哪个点是旋转$\mathrm{diag}(-1, -1, 1)$？
3. 求绕$x$轴旋转$\pi/2$的凯莱向量。
:::
