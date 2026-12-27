---
title: 答案与解法
---

## 自我检测

::: answer chk:hmec-opening
1. $p = m\ell^2v + b$的逆是$v = (p - b)/(m\ell^2)$，它是光滑的。所以$L$是超正则的。
2. $p = mv/\sqrt{1 - v^2/c_0^2}$。其导数$m(1 - v^2/c_0^2)^{-3/2}$为正，且当$v \to \pm c_0$时$p \to \pm\infty$。所以该映射是从定义域到$\mathbb{R}$的双射。由$p^2(1 - v^2/c_0^2) = m^2v^2$得$v = p/\sqrt{m^2 + p^2/c_0^2}$。
3. 由$p_x = mx'$和$p_y = my'$得$r' = (xx' + yy')/r$和$r^2\theta' = xy' - yx'$。所以$p_r = (xp_x + yp_y)/r$和$p_\theta = xp_y - yp_x$。
:::

::: answer chk:hmec-legendre
1. 由$\sinh v = p$得$v = \operatorname{arsinh}p$和$\cosh v = \sqrt{1 + p^2}$。所以$g(p) = p\operatorname{arsinh}p - \sqrt{1 + p^2}$。
2. 由@ex:hmec-quartic可得$\frac14v^4$的变换为$\frac34\lvert p\rvert^{4/3}$。对$v = 2$，等号仅在$p = f'(2) = 8$处成立，此时两边都是$16$。
3. 当$p > 0$时，最大值在$v = \ln p$处取得，值为$p\ln p - p$。当$p = 0$时，上确界为$0$，但取不到。当$p < 0$时，它是$+\infty$，如$v \to -\infty$所示。增长条件不满足：当$v \to -\infty$时，$e^v/\lvert v\rvert \to 0$。
:::

::: answer chk:hmec-equations
1. $q' = p$ 和 $p' = -\nu^2q$ 得到 $q = a\cos\nu t$ 和 $p = -a\nu\sin\nu t$。状态在椭圆 $\nu^2q^2 + p^2 = \nu^2a^2$ 上运动。对于 $p > 0$，坐标 $q$ 增加，因此其运动方向为顺时针。
2. 由@ex:hmec-quartic和@prop:hmec-legendre-involution的第3部分得$L = \frac14v^4 - U(q)$。它不是正则的，因为$W = 3v^2$在$v = 0$处为$0$。所以@def:hmec-hamiltonian-function不覆盖它。
3. 不能。沿每条解，$H$为常数。若从$z$出发的解趋于$z_*$，则$H(z) = H(z_*)$，因为$H$连续。若这对所有靠近$z_*$的$z$都成立，则$H$在$z_*$附近为常数，那里所有状态都是静止的。所以它们不趋于$z_*$。
:::

::: answer chk:hmec-symplectic
1. $q' = q$和$p' = -p$，所以$X_H = q\,\partial_q - p\,\partial_p$以及流动是$(q, p) \mapsto (e^tq, e^{-t}p)$。这些曲线是双曲线$qp = \text{const}$的分支，加上四个半轴以及静止状态$(0, 0)$。
2. $F^*(dq \wedge dp) = d(-p) \wedge dq = dq \wedge dp$。函数$H'$必须满足$H'(-p, q) = \frac12(p^2 + \nu^2q^2)$。所以$H'(q, p) = \frac12(q^2 + \nu^2p^2)$。
3. $\nabla F = u_3e_3$，所以 $X_H(u) = u_3\,e_3 \times u$。两个极点以及赤道上的所有点 $u_3 = 0$ 都是静止的。球体的两半以相反的方向旋转。
:::

::: answer chk:hmec-liouville
1. $q' = p$和$p' = 0$，所以$\Phi_t(q, p) = (q + tp, p)$。正方形变为顶点为$(0, 0)$、$(1, 0)$、$(1 + t, 1)$和$(t, 1)$的平行四边形。它的面积是$1$。
2. $c = b/m = 0.3$，所以系数是$e^{-3} \approx 0.050$。
3. 是的。线性映射$M$把形式变为$\det M\,dq \wedge dp$，这里$\det M = 1$。当$n = 1$时，保持有向面积和保持$\omega$是同一件事。
:::

