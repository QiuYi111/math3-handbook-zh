---
title: 答案与解法
---

## 自查

::: answer chk:lagm-opening
1. 有$6$个坐标和一个方程，所以维数是$5$。取第一个点的位置以及从第一个点指向第二个点的单位向量。这表明$Q = \mathbb{R}^3 \times S^2$。
2. 梯度$(2x, -2y)$只在$(0, 0)$处等于$\mathbf{0}$。该点位于$g = 0$上，所以$0$不是正则值，答案是否定的。它不在$g = 1$上，所以$1$是正则值，答案是肯定的。
3. $\partial\mathbf{X}/\partial\theta = \ell(\cos\theta\cos\varphi, \cos\theta\sin\varphi, \sin\theta)$和$\partial\mathbf{X}/\partial\varphi = \ell(-\sin\theta\sin\varphi, \sin\theta\cos\varphi, 0)$。与$\mathbf{X}$的点积分别为$\ell^2(\cos\theta\sin\theta - \sin\theta\cos\theta) = 0$和$0$。函数$\lvert\mathbf{x}\rvert^2$的梯度为$2\mathbf{X}$，因此两个向量均与球面相切，依据是@eq:lagm-tangent。
:::

::: answer chk:lagm-dalembert
1. 加速度沿平面方向，因此$\mathbf{R}$抵消了重力的法向分量。其大小为$mg\cos\alpha$。
2. 在@eq:lagm-multiplier-system中，有$\nabla g_1 = 2\mathbf{x}$和$D^2g_1 = 2I$，所以有$(4\ell^2/m)\lambda = -2v^2$和$\lambda = -mv^2/(2\ell^2)$。然后有$\mathbf{R} = 2\lambda\mathbf{x} = -(mv^2/\ell^2)\mathbf{x}$。它指向中心，大小为$mv^2/\ell$。
3. 平面内沿水平方向、横穿斜面的向量。木块本可以向那个方向运动，虽然它实际上没动。
:::

::: answer chk:lagm-equations
1. $L = \frac12 m(r'^2 + r^2\theta'^2) - U(r)$。方程为$mr'' = mr\theta'^2 - U'(r)$和$(mr^2\theta')' = 0$。第二个方程就是角动量守恒。
2. $\partial L/\partial v^2 = \theta_2' + \theta_1'\cos\Delta$，其导数为$\theta_2'' + \theta_1''\cos\Delta - \theta_1'(\theta_1' - \theta_2')\sin\Delta$。又有$\partial L/\partial\theta_2 = \theta_1'\theta_2'\sin\Delta - \sin\theta_2$。乘积$\theta_1'\theta_2'\sin\Delta$相互抵消，剩下$\theta_2'' + \cos\Delta\,\theta_1'' = \sin\Delta\,\theta_1'^2 - \sin\theta_2$。
3. 常数$m\ell^2\sin^2\theta\,\varphi'$等于$0$，因此只要$\sin\theta \ne 0$，就有$\varphi' = 0$。摆锤在竖直平面内摆动，就像平面单摆一样。
:::

::: answer chk:lagm-tq
1. $T = \frac12\sum g_{ij}v^iv^j$与$T = \theta_1'^2 + \frac12\theta_2'^2 + \theta_1'\theta_2'\cos\Delta$。所以$g_{11} = 2$，$g_{12} = g_{21} = \cos\Delta$和$g_{22} = 1$。这是矩阵@eq:lagm-double-matrix。
2. $W = 3v^2$可逆当且仅当$v \ne 0$。拉格朗日方程是$\frac{d}{dt}v^3 = 0$。因此$q'^3$为常数，$q'$为常数，运动是匀速的。
3. $x' = e^ss'$给出$L = \frac12me^{2s}s'^2$。该方程是$(e^{2s}s')' = e^{2s}s'^2$，即$s'' + s'^2 = 0$。另一方面，$x'' = e^s(s'' + s'^2)$，因此$x'' = 0$表达相同内容。
:::

