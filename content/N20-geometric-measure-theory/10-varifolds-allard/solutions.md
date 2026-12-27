---
title: 答案与解法
---

## 自我检测

::: answer chk:vrfd-opening
1. 当我们将平面旋转$72°$时，总长度不变，因此它是$0$，且星形处于平衡状态。但这并非最短网络。相邻线段之间的夹角为$72°$，小于$120°$，引入一个新的三叉点可使网络更短。甚至五边形的四个边也都更短：$4 \cdot 2 \sin 36° = 4.7023 < 5$。
2. 两个夹角为$90°$的单位向量之和的长度为$\sqrt2$。第三个向量方向相反。因此，$u_1 + u_2 + u_3$的长度为$\sqrt2 - 1$，指向直角，沿其角平分线方向。通过@eq:vrfd-three-rate沿此方向移动$p$，会使长度减小。
3. 小圆与对角线相交四次。这是一个偶数，因此转过一圈后，我们处于起始时的同一侧。两个相对的扇区构成一组。
:::

::: answer chk:vrfd-varifolds
1. 它是$\sqrt2$，因为正方形是$2 \sin^2 90° = 2$。这是两条线段的最大值，因为$2 \sin^2 \beta \le 2$。
2. 每条折线的长度是$\sqrt{1 + a^2}$，因此极限具有这个质量。
3. 它在$\mathbb{R}^2 \times \mathbf{G}(2, 1)$上是一个Radon测度，因此是一个变流体。它不是可测的。承载权重的集合是$I$，其切向是水平的。
:::

::: answer chk:vrfd-first-variation
1. 对于$X = e$来说是$0$。对于$X = \zeta e$，导数是$DX = e \otimes \nabla \zeta$，因此$\operatorname{div}_S X = \nabla \zeta \cdot P_S e$。
2. 让$\tau$从左到右，让$p$为中间的点。由@eq:vrfd-segment可知，左半部分得到$2 X(p) \cdot \tau$，右半部分得到$-X(p) \cdot \tau$。总和是$X(p) \cdot \tau$。向左移动会使重的一半变短。
3. 我们有$\delta V(X) = 2 \int x \cdot X \, d\mathcal{H}^2$。对于指向球内的场，这是负值，面积减小。
:::

::: answer chk:vrfd-monotonicity
1. 函数$\gamma$是非增函数，因此当$r$增大时，$\gamma(\frac{|y|}{r})$不会减小。因子$q$非负。
2. 若$0$不在支撑集中，密度为$0$。否则由@cor:vrfd-density的第 3 部分，密度至少为$1$，由第 1 部分至多为$1.9$。它不必是整数。一个平面的密度为$1$，三个半平面的密度为$\frac32$。
3. $B(x, r)$的质量在小$r$时为$\pi r^2$，且为$\frac{\pi r^2}{2r} \to 0$。因此密度是$0$。对于在内部具有紧支集的$X$，以及单位向量$\tau \in S$，有$\delta V(X) = \int_D \partial_\tau (X \cdot \tau) = 0$。所以$V$在那里是驻点。
:::

::: answer chk:vrfd-compactness
1. 质量是正函数的积分，该函数与$S$无关，且测度为正。因此在极限过程中不可能有抵消。周长是向量测度$D1_E$的总变分，而在相反方向的法向量会相互抵消。
2. 平面 $T$，重数为 $2$。
3. 第一个变分的上界。由@ex:vrfd-zigzag-variation知为$(2k-1)\sqrt2 + 2$，这并未有界。
:::

::: answer chk:vrfd-excess
1. 在场$|\delta V(X)| \le \Lambda \int |X| \, d\lVert V \rVert$的界$X = \varphi^2 w$内。对于阶梯的竖直段不存在这样的界。
2. 质量的上界不成立。质量约为 $2 \omega_m r^m$。声明3不成立，因为球体 $B(y, \frac r8)$ 同时包含两个平面的部分。
3. 数字$\eta$指出哪些点是好的，其他点的权重至多为$\frac C\eta E$。在第3步中，这必须小于半径为$\varepsilon_1$的球的权重。因此，$\delta$依赖于$\eta$和$\varepsilon_1$。声明中的常数$C$可能不依赖于$h$，所以$\eta$可能不依赖于$\varepsilon_1$。
:::

