---
title: 向量丛
---

定义要求@sec:vbd-pictures具备两个特征：每个点处的向量空间，以及在小开集上的乘积结构，该结构要尊重运算。

::: definition def:vbd-vector-bundle (向量丛)
设$M$是光滑流形，$k \ge 0$是整数。$M$上秩为$k$的光滑**向量丛**是光滑流形$E$，带有光滑满射$\pi \colon E \to M$，使得：

1. 每根纤维$E_p = \pi^{-1}(p)$都是实向量空间，维数为$k$；
2. 每个点$M$都有一个开邻域$U$，存在一个微同胚$\Phi \colon \pi^{-1}(U) \to U \times \mathbb{R}^k$，将每一纤维$E_p$、$p \in U$分别通过线性同构映射到$\{ p \} \times \mathbb{R}^k$。

流形$E$是总空间，$M$是底空间，$\pi$是投影。秩为$1$的丛称为线丛。
:::

::: lean def:vbd-vector-bundle
:::

::: definition def:vbd-trivialization (局部平凡化)
如@def:vbd-vector-bundle中条件2所描述的映射$\Phi$，称为$E$在$U$上的**局部平凡化**。我们记$\Phi(\xi) = (\pi(\xi), \Phi_p(\xi))$表示$\xi \in E_p$，因此$\Phi_p \colon E_p \to \mathbb{R}^k$是线性同构。在$M$整体上的局部平凡化称为全局平凡化。
:::

::: lean def:vbd-trivialization
:::

@fig:vbd-trivialization画出一个线丛在重叠区间上的两个局部平凡化。

::: figure fig:vbd-trivialization {fig=g4-vbd-trivialization width=1.0}
$U_\alpha \cup U_\beta$上的一个线丛，画成一条带状的直线。(a) 在$U_\alpha$上的平凡化$\Phi_\alpha$把$U_\alpha$上的直线变成竖直的，并标出高度$\pm 1$。(b) 在$U_\beta$上的平凡化$\Phi_\beta$用另一套标记做同样的事。(c) 在重叠区域，$\Phi_\alpha$中的高度是$\Phi_\beta$中高度的$g_{\alpha\beta}(p)$倍，因子$g_{\alpha\beta}(p)$随$p$变化。
:::

## 第一个例子

::: example ex:vbd-product (乘积丛)
$M \times \mathbb{R}^k$配上投影$\pi(p, v) = p$构成秩为$k$的丛，并以恒等映射为全局平凡化。@ex:vbd-cylinder的圆柱面$E_0$是$M = S^1$、$k = 1$的情形。
:::

