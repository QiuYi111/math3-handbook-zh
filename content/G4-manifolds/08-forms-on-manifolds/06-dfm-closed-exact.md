---
title: 闭合与恰当形式
---

沿平面原点走一圈，记录角度的变化。回到起点时，角度却增加了$2\pi$。绕一条不包含原点的闭合路径行走，角度会恢复为初始值。@fig:dfm-angle展示了这两种路径。角度形式$d\theta$满足$d(d\theta) = 0$，但它不是挖去原点的平面上某个函数的微分。这种“闭合”与“恰当”之间的差距，度量了流形中的洞。

::: figure fig:dfm-angle {fig=g4-dfm-angle width=1.0}
$\mathbb{R}^2 \setminus \{0\}$上的角度形式。(a) 角度$\theta$的等值射线，每隔$\pi/6$，并画有两条闭合路径。路径$A$是绕原点的椭圆$(0.2 + 1.3 \cos s, -0.1 + 0.9 \sin s)$。路径$B$是半径为$0.5$、圆心在$(1.6, 1.2)$的圆，它不绕原点。(b) 沿每条路径连续测得的角度，作为$s \in [0, 2\pi]$的函数。沿$A$它增加了$2\pi$，即$d\theta$在$A$上的积分。沿$B$它时升时降，最后回到起始值，所以$B$上的积分为$0$。
:::

## 闭形式与恰当形式

这两个词就是 N2 中的（@def:closed-form，@def:exact-form），现在用在流形上。

::: definition def:dfm-closed (闭形式) {lean="none: the definition uses the exterior derivative on a manifold, which this library has not defined yet"}
一个形式$\omega \in \Omega^k(M)$若$d\omega = 0$则为闭形式。
:::

::: definition def:dfm-exact (精确形式) {lean="none: the definition uses the exterior derivative on a manifold, which this library has not defined yet"}
一个带$k \ge 1$的$\omega \in \Omega^k(M)$形式若满足$\omega = d\eta$，则称其为精确形式，且存在某个$\eta \in \Omega^{k-1}(M)$。
:::

每个恰当形式都是闭形式，因为由@thm:dfm-dd-zero知$d(d\eta) = 0$。这两种性质在拉回下都保持：如果$d\omega = 0$，则$d(F^*\omega) = F^*(d\omega) = 0$；如果$\omega = d\eta$，则$F^*\omega = d(F^*\eta)$；这由@thm:dfm-pullback-d得到。每个满足$k = \dim M$的$k$-形式都是闭形式，因为不存在更高次数的非零形式。因此，$S^2$的面积形式$\omega$和$T^2$上的$d\theta \wedge d\varphi$都是闭形式。闭的$0$-形式就是满足$df = 0$的函数，它在$M$的每个连通分支上都是常数。

次数为$k$的闭式构成一个向量空间，精确的闭式构成其子空间。本节的问题是何时这两个空间一致。

## 角度形式

角度形式$d\theta = (-y \, dx + x \, dy)/(x^2 + y^2)$在$\mathbb{R}^2 \setminus \{0\}$上是闭合的，但不是恰当的（@prop:tlie-angle-form）。它在圆$S^1$上的拉回是圆的$1$-形式$d\theta$。在$S^1$上，每一个$1$-形式都是闭合的，且所有闭合形式都可以列出。

