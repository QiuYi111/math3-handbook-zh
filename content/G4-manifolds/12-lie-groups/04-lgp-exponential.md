---
title: 指数映射
---

在 $\mathrm{GL}_n(\mathbb{R})$ 上，$A$ 的左不变向量场是 $A^L(g) = gA$。其通过 $I$ 的积分曲线满足 $\gamma' = \gamma A$ 和 $\gamma(0) = I$，@def:matrix-exponential 的矩阵指数给出解 $\gamma(t) = e^{tA}$，对所有 $t$ 有定义。它满足 $e^{(s + t)A} = e^{sA} e^{tA}$，因此是从 $(\mathbb{R}, +)$ 到该群的同态。在仿射群上，$E_1 + E_2$ 通过 $(1, 0)$ 的积分曲线是 $(e^t, e^t - 1)$（@fig:lgp-left-invariant），且 @eq:lgp-affine 给出 $(e^s, e^s - 1)(e^t, e^t - 1) = (e^{s + t}, e^{s + t} - 1)$。本节表明，每个左不变向量场均如此表现。

::: definition def:lgp-one-parameter-subgroup (一参数子群)
李群 $G$ 的**单参数子群**是一个光滑映射 $\gamma \colon \mathbb{R} \to G$，且是同态，即满足 $\gamma(s + t) = \gamma(s) \gamma(t)$。
:::

::: lean def:lgp-one-parameter-subgroup
:::

这个名称是传统的：子群指的是映射本身，而不是它的像。在 $S^1$ 上，映射 $t \mapsto e^{ict}$ 是单参数子群；在 $T^2$ 上，映射 $t \mapsto (e^{iat}, e^{ibt})$ 也是。对于无理数 $b/a$，第二个映射的像在 $T^2$ 中稠密（@prop:sie-dense-line）。

::: theorem thm:lgp-exponential (一参数子群) {lean="none: the statement uses maximal integral curves, which this library has not defined yet"}
设 $G$ 为李群，$v \in \mathfrak{g}$，设 $\gamma_v$ 为 $v^L$ 的满足 $\gamma_v(0) = e$ 的最大积分曲线。

1. 域$v^L$是完备的，其流动为$\theta_t(g) = g \gamma_v(t)$，由$\gamma_v(t)$右移得到。
2. 曲线 $\gamma_v$ 是单参数子群，满足 $\gamma_v'(0) = v$。每个单参数子群 $\gamma$ 都等于 $\gamma_v$，其中 $v = \gamma'(0)$。
:::

::: proof
1. 由 @thm:vff-integral-curves，$\gamma_v$ 在区间 $(-\varepsilon, \varepsilon)$ 上有定义。对 $g \in G$，曲线 $t \mapsto g \gamma_v(t) = L_g(\gamma_v(t))$ 的速度为 $d(L_g) \, v^L(\gamma_v(t)) = v^L(g \gamma_v(t))$，因为 $v^L$ 是左不变的。所以它是过 $g$ 的 $v^L$ 的积分曲线，且对每个 $g$ 都在同一区间上有定义。假设过某点 $g$ 的最大积分曲线 $c$ 只定义到时刻 $b < \infty$。取 $t_0 \in (b - \varepsilon, b)$。则 $t \mapsto c(t_0) \gamma_v(t - t_0)$ 是过时刻 $t_0$ 的点 $c(t_0)$ 的积分曲线，并一直延拓到 $t_0 + \varepsilon > b$，这与最大性矛盾。负时刻同理。因此 $v^L$ 是完备的，它过 $g$ 的积分曲线是 $g \gamma_v(t)$。
2. 固定 $s$。曲线 $t \mapsto \gamma_v(s + t)$ 和 $t \mapsto \gamma_v(s) \gamma_v(t)$ 都是过 $\gamma_v(s)$ 的 $v^L$ 的积分曲线：前者由时间平移得到，后者由平移 1 得到。由唯一性，$\gamma_v(s + t) = \gamma_v(s) \gamma_v(t)$。反之，设 $\gamma$ 是满足 $\gamma'(0) = v$ 的单参数子群。对 $\gamma(t + s) = L_{\gamma(t)} \gamma(s)$ 在 $s = 0$ 处关于 $s$ 求导，得 $\gamma'(t) = d(L_{\gamma(t)})_e \, v = v^L(\gamma(t))$。因此 $\gamma$ 是 $v^L$ 的过 $e$ 的积分曲线，且 $\gamma = \gamma_v$。
:::

