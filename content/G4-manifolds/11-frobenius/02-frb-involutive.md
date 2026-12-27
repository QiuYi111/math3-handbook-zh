---
title: 对合分布
---

水平面的标架是$\partial/\partial x$、$\partial/\partial y$，这两个场的李括号是$0$。平面$\ker(dz - y \, dx)$有@eq:frb-contact-frame的标架$X$、$Y$。由@eq:vff-bracket-coordinates，$[X, Y] = DY \, X - DX \, Y = -\partial/\partial z$，因为$Y$是常数，而$X$沿$Y$增加$\partial/\partial z$。李括号指向平面之外。本节表明，这就是障碍所在。

## 积分流形

::: definition def:frb-integral-manifold (积分流形)
设$\mathcal{D}$是定义在$M$上的分布。$\mathcal{D}$的一个**积分流形**是浸入子流形$S \subseteq M$（@def:sie-immersed-submanifold），在每个$p \in S$处满足$T_pS = \mathcal{D}_p$。
:::

::: lean def:frb-integral-manifold
:::

这里$T_pS$是$S$的切空间在包含映射的微分下的像。平面$z = c$是$\ker dz$的积分流形，以$0$为中心的球面是这些平面$p^\perp$的积分流形。对于直线的场，局部标架的积分曲线的像就是积分流形。

::: definition def:frb-integrable (可积分布)
一个分布$\mathcal{D}$在$M$上称为**可积分布**，当$M$中的每个点都位于$\mathcal{D}$的一个积分流形中。
:::

::: lean def:frb-integrable
:::

::: definition def:frb-involutive (对合分布)
分布$\mathcal{D}$在$M$上是**对合的**，如果对每个开集$U$，以及任意两个在$U$上属于$\mathcal{D}$的向量场$X$、$Y$，都有括号$[X, Y]$在$U$上属于$\mathcal{D}$。
:::

::: lean def:frb-involutive
:::

只需在每一点附近检验一个局部标架$X_1, \dots, X_k$即可。邻域$\mathcal{D}$中的每个场在该点附近都是$\sum_i f^i X_i$。由@thm:vff-bracket-jacobi的第 3 部分，
$$ [f X_i, g X_j] = fg \, [X_i, X_j] + f \, (X_i g) \, X_j - g \, (X_j f) \, X_i , $$
而后两项属于$\mathcal{D}$。因此，当每个$[X_i, X_j]$都属于$\mathcal{D}$时，$\mathcal{D}$是对合的。对于平面$\ker(dz - y \, dx)$，李括号$-\partial/\partial z$不属于它，所以这些平面不是对合的。对于平面$p^\perp$，由@eq:vff-rotation-brackets，旋转场的李括号仍是旋转场，所以它们是对合的。

::: theorem thm:frb-integrable-involutive (可积蕴含对合) {lean="none: this library has distributions, integral manifolds and involutive distributions, but not this result"}
每个可积分布都是对合的。
:::

::: proof
设$X$和$Y$在$U$上属于$\mathcal{D}$，设$p \in U$，并设$S$是过$p$的积分流形，包含映射为$\iota$。由秩定理（@thm:sie-rank-theorem），存在$S$在$p$处的坐标图$(V, (s^i))$，以及$M$在$p$处的坐标图$(W, (x^i))$，其中$\iota(s^1, \dots, s^k) = (s^1, \dots, s^k, 0, \dots, 0)$。缩小它们，使$\iota(V) \subseteq U \cap W$。

在$\iota(V)$上，场$X$与$S$相切，所以它的分量$X^{k+1}, \dots, X^n$在那里为$0$。因此$\tilde{X} = \sum_{i \le k} X^i(s, 0) \, \partial/\partial s^i$是$V$上的光滑场，满足$d\iota(\tilde{X}) = X \circ \iota$。也就是说，$\tilde{X}$与$X$是$\iota$-相关的，同样，某个$\tilde{Y}$与$Y$是$\iota$-相关的。由@thm:vff-bracket-jacobi的第 4 部分，$[\tilde{X}, \tilde{Y}]$与$[X, Y]$是$\iota$-相关的。因此$[X, Y]_p = d\iota_p\big( [\tilde{X}, \tilde{Y}]_p \big) \in T_pS = \mathcal{D}_p$。
:::

