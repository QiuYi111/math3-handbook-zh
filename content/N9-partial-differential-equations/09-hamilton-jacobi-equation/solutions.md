---
title: 答案与解法
---

## 自我检测

::: answer chk:phj-opening
1. 当两点都最近时，在直线$x_1 = 0$上；以及$K$的两个点处。在$K$的一个点处，函数是$|x - y|$，它在$x = y$处没有导数。
2. $u(x) = \frac{x_2}{2}$. 然后 $|\nabla u| = \frac12 = \frac1c$.
:::

::: answer chk:phj-characteristics
1. 这里$F = p_1 + p_2^2$。所以$x_1' = 1$，$x_2' = 2p_2$，$z' = p_1 + 2p_2^2$，$p_1' = p_2' = 0$。在一条带状区域上$z' = p_2^2$。
2. 对于$u(x, 0) = x$我们需要$q_1 = 1$和$q_1^2 + q_2^2 = 4$，所以$q = (1, \sqrt3)$或$q = (1, -\sqrt3)$。对于$u(x, 0) = 3x$我们需要$q_1 = 3$和$q_2^2 = -5$，所以既没有斜率也没有解。
:::

::: answer chk:phj-envelopes
1. 该条件是$x - \frac{1}{a^2} = 0$，所以$a = x^{-1/2}$，$u = 2\sqrt x$。它是$u = xu' + \frac{1}{u'}$的解。
2. 该条件是$x - at = 0$，所以$a = \frac xt$和$u = \frac{x^2}{t} - \frac{x^2}{2t} = \frac{x^2}{2t}$。
:::

::: answer chk:phj-eikonal
1. 左法线指向中心，且$\kappa = 1$。所有焦点均位于中心。
2. 我们需要$\sin \theta_2 = 2 \sin \theta_1 < 1$，所以$|\theta_1| < 30^\circ$。
:::

::: answer chk:phj-hamilton
1. $x' = p$和$p' = -1$。所以$p = p_0 - t$和$x = x_0 + p_0t - \frac{t^2}{2}$，自由落体的运动。
2. 这里$H' \circ g' = g'$不减小，所以直线@eq:phj-lines会发散开，@thm:pfo-breaking的时间$T$是无穷的。
:::

::: answer chk:phj-duality
1. $L(q) = \max_p \big( p \cdot (q - b) - \frac12 |p|^2 \big) = \frac12 |q - b|^2$.
2. 对于$q > 0$，最大值在$p = \log q$处，且$L(q) = q \log q - q$。对于$q < 0$，当$p \to -\infty$时$pq - e^p \to \infty$。对于$q = 0$，上确界$0$取不到。函数$e^p$当$p \to -\infty$时不是超线性的。
:::

::: answer chk:phj-hopf-lax
1. 当$|q| > 2K$时，$L(q) - K|q| = |q| \big( \frac12 |q| - K \big) > 0 = L(0)$。
2. 取$q = \frac{x - y}{t}$可得$u = \min_q \big( tL(q) + b \cdot x - tb \cdot q \big) = b \cdot x - t \max_q (b \cdot q - L(q)) = b \cdot x - tH(b)$。特征@eq:phj-lines对所有$\xi$都有斜率$b$，并给出$u = b \cdot \xi + t(b \cdot DH(b) - H(b)) = b \cdot x - tH(b)$。
:::

::: answer chk:phj-uniqueness
1. 两者都满足。线性函数的最小值具有常数$0$，因为@eq:phj-semiconcave的左边至多为$0$。对于$\cos x$，二阶导数至多为$1$，所以$C = 1$成立。
2. 在满足$t > 0$的点$(0, t)$处。在那里，对小$z$，左边是$2|z|$。在$|x| = \frac t2$处，角向上翘。
:::

::: answer chk:phj-computing
1. $U = \frac12 \sqrt2 = 0.7071$。这是到过两个邻点、取值为$0$的直线的距离。
2. 它从$-\infty$开始，每次穿越的数目是有限的。所以穿越点总在起点右侧。
:::

## 解