左不变向量场的流动是右平移。这并非偶然：右平移与左平移可交换，而左平移正是该向量场无法察觉的变换。

::: definition def:lgp-exponential (指数映射) {lean="none: Mathlib has no exponential map of a Lie group"}
**李群的指数映射** $G$ 是映射 $\exp \colon \mathfrak{g} \to G$，$\exp(v) = \gamma_v(1)$。
:::

对 $s \in \mathbb{R}$，曲线 $t \mapsto \gamma_v(st)$ 是单参数子群，在 $0$ 处的速度为 $sv$。所以由该定理知 $\gamma_{sv}(t) = \gamma_v(st)$，并且 $\exp(tv) = \gamma_v(t)$：单参数子群就是这些曲线 $t \mapsto \exp(tv)$。

::: proposition prop:lgp-exp-local (指数映射的性质) {lean="none: the statement uses the exponential map of a Lie group, which this library has not defined yet"}
1. 映射 $\exp$ 是光滑的，且 $d\exp_0 \colon \mathfrak{g} \to T_eG$ 是恒等映射。所以 $\exp$ 把 $0$ 在 $\mathfrak{g}$ 中的邻域微分同胚地映到 $e$ 的邻域上。
2. 若$H$是矩阵李群且$A \in \mathfrak{h}$，则$\exp(A) = e^A$。特别地，对所有$t$有$e^{tA} \in H$。
:::

::: proof
1. 在 $G \times \mathfrak{g}$ 上令 $\Xi(g, v) = \big( v^L(g), 0 \big)$。它是光滑的，因为 $v^L(g) = dm\big( (g, 0), (e, v) \big)$ 随 $(g, v)$ 光滑变化。由 @thm:lgp-exponential，它的积分曲线是 $t \mapsto (g \gamma_v(t), v)$，对所有 $t$ 有定义。由 @thm:vff-fundamental-flows，它的流 $\Theta$ 是光滑的，所以 $\exp(v) = \mathrm{pr}_1 \Theta_1(e, v)$ 是光滑的。接着，$d\exp_0(v) = \frac{d}{dt}\big|_{t = 0} \exp(tv) = \gamma_v'(0) = v$。逆函数定理（@thm:tgt-inverse-function）给出其余部分。
2. 在 $H$ 上，$A$ 的左不变向量场 $\iota$ 与 $\mathrm{GL}_n(\mathbb{R})$ 上的 $A^L$ 相关（@prop:lgp-commutator 的证明）。所以它过 $I$ 的积分曲线是 $\mathrm{GL}_n(\mathbb{R})$ 中 $A^L$ 的过 $I$ 的积分曲线，即 $e^{tA}$。
:::

记 $\log$ 为 $\exp$ 在 $e$ 附近的逆，它定义在 $e$ 的邻域上。由第1部分，它是光滑的，且满足 $d\log_e$ 为恒等映射，所以在矩阵群中有 $\log(g) = (g - I) + O(\lVert g - I \rVert^2)$。

## 旋转

在$SO(3)$中，指数映射有闭式表达。

