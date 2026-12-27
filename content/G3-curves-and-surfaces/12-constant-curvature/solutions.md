---
title: 答案与解法
---

## 自我检测

::: answer chk:ccs-revolution
1. 在$s = \pi/2$处，轮廓的速度为$(\varphi', \psi') = (-\frac12, \frac{\sqrt3}{2})$。它与轴向的夹角$(0, 1)$的余弦为$\frac{\sqrt3}{2}$，因此它是$\pi/6$。
2. 两端位于$s = \pm\operatorname{arsinh} 1$，此处$\varphi = \cosh(\operatorname{arsinh} 1) = \sqrt{1 + 1} = \sqrt2$。
3. $z \ge 0$的那一半是$\pi/2 \le v < \pi$的部分。在那里$x = \sin v$，且$\cos v = -\sqrt{1 - x^2}$。还有$\tan\frac{v}{2} = (1 - \cos v)/\sin v = (1 + \sqrt{1 - x^2})/x$，其对数为$\operatorname{arcosh}(1/x)$，因为$\operatorname{arcosh} y = \log(y + \sqrt{y^2 - 1})$。
:::

::: answer chk:ccs-minding
1. 从北极出发的测地线是经线，$\rho$是相对于极点的角度。该点为$(\sin\rho\cos\theta, \ \sin\rho\sin\theta, \ \cos\rho)$，其度量为$d\rho^2 + \sin^2\rho\,d\theta^2$。因此$\sqrt{G} = \sin\rho$，属于@eq:ccs-polar-metric的$K = 1$种情况。
2. 半径为$2$的球面满足$K = \frac14$，单位球面满足$K = 1$。由绝妙定理，等距变换保持$K$。
3. 圆在极坐标中是$\rho = \text{const}$，其长度为$\int_0^{2\pi} \sqrt{G}\,d\theta = 2\pi\sinh\rho$。这比平面中的长度$2\pi\rho$更长。
:::

::: answer chk:ccs-hyperbolic-plane
1. 在线段上$v = 1$，所以它的长度是$\int_0^a du = a$。
2. 中心$(c, 0)$到两个点的距离相等，所以$c = 1$。测地线是半圆$(u - 1)^2 + v^2 = 2$。
3. 面积是 $\pi - (\frac{\pi}{2} + \frac{\pi}{4} + \frac{\pi}{6}) = \pi - \frac{11\pi}{12} = \frac{\pi}{12}$。
:::

::: answer chk:ccs-liebmann
1. 去掉两个顶点的纺锤面不是紧的，加上顶点后它也不是正则曲面。圆柱面不是紧的。
2. 这里$k_2 = \cos v/(2 + \cos v)$在$v = 0$处最大，即在外赤道上，此处$k_2 = \frac13$且$K = k_1k_2 = \frac13$。引理需要$k_2$的最小值，而这里是最大值。$k_2$的最小值在$v = \pi$处取得，此处$K = -1 \le 0$，正如引理所述。
3. 如果$H$为常数，那么椭球将是一个球体。所以$H$在该曲面上不是常数。
:::

::: answer chk:ccs-hilbert
1. 四个都不满足。对于条件3，从$p \ne \mathbf{0}$指向原点的测地线是一段在原点终止的线段，所以对每个$p$，$\exp_p$在$T_pS$上都没有定义。
2. 如果$\theta$为常数，则$\theta_{uv} = 0$，而对$0 < \theta < \pi$有$\sin\theta > 0$。
3. 映射$\mathbf{x}$是微分同胚，因此$\mathbf{x}^{-1}$连续，并将紧致圆盘映射到$\mathbb{R}^2$中的一个紧致集合。紧致集合是有界的，因此位于某个正方形内。
:::

::: answer chk:ccs-beyond
1. 当$v \to \pm\infty$时，曲率趋于$0$，所以整个螺旋面上不存在满足$K \le -\delta$的$\delta > 0$。
2. 根据@thm:gcv-compact-elliptic，一类$C^2$的紧致曲面存在一个具有$K > 0$的点。扁平环面的等距像在每一点处都有$K = 0$，由高斯定理可知。
3. 每条曲线的长度是$2\pi$，圆的长度是$2\pi r < 2\pi$。长度在一致收敛下不连续。
:::

