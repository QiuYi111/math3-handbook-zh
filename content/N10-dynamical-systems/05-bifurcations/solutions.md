---
title: 答案与解法
---

## 自我检测

::: answer chk:bif-families
1. 它在$0$处的乘子为$\frac12$，对每一个$\mu$而言，因此在$\mu = 0$处的不动点是双曲型的，且由@prop:bif-hyperbolic可知，在$0$附近的相图对于$\mu$接近$0$时不会改变。
2. 对于$\mu = 0.1$，平衡点为$0$和$0.1$，其特征值为$f_x = \mu - 2x$，等于$0.1$和$-0.1$。时间一映射在$0$处的乘子为$e^{0.1} = 1.105$，在$0.1$处的乘子为$e^{-0.1} = 0.905$。
3. 不是。由$f(x, \mu) = \mu\sin x$得$f(0, \mu) = 0$、$f_x(0, 1) = \cos 0 = 1$和$f_{x\mu}(0, 1) = 1$，但$f_{xx}(0, 1) = -\sin 0 = 0$不成立，所以@eq:bif-transcritical-test的最后一个条件不满足。靠近$0$的不动点是$0$以及$\sin x / x = 1/\mu$的解，后者关于$\mu > 1$对称：这是一个叉形分岔。
:::

::: answer chk:bif-saddle-node
1. $f(0, 0) = 0$，其中$f_x = 1 - 2x$在$0$处等于$1$，且$f_{xx} = -2 \ne 0$，$f_\mu = 1 \ne 0$。不动点满足$\mu - x^2 = 0$，所以$\rho(x) = x^2$，且$\rho''(0) = 2 = -f_{xx}/f_\mu$。
2. 不动点满足$\mu = xe^{-x}$；当$\mu = 0.2$时，它们是$0.2592$和$2.5426$。不动点处$\mu e^x$等于$x$，所以$0.2592$以乘子$0.2592$吸引，而$2.5426$排斥。
3. 这里 $f_\mu(x, \mu) = x(1 - x)$，所以 $f_\mu(0, 1) = 0$：对每一个 $\mu$，点 $0$ 是固定的。条件 @eq:bif-fold-test 的最后一条不成立，因此发生的是跨临界分岔（@ex:bif-logistic-transcritical）。
:::

::: answer chk:bif-normal-forms
1. 单项式 $y^\alpha e_i$ 与 $\lambda_i = \lambda^\alpha$。在次数 $2$ 时，$\lambda^\alpha$ 为 $\frac14$、$\frac18$ 或 $\frac1{16}$，对应于 $\alpha = (2, 0)$、$(1, 1)$、$(0, 2)$。仅出现 $\frac14 = \lambda_2$，因此 $y_1^2 e_2$ 是共振的。在次数 $3$ 时，值为 $\frac18, \frac1{16}, \frac1{32}, \frac1{64}$，且无共振项。
2. 这里$a = 1$，$b = 0$，所以$c = a/2 = \frac12$。由@eq:bif-flip-normal得到的新映射是$-y + y^3 + O(y^4)$，其三次项系数为$a^2 + b = 1$。
3. $z^p \bar z^q$在$p = q + 1$时是共振的。所以$z^2 \bar z$是共振的，而$z^3$不是。
:::

