---
title: 答案与解法
---

## 自我检测

::: answer chk:msf-variation
1. 这里$\mathbf{x}^t(u, v) = (u, v, t)$，是一族平行平面。每个$\mathbf{x}^t$都有相同的面积元$1$，所以$A(t)$为常数，$A'(0) = 0$，与$H = 0$一致。
2. 在坐标图$(r\cos u, r\sin u, v)$（其中$N = (\cos u, \sin u, 0)$）下，我们得到$E = r^2$，$F = 0$，$G = 1$，$e = -r$和$f = g = 0$。所以$H = -r/(2r^2) = -1/(2r)$。于是$A'(0) = \iint \sqrt{EG - F^2} \, du \, dv / r > 0$，因此$t < 0$使面积变小：圆柱收缩。
3. 对于$h = x^2 - y^2$，式@eq:msf-minimal-equation的左边是$2(1 + 4y^2) - 2(1 + 4x^2) = 8(y^2 - x^2)$。它在原点处为$0$，在$(1, 0)$处为$-8$，所以图不是极小曲面。
:::

::: answer chk:msf-examples
1. 圆柱是由$\rho = 1$生成的旋转曲面，并且$\rho\rho'' - 1 - \rho'^2 = -1 \ne 0$。由@lem:msf-revolution-mean得$H = -\frac12$。
2. 在$z = 0$处半径为$a$，所以$a = 2$。在$z = 1$处需要$a\cosh(1/a) = 2$。除以$2$，得$a/2$；它是过半径为$1$、位于高度$\pm\frac12$的圆环的悬链面的参数。由@sec:msf-plateau，$a/2 = 0.848338$或$0.235095$，所以$a \approx 1.6967$或$a \approx 0.4702$。
3. 其和为$\log(\cos y/\cos x) + \log(\cos x/\cos y) = 0$。
:::

::: answer chk:msf-isothermal
1. 该坐标图由$E = G = \lambda^2 = 4/(1 + r^2)^2$，由@eq:rsf-stereo-metric给出。计算得$\Delta\mathbf{x} = -8\mathbf{x}/(1 + r^2)^2 = -2\lambda^2 \mathbf{x}$。单位法向量$\mathbf{x}_u \times \mathbf{x}_v / \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$是内向法向量$-\mathbf{x}$，对它来说$H = 1$。所以$2\lambda^2 H N = -2\lambda^2\mathbf{x}$，正如@eq:msf-laplace所述。
2. 于是$p = q = 0$，$W = 1$，$F_1 = x$和$F_2 = y$均精确到常数，所以$\boldsymbol{\psi}(x, y) = (2x, 2y)$。新坐标图有$E = G = \frac14$，这与$W^2/(2W + 2)$一致。
3. 在单位球面上$\Delta\ell = 4\lambda^2 + 2\langle \mathbf{x}, \Delta\mathbf{x} \rangle = 4\lambda^2 - 4\lambda^2 = 0$，因为$\Delta\mathbf{x} \ne \mathbf{0}$。所以$\ell$是常数，并不矛盾。
:::

::: answer chk:msf-weierstrass
1. 这里$\phi = (1, i, 0)$，$\Phi = (z, iz, 0)$，所以$\mathbf{x}(u, v) = (u, -v, 0)$。这是平面$z = 0$。
2. 共轭曲面由数据$(2i, 0)$得到，其中$\Phi = (iz, -z, 0)$，$\mathbf{x}^*(u, v) = (-v, -u, 0)$。它是同一平面，只是坐标图不同。
3. 和为$1^2 + i^2 + 0^2 = 0$。第1题中的坐标图$(u, -v, 0)$对应的正是这些$\phi_k$。
:::

::: answer chk:msf-gauss-map
1. 在$z = 0$，@eq:msf-curvature，$f = 1$时，$g = z$给出$K = -16$。
2. 螺旋面$(v\cos u, v\sin u, cu)$在绕轴旋转$2\pi$并沿轴移动$2\pi c$的螺旋运动中映射到自身。该运动不改变法向量，因此点$(u, v)$和$(u + 2\pi, v)$具有相同的法向量。
3. 我们需要$4\pi R^2/(1 + R^2) = 2\pi$，也就是$R = 1$。
:::

