---
title: 答案与解法
---

## 自我检测

::: answer chk:scon-opening
1. 它是$\{ \lvert x \rvert = 1, \, 0 < \lvert y \rvert < 1 \}$，即一个圆与去掉圆心的圆盘的乘积。面积是$2\pi \cdot \pi = 2\pi^2$。公式给出相同结果：$(2\pi)^2 \int_0^1 v \, dv = 2 \pi^2$。
2. 权重$(uv)^k$乘以$\lambda^{2k}$，长度乘以$\lambda$。曲面$M_\gamma$的维数是$2k + 1$，所以它的面积也以同样方式缩放。
3. 费用是$\int_0^1 v \, dv = \frac12$。这比$0.4714$大。因此这条线段不比对角线便宜。
:::

::: answer chk:scon-second-variation
1. 主曲率在轴周围为$\frac1R$，沿轴方向为$0$。因此$H = \frac1R$和$\lvert A \rvert^2 = \frac{1}{R^2}$。
2. 这里$A = 0$，所以@eq:scon-stability的左边是$0$。
3. 这里 $n = 6$，所以它稳定当且仅当 $c \le \frac94$。
:::

::: answer chk:scon-simons-identity
1. 在球面上，$\nu = x$是外法向量。函数$x_j$沿球面的梯度是$e_j - x_j x$，所以$\delta_i x_j = e_i \cdot e_j - x_i x_j$。因此$\Delta x_j = - \delta_i (x_i x_j) = -(\delta_i x_i) x_j = -(n-1) x_j$，且$\lvert A \rvert^2 = n - 1$。对于一般的$H$，证明给出$\Delta \nu_j = \delta_j H - \lvert A \rvert^2 \nu_j$。在球面上，$H$是常数，所以新项是$0$。
2. 沿径向的导数是$\delta_1 A_{1b} = - \frac1r A_{1b}$，且$A_{1b} = 0$，因为$\nu$在每条射线上是常数。
3. 左边是$0$，所以$\lvert \nabla A \rvert^2 = \lvert A \rvert^4$，也是一个常数。
:::

::: answer chk:scon-stable-cones
1. 只是在用到@lem:scon-cone-gradient时才成立。不等式@eq:scon-difference对每个稳定极小超曲面和每个紧支集的 Lipschitz 函数$\rho$都成立。
2. 它必须大于$\bigl( \frac{n-5}{2} \bigr)^2 = \frac94$。我们只有$2$。
3. 这里 $\frac{5-n}{2} = -1$。我们需要 $-1 < a < \sqrt2$ 和 $-\sqrt2 < b < -1$。例如 $a = 0$ 和 $b = -1.2$。
:::

::: answer chk:scon-regularity
1. 于是，降维定理在这个维数$k$下以$N = k$适用，它说明锥的奇点集是离散的。所以锥在顶点以外是光滑的，这正是@thm:scon-stable-cones所需要的。
2. 它是$0$，因为维数至多为$n - 8 < n - 7$。
3. 由第2部分，集合$\operatorname{sing} E$没有极限点。它是一个锥。若其中有非零点$x \ne 0$，就给出过$x$的整条射线，而射线上的每一点都是极限点。
:::

::: answer chk:scon-simons-cone
1. $\operatorname{div} \xi$的符号。在锥附近，它在$E$内为正，在外部为负。于是@eq:scon-flux的右边不被$C \varepsilon^{n-1}$控制。
2. 截断函数$\zeta_\varepsilon$去掉一个球。误差是$\lvert \nabla \zeta_\varepsilon \rvert$的积分，至多为$\frac{C}{\varepsilon} \cdot \varepsilon^n$，并趋于$0$。
3. 这里$s = 1$，$p = 0$，且$\lvert \nabla f \rvert = 1$。所以$\operatorname{div} \xi = 1 \cdot 1 \cdot 3 = 3$。事实上，在$y = 0$上$\xi = \frac{x}{\lvert x \rvert}$，而在$\mathbb{R}^4$中，这个场在那里的散度为$3$。
:::

::: answer chk:scon-bernstein
1. 若$x_n < u(x')$，则$x_n - t < u(x')$。所以对所有$t > 0$有$E - te \subset E$。缩放只改变$t$，而在$L^1_{\mathrm{loc}}$中的极限保持模零集的包含关系。
2. 法向量是$\nu = e_1$，所以$w = \nu \cdot e = 0$。这是情形2。
3. 于是矩阵$B$的特征值没有正的下界，且$v$不必有界。利乌维尔定理需要这两者。
:::