## 练习题

::: solution exr:ccs-pseudosphere-curvature
1. 这里 $\mathbf{x}_v = (\cos v\cos\lambda, \ \cos v\sin\lambda, \ \cos^2 v/\sin v)$，由于 $-\sin v + 1/\sin v = \cos^2 v/\sin v$，以及 $\mathbf{x}_\lambda = \sin v\,(-\sin\lambda, \ \cos\lambda, \ 0)$。所以 $E = \cos^2 v + \cos^4 v/\sin^2 v = \cos^2 v/\sin^2 v = \cot^2 v$，$F = 0$ 和 $G = \sin^2 v$。
2. 向量$\mathbf{N}$的长度是$1$，且为$\mathbf{N} \cdot \mathbf{x}_v = \cos^2 v - \cos^2 v = 0$和$\mathbf{N} \cdot \mathbf{x}_\lambda = 0$。函数$\cos^2 v/\sin v$的导数是$-\cos v\,(1 + \sin^2 v)/\sin^2 v$。所以
$$ e = \mathbf{x}_{vv} \cdot \mathbf{N} = -\sin v\cos v + \frac{\cos v\,(1 + \sin^2 v)}{\sin v} = \frac{\cos v}{\sin v} = \cot v . $$
也 $\mathbf{x}_{v\lambda} = \cos v\,(-\sin\lambda, \cos\lambda, 0)$ 得到 $f = 0$，且 $\mathbf{x}_{\lambda\lambda} = -\sin v\,(\cos\lambda, \sin\lambda, 0)$ 得到 $g = -\sin v\cos v$。
3. $K = (eg - f^2)/(EG - F^2) = -\cos^2 v/(\cot^2 v\sin^2 v) = -1$.
:::

::: solution exr:ccs-tractrix-length
1. 由@sec:ccs-revolution中$\boldsymbol{\beta}'$的公式得$\lVert \boldsymbol{\beta}' \rVert = \lvert \cos v \rvert/\sin v$和$\int_{\pi/2}^{v} \cos t/\sin t\,dt = \log\sin v$。在两部分上长度均为$\lvert \log\sin v \rvert$。
2. 这点是$v = 5\pi/6$，长度为$\log 2$。高是$\cos\frac{5\pi}{6} + \log\tan\frac{5\pi}{12} = -\frac{\sqrt3}{2} + \log(2 + \sqrt3) \approx 0.451$。
3. 这里$s = -\log\sin v$和$\tan\frac{v}{2} = \sin v/(1 + \cos v)$。用$\sin^2 v = (1 - \cos v)(1 + \cos v)$，
$$ s - z = -2\log\sin v + \log(1 + \cos v) - \cos v = -\log(1 - \cos v) - \cos v , $$
当$\cos v \to -1$趋近于$-\log 2 + 1$时，追踪曲线接近其渐近线，且长度始终比高度多一个固定值。
:::

::: solution exr:ccs-pseudosphere-area
1. 在@prop:ccs-pseudosphere、$\sqrt{EG - F^2} = e^{-s}$的图表中，面积为$\int_0^{2\pi}\int_0^\infty e^{-s}\,ds\,d\theta = 2\pi$。
2. 半径是$\varphi = e^{-s}$，高度增加$dz = \psi'\,ds = \sqrt{1 - e^{-2s}}\,ds$。借助$t = e^{-2s}$和$ds = -dt/(2t)$，
$$ \int_0^\infty \pi e^{-2s}\sqrt{1 - e^{-2s}}\,ds = \frac{\pi}{2}\int_0^1 \sqrt{1 - t}\,dt = \frac{\pi}{3} . $$
3. 半球的表面积是$2\pi$，体积是$\frac{2\pi}{3}$。因此两个表面具有相同的面积，伪球面占据了一半的体积。
:::