::: answer chk:hmec-recurrence
1. 不能。区域$D$将是直线，或像$(0, \infty)$那样被映射映到自身的集合，而它们都无界。
2. 对$x \in (\frac12, 1)$，所有满足$k \ge 1$的迭代$x/2^k$都小于$\frac12$。体积假设不成立，因为$\lvert\det D\Phi\rvert = \frac12$。
3. $V/a^d = 1/0.01 = 100$，所以 $1 \le k \le 100$。
:::

::: answer chk:hmec-examples
1. $16m\ell^2\nu = 50.08$，所以约为$50.1$，单位是 kg m$^2$/s，即焦耳·秒。
2. $L = \frac12m(r'^2 + r^2\theta'^2 + r^2\sin^2\theta\,\varphi'^2)$. 所以 $H = \dfrac{1}{2m}\Bigl( p_r^2 + \dfrac{p_\theta^2}{r^2} + \dfrac{p_\varphi^2}{r^2\sin^2\theta} \Bigr)$.
3. $H = \frac12\bigl( p_x^2 + (p_y - x)^2 + p_z^2 \bigr)$不包含$y$，所以$p_y' = 0$。由于$p_y = y' + x$，我们有$y' = p_y - x$。在$x = p_y$处，速度没有$y$分量。所以$p_y$是圆心的第一个坐标，这里为$1$。
:::

## 练习题

::: solution exr:hmec-polar
$L = \frac12m(r'^2 + r^2\theta'^2) - U(r)$给出$p_r = mr'$和$p_\theta = mr^2\theta'$。利用$r' = p_r/m$和$\theta' = p_\theta/(mr^2)$，
$$ H = p_rr' + p_\theta\theta' - L = \frac{p_r^2}{2m} + \frac{p_\theta^2}{2mr^2} + U(r) . $$
哈密顿方程是
$$ r' = \frac{p_r}{m} , \qquad \theta' = \frac{p_\theta}{mr^2} , \qquad p_r' = \frac{p_\theta^2}{mr^3} - U'(r) , \qquad p_\theta' = 0 . $$
动量$p_\theta$是常数。
:::

::: solution exr:hmec-shifted-quadratic
$f'(v) = av + b = p$给出$v = (p - b)/a$。然后
$$ g(p) = pv - \tfrac12av^2 - bv = (p - b)v - \tfrac12av^2 = \frac{(p - b)^2}{2a} . $$
对于第二个变换，解$g'(p) = (p - b)/a = v$，得$p = av + b$。其值为$pv - g(p) = av^2 + bv - \frac12av^2 = \frac12av^2 + bv = f(v)$。
:::

::: solution exr:hmec-natural
对于二次型$T_2 = \frac12\sum W_{ij}v^iv^j$，有$\sum v^i\,\partial T_2/\partial v^i = 2T_2$；对于线性型，有$\sum v^i\,\partial T_1/\partial v^i = T_1$。对于自然系统，有$E = 2T - (T - U) = T + U$，而$H$是关于变量$(q, p)$的这个函数。对于$L = T_2 + T_1 - U$，得到
$$ E = 2T_2 + T_1 - (T_2 + T_1 - U) = T_2 + U . $$
线性项不出现在$E$中。但它会改变动量，从而改变$H(q, p)$。
:::

::: solution exr:hmec-half-time
散度为$-0.2$，所以面积是第一个面积的$e^{-0.2t}$倍。在$t = 5\ln2 \approx 3.47$处，面积为一半。由@prop:hmec-damped（取$n = 1$和$c = 0.2$），该因子对每个区域都相同。
:::

::: solution exr:hmec-involution
由于$f'' > 0$，所以$f'$严格递增，且取遍所有实数值。因此$f'(v) = p$恰有一个解$v(p)$，且由反函数定理，$v$是$C^1$类函数，满足$v'(p) = 1/f''(v(p))$。然后
$$ g'(p) = v + pv'(p) - f'(v)v'(p) = v , \qquad g''(p) = v'(p) = \frac{1}{f''(v)} > 0 . $$
函数$g'$取到每个实数值$v$，即在$p = f'(v)$处。因此该公式可用于$g$。它在$v$处的值为$vp - g(p)$，其中$g'(p) = v$，即$p = f'(v)$。这正是$vp - (pv - f(v)) = f(v)$。
:::

::: solution exr:hmec-charge
令$v_i = (p_i - eA_i)/m$。哈密顿方程的前一半是$x_i' = \partial H/\partial p_i = v_i$。后一半是
$$ p_i' = -\frac{\partial H}{\partial x_i} = e\sum_jv_j\frac{\partial A_j}{\partial x_i} - e\frac{\partial\phi}{\partial x_i} . $$
沿运动轨迹，$\frac{d}{dt}A_i = \partial A_i/\partial t + \sum_jv_j\,\partial A_i/\partial x_j$。由$mv_i = p_i - eA_i$，
$$ mv_i' = e\Bigl( -\frac{\partial\phi}{\partial x_i} - \frac{\partial A_i}{\partial t} \Bigr) + e\sum_jv_j\Bigl( \frac{\partial A_j}{\partial x_i} - \frac{\partial A_i}{\partial x_j} \Bigr) . $$
第一个括号是电场的$E_i$分量。对于$i = 1$，该和为$v_2(\partial_1A_2 - \partial_2A_1) - v_3(\partial_3A_1 - \partial_1A_3) = v_2B_3 - v_3B_2$，即$\mathbf{v} \times \mathbf{B}$的第一个分量。其余两个分量可由下标循环替换得到。
:::

::: solution exr:hmec-levels
由于$\frac12p^2 \ge 0$和$-\cos q \ge -1$，有以下几种情况。

- 对于$E < -1$集合是空集。
- 对于$E = -1$，它是静止状态$(0, 0)$，这是一条轨道。
- 对于$-1 < E < 1$，是一条围绕$(0, 0)$的闭合曲线，具有$\lvert q\rvert \le \arccos(-E)$。曲线上没有静止状态，因此是一条轨道，即一个摆动。
- 对于$E = 1$，它是静止状态$(\pi, 0)$，以及两条曲线$p = \pm2\cos(q/2)$和$\lvert q\rvert < \pi$。这是三条轨道。它们合起来，形状像一个绕圆柱画出的“8”字。
- 对于$E > 1$，它由两条曲线$p = \pm\sqrt{2(E + \cos q)}$组成，即绕圆柱的两条闭曲线。这是两条轨道，即两个方向的旋转。
:::

::: solution exr:hmec-linear
取 $H(\mathbf{x}) = \frac12\mathbf{x} \cdot S\mathbf{x}$。由于 $S$是对称的，因此 $\nabla H = S\mathbf{x}$和 $\mathbf{x}' = J\nabla H = JS\mathbf{x}$成立。矩阵与其转置的迹相等，所以
$$ \operatorname{tr}(JS) = \operatorname{tr}\bigl( (JS)^{\mathsf T} \bigr) = \operatorname{tr}(SJ^{\mathsf T}) = -\operatorname{tr}(SJ) = -\operatorname{tr}(JS) . $$
因此 $\operatorname{tr}(JS) = 0$，且由 @eq:dep-det-exp得 $\det e^{tJS} = e^{t\operatorname{tr}(JS)} = 1$。
:::

::: solution exr:hmec-linear-term
$p = v + A(q)$，具有光滑逆$v = p - A(q)$。所以$L$是超正则且
$$ H = p \cdot v - \tfrac12\lvert v\rvert^2 - A \cdot v = \tfrac12\lvert v\rvert^2 = \tfrac12\lvert p - A(q)\rvert^2 . $$
在$v = q'$处，拉格朗日方程为$\frac{d}{dt}(q' + A(q)) = \nabla_q(A(q) \cdot v)$。左边是$q'' + DA\,q'$，右边是$DA^{\mathsf T}q'$。所以$q'' = (DA^{\mathsf T} - DA)q'$。若$A = \nabla\chi$，则$DA$是$\chi$的海森矩阵，它是对称的。因此$q'' = 0$，且运动是沿直线的匀速运动。
:::