::: proposition prop:lgp-rodrigues (Rodrigues 公式) {lean="none: this library has not stated it yet"}
对于单位向量 $\mathbf{n}$ 和 $t \in \mathbb{R}$，满足 $K = \hat{\mathbf{n}}$，
$$ \exp(tK) = e^{tK} = I + \sin t \, K + (1 - \cos t) \, K^2 = R(\mathbf{n}, t) . $$ {#eq:lgp-rodrigues}
所以 $\exp \colon \mathfrak{so}(3) \to SO(3)$ 是满射的，而 $SO(3)$ 的单参数子群就是绕固定轴以恒定速度 $c$ 旋转的曲线 $t \mapsto R(\mathbf{n}, ct)$。
:::

::: proof
对 $\mathbf{x} \in \mathbb{R}^3$，$K^2 \mathbf{x} = \mathbf{n} \times (\mathbf{n} \times \mathbf{x}) = (\mathbf{n} \cdot \mathbf{x}) \mathbf{n} - \mathbf{x}$。所以 $K^2 = \mathbf{n}\mathbf{n}^{\mathsf{T}} - I$，且 $K^3 = K\mathbf{n}\mathbf{n}^{\mathsf{T}} - K = -K$，因为 $K\mathbf{n} = \mathbf{0}$。因此 $K^{2m+1} = (-1)^m K$ 和 $K^{2m+2} = (-1)^m K^2$，而 @def:matrix-exponential 的级数分成：
$$ e^{tK} = I + \Big( t - \frac{t^3}{3!} + \frac{t^5}{5!} - \cdots \Big) K + \Big( \frac{t^2}{2!} - \frac{t^4}{4!} + \cdots \Big) K^2 = I + \sin t \, K + (1 - \cos t) \, K^2 . $$
这是@eq:smf-rodrigues的$R(\mathbf{n}, t)$，即绕$\mathbf{n}$旋转$t$。每个旋转都是$R(\mathbf{n}, \theta)$通过@lem:smf-axis得到的，所以$\exp$是满射。每个$\mathfrak{so}(3)$中的元素对某个单位$\mathbf{n}$都是$cK$，且$\exp(t cK) = R(\mathbf{n}, ct)$。
:::

第一章曾见过这个公式 @eq:smf-rodrigues，它表示给定轴和角度的旋转。现在它是斜矩阵 $\theta \hat{\mathbf{n}}$ 的指数，所以每个旋转都位于某个单参数子群上。这个公式叫**罗德里格公式** [@rodrigues1840]。在半径为 @prop:smf-so3-ball 的球内，点 $\mathbf{v}$ 代表 $R(\mathbf{v}/\lVert \mathbf{v} \rVert, \lVert \mathbf{v} \rVert) = \exp(\hat{\mathbf{v}})$，所以这个球是 $\exp$ 在长度不超过 $\pi$ 的向量上的像。单参数子群沿直径前进，在边界点离开球，再从对径点返回，而该点代表同一个旋转（@fig:lgp-exponential）。

::: figure fig:lgp-exponential {fig=g4-lgp-exponential width=1.0}
$SO(3)$ 的半径 $\pi$ 的球中的单参数子群（@prop:smf-so3-ball）。(a) 三条单参数子群 $t \mapsto \exp(t\hat{\mathbf{n}})$，每条都是过中心 $I$ 的直径，从 $t = -\pi$ 到 $t = \pi$。(b) $t \in [0, 2\pi]$ 对应的单参数子群 $R(\mathbf{n}, t)$，在 $t = \pi$ 处到达边界，跳到对径点（同一个旋转），再回到中心。
:::

指数映射对每个紧致连通李群都是满射的，这个定理需要在群上取黎曼度量，超出本章内容 [@hall2015]。对环面 $T^n$，它是映射 $(t_1, \dots, t_n) \mapsto (e^{it_1}, \dots, e^{it_n})$，该映射是满射的，且因为 $T^n$ 是阿贝尔群，所以是同态。

## 指数映射不是满射的一个群

对于非紧致群，$\exp$可能遗漏元素，即使在连通群中也是如此。

::: proposition prop:lgp-sl2-not-onto (SL(2, R) 的指数映射不是满射。) {lean="none: this library has not stated it yet"}
对每个 $X \in \mathfrak{sl}(2, \mathbb{R})$，有 $\operatorname{tr} e^X \ge -2$，仅当 $e^X = -I$ 时取等号。所以矩阵
$$ g = \begin{pmatrix} -2 & 0 \\ 0 & -1/2 \end{pmatrix} \in SL(2, \mathbb{R}) $$
对任何 $X \in \mathfrak{sl}(2, \mathbb{R})$，都有它不是 $\exp(X)$。
:::

::: proof
一个迹为 $0$ 的 $2 \times 2$ 矩阵由凯莱-哈密顿定理满足 $X^2 = -\det(X) I$。设 $\delta = -\det X$，则 $X^2 = \delta I$，并分三种情况对级数求和。若 $\delta = \mu^2 > 0$，偶次幂与奇次幂给出 $e^X = \cosh\mu \, I + \frac{\sinh\mu}{\mu} X$，其迹为 $2\cosh\mu \ge 2$。若 $\delta = 0$，则 $e^X = I + X$，其迹为 $2$。若 $\delta = -\omega^2 < 0$，则 $e^X = \cos\omega \, I + \frac{\sin\omega}{\omega} X$，其迹为 $2\cos\omega \ge -2$。取等号需要 $\cos\omega = -1$，因此 $\sin\omega = 0$，并且 $e^X = -I$。矩阵 $g$ 的迹为 $-5/2 < -2$。
:::

群 $SL(2, \mathbb{R})$ 是连通的，所以由 @lem:lgp-generated，$\exp$ 的像仍能生成它。这里 $g = (-I) \operatorname{diag}(2, 1/2) = \exp(\pi F') \exp\big( (\ln 2) H \big)$ 与 $F' = E - F$ 和 $H$ 的 @eq:lgp-sl2-brackets 相乘，是两个指数映射的乘积。@fig:lgp-sl2 显示了差距。

::: figure fig:lgp-sl2 {fig=g4-lgp-sl2 width=1.0}
$\exp$在$SL(2, \mathbb{R})$中的像。(a) $X \in \mathfrak{sl}(2, \mathbb{R})$时$e^X$关于$\delta = -\det X$的迹：$\delta < 0$时为$2\cos\sqrt{-\delta}$，$\delta > 0$时为$2\cosh\sqrt{\delta}$。这条曲线从不低于$-2$，低于$-2$的那一带迹被漏掉了。(b) $SL(2, \mathbb{R})$的对角矩阵$\operatorname{diag}(x, 1/x)$，是$(x, 1/x)$平面中的一条双曲线。分支$x > 0$是迹为$0$的对角矩阵的$\exp$。在分支$x < 0$上，只有点$-I$是指数，且标出了$g$。
:::

## 计算指数映射

A1 用缩放与平方的方法计算了$e^A$（@alg:expm）。程序包`examples/G4/liegroup`用同样的方法，以浮点运算检验本节的公式。

::: algorithm alg:lgp-exp (李代数中矩阵的指数)
输入：一个方阵$A$，例如属于$\mathfrak{so}(3)$或$\mathfrak{sl}(2, \mathbb{R})$。

1. 选择最小的$s \ge 0$，使得$B = A/2^s$的行和范数不超过$\frac{1}{2}$。
2. 将$e^B$的泰勒级数求和到$B^{18}/18!$项。
3. 将结果平方$s$次。

$e^A$，其相对误差接近平方运算的舍入误差。
:::

```go file=examples/G4/liegroup/liegroup.go region=exp
// Exp returns e^A by scaling and squaring: it halves A until its norm is at most 1/2, sums the Taylor series
// of the small matrix to 18 terms, and squares the result as many times as it halved.
func Exp(a Mat) Mat {
    n := len(a)
    s := 0
    for nm := Norm(a); nm > 0.5; nm /= 2 {
        s++
    }
    b := Comb(math.Ldexp(1, -s), a, 0, a)
    sum, term := Identity(n), Identity(n)
    for k := 1; k <= 18; k++ {
        term = Comb(1/float64(k), Mul(term, b), 0, b)
        sum = Comb(1, sum, 1, term)
    }
    for i := 0; i < s; i++ {
        sum = Mul(sum, sum)
    }
    return sum
}
```

这些测试把$\hat{\mathbf{w}}$的`Exp`与@eq:lgp-rodrigues作比较，比较对象是$200$个元素在$[-6, 6]$中的随机$\mathbf{w}$，并发现结果吻合到$10^{-11}$。它们检查结果都是正交的、行列式为$1$，因此$\exp$把$\mathfrak{so}(3)$映入$SO(3)$。对$500$个随机$X \in \mathfrak{sl}(2, \mathbb{R})$，它们确认没有任何$e^X$的迹小于等于$-2$，除非它是$-I$，正如@prop:lgp-sl2-not-onto所说。它们还检查了两个可交换矩阵的$e^{A + B} = e^A e^B$，以及它对$E$和$F$不成立，因为二者不可交换。

::: check chk:lgp-exponential
1. 计算$\begin{pmatrix} t & 0 \\ 0 & -t \end{pmatrix}$和$\begin{pmatrix} 0 & t \\ 0 & 0 \end{pmatrix}$的$\exp$，两者都在$SL(2, \mathbb{R})$中。
2. 求仿射群中在$(1, 0)$处速度为$v_2 = \partial/\partial b$的单参数子群。
3. $\begin{pmatrix} -1 & 1 \\ 0 & -1 \end{pmatrix} \in SL(2, \mathbb{R})$是一个指数函数吗？使用@prop:lgp-sl2-not-onto的证明。
:::
