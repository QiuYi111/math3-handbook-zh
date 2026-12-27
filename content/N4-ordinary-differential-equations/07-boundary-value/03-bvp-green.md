---
title: 格林函数
---

在择一性的第一种情形中，每个右端项$g$恰有一个解$y$，且$y$线性地依赖于$g$。本节把这一线性映射写成积分算子，其核由齐次方程的两个解构成。

## 构造

设$L y = y'' + p y' + q y$，$p$、$q$在$[a, b]$上连续，并且条件是分离的、齐次的：
$$ B_a y = \alpha_0 \, y(a) + \alpha_1 \, y'(a) = 0 , \qquad B_b y = \beta_0 \, y(b) + \beta_1 \, y'(b) = 0 . $$ {#eq:bvp-homogeneous-conditions}
不妨设数据$\gamma_a$、$\gamma_b$非零：若$w$是任意满足$B_a w = \gamma_a$和$B_b w = \gamma_b$的$C^2$函数，则$y - w$满足右端为$g - L w$、边界条件齐次的问题。

::: definition def:bvp-green (格林函数)
假设齐次问题$L y = 0$连同@eq:bvp-homogeneous-conditions只有解$y = 0$。该问题的**格林函数**是指正方形$[a, b] \times [a, b]$上的连续函数$G$，使得对每个连续函数$g$，问题$L y = g$连同@eq:bvp-homogeneous-conditions的解为
$$ y(t) = \int_a^b G(t, s) \, g(s) \, ds . $$ {#eq:bvp-green-integral}
:::

::: lean def:bvp-green
:::

这样的$G$至多有一个。若$G_1$和$G_2$都具有该性质，则对固定的$t$，连续函数$H(s) = G_1(t, s) - G_2(t, s)$对每个连续函数$g$都满足$\int_a^b H g \, ds = 0$，取$g = H$得$\int_a^b H^2 \, ds = 0$，所以$H = 0$。

为了构造$G$，令$u$是$L u = 0$满足$u(a) = \alpha_1$、$u'(a) = -\alpha_0$的解，令$v$是$L v = 0$满足$v(b) = \beta_1$、$v'(b) = -\beta_0$的解。则$u \ne 0$满足$a$处的条件，$v \ne 0$满足$b$处的条件。若$u$与$v$线性相关，则$u$将同时满足两个条件，成为齐次问题的解，但这已被排除。因此由@def:lvar-wronskian和@thm:lvar-abel，朗斯基行列式$W = u v' - u' v$在$[a, b]$上没有零点。

::: theorem thm:bvp-green (分离问题的格林函数)
在@def:bvp-green的假设下，取上面的$u$、$v$和$W$，格林函数存在，且为
$$ G(t, s) = \begin{cases} \dfrac{u(t) \, v(s)}{W(s)} , & a \le t \le s \le b , \\[2ex] \dfrac{u(s) \, v(t)}{W(s)} , & a \le s \le t \le b . \end{cases} $$ {#eq:bvp-green-formula}
对每个$s \in (a, b)$，函数$t \mapsto G(t, s)$在$[a, s]$和$[s, b]$上满足$L y = 0$，满足两个条件，在$t = s$处连续，且其导数在该处的跃变为$1$：
$$ \partial_t G(s^+, s) - \partial_t G(s^-, s) = 1 . $$ {#eq:bvp-green-jump}
:::

::: proof
两个公式在对角线上一致，因此$G$在正方形上连续。对于一个连续的$g$，积分@eq:bvp-green-integral是
$$ y(t) = v(t) A(t) + u(t) B(t) , \qquad A(t) = \int_a^t \frac{u g}{W} \, ds , \qquad B(t) = \int_t^b \frac{v g}{W} \, ds . $$
由微积分基本定理$A' = u g / W$和$B' = -v g / W$，所以
$$ y' = v' A + u' B + \frac{v u g - u v g}{W} = v' A + u' B . $$
再次求导：
$$ y'' = v'' A + u'' B + \frac{v' u g - u' v g}{W} = v'' A + u'' B + g , $$
这是因为$u v' - u' v = W$。由$L u = L v = 0$得$L y = A \, L v + B \, L u + g = g$。在$t = a$处有$A(a) = 0$，所以$y(a) = B(a) u(a)$和$y'(a) = B(a) u'(a)$，从而$B_a y = B(a) \, B_a u = 0$。同样，由$B(b) = 0$得$B_b y = A(b) \, B_b v = 0$。因此$y$是解，由@thm:bvp-alternative知它是唯一的解。

对于固定的$s$，函数$t \mapsto G(t, s)$在$[a, s]$上是$u$的倍数，在$[s, b]$上是$v$的倍数，由此得到方程及条件。函数在$t = s$处的导数跃变是$\frac{u(s) v'(s) - u'(s) v(s)}{W(s)} = 1$。
:::

变常数法的核@eq:lvar-green在$s > t$时为零：初始问题在时刻$t$的解只依赖于$t$之前的作用力。边值问题的格林函数在对角线两侧都不为零。

定理的最后部分给出了物理解释。若$g$集中在$s$附近，且$\int g = 1$，则$y$接近于$G(\cdot, s)$。因此，$G(\cdot, s)$是$s$处单位源产生的响应。

## 弦与杆

物理问题常写成$-y'' + q y = g$，使得正的源给出正的解。对于这种形式的问题，当@eq:bvp-green-integral给出其解时，我们也把$G$称为它的格林函数。它等于由@thm:bvp-green得到的$y'' - q y$的格林函数的$-1$倍，而@eq:bvp-green-jump中的跃变变为$-1$。

::: example ex:bvp-green-tent ($-y''$的格林函数)
设$-y'' = g$在$[0, 1]$上，边界条件为$y(0) = y(1) = 0$。对$L y = y''$，上述构造给出$u = -t$和$v = 1 - t$。$u$和$v$中的常数因子不影响@eq:bvp-green-formula，所以可以取$u = t$和$v = t - 1$，其朗斯基行列式为$W = t \cdot 1 - 1 \cdot (t - 1) = 1$。方程$-y''$的格林函数是@eq:bvp-green-formula的$-1$倍：
$$ G_0(t, s) = \begin{cases} t (1 - s) , & t \le s , \\ s (1 - t) , & s \le t . \end{cases} $$ {#eq:bvp-green-tent}
作为$t$的函数，它是一个帐篷形：从$0$以斜率$1 - s$上升到$t = s$处的值$s(1 - s)$，再以斜率$-s$下降到$t = 1$处的$0$。对于$g = 1$，
$$ \int_0^1 G_0(t, s) \, ds = (1 - t) \int_0^t s \, ds + t \int_t^1 (1 - s) \, ds = \frac{t (1 - t)}{2} , $$
这就是@ex:bvp-rod的温度。在区间$[a, b]$上，方程$-y''$的格林函数当$t \le s$时为$G_0(t, s) = \frac{(t - a)(b - s)}{b - a}$，当$s \le t$时为$\frac{(s - a)(b - t)}{b - a}$，且$\int_a^b G_0(t, s) \, ds = \frac12 (t - a)(b - t)$。
:::

@fig:bvp-green展示了三个帐篷，@fig:bvp-green-3d展示了$G_0$在整个正方形上的等高线。在张力为单位的弦上，$G_0(\cdot, s)$是作用于$s$处单位点载荷时弦的形状，这解释了拐角。

::: figure fig:bvp-green {fig=n4-bvp-green width=1.0}
$-y''$在$[0, 1]$上、边界条件为$y(0) = y(1) = 0$时，格林函数$G_0(t, s)$作为$t$的函数，分别对应$s = 0.2$、$0.5$和$0.8$。每个图像都是一顶帐篷，其顶点位于$t = s$，该处高度为$s(1 - s)$，斜率下降了$1$。
:::

::: figure fig:bvp-green-3d {fig=n4-bvp-green-3d width=0.6}
$G_0(t, s) = c$是单位正方形上的等值线，分别对应$c = 0.02$、$0.06$、$0.1$、$0.15$、$0.2$和$0.24$。每条曲线由两条双曲线$t(1 - s) = c$和$s(1 - t) = c$组成，它们在对角线$t = s$上的尖点处相接，该点是$G_0$的脊线所在。图像关于对角线对称，因为$G_0(t, s) = G_0(s, t)$。
:::

## 对称

核函数$G_0$关于$t$和$s$是对称的。原因在于算子的形式。二阶方程写成自伴形式时，就具有这样的性质，即写成
$$ L y = (P y')' + Q y , $$ {#eq:bvp-self-adjoint}
其中$P$属于$C^1$类，$P \ne 0$在$[a, b]$上成立，且$Q$连续。每个方程$y'' + p y' + q y = g$乘以$P = e^{\int p}$后，都化成这种形式。对$y$和$z$属于$C^2$类的情形，乘积法则给出拉格朗日恒等式
$$ (L y) z - y (L z) = \big( P (y' z - y z') \big)' . $$ {#eq:bvp-lagrange}
若$y$和$z$在$a$处都满足分离条件，则向量$(y(a), y'(a))$和$(z(a), z'(a))$线性相关，这与@prop:bvp-kernel-dimension证明中的情形相同，因此$y'(a) z(a) - y(a) z'(a) = 0$，在$b$处也成立。对@eq:bvp-lagrange积分，得
$$ \int_a^b (L y) \, z \, dt = \int_a^b y \, (L z) \, dt $$ {#eq:bvp-green-identity}
对所有满足@eq:bvp-homogeneous-conditions的$y$和$z$，有$\langle y, z \rangle = \int_a^b y z \, dt$。这说明$L$在这个函数空间上是对称的，正如对称矩阵或自伴算子是对称的。

::: proposition prop:bvp-green-symmetric (格林函数是对称的) {lean="none: this library has only the symmetry of the formula, not that the Green's function has this form"}
设$L$具有自伴形式@eq:bvp-self-adjoint，满足分离条件@eq:bvp-homogeneous-conditions，并假设齐次问题只有解$y = 0$。按上文取$u$和$v$，则$C = P (u v' - u' v)$是非零常数，$L y = g$在条件@eq:bvp-homogeneous-conditions下的解是@eq:bvp-green-integral，其中
$$ G(t, s) = \frac{u\big( \min(t, s) \big) \, v\big( \max(t, s) \big)}{C} . $$
特别是 $G(t, s) = G(s, t)$。
:::

::: proof
由@eq:bvp-lagrange，取$y = u$和$z = v$，可知函数$P (u' v - u v')$的导数为$(L u) v - u (L v) = 0$，所以$C$是常数，又因为$P \ne 0$和$W \ne 0$，所以$C \ne 0$。除以$P$，方程$L y = g$化为$y'' + \frac{P'}{P} y' + \frac{Q}{P} y = \frac{g}{P}$，它与原问题有相同的$u$、$v$和$W$。由@thm:bvp-green，其解为
$$ y(t) = \int_a^b \frac{u(\min(t, s)) \, v(\max(t, s))}{W(s)} \, \frac{g(s)}{P(s)} \, ds , $$
和 $W(s) P(s) = C$。
:::

映射$g \mapsto y$是具有连续核的积分算子$\mathcal{G} g(t) = \int_a^b G(t, s) g(s) \, ds$。由@thm:asc-integral-operator可知，它在$C[a, b]$上是紧算子，且由命题可知它是对称的：$\langle \mathcal{G} f, g \rangle = \langle f, \mathcal{G} g \rangle$。问题$L y + \lambda y = g$转化为形式为$y + \lambda \mathcal{G} y = \mathcal{G} g$的积分方程，其类型见@def:cmap-integral-equation。

::: check chk:bvp-green
1. 用@eq:bvp-green-tent求解$[0, 1]$上的$-y'' = t$，边界条件为$y(0) = y(1) = 0$，并求$y(\frac12)$。
2. 写出$-y''$在$[0, 2]$上满足狄利克雷边界条件的格林函数，并验证它的跃变。
3. $y'' + t y' = g$在$[0, 1]$上满足$y(0) = y(1) = 0$的格林函数对称吗？$P$是什么？
:::