::: answer chk:lagm-energy
1. $E = v(v + a(q)) - L = \frac12v^2 + U(q)$。一次项不出现。
2. $\partial L/\partial t = m\ell\ell'v^2 + mg\ell'\cos q = m\ell'(\ell v^2 + g\cos q)$，因为含$\ell''$的项为$0$。由@eq:lagm-energy-rate，当$\ell'(\ell v^2 + g\cos q) < 0$增大时，$E$增大。括号乘以$m$就是张力。因此，当手缩短摆长、摆线绷紧时，$E$增大。
3. $E = v^2/\sqrt{1 + v^2} - \sqrt{1 + v^2} = -1/\sqrt{1 + v^2}$。函数$L$不依赖于$t$，所以$E$是常数，$\lvert q'\rvert$也是常数。绝对值保持不变为常数的连续函数是常值函数。
:::

::: answer chk:lagm-rotating
1. 该点为$\mathbf{y}(t) = A(t)^{-1}\mathbf{x}_0$。它以角速度$-\Omega$绕轴做圆周运动，因此有$\mathbf{y}' = -\boldsymbol{\Omega} \times \mathbf{y}$和$\mathbf{y}'' = \boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y})$。@eq:lagm-frame-equation的右边等于$m$乘以$2\,\boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y}) - \boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y})$，即同一个向量。科里奥利力是离心力的两倍，并指向轴。
2. 向东时，右边为正。当$y_2' > 0$时，@eq:lagm-foucault中的第一个方程含有项$2\Omega\sin\beta\,y_2' > 0$。
3. 平面以角速度$\Omega\sin\beta$转动，所以$24/\sin\beta = 48$小时且$\sin\beta = \frac12$。纬度为$30$度，北纬或南纬。
:::

::: answer chk:lagm-magnetic
1. 路径是一条螺旋线。在平面内的速度分量为$3$和$c = 2$，所以半径是$\frac32$。从上往下看，电荷顺时针旋转，转一圈的时间为$\pi$。沿$z$方向以速度$1$运动，所以每转一圈上升$\pi$。
2. $\operatorname{curl}\mathbf{A}_1 = (0, 0, -\partial(-By)/\partial y) = (0, 0, B)$。差为$\mathbf{A}_1 - \mathbf{A} = (-By/2, -Bx/2, 0)$，所以$\chi = -Bxy/2$。
3. 在坐标$\xi = x - ut$中，平面内的运动是圆，半径必为$0$。因此$\xi' = 0$和$y' = 0$：平面内的速度为$(E_0/B, 0)$。沿$z$方向的任意速度都可叠加。
:::

::: answer chk:lagm-numerics
1. $2a_1 + ca_2 = (2r_1 - 2cr_2 + 2cr_2 - c^2r_1)/D = r_1$和$ca_1 + a_2 = (cr_1 - c^2r_2 + 2r_2 - cr_1)/D = r_2$。这些是方程组@eq:lagm-double-equations。
2. $P_k = v_k = (q_{k+1} - q_k)/h$和$G_k = 0$。所以$r_1 = (v_1 - v_0)/h = (q_2 - 2q_1 + q_0)/h^2$，这是这些点的二阶差分。
3. 距离在时间$20.5$内增长了$6$个数量级（十的幂）。从$10^{-16}$到$10^{-2}$之间有$14$个数量级（十的幂），因此时间是$20.5 \cdot 14/6 \approx 48$。
:::

## 练习题

