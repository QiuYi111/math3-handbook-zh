---
title: 积分与周期
---

在曲面上，全纯微分是闭形式。因此它沿闭路的积分，即周期，只依赖于闭路的同调类。

## 闭形式与局部原函数

一条路径$\gamma \colon [a, b] \to X$在此处是分段光滑的，除非我们只称其为连续。$1$-形式$\omega$沿$\gamma$的积分是$\int_\gamma \omega = \int_a^b \omega_{\gamma(t)} (\gamma'(t)) \, dt$。在坐标图中，它是沿$\mathbb{C}$中一条路径的积分$\int f \, dz + g \, d\bar{z}$。若$\omega = dF$对某个光滑函数$F$成立，则$\int_\gamma dF = F(\gamma(b)) - F(\gamma(a))$。对于有光滑边界的紧致区域$D \subseteq X$，@thm:stk-stokes给出
$$ \int_{\partial D} \omega = \int_D d\omega , $$ {#eq:sdf-stokes}
应用于其实部与虚部。边界$\partial D$取边界定向，使$D$在其左侧。若$d\omega = 0$在$D$上，则$\partial D$上的积分为$0$。

::: theorem thm:sdf-closed (全纯微分是闭的) {lean="none: Mathlib has no differential forms on a manifold and no exterior derivative of such forms"}
设$\omega$是黎曼面上的$1$-形式，类型为$(1, 0)$。则$d\omega = 0$当且仅当$\omega$是全纯微分。此时，每一点都有一个邻域，在其上$\omega = dF$，其中$F$是全纯函数。
:::

::: proof
在坐标图$\omega = f \, dz$中，又由第3.2节得$d\omega = \bar{\partial} \omega = \frac{\partial f}{\partial \bar{z}} \, d\bar{z} \wedge dz$。这等于$0$，当且仅当$\partial f/\partial \bar{z} = 0$，即当且仅当$f$全纯。全纯$f$在坐标图中的一个圆盘上（@cor:cint-primitive-star）有原函数$F$，且在该圆盘上$dF = f \, dz$。
:::

更一般地，由@thm:drc-poincare-lemma（分别对实部和虚部应用）可知，$X$上的每个闭$1$-形式$\omega$在坐标图映成圆盘的每个开集上都是$dF$，其中$F$光滑。连通集上的两个原函数相差一个常数。在整个$X$上不一定有原函数：在$\mathbb{C} \setminus \{ 0 \}$上，形式$dz/z$沿单位圆的积分为$2 \pi i$。

## 周期

局部原函数使闭形式$\omega$可以沿路径$\gamma$积分，即使该路径只是连续的。把$[a, b]$在点$a = t_0 < \dots < t_n = b$处切开，使每个$\gamma([t_{j-1}, t_j])$都落在坐标图圆盘$U_j$内，在其上$\omega = dF_j$，并令
$$ \int_\gamma \omega = \sum_{j=1}^{n} \big( F_j(\gamma(t_j)) - F_j(\gamma(t_{j-1})) \big) . $$ {#eq:sdf-continuous-path}
这个和不依赖于圆盘。如果$\gamma([t_{j-1}, t_j])$同时落在两个圆盘内，则两个原函数在这个连通集上相差一个常数。细分加细不会改变它。对于分段光滑路径，它就是上述积分。

::: lemma lem:sdf-homotopy (同伦不变性) {lean="none: Mathlib has no differential forms on a manifold and no line integrals along paths in a manifold"}
设$\omega$是$X$上的闭$1$-形式。若两条有相同端点的连续路径$\gamma_0$和$\gamma_1$在端点固定下同伦，则$\int_{\gamma_0} \omega = \int_{\gamma_1} \omega$。
:::

::: proof
设$H \colon [0, 1]^2 \to X$是同伦。由勒贝格数引理（@thm:cpt-lebesgue-number），把正方形分成$N^2$个相等的小正方形，每个都被$H$映到一个坐标图圆盘里。在每个小正方形上取一个原函数。则$\omega$沿其边界像的积分，是四个顶点处函数值之差的和，这些差值相互抵消，所以结果为$0$。把所有小正方形上的这些等式相加。每条内边在两个相反方向各出现一次，因而抵消。剩下的是$[0, 1]^2$的边界像上的积分。$H$为常数的两边贡献$0$，另两边贡献$\int_{\gamma_0} \omega - \int_{\gamma_1} \omega$。
:::

::: theorem thm:sdf-period-map (闭形式的周期映射) {lean="none: the statement integrates closed forms over the first homology of the surface, and Mathlib has no differential forms or line integrals on a manifold"}
设$X$是黎曼面，$\omega$是$X$上的闭$1$-形式。恰有一个同态
$$ \operatorname{per}_\omega \colon H_1(X, \mathbb{Z}) \to \mathbb{C} \quad \text{with} \quad \operatorname{per}_\omega([\gamma]) = \int_\gamma \omega $$ {#eq:sdf-period-map}
使每条闭路$\gamma$映到该值。它等于$0$当且仅当$\omega = dF$，其中$F$是$X$上的光滑函数。若$\omega$是全纯微分，则这样的$F$是全纯的。
:::

::: proof
固定$x_0 \in X$。由@lem:sdf-homotopy可知，$[\gamma] \mapsto \int_\gamma \omega$是定义良好的映射$\pi_1(X, x_0) \to \mathbb{C}$。它是同态，因为沿路径乘积的积分等于各积分之和。群$\mathbb{C}$是交换群，所以交换子映到$0$。由@thm:shom-hurewicz可知，该映射唯一地经$H_1(X, \mathbb{Z}) = H_1(X)$分解。在另一基点$x_1$处的闭路$\gamma$同调于$\delta \gamma \delta^{-1}$，其中$\delta$是从$x_0$到$x_1$的路径，且两者的积分相等。

若$\omega = dF$，则所有闭合路径上的积分均为$0$。反之，若所有积分均为$0$，则$F(x) = \int_{x_0}^x \omega$与路径无关。在每个点附近，$F$与一个局部原函数相差一个常数，因此$F$是光滑的且$dF = \omega$。若$\omega$具有类型$(1, 0)$，则$\bar{\partial} F = 0$，且$F$由@prop:sdf-holomorphic-dbar可知是全纯的。
:::

::: definition def:sdf-period (周期) {lean="none: the definition uses the period map of closed forms, which needs line integrals on a manifold that Mathlib does not have"}
设$\omega$是$X$上的闭$1$-形式，$c \in H_1(X, \mathbb{Z})$。数$\operatorname{per}_\omega(c)$是闭1-形式$\omega$沿$c$的**周期**，记作$\int_c \omega$。
:::

形式$\omega$和$\omega + dF$有相同的周期。由@thm:drc-de-rham可知，周期决定了复系数de Rham上同调中$\omega$的类，且每个同态$H_1(X, \mathbb{Z}) \to \mathbb{C}$都是某个闭形式的周期映射。在紧致曲面上，若$\omega \in \Omega(X)$的所有周期都是$0$，则$\omega = dF$，其中$F$是$X$上的全纯函数，所以$F$是常数（@thm:rsurf-compact-constant），于是$\omega = 0$。

::: example ex:sdf-torus-periods (环面上$dz$的周期)
设$X = \mathbb{C}/\Lambda$。在$[0]$处的一条闭路$\gamma$提升为$\mathbb{C}$中从$0$到某个$\lambda \in \Lambda$的路径$\tilde{\gamma}$，且$\int_\gamma dz = \int_{\tilde{\gamma}} dz = \lambda$。每个$\lambda$都会出现。所以$dz$的周期集合是格$\Lambda$，而环面可由其全纯微分恢复。周期映射是同构$H_1(X, \mathbb{Z}) \to \Lambda$，所以有相同$\lambda$的两条闭路同调（@fig:sdf-cycles）。
:::

::: figure fig:sdf-cycles {fig=g6-sdf-cycles width=0.9}
$\mathbb{C}/\Lambda$上的两条闭路$\gamma$和$\gamma'$，分别画在（a）$\Lambda$的平行四边形中，（b）环面上。每条都提升为一条路径，其两端之差为$\omega_1$，所以$\int_\gamma dz = \int_{\gamma'} dz = \omega_1$。它们一起围成阴影区域，在该区域上$dz$是闭的。
:::

## 用算术-几何平均求一个周期

设$e_1 > e_2 > e_3$为实数，$X$是紧致曲面$y^2 = (x - e_1)(x - e_2)(x - e_3)$，亏格为$1$。位于$[e_1, \infty]$上方的点构成一条通过$(e_1, 0)$和$\infty$的闭路。在它的两半上，$y$符号相反，$x$方向相反，所以两半给出相同的积分。周期是不计符号时$dx/y$从$e_1$到$\infty$沿$y > 0$的积分的两倍。代入$x = e_1 + t^2$，得$dx = 2t \, dt$。积分化为一个高斯用算术-几何平均$M$计算过的积分（@def:ell-agm，@thm:ell-agm-period）：
$$ \int_{e_1}^\infty \frac{dx}{\sqrt{(x - e_1)(x - e_2)(x - e_3)}} = \int_0^\infty \frac{2 \, dt}{\sqrt{(t^2 + e_1 - e_2)(t^2 + e_1 - e_3)}} = \frac{\pi}{M(\sqrt{e_1 - e_3}, \sqrt{e_1 - e_2})} . $$ {#eq:sdf-agm-period}

对于$y^2 = x^3 - x$，根为$1, 0, -1$，积分是$\pi/M(\sqrt{2}, 1)$。从$(a_0, b_0) = (\sqrt{2}, 1)$出发经三步得到$a_3 = 1.1981402348$和$b_3 = 1.1981402347$。因此$M(\sqrt{2}, 1) = 1.19814023 \ldots$，积分是$2.62205755 \ldots$，实周期是$\varpi_1 = 5.24411510 \ldots$（@fig:sdf-agm）。

::: figure fig:sdf-agm {fig=g6-sdf-agm width=0.95}
(a)$y^2 = x^3 - x$的实点。位于$x \geq 1$上方的分支在$\infty$处闭合，$dx/y$沿它的积分是实周期。(b) 从$a_0 = \sqrt{2}$和$b_0 = 1$出发得到的平均值$a_n$和$b_n$。(c) 对数尺度下的差$a_n - b_n$。每一步正确的位数约翻一倍。
:::

::: algorithm alg:sdf-agm (三次方程有三个实根时的周期) {lean="none: Mathlib has no arithmetic-geometric mean and no link between it and elliptic integrals"}
输入：实数$e_1 > e_2 > e_3$和容差$\varepsilon > 0$。

1. 令$a = \sqrt{e_1 - e_3}$，$b = \sqrt{e_1 - e_2}$。
2. 当$a - b > \varepsilon a$时，把$(a, b)$换成$\big( (a + b)/2, \sqrt{ab} \big)$。
3. 输出$dx/y$在$y^2 = (x - e_1)(x - e_2)(x - e_3)$上的实周期$2\pi/a$。
4. 用$b = \sqrt{e_2 - e_3}$重复第1步和第2步。输出绕$[e_2, e_1]$的闭路的纯虚周期$2 \pi i/a$（@exr:sdf-imaginary-period）。
:::

```go file=examples/G6/periods/periods.go region=agm
// AGM returns the arithmetic-geometric mean of a >= b > 0.
func AGM(a, b float64) float64 {
    for i := 0; i < 64 && a-b > 1e-15*a; i++ {
        a, b = (a+b)/2, math.Sqrt(a*b)
    }
    return (a + b) / 2
}

// RealPeriod returns twice the integral of dx/y from e1 to infinity on
// y^2 = (x - e1)(x - e2)(x - e3) with e1 > e2 > e3.
func RealPeriod(e1, e2, e3 float64) float64 {
    return 2 * math.Pi / AGM(math.Sqrt(e1-e3), math.Sqrt(e1-e2))
}
```

对于$x^3 - x$，$e_1 - e_2 = e_2 - e_3$，因此两个周期是$\varpi_1$和$i \varpi_1$。

## 绕行分支点对的环路

在$y^2 = h(x)$上，$x$平面中一条绕$h$的两个根并避开所有根的闭路，使$y$的符号改变两次。所以它提升为曲面上的闭路（@fig:sdf-hyperelliptic-cycles）。沿提升闭路的$x^j \, dx/y$的积分，用在闭路上跟随$y$的求积法计算，如第1.6节所做。

::: figure fig:sdf-hyperelliptic-cycles {fig=g6-sdf-hyperelliptic-cycles width=0.7}
四个闭路$c_1, \dots, c_4$位于$x$平面中，每个都绕$x^5 - 1$的两个相邻根。旋转$x \mapsto e^{2 \pi i/5} x$把每个闭路送到下一个，并把$dx/y$的周期乘以$e^{2 \pi i/5}$，至多差一个由提升的选取决定的符号。
:::

::: algorithm alg:sdf-loop-integral (沿闭合多边形的积分) {lean="none: the proof that the method is correct needs error bounds for the quadrature and for following the branch of the square root, which Mathlib does not have"}
输入：多项式$h$和函数$f(x, y)$；避开$h$的根和$f$的极点的闭多边形顶点$c_0, \dots, c_{m - 1}$；满足$y_0^2 = h(c_0)$的值$y_0$；分段数$N$。

1. 令$S = 0$，$y = y_0$。按顺序取边$[c_i, c_{i + 1}]$，其中$c_m = c_0$，并把每条边切成$N$等份。
2. 在每一小段上取高斯-勒让德公式的$8$个节点$x_k$及相应权重。在每个节点处，依次把$y$换成$h(x_k)$的平方根，取距离$y$较近的那一个。如果$y$到另一个根的距离几乎相同，就停止：$N$太小。否则把权重乘以$f(x_k, y)$加到$S$上。
3. 沿$y$走到该边的末端。
4. 输出$S$和$y$的最终值。若它等于$y_0$，则提升是闭的，$S$近似等于沿它的$\int f(x, y) \, dx$。
:::

函数`Loop`在`examples/G6/periods/periods.go`中就是这样做的。取$h = 1$和$y_0 = 1$时，这是$\mathbb{C}$上微分$f(z) \, dz$的积分。对于$dz/z$和单位圆$0$，它给出$2 \pi i$，精确到$12$位小数。在$y^2 = x^5 - 1$上，绕$\zeta = e^{2 \pi i/5}$和$1$的闭路给出一个周期，其绝对值为$2.9476974865$，即$dx/y$。这个周期等于$2 |1 - \zeta| \int_0^1 dx/\sqrt{1 - x^5}$，也就是把该闭路收缩为由$0$到$1$以及到$\zeta$的线段所得的结果。

::: check chk:sdf-integration
1. 证明$d\bar{z}$在$\mathbb{C}/\Lambda$上是闭的，并求它的周期。
2. 设$f$是在$X$上无零点的全纯函数。证明$df/f$的周期是$2 \pi i$的整数倍。
3. 求$\int_2^\infty dx/\sqrt{(x - 2)(x - 1)(x + 2)}$作为$1/M$的值，通过两次平均运算。
:::