::: answer chk:msf-plateau
1. 圆内的平面区域。两个圆不是一条闭合曲线，连接它们的薄膜——悬链面——属于环形，而不是盘形。
2. 宽悬链面$c = 0.6$的参数为$a = 0.745071$，面积为$6.99964$，大于两个圆盘的面积$2\pi \approx 6.28319$。因此，圆盘的面积更小。
3. 然后 $p = q = 0$ 和 $d^2 h_{xy} = 0$，所以 $A = C = 1$，而 @eq:msf-relax 得到 $\frac14(h_{i+1,j} + h_{i-1,j} + h_{i,j+1} + h_{i,j-1})$。
:::

## 练习

::: solution exr:msf-helicoid
1. 我们有$\mathbf{x}_u = (-v\sin u, v\cos u, c)$和$\mathbf{x}_v = (\cos u, \sin u, 0)$，所以得到$E = v^2 + c^2$、$F = 0$和$G = 1$。
2. 叉积是 $\mathbf{x}_u \times \mathbf{x}_v = (-c\sin u, c\cos u, -v)$，长度为 $\sqrt{v^2 + c^2}$。利用 $\mathbf{x}_{uu} = (-v\cos u, -v\sin u, 0)$、$\mathbf{x}_{uv} = (-\sin u, \cos u, 0)$ 和 $\mathbf{x}_{vv} = \mathbf{0}$，可得 $e = \langle \mathbf{x}_{uu}, N \rangle = 0$、$f = c/\sqrt{v^2 + c^2}$ 和 $g = 0$。
3. 然后 $H = (eG - 2fF + gE)/(2(EG - F^2)) = 0$ 和 $K = (eg - f^2)/(EG - F^2) = -c^2/(v^2 + c^2)^2$。值 $\lvert K \rvert$ 在轴 $v = 0$ 上最大，此时为 $1/c^2$。
:::

::: solution exr:msf-catenoid-isothermal
1. 我们有
$$ \begin{gathered} \mathbf{x}_u = (-a\cosh(z/a)\sin u, a\cosh(z/a)\cos u, 0) , \\ \mathbf{x}_z = (\sinh(z/a)\cos u, \sinh(z/a)\sin u, 1) . \end{gathered} $$
所以 $E = a^2\cosh^2(z/a)$，$F = 0$和$G = 1 + \sinh^2(z/a) = \cosh^2(z/a)$。然后 $E = G$当且仅当 $a = 1$。
2. 当$z = av$时，参数表示为$a(\cosh v\cos u, \cosh v\sin u, v)$，即@exr:msf-catenoid-harmonic与$a$的乘积的参数形式$\mathbf{c}$。所以$E = G = a^2\cosh^2 v$且$F = 0$。
3. 图表$\mathbf{x}(u, \zeta(v))$有$E = \rho(\zeta)^2$、$F = 0$和$G = (1 + \rho'(\zeta)^2)\zeta'^2$。当$\zeta' = \rho(\zeta)/\sqrt{1 + \rho'(\zeta)^2}$时，它是等温的。
:::

::: solution exr:msf-scherk-graph
1. 余弦是偶函数，所以$h(-x, y) = h(x, -y) = h(x, y)$，且$h(y, x) = \log(\cos x/\cos y) = -h(x, y)$。
2. 在对角线$\lvert y \rvert = \lvert x \rvert$上，所以$\cos y = \cos x$和$h = 0$。图形包含两条直线$y = \pm x$、$z = 0$在$Q$上。在原点$h_x = \tan 0 = 0$和$h_y = 0$处，因此切平面为$z = 0$。
3. 在边$x = \pm\pi/2$、$\cos x \to 0$和$\cos y \to 1$的中点处，所以$h \to +\infty$。在边$y = \pm\pi/2$、$h \to -\infty$的中点处。沿对角线$h = 0$，因此沿对角线的角落极限是$0$。
:::