::: solution exr:phj-square-hamiltonian
这里$H(p) = p^2$，$H'(p) = 2p$。由@eq:phj-lines，从$\xi$出发的特征是$x = \xi + 2pt$，其中$p = g'(\xi)$，且$u = g(\xi) + t(2p^2 - p^2) = g(\xi) + p^2t$。对于$g = x^2$，有$p = 2\xi$和$x = \xi(1 + 4t)$，所以
$$ u = \xi^2 + 4\xi^2t = \xi^2(1 + 4t) = \frac{x^2}{1 + 4t} . $$
检查：$u_t = -\frac{4x^2}{(1 + 4t)^2}$和$(u_x)^2 = \frac{4x^2}{(1 + 4t)^2}$。
:::

::: solution exr:phj-quartic
函数$pq - \frac{p^4}{4}$在$p^3 = q$处最大。所以$L(q) = q^{4/3} - \frac14 q^{4/3} = \frac34 |q|^{4/3}$。这就是@ex:phj-powers，取$a = 4$和$b = \frac43$。对于第二个最大值，$pq - \frac34 |q|^{4/3}$关于$q$是凹的，导数为$p - q^{1/3}$，该根与$q$同号。它在$q = p^3$处为$0$，值为$p^4 - \frac34 p^4 = \frac{p^4}{4} = H(p)$。
:::

::: solution exr:phj-outside-disc
圆上的斜率垂直于圆，长度为$1$，所以在点$y$处它是$y$或$-y$。特征是直线$x = (1 + s)y$或$x = (1 - s)y$，其中$u = s$。这给出$u = |x| - 1$或$u = 1 - |x|$。在$|x| \ge 1$上恰有两个$C^2$类的解。事实上，$\nabla u(y) \cdot y$在圆上连续，只取$1$和$-1$，所以符号不变。于是@prop:phj-characteristics在每条射线上确定$u$，因为斜率为$\pm y$的特征正是这条射线，无论$s$取正还是取负，并且它保持在区域内。
:::

::: solution exr:phj-parabola-data
我们在$y$上最小化$\frac{(x - y)^2}{2t} + y^2$。导数是$\frac{y - x}{t} + 2y$，它在$y = \frac{x}{1 + 2t}$处为$0$。于是$x - y = \frac{2tx}{1 + 2t}$，并且
$$ u = \frac{2tx^2}{(1 + 2t)^2} + \frac{x^2}{(1 + 2t)^2} = \frac{x^2}{1 + 2t} . $$
检查：$u_t = -\frac{2x^2}{(1 + 2t)^2}$和$\frac12 (u_x)^2 = \frac12 \cdot \frac{4x^2}{(1 + 2t)^2}$。由于当$|y|$时函数趋于$\infty$，最小值存在。Lipschitz条件只用来限制最小值点所在的范围。
:::

::: solution exr:phj-exponential
在轴上$u = 1$，$u_x = 0$，所以$u_y = 1$或$u_y = -1$。由@thm:phj-local，每种选择都在轴上一个点的附近给出一个解。函数$v = \log u$在轴附近有定义，因为那里$u > 0$，且$\nabla v = \frac{\nabla u}{u}$。所以$|\nabla v| = 1$，在轴上$v = 0$。解为$v = \pm y$，以及$u = e^y$或$u = e^{-y}$。共有两个。
:::

::: solution exr:phj-clairaut-plane
1. 平面的梯度是 $(a, b)$，$xa + yb + f(a, b)$是 $u$。
2. 条件@eq:phj-envelope就是$(x, y) = -\nabla f(a, b)$。对于第一个$f$，它给出$(a, b) = (x, y)$和$u = x^2 + y^2 - \frac12 (x^2 + y^2) = \frac12 (x^2 + y^2)$。对于第二个$f$，令$w = \sqrt{1 + a^2 + b^2}$。则$(x, y) = -\frac{(a, b)}{w}$，所以$1 - x^2 - y^2 = \frac{1}{w^2}$，并且
$$ u = -\frac{a^2 + b^2}{w} + w = \frac1w = \sqrt{1 - x^2 - y^2} . $$
这些平面是单位球体上半部分的切平面。
:::