::: solution exr:hmec-scaling
$F^*(dq \wedge dp) = d(aq) \wedge d(p/a) = dq \wedge dp$，所以$F$对每个$a$都保持$\omega$不变。令$H'(q, p) = \frac12\nu(q^2 + p^2)$。则$H' \circ F = \frac12(\nu a^2q^2 + \nu p^2/a^2)$，这对$a = \sqrt\nu$来说是$H$。由@prop:hmec-coordinates的第2部分，$F$把$H$的运动变为$H'$的运动。能量为$E$的$H'$的轨道是半径为$\sqrt{2E/\nu}$的圆，其面积为$2\pi E/\nu$。由于$F$保持面积，$H$的轨道内部的面积也是$2\pi E/\nu$。周期是$2\pi/\nu$，即面积对$E$的导数。
:::

::: solution exr:hmec-equations
在变量$(t, q, v)$中，有$p_i = \partial L/\partial v^i$。
$$ dH = \sum_i\Bigl( v^i\,dp_i + p_i\,dv^i - \frac{\partial L}{\partial q^i}dq^i - \frac{\partial L}{\partial v^i}dv^i \Bigr) - \frac{\partial L}{\partial t}dt = \sum_i\Bigl( v^i\,dp_i - \frac{\partial L}{\partial q^i}dq^i \Bigr) - \frac{\partial L}{\partial t}dt . $$
由于$L$是超正则的，$(t, q, p)$也是坐标，而在这些坐标中
$$ dH = \sum_i\Bigl( \frac{\partial H}{\partial p_i}dp_i + \frac{\partial H}{\partial q^i}dq^i \Bigr) + \frac{\partial H}{\partial t}dt . $$
坐标的微分是彼此独立的。因此$\partial H/\partial p_i = v^i$、$\partial H/\partial q^i = -\partial L/\partial q^i$和$\partial H/\partial t = -\partial L/\partial t$。