::: answer chk:vrfd-allard
1. 在一个小球中，$f$的图像接近于$a l$的图像。其斜率$a \, DH(0)$不会随着$\theta$而变小。相对于$T$，过剩部分始终接近$a^2 |DH(0)|^2$的倍数。相对于$T'$，只剩下斜率的变化。
2. 证明@thm:vrfd-decay时选择$\theta$与$(2 C_2 + 1) \theta^2 \le \theta^{2 \alpha}$。对于$\alpha = 1$，并不存在这样的$\theta$。
3. 是的，商$\frac{\lVert V \rVert(B(0, r))}{\omega_m r^m}$在$r \to 0$时趋近于$1$。因此，@thm:vrfd-allard-mass适用于一个小球$B(0, r)$，其中$\Lambda = 0$成立。
:::

::: answer chk:vrfd-singular
1. 若我们将$V$除以函数$g(x)$，则第一变分变为$\int \frac1g \operatorname{div}_S X \, dV$，且它无界。当取常数$k$时，向量$\vec H$保持不变。
2. 奇点集是 $\{0\}$。以 $0$ 为中心的扩张将 $V$ 映射到自身，因此 $V$ 是 $0$ 处唯一的切变fold。
3. 是的，依据第三个答案中对@thm:vrfd-allard的论证。
:::

::: answer chk:vrfd-computing
1. 总和是 $\frac12 N \times \big( (c - b) + (a - c) + (b - a) \big) = 0$。三个顶点可以同时移动相同的向量，此时面积不变。
2. 梯度在开始时为$0$。因此，步骤3立即返回对角线，长度为$2 \sqrt2$。
3. 细胞列表永远不会改变，因此在每一步中表面都是一根管子。当颈部的一个三角形小于$\sigma$时，程序就会停止。要得到两个圆盘，就必须割开颈部并封闭两个孔。
:::

## 练习题

::: solution exr:vrfd-position
对于$X(y) = y$，导数是单位矩阵，所以$\operatorname{div}_S X = \operatorname{tr} P_S = m$。对于$X(y) = Ay$，它是$\operatorname{tr}(P_S A)$，在每一点都相同。
:::

::: solution exr:vrfd-segment
设 $\ell = |b - a|$。切线是 $S = \mathbb{R}\tau$ 在每一个点，且 $\operatorname{div}_S X = \tau \cdot DX \tau$。这是函数 $s \mapsto \tau \cdot X(a + s \tau)$ 在点 $a + s \tau$ 的导数。所以
$$ \delta \mathbf{v}(M)(X) = \int_0^\ell \frac{d}{ds} \big( \tau \cdot X(a + s\tau) \big) \, ds = \tau \cdot X(b) - \tau \cdot X(a) . $$
:::

::: solution exr:vrfd-five-rays
设$\theta$为第一条射线的权重。向量$e_2$和$-e_2$相互抵消。其余两个向量的和为$-\sqrt2 e_1$。由@eq:vrfd-balance可知，变分场是平稳的，当且仅当$\theta = \sqrt2$成立。

在$B(0, r)$中，每条射线的长度为$r$，且$\omega_1 r = 2r$。因此，在$0$处的密度是权重之和的一半，即$\frac{4 + \sqrt2}{2} = 2.7071$。
:::

::: solution exr:vrfd-cone-density
顶点到边缘距离为$r$、底面半径为$r \sin \beta$的圆锥，其面积为$\pi r \cdot r \sin \beta$。这是$M \cap B(0, r)$的面积。因此$0$处的密度为$\sin \beta < 1$。

变分场是积分的，且$0$位于其支撑内。如果它是静止的，那么根据@cor:vrfd-density的第3部分，在$0$处的密度至少为$1$。因此它不是静止的。但质量之比仍然是常数，因为每一个切平面都包含指向$0$的方向。
:::

::: solution exr:vrfd-line
集合$\mathbf{G}(1, 1)$只有一个点，因此$V$由它的权重$\mu$给出。条件$\delta V = 0$表示：对任意$\zeta \in C_c^1(U)$，都有$\int \zeta' \, d\mu = 0$。

