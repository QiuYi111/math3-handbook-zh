---
title: 外微分
---

在$\mathbb{R}^n$的开集上，N2用坐标公式（@def:exterior-derivative）定义了外微分：
$$ d\Big( \sum_I \omega_I \, dx^I \Big) = \sum_I d\omega_I \wedge dx^I = \sum_I \sum_{j=1}^n \frac{\partial \omega_I}{\partial x^j} \, dx^j \wedge dx^I . $$ {#eq:dfm-d-coordinates}
在$\mathbb{R}^3$上，它给出梯度、旋度和散度。在流形上，我们希望在一个坐标图中使用相同公式。本节通过不涉及坐标图的方式描述$d$，说明两个坐标图给出同一结果。

## $\mathbb{R}^3$中的三个例子

取$f = x^2 y + z$。则
$$ df = 2xy \, dx + x^2 \, dy + dz , \qquad d(df) = (2x - 2x) \, dx \wedge dy = 0 , $$
因为含$dx \wedge dz$和$dy \wedge dz$的项的系数为$0$。对于旋转场的功形式$-y \, dx + x \, dy$，有$d(-y \, dx + x \, dy) = -dy \wedge dx + dx \wedge dy = 2 \, dx \wedge dy$。对于@eq:dfm-area-form-r3的形式$\Phi = x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$，
$$ d\Phi = dx \wedge dy \wedge dz + dy \wedge dz \wedge dx + dz \wedge dx \wedge dy = 3 \, dx \wedge dy \wedge dz . $$ {#eq:dfm-d-phi}
@fig:dfm-table把这三个计算放在同一张表中，与向量微积分的运算对照。

::: figure fig:dfm-table {fig=g4-dfm-table width=1.0}
$\mathbb{R}^3$上的外微分。第一行是$\mathbb{R}^3$上各形式的链$\Omega^0 \to \Omega^1 \to \Omega^2 \to \Omega^3$，每个箭头上标有$d$，其下是梯度、旋度和散度。下面每一行沿这条链跟踪一个形式。第一行是函数$x^2 y + z$，以及它的微分$0$的$d$。第二行是旋转场的功形式$-y \, dx + x \, dy$，以及它的$d$$2 \, dx \wedge dy$，即旋度$(0, 0, 2)$的通量形式。第三行是位置场的通量形式$x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$，以及它的$d$$3 \, dx \wedge dy \wedge dz$。
:::

## 流形上的外导数

在流形上，$d$由它的三个性质确定。

::: theorem thm:dfm-exterior-derivative (d 的存在性与唯一性) {lean="none: Mathlib has the exterior derivative only for forms on normed spaces"}
设$M$是一个光滑流形。满足$k \ge 0$时，存在唯一的线性映射$d \colon \Omega^k(M) \to \Omega^{k+1}(M)$，使得：

1. 对于一个函数$f$，$df$是$f$的微分；
2. 对于$\alpha \in \Omega^k(M)$和$\beta \in \Omega^l(M)$，$d(\alpha \wedge \beta) = d\alpha \wedge \beta + (-1)^k \, \alpha \wedge d\beta$；
3. 对函数$f$，有$d(df) = 0$。

在每张坐标图中，$d$由@eq:dfm-d-coordinates给出。
:::

::: proof
设$d$是一族具有这三个性质的线性映射。首先，$d$是局部的：若$\omega = 0$在开集$U$上成立，则$d\omega = 0$在$U$上成立。对于$p \in U$，取一个隆起函数$\psi$，它在$p$附近等于$1$，支集在$U$内（@def:pou-bump）。则$\psi \omega = 0$，所以$\omega = (1 - \psi) \omega$。对$k = 0$用性质2，得$d\omega = d(1 - \psi) \wedge \omega + (1 - \psi) \, d\omega$。两项在$p$处都为零，因为$\omega_p = 0$且$\psi(p) = 1$。

接下来，$d$在每个坐标图$(U, (x^i))$中满足@eq:dfm-d-coordinates。固定$p \in U$和上述隆起函数$\psi$。函数$\psi x^i$和$\psi \omega_I$用$0$延拓后，在$M$上光滑。形式$\tilde{\omega} = \sum_I (\psi \omega_I) \, d(\psi x^{i_1}) \wedge \dots \wedge d(\psi x^{i_k})$在$p$附近等于$\omega$，所以$d\omega = d\tilde{\omega}$在$p$附近成立。由性质2和3以及对$k$的归纳，$d\big( dg^1 \wedge \dots \wedge dg^k \big) = 0$对函数$g^j$成立。然后由性质2得$d\big( f \, dg^1 \wedge \dots \wedge dg^k \big) = df \wedge dg^1 \wedge \dots \wedge dg^k$。在$p$附近，$\psi = 1$，所以$(d\omega)_p = \sum_I (d\omega_I)_p \wedge dx^I|_p$。这就证明了唯一性。

对于存在性，在每个坐标图中，在$\Omega(U)$上用@eq:dfm-d-coordinates定义$d_U$。由@eq:tgt-df-coordinates、N2的乘积法则（@prop:df-d-product）以及二阶偏导数的对称性，它在$U$上具有这三个性质。对于另一个坐标图$V$，$d_U$和$d_V$都在$U \cap V$上具有这三个性质，因此由应用于流形$U \cap V$的唯一性可知二者在此处一致。所以，不论取哪个坐标图$U$，在$p$处都有$(d\omega)_p = (d_U \omega)_p$，因此它是良定义的。它是光滑的，并且具有这三个性质，因为这些性质可以在坐标图中验证。
:::

::: definition def:dfm-exterior-derivative (外导数) {lean="none: Mathlib has the exterior derivative only for forms on normed spaces"}
$M$上的**外导数**是映射族$d \colon \Omega^k(M) \to \Omega^{k+1}(M)$，见@thm:dfm-exterior-derivative。
:::

规则$d(df) = 0$适用于所有形式。

::: theorem thm:dfm-dd-zero (d ² 等于零) {lean="none: Mathlib has the exterior derivative only for forms on normed spaces"}
对于$k$次形式$\omega$在$M$上，有$d(d\omega) = 0$。
:::

::: proof
在一个坐标图中计算，其中$d\omega = \sum_I d\omega_I \wedge dx^I$。由性质2，$d(d\omega) = \sum_I \big( d(d\omega_I) \wedge dx^I - d\omega_I \wedge d(dx^I) \big)$。由性质3，第一项为$0$。对于第二项，由性质2得$d(dx^I) = 0$，又由$d(dx^i) = 0$。
:::

在$\mathbb{R}^n$上，性质3就是$\partial_i \partial_j f = \partial_j \partial_i f$，即二阶偏导数的对称性，正如在@thm:d-squared-zero的证明中一样。

## d 与拉回相容

公式不依赖坐标图还有第二个原因。坐标变换是微分同胚$\tau$，定义在$\mathbb{R}^n$的开集之间，两个坐标图中的分量通过拉回$\tau^*$相联系。N2证明了拉回与$d$可交换（@thm:pullback-commutes-d），所以一个坐标图中的公式拉回后就是另一个坐标图中的公式。所有流形间的光滑映射也都如此。

::: theorem thm:dfm-pullback-d (拉回与 d 可交换) {lean="none: Mathlib has the exterior derivative only for forms on normed spaces"}
设$F \colon M \to N$光滑且$\omega \in \Omega^k(N)$。则$F^*(d\omega) = d(F^*\omega)$。
:::

::: proof
两边都是局部的，所以可以在坐标图中计算，其中$\omega = \sum_I \omega_I \, dy^I$。由@eq:dfm-pullback-coordinates，$F^*\omega = \sum_I (\omega_I \circ F) \, dF^{i_1} \wedge \dots \wedge dF^{i_k}$。每个$dF^i$是某个函数的$d$，因此乘积法则和@thm:dfm-dd-zero给出
$$ d(F^*\omega) = \sum_I d(\omega_I \circ F) \wedge dF^{i_1} \wedge \dots \wedge dF^{i_k} = \sum_I F^*(d\omega_I) \wedge F^*(dy^I) = F^*(d\omega) , $$
由@sec:dfm-pullback的规则4和规则2。
:::

对于子流形的包含$\iota \colon S \to M$，定理说明$d(\iota^*\omega) = \iota^*(d\omega)$：要对形式的限制求导，先求导再限制。例如，$S^2$的面积形式是$\omega = \iota^*\Phi$，由@eq:dfm-d-phi得到$d\omega = \iota^*(3 \, dx \wedge dy \wedge dz)$。这在$0$，因为曲面上没有非零的$3$形式。

## 梯度、旋度和散度

在$\mathbb{R}^3$上，向量场$\mathbf{F} = (F_1, F_2, F_3)$给出一个$1$-形式和一个$2$-形式，即其功形式和其通量形式：
$$ \omega_{\mathbf{F}} = F_1 \, dx + F_2 \, dy + F_3 \, dz , \qquad \Phi_{\mathbf{F}} = F_1 \, dy \wedge dz + F_2 \, dz \wedge dx + F_3 \, dx \wedge dy . $$
写出$\mathrm{vol} = dx \wedge dy \wedge dz$。由@eq:dfm-area-form-r3得到的$\Phi$是位置场的通量形式。

::: proposition prop:dfm-grad-curl-div (梯度、旋度和散度) {lean="none: this library has not stated it yet"}
对于定义在$\mathbb{R}^3$上的函数$f$和向量场$\mathbf{F}$，
$$ df = \omega_{\nabla f} , \qquad d\omega_{\mathbf{F}} = \Phi_{\operatorname{curl} \mathbf{F}} , \qquad d\Phi_{\mathbf{F}} = (\operatorname{div} \mathbf{F}) \, \mathrm{vol} . $$ {#eq:dfm-grad-curl-div}
所以$d \circ d = 0$表示$\operatorname{curl} \nabla f = 0$和$\operatorname{div} \operatorname{curl} \mathbf{F} = 0$。
:::

::: proof
这三个公式是 N2 的@eq:df-grad-curl-div，来自@eq:dfm-d-coordinates。然后是$\Phi_{\operatorname{curl} \nabla f} = d\omega_{\nabla f} = d(df) = 0$，以及$(\operatorname{div} \operatorname{curl} \mathbf{F}) \, \mathrm{vol} = d\Phi_{\operatorname{curl} \mathbf{F}} = d(d\omega_{\mathbf{F}}) = 0$，由@thm:dfm-dd-zero得出。
:::

@fig:dfm-table的表格就是这个命题。N2在@fig:df-forms-table中画了同一条链。这些形式在任意流形上都有意义，而向量场需要$\mathbb{R}^3$，以及它的度量和定向。

## 没有坐标的公式

$d\omega$在两个向量场上的值有一个不含坐标图的公式。

::: proposition prop:dfm-invariant-formula (不变公式) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
对于$1$次形式$\omega$和向量场$X$与$Y$，定义在$M$上，
$$ d\omega(X, Y) = X\big( \omega(Y) \big) - Y\big( \omega(X) \big) - \omega([X, Y]) . $$ {#eq:dfm-invariant-formula}
:::

::: proof
两边对$\omega$都是可加的，并且都是局部的；在每点附近，$\omega$是若干个形式$f \, dg$之和，其中$g$是坐标。所以只需考虑$\omega = f \, dg$。此时$d\omega = df \wedge dg$，左边是$(Xf)(Yg) - (Yf)(Xg)$。右边，$\omega(Y) = f \, Yg$且$\omega(X) = f \, Xg$，所以右边是
$$ (Xf)(Yg) + f \, X(Yg) - (Yf)(Xg) - f \, Y(Xg) - f \, [X, Y]g . $$
括号@eq:vff-bracket消去了$g$中含二阶导数的两项。
:::

右边最后两项关于$X$不是$C^\infty(M)$-线性的，但它们的和是，所以整个右边也是。对$T^2$上的$\omega = d\theta$，以及常值场$X = \partial_\theta$和$Y = \partial_\varphi$，三项都是$0$。对$k$-形式，同样的想法给出
$$ d\omega(X_0, \dots, X_k) = \sum_{i} (-1)^i X_i\big( \omega(\dots, \widehat{X_i}, \dots) \big) + \sum_{i < j} (-1)^{i+j} \omega([X_i, X_j], \dots, \widehat{X_i}, \dots, \widehat{X_j}, \dots) , $$ {#eq:dfm-invariant-general}
对于形式$f \, dg^1 \wedge \dots \wedge dg^k$的证明相同。

## 电脑求外导数

在@alg:dfm-exterior-algebra的表示中，$d$是对各项和坐标的一个循环。

::: algorithm alg:dfm-d (多项式形式的外导数)
一个具有多项式系数的$k$-形式$\omega = \sum_I \omega_I \, dx^I$在$\mathbb{R}^n$上；一个多项式向量场$X$。

1. 对于$d\omega$：对每一项$\omega_I \, dx^I$和每一个$i \notin I$，将$\pm \partial \omega_I / \partial x^i$加到$I \cup \{i\}$的系数上，符号取自@alg:dfm-exterior-algebra第一步的$dx^i \wedge dx^I$。
2. 对于$i_X \omega$：每一项$\omega_I \, dx^{i_1} \wedge \dots \wedge dx^{i_k}$给出集合$I \setminus \{i_r\}$的项$(-1)^{r-1} \omega_I X^{i_r}$，通过@eq:dfm-interior-covectors。
3. 对于$\mathcal{L}_X \omega$：每一项给出$(X\omega_I) \, dx^I$，加上因子$dx^{i_r}$被$dX^{i_r}$替代的项，由乘积法则及$\mathcal{L}_X dx^i = dX^i$（@prop:tlie-lie-d）得到。

$d\omega$、$i_X \omega$和$\mathcal{L}_X \omega$。
:::

```go file=examples/G4/forms/forms.go region=d
// Diff returns the 1-form df = sum_i (∂f/∂x_i) dx_i on R^n.
func Diff(n int, f Poly) Form {
    out := NewForm(n, 1)
    for i := 0; i < n; i++ {
        out.Plus(1<<i, f.Deriv(i))
    }
    return out
}

// D returns dw = sum_I df_I ∧ dx^I, the exterior derivative in coordinates.
func (w Form) D() Form {
    out := NewForm(w.N, w.K+1)
    for I, f := range w.C {
        for i := 0; i < w.N; i++ {
            if s := wedgeSign(1<<i, I); s != 0 {
                out.Plus(I|1<<i, f.Deriv(i).Scale(int64(s)))
            }
        }
    }
    return out
}

// Interior returns i_X w for the field X with the components X[0], ..., X[n-1]: the term f dx^I with
// I = {i_1 < ... < i_k} gives sum_r (-1)^(r-1) f X^{i_r} dx^{I minus i_r}.
func (w Form) Interior(X []Poly) Form {
    out := NewForm(w.N, w.K-1)
    for I, f := range w.C {
        s := int64(1)
        for i := 0; i < w.N; i++ {
            if I&(1<<i) != 0 {
                out.Plus(I&^(1<<i), f.Mul(X[i]).Scale(s))
                s = -s
            }
        }
    }
    return out
}

// Lie returns L_X w from the product rule, without d i_X + i_X d: the term f dx^{i_1} ∧ ... ∧ dx^{i_k} gives
// (Xf) dx^I plus the sum over r of f dx^{i_1} ∧ ... ∧ dX^{i_r} ∧ ... ∧ dx^{i_k}, since L_X dx^i = d(X^i).
func (w Form) Lie(X []Poly) Form {
    out := NewForm(w.N, w.K)
    for I, f := range w.C {
        Xf := Poly{}
        for i := 0; i < w.N; i++ {
            Xf = Xf.Add(X[i].Mul(f.Deriv(i)))
        }
        out.Plus(I, Xf)
        for r := 0; r < w.N; r++ {
            if I&(1<<r) == 0 {
                continue
            }
            term := Fn(w.N, f)
            for i := 0; i < w.N; i++ {
                switch {
                case i == r:
                    term = term.Wedge(Diff(w.N, X[i]))
                case I&(1<<i) != 0:
                    term = term.Wedge(NewForm(w.N, 1).Plus(1<<i, Const(1)))
                }
            }
            out = out.Add(term)
        }
    }
    return out
}
```

运算都是精确的，所以测试检验的是恒等式，不是近似。对$\mathbb{R}^4$上次数从$0$到$3$的$200$个随机形式（系数次数不超过$4$），$d(d\omega)$是零形式。对$100$对随机形式，性质 2 的乘积法则连同其符号都成立。对$20$个随机多项式映射$F \colon \mathbb{R}^3 \to \mathbb{R}^4$，@thm:dfm-pullback-d成立，且$F^*$保持楔积。对$\mathbb{R}^3$上的$30$个随机$1$-形式与成对的场，@eq:dfm-invariant-formula成立。测试还确认了@prop:dfm-grad-curl-div的三个公式对随机场成立。

::: check chk:dfm-exterior-derivative
1. 计算 $d(xy \, dz)$ 和 $d(d(xy \, dz))$ 在 $\mathbb{R}^3$ 上。
2. 设$\omega = x \, dy$在$\mathbb{R}^2$上，$X = \partial_x$和$Y = x \, \partial_y$。计算@eq:dfm-invariant-formula两边的值。
3. 使用@thm:dfm-pullback-d计算$d$的形式$\eta = \iota^*(x \, dy)$在$S^1$中的值，有两种方法。
:::