::: solution exr:phj-smooth-duality
对固定的$q$，函数$p \cdot q - H(p)$连续，且当$|p| \to \infty$时趋于$-\infty$，所以它有最大点$p$。那里$DH(p) = q$。所以$DH$是满射。它是单射，因为对$p \ne r$
$$ (DH(p) - DH(r)) \cdot (p - r) = \int_0^1 (p - r) \cdot D^2H(r + s(p - r))(p - r) \, ds > 0 . $$
矩阵$D^2H$可逆，因此其逆矩阵$P$属于类别$C^1$（@thm:inverse-function）。现在$L(q) = P(q) \cdot q - H(P(q))$。我们求导：
$$ L_{q_i} = P_i + \sum_k \big( q_k - H_{p_k}(P) \big) \frac{\partial P_k}{\partial q_i} = P_i , $$
因为$DH(P(q)) = q$。所以$DL = P$，$L$属于$C^2$类，且$D^2L(q) = D^2H(P(q))^{-1}$又是正定的。所以$L$是凸的。它是超线性的，因为对每个$M > 0$有$L(q) \ge M|q| - \max_{|p| = M} H(p)$。因此对固定的$p$，$p \cdot q - L(q)$在$q$上有最大值。那里$p = DL(q) = P(q)$，所以$q = DH(p)$，其值为$p \cdot q - (p \cdot q - H(p)) = H(p)$。第2部分在$q = DH(p)$（@prop:ext-convex-tangent）下成立，因为$H$是凸的。
:::

::: solution exr:phj-ellipse
设$\gamma = (a\cos\theta, b\sin\theta)$，$w = \sqrt{a^2\sin^2\theta + b^2\cos^2\theta}$为$\gamma'$的长度。内向单位法向量是$-\frac1w (b\cos\theta, a\sin\theta)$，曲率是$\frac{ab}{w^3}$。所以焦点是
$$ \gamma - \frac{w^2}{ab}(b\cos\theta, a\sin\theta) = \Big( \frac{a^2 - w^2}{a}\cos\theta , \; \frac{b^2 - w^2}{b}\sin\theta \Big) = \Big( \frac{a^2 - b^2}{a}\cos^3\theta , \; -\frac{a^2 - b^2}{b}\sin^3\theta \Big) . $$
它满足$(aX)^{2/3} + (bY)^{2/3} = (a^2 - b^2)^{2/3}$。沿法线到曲线的距离是$\frac{w^3}{ab}$，在$\sin\theta = 0$处最小，最小值为$\frac{b^2}{a}$。所以第一个焦点是$\big( {\pm\frac{a^2 - b^2}{a}}, 0 \big)$。对于$a = 2$，$b = 1$，距离是$\frac12$，点是$(\pm\frac32, 0)$，即粗线段的两端。
:::