所以这些平面$\ker(dz - y \, dx)$在任何点都没有过该点的积分流形，这一点@sec:frb-plane-fields已经手工证明。@fig:frb-bracket-gap比较了这两种情形，涉及@prop:vff-bracket-gap中的四个流所留下的空隙。对于接触标架，从$0$出发的四个流恰好给出$(0, 0, -t^2) = t^2 [X, Y]$。

::: figure fig:frb-bracket-gap {fig=g4-frb-bracket-gap width=1.0}
四个流留下的空隙。(a) 旋转场$L_z$和$L_x$位于平面$p^\perp$内。从单位球面上一点出发的这四个流始终在球面上，空隙几乎与球面相切。(b) @eq:frb-contact-frame的场$X$和$Y$。从$0$出发，依次沿$X$、$Y$、$-X$、$-Y$流动时间$t$，终点为$(0, 0, -t^2)$，位于起点正下方，且不在任何过$0$且与$X$、$Y$相切的曲面上。
:::

## 用形式检验

::: proposition prop:frb-form-criterion (形式的判据) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
设$M$的维数为$n \ge 2$，设$\theta$是$M$上处处非零的$1$-形式。则$\ker\theta$是对合的，当且仅当$\theta \wedge d\theta = 0$。这成立当且仅当在每点附近，对某个$1$-形式$\beta$，有$d\theta = \beta \wedge \theta$。
:::

::: proof
设$X$和$Y$都属于$\ker\theta$。由不变公式@eq:dfm-invariant-formula，
$$ d\theta(X, Y) = X\big( \theta(Y) \big) - Y\big( \theta(X) \big) - \theta([X, Y]) = -\theta([X, Y]) . $$
$\ker\theta_p$中每个向量都是$\ker\theta$中某个场在$p$处的值，即标架@eq:frb-kernel-frame的常系数线性组合。因此，$\ker\theta$是对合的，当且仅当在每个$p$处，$d\theta_p$在$\ker\theta_p \times \ker\theta_p$上恒为零。

其余是单点处的线性代数。取$T_pM$的一组基$e_1, \dots, e_n$，使$e_1, \dots, e_{n-1}$属于$\ker\theta_p$，并设$e^1, \dots, e^n$是对偶基，其伸缩使$\theta_p = e^n$。写出
$$ d\theta_p = \sum_{i < j < n} c_{ij} \, e^i \wedge e^j + \sum_{i < n} b_i \, e^i \wedge e^n . $$
则$d\theta_p$在$\ker\theta_p$上为零，当且仅当所有$c_{ij} = 0$。又有$\theta_p \wedge d\theta_p = \sum_{i < j < n} c_{ij} \, e^n \wedge e^i \wedge e^j$，且这些$3$-余向量线性无关。因此，在$p$处$\theta \wedge d\theta = 0$成立，当且仅当所有$c_{ij} = 0$。于是$d\theta = \beta \wedge \theta$，其中$\beta = \sum b_i e^i$；用局部标架代替基底，可使$\beta$光滑。反之，$d\theta = \beta \wedge \theta$推出$\theta \wedge d\theta = 0$。
:::

在$3$维流形上，$\theta \wedge d\theta$在某张坐标图中是体积形式的倍数，所以检验只是一个方程。

::: definition def:frb-contact-form (接触形式) {lean="none: the definition uses the exterior derivative on a manifold, which this library has not defined yet"}
$3$维流形上的$1$-形式$\theta$在每点都满足$\theta \wedge d\theta \ne 0$时，称为**接触形式**。它的平面场$\ker\theta$则称为**接触结构**。
:::

由@prop:frb-form-criterion的证明，接触结构离对合最远，因为每点都有$d\theta(X, Y) = -\theta([X, Y])$。在$\ker\theta$中，某点处线性无关的两个场的李括号不在$\ker\theta$中。在$2m + 1$维流形上，条件是$\theta \wedge (d\theta)^m \ne 0$。

::: proposition prop:frb-contact (接触平面场) {lean="none: this library has not stated it yet"}
$\mathbb{R}^3$上的$1$-形式$\theta = dz - y \, dx$是接触形式，且$\theta \wedge d\theta = dx \wedge dy \wedge dz$。所以$\ker\theta$不是对合的，任何点附近都没有与它相切的曲面。@ex:frb-four-fields在$S^3$上的平面场$\mathcal{H}$也不是对合的。
:::