::: answer chk:bif-hopf
1. $f = -x^3$，$g = -y^3$，所以$f_{xxx} = g_{yyy} = -6$，所有二阶导数都为零。于是$a = -12/16 = -\frac34$。
2. 半径是$\sqrt{\alpha'(0)\mu/|a|} = \sqrt\mu$，这是精确的半径。
3. $r^2 = \frac12 (1 \pm \sqrt{0.6})$，所以$r = 0.3357$和$r = 0.9420$。在它们之间$r' = r(\mu + r^2 - r^4) > 0$，因为在$r = 0.5$处$\mu + r^2 - r^4 = -0.1 + 0.25 - 0.0625 = 0.0875$。因此解会移向半径为$0.9420$的吸引周期轨道。
:::

::: answer chk:bif-flip
1. $\lambda(\mu) = -(1 + \mu)$，$\lambda'(0) = -1$，$f_{xx} = 2$，$f_{xxx} = 0$，所以$c = 1 > 0$。该周期轨道在$\lambda'(0)\mu/c = -\mu < 0$时存在，即$\mu > 0$时存在，并且是吸引的。
2. 如果$f$是递增的，则$f'(p) \ge 0$，所以乘子不可能是$-1$。此外，$f$没有最小周期为$2$的点：如果$x < f(x)$，则$f(x) \le f^2(x)$，所以$f^2(x) \ne x$；$x > f(x)$的情形同理。
3. $4 + 2\mu - \mu^2 = 4 + 6.4 - 10.24 = 0.16$，对比$1 - 4 \cdot 0.2 = 0.2$。两者之差是精确乘子中的$-\nu^2 = -0.04$项。
:::

::: answer chk:bif-neimark-sacker
1. 该映射旋转$2\pi/5$，并把半径乘以$1 + \mu$。当$\mu < 0$时所有轨道趋于$0$，当$\mu > 0$时趋于无穷，当$\mu = 0$时关于$0$的每个圆都是不变的。当$\mu \ne 0$时不存在孤立的不变曲线：三次项系数为$d = 0$，且@thm:bif-neimark-sacker不适用。
2. $\lambda_0 = i$满足$\lambda_0^4 = 1$，所以条件@eq:bif-strong-resonance对$k = 4$不成立。
3. 判别式$1 - 4(\mu - 1)$在$\mu > \frac54$时为负。在$\mu = 2.1$处模为$\sqrt{\mu - 1} = \sqrt{1.1} = 1.0488$。
:::

::: answer chk:bif-global
1. $2\pi/\sqrt{3} = 3.628$.
2. 霍普夫分析是局部的：它描述$(1, 0)$的一个小邻域内的场，以及半径约为$2\sqrt{\mu + 1}$的轨道。当$\mu_c$时，周期轨道很大，并经过远处的鞍点$(0, 0)$，已不在该邻域内；此时两个平衡点处的特征值仍是双曲的。
3. 不变圆上的鞍结点情形，周期按$|\mu - \mu_c|^{-1/2}$增长；在同宿环附近，周期只按$-\ln|\mu - \mu_c|$增长。
:::

## 练习题

::: solution exr:bif-fold-flow
1. 平衡点满足$\cosh x = \mu$。当$\mu < 1$时没有平衡点；当$\mu = 1$时只有一个，即$x = 0$；当$\mu > 1$时有两个，即$x = \pm \operatorname{arccosh} \mu$。在正平衡点处$-\sinh x$为负，因此它是吸引的；在负平衡点处为正，因此它是排斥的。
2. 用$f = \mu - \cosh x$：$f(0, 1) = 0$，$f_x(0, 1) = -\sinh 0 = 0$，$f_{xx}(0, 1) = -1 \ne 0$和$f_\mu = 1 \ne 0$。
3. 曲线$\mu = \cosh x$在$(\mu, x)$-平面中从顶点$(1, 0)$向右开口；上半部分是吸引的，下半部分是排斥的。
:::

::: solution exr:bif-transcritical-flow
1. 平衡点为$0$、$\mu$和$-1$；在$0$附近仅有$0$和$\mu$。在$0$处的特征值是$f_x(0, \mu) = \mu$，在$\mu$处的特征值是$-\mu(1 + \mu)$。
2. $f = \mu x + (\mu - 1)x^2 - x^3$，因此$f_x(0, 0) = 0$，$f_{x\mu}(0, 0) = 1$和$f_{xx}(0, 0) = -2$。@prop:bif-transcritical给出$q'(0) = -2 \cdot 1/(-2) = 1$，而且确实$q(\mu) = \mu$。特征值$\pm f_{x\mu}\mu = \pm\mu$与$\mu$和$-\mu(1 + \mu)$在一阶上一致。
3. 对于$\mu < 0$，平衡点$0$吸引，$\mu$排斥；对于$\mu > 0$，情况正好相反。
:::

::: solution exr:bif-logistic-multiplier
1. $f_\mu'(x) = \mu(1 - 2x)$，因此乘数在$0$处为$\mu$，在$p_\mu$处为$\mu(1 - 2p_\mu) = 2 - \mu$。
2. $0$吸引$0 < \mu < 1$。$p_\mu$在$|2 - \mu| < 1$时吸引，即$1 < \mu < 3$。
3. 在$\mu = 1$处，两个乘子均为$1$，两个不动点相交：这是跨临界分岔（@ex:bif-logistic-transcritical）。在$\mu = 3$处，乘子$2 - \mu$为$-1$：这是@prop:bif-logistic-flip的翻转分岔。
:::

::: solution exr:bif-brusselator
1. $y' = 0$给出$x^2 y = Bx$，然后得到$x' = A - x = 0$，因此有$x = A$和$y = B/A$。函数@ex:bif-brusselator的雅可比矩阵的迹为$B - 1 - A^2$，行列式为$-(B - 1)A^2 + A^2 B = A^2$。
2. 特征值是 $\frac12 \operatorname{tr} J \pm \frac12 \sqrt{(\operatorname{tr} J)^2 - 4A^2}$。在 $B_c = 1 + A^2$ 附近，迹很小，它们是复数，具有 $\alpha(B) = \frac12 (B - B_c)$，因此 $\alpha'(B_c) = \frac12$，且 $\omega(B_c) = \sqrt{\det J} = A$。
3. 对于$A = 1$、$a = -\frac38$和$r \approx \sqrt{\alpha'(B - B_c)/|a|} = \sqrt{0.5 \cdot 0.03 \cdot 8/3} = 0.2$。
:::

::: solution exr:bif-normal-form-cubic
1. $h(y) = y + cy^2$的逆是$h^{-1}(z) = z - cz^2 + 2c^2 z^3 + O(z^4)$。首先，$f(h(y)) = y + (a + c)y^2 + (2ac + b)y^3 + O(y^4)$。应用$h^{-1}$，代入$z^2 = y^2 + 2(a + c)y^3 + O(y^4)$，
$$ g(y) = y + (a + c)y^2 + (2ac + b)y^3 - cy^2 - 2c(a + c)y^3 + 2c^2 y^3 + O(y^4) = y + ay^2 + by^3 + O(y^4) . $$
这与共振计数相符：每个单项式都是共振的，且$\lambda = 1$，$L_A h_m = h_m - h_m = 0$。
2. $x + \mu + x^2 + x^3 = x$给出$\mu = -x^2 - x^3 = -x^2(1 + x)$。
3. $y^2 = x^2(1 + x)$，所以$\mu = -y^2$，且$y \mapsto y + \mu + y^2$的不动点满足相同的方程。进一步$dy/dx = \sqrt{1 + x} + x/(2\sqrt{1 + x}) = (2 + 3x)/(2\sqrt{1 + x})$，在$x > -\frac23$时为正。因此$y$是接近$0$的一个坐标，将不动点的曲线变为标准抛物线形式。
:::

::: solution exr:bif-lyapunov-system
1. 这里 $\omega = 1$、$f = x^2$ 和 $g = x^2$。唯一的非零导数是 $f_{xx} = g_{xx} = 2$，所以 $a = \frac{1}{16}(-f_{xx} g_{xx}) = -\frac14$。由 @eq:bif-hopf-displacement可知，位移约为 $2\pi a r_0^3/\omega = -\frac{\pi}{2} \cdot 10^{-6} = -1.571 \cdot 10^{-6}$。计算出的 $-1.56 \cdot 10^{-6}$与高阶项 $r_0^4$存在差异。
2. 旋转$u' = y$、$y' = -u$是顺时针方向。以$v = -y$为基准，系统处于$u' = -v$、$v' = u + u^2 + uv$状态。因此$f = 0$、$g = u^2 + uv$，在$g_{uu} = 2$、$g_{uv} = 1$、$g_{vv} = 0$处成立，且无三阶导数。然后$a = \frac{1}{16}\big( -g_{uv}(g_{uu} + g_{vv}) \big) = -\frac{2}{16} = -\frac18$。
:::

::: solution exr:bif-flip-cubic
1. $\lambda(\mu) = -(1 + \mu)$，所以 $\lambda'(0) = -1$。$f_{xx}(0, 0) = 0$ 和 $f_{xxx} = 6$，所以 $c = 1$。该循环对 $\lambda'(0)\mu/c = -\mu < 0$ 成立，即 $\mu > 0$，并且由于 $c > 0$ 而具有吸引性。
2. 一个循环 $\{ x, -x \}$ 包含 $x \ne 0$ 需要 $f(x) = -x$，因为 $f$ 是奇数：$-(1 + \mu)x + x^3 = -x$ 得到 $x^2 = \mu$。所以这个循环是 $\{ \sqrt\mu, -\sqrt\mu \}$。它是在 $0$ 附近唯一的由 @thm:bif-flip 所决定的循环。
3. $f'(x) = -(1 + \mu) + 3x^2 = 2\mu - 1$在$x = \pm\sqrt\mu$，因此乘数是$(2\mu - 1)^2 = 1 - 4\mu + 4\mu^2$。@eq:bif-flip-multiplier预测$1 + 4\lambda'(0)\mu = 1 - 4\mu$到一阶。当$|2\mu - 1| < 1$时，周期吸引，即$0 < \mu < 1$。
:::

::: solution exr:bif-snic-integral
1. $\sin^3\theta$取遍$[-1, 1]$中的每一个值，因此平衡点恰好存在于$|\mu| \le 1$时。$1$的最大值仅在$\theta = \pi/2$处取得。因此，当$\mu \uparrow 1$时，$\sin^3\theta = \mu$的两个解在$\pi/2$附近相遇。
2. 由$\theta = \pi/2 + u$、$\sin\theta = \cos u = 1 - u^2/2 + O(u^4)$可知，得$\sin^3\theta = 1 - \frac32 u^2 + O(u^4)$。
3. $\theta' = (\mu - 1) + \frac32 u^2 + O(u^4)$。瓶颈所耗时间的主导项为$\int_{\mathbb{R}} du/((\mu - 1) + \frac32 u^2) = \pi/\sqrt{\frac32(\mu - 1)}$，圆周其余部分耗时有限。所以$C = \pi\sqrt{2/3} = 2.565$。
:::

::: solution exr:bif-henon-flip
1. 雅可比矩阵是 $\left(\begin{smallmatrix} -2ax & 1 \\ b & 0 \end{smallmatrix}\right)$，迹为 $-2ax$，行列式为 $-b$。因此特征多项式是 $\lambda^2 + 2ax\lambda - b$。
2. $\lambda = -1$给出$1 - 2ax - b = 0$，因此$x = (1 - b)/(2a)$。固定点满足$ax^2 + (1 - b)x - 1 = 0$。代入得$(1 - b)^2/(4a) + (1 - b)^2/(2a) = 1$，所以$a = \frac34 (1 - b)^2$。
3. 对于$b = 0.3$：$a_1 = 0.75 \cdot 0.49 = 0.3675$，$x = 0.7/0.735 = 0.9524$，$y = bx = 0.2857$。乘数的积是$-b$，所以第二个乘数是$0.3$。对@alg:bif-continuation的检验发现这个翻转。
:::

::: solution exr:bif-delayed-logistic
1. 在$(0, 0)$处，雅可比矩阵是$\left(\begin{smallmatrix} 0 & 1 \\ 0 & \mu \end{smallmatrix}\right)$，其特征值为$0$和$\mu$。它吸引$0 < \mu < 1$。
2. $\lambda^2 - \lambda + (\mu - 1)$的根为$\frac12 (1 \pm \sqrt{5 - 4\mu})$，当$\mu \le \frac54$时为实根。对于$1 < \mu \le \frac54$，$0 \le \sqrt{5 - 4\mu} < 1$，因此两个根均位于$(0, 1)$。
3. 在$\mu = 2$处，$\lambda = \frac12 (1 \pm i\sqrt3) = e^{\pm i\pi/3}$，辐角为$\pi/3$。在$\mu = 2.1$处，模为$\sqrt{1.1} = 1.0488$。
:::

::: solution exr:bif-subcritical-radii
1. $\mu + r^2 - r^4 = 0$给出$r^2 = \frac12 (1 \pm \sqrt{1 + 4\mu})$。当$-\frac14 < \mu < 0$时，两个值均为正，存在两条周期轨道。当$\mu > 0$时，仅$+$的符号产生$r^2 > 0$，因此只有一条。
2. 导数是$\mu + 3r^2 - 5r^4$。在周期轨道上$\mu = r^4 - r^2$，所以它等于$2r^2 - 4r^4 = 2r^2(1 - 2r^2)$。当$r^2 > \frac12$时（$+$号），它为负，轨道吸引；当为$-$号时，它为正，轨道排斥。
3. 在$\mu = -\frac14$处，两个半径重合于$r^2 = \frac12$，且在那里$2r^2(1 - 2r^2) = 0$。
:::

::: solution exr:bif-ns-model
1. 由$z = re^{i\varphi}$、$f_\mu(z) = r(1 + \mu - r^2) e^{i(\varphi + \theta_0)}$可知，所以$r \mapsto g(r) = r(1 + \mu - r^2)$、$\varphi \mapsto \varphi + \theta_0$，只要$r^2 < 1 + \mu$。
2. $g(\sqrt\mu) = \sqrt\mu$，所以圆是不变的。设$0 < \mu \le \frac12$。函数$g$在$(0, r_m]$上随$r_m = \sqrt{(1 + \mu)/3} \ge \sqrt\mu$单调增加，且在$r < \sqrt\mu$时$g(r) > r$，在$r > \sqrt\mu$时$g(r) < r$。因此在$(0, r_m]$上，$r$的轨道单调趋近于$\sqrt\mu$。对于$r_m < r < 1$，有$0 < g(r) \le g(r_m) = \frac23 (1 + \mu) r_m \le r_m$，因此一步后进入$(0, r_m]$。对于$-1 < \mu \le 0$和$0 < r < \sqrt{1 + \mu}$，有$0 < g(r) < r$，所以$r$递减至$g$在$[0, r)$内的不动点，该不动点只能是$0$。
3. 在圆上，该映射是旋转$\theta_0$，旋转数为$\theta_0/2\pi$模$1$。当$\theta_0/2\pi$为有理数时，存在周期轨道，且此时圆上的每个点都是周期点。
:::

::: solution exr:bif-pitchfork-theorem
1. $h(x, \mu) = \int_0^1 f_x(sx, \mu) \, ds$是$C^4$，且它是偶函数，因为$f_x$关于$x$是偶函数。于是$h(0, \mu) = f_x(0, \mu)$，所以$h(0, 0) = 0$和$h_\mu(0, 0) = f_{x\mu}(0, 0)$。进一步$h_{xx}(0, 0) = \int_0^1 s^2 f_{xxx}(0, 0) \, ds = \frac13 f_{xxx}(0, 0)$。
2. 除$0$之外的平衡点是$h$的零点，且满足$x \ne 0$。由于$h_\mu(0, 0) \ne 0$，@thm:bder-implicit-function在$(0, 0)$附近给出一个$C^4$曲线$\mu = m(x)$。由唯一性可知$m$为偶函数，因此$m'(0) = m'''(0) = 0$。对$h(x, m(x)) = 0$在$0$处二阶求导得$h_{xx} + h_\mu m''(0) = 0$，所以$m''(0) = -f_{xxx}/(3f_{x\mu})$，从而得到所述的$m$。
3. 设$k = -f_{xxx}/(6f_{x\mu})$。则$m$在$0$两侧分别单调，其符号与$k$相同。因此，当$\mu$较小且与该符号同号时，恰有两个解$\pm x(\mu)$，满足$x^2 = (\mu/k)(1 + o(1))$；在另一侧无解。在这样的点$h = 0$处，$f_x = h + xh_x = xh_x$。与@thm:bif-flip的证明一样，$h_x = -h_\mu m'(x) = -f_{x\mu} \cdot 2kx(1 + o(1)) = \frac13 f_{xxx} x(1 + o(1))$。所以$f_x = \frac13 f_{xxx}x^2(1 + o(1))$，当$f_{xxx} < 0$时为负。
4. $f = \mu\sin x - x^3$是奇函数，$f_x(0, \mu) = \mu$、$f_{x\mu}(0, 0) = 1$和$f_{xxx}(0, 0) = -\mu - 6 = -6$。因此，当$\mu > 0$较小且为正时，除$0$外（它排斥）还有两个吸引平衡点，满足$x^2 = \mu(1 + o(1))$。当$\mu < 0$时，$0$是$0$附近唯一的平衡点，且吸引。这是超临界叉式分岔。
:::

::: solution exr:bif-hopf-average
1. $r' = \cos\theta \, x' + \sin\theta \, y'$。线性项给出$-\omega r\cos\theta\sin\theta + \omega r\sin\theta\cos\theta = 0$，三次项由齐次性给出$r^3\Phi(\theta)$。同样，$r\theta' = \cos\theta \, y' - \sin\theta \, x' = \omega r + r^3(\cos\theta \, g - \sin\theta \, f)$，所以$\theta' = \omega + r^2\Psi(\theta)$。
2. $dr/d\theta = r^3\Phi/(\omega + r^2\Psi) = r^3\Phi/\omega + O(r^5)$。所以$r(\theta) = r_0 + O(r_0^3)$，然后是$r^3 = r_0^3 + O(r_0^5)$，对$[0, 2\pi]$积分即得该公式。
3. 写$c = \cos\theta$，$s = \sin\theta$。$\Phi$的各项中，含有$c$的奇次幂或含有$s$的奇次幂的项，其平均值为$0$。剩余部分是$f_{30}c^4 + f_{12}c^2 s^2 + g_{21}c^2 s^2 + g_{03}s^4$。这些平均值为$\langle c^4 \rangle = \langle s^4 \rangle = \frac38$和$\langle c^2 s^2 \rangle = \frac18$。因此，$\Phi$的平均值为$\frac18 (3f_{30} + f_{12} + g_{21} + 3g_{03})$。由于$f_{xxx} = 6f_{30}$、$f_{xyy} = 2f_{12}$、$g_{xxy} = 2g_{21}$和$g_{yyy} = 6g_{03}$，故结果为$\frac1{16}(f_{xxx} + f_{xyy} + g_{xxy} + g_{yyy})$，且@eq:bif-lyapunov-coefficient的第二个括号消失。由第2部分可知，$P(r_0) - r_0 = (2\pi/\omega) a r_0^3 + O(r_0^5)$与$a$的该平均值相乘，如@eq:bif-hopf-displacement所示。
:::

::: solution exr:bif-transcritical-maps
1. 将@prop:bif-transcritical应用于$F(x, \mu) = f(x, \mu) - x$，其具有$F(0, \mu) = 0$、$F_x(0, 0) = 0$、$F_{x\mu} = f_{x\mu}$和$F_{xx} = f_{xx}$。在$0$附近，不动点为$0$以及一条$C^1$曲线$q(\mu)$，该曲线具有$q(0) = 0$和$q'(0) = -2f_{x\mu}/f_{xx}$。乘子为$1 + F_x$，即在$0$处为$1 + f_{x\mu}(0, 0)\mu + o(\mu)$，在$q(\mu)$处为$1 - f_{x\mu}(0, 0)\mu + o(\mu)$。因此，两个不动点在$\mu = 0$处交换稳定性。
2. $xe^{\mu - x} = x$与$x \ne 0$相加得$x = \mu$。然后$f_x = e^{\mu - x}(1 - x)$在$e^\mu$处为$0$，在$1 - \mu$处为$\mu$。另外$f_{x\mu}(0, 0) = 1$和$f_{xx}(0, 0) = -2$，因此$q'(0) = 1$，与$q(\mu) = \mu$一致。
3. 对于小的$\mu > 0$，$e^\mu > 1$ 且 $0 < 1 - \mu < 1$。因此$0$排斥，$\mu$吸引。
:::

::: solution exr:bif-homoclinic-period
1. $u = \delta e^{\lambda_+ t}$在$t = \ln(1/\delta)/\lambda_+$时达到$1$。然后$v = e^{\lambda_- t} = \delta^{-\lambda_-/\lambda_+} = \delta^{|\lambda_-|/\lambda_+}$。
2. 周期是正方形内的时间加上正方形外的有界时间。由$\delta = K(\mu_c - \mu)$可知，正方形内的时间为$\ln(1/\delta)/\lambda_+ = -\ln(\mu_c - \mu)/\lambda_+ - \ln K/\lambda_+$。在鞍点附近，向量场接近其线性部分，而@thm:hgr-hartman-grobman的坐标变换或光滑线性化，只会使时间改变一个有界的量。
3. 在@ex:bif-homoclinic中，$1/\lambda_+ = 1.52$在$\mu_c$处成立，且$\mu_c - \mu$中每个因子$10$都会使周期增加$1.52 \ln 10 = 3.50$。计算出的周期$10.25$、$13.73$、$17.23$分别相差$3.48$和$3.50$。
:::

::: solution exr:bif-hopf-paper
Hopf 考虑$\mathbb{R}^n$上的$x' = F(x, \mu)$，它是解析的，且满足$F(0, \mu) = 0$。他假设$D_x F(0, \mu)$有一对特征值$\alpha(\mu) \pm i\omega(\mu)$，满足$\alpha(0) = 0$、$\omega(0) \ne 0$和$\alpha'(0) \ne 0$，并且在$\mu = 0$处没有其他特征值是$i\omega(0)$的整数倍。他证明存在一族周期轨道$x(t, \varepsilon)$，其中$\mu = \mu(\varepsilon)$，振幅约为$\varepsilon$，周期接近$2\pi/\omega(0)$。当其他特征值的实部为负时，这类轨道的稳定性由第一个李雅普诺夫系数的符号决定，该系数由泰勒展开中$2$阶和$3$阶的项算得。Hopf 并未假设该系数非零。相反，他指出该系数为零时，要么$\mu(\varepsilon) \equiv 0$，即临界参数处的一族周期轨道，要么由$\mu(\varepsilon)$的第一个非零项来决定分岔方向。在约化中，由@thm:stm-center-manifold，扩展系统$x' = F(x, \mu)$、$\mu' = 0$在$(0, 0)$处有一个$3$维中心流形；当其他特征值位于左半平面时，该流形吸引附近的轨道。在此流形上，系统是一族平面向量场，满足@thm:bif-hopf的假设，且$0$附近的周期轨道都位于其上。参见 [@marsden1976]，其中给出了译文、评注和约化过程。
:::

::: solution exr:bif-ns-proof
对于截断标准形$r \mapsto (1 + \beta) r + d r^3$、$\varphi \mapsto \varphi + \theta(\beta)$，当$d < 0$且$\beta > 0$很小时，圆$r_0 = \sqrt{-\beta/d}$是不变的，径向映射在该圆上的导数为$1 + \beta + 3dr_0^2 = 1 - 2\beta$，所以该圆是吸引的。对于完整映射，记作$r = r_0(1 + \rho)$。映射变为$\rho \mapsto (1 - 2\beta)\rho + O(\beta\rho^2) + O(\sqrt\beta \, \beta)$、$\varphi \mapsto \varphi + \theta + O(\beta)$，其中误差项来自$O(r^4)$余项，且依赖于$\varphi$。在满足$|R| \le C\sqrt\beta$且 Lipschitz 常数不超过$1$的 Lipschitz 函数空间$\rho = R(\varphi)$上，图变换将$R$的图映射为新函数$\mathcal{T}R$的图。径向收缩$1 - 2\beta$强于角度的变化，而角度差至多被放大$1 + O(\beta)$倍。因此，只要把$C$取得足够大，当$\beta$很小时，$\mathcal{T}$就是一个压缩映射。它的不动点就是不变曲线。Kuznetsov 在做参数变换$\beta = \rho(\mu) - 1$之后完成了这些估计，并证明了该曲线唯一且吸引 [@kuznetsov2004, 第4.6和4.7节]。
:::

::: solution exr:bif-continuation
1. 固定点满足$\mu - x^2 = x$，所以$\mu = x^2 + x$。折叠点是$\mu$中的转折点：$d\mu/dx = 2x + 1 = 0$在$x = -\frac12$处成立，$\mu = -\frac14$。乘子是$-2x$，在$x = \frac12$处为$-1$，$\mu = \frac34$：这是一个倍周期分岔（翻转）。
2. 从$(0, 0)$出发，以步长$0.02$向$\mu$增大的方向，程序在$\mu = 0.75$、$x = 0.5$处报告一次翻转，精度到$10^{-8}$。计算出的每个点都在$\mu = x^2 + x$上，误差不超过$10^{-10}$。在相反方向上，程序在$\mu = -0.25$、$x = -0.5$处报告一次折叠。测试`TestQuadraticFamily`核对这些数值。
3. 在$\mu = 1$处，不动点为$x = \frac12 (-1 \pm \sqrt5)$，即$0.618$和$-1.618$，相应乘子为$-1.236$和$3.236$。两者都排斥。该分支只有在经过折叠点后才能到达$x = -1.618$。
:::

::: solution exr:bif-lean
展开乘积，$\mu x(1 - x) = x$等于$x(\mu(1 - x) - 1) = 0$。第二个因子恰好在$1 - x = 1/\mu$时为零。下面的证明遵循这一思路。该结果已用Lean 4和Mathlib验证。

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring
import Mathlib.Tactic.LinearCombination
import Mathlib.Tactic.Linarith

theorem logistic_fixed_points (μ x : ℝ) (hμ : μ ≠ 0) :
    μ * x * (1 - x) = x ↔ x = 0 ∨ x = 1 - 1 / μ := by
  constructor
  · intro h
    have h2 : x * (μ * (1 - x) - 1) = 0 := by linear_combination h
    rcases mul_eq_zero.mp h2 with h0 | h1
    · exact Or.inl h0
    · have h3 : μ * (1 - x) = 1 := by linear_combination h1
      have h4 : 1 - x = 1 / μ := eq_one_div_of_mul_eq_one_right h3
      exact Or.inr (by linarith)
  · rintro (h | h)
    · rw [h]; ring
    · rw [h]; field_simp; ring
```

引理`eq_one_div_of_mul_eq_one_right`把$\mu(1 - x) = 1$化为$1 - x = 1/\mu$，而`field_simp`在逆命题中消去分母。
:::