::: answer chk:scon-recent
1. 去掉顶点后它不完备，因为一条射线在有限时间内到达顶点。加上顶点后，它又不是光滑超曲面。
2. 乘积$M \times \mathbb{R}^2$。它完备、极小，且不是超平面。若$w > 0$在$M$上解$\Delta w + \lvert A \rvert^2 w = 0$，则同一个函数在乘积上也成立（@exr:scon-graphs-stable）。对于@fig:scon-foliation的曲面还有第二个原因：这个乘积通过@lem:mnsr-product界定一个极小化子。
3. 马泽、洪、李、王，以及乔多什、曼图利迪斯、舒尔策和王的结果。
:::

::: answer chk:scon-computing
1. 每条路径都是第一象限内的多边形，终点在坐标轴上，其费用按精确计算，取到舍入为止。所以它是取到下确界的曲线之一。
2. 不对。它只说明这个网格上没有更便宜的路径。第4步找到费用为$0.28281$的曲线。
3. 由@eq:scon-eigenvalue得$\lambda_1(R) = 4 - 5 + \bigl( \frac{\pi}{\log R} \bigr)^2$。当$\log R > \pi$时为负，即$R > e^\pi = 23.14$。
:::

## 练习题

::: solution exr:scon-torus-cone
这里$k = 1$，且$2 \omega_2 = 2\pi$。单位球内的部分属于$0 < t < \frac{1}{\sqrt2}$的对角线。由@prop:scon-weight得面积
$$ 4\pi^2 \int_0^{1/\sqrt2} t^2 \sqrt2 \, dt = 4 \pi^2 \cdot \frac{\sqrt2}{3 \cdot 2 \sqrt2} = \frac{2\pi^2}{3} = 6.5797 . $$
三维平盘的面积是$\frac{4\pi}{3} = 4.1888$，商是$\frac\pi2$。
:::

::: solution exr:scon-cylinder-sphere
对球面，全部$n - 1$个主曲率都等于$\frac1R$。所以$H = \frac{n-1}{R}$和$\lvert A \rvert^2 = \frac{n-1}{R^2}$。

在圆柱面上，$(x, y)$处的外法向量是$\bigl( \frac{x}{R}, 0 \bigr)$。沿球面的$p$个方向，其导数是该方向的$\frac1R$倍；沿$\mathbb{R}^q$的$q$个方向，导数为$0$。所以$H = \frac pR$和$\lvert A \rvert^2 = \frac{p}{R^2}$。
:::

::: solution exr:scon-plane
设$r = \lvert x \rvert$。该函数属于$C^1_c$类，且$A = 0$。梯度长度为$4 r (1 - r^2)$。取$\tau = r^2$，
$$ Q(\varphi) = 2\pi \int_0^1 16 r^2 (1 - r^2)^2 \, r \, dr = 16 \pi \int_0^1 \tau (1 - \tau)^2 \, d\tau = \frac{16 \pi}{12} = \frac{4\pi}{3} . $$
$t \varphi$在单位圆盘上的图形面积是$\int \sqrt{1 + t^2 \lvert \nabla \varphi \rvert^2}$。它在$t = 0$处的二阶导数是$\int \lvert \nabla \varphi \rvert^2$，是同一个数。
:::

::: solution exr:scon-diagonal-cost
对角线的费用是$\int_0^1 t^{2k} \sqrt2 \, dt = \frac{\sqrt2}{2k+1}$。在线段上$u = 1$，所以费用是$\int_0^1 v^k \, dv = \frac{1}{k+1}$。对角线更便宜当且仅当$\sqrt2 (k+1) < 2k+1$，即$\sqrt2 - 1 < (2 - \sqrt2) k$，或$k > \frac{1}{\sqrt2}$。这对每个$k \ge 1$都成立。
:::

::: solution exr:scon-catenoid-unstable
轮廓是高度$t$处距轴距离为$\cosh t$的曲线。它的曲率是$\frac{\cosh t}{(1 + \sinh^2 t)^{3/2}} = \frac{1}{\cosh^2 t}$。曲面法向量与水平面的夹角的余弦是$\frac{1}{\cosh t}$。所以沿圆方向的主曲率是$\frac{1}{\cosh t} \cdot \frac{1}{\cosh t}$。轮廓背离轴弯曲，而圆朝向轴弯曲，因此两个曲率异号。于是$H = 0$和$\lvert A \rvert^2 = \frac{2}{\cosh^4 t}$。