::: example ex:vbd-tangent (切丛和余切丛)
设$M$是一光滑$n$维流形，$(U, \varphi) = (x^i)$是一张光滑坐标图。映射
$$ \Phi \Big( p, \sum_{i=1}^n v^i \frac{\partial}{\partial x^i}\Big|_p \Big) = \big( p, \, (v^1, \dots, v^n) \big) $$ {#eq:vbd-tangent-trivialization}
将$\pi^{-1}(U) \subseteq TM$映到$U \times \mathbb{R}^n$上，且在每个切空间上是线性的。再复合$\varphi \times \mathrm{id}$，它就是$TM$的自然坐标图@eq:tgt-natural-chart，所以是微分同胚。于是由@thm:tgt-tangent-bundle可知$TM$是秩为$n$的向量丛，每张坐标图给出一个局部平凡化。同样，$\sum_i \xi_i \, dx^i|_p$的分量$(\xi_1, \dots, \xi_n)$给出$T^*M$（@def:tgt-cotangent-bundle）的局部平凡化。
:::

莫比乌斯带$E_1$有局部平凡化@eq:vbd-mobius-chart，但它还不是光滑流形。下面用一般构造@prop:vbd-mobius使它成为光滑流形。

## 过渡函数

在不重叠的集合上，两个局部平凡化用两种方式把同一条纤维与$\mathbb{R}^k$作比较。记$\mathrm{GL}(k, \mathbb{R})$为可逆实$k \times k$矩阵构成的群，它是$\mathbb{R}^{k^2}$的一个开集。

::: definition def:vbd-transition (过渡函数)
设$\Phi_\alpha$和$\Phi_\beta$是$E$在$U_\alpha$和$U_\beta$上的局部平凡化。对$p \in U_\alpha \cap U_\beta$，映射$\Phi_{\alpha, p} \circ \Phi_{\beta, p}^{-1}$是$\mathbb{R}^k$的线性同构。其矩阵$g_{\alpha\beta}(p)$定义为
$$ \Phi_\alpha \circ \Phi_\beta^{-1}(p, v) = \big( p, \, g_{\alpha\beta}(p) \, v \big) , \qquad p \in U_\alpha \cap U_\beta , \ v \in \mathbb{R}^k . $$ {#eq:vbd-transition}
映射$g_{\alpha\beta} \colon U_\alpha \cap U_\beta \to \mathrm{GL}(k, \mathbb{R})$是从$\Phi_\beta$到$\Phi_\alpha$的**转移函数**。
:::

::: lean def:vbd-transition
:::

过渡函数是光滑的。其第$p$列的$j$是$\Phi_\alpha \circ \Phi_\beta^{-1}(p, \mathbf{e}_j)$的第二个分量，是$p$的光滑函数。

::: example ex:vbd-tangent-transition (TM的转移函数)
设$(U_\alpha, (x^i))$和$(U_\beta, (\tilde{x}^j))$是坐标图，对应的平凡化为@eq:vbd-tangent-trivialization。由@eq:tgt-change-components可知，坐标图$\tilde{x}$中的分量$v^i$在坐标图$x$中变为$\sum_i (\partial x^j/\partial \tilde{x}^i) \, v^i$。所以$TM$的转移函数$g_{\alpha\beta}(p)$是$\varphi_\alpha \circ \varphi_\beta^{-1}$在$\varphi_\beta(p)$处的雅可比矩阵。由@eq:tgt-covector-change可知，对$T^*M$，它是这个矩阵转置的逆。
:::

对$TS^2$，用球极投影坐标图$\varphi_N$和$\varphi_S$，从$\varphi_N$到$\varphi_S$的转移是反演@eq:smf-inversion的雅可比矩阵。当$\mathbf{u} = \varphi_N(p)$时，它为
$$ g_{SN}(p) = D\Big( \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert^2} \Big) = \frac{1}{\lVert \mathbf{u} \rVert^4} \big( \lVert \mathbf{u} \rVert^2 I - 2 \mathbf{u}\mathbf{u}^{\mathsf T} \big) . $$ {#eq:vbd-ts2-transition}
在赤道$\lVert \mathbf{u} \rVert = 1$上，它是$I - 2\mathbf{u}\mathbf{u}^{\mathsf T}$，即关于与$\mathbf{u}$正交的直线的反射。@sec:vbd-clutching从中读出一个绕数。

## 上循环条件

::: theorem thm:vbd-cocycle (转移函数与余循环条件)
1. 设$(\Phi_\alpha)$是秩为$k$的向量丛在集合$U_\alpha$上的局部平凡化，转移函数为$g_{\alpha\beta}$。则对$p \in U_\alpha$有$g_{\alpha\alpha}(p) = I$，并且
$$ g_{\alpha\beta}(p) \, g_{\beta\gamma}(p) = g_{\alpha\gamma}(p) , \qquad p \in U_\alpha \cap U_\beta \cap U_\gamma . $$ {#eq:vbd-cocycle}
2. 反之，设$(U_\alpha)$是光滑$n$-流形$M$的一个开覆盖，设$g_{\alpha\beta} \colon U_\alpha \cap U_\beta \to \mathrm{GL}(k, \mathbb{R})$是满足$g_{\alpha\alpha} = I$和@eq:vbd-cocycle的光滑映射。则存在一个秩为$k$的向量丛$\pi \colon E \to M$，其在$U_\alpha$上的局部平凡化为$\Phi_\alpha$，过渡函数为映射$g_{\alpha\beta}$。
:::

::: lean thm:vbd-cocycle
:::

规则@eq:vbd-cocycle是**上循环条件**，满足它的族$(g_{\alpha\beta})$称为上循环。取$\gamma = \alpha$可得$g_{\alpha\beta} \, g_{\beta\alpha} = I$，所以$g_{\beta\alpha}(p) = g_{\alpha\beta}(p)^{-1}$。

::: proof
1. $\Phi_\alpha \circ \Phi_\alpha^{-1}$是恒等式，且$(\Phi_\alpha \circ \Phi_\beta^{-1}) \circ (\Phi_\beta \circ \Phi_\gamma^{-1}) = \Phi_\alpha \circ \Phi_\gamma^{-1}$在$U_\alpha \cap U_\beta \cap U_\gamma$上。比较两边的矩阵。

2. 对三元组$(\alpha, p, v)$，其中$p \in U_\alpha$、$v \in \mathbb{R}^k$，令$(\beta, p, w) \sim (\alpha, p, g_{\alpha\beta}(p) w)$。这个关系是自反的，因为$g_{\alpha\alpha} = I$；是对称的，因为$g_{\beta\alpha} = g_{\alpha\beta}^{-1}$；由@eq:vbd-cocycle可知它是传递的。设$E$是类$[\alpha, p, v]$的集合，并令$\pi[\alpha, p, v] = p$。对任一满足$p \in U_\alpha$的$\alpha$，由$[\alpha, p, v] + [\alpha, p, w] = [\alpha, p, v + w]$可知纤维$E_p$是向量空间。这与$\alpha$无关，因为$g_{\alpha\beta}(p)$是线性的。

对每个$\alpha$，以及$M$的每张满足$V \subseteq U_\alpha$的坐标图$(V, \varphi)$，在$\pi^{-1}(V)$上定义$\psi[\alpha, p, v] = (\varphi(p), v)$。我们检验这些到$\mathbb{R}^{n + k}$的映射是否满足@thm:smf-chart-lemma的条件。每个$\psi$都是一一映到开集$\varphi(V) \times \mathbb{R}^k$上的。重叠部分的像为$\varphi(V \cap V') \times \mathbb{R}^k$，它是开集。若另一个这样的映射$\psi'$满足$V' \subseteq U_\beta$，则转移映射是
$$ \psi' \circ \psi^{-1}(\mathbf{x}, v) = \big( \varphi' \circ \varphi^{-1}(\mathbf{x}), \ g_{\beta\alpha}(\varphi^{-1}(\mathbf{x})) \, v \big) , $$
这是光滑的。由于$M$是第二可数的，可数多个这样的$V$覆盖$M$。由于$M$是豪斯多夫空间，$E$中位于同一纤维的两个点落在同一个定义域内，而位于不同纤维的两个点落在不相交集合$V$的原像中。因此$E$是维数为$n + k$的光滑流形。

在这些坐标图中，$\pi$先经过$(\mathbf{x}, v) \mapsto \mathbf{x}$再经过$\varphi^{-1}$，所以是光滑的。映射$\Phi_\alpha[\alpha, p, v] = (p, v)$是$\pi^{-1}(U_\alpha)$到$U_\alpha \times \mathbb{R}^k$的双射，且在纤维上是线性的。在坐标图中它是恒等映射，所以是微分同胚。最后有$\Phi_\alpha \circ \Phi_\beta^{-1}(p, w) = \Phi_\alpha[\beta, p, w] = \Phi_\alpha[\alpha, p, g_{\alpha\beta}(p) w] = (p, g_{\alpha\beta}(p) w)$。
:::

对于$TM$，余循环条件是链式法则：$\varphi_\alpha \circ \varphi_\gamma^{-1}$的雅可比矩阵是$\varphi_\alpha \circ \varphi_\beta^{-1}$和$\varphi_\beta \circ \varphi_\gamma^{-1}$的雅可比矩阵的乘积。我们可以在$TS^2$上数值验证它。除了$\varphi_N$和$\varphi_S$之外，球面还有六个图坐标卡：在坐标$x^i$符号固定的半球上，去掉该坐标。

::: algorithm alg:vbd-cocycle (TS² 的余循环条件)
输入：属于$S^2$的三个图坐标卡$a$、$b$、$c$，每个由一个在$\mathbb{R}^3$的开集上光滑的公式$\varphi$给出，其逆为$\psi$；以及它们公共定义域中的一个点$p$。

1. 对于两个图表，计算$g_{ba}(p) = D\varphi_b(p) \, D\psi_a(\varphi_a(p))$，一个$2 \times 3$矩阵乘以一个$3 \times 2$矩阵。根据链式法则，这是$\varphi_b \circ \psi_a$在$\varphi_a(p)$处的雅可比矩阵。
2. 这样计算$g_{ca}(p)$、$g_{cb}(p)$和$g_{ba}(p)$。

$\lvert g_{ca}(p) - g_{cb}(p) \, g_{ba}(p) \rvert$的最大项，据@thm:vbd-cocycle所述等于$0$。
:::

```go file=examples/G4/bundle/bundle.go region=cocycle
// Chart is a chart of S^2 with the derivatives that the transition functions of TS^2 need. Phi is the chart, given
// by a formula that is smooth on an open set of R^3, and DPhi is the 2 by 3 matrix of its derivative there. Psi is
// the inverse of the chart, and DPsi the 3 by 2 matrix of its derivative, whose columns span the tangent plane.
type Chart struct {
    Name string
    In   func(p Vec3) bool
    Phi  func(p Vec3) Vec2
    Psi  func(u Vec2) Vec3
    DPhi func(p Vec3) [2][3]float64
    DPsi func(u Vec2) [3][2]float64
}

// North is the stereographic chart (x, y)/(1 - z) from the north pole, defined off the north pole.
var North = Chart{
    Name: "N",
    In:   func(p Vec3) bool { return p[2] < 1-1e-9 },
    Phi:  func(p Vec3) Vec2 { return Vec2{p[0] / (1 - p[2]), p[1] / (1 - p[2])} },
    Psi: func(u Vec2) Vec3 {
        s := u[0]*u[0] + u[1]*u[1]
        return Vec3{2 * u[0] / (s + 1), 2 * u[1] / (s + 1), (s - 1) / (s + 1)}
    },
    DPhi: func(p Vec3) [2][3]float64 {
        d := 1 - p[2]
        return [2][3]float64{{1 / d, 0, p[0] / (d * d)}, {0, 1 / d, p[1] / (d * d)}}
    },
    DPsi: func(u Vec2) [3][2]float64 { return stereoInvD(u, 1) },
}

// South is the stereographic chart (x, y)/(1 + z) from the south pole, defined off the south pole.
var South = Chart{
    Name: "S",
    In:   func(p Vec3) bool { return p[2] > -1+1e-9 },
    Phi:  func(p Vec3) Vec2 { return Vec2{p[0] / (1 + p[2]), p[1] / (1 + p[2])} },
    Psi: func(u Vec2) Vec3 {
        s := u[0]*u[0] + u[1]*u[1]
        return Vec3{2 * u[0] / (s + 1), 2 * u[1] / (s + 1), (1 - s) / (s + 1)}
    },
    DPhi: func(p Vec3) [2][3]float64 {
        d := 1 + p[2]
        return [2][3]float64{{1 / d, 0, -p[0] / (d * d)}, {0, 1 / d, -p[1] / (d * d)}}
    },
    DPsi: func(u Vec2) [3][2]float64 { return stereoInvD(u, -1) },
}

// stereoInvD is the derivative of u -> (2u, e(|u|^2 - 1))/(|u|^2 + 1), the inverse of North for e = 1 and of
// South for e = -1.
func stereoInvD(u Vec2, e float64) [3][2]float64 {
    s := u[0]*u[0] + u[1]*u[1]
    q := (s + 1) * (s + 1)
    var d [3][2]float64
    for j := 0; j < 2; j++ {
        for i := 0; i < 2; i++ {
            d[i][j] = -4 * u[i] * u[j] / q
        }
        d[j][j] += 2 / (s + 1)
        d[2][j] = e * 4 * u[j] / q
    }
    return d
}

// Graph returns the graph chart of the hemisphere where the coordinate i has the sign s (1 or -1): it drops the
// coordinate i, and its inverse puts back s*sqrt(1 - |u|^2) in that place.
func Graph(i int, s float64) Chart {
    keep := [2]int{(i + 1) % 3, (i + 2) % 3}
    if keep[0] > keep[1] {
        keep[0], keep[1] = keep[1], keep[0]
    }
    var dphi [2][3]float64
    dphi[0][keep[0]], dphi[1][keep[1]] = 1, 1
    name := []string{"x", "y", "z"}[i] + map[bool]string{true: "+", false: "-"}[s > 0]
    return Chart{
        Name: name,
        In:   func(p Vec3) bool { return s*p[i] > 1e-9 },
        Phi:  func(p Vec3) Vec2 { return Vec2{p[keep[0]], p[keep[1]]} },
        Psi: func(u Vec2) Vec3 {
            var p Vec3
            p[keep[0]], p[keep[1]] = u[0], u[1]
            p[i] = s * math.Sqrt(1-u[0]*u[0]-u[1]*u[1])
            return p
        },
        DPhi: func(Vec3) [2][3]float64 { return dphi },
        DPsi: func(u Vec2) [3][2]float64 {
            var d [3][2]float64
            d[keep[0]][0], d[keep[1]][1] = 1, 1
            r := math.Sqrt(1 - u[0]*u[0] - u[1]*u[1])
            d[i][0], d[i][1] = -s*u[0]/r, -s*u[1]/r
            return d
        },
    }
}

// Transition returns the transition function g_ba(p) of TS^2 at a point p of the overlap of the charts a and b:
// the Jacobian matrix of Phi_b o Psi_a at Phi_a(p), as the product DPhi_b(p) DPsi_a(Phi_a(p)) by the chain rule.
// It sends the components of a tangent vector in the chart a to its components in the chart b.
func Transition(a, b Chart, p Vec3) Mat2 {
    db, da := b.DPhi(p), a.DPsi(a.Phi(p))
    var g Mat2
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            for k := 0; k < 3; k++ {
                g[i][j] += db[i][k] * da[k][j]
            }
        }
    }
    return g
}

// Mul returns the product AB.
func Mul(A, B Mat2) Mat2 {
    var C Mat2
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            C[i][j] = A[i][0]*B[0][j] + A[i][1]*B[1][j]
        }
    }
    return C
}

// CocycleDefect returns the largest entry of |g_ca(p) - g_cb(p) g_ba(p)| at a point p of the three charts, which
// the cocycle condition says is 0.
func CocycleDefect(a, b, c Chart, p Vec3) float64 {
    lhs, rhs := Transition(a, c, p), Mul(Transition(b, c, p), Transition(a, b, p))
    d := 0.0
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            d = math.Max(d, math.Abs(lhs[i][j]-rhs[i][j]))
        }
    }
    return d
}

// InversionJacobian is the closed form of the transition from North to South, the Jacobian of u -> u/|u|^2:
// (|u|^2 I - 2 u u^T)/|u|^4.
func InversionJacobian(u Vec2) Mat2 {
    s := u[0]*u[0] + u[1]*u[1]
    var g Mat2
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            g[i][j] = -2 * u[i] * u[j] / (s * s)
        }
        g[i][i] += 1 / s
    }
    return g
}
```

测试`TestCocycle`在每个图表三重重叠区域$x^+, y^+, z^+$、$x^-, y^+, z^-$与$z^-, x^+, y^-$、以及$\varphi_N, \varphi_S$与$x^+$上随机取样$1000$个点。最大缺陷约为$4 \times 10^{-14}$、$6 \times 10^{-14}$、$5 \times 10^{-14}$和$5 \times 10^{-15}$，属于舍入误差。乘积按错误顺序相乘，即$g_{ba} \, g_{cb}$，在测试点处偏离$g_{ca}$超过$10^{-3}$。测试`TestStereographicTransition`将$g_{SN}$与闭式解@eq:vbd-ts2-transition进行比对。

## 束映射

::: definition def:vbd-bundle-map (束同态)
设$\pi \colon E \to M$和$\pi' \colon E' \to M'$为向量丛。一个**丛同态**是关于光滑映射$f \colon M \to M'$的光滑映射$F \colon E \to E'$，满足$\pi' \circ F = f \circ \pi$，且在每一纤维上作为映射$E_p \to E'_{f(p)}$是线性的。当$M' = M$和$f = \mathrm{id}$时，它是一个关于$M$的丛同态。丛同构是关于$M$的丛同态，其逆也是丛同态。同构的丛写作$E \cong E'$。
:::

::: lean def:vbd-bundle-map
:::

在$U$上的局部平凡化中，覆盖$M$的丛同态的形式为$(p, v) \mapsto (p, A(p) v)$，其中$A$是从$U$到$k' \times k$矩阵的光滑映射。

::: lemma lem:vbd-fibrewise-iso (纤维上的同构) {lean="none: this library has not stated it yet"}
若一个覆盖$M$的丛同态$F \colon E \to E'$在每个纤维上都是线性同构，则它是一个丛同构。
:::

::: proof
$F$是一个双射，且在其每一纤维上逆映射是线性的。在每个点附近，选择$E$的一个局部平凡化$\Phi$和$E'$的一个局部平凡化$\Phi'$，覆盖同一个集合$U$。则$\Phi' \circ F \circ \Phi^{-1}(p, v) = (p, A(p) v)$与$A(p)$可逆，且$\Phi \circ F^{-1} \circ \Phi'^{-1}(p, w) = (p, A(p)^{-1} w)$成立。矩阵$A(p)^{-1}$的元素由克莱姆法则可知是光滑的，因此$F^{-1}$是光滑的。
:::

同一个覆盖上的两个余循环在 $\lambda_\alpha \colon U_\alpha \to \mathrm{GL}(k, \mathbb{R})$ 为光滑映射且满足$g'_{\alpha\beta} = \lambda_\alpha \, g_{\alpha\beta} \, \lambda_\beta^{-1}$时给出同构的丛：这些映射$[\alpha, p, v] \mapsto [\alpha, p, \lambda_\alpha(p) v]$可以拼合成一个同构。一个带有平凡化$\Phi_\alpha$的丛$E$，通过$\xi \mapsto [\alpha, \pi(\xi), \Phi_{\alpha, \pi(\xi)}(\xi)]$同构于由它的转移函数@thm:vbd-cocycle构造出的丛。因此该丛在同构意义下是唯一的。

::: proposition prop:vbd-mobius (莫比乌斯束) {lean="none: this library has not stated it yet"}
用$U_1 = S^1 \setminus \{ (1, 0) \}$和$U_2 = S^1 \setminus \{ (-1, 0) \}$覆盖$S^1$。它们的重叠部分是圆的开上半部分$A$和开下半部分$B$的并集。设
$$ g_{12} = 1 \ \text{on } A , \qquad g_{12} = -1 \ \text{on } B , $$ {#eq:vbd-mobius-cocycle}
其中$g_{21} = g_{12}^{-1} = g_{12}$和$g_{11} = g_{22} = 1$。这是一个余循环，对应的丛是莫比乌斯带$E_1$：对$t_0 = 0$和$t_0 = -\pi$，映射@eq:vbd-mobius-chart分别是以此过渡函数为转移函数的局部平凡化。常数余循环$1$给出柱面$E_0$。这两个丛不同构。
:::

::: proof
只有两个集合时，每组三下标中必有一个重复，于是@eq:vbd-cocycle化为$g_{12} g_{21} = 1$，这成立。设$\Phi_1$和$\Phi_2$分别是$t_0 = 0$和$t_0 = -\pi$对应的映射@eq:vbd-mobius-chart，定义在$U_1$和$U_2$上。位于$A$上方的点$[t, v]$有一个角度$t \in (0, \pi)$，它同时落在区间$(0, 2\pi)$和$(-\pi, \pi)$中，所以$\Phi_1$和$\Phi_2$都给出高度$v$，且$g_{12} = 1$。位于$B$上方的点，其角度为$t \in (\pi, 2\pi)$，由$\Phi_1$给出。对$\Phi_2$，必须把它写成$[t - 2\pi, -v]$，其中$t - 2\pi \in (-\pi, 0)$。所以$\Phi_1 \circ \Phi_2^{-1}(p, w) = (p, -w)$，且$g_{12} = -1$。我们通过映射$[t, v]$↦$[i, p, \Phi_{i, p}[t, v]]$（$p \in U_i$），给$E_1$赋予（@thm:vbd-cocycle）标架丛的光滑结构。在$U_1$和$U_2$上的平凡化$(p, v) \mapsto (p, v)$的转移函数为$1$，所以常值上闭链给出$E_0$。如果存在同构$E_0 \to E_1$，它会把截面$(p, 1)$映成$E_1$的一个处处非零的截面，而@ex:vbd-mobius-section排除了这一点。
:::

@fig:vbd-mobius-cocycle展示了粘合过程：两条带状物，分别覆盖每条弧，在$A$上直接粘合，在$B$上翻转后粘合。

::: figure fig:vbd-mobius-cocycle {fig=g4-vbd-mobius-cocycle width=1.0}
由余循环@eq:vbd-mobius-cocycle得到的莫比乌斯带。（a）条带$U_1 \times \mathbb{R}$和$U_2 \times \mathbb{R}$作为两个矩形，分别覆盖角度区间$(0, 2\pi)$和$(-\pi, \pi)$的弧。在上半部分$A$，高度一致。在下半部分$B$，一个条带的高度$v$与另一个条带的高度$-v$相粘合。（b）由此得到的带状结构，标有（a）中所示的高度。
:::

::: check chk:vbd-definition
1. 设$\Phi_\alpha$和$\Phi_\beta$是定义在$U$上的线丛的平凡化，且每个纤维中具有$\Phi_\beta = 2\Phi_\alpha$。$g_{\alpha\beta}$是什么？
2. 求@eq:vbd-ts2-transition的$g_{SN}$在$\mathbf{u} = (2, 0)$处的值，并验证其行列式为$-1/\lVert \mathbf{u} \rVert^4$。
3. 在@prop:vbd-mobius的覆盖上，令$A$上的$g_{12} = -1$和$B$上的$g_{12} = 1$。这是哪个丛？
:::