第1部分：沿$(q, p)(t) = \mathbb{F}L(q, q')$，有$v = q'$，所以$q'^i = \partial H/\partial p_i$总成立。方程$p_i' = -\partial H/\partial q^i$表明$\frac{d}{dt}\partial L/\partial v^i = \partial L/\partial q^i$，这正是拉格朗日方程。第3部分：把一个解代入$dH$的第二个公式。于是得到$dH/dt = \sum(q'^ip_i' - p_i'q'^i) + \partial H/\partial t = \partial H/\partial t$。
:::

::: solution exr:hmec-recurrence
设$U$是环面上的非空开集，设$K \subseteq U$是边长为$a < 1$的闭立方体。每个像$K, \Phi(K), \dots, \Phi^N(K)$的体积都是$a^d$。为说明这一点，把$K$切成有限多个小立方体，使其像位于坐标图内，并用@thm:change-of-variables和@prop:volume-additive。若$N + 1 > 1/a^d$，这些像不能两两不交，因为环面的体积为$1$。所以$\Phi^i(x') = \Phi^j(x)$，其中$i < j \le N$且$x, x' \in K$。由于$\Phi^i$是单射，故$\Phi^{j-i}(x) \in K$。这是第1部分。幂次$\Phi^m$满足同样的假设。所以第2部分证明中的嵌套球可以用同样的方式选取，并且它们是环面的紧子集。由此得到$y \in U$和$k_1 < k_2 < \cdots$，其中$\Phi^{k_i}(y) \to y$。

对于$\Phi(x) = x + \alpha$，在环面上对每个$x$有$\Phi^k(x) - x = k\alpha$。由$\Phi^{k_i}(y) \to y$得到环面上的$k_i\alpha \to 0$。所以对每个$x$，有$\Phi^{k_i}(x) = x + k_i\alpha \to x$，且用的是同一组数$k_i$。
:::

::: solution exr:hmec-liouville
哈密顿方程是$z' = J\nabla H(t, z)$。在$z$中，右端的导数是$JS(t)$，其中$S(t)$是$H(t, \cdot)$在点$\Phi_{t,s}(z)$处的海森矩阵。由@thm:dep-differentiable，得$X' = JS(t)X$和$X(s) = I$。我们使用$J^{\mathsf T} = -J$、$J^2 = -I$和$S^{\mathsf T} = S$：
$$ (X^{\mathsf T}JX)' = X^{\mathsf T}SJ^{\mathsf T}JX + X^{\mathsf T}JJSX = X^{\mathsf T}SX - X^{\mathsf T}SX = 0 . $$
所以$X^{\mathsf T}JX$保持它的第一个值$J$。取行列式，得$(\det X)^2\det J = \det J$，其中$\det J \ne 0$，所以$\det X = \pm1$。函数$\det X(t)$连续，且在$t = s$处取$1$，所以它是$1$。

映射 $\Phi_{t,s}$是开集 $P_{t,s}$到 $P_{s,t}$的微分同胚。对于紧致的Jordan可测集 $D \subseteq P_{t,s}$，@thm:change-of-variables与$f = 1$给出$\operatorname{vol}\Phi_{t,s}(D) = \int_D\lvert\det D\Phi_{t,s}\rvert = \operatorname{vol}D$。
:::

::: solution exr:hmec-damped
设$H = \lvert p\rvert^2/(2m) + U(q)$，设$R = \begin{pmatrix} 0 & 0 \\ 0 & I \end{pmatrix}$为到动量坐标的投影。该系统为$z' = J\nabla H - cRz$，所以$X' = (JS - cR)X$，其中$S$是$H$的海森矩阵。如同上一解，含$S$的项相互抵消，且
$$ (X^{\mathsf T}JX)' = -c\,X^{\mathsf T}(RJ + JR)X . $$
我们计算$RJ = \begin{pmatrix} 0 & 0 \\ -I & 0 \end{pmatrix}$和$JR = \begin{pmatrix} 0 & I \\ 0 & 0 \end{pmatrix}$，所以得到$RJ + JR = J$。因此$Z = X^{\mathsf T}JX$满足$Z' = -cZ$和$Z(0) = J$，从而得出$Z = e^{-ct}J$。由于$\omega(a, b) = a \cdot Jb$，这即是$\Phi_t^*\,\omega = e^{-ct}\omega$。

矩阵的阶为$2n$，所以行列式满足$(\det X)^2 = e^{-2nct}$。因为$\det X$连续、永不为$0$，且在$t = 0$处为$1$，我们得到$\det X = e^{-nct}$。由@thm:change-of-variables，$\Phi_t(D)$的体积为$e^{-nct}\operatorname{vol}(D)$。
:::

::: solution exr:hmec-liouville1838
1. 设$\rho_i$为第$i$行，其元素为$\partial x^{(i-1)}/\partial a_k$。行列式的导数等于分别把一行换成其导数后得到的$n$个行列式之和。对于$i < n$，有$\rho_i' = \rho_{i+1}$，所以该行列式有两行相同，故为$0$。我们对等式$x^{(n)} = P$关于$a_k$求导，得到
    $$ \rho_n' = \sum_{j=1}^n\frac{\partial P}{\partial x^{(j-1)}}\,\rho_j . $$
    含$j < n$的项给出有两行成比例的行列式。只有$j = n$保留下来，且$u' = u\,\partial P/\partial x^{(n-1)}$。
2. 若$P$不含$x^{(n-1)}$，则$u' = 0$。若$a_k = x^{(k-1)}(t_0)$，则矩阵在$t_0$处为单位矩阵，所以$u(t_0) = 1$，且始终有$u = 1$。
3. 这里$n = 2$，且$P = F(t, q)/m$不含$q'$。取$q$和$q'$的初值作为常数。由第2部分，从初始$(q, q')$到时刻$t$的状态$(q, q')$的映射的导数的行列式为$1$。从$q'$到$p = mq'$的变换在开始时和时刻$t$都把面积乘以$m$。所以$q$和$p$平面中的映射的行列式也是$1$，由@thm:change-of-variables可知它保持面积。
:::

::: solution exr:hmec-poincare1890
1. 假设$\Phi^i(x) = \Phi^j(z)$，其中$x, z \in A$，且$i < j$。由于$\Phi^i$是单射，有$x = \Phi^{j-i}(z)$。但$x \in K$且$j - i \ge 1$，所以$z$不在$A$中。这是一个矛盾。
2. 设$C \subseteq A$是紧致的，且乔丹可测，体积为$\kappa$。由第1部分知，集合$C, \Phi(C), \dots, \Phi^N(C)$两两不相交。由@thm:change-of-variables知，每个集合的体积都是$\kappa$。它们位于一个体积为$V$的长方体中，因此对任意$N$都有$(N + 1)\kappa \le V$。故得$\kappa = 0$。
3. 改用映射$\Phi^h$代替$\Phi$。新集合中的一点$x$对所有$k \ge 1$都满足$(\Phi^h)^k(x) \notin K$。因此，新集合包含在属于$\Phi^h$的集合$A$中，第2部分适用。

$K$中只回来有限次的点，是第3部分中各集合对一切$h$的并集。要说明这个并集在某种有用的意义下体积为$0$，需要一种对集合序列可加的测度，如N6所述。
:::

::: solution exr:hmec-compute
包中的调用`PhaseArea(Circle(Point{0, 1.4}, 0.5), Flow(Pendulum(0), 5, 500), 2000, 0)`给出面积$0.785394$。它与$\pi/4 = 0.785398$之差小于$10^{-5}$。此时边界长度为$6.82$，相邻两点间的最远距离为$0.008$。大部分误差来自多边形，而不是龙格-库塔方法。

用`Pendulum(0.2)`和$8000$个点求得面积为$0.288932$。这与$e^{-1}\pi/4$的打印数字相符。
:::

::: solution exr:hmec-lean
对$AJA^{\mathsf T} = J$取行列式。由于$\det J$是单位，故$(\det A)^2 = 1$。对$2 \times 2$矩阵，$A^{\mathsf T}JA = J$的第一行第二列的元素为$ad - bc = 1$。Mathlib也有一般性结论$\det A = 1$，即`SymplecticGroup.det_eq_one`。

```lean
open Matrix

/-- A symplectic matrix has an invertible determinant. -/
theorem unit_det {n : Type*} [Fintype n] [DecidableEq n]
    (A : Matrix (n ⊕ n) (n ⊕ n) ℝ) (hA : A ∈ symplecticGroup n ℝ) :
    IsUnit A.det := by
  have h := congrArg det (SymplecticGroup.mem_iff.mp hA)
  rw [det_mul, det_mul, det_transpose] at h
  have hJ : IsUnit (J n ℝ).det := isUnit_det_J n ℝ
  have h1 : A.det * A.det = 1 := by
    apply mul_right_cancel₀ hJ.ne_zero
    linarith
  exact IsUnit.of_mul_eq_one _ h1

/-- For one degree of freedom the determinant is 1. -/
theorem det_two (a b c d : ℝ)
    (h : !![a, b; c, d]ᵀ * !![0, 1; -1, 0] * !![a, b; c, d] = !![0, 1; -1, 0]) :
    a * d - b * c = 1 := by
  have h01 := congrFun (congrFun h 0) 1
  simp [Matrix.mul_apply, Fin.sum_univ_two] at h01
  linarith

/-- The general case is in Mathlib. -/
theorem det_one {n : Type*} [Fintype n] [DecidableEq n]
    (A : Matrix (n ⊕ n) (n ⊕ n) ℝ) (hA : A ∈ symplecticGroup n ℝ) :
    A.det = 1 :=
  SymplecticGroup.det_eq_one hA
```
:::