::: proposition prop:dfm-angle-form (圆上的闭形式) {lean="none: this library has not stated it yet"}
设$\eta$是定义在$S^1$上的$1$-形式，令$c = \frac{1}{2\pi} \int_{S^1} \eta$表示@def:tlie-line-integral沿闭合路径的线积分，按$\theta$的增方向计算。则存在一个在$S^1$上光滑的函数$f$，该函数在常数意义上唯一，满足
$$ \eta = c \, d\theta + df . $$ {#eq:dfm-circle-forms}
所以$\eta$恰当当且仅当它的积分为$0$，而$d\theta$不是恰当的。
:::

::: proof
由于$d\theta$处处非零，在$S^1$上有光滑函数$g$使$\eta = g \, d\theta$。记$\gamma(t) = (\cos t, \sin t)$。则$\int_{S^1} \eta = \int_0^{2\pi} g(\gamma(t)) \, dt$，且$\int_0^{2\pi} \big( g(\gamma(t)) - c \big) \, dt = 0$。令$f(\gamma(t)) = \int_0^t \big( g(\gamma(s)) - c \big) \, ds$。被积函数以$2\pi$为周期，且在一个周期上的积分为$0$。所以右端以$2\pi$为周期，从而$f$是$S^1$上定义良好的函数。它是光滑的，因为$f \circ \gamma$是光滑的，且$\gamma$在$S^1$的每一点附近都有光滑的局部逆，即角度坐标卡。于是$df = (g - c) \, d\theta$，这给出@eq:dfm-circle-forms。如果$df_1 = df_2$，那么$f_1 - f_2$是常数，因为$S^1$是连通的。由@def:tlie-line-integral，$df$沿闭回路的积分为$0$，所以$\eta$恰当当且仅当$c = 0$。对于$d\theta$本身，$c = 1$。
:::

因此，$S^1$上的闭$1$-形式模去恰当形式后构成一条直线，由$d\theta$的类张成。图@fig:dfm-angle(b) 沿一条环路读出的数就是$c$。在环面$T^2 = S^1 \times S^1$上，对每个因子作同样的论证，可知$d\theta$和$d\varphi$都是闭形式，且当$(a, b) \ne (0, 0)$时，没有组合$a \, d\theta + b \, d\varphi$是恰当的。沿环面的两个圆积分分别得到$2\pi a$和$2\pi b$。第10章把这些计数变成$S^1$和$T^2$的德拉姆上同调。

## 球面的面积形式

$S^2$的面积形式$\omega$是闭形式。它是$\mathbb{R}^3 \setminus \{0\}$上一个闭形式的拉回，而该闭形式是点电荷场$p/\lvert p \rvert^3$的通量形式。

::: proposition prop:dfm-area-form-closed (面积形式是闭形式) {lean="none: this library has not stated it yet"}
设$r = \lvert p \rvert$，并在$\mathbb{R}^3 \setminus \{0\}$上设$\sigma = \Phi / r^3$，其中$\Phi$如@eq:dfm-area-form-r3所示。

1. $\sigma$是闭合的。
2. $\sigma$在$S^2$上的拉回是面积形式$\omega$，它是闭形式。
3. 霍普夫映射$h \colon S^3 \to S^2$的拉回$h^*\omega$在$S^3$上是恰当的：
$$ h^*\omega = d\alpha , \qquad \alpha = -2 \, (x_1 \, dy_1 - y_1 \, dx_1 + x_2 \, dy_2 - y_2 \, dx_2) . $$ {#eq:dfm-hopf-exact}
:::

::: proof
对于 1，$d(r^{-3}) = -3 r^{-5} (x \, dx + y \, dy + z \, dz)$，且$(x \, dx + y \, dy + z \, dz) \wedge \Phi = r^2 \, dx \wedge dy \wedge dz$。用@eq:dfm-d-phi中的$d\Phi = 3 \, dx \wedge dy \wedge dz$，乘积法则给出
$$ d\sigma = -3 r^{-3} \, dx \wedge dy \wedge dz + 3 r^{-3} \, dx \wedge dy \wedge dz = 0 . $$
对于 2，在$S^2$上有$r = 1$，所以$\sigma$的拉回是$\Phi$的拉回，由@sec:dfm-forms它就是$\omega$。它既是闭形式的拉回，又是最高次形式，所以是闭形式。对于 3，$d(x_j \, dy_j - y_j \, dx_j) = 2 \, dx_j \wedge dy_j$，所以$d\alpha = -4 (dx_1 \wedge dy_1 + dx_2 \wedge dy_2)$在$\mathbb{R}^4$上。由@eq:dfm-hopf-pullback知，它在$S^3$上的拉回是$h^*\omega$。
:::

$\omega$在$S^2$上是否恰当？如果$\omega = d\eta$，那么第 9 章的斯托克斯定理给出$\int_{S^2} \omega = 0$。但$S^2$的面积是$4\pi$。所以$\omega$是闭形式但不是恰当形式，球面有一个$2$维的洞，正如挖去原点的平面有一个$1$维的洞。同样的论证表明$\sigma$在$\mathbb{R}^3 \setminus \{0\}$上不是恰当的。第 3 部分说明霍普夫映射填平了这个洞：在$S^2$上不是恰当的闭形式$\omega$，拉回到$S^3$上却是恰当形式。第 10 章证明，$S^3$上的每个闭$2$-形式都是恰当的。

## 庞加莱引理 {#sec:dfm-closed-exact-link-n2 link=N2}

在$\mathbb{R}^n$的星形开集上，每个满足$k \ge 1$的闭$k$-形式都是恰当的（@thm:poincare-lemma-forms）。N2 用一个锥算子$K$证明了这一点，它沿从中心出发的射线积分。由于流形上每一点都有一个到球的坐标图，所以$M$上的闭形式在每一点附近都是恰当的。在整个$M$上成为恰当形式的障碍是全局性的，角度形式和面积形式就是例子。在这些例子中，局部原函数的拼接之所以失败，是因为原函数在重叠区域上相差闭形式，而闭形式未必恰当。N2 中的形式，见闭形式与恰当形式。

::: check chk:dfm-closed-exact
1. $\eta = x \, dy - y \, dx$在$\mathbb{R}^2$上是否闭？它在$S^1$上的拉回是否恰当？
2. 在$S^1$上找一个满足$\iota^*\big( (1 + x) \, d\theta \big) = d\theta + df$的函数$f$。
3. $x \, dy \wedge dz$在$\mathbb{R}^3$上是否恰当？若是，求出一个原函数。
:::