参数化对$t$和$\alpha$的导数互相垂直，且长度都是$\cosh t$。所以面积元是$\cosh^2 t \, dt \, d\alpha$。对于只依赖于$t$的函数$\varphi$，有$\lvert \nabla \varphi \rvert^2 = \frac{\varphi'^2}{\cosh^2 t}$，且
$$ Q(\varphi) = 2\pi \int_{\mathbb{R}} \varphi'^2 - \frac{2}{\cosh^2 t} \, \varphi^2 \, dt . $$
令$\varphi = 1$在$\lvert t \rvert \le 1$上，$\varphi = 2 - \lvert t \rvert$在$1 \le \lvert t \rvert \le 2$上，其他地方$\varphi = 0$。第一项给出$2$。第二项至少为$\int_{-1}^1 \frac{2}{\cosh^2 t} \, dt = 4 \tanh 1 = 3.046$。所以$Q(\varphi) < 0$。这个函数是紧支集的 Lipschitz 函数，12.2 节允许这类函数作为检验函数。悬链面不稳定。
:::

::: solution exr:scon-graphs-stable
设$\varphi \in C_c^1(M)$和$\eta = \varphi / w$。则$\nabla \varphi = \eta \nabla w + w \nabla \eta$和
$$ \lvert \nabla \varphi \rvert^2 = w^2 \lvert \nabla \eta \rvert^2 + \eta^2 \lvert \nabla w \rvert^2 + 2 w \eta \, \nabla w \cdot \nabla \eta = w^2 \lvert \nabla \eta \rvert^2 + \nabla w \cdot \nabla (w \eta^2) . $$
分部积分得 $\int_M \nabla w \cdot \nabla (w \eta^2) = - \int_M w \eta^2 \Delta w = \int_M \lvert A \rvert^2 \varphi^2$。因此 $Q(\varphi) = \int_M w^2 \lvert \nabla \eta \rvert^2 \ge 0$。

解$u$的图形由@thm:mnsr-graph-minimizes和@thm:mnsr-lipschitz-smooth可知是$C^\infty$类超曲面，并且极小。取上法向量的函数$w = \nu \cdot e_n = \frac{1}{\sqrt{1 + \lvert \nabla u \rvert^2}}$为正。由@eq:scon-translation可知它满足方程。
:::

::: solution exr:scon-product-cone
这些点是$r (a \sigma, b \tau)$，其中$r > 0$，$\sigma \in S^p$，$\tau \in S^q$。场$\nu = (b \sigma, -a \tau)$是单位场。因为$ab - ab = 0$，它垂直于射线，也垂直于两个球面的方向。在第一个球面的方向上，变化$\dot\sigma$使点移动$r a \dot\sigma$，法向量移动$b \dot\sigma$。所以有$p$个主曲率，等于$\frac{b}{ra}$。同样有$q$个主曲率，等于$-\frac{a}{rb}$，其中一个是$0$。所以
$$ H = \frac1r \Bigl( \frac{p b}{a} - \frac{q a}{b} \Bigr) , $$
且$H = 0$当且仅当$p b^2 = q a^2$。结合$a^2 + b^2 = 1$得$a = \sqrt{\frac{p}{p+q}}$和$b = \sqrt{\frac{q}{p+q}}$。
:::

::: solution exr:scon-product-curvature
由最后一个解 $\lvert A \rvert^2 = \frac{1}{r^2} \bigl( p \frac{b^2}{a^2} + q \frac{a^2}{b^2} \bigr)$。对于最小锥 $\frac{b^2}{a^2} = \frac qp$。因此括号为 $q + p$。
:::

::: solution exr:scon-seven
这里$n = p + q + 2 = 8$，且$c = p + q = 6$。由于$6 \le \frac{25}{4}$，由@prop:scon-cone-stability可知五个锥都稳定：$(p, q) = (1, 5), (2, 4), (3, 3), (4, 2), (5, 1)$。

答案并未说明其中哪些具有最小面积。稳定性只把圆锥与远离顶点的小扰动作比较。对于$p = q = 3$，第12.6节的场给出最小面积。对于其他圆锥，该场不是校准场，稳定性无法判定这个问题。
:::

::: solution exr:scon-hardy
在每条射线上令 $\varphi = r^{(3-n)/2} \psi(\log r)$。在 @eq:scon-radial 之前的计算得到 $\int \varphi_r^2 \, r^{n-2} dr = \int \psi'^2 + \frac{(n-3)^2}{4} \psi^2 \, ds$，且 $\int \frac{\varphi^2}{r^2} \, r^{n-2} dr = \int \psi^2 \, ds$。由于 $\lvert \nabla \varphi \rvert \ge \lvert \varphi_r \rvert$，对 $\Sigma$ 进行积分得到不等式。

*最佳常数。* 取不依赖于$\sigma$的$\psi(s/L)$。两个积分之比是$\frac{(n-3)^2}{4} + L^{-2} \frac{\int \psi'^2}{\int \psi^2}$，当$L \to \infty$时，它趋于$\frac{(n-3)^2}{4}$。

*等号情形。* 几乎每条射线上都需要$\psi' = 0$，因此$\psi$在这些射线上为常数。支撑集紧致，所以$\psi = 0$。

幂函数是$r^{(3-n)/2}$，其中$\psi$为常数。它不能作检验函数，因为$\int \frac{\varphi^2}{r^2}$在$0$和$\infty$处发散，发散方式如同$\int \frac{dr}{r}$。
:::

::: solution exr:scon-catenoid-identity
在一点处选取坐标轴，使得$\nu = e_3$和$e_1$、$e_2$为主方向。则$A_{11} = \kappa$、$A_{22} = -\kappa$和$A_{12} = 0$。设$\alpha = \delta_1 A_{11}$和$\beta = \delta_2 A_{22}$。函数$A_{ii} = 0$的导数，由$\delta_c A_{33} = 0$在@thm:scon-simons-identity证明步骤2中得出，得到$\delta_1 A_{22} = - \alpha$和$\delta_2 A_{11} = -\beta$。由柯达齐方程可知，指标的顺序无关紧要。因此在八个分量中，有四个是$\pm \alpha$，四个是$\pm \beta$，且$\lvert \nabla A \rvert^2 = 4 (\alpha^2 + \beta^2)$。

$\frac12 \nabla \lvert A \rvert^2$的两个分量是$\kappa \delta_1 A_{11} - \kappa \delta_1 A_{22} = 2 \kappa \alpha$和$-2 \kappa \beta$。除以$\lvert A \rvert = \sqrt2 \, \lvert \kappa \rvert$，得到$\bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2 = 2 (\alpha^2 + \beta^2)$。这就是要证的结论。

*悬链面。* 记$S = \frac{1}{\cosh t}$，$T = \tanh t$。则$S' = -ST$，$T' = S^2$。我们有$\lvert A \rvert = \sqrt2 S^2$。由@exr:scon-catenoid-unstable，对关于$t$的函数$f$有$\lvert \nabla f \rvert^2 = S^2 f'^2$和$\Delta f = S^2 f''$。所以$\lvert \nabla A \rvert^2 = 2 S^2 \bigl( 2 \sqrt2 S^2 T \bigr)^2 = 16 S^6 T^2$。另外$(S^4)' = -4 S^4 T$，$(S^4)'' = 16 S^4 T^2 - 4 S^6$。所以
$$ \frac12 \Delta \lvert A \rvert^2 = S^2 (S^4)'' = 16 S^6 T^2 - 4 S^8 = \lvert \nabla A \rvert^2 - \lvert A \rvert^4 . $$
:::

::: solution exr:scon-log-cutoff
减去一个常数，使得$u(0) = 0$。图形$M$在$\mathbb{R}^3$中是闭的，由@exr:scon-graphs-stable是稳定的，且由@thm:mnsr-graph-minimizes是极小化者的边界。因此由@prop:mnsr-density，对所有$\rho$有$\mathcal{H}^2(M \cap B(0, \rho)) \le C \rho^2$。

函数$\varphi$在$M$上具紧支集且满足利普希茨条件。由于$\lvert \nabla r \rvert \le 1$在$M$成立，因此在$R < r < R^2$处有$\lvert \nabla \varphi \rvert \le \frac{1}{r \log R}$，而在$\nabla \varphi = 0$以外区域则无。将环域划分为环域$2^i R \le r < 2^{i+1} R$，其满足$0 \le i \le \frac{\log R}{\log 2}$。每个这样的环域最多给出
$$ \frac{1}{(2^i R)^2 \log^2 R} \cdot C (2^{i+1} R)^2 = \frac{4C}{\log^2 R} . $$
因此，稳定性不等式给出
$$ \int_{M \cap B(0, R)} \lvert A \rvert^2 \le \int_M \lvert \nabla \varphi \rvert^2 \le \frac{4C}{\log^2 R} \Bigl( \frac{\log R}{\log 2} + 1 \Bigr) . $$
当$R \to \infty$时，右边趋于$0$。因此$A = 0$，且$\nu$在连通曲面$M$上为常数。$u$的梯度由$\nu$确定，所以它是常数。
:::

::: solution exr:scon-least-cost
程序`GridLeast`在可达范围$6$下给出这些代价：

| $N$ | $k = 1$ | $k = 2$ | $k = 3$ |
|---|---|---|---|
| $20$ | $0.46298$ | $0.28284$ | $0.20203$ |
| $40$ | $0.46282$ | $0.28284$ | $0.20203$ |
| $80$ | $0.46279$ | $0.28284$ | $0.20203$ |

对于$k = 1$，曲线的方程给出$0.46268$。差值分别是$0.00030$、$0.00014$和$0.00011$。如果只让$N$增长，这些差值不会趋于$0$，因为一条路径只用了有限个方向。可达范围也必须增长。对于$k = 2$，网格返回对角线，而曲线要便宜$0.00003$。对于$k = 3$，对角线是最优的。
:::

::: solution exr:scon-field-three
对于$k = 3$，@eq:scon-divergence-field中的括号是$3 s^2 - 12 p = 3 (s^2 - 4p) = 3 (u^2 - v^2)^2$。我们乘$(u^2 - v^2) s$。

在锥面上除$0$以外的任意一点附近，函数$\lvert \nabla f \rvert$为正且光滑。因此$\operatorname{div} \xi$在那里按到锥面的距离的三次方趋于零，并在锥面上改变符号。
:::

::: solution exr:scon-exponents
令$m = \frac{5-n}{2}$。若$a > m > b$，且$a < \sqrt2$、$b > -\sqrt2$，则$-\sqrt2 < m < \sqrt2$。这就是$\lvert n - 5 \rvert < 2\sqrt2$。若$-\sqrt2 < m < \sqrt2$，则$a = \frac{m + \sqrt2}{2}$和$b = \frac{m - \sqrt2}{2}$具有所需性质。

不等式$n - 2 > \frac{(n-3)^2}{4}$就是$4n - 8 > n^2 - 6n + 9$，即$n^2 - 10 n + 17 < 0$，也就是$(n-5)^2 < 8$。这是同一个条件。
:::

::: solution exr:scon-field-fails
对于$k = 2$，@eq:scon-divergence-field中的括号是$2 s^2 - 9p$。用$\tau = \frac{u^2}{v^2}$时，它是$v^4 \bigl( 2 (\tau+1)^2 - 9 \tau \bigr) = v^4 (2\tau - 1)(\tau - 2)$。它当且仅当$\frac12 < \tau < 2$时为负。因此，在$\frac{1}{\sqrt2} < \frac{\lvert x \rvert}{\lvert y \rvert} < \sqrt2$上符号是错的，除了在锥面上，那里散度为$0$。在该区域之外，符号是对的。

没有其他场能修补这个证明。假设在$\mathbb{R}^6 \setminus \{0\}$上有一个$C^1$类的单位向量场，它在锥面上是外法向量，在$E$中满足$\operatorname{div} \le 0$，在外部满足$\ge 0$。那么@thm:scon-simons的证明表明$E$是周长极小化者。但由@cor:scon-sharp，这是错误的。
:::

::: solution exr:scon-lean
两边之差乘以$4$是$4n - 8 - (n-3)^2 = (n - 3)(7 - n) + 4$。对于$3 \le n \le 7$，乘积至少为$0$，所以差为正。对于$n = 8$，这一断言将是$6 > \frac{25}{4}$，这是错误的。

```lean
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.NormNum
import Mathlib.Basic.Real.Basic

/-- The cone over a product of spheres fails the stability test for `3 ≤ n ≤ 7`. -/
theorem scon_test (n : ℝ) (h3 : 3 ≤ n) (h7 : n ≤ 7) : (n - 3) ^ 2 / 4 < n - 2 := by
  nlinarith [mul_nonneg (sub_nonneg.mpr h3) (sub_nonneg.mpr h7)]

/-- For `n = 8` the test is passed. -/
theorem scon_test_eight : ¬ ((8 - 3 : ℝ) ^ 2 / 4 < 8 - 2) := by
  norm_num
```
:::

::: solution exr:scon-ssy
设$m = n - 1$。

*第1部分。* 在满足$A \ne 0$的一点处选取坐标轴，使$\nu = e_n$，且$A$的矩阵为对角阵，其元素为$\kappa_a$。对小于$n$的指标，令$D_{ca} = \delta_c A_{aa}$。则$\lvert A \rvert \, \delta_c \lvert A \rvert = \sum_a \kappa_a D_{ca}$，所以由柯西-施瓦茨不等式得$\bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2 \le \sum_{c, a} D_{ca}^2$。

对$A_{ii} = 0$求导得$D_{cc} = - \sum_{a \ne c} D_{ca}$，因为$\delta_c A_{nn} = 0$。所以$D_{cc}^2 \le (m-1) \sum_{a \ne c} D_{ca}^2$，并且
$$ \bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2 \le m \, Z, \qquad Z = \sum_{c} \sum_{a \ne c} D_{ca}^2 . $$
在$\lvert \nabla A \rvert^2$中，满足$a = b$的分量$\delta_c A_{ab}$给出$\sum_{c,a} D_{ca}^2$。对于$a \ne b$，柯达齐方程给出$\delta_a A_{ab} = D_{ba}$和$\delta_b A_{ab} = D_{ab}$。因此，满足$a \ne b$和$c \in \{a, b\}$的分量贡献$2Z$。于是$\lvert \nabla A \rvert^2 \ge \bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2 + 2Z \ge \bigl( 1 + \frac2m \bigr) \bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2$。

*第2部分。* 令$h = \sqrt{\lvert A \rvert^2 + \delta}$，如同@prop:scon-cone-inequality的证明中那样。不等式@eq:scon-difference没有用到$M$是锥这一事实。在$A \ne 0$处有$\lvert \nabla h \rvert \le \bigl\lvert \nabla \lvert A \rvert \bigr\rvert$，在$A = 0$处有$\nabla h = 0$。因此，第1部分与@eq:scon-difference在$\rho = \zeta^2$时结合，给出
$$ \frac2m \int_M \lvert \nabla h \rvert^2 \zeta^4 \le \int_M h^2 \lvert \nabla \zeta^2 \rvert^2 = 4 \int_M h^2 \zeta^2 \lvert \nabla \zeta \rvert^2 . $$
现在用$\varphi = h \zeta^2$检验稳定性：
$$ \int_M \lvert A \rvert^2 h^2 \zeta^4 \le 2 \int_M \lvert \nabla h \rvert^2 \zeta^4 + 8 \int_M h^2 \zeta^2 \lvert \nabla \zeta \rvert^2 \le (4m + 8) \int_M h^2 \zeta^2 \lvert \nabla \zeta \rvert^2 . $$
令$\delta \to 0$，并在右边使用柯西-施瓦茨不等式：
$$ \int_M \lvert A \rvert^4 \zeta^4 \le (4m + 8) \Bigl( \int_M \lvert A \rvert^4 \zeta^4 \Bigr)^{1/2} \Bigl( \int_M \lvert \nabla \zeta \rvert^4 \Bigr)^{1/2} . $$
因此该断言对$C = 16 (m+2)^2 = 16 (n+1)^2$成立。由第12.2节的逼近，它对$M$中具紧支撑的利普希茨函数$\zeta \ge 0$也成立。

*第3部分。* 令$r \le R$时$\zeta = 1$，$R \le r \le 2R$时$\zeta = 2 - \frac rR$，$r \ge 2R$时$\zeta = 0$。由于$M$是闭的，$\zeta$在$M$中具紧支撑。又$\lvert \nabla \zeta \rvert \le \frac1R$，所以
$$ \int_{M \cap B(0, R)} \lvert A \rvert^4 \le \frac{C'}{R^4} \, \mathcal{H}^{n-1}(M \cap B(0, 2R)) \le C'' R^{n-5} . $$
对于$n \le 4$，当$R \to \infty$时，这趋于$0$，所以$A = 0$。在分支$M'$上，法向量为常数，所以$M'$位于超平面$P$中，并且在其中是开的。集合$M'$也是闭的：$M'$的极限点$x$在$M$中，而$x$在$M$中的连通邻域与$M'$相交。所以$M' = P$。
:::
