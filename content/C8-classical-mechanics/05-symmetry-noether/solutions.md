---
title: 答案与解法
---

## 自我检测

::: answer chk:symn-opening
1. 在直角坐标系中仅有$z$。在柱坐标系中$L = \frac12m(r'^2 + r^2\theta'^2 + z'^2) - U(r^2)$，因此$\theta$和$z$是循环的。
2. 坐标$q_2$是循环的，具有$p_2 = (1 + q_1^2)v_2$。这是常量，但$v_2 = p_2/(1 + q_1^2)$会随$q_1$变化，除非$p_2 = 0$。
3. 不，因为$\partial L/\partial z = -mg \ne 0$。由@eq:symn-p-rate可知，$p_z = mz'$以恒定速率$mg$下落。
:::

::: answer chk:symn-actions
1. $Dh = \begin{pmatrix} 1 & 2y \\ 0 & 1 \end{pmatrix}$。在$(0, 1)$处，像点是$(1, 1)$，像速度是$(1 + 2, 1) = (3, 1)$。
2. $L(ax, av) = a^2L(x, v)$，因此恰好适用于$a = 1$和$a = -1$。
3. 这里$X^1 = -y$和$X^2 = x$。第一个和是$-y \cdot (-2xU') + x \cdot (-2yU') = 0$。在第二个和中$\partial X^1/\partial y = -1$和$\partial X^2/\partial x = 1$，所以是$-y'x' + x'y' = 0$。
:::

::: answer chk:symn-noether
1. 平移$h_s(x, y) = (x + s, y + s)$保持$x - y$和速度不变。生成元是$(1, 1)$，积分是$x' + y'$。
2. 绕轴线的旋转保持锥面和势能$mgz$不变。积分是$M_z = mr^2\varphi'$，其中$r$是到轴线的距离。
3. 那么$\gamma_s = h_s \circ \gamma$，作用量不依赖于$s$。分部积分现在带有端点项：$0 = [I_X]_a^b - \int_a^b \sum_i \mathcal{E}_iX^i\,dt$。在一条运动上$\mathcal{E}_i = 0$，所以$I_X$在$a$和$b$处取相同的值。这是另一个简短的证明。
:::

::: answer chk:symn-momentum-map
1. 李代数是$\mathbb{R}^2$，其中$\exp(s\xi) = s\xi$，所以$\xi_Q = \xi$和$\langle J, \xi\rangle = m\mathbf{v} \cdot \xi$。因此$J = m\mathbf{v}$，即动量。
2. 由@eq:symn-so3可知，新的$\mathbf{M}$是$R(0, 0, 2)$。旋转将$\mathbf{e}_2$映射到$\mathbf{e}_3$，并将$\mathbf{e}_3$映射到$-\mathbf{e}_2$，因此$\mathbf{M} = (0, -2, 0)$。
3. 关于原点的旋转和时间的平移保持$L$。因此$\mathbf{M}$和$E$是常量，共四个数值。平移会使物体远离太阳，所以$\mathbf{P}$和$\mathbf{K}$通常会发生变化。
:::

::: answer chk:symn-time
1. $\hat{L} = \frac{mw^2}{2u} - U(q)u$和$\partial\hat{L}/\partial u = -\frac{mw^2}{2u^2} - U = -\bigl( \frac12mv^2 + U \bigr)$，其中$v = w/u$。
2. 由@eq:lagm-frame-energy可知，能量函数是$\frac12m\lvert\mathbf{y}'\rvert^2 + U$减去离心部分，且为常量，因为在环坐标中$L$与$t$无关。它不是$T + U$，因为$T$的离心部分符号相反。电动机对珠子做功。
3. $K = m(x_0 + v_0t) - tmv_0 = mx_0$.
:::

::: answer chk:symn-routh
1. $U_{\mathrm{eff}}' = \sin\theta - c^2\cos\theta/\sin^3\theta$，这对$c^2 = \sin^4\theta/\cos\theta$给出$0$。在$60$度时，这等于$\frac{9}{16} \cdot 2 = \frac98$，因此$c = \pm\frac{3}{2\sqrt2}$。由于在两端$U_{\mathrm{eff}} \to \infty$，且这是唯一的临界点，所以它是最小值。
2. $p_1 = v^1 + v^2 = c$给出$\psi = c - v^2$。因此$R = \frac12\psi^2 + \psi v^2 + (v^2)^2 - U - c\psi = \frac12(v^2)^2 + cv^2 - \frac12c^2 - U(q^2)$。该方程为$(q^2)'' = -U'(q^2)$。线性项$cv^2$是时间导数，不产生力。
3. 这里$p_1 = q^2$不包含$v^1$，所以无法由$\partial^2L/\partial(v^1)^2 = 0$和$p_1 = c$解出$v^1$。
:::

::: answer chk:symn-similarity
1. $k = 4$，所以周期得到因子$4^{1 - 2} = \frac14$。
2. $\langle T\rangle/E = k/(k + 2) = \frac23$.
3. 尺寸之比为$27^{2/3} = 9$。能量之比为$9^{-1} = \frac19$，较大的轨道比上较小的轨道。
:::

::: answer chk:symn-hidden
1. 是的，$\mathbf{M} \cdot \mathbf{w} = m\mathbf{v} \cdot (\mathbf{w} \times \mathbf{x})$。这个场是$\mathbf{w} \times \mathbf{x}$，是关于$\mathbf{w}$的旋转的生成元。
2. 是的，每单位质量的能量相同，所以$a$相同。由@prop:nwtn-third-law可知，周期仅取决于$a$和行星的质量。
3. $\lvert\mathbf{M}\rvert^2 = 1.44$和$\lvert\mathbf{D}\rvert^2 = 0.44^2/0.56 = 0.345714$。和是$1.785714 = 1/0.56$，正如@eq:symn-spheres所说。
:::

## 练习题

::: solution exr:symn-charge
$p_y = my' + eBx$是常数。称它为$eBx_0$，因此$my' = -eB(x - x_0)$。函数$x$的拉格朗日方程是$mx'' = eBy'$。两者结合得$x'' = -(eB/m)^2(x - x_0)$。所以$x$绕$x_0$摆动，而$x_0$由常数$p_y$固定。
:::

::: solution exr:symn-lifts
四个映射都保持$U = x^2y^2$不变。由@prop:symn-natural可知，对称性还必须是等距变换。前三个是线性且正交的，所以它们是对称性。第四个改变了$(1, 0)$的长度，所以它不是对称性。势能在平面内的任何直线上或任何圆上都不保持恒定，所以平面内没有等距变换的一参数群能保持它。诺特定理不能由$Q$的映射给出积分。（能量仍然守恒。）

详细来说，平面的一参数等距变换群要么是平凡的，要么是由平移构成的，要么是由绕某一点的旋转构成的。平移的轨道都是某一方向的直线，而旋转的轨道都是绕某一点的圆。在不是轴线的直线上，$x^2y^2$是参数的$2$次或$4$次多项式，因此它不是常数。在圆上它也不是常数，因为没有任何圆位于两条坐标轴或双曲线$xy = c$内。
:::

::: solution exr:symn-screw-chart
$L = \frac12m(r'^2 + r^2\theta'^2 + z'^2) - f(r, \theta - z/\beta)$。这些映射是 $(r, \theta + s, z + \beta s)$，生成元是 $(0, 1, \beta)$，所以 $I = mr^2\theta' + \beta mz'$。

当$\theta' = w' + z'/\beta$时，
$$ L = \tfrac12m\Bigl( r'^2 + r^2\bigl( w' + \tfrac1\beta z' \bigr)^2 + z'^2 \Bigr) - f(r, w) . $$
所以$z$是循环坐标。它的动量是$p_z = \frac{m}{\beta}r^2\theta' + mz' = I/\beta$，这不是旧坐标卡中的$mz'$。该对称性使新坐标卡中的一个坐标发生平移。
:::

::: solution exr:symn-polar
角是循环的当且仅当$\partial U/\partial\theta = 0$，也就是当$U$只依赖于$r$时。对于重量$\frac{d}{dt}p_\theta = -\partial U/\partial\theta = -mgr\cos\theta = -mgx$。这正是$xF_y - yF_x$与$\mathbf{F} = (0, -mg)$，即该重量关于原点的力矩。
:::

::: solution exr:symn-cyclic
设$q^1$在某一坐标系中是循环的。该坐标系中的场$X = \partial/\partial q^1$的分量为$(1, 0, \dots, 0)$，这些分量是常数。因此，@eq:symn-infinitesimal的左边是$\partial L/\partial q^1 = 0$，而$X$保持$L$。由@thm:symn-noether可知，对于局部流$q^1 \mapsto q^1 + s$，函数$I_X = \partial L/\partial v^1 = p_1$在该坐标系中的每一条轨迹上都是常数。
:::

::: solution exr:symn-clairaut
这里$L = \frac12m\lvert v\rvert^2$以及绕轴的旋转都是表面的等距变换。该积分是$mr^2\varphi'$，如@ex:symn-shift-rotation所示。速度沿平行线的分量是$r\varphi'$，且为$\lvert v\rvert\cos\alpha$。因此$r\lvert v\rvert\cos\alpha$是常数。由能量$\lvert v\rvert$可知$r\cos\alpha$也是常数。

沿纬线出发时，$\cos\alpha = 1$和$r = r_0$（或$\cos\alpha = -1$，理由相同）。因此，$r\cos\alpha = r_0$始终成立，$r = r_0/\cos\alpha \ge r_0$。
:::

::: solution exr:symn-so2
旋转保持$\lvert\mathbf{v}\rvert$，也保持$x_1v_2 - x_2v_1$的行列式，因此保持$L$不变。由$\partial L/\partial\mathbf{v} = m\mathbf{v} + \frac12eB(-x_2, x_1)$和$\xi_Q = \xi(-x_2, x_1)$可得，
$$ J = m(x_1v_2 - x_2v_1) + \tfrac12eB\lvert\mathbf{x}\rvert^2 . $$
$J$由@thm:symn-momentum-map可知为常数。因此当$\lvert\mathbf{x}\rvert$变化时，角动量$m(x_1v_2 - x_2v_1)$会发生变化。对于$eB \ne 0$，仅在关于原点的圆周及静止点上才是常数。
:::

::: solution exr:symn-oscillator
这里$U = x^{2n}/(2n)$，其中$k = 2n$。对$A > 0$，设$x(t)$是从$x = 1$处静止开始的运动。它是周期的，因为$U$只在$0$处有临界点且为偶函数；设其周期为$T_1$。由@prop:symn-similarity和$c = A$，运动$Ax(t/\lambda)$、$\lambda = A^{1 - n}$从$A$处静止开始。因此$T(A) = A^{1 - n}T_1$。它不依赖于$A$，当且仅当$n = 1$。对$n = 2$，周期与$1/A$成正比。
:::

::: solution exr:symn-virial
对@eq:symn-homogeneous关于$c$在$c = 1$处求导。这就是欧拉关系式$\sum_i \mathbf{x}_i \cdot \partial U/\partial\mathbf{x}_i = kU$。令$G = \sum_i m_i\mathbf{x}_i \cdot \mathbf{x}_i'$。那么
$$ G' = \sum_i m_i\lvert\mathbf{x}_i'\rvert^2 + \sum_i \mathbf{x}_i \cdot m_i\mathbf{x}_i'' = 2T - \sum_i \mathbf{x}_i \cdot \frac{\partial U}{\partial\mathbf{x}_i} = 2T - kU . $$
从$0$积分到$\tau$，再除以$\tau$：
$$ 2\langle T\rangle_\tau - k\langle U\rangle_\tau = \frac{G(\tau) - G(0)}{\tau} . $$
若对所有$i$和$t$，有$\lvert\mathbf{x}_i\rvert \le a$且$\lvert\mathbf{x}_i'\rvert \le b$，则$\lvert G\rvert \le mab$，其中$m = \sum_i m_i$。因此右边至多$C/\tau$，其中$C = 2mab$，且它趋近于$0$。

能量$E = T + U$是常数，因此$\langle U\rangle_\tau = E - \langle T\rangle_\tau$。左边则变为$(k + 2)\langle T\rangle_\tau - kE$。对于$k \ne -2$，我们得到$\langle T\rangle_\tau \to kE/(k + 2)$和$\langle U\rangle_\tau \to E - kE/(k + 2) = 2E/(k + 2)$。
:::

::: solution exr:symn-spherical
在@eq:lagm-spherical-l中代入$\varphi' = \psi = c/(m\ell^2\sin^2\theta)$并减去$c\psi$：
$$ R = \tfrac12m\ell^2\theta'^2 + \frac{c^2}{2m\ell^2\sin^2\theta} + mg\ell\cos\theta - \frac{c^2}{m\ell^2\sin^2\theta} . $$
这是@eq:symn-spherical-r。它的势能有
$$ U_{\mathrm{eff}}'(\theta) = -\frac{c^2\cos\theta}{m\ell^2\sin^3\theta} + mg\ell\sin\theta . $$
它在$0$处恰好等于$\cos\theta > 0$和$\sin^4\theta/\cos\theta = c^2/(m^2g\ell^3)$。左边在$(0, \pi/2)$上从$0$增大到$\infty$，因此这样的$\theta_0$恰有一个。当$U_{\mathrm{eff}} \to \infty$在$0$和$\pi$处时，最小值就在那里取得。

在$\theta_0$处，二阶导数为（其中$c^2/(m\ell^2) = mg\ell\sin^4\theta_0/\cos\theta_0$）：
$$ \frac{c^2}{m\ell^2}\Bigl( \frac{1}{\sin^2\theta_0} + \frac{3\cos^2\theta_0}{\sin^4\theta_0} \Bigr) + mg\ell\cos\theta_0 = mg\ell\,\frac{1 + 3\cos^2\theta_0}{\cos\theta_0} . $$
在$\theta_0$附近，方程$m\ell^2\theta'' = -U_{\mathrm{eff}}'(\theta)$的线性部分为$\theta'' = -\nu^2(\theta - \theta_0)$，其中$\nu$为给定值。对于小的$\theta_0$，它近似为$\nu \approx 2\sqrt{g/\ell}$。小运动是椭圆，在一圈中，从中心到质点的距离摆动两次。
:::

::: solution exr:symn-lean
这两个命题都在 Mathlib 中。第二个命题展开一个括号与括号的乘积，然后根据定义，该括号就是叉积。

```lean
example (a b c : Fin 3 → ℝ) :
    crossProduct a (crossProduct b c) + crossProduct b (crossProduct c a)
      + crossProduct c (crossProduct a b) = 0 := by
  exact jacobi_cross a b c

attribute [local instance] Cross.lieRing

example (a b c : Fin 3 → ℝ) :
    ⁅⁅a, b⁆, c⁆ = crossProduct a (crossProduct b c) - crossProduct b (crossProduct a c) := by
  rw [lie_lie]
  rfl
```

第二行表示将$\widehat{\mathbf{a} \times \mathbf{b}} = \hat{\mathbf{a}}\hat{\mathbf{b}} - \hat{\mathbf{b}}\hat{\mathbf{a}}$应用于$\mathbf{c}$。
:::

::: solution exr:symn-three-bodies
包 `examples/C8/noether` 中的测试 `TestThreeBodies` 计算这些值。

| $h$ | $\mathbf{M}$的误差 | $E$的误差 |
| --- | --- | --- |
| $0.02$ | $8.83 \times 10^{-9}$ | $1.76 \times 10^{-8}$ |
| $0.01$ | $4.84 \times 10^{-10}$ | $1.21 \times 10^{-9}$ |
| $0.005$ | $2.86 \times 10^{-11}$ | $7.91 \times 10^{-11}$ |

$\mathbf{P}$和$\mathbf{K}$的误差在每一步都保持在$10^{-12}$以下，因为这些积分是状态的线性函数。另外两项在$\mathbf{M}$时分别缩小到原来的1/$18.2$和1/$16.9$，在$E$时分别缩小到原来的1/$14.6$和1/$15.3$。这接近$2^4 = 16$。不要期望在每个区间都有这个因子。对于$0 \le t \le 10$，$\mathbf{M}$的误差从第一步到第二步缩小到原来的1/$28.3$，因此在那里$h$还不够小，无法显示阶数。
:::

::: solution exr:symn-noether
在运动过程中 $\frac{d}{dt}\frac{\partial L}{\partial v^i} = \frac{\partial L}{\partial q^i}$。因此乘积法则和 @eq:symn-quasi 给出
$$ \frac{d}{dt}\sum_i \frac{\partial L}{\partial v^i}X^i = \sum_i \Bigl( \frac{\partial L}{\partial q^i}X^i + \frac{\partial L}{\partial v^i}\frac{d}{dt}X^i \Bigr) = \frac{d}{dt}f(q(t), t) . $$
所以$\sum_i \frac{\partial L}{\partial v^i}X^i - f$在每张坐标图中的导数为$0$。由@eq:symn-fiber可知，它与坐标图无关，因此在整个运动过程中保持不变。

如果$X$不依赖于$t$，则$\frac{d}{dt}X^i = \sum_j \frac{\partial X^i}{\partial q^j}(q^j)'$。如果$X$保持$L$不变，则@eq:symn-infinitesimal是@eq:symn-quasi，且$f = 0$。所以$I_X$是常数。

对于重力势能和$X = \mathbf{e}_3$，@eq:symn-quasi的左边是$\partial L/\partial z = -mg = \frac{d}{dt}(-mgt)$。因此$f = -mgt$，积分是$mz' + mgt$。沿$z$的移动不保持$L$，但会把它改变一个时间导数。
:::

::: solution exr:symn-equivariance
对于$\zeta \in \mathfrak{g}$，曲线$s \mapsto g\exp(s\zeta)g^{-1}$是一个一参数子群，其在$0$处的导数为$\mathrm{Ad}_g\zeta$。由@thm:lgp-exponential可知，它为$\exp(s\,\mathrm{Ad}_g\zeta)$。所以
$$ \Phi_g(\exp(s\zeta) \cdot p) = g\exp(s\zeta)g^{-1} \cdot (g \cdot p) = \exp(s\,\mathrm{Ad}_g\zeta) \cdot (g \cdot p) . $$
在$s = 0$处的导数是$d(\Phi_g)_p(\zeta_Q(p)) = (\mathrm{Ad}_g\zeta)_Q(g \cdot p)$。代入$\zeta = \mathrm{Ad}_{g^{-1}}\xi$。由于$\mathrm{Ad}_g\mathrm{Ad}_{g^{-1}}$是恒等函数的导数，即$\mathrm{Ad}_g\zeta = \xi$，这就是第一个结论。

因为$\Phi_g$是对称性，且$d(\Phi_g)_p$是线性的，
$$ L\bigl( g \cdot p, d(\Phi_g)_p(v) + s\,d(\Phi_g)_p(w) \bigr) = L(p, v + sw) , \qquad v, w \in T_pQ . $$
在$s = 0$处的导数是
$$ \Bigl\langle\frac{\partial L}{\partial v}(g \cdot (p, v)), d(\Phi_g)_p(w)\Bigr\rangle = \Bigl\langle\frac{\partial L}{\partial v}(p, v), w\Bigr\rangle . $$
取 $w = (\mathrm{Ad}_{g^{-1}}\xi)_Q(p)$。由第一个结论，左边是 $\langle\frac{\partial L}{\partial v}(g \cdot (p, v)), \xi_Q(g \cdot p)\rangle = \langle J(g \cdot (p, v)), \xi\rangle$。右边是 $\langle J(p, v), \mathrm{Ad}_{g^{-1}}\xi\rangle$。
:::

::: solution exr:symn-ten-integrals
第一部分。首先，$Q$是连通的。设$\mathbf{x}, \mathbf{y} \in Q$。对一对$i < j$，令$\mathbf{d} = \mathbf{x}_i - \mathbf{x}_j \ne \mathbf{0}$。从$\mathbf{x}$到$\mathbf{z}$的线段上，物体$i$和$j$只在$\mathbf{z}_i - \mathbf{z}_j$位于射线$\{-s\mathbf{d} : s \ge 0\}$上时才会碰撞。对$\mathbf{y}$也同样。有限多个条件“$\mathbf{z}_i - \mathbf{z}_j$位于两条射线之一上”定义了没有内点的闭集，它们的并集也没有内点。所以可以选取不在所有这些条件中的$\mathbf{z}$，而从$\mathbf{x}$经$\mathbf{z}$到$\mathbf{y}$的路径始终在$Q$内。

取$g = (R, \mathbf{b})$，记$g\mathbf{x} = (R\mathbf{x}_i + \mathbf{b})_i$。由@prop:nwtn-galilean-invariance，$\mathbf{F}_i(g\mathbf{x}) = R\mathbf{F}_i(\mathbf{x})$。所以函数$U(g\mathbf{x})$的梯度是$R^{\mathsf T}\frac{\partial U}{\partial\mathbf{x}_i}(g\mathbf{x}) = \frac{\partial U}{\partial\mathbf{x}_i}(\mathbf{x})$。由于$Q$是连通的，$U(g\mathbf{x}) - U(\mathbf{x}) = c(g)$是常数。由$U(gg'\mathbf{x}) - U(\mathbf{x}) = [U(gg'\mathbf{x}) - U(g'\mathbf{x})] + [U(g'\mathbf{x}) - U(\mathbf{x})]$得$c(gg') = c(g) + c(g')$。所以$c(g^{-1}) = -c(g)$，且$c(ghg^{-1}) = c(h)$。

对于平移$h = (I, \mathbf{b})$，选取旋转$R$：绕垂直于$\mathbf{b}$的轴转$180$度。那么$RhR^{-1}$就是平移$R\mathbf{b} = -\mathbf{b}$，即$h^{-1}$。所以$c(h) = -c(h)$，且$c(h) = 0$。对于旋转$R$，取其幂$R^n$。则$c(R^n) = nc(R)$。但$c$在紧群$SO(3)$上连续，因此在该群上有界，所以$c(R) = 0$。由于$(R, \mathbf{b})$是一个旋转接一个平移，故$c = 0$。

第二部分。设$U$具有该性质。由$s\mathbf{b}$的平移和绕各轴的旋转都保持$Q$和$L = T - U$。由@ex:symn-shift-rotation，对所有$\mathbf{b}$和$\mathbf{n}$，$\mathbf{P} \cdot \mathbf{b}$和$\mathbf{M} \cdot \mathbf{n}$都是常数。$L$不依赖于$t$，所以由@thm:lagm-energy，$E = T + U$是常数。

第三部分：我们有$m\mathbf{X}' = \mathbf{P}$和$\mathbf{P}' = \mathbf{0}$。所以$\mathbf{K}' = \mathbf{P} - \mathbf{P} - t\mathbf{P}' = \mathbf{0}$，在$t = 0$处的值是$m\mathbf{X}(0)$。
:::

::: solution exr:symn-boost
新的速度是$\mathbf{x}_i' + s\mathbf{u}$。势能不变，因为每个时刻所有点都平移同一个向量$st\mathbf{u}$。动能的变化是
$$ \sum_i m_i\bigl( s\,\mathbf{x}_i' \cdot \mathbf{u} + \tfrac12s^2\lvert\mathbf{u}\rvert^2 \bigr) = s\,m\mathbf{X}' \cdot \mathbf{u} + \tfrac12s^2m\lvert\mathbf{u}\rvert^2 , $$
这就是时间导数 @eq:symn-boost。

现在在@prop:symn-up-to-derivative中取$X = (t\mathbf{u}, \dots, t\mathbf{u})$。$U(\mathbf{x}_i + s\mathbf{u}) = U(\mathbf{x}_i)$在$s = 0$处的导数是$\sum_i \frac{\partial U}{\partial\mathbf{x}_i} \cdot \mathbf{u} = 0$。所以@eq:symn-quasi的左边是$\sum_i m_i\mathbf{x}_i' \cdot \mathbf{u} = \frac{d}{dt}(m\mathbf{X} \cdot \mathbf{u})$，且$f = m\mathbf{X} \cdot \mathbf{u}$。积分是$\sum_i m_i\mathbf{x}_i' \cdot t\mathbf{u} - m\mathbf{X} \cdot \mathbf{u} = (t\mathbf{P} - m\mathbf{X}) \cdot \mathbf{u} = -\mathbf{K} \cdot \mathbf{u}$。
:::

::: solution exr:symn-noether1918
1. 每个$X_a$保持$L$，因此@eq:symn-identity中的括号是$0$，且$\sum_i \mathcal{E}_iX_a^i = \frac{d}{dt}I_{X_a}$沿每条曲线成立。诺特称这样的表达式为散度。在一维情况下，它是导数。在运动下，左边是$0$，这等于@thm:symn-noether。
2. $\hat{L}(q, t, \kappa w, \kappa u) = L(q, \frac{\kappa w}{\kappa u}, t)\kappa u = \kappa\hat{L}(q, t, w, u)$。设$\tau = \phi(\sigma)$，其中$\phi' > 0$。$\sigma$中的速度是$\tau$中速度的$\phi'$倍，所以$\hat{L}$得到因子$\phi'(\sigma)$。由于$d\tau = \phi'(\sigma)\,d\sigma$，两个积分相等。这个群依赖于一个任意函数$\phi$。
3. 设$\hat{E} = \sum_i w^i\frac{\partial\hat{L}}{\partial w^i} + u\frac{\partial\hat{L}}{\partial u} - \hat{L}$是$\hat{L}$的能量函数。第2部分中$\kappa$的导数在$\kappa = 1$处表明：在每个状态都有$\hat{E} = 0$。另一方面，由乘积法则和链式法则，沿每条曲线有
$$ \frac{d\hat{E}}{d\tau} = \sum_i w^i\hat{\mathcal{E}}_i + u\hat{\mathcal{E}}_t , $$
因为$\hat{L}$不依赖于$\tau$，且含$dw^i/d\tau$和$du/d\tau$的项相消。所以右边是$0$。$\hat{L}$的$n + 1$个方程满足一个恒等式，这就是$t$的方程没有带来新内容的原因。
4. $y = (w, u)$. 关系 $\sum_j y^j\,\partial\hat{L}/\partial y^j = \hat{L}$ 对所有 $y$ 成立，且满足 $u > 0$。它在 $y^i$ 的导数为 $\sum_j y^j\,\partial^2\hat{L}/\partial y^i\partial y^j = 0$。因此，该矩阵将向量 $y \ne 0$ 映射到 $0$。
:::

::: solution exr:symn-jacobi
1. 在转动参考系中，两个物体所受的力来自单位质量的势能$-(1 - \mu)/r_1 - \mu/r_2$，它不依赖于$t$。由@eq:lagm-frame-energy（取$\Omega = 1$和$y_3 = 0$），能量函数是$\frac12\lvert\mathbf{y}'\rvert^2 + V(\mathbf{y})$，而@thm:lagm-energy说明它是常数。由@eq:symn-turning，它在静止参考系中是$E - M_z$。
2. 转动参考系中的方程是$\mathbf{y}'' + 2\mathbf{e}_3 \times \mathbf{y}' = -\nabla V$，所以平衡点是$V$的临界点。设$S = (1 - \mu)/r_1^3 + \mu/r_2^3$。那么
$$ \frac{\partial V}{\partial y_2} = y_2(S - 1) , \qquad \frac{\partial V}{\partial y_1} = y_1(S - 1) + \mu(1 - \mu)\Bigl( \frac{1}{r_1^3} - \frac{1}{r_2^3} \Bigr) . $$
若$y_2 \ne 0$，第一个得到$S = 1$，第二个得到$r_1 = r_2$，然后$S = 1/r_1^3 = 1$给出$r_1 = 1$。存在两个这样的点，$(\frac12 - \mu, \pm\frac12\sqrt3)$。它们与两个天体共同构成等边三角形。
3. 在直线$y_2 = 0$上，第一个方程成立。函数$V(y_1, 0)$的二阶导数是
$$ -\frac{2(1 - \mu)}{r_1^3} - \frac{2\mu}{r_2^3} - 1 < 0 . $$
所以$\partial V/\partial y_1$在每一个区间上严格递减。它在每个区间的左端点趋近于$+\infty$，在右端点趋近于$-\infty$。因此它在每个区间内恰好有一个零点。
4. 二分法求零点。`effectiveGradient`返回$V$的两个导数。

```go file=examples/C8/noether/noether.go region=equilibria
root := func(lo, hi float64) float64 { // V' falls from +inf to -inf
    for i := 0; i < 200; i++ {
        mid := (lo + hi) / 2
        if g, _ := effectiveGradient(mu, mid, 0); g > 0 {
            lo = mid
        } else {
            hi = mid
        }
    }
    return (lo + hi) / 2
}
h := math.Sqrt(3) / 2
return [5][2]float64{
    {root(-mu, 1-mu), 0}, {root(1-mu, 3), 0}, {root(-3, -mu), 0},
    {0.5 - mu, h}, {0.5 - mu, -h},
}
```

零点位于$(-3, 3)$，因为当$r_1 \ge 1$和$r_2 \ge 1$同时成立时，有$\lvert\partial V/\partial y_1 + y_1\rvert \le 1$。对于$\mu = 0.01$：

| $y_1$ | $y_2$ | $V$ |
| --- | --- | --- |
| $0.848079$ | $0$ | $-1.583821$ |
| $1.146765$ | $0$ | $-1.577160$ |
| $-1.004167$ | $0$ | $-1.504999$ |
| $0.49$ | $\pm0.866025$ | $-1.495050$ |
:::