取$\chi \in C_c(U)$满足$\int \chi \, dx = 1$，并令$c = \int \chi \, d\mu$。对于$g \in C_c(U)$，函数$g - (\int g \, dx) \chi$的积分为$0$，因此它是某个函数$\zeta \in C_c^1(U)$的导数。由此得$\int g \, d\mu = c \int g \, dx$。所以$\mu$等于$c$乘以勒贝格测度，并且$c \ge 0$，因为$\mu \ge 0$。
:::

::: solution exr:vrfd-far-line
直线落在$B(x, \sigma)$内的部分长度为$2l$，其中$l = \sqrt{\sigma^2 - d^2}$，而球$B(x, \rho)$与该直线不相交。因此该比值增加$\frac{2l}{\sigma}$。

再看另一边。设$t$为从紧挨着$x$的点算起的弧长。$y - x$中垂直于直线的部分长度为$d$，并且$|y - x|^2 = d^2 + t^2$。取$m = 1$时，积分@eq:vrfd-increase为
$$ \int_{-l}^{l} \frac{d^2}{(d^2 + t^2)^{3/2}} \, dt = \Big[ \frac{t}{\sqrt{d^2 + t^2}} \Big]_{-l}^{l} = \frac{2l}{\sigma} . $$
:::

::: solution exr:vrfd-no-compact
假设支撑集$M$是紧的。选取$\chi \in C_c^1(\mathbb{R}^n)$，使得它在$M$的一个邻域内满足$\chi = 1$，并令$X(y) = \chi(y) y$。则由@exr:vrfd-position，在$M$上$\operatorname{div}_S X = m$。所以$0 = \delta V(X) = m \lVert V \rVert(\mathbb{R}^n)$，并且$V = 0$。
:::

::: solution exr:vrfd-hull
设$\overline{B}(z, R)$为包含$K$的闭球，并设$R' > R$。取定义在$\mathbb{R}$上的$C^1$函数$h$，它单调不减，对$t \le R'^2$有$0$，对$t > R'^2$为正。令$w = y - z$，$X(y) = h(|w|^2) w$。将$X$乘以$C_c^1(\mathbb{R}^n)$中的一个函数，该函数在$M$附近等于$1$。这不改变$X$在$M$附近的值，并且乘积的支撑集是$\mathbb{R}^n \setminus K$的紧子集。