::: solution exr:lagm-cart
小金在$(x + \ell\sin q, -\ell\cos q)$处，速度为$(x' + \ell q'\cos q, \ell q'\sin q)$。所以
$$ L = \tfrac12(m_0 + m)x'^2 + m\ell x'q'\cos q + \tfrac12m\ell^2q'^2 + mg\ell\cos q . $$
$x$的拉格朗日方程是$\frac{d}{dt}\bigl( (m_0 + m)x' + m\ell q'\cos q \bigr) = 0$。对于$q$，含$\pm m\ell x'q'\sin q$的项相互抵消，除以$m\ell$后得到$\ell q'' + x''\cos q + g\sin q = 0$。常数为$(m_0 + m)x' + m\ell q'\cos q$，即车与摆球的总水平动量。由@thm:lagm-energy可知，能量$T + U$也保持不变。
:::

::: solution exr:lagm-torus
通过$\theta \mapsto \mathbf{u}(\theta) = (\sin\theta, -\cos\theta)$将$S^1$与单位圆等同。该映射是$(\mathbf{u}_1, \mathbf{u}_2) \mapsto (\ell\mathbf{u}_1, \ell\mathbf{u}_1 + \ell\mathbf{u}_2)$。其像包含在$Q$中，因为$\lvert\mathbf{x}_1\rvert = \ell$和$\lvert\mathbf{x}_2 - \mathbf{x}_1\rvert = \ell$。映射$(\mathbf{x}_1, \mathbf{x}_2) \mapsto (\mathbf{x}_1/\ell, (\mathbf{x}_2 - \mathbf{x}_1)/\ell)$将$Q$映入$S^1 \times S^1$，且这两个映射互为逆映射。

这两个映射都是$\mathbb{R}^4$的线性映射的限制。集合$S^1 \times S^1$和$Q$是$\mathbb{R}^4$的嵌入子流形，因此这两个限制都是光滑的。
:::

::: solution exr:lagm-parabola
速度是$(x', 2kxx')$，因此$L = \frac12m(1 + 4k^2x^2)x'^2 - mgkx^2$。拉格朗日方程是
$$ m(1 + 4k^2x^2)x'' + 8mk^2xx'^2 = 4mk^2xx'^2 - 2mgkx , $$
那就是$(1 + 4k^2x^2)x'' + 4k^2xx'^2 + 2gkx = 0$。
:::

::: solution exr:lagm-count
1. 维数是$3$：杆中心的位置$(x, y)$，以及杆与$x$轴的夹角$\theta$。

2. 维数是$1$：珠子到金属丝固定点的有符号距离$r$。金属丝的倾角是$t$的已知函数，因此它不是坐标，且约束随时间变化。

3. 有$9$个坐标和$3$个方程，因此当三点不共线时，维数为$6$。这些点构成一个刚体，且$Q = \mathbb{R}^3 \times SO(3)$。坐标是质心的位置和三个转动坐标。对于转动，可以取三角形法向量的两个角，以及三角形在其平面内转过的角度。
:::

::: solution exr:lagm-spherical
将$\varphi' = \kappa/\sin^2\theta$代入@eq:lagm-spherical。然后
$$ \theta'' = \frac{\kappa^2\cos\theta}{\sin^3\theta} - \frac{g}{\ell}\sin\theta = -V'(\theta) , $$
因为$\frac{\kappa^2}{2\sin^2\theta}$的导数是$-\kappa^2\cos\theta/\sin^3\theta$，所以我们可除以$\sin\theta$，因为$\kappa \ne 0$在运动过程中保持$\sin\theta \ne 0$不变。

当$\theta = \theta_0$为常数时，由@eq:lagm-spherical的第一个方程得$\cos\theta_0\,\varphi'^2 = g/\ell$。因此$\varphi' = \pm\sqrt{g/(\ell\cos\theta_0)}$，这要求$\cos\theta_0 > 0$，即$\theta_0 < \pi/2$。原因在于杆只沿自身方向施力。其竖直分量必须承受重力，所以摆球必须悬挂在固定点下方。
:::

::: solution exr:lagm-atwood
设$y_1, y_2$为滑轮下方各质量的深度，其中$y_1 + y_2 = \ell$。取$q = y_1$。则
$$ L = \tfrac12(m_1 + m_2)q'^2 + m_1gq + m_2g(\ell - q) , \qquad q'' = \frac{m_1 - m_2}{m_1 + m_2}\,g . $$
对张力，设$g_1(y_1, y_2) = y_1 + y_2$，其中$\nabla g_1 = (1, 1)$，且$D^2g_1 = 0$。已知的力为$(m_1g, m_2g)$。方程组@eq:lagm-multiplier-system为$\bigl( \frac1{m_1} + \frac1{m_2} \bigr)\lambda = -2g$，所以
$$ \lambda = -\frac{2m_1m_2g}{m_1 + m_2} . $$
每个质量所受的力沿深度方向为$\lambda$，因此方向向上。张力为$2m_1m_2g/(m_1 + m_2)$。质量相等时，张力为$m_1g$。
:::

::: solution exr:lagm-gauge
设$\Lambda(q, v, t) = \partial f/\partial t + \sum_j(\partial f/\partial q^j)v^j$为新增项。则$\partial\Lambda/\partial v^i = \partial f/\partial q^i$，且沿一条曲线
$$ \frac{d}{dt}\frac{\partial\Lambda}{\partial v^i} = \frac{\partial^2f}{\partial t\,\partial q^i} + \sum_j\frac{\partial^2f}{\partial q^j\,\partial q^i}(q^j)' . $$
另一边，
$$ \frac{\partial\Lambda}{\partial q^i} = \frac{\partial^2f}{\partial q^i\,\partial t} + \sum_j\frac{\partial^2f}{\partial q^i\,\partial q^j}(q^j)' . $$
光滑函数的混合偏导数与求导顺序无关，因此对每条曲线而言两者相等。拉格朗日方程关于$L$是线性的，所以$\tilde{L} = L + \Lambda$具有$L$的方程。
:::

::: solution exr:lagm-hoop
由@eq:lagm-hoop-potential，
$$ V'(q) = \sin q\Bigl( \frac{g}{R} - \Omega^2\cos q \Bigr) , \qquad V''(q) = \frac{g}{R}\cos q - \Omega^2\cos 2q . $$
*平衡点。* $V'(q) = 0$，当$\sin q = 0$或$\cos q = g/(R\Omega^2)$时。第一种情形给出$0$和$\pi$。第二种情形除$0$外有解，当且仅当$\Omega^2 > g/R$，此时解为$\pm q_*$。

*不稳定的情形。* $V''(\pi) = -g/R - \Omega^2 < 0$始终成立，且当$\Omega^2 > g/R$时$V''(0) = g/R - \Omega^2 < 0$成立。由@thm:phpl-energy的第3部分可知，这些平衡点是鞍点。鞍点有一个正特征值，因此解会离开它，它是不稳定的。

*稳定的情形。* 设$p$是使$V$取得严格局部极小值的平衡点。则$\frac12v^2 + V(q) - V(p)$在$(p, 0)$处为$0$，在其附近其他各点处为正，且沿每个解保持不变。因此它是李雅普诺夫函数，由@thm:lyap-stability可知$(p, 0)$是稳定的。剩下的只需找出严格极小值。

在$\pm q_*$处，有$C = \cos q_* = g/(R\Omega^2)$，
$$ V''(q_*) = \Omega^2C^2 - \Omega^2(2C^2 - 1) = \Omega^2(1 - C^2) = \Omega^2\sin^2q_* > 0 . $$
因此$V$在该处有严格极小值，而在$q_*$处的线性方程具有频率$\sqrt{V''(q_*)} = \Omega\sin q_*$。在$0$处，结合$\Omega^2 < g/R$，得$V''(0) > 0$。当$\Omega^2 = g/R$时，$V''(0) = 0$，二阶导数无法判定。但$\cos q + \frac12\sin^2q = 1 - \frac12(1 - \cos q)^2$，因此
$$ V(q) - V(0) = \frac{g}{2R}(1 - \cos q)^2 , $$
当$0 < \lvert q\rvert \le \pi$时，该式为正值。这种情况下极小值也是严格的。
:::

::: solution exr:lagm-lorentz
记$\mathbf{x} = (x_1, x_2, x_3)$。则$\partial L/\partial v_i = mv_i + eA_i$，且沿一条曲线
$$ \frac{d}{dt}\frac{\partial L}{\partial v_i} = mx_i'' + e\frac{\partial A_i}{\partial t} + e\sum_j\frac{\partial A_i}{\partial x_j}x_j' , \qquad \frac{\partial L}{\partial x_i} = e\sum_j\frac{\partial A_j}{\partial x_i}x_j' - e\frac{\partial\phi}{\partial x_i} . $$
所以拉格朗日方程是
$$ mx_i'' = e\Bigl( -\frac{\partial\phi}{\partial x_i} - \frac{\partial A_i}{\partial t} \Bigr) + e\sum_jx_j'\Bigl( \frac{\partial A_j}{\partial x_i} - \frac{\partial A_i}{\partial x_j} \Bigr) . $$
第一个括号是电场分量$E_i$。对于$i = 1$，和为
$$ x_2'\Bigl( \frac{\partial A_2}{\partial x_1} - \frac{\partial A_1}{\partial x_2} \Bigr) - x_3'\Bigl( \frac{\partial A_1}{\partial x_3} - \frac{\partial A_3}{\partial x_1} \Bigr) = x_2'B_3 - x_3'B_2 , $$
即$\mathbf{x}' \times \mathbf{B}$的第一个分量。其余两个分量由下标循环变换得到。
:::

::: solution exr:lagm-leave-sphere
设$\alpha$为从顶部起的角度，因此$\theta = \pi - \alpha$在@eq:lagm-tension中成立。只要点位于球面上，其运动就类似于球面单摆。能量给出$\lvert\mathbf{x}'\rvert^2 = 2g\ell(1 - \cos\alpha)$。然后
$$ \mathbf{R} = -m\bigl( 2g(1 - \cos\alpha) - g\cos\alpha \bigr)\frac{\mathbf{x}}{\ell} = mg(3\cos\alpha - 2)\frac{\mathbf{x}}{\ell} . $$
球可以向外推，因此质点沿球面运动需要$3\cos\alpha \ge 2$。质点离开球面的位置为$\cos\alpha = \frac23$，即距顶部$48.19$度。该角度与$m$、$g$或$\ell$无关。
:::

::: solution exr:lagm-coordinate-free
设 $\tilde{v}^j = \sum_k(\partial\tilde{q}^j/\partial q^k)v^k$。有两个恒等式。首先，
$$ \frac{\partial\tilde{v}^j}{\partial v^i} = \frac{\partial\tilde{q}^j}{\partial q^i} . $$
其次，在一条曲线上
$$ \frac{d}{dt}\frac{\partial\tilde{q}^j}{\partial q^i} = \sum_k\frac{\partial^2\tilde{q}^j}{\partial q^k\,\partial q^i}(q^k)' = \frac{\partial\tilde{v}^j}{\partial q^i} \quad \text{at } v = q' . $$
将链式法则用于$L(q, v, t) = \tilde{L}(\tau(q), D\tau(q)v, t)$，得
$$ \frac{\partial L}{\partial v^i} = \sum_j\frac{\partial\tilde{L}}{\partial\tilde{v}^j}\frac{\partial\tilde{q}^j}{\partial q^i} , \qquad \frac{\partial L}{\partial q^i} = \sum_j\frac{\partial\tilde{L}}{\partial\tilde{q}^j}\frac{\partial\tilde{q}^j}{\partial q^i} + \sum_j\frac{\partial\tilde{L}}{\partial\tilde{v}^j}\frac{\partial\tilde{v}^j}{\partial q^i} . $$
沿曲线对第一个公式求导，并使用第二个恒等式：
$$ \frac{d}{dt}\frac{\partial L}{\partial v^i} = \sum_j\Bigl( \frac{d}{dt}\frac{\partial\tilde{L}}{\partial\tilde{v}^j} \Bigr)\frac{\partial\tilde{q}^j}{\partial q^i} + \sum_j\frac{\partial\tilde{L}}{\partial\tilde{v}^j}\frac{\partial\tilde{v}^j}{\partial q^i} . $$
减去$\partial L/\partial q^i$。含$\partial\tilde{v}^j/\partial q^i$的和项相互抵消，剩下$\sum_j(\partial\tilde{q}^j/\partial q^i)\,\tilde{\mathcal{E}}_j$。这正是@eq:lagm-covector。映射$\tau$的雅可比矩阵可逆，因此所有$\mathcal{E}_i$为零，当且仅当所有$\tilde{\mathcal{E}}_j$为零。
:::

::: solution exr:lagm-rolling-disk
1. 允许的速度是以下组合：
$$ X_1 = \frac{\partial}{\partial\varphi} , \qquad X_2 = r\cos\varphi\frac{\partial}{\partial x} + r\sin\varphi\frac{\partial}{\partial y} + \frac{\partial}{\partial\psi} . $$
这两个向量场在每一点上线性无关，因此$\mathcal{D} = \operatorname{span}(X_1, X_2)$是秩为$2$的分布。其括号为
$$ X_3 = [X_1, X_2] = -r\sin\varphi\frac{\partial}{\partial x} + r\cos\varphi\frac{\partial}{\partial y} . $$
它没有沿$\partial/\partial\psi$的分量，也没有沿$\partial/\partial\varphi$的分量，因此它属于$\mathcal{D}$仅当它等于$0$，而它永远不等于$0$。所以$\mathcal{D}$不是对合的，由@thm:frb-frobenius可知它不可积。

2. $X_1$和$X_2$的流都是允许的运动：圆盘原地转动，或沿直线滚动。因此在$M$上有$X_1f = 0$和$X_2f = 0$。于是$X_3f = X_1(X_2f) - X_2(X_1f) = 0$。同样地，$X_4f = 0$也成立，其中
$$ X_4 = [X_1, X_3] = -r\cos\varphi\frac{\partial}{\partial x} - r\sin\varphi\frac{\partial}{\partial y} . $$
在每一点，$X_1 = \partial/\partial\varphi$和$X_2 + X_4 = \partial/\partial\psi$，且$X_3, X_4$张成由$\partial/\partial x$和$\partial/\partial y$组成的平面。因此这四个向量场张成切空间，且$df = 0$。流形$M$连通，所以$f$为常数。同样这些向量场表明，方程$f = c$（其中$df \ne 0$）都不能被所有从其上出发的允许运动保持。否则$X_1$和$X_2$将与曲面$f = c$相切，它们的括号$X_3$和$X_4$也将与该曲面相切。但四个线性无关的向量放不进维数为$3$的切空间。
:::

::: solution exr:lagm-foucault
*方程。* 在地面坐标系中，坐标轴方向为东、北、向上，则$\boldsymbol{\Omega} = \Omega(0, \cos\beta, \sin\beta)$。$-2\,\boldsymbol{\Omega} \times \mathbf{y}'$的前两个分量是
$$ 2\Omega\sin\beta\,y_2' - 2\Omega\cos\beta\,y_3' , \qquad -2\Omega\sin\beta\,y_1' . $$
小球位于球面上，因此它相对于最低点的高度约为 $(y_1^2 + y_2^2)/(2\ell)$。所以 $y_3'$在小量 $y_1, y_2, y_1', y_2'$中是二阶量，我们将其忽略。张力为 $mg$加上一阶项。其水平分量为 $-mg\,y_i/\ell$加上二阶项。这得到 @eq:lagm-foucault。

*求解。* 设$\rho = \Omega\sin\beta$和$z = y_1 + iy_2$。两个方程为$z'' + 2i\rho z' + \nu^2z = 0$。令$z = e^{-i\rho t}w$。则$z' = e^{-i\rho t}(w' - i\rho w)$和$z'' = e^{-i\rho t}(w'' - 2i\rho w' - \rho^2w)$。含$w'$的项相消，且
$$ w'' + \mu^2w = 0 , \qquad \mu = \sqrt{\nu^2 + \rho^2} , \qquad z = e^{-i\rho t}\bigl( c_1e^{i\mu t} + c_2e^{-i\mu t} \bigr) . $$
因子$e^{-i\rho t}$使平面以速率$-\rho = -\Omega\sin\beta$转动。在随之转动的平面内，摆球作运动$w$，即以原点为中心、频率为$\mu$的椭圆运动。当$w'(0)$是$w(0)$的实倍数时，椭圆退化为线段，摆球在一个以速率$-\Omega\sin\beta$转动的平面内来回摆动。若从静止开始，则$w'(0) = i\rho w(0)$，椭圆的半轴为$\lvert w(0)\rvert$和$\lvert w(0)\rvert\,\rho/\mu$。对于地球，$\rho/\mu$非常小，因此椭圆看起来像一条线段。
:::

::: solution exr:lagm-time-energy
$\partial L/\partial v = e^{\gamma t}v$和$\partial L/\partial q = -e^{\gamma t}q$，因此方程为$q'' + \gamma q' + q = 0$，这是一个阻尼振子。能量函数为$E = e^{\gamma t}\bigl( \frac12v^2 + \frac12q^2 \bigr)$，由@thm:lagm-energy可知$E' = -\partial L/\partial t = -\gamma L$。

设$E$在运动过程中为常量。则$L = 0$，因此$q'^2 = q^2$在所有时刻成立。求导得：$2q'q'' = 2qq'$，并结合方程$q'(-\gamma q' - 2q) = 0$。若$q \ne 0$在某时刻成立，则$q' = \pm q \ne 0$，所以$\gamma q' = -2q$且$\gamma = 2$。但$\gamma < 2$。故$q = 0$在所有时刻成立。

最后，利用$q'' = -\gamma q' - q$，
$$ \frac{d}{dt}\Bigl( \frac{\gamma}{2}e^{\gamma t}qq' \Bigr) = \frac{\gamma}{2}e^{\gamma t}\bigl( \gamma qq' + q'^2 + qq'' \bigr) = \frac{\gamma}{2}e^{\gamma t}(q'^2 - q^2) = \gamma L . $$
所以$E + \frac{\gamma}{2}e^{\gamma t}qq'$的导数是$-\gamma L + \gamma L = 0$。
:::

::: solution exr:lagm-lagrange1788
1. 约束允许的位移是向量$\mathbf{w} = (\delta\mathbf{x}_1, \dots, \delta\mathbf{x}_N) \in T_{\mathbf{x}}Q$。$\mathbb{R}^d$的点积是各点点积的和。因此公式为$(m\mathbf{x}'' - \mathbf{F}) \cdot \mathbf{w} = 0$，即@eq:lagm-dalembert。

2. $t$与$s$中的导数可交换，因此得$(\delta\mathbf{x}_i)' = \delta(\mathbf{x}_i')$。乘积法则给出
$$ \frac{d}{dt}\sum_im_i\mathbf{x}_i' \cdot \delta\mathbf{x}_i = \sum_im_i\mathbf{x}_i'' \cdot \delta\mathbf{x}_i + \sum_im_i\mathbf{x}_i' \cdot \delta(\mathbf{x}_i') . $$
最后一个和是 $\delta\bigl( \frac12\sum_im_i\lvert\mathbf{x}_i'\rvert^2 \bigr) = \delta T$。

3. 对于家族 $q(t, s)$，设 $\delta q^k$ 为在 $s$ 中的导数。则 $\delta\mathbf{x} = \sum_k(\partial\mathbf{X}/\partial q^k)\,\delta q^k$，且如同证明 @prop:lagm-lagrange-equations 中一样，有 $\sum_im_i\mathbf{x}_i' \cdot \delta\mathbf{x}_i = \sum_k(\partial T/\partial v^k)\,\delta q^k$。另外，$\delta T = \sum_k\bigl( (\partial T/\partial q^k)\,\delta q^k + (\partial T/\partial v^k)(\delta q^k)' \bigr)$。因此第2部分变为
$$ \sum_im_i\mathbf{x}_i'' \cdot \delta\mathbf{x}_i = \sum_k\Bigl( \frac{d}{dt}\frac{\partial T}{\partial v^k} - \frac{\partial T}{\partial q^k} \Bigr)\delta q^k . $$
力产生$\sum_i\mathbf{F}_i \cdot \delta\mathbf{x}_i = -\delta U = -\sum_k(\partial U/\partial q^k)\,\delta q^k$。拉格朗日公式说明，对于所有$\delta q$，两边相等。每个时刻，数值$\delta q^k$是自由的，因此对于每个$k$
$$ \frac{d}{dt}\frac{\partial T}{\partial v^k} - \frac{\partial T}{\partial q^k} + \frac{\partial U}{\partial q^k} = 0 . $$
利用$L = T - U$和$\partial U/\partial v^k = 0$，这些就是拉格朗日方程。
:::

::: solution exr:lagm-cycloid
1. 速度是$a s'(1 + \cos s, \sin s)$，长度的平方是$2a^2(1 + \cos s)s'^2 = 4a^2\cos^2(s/2)\,s'^2$。这是$\sigma'^2$对于$\sigma = 4a\sin(s/2)$。高度是$y = 2a\sin^2(s/2) = \sigma^2/(8a)$。所以
$$ L = \tfrac12m\sigma'^2 - \frac{mg}{8a}\sigma^2 , \qquad \sigma'' = -\frac{g}{4a}\sigma . $$
这是一个谐振子，任何具有$\lvert\sigma\rvert < 4a$的运动其周期为$2\pi\sqrt{4a/g} = 4\pi\sqrt{a/g}$。

2. 取右侧脸颊 $C(u) = \bigl( a(u - \sin u), a(3 + \cos u) \bigr)$。它从齿尖 $C(0) = (0, 4a)$开始，
$$ C'(u) = a(1 - \cos u, -\sin u) = 2a\sin(u/2)\bigl( \sin(u/2), -\cos(u/2) \bigr) . $$
从尖端到$C(u)$的长度是$\int_0^u2a\sin(r/2)\,dr = 4a(1 - \cos(u/2))$。因此，螺纹的自由部分沿单位切向量$\bigl( \sin(u/2), -\cos(u/2) \bigr)$的长度为$4a\cos(u/2)$。小金位于
$$ \begin{aligned} x &= a(u - \sin u) + 4a\cos(u/2)\sin(u/2) = a(u + \sin u) , \\ y &= a(3 + \cos u) - 4a\cos^2(u/2) = a(1 - \cos u) . \end{aligned} $$
这是具有$s = u$的摆线。另一侧通过反射得到$s = -u$。摆锤的运动方向为$\bigl( \cos(u/2), \sin(u/2) \bigr)$，垂直于自由绳索，因此绳索的拉力是理想约束力。该运动与第一部分相同。
:::

::: solution exr:lagm-compute
两个起点以相同的步骤运行，并在$(\theta_1, \theta_2)$的差值长度超过$10^{-2}$时停止。该包的函数`SeparationTime`执行此操作。时间是

| 步骤 $h$ | $0.01$ | $0.005$ | $0.001$ |
| --- | --- | --- | --- |
| 从 $(2.5, 2)$ | $20.55$ | $20.545$ | $20.542$ |
| 从 $(1, 1)$ | 大于 $40$ | 大于 $40$ | 大于 $40$ |

第一行的三倍等于$0.01$，因此时间并非来自该步骤。由$(1, 1)$可知能量较低，距离增长缓慢，未达到$10^{-2}$直至$t = 40$。
:::

::: solution exr:lagm-lean
$v^2/2$的导数来自幂函数法则，$U(x)$的导数来自链式法则。最后一步加上了$v \cdot (-U'(x)) + U'(x)\,v = 0$。

```lean
example (U U' x v : ℝ → ℝ) (hU : ∀ q, HasDerivAt U (U' q) q)
    (hx : ∀ t, HasDerivAt x (v t) t) (hv : ∀ t, HasDerivAt v (-U' (x t)) t) (t : ℝ) :
    HasDerivAt (fun s => v s ^ 2 / 2 + U (x s)) 0 t := by
  have hT := ((hv t).pow 2).div_const 2
  have hP := (hU (x t)).comp t (hx t)
  refine (hT.add hP).congr_deriv ?_
  push_cast
  ring
```
:::