::: proof
$d\theta = -dy \wedge dx = dx \wedge dy$。于是$\theta \wedge d\theta = dz \wedge dx \wedge dy - y \, dx \wedge dx \wedge dy = dx \wedge dy \wedge dz$。因为把$dz$移过两个因子不改变正负号。@prop:frb-form-criterion和@thm:frb-integrable-involutive给出$\ker\theta$的其余部分。

在$S^3$上，场$X_2 = A\mathbf{x}$和$X_3 = B\mathbf{x}$是线性的，$A$和$B$分别是左乘$j$和左乘$k$的矩阵。对线性场，$[A\mathbf{x}, B\mathbf{x}] = (BA - AB)\mathbf{x}$可由@eq:vff-bracket-coordinates推出。这里$BA - AB$是乘以$kj - jk = -2i$的积。所以$[X_2, X_3] = -2X_1$，它与$\mathcal{H}$正交。
:::

对多项式数据，该判别是精确的算术运算。软件包`examples/G4/frobenius`用第 8 章中的形式执行它。

::: algorithm alg:frb-involutive (平面场在$\mathbb{R}^3$上的对合性)
输入：一个以多项式为系数的非零$1$-形式$\theta$，定义在$\mathbb{R}^3$上；或在某个稠密开集上线性无关的两个多项式场$X$、$Y$。

1. 对于该形式，计算$d\theta$和$\theta \wedge d\theta$，并使用精确的整数系数。
2. 对于这些场，计算$[X, Y] = DY \, X - DX \, Y$和多项式$\det(X, Y, [X, Y])$。

输出：当$\theta \wedge d\theta = 0$时，或当行列式是零多项式时，分布是对合的。
:::

```go file=examples/G4/frobenius/frobenius.go region=involutive
// PField is a vector field on R^n with polynomial components.
type PField []forms.Poly

// Bracket returns the Lie bracket [X, Y] = DY X - DX Y of two polynomial fields, with exact integer arithmetic.
func Bracket(X, Y PField) PField {
    out := make(PField, len(X))
    for i := range X {
        s := forms.Poly{}
        for j := range X {
            s = s.Add(Y[i].Deriv(j).Mul(X[j]))
            s = s.Add(X[i].Deriv(j).Mul(Y[j]).Scale(-1))
        }
        out[i] = s
    }
    return out
}

// Det3 returns the determinant of the 3 x 3 matrix with the columns X, Y and Z, a polynomial on R^3.
func Det3(X, Y, Z PField) forms.Poly {
    term := func(a, b, c forms.Poly) forms.Poly { return a.Mul(b).Mul(c) }
    d := term(X[0], Y[1], Z[2]).Add(term(Y[0], Z[1], X[2])).Add(term(Z[0], X[1], Y[2]))
    d = d.Add(term(Z[0], Y[1], X[2]).Scale(-1)).Add(term(X[0], Z[1], Y[2]).Scale(-1))
    return d.Add(term(Y[0], X[1], Z[2]).Scale(-1))
}

// FieldsInvolutive reports whether the plane field spanned by X and Y on R^3 is involutive: [X, Y] lies in the
// span of X and Y wherever they are independent, which for polynomials means that det(X, Y, [X, Y]) is 0.
func FieldsInvolutive(X, Y PField) bool {
    return len(Det3(X, Y, Bracket(X, Y))) == 0
}

// ThetaDTheta returns the 3-form theta ∧ d theta of a 1-form theta on R^3.
func ThetaDTheta(theta forms.Form) forms.Form {
    return theta.Wedge(theta.D())
}

// FormInvolutive reports whether the plane field ker theta of a nowhere zero 1-form theta on R^3 is involutive,
// by the criterion theta ∧ d theta = 0.
func FormInvolutive(theta forms.Form) bool {
    return len(ThetaDTheta(theta).C) == 0
}
```

测试证实了$\theta \wedge d\theta = dx \wedge dy \wedge dz$对$\theta = dz - y \, dx$成立，$[X, Y] = -\partial/\partial z$对其标架成立。切于球面的场$(-y, x, 0)$和$(-z, 0, x)$通过了测试。

::: check chk:frb-involutive
1. 由$\partial/\partial x$和$\partial/\partial y + x \, \partial/\partial z$在$\mathbb{R}^3$上张成的分布是对合的吗？
2. 计算$\theta = dz - x \, dy$的$\theta \wedge d\theta$。
3. 设$f$没有零点。证明$\theta = f \, dz$满足$\theta \wedge d\theta = 0$，并且不经过计算说明这一点。
:::