::: solution exr:phj-lipschitz-slope
1. 对于每个$y$，值$tL(\frac{x - y}{t}) + g(y)$至多等于用$g_1$时的值。所以最小值具有相同的次序。
2. 设$r = |x - y| > 0$和$y' = y + \lambda(x - y)$满足$0 < \lambda < 1$。则$|x - y'| = (1 - \lambda)r$和$g(y') \le g(y) + K\lambda r$。由于$y$是极小点，
$$ \frac{r^2}{2t} + g(y) \le \frac{(1 - \lambda)^2r^2}{2t} + g(y) + K\lambda r . $$
所以$(2\lambda - \lambda^2)\frac{r^2}{2t} \le K\lambda r$。两边除以$\lambda r$，并令$\lambda \to 0$。这得到$\frac rt \le K$。
:::

::: solution exr:phj-steps
1. 对于$m = 1$，这就是定义。假设它对$m - 1$步成立。由@eq:phj-steps，取$s = t - \frac tm$得$u(x, t) = \min_{y_{m-1}} \big\{ \frac tm L\big( \frac mt (x - y_{m-1}) \big) + u(y_{m-1}, s) \big\}$。对于$u(y_{m-1}, s)$，我们代入步数为$m - 1$的公式，该步长是$\frac{s}{m - 1} = \frac tm$。
2. 一步：$u(0, 1) = \min_y \{ (y^2 - 1)^2 + 2|y| \}$。对于$r = |y| \le 1$，值是$1 + 2r(1 - r) + r^4 \ge 1$；对于$r \ge 1$，至少是$2$。所以$u(0, 1) = 1$，在$y = 0$处。两步时我们从$y_0 = 0$到$y_1 = \frac12$，再回到$0$。速度是$1$和$-1$，$L = 0$，且$g(0) = 0$。所以值是$0$，而且不能更小，因为$L$和$g$非负。这条路线的平均速度是$0$，且$L(0) = 1 > \frac12 L(1) + \frac12 L(-1)$。对于凸的$L$，转弯从不会有好处。
:::

::: solution exr:phj-stability
令$c = \sup |g - g_1|$，并假设它是有限的。则$g \le g_1 + c$。用$g_1 + c$的公式给出$v + c$。由@exr:phj-lipschitz-slope的第1部分（其证明对这里的每个$H$都成立），$u \le v + c$。交换$g$和$g_1$，得到$|u - v| \le c$。

设$H$属于$C^2$类，且一致凸。数据是带有距离$\sup |g - g_1|$的有界利普希茨函数$g$。解是在$t = 0$处有界、且具有@thm:phj-unique中性质2和3的利普希茨函数。它们之间的距离是$\sup |u - v|$在$\mathbb{R}^n \times [0, \infty)$上的上确界，由上界可知该上确界有限。对每个$g$，恰有一个解；并且由上界可知，该解连续地依赖于$g$。
:::

::: solution exr:phj-semiconcave-data
设$y$是$u(x, t)$的最小点。对$x + z$我们取$y + z$，对$x - z$我们取$y - z$。三个速度都是$\frac{x - y}{t}$，所以含$L$的项相互抵消：
$$ u(x + z, t) - 2u(x, t) + u(x - z, t) \le g(y + z) - 2g(y) + g(y - z) \le C|z|^2 . $$
这里不需要给出$L$的上界，因此$H$不必是一致凸的。在@prop:phj-semiconcave中，三条路径都从同一个$y$出发，而$H$的凸性给出这个界。
:::

::: solution exr:phj-oscillator
方程是$x' = p$和$p' = -x$。取$x(0) = \xi$和$p(0) = g'(\xi) = 0$，得到$x = \xi\cos t$和$p = -\xi\sin t$。该值满足$z' = p^2 - H = \frac12 (p^2 - x^2) = -\frac12 \xi^2\cos 2t$，所以$z = -\frac14 \xi^2\sin 2t = -\frac12 \xi^2\sin t\cos t$。由$\xi = \frac{x}{\cos t}$，这成为
$$ u(x, t) = -\tfrac12 x^2\tan t . $$
验证：$u_t = -\frac{x^2}{2\cos^2 t}$和$\frac12 (u_x^2 + x^2) = \frac12 x^2(\tan^2 t + 1) = \frac{x^2}{2\cos^2 t}$。在$t = \frac\pi2$处，所有特征线交于$x = 0$，并且对每个$x \ne 0$都有$u(x, t) \to -\infty$。对所有$x$，光滑解都在同一时刻终止。
:::

::: solution exr:phj-many-solutions
1. $u_m(x, t) = \min(0, m|x| - m^2t)$。在它为负且$x \ne 0$处，有$u_t = -m^2$和$u_x = \pm m$。在$|x| > mt$处，它为$0$。其余点位于三条半直线上。它满足$u_m(x, 0) = 0$条件下的利普希茨条件。
2. 几乎处处有$u_t = -(u_x)^2 \le 0$。由富比尼定理，对几乎每个$x$，这对几乎每个$t$都成立。对于这样的$x$，利普希茨函数$u(x, \cdot)$等于其导数的积分（@thm:ldiff-ftc），因此$u(x, t) \le u(x, 0) = 0$。这些$x$是稠密的，并且$u$连续，所以$u \le 0$处处成立。
:::

::: solution exr:phj-hamilton1828
1. 若$\nu = \nabla V$且$V \in C^2$，则$D\nu = D^2V$是对称的。若$D\nu$是对称的，则$\nu$是球上的闭场，而@thm:poincare-lemma给出势函数$V$。它属于$C^2$类，因为它的梯度属于$C^1$类。于是$|\nabla V| = |\nu| = 1$。由@prop:phj-characteristics和$F = \frac12 (|p|^2 - 1)$，特征满足$x' = p$和$p' = 0$。所以它们是沿方向$\nu(x)$的直线，并且$\nu$在每条直线上为常数。
2. 设$w(x) \in S$是到达$x$的光线的反射点。假设$w$属于$C^1$类。于是$V(x) = |w - O| + |x - w|$，其中$e = \frac{w - O}{|w - O|}$和$e' = \frac{x - w}{|x - w|}$。对向量$h$，令$\dot w = Dw(x)h$，它与$S$相切。$V$沿方向$h$的导数为
$$ e \cdot \dot w + e' \cdot (h - \dot w) = e' \cdot h + (e - e') \cdot \dot w = e' \cdot h , $$
因为$e - e'$是$S$的法向量。所以$\nabla V = e'$。
3. 要找的命题是：反射光线与曲面$V = \text{constant}$正交。请把哈密顿的推导方式与第2部分比较一下。
:::

::: solution exr:phj-hopf1965
1. 在$x$中，梯度是$p$；在$t$中的导数是$-H(p)$。
2. 对所有$y$和$p$，有$tL(\frac{x - y}{t}) \ge p \cdot (x - y) - tH(p)$和$g(y) \ge p \cdot y - G(p)$。它们之和为$\ge p \cdot x - G(p) - tH(p)$。因此，对每个$p$，霍普夫-拉克斯值至少等于右端。现设$y$是最小点，$q = \frac{x - y}{t}$且$p = \nabla g(y)$。由于$g$是凸函数，对所有$r$有$g(r) \ge g(y) + p \cdot (r - y)$，所以$G(p) = p \cdot y - g(y)$。我们断言$L(q) + H(p) = p \cdot q$。设$q'$是一个向量，并令$0 < \lambda < 1$。在点$y - \lambda t(q' - q)$处，速度为$q + \lambda(q' - q)$。在$y$处取最小值，再结合$L$的凸性，得到
$$ \lambda t \big( L(q') - L(q) \big) \ge tL(q + \lambda(q' - q)) - tL(q) \ge g(y) - g\big( y - \lambda t(q' - q) \big) . $$
除以$\lambda t$，再令$\lambda \to 0$，得$L(q') - L(q) \ge p \cdot (q' - q)$。所以$p \cdot q - L(q)$是$p \cdot q' - L(q')$的最大值，即$H(p)$。取这个$p$时，两个不等式都取等号。
3. 要说的是：虽然$H$不是凸的，该公式仍在几乎每一点给出解。主要步骤很短。设$u$在$(x, t)$处可微，并设$p$是在该点取得最大值的点。函数$p \cdot x' - G(p) - t'H(p)$不超过$u(x', t')$，且在$(x, t)$处取等号。因此两者在该点的导数相同，即$\nabla u = p$和$u_t = -H(p)$。
:::

::: solution exr:phj-points
`examples/N9/hopflax/hopflax.go`中的程序`Distance`给出这些数值。

| $h$ | 最大误差 | 误差除以 $h \lvert\log h\rvert$ | 轮数 |
| --- | --- | --- | --- |
| $\frac{1}{20}$ | $0.0341$ | $0.228$ | $3$ |
| $\frac{1}{40}$ | $0.0221$ | $0.239$ | $3$ |
| $\frac{1}{80}$ | $0.0136$ | $0.249$ | $3$ |
| $\frac{1}{160}$ | $0.0082$ | $0.258$ | $3$ |

误差比某个$h$的倍数略大，与只有一个源时相同。轮数不会增加，最后一轮只是确认没有任何变化。误差在$x_1 = 0.54$附近的下边缘处最大；那里离各源较远，并接近两个源到该点等距的那条线。
:::

::: solution exr:phj-lean
$p - q$的范数平方非负，`norm_sub_sq_real`将其展开。

```lean
import Mathlib.Analysis.InnerProductSpace.Basic
import Mathlib.Tactic.Linarith

theorem young_half {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (p q : E) : inner ℝ p q ≤ ‖p‖ ^ 2 / 2 + ‖q‖ ^ 2 / 2 := by
  have h := norm_sub_sq_real p q
  linarith [sq_nonneg ‖p - q‖]
```
:::