::: solution exr:ccs-half-circles
1. 用$u = 0$可得第一个方程成立。用$v = e^t$，得$v'' + (0 - v'^2)/v = e^t - e^{2t}/e^t = 0$。
2. 反演是 $w = 1/\bar z$。对于 $z = 1 + iy$，我们得到 $w = (1 + iy)/(1 + y^2)$，和
$$ \Big\lvert w - \frac12 \Big\rvert^2 = \frac{(1 - y^2)^2 + 4y^2}{4(1 + y^2)^2} = \frac14 . $$
对于$y > 0$，点$w$具有$\operatorname{Im} w > 0$，半圆上的每一个点都来自一个$y > 0$。
3. 平移$1$把测地线$u = 0$映到直线$u = 1$上，所以半圆$\lvert z - \frac12 \rvert = \frac12$由第2部分可知是测地线。伸缩$2r$把它映到圆心为$r$、半径为$r$的半圆，平移$a - r$又把圆心移到$a$。
:::

::: solution exr:ccs-distance
1. 在$[a, b]$上写$\boldsymbol{\alpha} = (u, v)$。然后
$$ \int_a^b \frac{\sqrt{u'^2 + v'^2}}{v}\,dt \ge \int_a^b \frac{\lvert v' \rvert}{v}\,dt \ge \Big\lvert \int_a^b \frac{v'}{v}\,dt \Big\rvert = \log 2 . $$
相等成立于$u' = 0$和$v' \ge 0$，即竖直线段。
2. 测地线是以$(1, 0)$为圆心、$\sqrt2$为半径的半圆（@chk:ccs-hyperbolic-plane）。以$u = 1 + \sqrt2\cos\phi$和$v = \sqrt2\sin\phi$为基准，点位于$\phi = 3\pi/4$和$\phi = \pi/4$。弧长元素为$d\phi/\sin\phi$，因此长度为
$$ \Big[ \log\tan\frac{\phi}{2} \Big]_{\pi/4}^{3\pi/4} = \log\frac{\tan(3\pi/8)}{\tan(\pi/8)} = \log\frac{\sqrt2 + 1}{\sqrt2 - 1} = 2\log(1 + \sqrt2) \approx 1.763 . $$
水平线段的长度是$2$，因此它更长。测地线上升到更大的$v$，在那里长度更小。
:::

::: solution exr:ccs-spindle-axis
1. 绕$z$轴旋转$R$都保持$\mathbf{p}$不动，并把$S$映为$S$，因此也把$T_{\mathbf{p}}S$映到自身。被所有这些旋转保持不动的过$\mathbf{0}$的平面是水平平面，因为小角度的旋转会把其他平面移开。
2. 在$\mathbf{p}$附近，$S$是其水平切平面上的图形$z = h(x, y)$，在$\mathbf{p}$处有$h_x = h_y = 0$（@prop:rsf-local-graph）。轮廓曲线是$z = h(x, 0)$（当$x > 0$时），因此其单位切向量趋于$(1, 0)$，且$\lvert \varphi' \rvert \to 1$。轮廓曲线$C\cos s$在$s = \pm\pi/2$处到达轴线，此时$\lvert \varphi' \rvert = C$。所以$C = 1$。
3. 纺锤有$C < 1$，所以如果它的顶点是正则点，就会与第2部分矛盾。至于@prop:rsf-cone中的锥面，顶点附近的曲面不是任何过该顶点的平面上的图形。
:::

::: solution exr:ccs-angle-sum
1. 过$A$与$B$的测地线是直线$u = 0$。过$A$与$C$的半圆，其圆心在垂直平分线$u = \frac12$上，所以圆心为$(\frac12, 0)$，半径为$\frac{\sqrt5}{2}$。过$B$与$C$的半圆的圆心$(c, 0)$满足$c^2 + 4 = (1 - c)^2 + 1$，所以$c = -1$，半径为$\sqrt5$。
2. 半圆的切线与半径垂直，$\mathbb{H}$中的角是欧几里得角。在$A$处，半径为$(-\frac12, 1)$，朝向$C$的一边方向为$(1, \frac12)$，朝向$B$的一边方向为$(0, 1)$。该角的余弦值为$\frac12/\sqrt{5/4} = 1/\sqrt5$，因此该角为$\arctan 2$。在$B$处，方向为$(0, -1)$和$(2, -1)$，二者余弦相同。在$C$处，方向为$(-1, \frac12)$和$(-1, 2)$，余弦值为$2/(\frac{\sqrt5}{2}\sqrt5) = \frac45$。
3. 设 $\alpha = \arctan 2$。则 $\tan 2\alpha = 4/(1 - 4) = -\frac43$，所以 $2\alpha = \pi - \arctan\frac43$。另外 $\arccos\frac45 = \arctan\frac34$。面积是
$$ \pi - 2\alpha - \arctan\frac34 = \arctan\frac43 - \arctan\frac34 = \arctan\frac{4/3 - 3/4}{1 + 1} = \arctan\frac{7}{24} \approx 0.284 . $$
:::

::: solution exr:ccs-minding-explicit
1. 设 $w(s) = \tanh s + i\operatorname{sech} s$。则 $\lvert w \rvert = 1$ 和 $w' = \operatorname{sech}^2 s - i\operatorname{sech} s\tanh s = -i\operatorname{sech} s\,w$。所以 $dz = e^t w\,(dt - i\operatorname{sech} s\,ds)$ 和 $\lvert dz \rvert^2 = e^{2t}(dt^2 + \operatorname{sech}^2 s\,ds^2)$。由 $v = \operatorname{Im} z = e^t\operatorname{sech} s$ 得到 $\lvert dz \rvert^2/v^2 = \cosh^2 s\,dt^2 + ds^2$，且 $dt = C\,d\theta$。
2. 经线有固定的$t$，所以它映成半圆$\lvert z \rvert = e^t$上的一段弧，即一段测地线。纬线有固定的$s$，所以它映成从原点出发的一条射线的一部分。纬线$s = 0$，即最窄的圆，映成直线$u = 0$。点$z$决定$t = \log\lvert z \rvert$和$w = z/\lvert z \rvert$，所以这个映射在$0 \le t < 2\pi C$上是一一的。满足$\theta = 0$和$\theta = 2\pi$的点有$z(s, 2\pi) = e^{2\pi C}z(s, 0)$。
3. 过$(0, 1)$的测地线是直线$u = 0$和过$(0, 1)$的半圆。其中任意两条只在$(0, 1)$相交，$\mathbb{H}$上的每一点都在其中一条上，而且它们对所有$t$都有定义。因此，映射$\exp$在$(0, 1)$处既是一一对应又是到上的，对所有$\rho > 0$都存在测地极坐标$(\rho, \phi)$，其度量为@eq:ccs-polar-metric中的$d\rho^2 + \sinh^2\rho\,d\phi^2$。映射$(s, \theta) \mapsto (\rho, \phi) = (s, C\theta)$是局部等距。当$2\pi C \le 2\pi$时，它在$0 \le \theta < 2\pi$上是一一的；这对所有锥型都成立，因为它们有$C < 1$。像是一个以$(0, 1)$为顶点的扇形，角度为$2\pi C$，两边通过绕$(0, 1)$的旋转粘合起来。
:::

::: solution exr:ccs-codazzi-lines
1. 对于$F = 0$，克里斯托费尔符号为$\Gamma^1_{12} = E_v/2E$、$\Gamma^2_{11} = -E_v/2G$、$\Gamma^1_{22} = -G_u/2E$和$\Gamma^2_{12} = G_u/2G$。以$f = 0$为条件，卡多齐-马因达方程变为$e_v = e\Gamma^1_{12} - g\Gamma^2_{11}$和$-g_u = e\Gamma^1_{22} - g\Gamma^2_{12}$，它们是@eq:ccs-codazzi-lines。以$e = k_1E$为条件，第一个方程变为$(k_1)_vE + k_1E_v = \frac12 E_v(k_1 + k_2)$，因此$(k_1)_vE = -\frac12 E_v(k_1 - k_2)$。以$g = k_2G$为条件，第二个方程变为$(k_2)_uG = \frac12 G_u(k_1 - k_2)$。
2. 在坐标图$(\bar u, \bar v)$中，$\bar E = 1$，$\bar G = (2 + \cos\bar u)^2$，$k_1 = 1$，$k_2 = \cos\bar u/(2 + \cos\bar u)$。第一个公式是说$0 = 0$。对第二个公式，$\bar G_{\bar u} = -2\sin\bar u\,(2 + \cos\bar u)$，$(k_2)_{\bar u} = -2\sin\bar u/(2 + \cos\bar u)^2$，$k_1 - k_2 = 2/(2 + \cos\bar u)$。所以
$$ \frac{2\bar G\,(k_2)_{\bar u}}{k_1 - k_2} = 2(2 + \cos\bar u)^2 \cdot \frac{-2\sin\bar u}{(2 + \cos\bar u)^2} \cdot \frac{2 + \cos\bar u}{2} = -2\sin\bar u\,(2 + \cos\bar u) = \bar G_{\bar u} . $$
3. 球面上每一点都是脐点，所以$k_1 > k_2$不成立。于是不存在@eq:ccs-ev-gu的曲率线坐标图，证明无法开始。
:::

::: solution exr:ccs-net-angles
1. 在$\mathbf{x}(u_1, v_1)$处，两边分别朝$\mathbf{x}_u$和$\mathbf{x}_v$方向离去，夹角为$\theta_{11}$。在$\mathbf{x}(u_2, v_1)$处，两边分别朝$-\mathbf{x}_u$和$\mathbf{x}_v$方向离去，夹角为$\pi - \theta_{21}$。在$\mathbf{x}(u_2, v_2)$处，方向为$-\mathbf{x}_u$和$-\mathbf{x}_v$，夹角为$\theta_{22}$；在$\mathbf{x}(u_1, v_2)$处，方向为$\mathbf{x}_u$和$-\mathbf{x}_v$，夹角为$\pi - \theta_{12}$。
2. 和是 $2\pi + \theta_{11} - \theta_{21} + \theta_{22} - \theta_{12} = 2\pi + A$。在平面上，和是 $2\pi$。一个具有$K = -1$的曲面上的测地边四边形的和是 $2\pi - A$，因此其展开图的边不是测地线。
3. 外角等于$\pi$减去内角，外角和为$4\pi - (2\pi + A) = 2\pi - A$，且$\iint K\,dA = -A$。所以$\oint \kappa_g\,ds - A + 2\pi - A = 2\pi$，且$\oint \kappa_g\,ds = 2A$。
:::

::: solution exr:ccs-sine-gordon-gauss
1. 因为$E = 1$，$\mathbf{x}_{uu} \cdot \mathbf{x}_u = \frac12 E_u = 0$，和$\mathbf{x}_{uu} \cdot \mathbf{x}_v = F_u - \frac12 E_v = -\theta_u\sin\theta$。写出$\mathbf{x}_{uu} = a\mathbf{x}_u + b\mathbf{x}_v + e\mathbf{N}$用$e = 0$。然后$a + b\cos\theta = 0$和$a\cos\theta + b = -\theta_u\sin\theta$，所以$b\sin^2\theta = -\theta_u\sin\theta$，$b = -\theta_u/\sin\theta$和$a = \theta_u\cot\theta$。对于$\mathbf{N}_u = c\mathbf{x}_u + d\mathbf{x}_v$我们有$\mathbf{N}_u \cdot \mathbf{x}_u = -e = 0$和$\mathbf{N}_u \cdot \mathbf{x}_v = -f = -\sin\theta$。同样的步骤得到$d = -1/\sin\theta$和$c = \cot\theta$。
2. 由@eq:ccs-frame得$(\mathbf{x}_{uv})_u = \theta_u\cos\theta\,\mathbf{N} + \sin\theta\,\mathbf{N}_u = \cos\theta\,\mathbf{x}_u - \mathbf{x}_v + \theta_u\cos\theta\,\mathbf{N}$。在$(\mathbf{x}_{uu})_v$中，对$\theta_u$求导得$\theta_{uv}(\cot\theta\,\mathbf{x}_u - \mathbf{x}_v/\sin\theta)$。其余各项都是$\theta_u$乘以
$$ -\frac{\theta_v}{\sin^2\theta}\,\mathbf{x}_u + \cot\theta\,\mathbf{x}_{uv} + \frac{\theta_v\cos\theta}{\sin^2\theta}\,\mathbf{x}_v - \frac{\mathbf{x}_{vv}}{\sin\theta} , $$
并结合$\mathbf{x}_{uv} = \sin\theta\,\mathbf{N}$和$\mathbf{x}_{vv} = \theta_v(\cot\theta\,\mathbf{x}_v - \mathbf{x}_u/\sin\theta)$，得$\cos\theta\,\mathbf{N}$。因此$(\mathbf{x}_{uu})_v = \theta_{uv}(\cot\theta\,\mathbf{x}_u - \mathbf{x}_v/\sin\theta) + \theta_u\cos\theta\,\mathbf{N}$。两个向量相等，它们沿$\mathbf{x}_v$方向的分量给出$-\theta_{uv}/\sin\theta = -1$。
:::

::: solution exr:ccs-pseudosphere-net
1. 这里$\psi' = \sqrt{1 - e^{-2s}}$，所以$k_p = \sqrt{V^2 - 1}$，且$k_m = -1/\sqrt{V^2 - 1}$。在图中，$\mathrm{II} = k_m\,ds^2 + k_p\varphi^2\,d\lambda^2$，而$\mathrm{II} = 0$给出$(d\lambda/ds)^2 = V^2/(V^2 - 1) = 1/(1 - e^{-2s})$。由$ds = dV/V$得$d\lambda = \pm dV/\sqrt{V^2 - 1}$，因此$\lambda = c \pm \operatorname{arcosh} V$。
2. 沿曲线有$d\sigma^2 = ds^2 + V^{-2}\,d\lambda^2 = ds^2\,V^2/(V^2 - 1)$，所以$d\sigma = dV/\sqrt{V^2 - 1}$，从$V = 1$起的长度为$\operatorname{arcosh} V$。经线的单位切向量为$\mathbf{x}_s$，所以$\cos\alpha = ds/d\sigma = \sqrt{V^2 - 1}/V$和$\sin\alpha = 1/V$。
3. 在曲线$\lambda = c + \operatorname{arcosh} V$上，值$v = c/2$固定且$du = -d\operatorname{arcosh} V = -d\sigma$。在曲线$\lambda = c - \operatorname{arcosh} V$上，值$u = -c/2$固定且$dv = -d\sigma$。因此$u$和$v$是弧长，且$u + v = -\operatorname{arcosh} V$。向量$\mathbf{x}_u$和$\mathbf{x}_v$均指向边缘，在其两侧分别与子午线成角度$\alpha$，所以$\theta = 2\alpha$。则$\sin\frac{\theta}{2} = 1/V = \operatorname{sech}(u + v)$，即曲线@ex:ccs-kink的拐角值。两个半角均位于$(0, \pi/2)$内，因此角度相等。
4. 在坐标图$(u, v)$中，伪球面对于某个法向量满足$E = G = 1$、$F = \cos\theta$、$e = g = 0$和$f = \sin\theta$，因为当$K = -1$时$f^2 = EG - F^2$成立。拐点曲面在半平面$u + v < 0$上具有相同的六个系数，而该半平面是连通的。由@thm:egr-bonnet-unique可知，两者只相差一个刚体运动。
:::

::: solution exr:ccs-compute-net
1. 利用$z = uv$、$\theta_u = v\,g'(z)$和$\theta_{uv} = g'(z) + z\,g''(z)$。在$z = 0$处，方程给出$g'(0) = \sin g(0) = 1$。
2. 程序给出$\theta(1, 1) \approx 2.51883$，而第1部分的常微分方程给出的值在五位数字上与之相同。在对角线上，$\theta$在$u = v \approx 1.364$处到达$\pi$，即$uv \approx 1.862$处。越过曲线$uv \approx 1.862$后就没有曲面了，因为@alg:ccs-surface需要$0 < \theta < \pi$，而曲面在那里有边界。
3. 在直线$v = 0$上，$\theta = \pi/2$为常数，因此由@eq:ccs-frame得$\theta_u = 0$和$\mathbf{x}_{uu} = 0$。所以$\mathbf{x}_u$为常数，曲线是一段线段。在$u = 0$上同样如此，两段线段成角$\theta(0, 0) = \pi/2$相交。程序给出$\mathbf{x}(1.2, 0) = (1.2, 0, 0)$和$\mathbf{x}(0, 1.2) = (0, 1.2, 0)$的数值（有舍入误差），以及采样点处的$\lvert K + 1 \rvert < 4 \cdot 10^{-4}$。因此，具有$K = -1$的曲面可以包含直线，这些直线是渐近线。
:::

::: solution exr:ccs-lean
这两个界都是八条假设的和，因此`linarith`证明了它们。在`ring_nf`把$2 \cdot (x/2)$写成$x$之后，该恒等式是$x/2$处的`Real.sin_two_mul`。

```lean
example (a b c d : ℝ) (ha : 0 < a) (ha' : a < Real.pi) (hb : 0 < b) (hb' : b < Real.pi)
    (hc : 0 < c) (hc' : c < Real.pi) (hd : 0 < d) (hd' : d < Real.pi) :
    -(2 * Real.pi) < a - b - c + d ∧ a - b - c + d < 2 * Real.pi ∧
    ∀ x : ℝ, 2 * Real.sin (x / 2) * Real.cos (x / 2) = Real.sin x := by
  refine ⟨by linarith, by linarith, fun x => ?_⟩
  rw [← Real.sin_two_mul]
  ring_nf
```

上界使用了$a < \pi$、$d < \pi$、$b > 0$和$c > 0$。下界使用了$a > 0$、$d > 0$、$b < \pi$和$c < \pi$。
:::

::: solution exr:ccs-minding-source
在@thm:ccs-minding中，点$\bar p$可在$\bar S$中自由选取，因此有两个参数。对于固定的$p$和$\bar p$，线性等距变换$L$是平面的旋转和反射，由一个角度和一个方向选择确定。因此，从$p$的邻域到$\bar S$的等距变换构成一个三参数族，正如平面的刚体运动和球面的旋转一样。这就是“以无限多种方式”的含义。对于曲率不为常数的曲面，这个族更小，因为等距变换必须把每条曲线$K = c$映到曲率值相同的曲线。曳物线的旋转曲面是@thm:ccs-revolution中$\varphi = e^{-s}$的情形。由于@eq:ccs-profile是线性的，每个具有$K = -1$的旋转曲面都属于这三种类型之一，明金的例子也在其中。
:::

::: solution exr:ccs-beltrami-source
1. 直线$u = 0$经过$\gamma$的中心，因此与$\gamma$成直角相交于$(0, 1)$。由@exr:ccs-distance可知，沿该直线从$(0, 1)$到$P$的距离为$\log(e^\delta/1) = \delta$。
2. 测地线是经过$P$和$(1, 0)$的半圆，圆心$(c, 0)$在$u$轴上。于是$(1 - c)^2 = c^2 + e^{2\delta}$，所以$c = (1 - e^{2\delta})/2 < 0$。在$P$处，半径方向为$(\lvert c \rvert, e^\delta)$，指向$(1, 0)$的切线方向为$(e^\delta, -\lvert c \rvert)$。它与向下竖直方向的夹角$\Delta$满足$\tan\Delta = e^\delta/\lvert c \rvert = 2/(e^\delta - e^{-\delta}) = 1/\sinh\delta$。由$t = e^{-\delta}$还得$\tan 2\arctan t = 2t/(1 - t^2) = 1/\sinh\delta$，因此$\tan\frac{\Delta}{2} = e^{-\delta}$。经过$P$且与竖直向下方向夹角更小的测地线会与$\gamma$相交，夹角更大的则不相交。
3. 由@ex:ccs-pseudosphere-map可知，伪球面对应于$\mathbb{H}$中的区域$v > 1$，该区域是整个平面的一部分。映射$\Phi$对每个整数$k$都有$\Phi(u + 2\pi k, v) = \Phi(u, v)$，所以伪球面的每一点都对应于这个区域中的无穷多个点。
:::

::: solution exr:ccs-liebmann-source
1. 设$S_t$为单位球面$S_0$的一个弯曲。每个$S_t$与$S_0$等距，因此它是紧致且连通的，并由高斯定理（@thm:egr-theorema-egregium）具有$K = 1$。根据@thm:ccs-liebmann，它是一个半径为$1$的球面，因而与$S_0$仅相差一个刚体运动。所以弯曲不改变形状。
2. 设$P$为单位球面中满足$\lvert s \rvert < s_0$和$0 < \lambda < \beta$的部分，其中$s_0 < \pi/2$、$\beta < 2\pi$为某些参数。对于$\beta/2\pi < C < 1/\sin s_0$，映射$\boldsymbol{\sigma}(s, \lambda) \mapsto \mathbf{x}(s, \lambda/C)$把@ex:ccs-spindle等距地映到参数为$C$的纺锤面或凸起面的一部分$P$上。当$C$远离$1$时，这些部分按$P$弯曲。在$s = 0$处，经线的曲率为$C$，所以当$C \ne 1$时，该部分不与$P$全等。
3. 由@thm:gcv-compact-elliptic可知，每个紧致曲面都有一点满足$K > 0$。因此，紧致曲面的常有曲率为$1/r^2$，其中$r > 0$。以比例$1/r$作位似变换后得$K = 1$，再由@thm:ccs-liebmann可知该曲面是半径为$r$的球面。
:::

::: solution exr:ccs-hilbert-source
1. 第1步和第2步只用到第一基本形式，通过@thm:ccs-hadamard和@eq:ccs-polar-metric。第3步用到到$\mathbb{R}^3$的映射：渐近曲线来自第二基本形式，而@lem:ccs-global-net需要它们。第4步对这一网格用到@prop:ccs-net-area。平面$\mathbb{H}$具有$K = -1$时是完备的（@thm:ccs-hyperbolic-geodesics），但它没有渐近网格，所以证明在第3步停止。
2. 它需要@def:rsf-regular-surface意义下的正则曲面，且坐标图是光滑的。证明只在科达齐–迈纳尔迪方程和$K$的公式中用到坐标图的固定阶数以内的导数。
3. 经线是弧长为$s$的测地线，从平行圈$s_1$出发的经线走完长度$s_1$后到达边界$s = 0$。因此对每个$p$，从$p$沿经线向下的测地线并非对所有$t$都有定义，@thm:ccs-hopf-rinow的条件3不成立，所以伪球面不完备。由@exr:ccs-pseudosphere-net可知，主曲率$k_m = -1/\sqrt{V^2 - 1}$在边界处趋于$-\infty$。在正则曲面上，由@prop:gcv-principal-from-kh可知主曲率是连续的，因此在每一点附近都有界。所以没有正则曲面能包含伪球面及其边界上的点。
:::

::: solution exr:ccs-flat-torus-source
1. 由@thm:gcv-compact-elliptic可知，紧致正则曲面上有一点满足$K > 0$。平环面的等距像由高斯绝妙定理（Theorema Egregium）知有$K = 0$。纸张的嵌入只是$C^1$类的。高斯曲率需要二阶导数，所以这两个定理都不适用于它。
2. 项$c\,\ell^2$是秩为$1$的二次型。它在$\ell = 0$的方向上取值$0$，而$\varepsilon(du^2 + dv^2)$则不是。所以一次波纹无法修正这一缺陷。在$du$和$dv$中，三个固定方向上线性形式的平方张成三维的二次型空间。因此，接近给定缺陷的正缺陷是三个这样的项之和，其中$c > 0$，作者在每一阶段都沿三个方向压出波纹。
3. 该极限属于$C^1$类，因此在每一点处都有切平面，且法向量连续。每一阶段都增加了更小尺度的波纹，因此法向量在所有尺度上振荡。它没有导数，其像具有分形的外观。
:::