::: solution exr:msf-catenoid-harmonic
1. 对于$\cosh v\cos u$，二阶导数在$u$处为$-\cosh v\cos u$，在$v$处为$\cosh v\cos u$，和为$0$。对于$\cosh v\sin u$也成立，且$v$是调和的。
2. 我们有$\Delta\mathbf{x} = (-\cos u, -\sin u, 0)$和$\lambda = 1$。由$N = (\cos u, \sin u, 0)$，$H = -\frac12$通过@lem:msf-revolution-mean，得$2\lambda^2 H N = -N = \Delta\mathbf{x}$。
3. 若$\mathbf{x}$为极小曲面，则其第三坐标$\zeta(v)$是调和的，因此$\zeta'' = 0$和$\zeta = bv + b_0$。若$b = 0$，则该曲面位于一个平面$z = b_0$内。若$b \ne 0$，@exr:msf-catenoid-isothermal的条件说明$\rho/\sqrt{1 + \rho'^2} = \zeta' = b$沿轮廓方向为常数。由@exr:msf-catenoid-proof可知，轮廓是一条悬链线。
:::

::: solution exr:msf-catenoid-data
1. 利用$\sin w = \sin u\cosh v + i\cos u\sinh v$和$\cos w = \cos u\cosh v - i\sin u\sinh v$，式@sec:msf-weierstrass中$\phi^{\mathbf c}$的公式为$(-\sin w, \cos w, -i)$。
2. 由@eq:msf-weierstrass、$\phi_1 - i\phi_2 = \frac12 f(1 - g^2) + \frac12 f(1 + g^2) = f$和$\phi_3/f = g$可知。反之，设$\phi$满足@eq:msf-isotropic，并令$f = \phi_1 - i\phi_2$、$g = \phi_3/f$。则$(\phi_1 - i\phi_2)(\phi_1 + i\phi_2) = \phi_1^2 + \phi_2^2 = -\phi_3^2$，因此$\phi_1 + i\phi_2 = -fg^2$。加上并减去得$\phi_1 = \frac12 f(1 - g^2)$和$\phi_2 = \frac{i}{2} f(1 + g^2)$。
3. 这里$f = -\sin w - i\cos w = -i(\cos w - i\sin w) = -ie^{-iw}$和$g = -i/f = e^{iw} = e^{-v}e^{iu}$。然后@eq:msf-normal是$(2e^{-v}\cos u, 2e^{-v}\sin u, e^{-2v} - 1)/(1 + e^{-2v}) = (\cos u, \sin u, -\sinh v)/\cosh v$。这个向量长度为$1$，且垂直于$\mathbf{c}_u$和$\mathbf{c}_v = (\sinh v\cos u, \sinh v\sin u, 1)$。
4. 我们有 $\lvert f \rvert = e^v$，$\lvert g \rvert = \lvert g' \rvert = e^{-v}$，所以 $4\lvert g' \rvert / (\lvert f \rvert (1 + \lvert g \rvert^2)^2) = 4e^{-2v}/(1 + e^{-2v})^2 = 1/\cosh^2 v$ 和 $K = -1/\cosh^4 v$。总曲率是 $\int_0^{2\pi} \int_{-\infty}^{\infty} -\cosh^{-4} v \cdot \cosh^2 v \, dv \, du = -2\pi \big[ \tanh v \big]_{-\infty}^{\infty} = -4\pi$。
:::

::: solution exr:msf-critical-distance
1. 我们有$\tau'(t) = (\cosh t - t\sinh t)/\cosh^2 t$，其符号为$1 - t\tanh t$。函数$t\tanh t$在$[0, \infty)$上从$0$增加到$\infty$，因此在$t^*$之前小于$\tau' > 0$，在$\tau' < 0$之后大于它。也满足$\tau(0) = 0$和$\tau(t) \to 0$作为$t \to \infty$。
2. 通过两个环的悬链面$a\cosh(z/a)$满足$a\cosh(c/a) = 1$，即$\tau(c/a) = c$。由第1部分可知，当$0 < c < c^* = \tau(t^*)$时，这有两个解$t$；当$c = c^*$时有一个解；当$c > c^*$时无解。
3. 按$1/R$缩放。这些环的半径为$1$，半距离为$\ell/(2R)$，因此仅当$\ell/(2R) \le c^*$时悬链面存在。
4. 由$a^*\cosh(c^*/a^*) = 1$和$c^*/a^* = t^*$得$a^* = 1/\cosh t^* = c^*/t^* \approx 0.5524$。这是$z = 0$处腰部的半径。
:::

::: solution exr:msf-graph-equation
1. 由$r = h_{xx}$、$s = h_{xy}$、$t = h_{yy}$得$W_x = (pr + qs)/W$，所以$\partial_x(p/W) = (rW^2 - p^2 r - pqs)/W^3 = ((1 + q^2)r - pqs)/W^3$。同样地，$\partial_y(q/W) = ((1 + p^2)t - pqs)/W^3$。和为$M/W^3$。
2. 对积分求导：$J'(0) = \iint_D (p\psi_x + q\psi_y)/W \, dx \, dy$。由于$\psi = 0$在边界附近，散度定理将导数移到$p/W$和$q/W$，从而得到结论。
3. 若$M = 0$，则对每个$\psi$有$J'(0) = 0$。若$M(x_0, y_0) \ne 0$，取$\psi \ge 0$，其在$(x_0, y_0)$附近具有小支撑，且在$\psi(x_0, y_0) > 0$处。然后$J'(0) \ne 0$。该练习使用竖直变化$(x, y, h + s\psi)$，而非法向变化。
:::

::: solution exr:msf-catenoid-proof
1. 当$w = \sqrt{1 + \rho'^2}$时，$(\rho/w)' = \rho'/w - \rho\rho'\rho''/w^3 = \rho'(w^2 - \rho\rho'')/w^3 = 0$。
2. 这个常数是 $a = \rho/w > 0$。然后 $\rho^2 = a^2(1 + \rho'^2)$，所以 $\rho'^2 = (\rho^2 - a^2)/a^2$。
3. 该方程给出$\rho'' = (1 + \rho'^2)/\rho > 0$，因此$\rho'$严格递增，且在至多一个点$z_0$处为$0$。由第2部分可知，$\rho = a$恰好在$\rho' = 0$处成立。在$\rho' > 0$成立的区间上，有$dz = a \, d\rho/\sqrt{\rho^2 - a^2}$，因此$z - b = a\operatorname{arcosh}(\rho/a)$且$\rho = a\cosh((z - b)/a)$。在$\rho' < 0$处，同样的计算得到$\rho = a\cosh((z - b')/a)$，其中$z < b'$。若$z_0$存在，则两个公式在$z_0$处都给出$\rho = a$，故$b = b' = z_0$。
4. 在悬链面$r = a\cosh(z/a)$上，曲率是$K = -1/(a^2\cosh^4(z/a)) = -a^2/r^4$。在平面部分与悬链面部分相接的点附近，$r$保持有界，因此在悬链面一侧$K \le -\delta < 0$，而在平面一侧$K = 0$。这与$K$的连续性矛盾。
:::

::: solution exr:msf-no-compact-proof
1. 函数$\lVert \mathbf{p} \rVert^2$在$S$处于$\mathbf{p}_0$取得最大值，因此其微分$2\langle \mathbf{p}_0, \cdot \rangle$在$T_{\mathbf{p}_0}S$上为$0$。
2. 函数$\lVert \alpha(s) \rVert^2$在$s = 0$处取得最大值，因此其二阶导数$2\lVert \alpha'(0) \rVert^2 + 2\langle \alpha''(0), \mathbf{p}_0 \rangle = 2 + 2\langle \alpha''(0), \mathbf{p}_0 \rangle$至多为$0$。
3. 沿方向$\alpha'(0)$的法曲率为$\langle \alpha''(0), N \rangle = -\langle \alpha''(0), \mathbf{p}_0 \rangle/R \ge 1/R$。因此$k_1, k_2 \ge 1/R$和$K = k_1 k_2 \ge 1/R^2$。
4. 由@prop:msf-nonpositive可知，极小曲面满足$K \le 0$，所以$S$不是极小曲面。
:::

::: solution exr:msf-gauss-map-proof
1. 设$g' = \alpha + i\beta$。由@eq:msf-polynomial可知，$(\operatorname{Re} g, \operatorname{Im} g)$的偏导数矩阵为$\begin{pmatrix} \alpha & -\beta \\ \beta & \alpha \end{pmatrix}$，它是$\lvert g' \rvert$倍的旋转矩阵。
2. 由@eq:rsf-stereo-metric可知，$\boldsymbol{\sigma}$将长度乘以$2/(1 + \lvert w \rvert^2)$，并保持角度不变。组合$N \circ \mathbf{x} = \boldsymbol{\sigma} \circ g$将其乘以$\nu = 2\lvert g' \rvert/(1 + \lvert g \rvert^2)$。图表$\mathbf{x}$包含$E = G = \lambda^2$和$F = 0$，因此它将长度乘以$\lambda$。
3. 对于$\mathbf{a} = a_1\mathbf{x}_u + a_2\mathbf{x}_v$我们有$dN(\mathbf{a}) = a_1(N \circ \mathbf{x})_u + a_2(N \circ \mathbf{x})_v$。因此$\langle dN(\mathbf{a}), dN(\mathbf{b}) \rangle = \nu^2 (a_1 b_1 + a_2 b_2) = (\nu/\lambda)^2 \langle \mathbf{a}, \mathbf{b} \rangle$。一个将内积乘以$\mu^2$的线性映射的行列式为$\pm\mu^2$。高斯曲率是$\det dN$，而第4部分表明符号为$-$，所以$K = -(\nu/\lambda)^2$。这得到@eq:msf-gauss-conformal和@eq:msf-curvature。
4. 经计算得$\boldsymbol{\sigma}_u \times \boldsymbol{\sigma}_v = -\frac{4}{(1 + r^2)^2} \boldsymbol{\sigma}$。映射$g$保持平面的定向，因为其行列式为$\alpha^2 + \beta^2 > 0$。因此，$(N \circ \mathbf{x})_u \times (N \circ \mathbf{x})_v$是$\boldsymbol{\sigma}(g) = N$的负倍数，而$\mathbf{x}_u \times \mathbf{x}_v = \lambda^2 N$。
:::

::: solution exr:msf-associate-isometry
1. 我们有 $\partial_u \phi = \mathbf{x}_{uu} - i\mathbf{x}_{uv}$，所以 $\langle \partial_u \phi, N \rangle = e - if$。由于 $\mathbf{x}_{uu} + \mathbf{x}_{vv} = \mathbf{0}$由 @thm:msf-harmonic，得 $g = \langle \mathbf{x}_{vv}, N \rangle = -e$。
2. 参数表示$\mathbf{x}_t$具有$\phi_t = e^{it}\phi$，且由@prop:msf-associate-family可知，它的法向量与$N$相同。所以$e_t - if_t = \langle \partial_u \phi_t, N \rangle = e^{it}(e - if)$。当$t = \pi/2$时，这变为$i(e - if) = f + ie$，因此$e_{\pi/2} = f$且$f_{\pi/2} = -e$。
3. 由于$E = G$，与$\mathbf{x}_u$成$\theta$角的方向具有法曲率$(e\cos 2\theta + f\sin 2\theta)/\lambda^2$。当$-e\sin 2\theta + f\cos 2\theta = 0$时，法曲率取极值。对于共轭曲面，法曲率是$(f\cos 2\theta - e\sin 2\theta)/\lambda^2$，对于相同的$\theta$，其值为$0$。因此，$\mathbf{x}$的主方向是共轭曲面的渐近方向。共轭曲面的共轭曲面是$-\mathbf{x}$，这给出了逆命题。
4. 子午线$u = \text{const}$和纬线$v = \text{const}$是悬链面的曲率线。在螺旋面$\mathbf{h}$上，曲线$u = \text{const}$是直母线，曲线$v = \text{const}$是螺旋线。两者都是渐近曲线，因为当$\mathbf{h}$时$e = g = 0$成立。
:::

::: solution exr:msf-lagrange-source
1. 当$\partial_y P = \partial_x Q$时，形式$P\,dx + Q\,dy$是闭的。对于$P = q/W$和$Q = -p/W$，该条件就是$\partial_y(q/W) = -\partial_x(p/W)$，即散度形式。拉格朗日用变分法求出临界条件，并将其表述为：这类表达式是全微分。
2. 由$r^2 = x^2 + y^2$可得$h_x = -y/r^2$、$h_y = x/r^2$、$h_{xx} = 2xy/r^4$、$h_{yy} = -2xy/r^4$和$h_{xy} = (y^2 - x^2)/r^4$。@eq:msf-minimal-equation的左边是$\frac{2xy}{r^4}\big( (1 + \frac{x^2}{r^4}) - (1 + \frac{y^2}{r^4}) \big) + \frac{2xy}{r^4} \cdot \frac{y^2 - x^2}{r^4} = 0$。该图形是螺旋面$(v\cos u, v\sin u, u)$的一半，其中$v > 0$且$\lvert u \rvert < \pi/2$。
3. 连续延拓将是在$\mathbb{R}^2 \setminus \{ \mathbf{0} \}$上连续选取极角，但这样的选取不存在：沿绕原点的圆周走一圈，角度增加$2\pi$。螺旋面不是整个平面上的图形，所以这不与@thm:msf-bernstein矛盾。
:::

::: solution exr:msf-meusnier-source
1. 对于$\rho = a\cosh(z/a)$，轮廓的曲率是$\lvert \rho'' \rvert/(1 + \rho'^2)^{3/2} = 1/(a\cosh^2(z/a))$，所以曲率半径是$a\cosh^2(z/a)$。法线与轴的交点到轮廓点的距离为$\rho\sqrt{1 + \rho'^2} = a\cosh^2(z/a)$。
2. 纬线是一个半径为$\rho$的圆，其所在的平面与曲面法线的夹角余弦为$1/\sqrt{1 + \rho'^2}$。由梅尼欧尔定理，该方向的法曲率绝对值为$1/(\rho\sqrt{1 + \rho'^2})$，等于第1部分所得长度的倒数。轮廓背离轴弯曲，纬线则朝向轴弯曲，所以两个主曲率符号相反，绝对值相同。
3. 对$h = F(r)$，有$\nabla h = F'(r) \, (x, y)/r$和$\operatorname{div}(\nabla h/W) = \frac1r \big( rF'/\sqrt{1 + F'^2} \big)'$。由@exr:msf-graph-equation可知，该图形是极小曲面当且仅当$rF'/\sqrt{1 + F'^2} = a$为常数。于是$F'^2(r^2 - a^2) = a^2$，所以相差一个常数时有$F' = a/\sqrt{r^2 - a^2}$和$F = a\operatorname{arcosh}(r/a)$。这是悬链面$r = a\cosh(z/a)$的上半部分。
:::

::: solution exr:msf-douglas-source
1. 有$\sqrt{EG - F^2} \le \sqrt{EG} \le \frac12(E + G)$，其中第一步取等号当且仅当$F = 0$，第二步取等号当且仅当$E = G$。两边积分。
2. 若$m$是共形映射，共形因子为$\mu$，则$\mathbf{x} \circ m$的$E + G$等于$\mathbf{x}$的$E + G$在$m$处的值乘以$\mu^2$，而$\mu^2$是$m$的雅可比行列式。换元得到$D(\mathbf{x} \circ m) = D(\mathbf{x})$。由同样的换元，面积在一切微分同胚下保持不变。
3. 圆盘的共形微分同胚构成一个有3个实参数的群，但该群不是紧的。$\mathbf{x} \circ m_k$这样的序列可以有相同的能量，却仍在圆盘内退化为常值映射。固定三个点的像可消除这种自由度。若$\mathbf{x}_0$使$D$达到极小，$\mathbf{y}$是任意竞争映射，就把$\mathbf{y}$重新参数化为等温的。于是$A(\mathbf{x}_0) \le D(\mathbf{x}_0) \le D(\mathbf{y}) = A(\mathbf{y})$。将其用于$\mathbf{x}_0$本身的等温重参数化，可得$D(\mathbf{x}_0) = A(\mathbf{x}_0)$，所以由第1部分，$\mathbf{x}_0$是等温的。
:::

::: solution exr:msf-costa-source
1. 平面有$\gamma = 0$且有一个端，满足$I = 1$，公式给出$2\pi(2 - 2) = 0$。悬链面有两个端，满足$I = 1$，公式给出$2\pi(2 - 4) = -4\pi$，如@exr:msf-catenoid-data所示。恩奈珀曲面有一个端，满足$I = 3$，公式给出$2\pi(2 - 4) = -4\pi$，如@prop:msf-enneper-total所示。
2. 当所有$I_j = 1$时，公式给出$2\pi(2 - 2\gamma - 2r) = -4\pi(\gamma + r - 1)$。由@sec:msf-gauss-map中Osserman的定理，高斯映射的次数为$m$时，总曲率为$-4\pi m$，因此$m = \gamma + r - 1$。
3. 科斯塔曲面有$\gamma = 1$和$r = 3$。因此它的总曲率是$-12\pi$，高斯映射的次数是$3$。
:::

::: solution exr:msf-relax-compute
1. 在边界上，这两个函数相等。当$x^2 - y^2$时，@eq:msf-minimal-equation的左边是$8(y^2 - x^2)$，在对角线以外它不等于$0$。
2. 该程序需要$734$、$2209$和$4799$次扫描，用于$n = 16$、$32$和$64$。最大差异为$0.1424$、$0.1432$和$0.1433$，保留四位数字，在靠近$(\pm 0.78, 0)$和$(0, \pm 0.78)$的网格点处出现。在靠近$(\pm 0.78, 0)$的地方，薄膜低于$x^2 - y^2$，其值为$0.467$，对应$n = 64$，与$0.610$相比。
3. 框架在$(x, y) \mapsto (-x, y)$和$(x, y) \mapsto (x, -y)$下不变，在$(x, y) \mapsto (y, x)$下改变符号。该方程在这些变换以及$h \mapsto -h$下均保持不变。因此$-h(y, x)$解决了相同的问题。该问题只有一个解，这一点我们此处不证明，所以$h(y, x) = -h(x, y)$，且$h(0, 0) = 0$。程序给出$\lvert h(0, 0) \rvert < 10^{-5}$。
4. 差值从$n = 16$到$32$变化了$8 \cdot 10^{-4}$，从$32$到$64$变化了$10^{-4}$。它们收敛到约$0.143$，且变化速度至少快如$d^2$，与@sec:msf-plateau中的施尔克曲面相同。
:::

::: solution exr:msf-lean
第一部分在`field_simp`约去$a$后化为$\cosh^2 = 1 + \sinh^2$。第二部分是关于$t \mapsto t/a$和$\cosh$的链式法则。

```lean
example (a z : ℝ) (ha : a ≠ 0) :
    a * Real.cosh (z / a) * (Real.cosh (z / a) / a) = 1 + Real.sinh (z / a) ^ 2 ∧
    deriv (fun t => a * Real.cosh (t / a)) z = Real.sinh (z / a) := by
  refine ⟨?_, ?_⟩
  · have h := Real.cosh_sq_sub_sinh_sq (z / a)
    rw [show a * Real.cosh (z / a) * (Real.cosh (z / a) / a) = Real.cosh (z / a) ^ 2 by field_simp]
    linarith
  · have h1 : HasDerivAt (fun t : ℝ => t / a) (1 / a) z := (hasDerivAt_id z).div_const a
    have h2 := h1.cosh.const_mul a
    rw [h2.deriv]
    field_simp
```

证明用到了导入`Mathlib.Analysis.SpecialFunctions.Trigonometric.DerivHyp`。陈述@thm:msf-harmonic需要在$\mathbb{R}^3$中给出参数化曲面、它的单位法向量和平均曲率，以及条件$E = G$和$F = 0$。Mathlib 有用于内积空间上函数的`InnerProductSpace.HarmonicOnNhd`，涵盖调和坐标，但没有曲面的平均曲率。
:::