$X$的导数是$h \cdot 1 + 2 h' \, w \otimes w$。因此在$M$上
$$ \operatorname{div}_S X = m h(|w|^2) + 2 h'(|w|^2) \, |P_S w|^2 \ge m h(|w|^2) . $$
它的积分是$\delta V(X) = 0$。因此对几乎每个$y$，都有$h(|y - z|^2) = 0$，并且$\lVert V \rVert$在$\overline{B}(z, R')$之外没有质量。令$R' \to R$，则$M \subset \overline{B}(z, R)$。这对所有包含$K$的闭球都成立，而它们的交集是凸包。
:::

::: solution exr:vrfd-sphere
设$m = n - 1$，并设$\tau_1, \dots, \tau_m$为在每一点处都正交归一的切向量场。由球面上的$\tau_i \cdot y = 0$可得$D_{\tau_i} \tau_i \cdot y = - \tau_i \cdot \tau_i = -1$。在$y$处的法线以$\frac yR$为单位向量。因此$D_{\tau_i} \tau_i$的法向分量是$- \frac{y}{R^2}$，总和为
$$ \vec H = - \frac{(n - 1) \, y}{R^2} , \qquad |\vec H| = \frac{n - 1}{R} . $$

设$A$为这个球面的面积。当$X(y) = y$接近球面时，@eq:vrfd-mean-curvature的左边是$\int \operatorname{div}_S X = (n - 1) A$，右边是$\int \frac{n - 1}{R^2} |y|^2 = (n - 1) A$。
:::

::: solution exr:vrfd-many-planes
设$T = \mathbb{R}^2 \times \{0\}$。对$\psi \in C_c(\mathbb{R}^3 \times \mathbf{G}(3, 2))$，我们有一个黎曼和：
$$ \int \psi \, dV_k = \frac1k \sum_{i=1}^k \int_{\mathbb{R}^2} \psi \big( (z, \tfrac ik), T \big) \, dz \to \int_0^1 \int_{\mathbb{R}^2} \psi \big( (z, t), T \big) \, dz \, dt . $$
所以 $V = \mu \otimes \delta_T$，其中 $\mu$是层 $0 < x_3 < 1$中的体积。

变分场$V$是平稳变分场（@thm:vrfd-compactness）的极限，因此是平稳的。但它不是可求长的。半径为$r$的球至多有权重$\frac43 \pi r^3$，因此密度$\Theta^2$处处为$0$，而可求长变分场在几乎每一点处的密度为正。在@thm:vrfd-rectifiability中，关于密度的假设不成立。在@thm:vrfd-integral-compactness中，变分场必须是整的，而$V_k$的重数为$\frac1k$。
:::

::: solution exr:vrfd-union
一阶变分对变分场是线性的：$\delta(V + W)(X) = \delta V(X) + \delta W(X)$。因此，两个平稳变分场之和仍然是平稳的。

对并集来说，这一点不成立。设$u_1, u_2, u_3$为平面内的单位向量，其和为$0$。设$M_1$为以这三个向量为方向的三条射线，并设$M_2 = \mathbb{R} u_1$。这两个变分场都是平稳的。它们的并集由方向为$u_1, u_2, u_3, -u_1$的四条射线组成。这些向量的和为$-u_1 \ne 0$不为零，因此由@eq:vrfd-balance，并集不是平稳的。向量和$\mathbf{v}(M_1) + \mathbf{v}(M_2)$在公共射线上重数为$2$，而并集在那里只有$1$。
:::

::: solution exr:vrfd-minimal-equation
场$\frac{\nabla u}{W}$属于$C^1$类，其散度为$0$。将函数$\varphi^2 (u - c) \in C_c^1(B(0, r))$乘入，并分部积分：
$$ 0 = \int \frac{\nabla u}{W} \cdot \nabla \big( \varphi^2 (u - c) \big) \, dx = \int \varphi^2 \frac{|\nabla u|^2}{W} \, dx + 2 \int \varphi (u - c) \frac{\nabla u \cdot \nabla \varphi}{W} \, dx . $$
设$A$为要证的左边。由柯西-施瓦茨不等式，
$$ A \le 2 \int \frac{\varphi |\nabla u|}{\sqrt W} \cdot \frac{|\nabla \varphi| \, |u - c|}{\sqrt W} \, dx \le 2 A^{1/2} \Big( \int |\nabla \varphi|^2 \, \frac{(u - c)^2}{W} \, dx \Big)^{1/2} . $$
若$A = 0$，则无需证明。否则除以$A^{1/2}$，再开平方。
:::

::: solution exr:vrfd-best-plane
设 $\mu = \lVert V \rVert$。由 @eq:vrfd-plane-distance
$$ r^m E(x, r, T) = 2m \, \mu(B(x, r)) - 2 \operatorname{tr}(Q P_T) . $$
因此，当$\operatorname{tr}(Q P_T)$最大时，这个超出量最小。矩阵$Q$是对称的。设$v_1, \dots, v_n$为特征值分别是$q_1 \ge \dots \ge q_n$的一组标准正交特征向量。则$\operatorname{tr}(Q P_T) = \sum_k q_k c_k$成立，其中$c_k = |P_T v_k|^2$。这些数$c_k$都在$[0, 1]$中，且它们的和为$\operatorname{tr} P_T = m$。所以可能的最大值是$q_1 + \dots + q_m$，由$v_1, \dots, v_m$张成的平面达到这个值。

*三条线段。* 设$u_1, u_2, u_3$为单位向量。则$Q = r \sum_i u_i \otimes u_i$。这个矩阵在旋转$120°$后不变，所以它是单位矩阵的倍数。它的迹是$3r$，所以两个特征值都是$\frac32 r$，每条直线都是最佳直线，并且
$$ E(x, r, T) = \frac1r \Big( 2 \cdot 3r - 2 \cdot \frac32 r \Big) = 3 . $$
:::

::: solution exr:vrfd-rectangle
程序运行结束时，对于（a）中的列表，线段长度为$3.2321$，左侧有一个节点，右侧有一个节点；对于（c）中的列表，线段长度为$3.5981$。

*公式。* 在第一个网络中，斜线段的高为$\frac12$，因此每条斜线段的长度为$\frac{1}{\sqrt3}$，水平跨度为$\frac{1}{2 \sqrt3}$。中间线段的长度为$w - \frac{1}{\sqrt3}$。因此当$w > \frac{1}{\sqrt3}$时该网络存在，其总长度为$w + \sqrt3$。第二个网络就是把第一个网络用于宽为$1$、高为$w$的矩形。它在$1 > \frac{w}{\sqrt3}$时存在，其总长度为$1 + \sqrt3 w$。

两者都在$\frac{1}{\sqrt3} < w < \sqrt3$时存在。它们的长度之差是$(1 + \sqrt3 w) - (w + \sqrt3) = (\sqrt3 - 1)(w - 1)$。所以，当$w > 1$时第一个网络更短，当$w < 1$时第二个网络更短，而对于正方形两者相等。较短网络中的那一段与长边平行。
:::

::: solution exr:vrfd-isoperimetric
*第一部分。* 取向量场$X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$，使其在$M$附近满足$X(y) = y$。那么由$\vec H = 0$，在$M$上$\operatorname{div}_S X = m$。关系@eq:vrfd-smooth给出
$$ m A = \int_{\partial M} y \cdot \nu \, d\mathcal{H}^{m-1} \le R L , $$ {#eq:vrfd-area-length}
因为$\partial M$上有$|y| = R$和$|\nu| = 1$。等号成立当且仅当$\partial M$上有$y \cdot \nu = R$，也就是$\nu = \frac yR$。因此$M$与球面成直角相交。经过$0$的平面圆盘具有这一性质。悬链面的$x_1^2 + x_2^2 = \cosh^2 x_3$部分也具有这一性质，其中$|x_3| \le z_0$，且$z_0 \tanh z_0 = 1$。

*第二部分。* $M$的边界在球面上。因此，$\mathbf{v}(M)$是开球$B(0, R)$中的平稳整变分场，并且$0$在它的支撑集内。由@eq:vrfd-lower-mass取$\Lambda = 0$，我们得到$A \ge \omega_m R^m$。所以$R \le (\frac{A}{\omega_m})^{1/m}$，而第一部分给出
$$ L \ge \frac{m A}{R} \ge m \, \omega_m^{1/m} A^{1 - \frac1m} . $$
:::

::: solution exr:vrfd-lean
由$w = -(u + v)$得$|u + v| = |w| = 1$。所以$1 = |u + v|^2 = |u|^2 + 2 \, u \cdot v + |v|^2 = 2 + 2 \, u \cdot v$，且$u \cdot v = -\frac12$。Lean 的证明步骤相同。由对称性，其他两组也成立。

```lean
import Mathlib.Analysis.InnerProductSpace.Basic

variable {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]

/-- Two of three unit vectors with the sum `0` have the inner product `-1/2`. -/
theorem inner_eq_neg_half {u v w : E} (hu : ‖u‖ = 1) (hv : ‖v‖ = 1) (hw : ‖w‖ = 1)
    (h : u + v + w = 0) : inner ℝ u v = -1 / 2 := by
  have h1 : ‖u + v‖ = 1 := by
    rw [eq_neg_of_add_eq_zero_left h, norm_neg, hw]
  have h2 := norm_add_sq_real u v
  rw [h1, hu, hv] at h2
  linarith
```
:::

::: solution exr:vrfd-density-limit
设$\mu_j = \lVert V_j \rVert$，$\mu = \lVert V \rVert$。由@thm:vrfd-compactness，$V$的平均曲率也以$\Lambda$为界。设$\overline{B}(x, 2r) \subset U$，$0 < s < r$。当$j$足够大时，有$|x_j - x| < s$，而@cor:vrfd-density的第一部分给出
$$ \Theta^m(\mu_j, x_j) \, \omega_m r^m \le e^{\Lambda r} \mu_j(B(x_j, r)) \le e^{\Lambda r} \mu_j \big( \overline{B}(x, r + s) \big) . $$
对$j \to \infty$取上极限。由@eq:vrfd-weights-limit，右边的上极限至多为$e^{\Lambda r} \mu(\overline{B}(x, r + s))$。现在令$s \to 0$。闭球收缩到$\overline{B}(x, r)$，因此
$$ \limsup_j \Theta^m(\mu_j, x_j) \le e^{\Lambda r} \, \frac{\mu(\overline{B}(x, r))}{\omega_m r^m} . $$
对于$r \to 0$，右边趋近于$\Theta^m(\mu, x)$。

*严格不等式。* 取@ex:vrfd-two-planes中的两个平面和$x_j = (0, 0, \frac1j)$。在$x_j$处的密度为$1$，而极限在$0$处的密度为$2$。
:::

::: solution exr:vrfd-harmonic-decay
设$w$为函数$\partial_i h - \partial_i h(0)$之一。它在闭单位球$B$附近是调和的，且满足$w(0) = 0$。$\nabla h - \nabla l$的分量就是这些函数。因此，只需证明$w^2$的不等式，并对$i$求和。我们可以假设$w$并非处处等于$0$。

*球面上的积分。* 对$r, s \in (0, 1]$，设$S(r, s) = \int_{\partial B} w(r\xi) w(s\xi) \, d\mathcal{H}^{m-1}(\xi)$。函数$z \mapsto w(rz)$和$z \mapsto w(sz)$在$B$附近是调和的。函数$w(sz)$沿$\xi \in \partial B$处外法向的导数是$s \frac{\partial}{\partial s} w(s\xi)$。因此这两个函数的格林公式给出
$$ s \, \frac{\partial S}{\partial s} = r \, \frac{\partial S}{\partial r} . $$
作为$\log r$和$\log s$的函数，积分$S$的两个偏导数相等。因此它只依赖于二者的和：$S(r, s) = F(rs)$，其中$F$是$(0, 1]$上的连续函数。

*凸性。* 数值$\varphi(r) = F(r^2)$是$w(r\xi)^2$在$\partial B$上的积分。它为正数。若对某个$r$有$0$，则由最大值原理，在半径为$r$的球内有$w = 0$，且在整个$B$上成立，因为$w$是解析函数。由柯西-施瓦茨不等式得$F(rs)^2 \le F(r^2) F(s^2)$。因此连续函数$g(t) = \log F(e^t)$在$(-\infty, 0]$上是凸函数。由$w(0) = 0$可得$|w(z)| \le C |z|$和$F(r^2) \le C' r^2$。所以凸函数$g(t) - t$在$t \to -\infty$上有上界。这样的函数不会减小。故$\frac{F(t)}{t}$不会减小，且
$$ \varphi(\theta r) \le \theta^2 \varphi(r) \qquad \text{for } 0 < r \le 1 . $$

*球。* 在极坐标中
$$ \int_{B(0, \theta)} w^2 \, dz = \theta^m \int_0^1 r^{m-1} \varphi(\theta r) \, dr \le \theta^{m+2} \int_0^1 r^{m-1} \varphi(r) \, dr = \theta^{m+2} \int_{B(0, 1)} w^2 \, dz . $$

*等号情形。* 若$h$是次数至多为$2$的多项式，则$w$是线性的，且$\varphi(\theta r) = \theta^2 \varphi(r)$。因此等号成立。反之，若命题中等号成立，则对每个$w$等号都成立，进而由连续性得$\varphi(\theta r) = \theta^2 \varphi(r)$对所有$r \in (0, 1]$成立。因此非减函数$\frac{F(t)}{t}$在$\theta^2 t$和$t$处对所有$t \le 1$取相同的值。它是常数$c$，且$S(r, s) = c \, rs$。令$a = \nabla w(0)$。将$S(r, s)$除以$s$，并令$s \to 0$。则得$\int_{\partial B} w(r\xi) \, (a \cdot \xi) = c r$。将此式除以$r$，并令$r \to 0$，得到$\int_{\partial B} (a \cdot \xi)^2 = c$。所以
$$ \int_{\partial B} \big( w(r\xi) - r \, a \cdot \xi \big)^2 \, d\mathcal{H}^{m-1}(\xi) = c r^2 - 2 c r^2 + c r^2 = 0 , $$
并且 $w(z) = a \cdot z$。因此所有 $\partial_i h$ 都是次数至多为 $1$ 的多项式，且 $h$ 的次数至多为 $2$。

*指数。* 对于斜率较小的图形，它与最佳平面的偏差接近左侧积分的一个倍数。因此，@thm:vrfd-decay中的因子$\theta^{2\alpha}$在一般情况下不可能优于$\theta^2$。调和函数$z_1^2 - z_2^2$恰好具有这个因子。@ex:vrfd-saddle的鞍点表现出相同的速率，$\log \frac{\cos x_2}{\cos x_1}$在@fig:vrfd-decay中的极小曲面也是如此。
:::
