---
title: 答案与解法
---

## 自我检测

::: answer chk:geo-covariant
1. 平面的法向量在所有点处都是$(0, 0, 1)$。向量场$\mathbf{w}$位于$xy$平面内，所以$\mathbf{w}'$也在该平面内，其法向分量为零。因此$D\mathbf{w}/dt = \mathbf{w}'$。
2. 场$\mathbf{x}_v$有$a = 0$和$b = 1$。在赤道$v_0 = 0$上，方程组@ex:geo-transport-latitude给出$a' = \tan 0 = 0$和$b' = 0$，所以$\mathbf{x}_v$是平行的。在$v = \pi/4$上，方程组给出$a' = \tan(\pi/4) = 1 \ne 0$，所以$\mathbf{x}_v$在那里不平行。
3. 向量旋转了$-2\pi\sin v_0$。当$2\pi\sin v_0 = \pi$时，它变成自己的相反向量，即在纬度$v_0 = \pi/6$处。
:::

::: answer chk:geo-geodesic-curvature
1. 圆的加速度位于平面内，所以$k_n = 0$。于是$\kappa_g = \pm 1/r$；当圆从$(0, 0, 1)$方向看是逆时针时，$+1/r$，因为此时$\mathbf{N} \times \mathbf{T}$指向圆心。
2. 单位球面上的每条曲线都有 $\lvert k_n \rvert = 1$。由 @eq:geo-split，$\kappa_g^2 = \kappa^2 - k_n^2 = 4 - 1 = 3$，所以 $\lvert \kappa_g \rvert = \sqrt{3}$。
3. 这里$u = r$、$v = \theta$、$E = 1$和$G = r^2$，法向量为$(0, 0, 1)$。射线是$u$-线，由$E_v = 0$得$\kappa_g = 0$。圆是$v$-线，且$\kappa_g = 2r/(2r^2) = 1/r$。
:::

::: answer chk:geo-geodesics
1. 不对。它的速度$2t$不是常量，因此不是由@prop:geo-constant-speed所定义的测地线。它的轨迹是赤道，而赤道正是测地线$(\cos t, \sin t, 0)$的轨迹。
2. 利用$\Gamma^1_{22} = -r$和$\Gamma^2_{12} = 1/r$，方程变为$r'' - r\theta'^2 = 0$和$\theta'' + 2r'\theta'/r = 0$。对于$r = \sqrt{1 + t^2}$，得到$r' = t/r$和$r'' = (r^2 - t^2)/r^3 = 1/r^3$。也具有$\theta' = -1/(1 + t^2) = -1/r^2$，因此$r\theta'^2 = 1/r^3 = r''$。
3. 它们全部如此。圆$(\cos t, \sin t, c)$的加速度是$-(\cos t, \sin t, 0)$，它垂直于圆柱面，且速度为$1$。
:::

::: answer chk:geo-clairaut
1. 这里$r = \cos v$。纬度在$\theta = 0$处最高，因此$\cos v = 1/2$和$v = \pi/3$。测地线是圆周大圆，其平面与赤道平面成$\pi/3$角。
2. 在柱面上，处处有$r = 1$，所以$\cos\theta$是常数。一条测地线与所有纬线相交的角度都相同，所以它是圆、直线或螺旋线。
3. 开始时$r = A + R = 2.8$，所以$c = 2.8\cos\theta$。测地线停留在$r \ge \lvert c \rvert$处，内赤道具有$r = A - R = 1.2$。它恰好到达内赤道当且仅当$\lvert \cos\theta \rvert < 1.2/2.8 = 3/7$。对于$\lvert \cos\theta \rvert = 3/7$，它会与内赤道相切，而内赤道是一条测地线，因此由唯一性可知，它只会越来越接近内赤道。
:::

::: answer chk:geo-exponential
1. 平面的测地线是直线$\mathbf{p} + t\mathbf{w}$，所以在整个$T_{\mathbf{p}}S$上$\exp_{\mathbf{p}}(\mathbf{w}) = \mathbf{p} + \mathbf{w}$成立。测地极坐标就是以$\mathbf{p}$为极点的极坐标，其中$G = \rho^2$。
2. 由@eq:geo-exp-sphere、$\exp_{\mathbf{p}}(\pi/2, 0, 0) = \cos(\pi/2)\,\mathbf{p} + \sin(\pi/2)\,(1, 0, 0) = (1, 0, 0)$和$\exp_{\mathbf{p}}(2\pi, 0, 0) = \mathbf{p}$。
3. 两个。从$\mathbf{p}$出发的测地线是螺线、圆或直线。要到达相同高度，它必须是圆，并且可以沿圆向两个方向走。
:::

::: answer chk:geo-shortest
1. $d(\mathbf{p}, -\mathbf{p}) = \pi$。从$\mathbf{p}$到$-\mathbf{p}$的每一条半大圆都是最短曲线，这样的曲线有无穷多条，对$T_{\mathbf{p}}S$中的每个单位向量各有一条。
2. 长度是 $1 + 2 = 3$。能量是 $\frac12(1 + 4) = 5/2$。然后 $L^2 = 9 < 2 \cdot 2 \cdot 5/2 = 10$，因为速度不恒定。
3. 如果端点可以移动，长度也会随端点移动而改变，即使沿测地线也是如此。在证明中，分部积分在$a$和$b$处各产生一项$\langle \mathbf{W}, \boldsymbol{\alpha}' \rangle$，只有当$\mathbf{W}(a) = \mathbf{W}(b) = \mathbf{0}$时这些项才消失。例如，把平面中一条线段的端点沿该线段移动时，线段长度在一阶近似下会变长。
:::

::: answer chk:geo-polar-curvature
1. $g_{\rho\rho} = -\sin\rho$和$K = 1$，所以$g_{\rho\rho} + Kg = 0$。也$g(0) = 0$和$g_\rho(0) = 1$。
2. 这里 $2\pi r = 0.628319$。由 @eq:geo-circumference，得 $K(\mathbf{p}) \approx \frac{3}{\pi} \cdot \frac{0.628319 - 0.6280}{0.001} \approx 0.30$。
3. 这里$g = \rho + \rho^2$，所以$g_{\rho\rho} = 2$。在测地极坐标下，由@eq:geo-g-taylor得$g_{\rho\rho}(0, \theta) = 0$。同样，若@eq:geo-jacobi，就会得到$K = -2/(\rho + \rho^2)$，它在$\mathbf{p}$附近无界。
:::

::: answer chk:geo-numeric
1. 一步需要$\mathbf{f}$的四个值，也就是对四个符号值各求一次。一次@alg:geo-shooting迭代在$\mathbf{w}$和$\mathbf{w} \pm \delta\mathbf{e}_j$两处积分五条测地线，因此需要$20n$次求值。
2. 测地线具有恒定速度，由@prop:geo-constant-speed可知。精确解尚不清楚，但沿计算曲线的速度漂移能反映积分的误差。错误的符号通常也会破坏恒定速度。
3. 于是$\mathbf{F}(\mathbf{0}) = \mathbf{0}$，所以该方法立即停止，得到$\mathbf{w} = \mathbf{0}$，遗漏量为$0$。测地线是在$\mathbf{p}$处的常值曲线。
:::

## 练习题

::: solution exr:geo-sphere-equations
1. 非零的符号是$\Gamma^1_{12} = -\tan v$和$\Gamma^2_{11} = \sin v\cos v$。所以@eq:geo-equations是$u'' - 2\tan v\,u'v' = 0$和$v'' + \sin v\cos v\,u'^2 = 0$。
2. 在$(t, 0)$、$u'' = v'' = 0$和$\sin 0 = 0$上。在$(u_0, t)$、$u' = 0$和$v'' = 0$上。两个方程都成立。
3. $(u'\cos^2 v)' = \cos^2 v\,u'' - 2\sin v\cos v\,u'v' = \cos^2 v\,(u'' - 2\tan v\,u'v')$。因此第一个等式说明$u'\cos^2 v = \varphi^2 u'$是常数。这就是针对$\varphi = \cos v$的克莱罗关系@eq:geo-clairaut-integral。
:::

::: solution exr:geo-torus-kg
1. 设 $\varphi = A + R\cos v$。则 $E = \varphi^2$、$G = R^2$ 和 $E_v = -2R\varphi\sin v$。由 @eq:geo-kg-lines得 $\kappa_g = 2R\varphi\sin v_0/(2\varphi^2R) = \sin v_0/(A + R\cos v_0)$。
2. 具有$\sin v_0 = 0$的纬线是外赤道$v_0 = 0$和内赤道$v_0 = \pi$。
3. $\kappa = 1/(A + R\cos v_0)$，所以$k_n^2 = \kappa^2 - \kappa_g^2 = \cos^2 v_0/(A + R\cos v_0)^2$。因此$\lvert k_n \rvert = \lvert \cos v_0 \rvert/(A + R\cos v_0)$。纬线是环面的曲率线，而这是纬线方向主曲率的绝对值。
:::

::: solution exr:geo-cylinder-transport
1. $E = G = 1$和$F = 0$，所以由@prop:egr-christoffel-formulas知所有符号都为零。直接计算得$\mathbf{x}_{uu} = -(\cos u, \sin u, 0)$，其法向量为$\mathbf{x}_{uz} = \mathbf{x}_{zz} = \mathbf{0}$。
2. 零符号时，@eq:geo-transport-system表示$a' = b' = 0$。因此，一个场平行当且仅当它的分量是常数。绕圆周时，基$\mathbf{x}_u$、$\mathbf{x}_z$回到起点，所以每个向量都回到自身。
3. 螺旋线是$\mathbf{x}(t, t)$，切线是$\mathbf{x}_u + \mathbf{x}_z$，即$a = b = 1$。向量场$\mathbf{x}_z$的分量为$a = 0$和$b = 1$。两者的分量都是常量，所以都平行。第一条事实再次说明螺旋线是测地线。
:::

::: solution exr:geo-helix
1. 一条测地线$(\cos(u_0 + at), \sin(u_0 + at), z_0 + bt)$带有$\boldsymbol{\gamma}(0) = \mathbf{p}$，具有$z_0 = 0$和$u_0 \in 2\pi\mathbb{Z}$，我们可以取$u_0 = 0$。然后$\boldsymbol{\gamma}(1) = \mathbf{q}$给出$b = h$和$a = 2\pi k$，且满足$k \in \mathbb{Z}$。速度是$\sqrt{a^2 + b^2}$，所以$L(\boldsymbol{\gamma}_k) = \sqrt{4\pi^2k^2 + h^2}$。
2. 设$\boldsymbol{\alpha} = (\cos u, \sin u, z)$中$u$连续且分段光滑。其速度为$\sqrt{u'^2 + z'^2} \ge \lvert z' \rvert$，因此$L(\boldsymbol{\alpha}) \ge \int \lvert z' \rvert \ge z(b) - z(a) = h$。由于$L(\boldsymbol{\gamma}_0) = h$，线段$\boldsymbol{\gamma}_0$最短，其余更长。所以只有$\boldsymbol{\gamma}_0$是一条最短曲线。
3. 现在$a = (2k + 1)\pi$，长度为$\sqrt{(2k + 1)^2\pi^2 + h^2}$。最短的是$\sqrt{\pi^2 + h^2}$，因为$k = 0$和$k = -1$。对于从$\mathbf{p}$到$\mathbf{q}'$的曲线$\boldsymbol{\alpha}$，平面曲线$(u, z)$从$(0, 0)$到$((2m + 1)\pi, h)$，其中$m \in \mathbb{Z}$。它与$\boldsymbol{\alpha}$长度相同，所以$L(\boldsymbol{\alpha}) \ge \sqrt{(2m + 1)^2\pi^2 + h^2} \ge \sqrt{\pi^2 + h^2}$。等号成立要求线段上$m \in \{0, -1\}$，所以恰有两条最短曲线，即两条螺旋线的一半。
:::

::: solution exr:geo-holonomy
1. 设$\boldsymbol{\gamma}$是测地线，$\mathbf{w}$沿它平行。由@thm:geo-transport-isometry，$\boldsymbol{\gamma}'$和$\mathbf{w}$都是平行的，所以$\langle \mathbf{w}, \boldsymbol{\gamma}' \rangle$、$\lVert \mathbf{w} \rVert$和$\lVert \boldsymbol{\gamma}' \rVert$是常数。因此它们的夹角恒定。
2. 在第一段弧$(\sin t, 0, \cos t)$上，向量$(1, 0, 0)$是$\mathbf{n}$处的切向量，所以它保持为单位切向量，并以$(0, 0, -1)$到达$\mathbf{a}$。第二段弧$(\cos t, \sin t, 0)$在$\mathbf{a}$处的切向量为$(0, 1, 0)$，且$(0, 0, -1)$与它正交。由第 1 部分，该场保持为与切向量正交的单位向量，并由连续性保持为$(0, 0, -1)$，它沿赤道与球面相切。在第三段弧$(0, \cos t, \sin t)$上，向量$(0, 0, -1)$是$\mathbf{b}$处切向量的相反向量。所以它保持为切向量的相反向量，并在$\mathbf{n}$处为$-(0, -1, 0) = (0, 1, 0)$。
3. 它已旋转了$\pi/2$。三角形是球面的八分之一，因此其面积也是$4\pi/8 = \pi/2$。第九章说明这并非偶然。
:::

::: solution exr:geo-cone-clairaut
1. 这里 $\varphi = v\sin\alpha$ 和 $G = 1$，所以 @eq:geo-clairaut-integral 是 $v\sin\alpha\cos\theta = v^2\sin^2\alpha\,u' = c$。如果 $c = 0$，那么 $u' = 0$ 始终成立，测地线是直母线。由 @exr:geo-clairaut-region 第1部分，或因为 $\lvert \cos\theta \rvert \le 1$，我们得到 $v\sin\alpha \ge \lvert c \rvert$。
2. $E\,du^2 = v^2\sin^2\alpha\,du^2 = v^2\,d\psi^2$，以及 $G = 1$。因此，映射 $(v, \psi) \mapsto (v\cos\psi, v\sin\psi)$ 是从这个抽象曲面到不含原点的平面的局部等距。由 @prop:geo-isometry 可知，它把测地线映为测地线，而测地线是直线。一条不是直母线的测地线，会映为一条不经过原点的直线。在极坐标下，这样的直线可以写成 $v\cos(\psi - \psi_0) = d$，其中 $d > 0$ 是它到原点的距离，并且沿这条直线，$\psi - \psi_0$ 取值于 $(-\pi/2, \pi/2)$。
3. 对于同一条测地线，如果在两个时刻 $v$ 相同，且 $u$ 的值相差 $2\pi k$，其中 $k \ne 0$，那么对应圆锥上的同一个点。相同的 $v$ 意味着 $\psi = \psi_0 \pm \delta$，所以 $u$ 的值相差 $2\delta/\sin\alpha$。因此，当对某个整数 $k \ge 1$ 有 $\delta = \pi k\sin\alpha < \pi/2$ 时，即当 $k < 1/(2\sin\alpha)$ 时，测地线与自身相交。这样的 $k$ 存在，当且仅当 $\sin\alpha < 1/2$。每个这样的 $k$ 都自交一次，所以自交次数等于满足 $k$ 的整数 $1 \le k < 1/(2\sin\alpha)$ 的个数。
:::

::: solution exr:geo-energy-length
1. 由函数$\lVert \boldsymbol{\alpha}' \rVert$和$1$的柯西-施瓦茨不等式，得$L^2 = \big( \int_a^b \lVert \boldsymbol{\alpha}' \rVert \cdot 1\,dt \big)^2 \le (b - a)\int_a^b \lVert \boldsymbol{\alpha}' \rVert^2\,dt = 2(b - a)\,\mathcal{E}$。等号成立当且仅当除有限个顶点外，$\lVert \boldsymbol{\alpha}' \rVert$是$1$的常数倍。
2. 设$\tilde{\boldsymbol{\alpha}}$是$\boldsymbol{\alpha}$在$[a, b]$上以常速度重新参数化得到的曲线。二者长度相同，因此$\mathcal{E}(\tilde{\boldsymbol{\alpha}}) = L^2/(2(b - a)) \le \mathcal{E}(\boldsymbol{\alpha})$。由于$\boldsymbol{\alpha}$的能量最小，等号成立，由第1部分可知$\boldsymbol{\alpha}$的速度为常数。对任意一条从$\mathbf{p}$到$\mathbf{q}$、由光滑段组成的曲线$\boldsymbol{\beta}$，都有$L(\boldsymbol{\alpha})^2 = 2(b - a)\,\mathcal{E}(\boldsymbol{\alpha}) \le 2(b - a)\,\mathcal{E}(\tilde{\boldsymbol{\beta}}) = L(\boldsymbol{\beta})^2$。
3. 由第1部分两次可知，对第2部分中的每条曲线$\boldsymbol{\beta}$，有$\mathcal{E}(\boldsymbol{\alpha}) = L(\boldsymbol{\alpha})^2/(2(b - a)) \le L(\boldsymbol{\beta})^2/(2(b - a)) \le \mathcal{E}(\boldsymbol{\beta})$。
:::

::: solution exr:geo-half-plane
1. 这些符号是$\Gamma^2_{11} = 1/v$、$\Gamma^1_{12} = -1/v$和$\Gamma^2_{22} = -1/v$，其余三个为零。因此方程是$u'' - 2u'v'/v = 0$和$v'' + (u'^2 - v'^2)/v = 0$。对$(u_0, e^t)$，有$u' = 0$和$v'' = e^t = v'^2/v$。它的速度是$\sqrt{v'^2/v^2} = 1$。
2. $(u'/v^2)' = (u''v - 2u'v')/v^3 = (u'' - 2u'v'/v)/v^2 = 0$.
3. 设 $s = 1/\cosh t$。则 $u' = Rs^2$、$v = Rs$ 和 $v' = -Rs\tanh t$。由于 $s^2 + \tanh^2 t = 1$，速度为 $\sqrt{u'^2 + v'^2}/v = Rs\sqrt{s^2 + \tanh^2 t}/(Rs) = 1$。此外 $u'/v^2 = 1/R$ 为常数，且 $u'' = -2Rs^2\tanh t = 2u'v'/v$。对于第二个方程，$v'' = Rs(\tanh^2 t - s^2)$、$u'^2/v = Rs^3$ 和 $v'^2/v = Rs\tanh^2 t$，其和为零。轨迹满足 $(u - a)^2 + v^2 = R^2(\tanh^2 t + s^2) = R^2$。对每一个点 $(u_0, v_0)$ 和每一个方向，都存在一条这样的曲线经过。垂直方向对应半直线，其他方向对应以$u$轴上垂直于该方向的点为圆心的半圆。由@thm:geo-existence中的唯一性，每条测地线都位于其中一条曲线上。
:::

::: solution exr:geo-area-proof
1. 极坐标图$\mathbf{x}(\rho, \theta)$在$(0, r) \times (\theta_0, \theta_0 + 2\pi)$上覆盖了不含$\mathbf{p}$的区域以及一条径向测地线。其面积元素为$\sqrt{EG - F^2} = \sqrt{G} = g$。射线和点是某光滑映射下线段的像，因此面积为零，故$A(r) = \int_0^{2\pi}\!\int_0^r g\,d\rho\,d\theta$。
2. 由@eq:geo-g-taylor、$\int_0^r g\,d\rho = r^2/2 - K(\mathbf{p})r^4/24 + O(r^5)$，在$\theta$中一致成立。对$\theta$积分得$A(r) = \pi r^2 - \frac{\pi}{12}K(\mathbf{p})r^4 + O(r^5)$。另外$A'(r) = \int_0^{2\pi} g(r, \theta)\,d\theta = C(r)$，因为$g = \lVert \mathbf{x}_\theta \rVert$。该公式的导数为$2\pi r - \frac{\pi}{3}K(\mathbf{p})r^3$，即@eq:geo-circumference。
3. $2\pi(1 - \cos r) = 2\pi(r^2/2 - r^4/24 + \dots) = \pi r^2 - \pi r^4/12 + \dots$，这是带有$K = 1$的公式。
:::

::: solution exr:geo-clairaut-region
1. 由@eq:geo-clairaut-angle，得$\lvert c \rvert = \varphi\lvert \cos\theta \rvert \le \varphi$。等号成立当且仅当$\cos\theta = \pm 1$，即当$\boldsymbol{\gamma}'$与$\mathbf{x}_u$平行时。
2. 这里 $\varphi = \cosh v$ 和 $G = \sinh^2 v + 1 = \cosh^2 v$。单位速度给出 $\varphi^2u'^2 + Gv'^2 = 1$，以及 $\varphi^2u'^2 = c^2/\varphi^2$。因此 $Gv'^2 = 1 - c^2/\cosh^2 v \ge 1 - c^2 > 0$ 对于 $\lvert c \rvert < 1$ 成立。然后 $v'$ 永远不消失，且 $v$ 是单调的，设为递增。悬链面在 $\mathbb{R}^3$ 中是闭合的，因此测地线在整个 $t$ 上有定义。如果 $v(t)$ 在 $t \to \infty$ 处有有限极限 $v_\infty$，那么当 $t$ 足够大时，有 $v'^2 \ge (1 - c^2)/\cosh^2 v_\infty$，且 $v$ 会无界增长。所以 $v \to \infty$，同理 $v \to -\infty$ 等于 $t \to -\infty$。
3. 当$\lvert c \rvert > 1$时，第1部分给出$\cosh v \ge \lvert c \rvert > 1$，所以$v$永不消失。设$v \ge v_1 > 0$，其中$\cosh v_1 = \lvert c \rvert$。由@eq:geo-equations和@eq:geo-revolution-symbols得$v'' = (\varphi\varphi'/G)\,u'^2 - (G'/2G)\,v'^2$。当$v' = 0$时，这等于$\varphi\varphi'u'^2/G > 0$，所以$v'$的每个零点都是$v$的严格极小值点。两个严格极小值之间必须有一个极大值，所以$v'$至多有一个零点。若$v'$没有零点，不妨设$v' < 0$，则$v$在$t \to \infty$时趋于极限$v_\infty \ge v_1$。当$v_\infty > v_1$时，第2部分的关系使$v'^2$远离$0$。当$v_\infty = v_1$时，对很大的$t$，得到$v' \to 0$和$v'' \ge \delta > 0$。这两种情况都不可能。所以$v'$恰好变号一次：测地线从远处来，在纬圆$v = v_1$处转向一次，然后返回。当$\lvert c \rvert = 1$时，与颈圆接触的测地线与颈圆相切，所以它就是颈圆，而颈圆本身是测地线。其他所有满足$\lvert c \rvert = 1$的测地线都有$v' \ne 0$，并且如第2部分所述，它在一端无限接近颈圆，同时绕颈圆旋转。
:::

::: solution exr:geo-sphere-shortest
1. 向量$\mathbf{e} = (\boldsymbol{\alpha} - \cos\psi\,\mathbf{p})/\sin\psi$在每一段上都是光滑的。因此$\boldsymbol{\alpha}' = \psi'(-\sin\psi\,\mathbf{p} + \cos\psi\,\mathbf{e}) + \sin\psi\,\mathbf{e}'$。由$\langle \mathbf{e}, \mathbf{e} \rangle = 1$和$\langle \mathbf{e}, \mathbf{p} \rangle = 0$可得$\langle \mathbf{e}', \mathbf{e} \rangle = \langle \mathbf{e}', \mathbf{p} \rangle = 0$。所以$\mathbf{e}'$与单位向量$-\sin\psi\,\mathbf{p} + \cos\psi\,\mathbf{e}$垂直，公式得证。
2. 设$t_0$是满足$\psi = 0$的最后时刻。如果在$t_0$之后的某时刻有$\psi = \pi$，就设$t_1$是第一次出现这种情形的时刻。在两者之间，$0 < \psi < \pi$，由第1部分得$L(\boldsymbol{\alpha}) \ge \int_{t_0}^{t_1} \lvert \psi' \rvert\,dt \ge \pi > r$。否则，在$(t_0, b]$上有$0 < \psi < \pi$，并且$L(\boldsymbol{\alpha}) \ge \int_{t_0}^b \psi'\,dt = \psi(b) - \psi(t_0) = r$。
3. 若$L(\boldsymbol{\alpha}) = r$，则第2部分的第二种情况成立，在$[a, t_0]$上有$\boldsymbol{\alpha} = \mathbf{p}$，并且在$(t_0, b]$上有$\mathbf{e}' = \mathbf{0}$和$\psi' \ge 0$。所以$\mathbf{e}$是常数，且$\boldsymbol{\alpha} = \cos\psi\,\mathbf{p} + \sin\psi\,\mathbf{e}$沿着经过$\mathbf{p}$和$\mathbf{e}$的大圆走，$\psi$从$0$增加到$r$。这就是到$\mathbf{q}$的短弧。对于$r = \pi$，同样的证明给出$L \ge \pi$，但向量$\mathbf{e}$不被$\mathbf{q} = -\mathbf{p}$固定，每个半大圆都是最短曲线。
:::

::: solution exr:geo-clairaut1733
1. 密切平面由$\mathbf{T}$和$\mathbf{n}$张成。如果它包含与$\mathbf{T}$正交的$\mathbf{N}$，那么$\mathbf{n} = \pm\mathbf{N}$。所以$\kappa\mathbf{n}$是法向量，且@eq:geo-split给出$\kappa_g = 0$。在单位速率下，由@prop:geo-constant-speed可知该曲线是测地线。
2. 子午方向 $\mathbf{x}_v$ 与 $\mathbf{x}_u$ 垂直。因此对于 $0 \le \theta \le \pi/2$，其与子午方向的夹角为 $\psi = \pi/2 - \theta$，且 $r\cos\theta = r\sin\psi$。
3. 这里$r = \varphi(v) = a\cos v$和$G = a^2\sin^2 v + b^2\cos^2 v$，所以$b^2 \le G \le a^2$。初始时$\theta = 0$，所以$c = a\cos v_0$。由@exr:geo-clairaut-region第1部分，$a\cos v \ge a\cos v_0$，即$\lvert v \rvert \le v_0$。这些符号不依赖$u$，且$\lvert u' \rvert = c/r^2 \le 1/(a\cos v_0)$和$v'^2 \le 1/b^2$，所以状态$(v, u', v')$留在一个紧集内。@thm:geo-existence的有限个邻域$V$覆盖区域$\lvert v \rvert \le v_0$。所以由该定理的第3部分，测地线能从它的每一点出发再延伸一段固定的时间，并且对所有$t$都有定义。由@eq:geo-turning，$v''(0) = c^2\varphi'(v_0)/(\varphi^3 G) < 0$，因为$\varphi'(v_0) = -a\sin v_0 < 0$。所以存在$t_1 > 0$，使得在$(0, t_1]$上$v' < 0$，并且$v_1 = v(t_1) < v_0$。速度关系$Gv'^2 = 1 - c^2/r^2 = 1 - \cos^2 v_0/\cos^2 v$表明，当$\lvert v \rvert < v_0$时$v' \ne 0$，所以只要$v > -v_0$，在$t_1$之后就有$v' < 0$。在区间$\lvert v \rvert \le v_1$上，且严格位于$\lvert v \rvert < v_0$内部，它给出$v'^2 \ge m^2/a^2$，其中$m^2 = 1 - \cos^2 v_0/\cos^2 v_1 > 0$。所以$v$在$t_1$之后的$a v_1/m$时间内从$v_1$降到$0$，测地线到达赤道。那里$r = a$和$\cos\theta = a\cos v_0/a = \cos v_0$，所以它以角$v_0$穿过赤道。
:::

::: solution exr:geo-gauss1827
1. 在正常邻域内，从$\mathbf{p}$出发的径向测地线是到达其各点的最短曲线，依据@thm:geo-locally-shortest。它们在长度$r$处的终点构成半径为$r$的测地圆。由@thm:geo-gauss-lemma可知，在测地极坐标下，$F = 0$成立，因此测地圆与每条径向测地线相交成直角。
2. 根据余弦定理，$CB'^2 = BC^2 + BB'^2 - 2\,BC \cdot BB'\sin\omega = BC^2 + BC^2\sin^2\omega - 2BC^2\sin^2\omega = BC^2\cos^2\omega$。因此$AC + CB' = AB - BC + BC\cos\omega = AB' - BC(1 - \cos\omega)$，它比最短线段$AB'$更短。不精确的步骤是平面三角形$BB'C$。在其表面上，各边与平面值的差异为$BB'$的高阶项，而增益$BC(1 - \cos\omega)$是$BB'$的一阶量，因为$BC = BB'/\sin\omega$在$\omega$固定时成立。
3. 高斯的$m$是函数$g = \sqrt{G}$，他的公式是@eq:geo-jacobi。他在$p = 0$处的条件是$g(0, \theta) = 0$和$g_\rho(0, \theta) = 1$，来自@eq:geo-g-taylor的证明。然后$\int_0^P k\,m\,dp = -\int_0^P m_{pp}\,dp = -(m_p(P, q) - m_p(0, q)) = 1 - m_p(P, q)$。
:::

::: solution exr:geo-bertrand1848
1. 一条径向测地线$\boldsymbol{\gamma}$满足$\kappa_g = 0$，因此在$O$处有$\boldsymbol{\gamma}'' = k_n\mathbf{N}$（由@eq:geo-split），而$k_n$只依赖于方向（由@eq:gmap-kn-second）。由 Taylor 展开，$\boldsymbol{\gamma}(s) = s\mathbf{T} + \frac{s^2}{2}k_n\mathbf{N} + \frac{s^3}{6}\boldsymbol{\gamma}'''(0) + O(s^4)$。因为始终有$\langle \boldsymbol{\gamma}'', \mathbf{T} \rangle = 0$，所以在$O$处有$\langle \boldsymbol{\gamma}''', \mathbf{T} \rangle = -\lVert \boldsymbol{\gamma}'' \rVert^2 = -k_n^2$。于是投影为$(s - k_n^2s^3/6)\mathbf{T} + \mu s^3\mathbf{b} + O(s^4)$，其中$\mathbf{b} \perp \mathbf{T}$在切平面内。其长度为$s - k_n^2s^3/6 + O(s^4)$，其极角与$\omega$相差$O(s^2)$，这使$\rho$只在$s^5$阶发生变化。
2. 长度是$\int \sqrt{\rho^2 + \rho_\omega^2 + h_\omega^2}\,d\omega$，且$\rho_\omega = O(s^3)$成立，所以在这个阶数上它等于$\int (\rho + h_\omega^2/(2s))\,d\omega$。由$\int_0^{2\pi}\cos^4\omega\,d\omega = \int_0^{2\pi}\sin^4\omega\,d\omega = 3\pi/4$和$\int_0^{2\pi}\cos^2\omega\sin^2\omega\,d\omega = \pi/4$，得到$\int k_n^2\,d\omega = \frac{3\pi}{4}(k_1^2 + k_2^2) + \frac{\pi}{2}k_1k_2$。另外，$\partial_\omega k_n = (k_2 - k_1)\sin 2\omega$和$\int (\partial_\omega k_n)^2\,d\omega = \pi(k_2 - k_1)^2$也成立。因此长度是$2\pi s - \frac{s^3}{6}\big( \frac{3\pi}{4}(k_1^2 + k_2^2) + \frac{\pi}{2}k_1k_2 \big) + \frac{\pi s^3}{8}(k_2 - k_1)^2 = 2\pi s - \frac{\pi}{3}k_1k_2\,s^3$。平方项相互抵消，只剩下乘积$k_1k_2 = K$。
3. 由$2\pi s - 2\pi\sin s = \frac{\pi}{3}s^3 - \frac{\pi}{60}s^5 + O(s^7)$，估计值是$1 - s^2/20 + O(s^4)$，其误差是$s^2/20 + O(s^4)$。
:::

::: solution exr:geo-shooting-compute
1. 对于目标$(1.5, 2.0 - 2\pi)$，牛顿法在$9$步后停止于$\mathbf{w} = (0.499762000, -5.219585790)$，误差为$6.8 \cdot 10^{-15}$。这条测地线朝管子的另一方向绕行，其长度为$4.398259$，比测试的$3.346648$更长。对于目标$(1.5 - 2\pi, 2.0)$，从该初值出发，牛顿法不收敛：经过$20$步后，误差仍为$2.10$。该初值要求一条几乎绕轴走完一圈的测地线，而在如此大的范围内，终点远离$\mathbf{w}$的线性函数，因此牛顿迭代步会跳跃。
2. 到$n = 800$这个值的距离分别为：

| $n$ | $25$ | $50$ | $100$ | $200$ | $400$ |
|---|---|---|---|---|---|
| $\mathbf{w}$的误差 | $2.35 \cdot 10^{-6}$ | $1.49 \cdot 10^{-7}$ | $9.34 \cdot 10^{-9}$ | $5.83 \cdot 10^{-10}$ | $3.43 \cdot 10^{-11}$ |

这些比值分别是$15.8$、$15.9$、$16.0$和$17.0$。龙格-库塔方法的阶数为$4$，因此终点的误差为$h^4 = n^{-4}$阶。计算出的$\mathbf{F}$的根$\mathbf{w}$也以相同阶数变化，因为$\mathbf{F}'$可逆。最后一个比值有偏差，是因为$n = 800$的值本身存在误差，该误差接近$2 \cdot 10^{-12}$。
3. 测地线的速度是$3.346648$，所以单位速度下的常数是$\varphi^2u'/\lVert \boldsymbol{\gamma}' \rVert = 1.570476$。在$401$个点处，该常数变化$2 \cdot 10^{-11}$，速度变化$3 \cdot 10^{-11}$。
:::

::: solution exr:geo-lean
在两个例子中，由`HasDerivAt.inner`和假设`h`可知，内积的导数为零。于是由`is_const_of_deriv_eq_zero`得到一个常数函数。在第一个例子中，该常数是$\lVert \mathbf{v} \rVert^2$，而`sq_eq_sq₀`取平方根。下面的证明在 Mathlib 中能编译通过。

```lean
example (v a : ℝ → EuclideanSpace ℝ (Fin 3)) (hv : ∀ t, HasDerivAt v (a t) t)
    (h : ∀ t, inner ℝ (v t) (a t) = 0) (s t : ℝ) : ‖v s‖ = ‖v t‖ := by
  have hd : ∀ x, HasDerivAt (fun t => inner ℝ (v t) (v t)) 0 x := by
    intro x
    have := (hv x).inner ℝ (hv x)
    have h' : inner ℝ (a x) (v x) = 0 := by rw [real_inner_comm]; exact h x
    simp only [h x, h', add_zero] at this
    exact this
  have hc : ∀ x y, inner ℝ (v x) (v x) = inner ℝ (v y) (v y) := by
    intro x y
    exact is_const_of_deriv_eq_zero (fun x => (hd x).differentiableAt)
      (fun x => (hd x).deriv) x y
  have h2 : ‖v s‖ ^ 2 = ‖v t‖ ^ 2 := by
    rw [← real_inner_self_eq_norm_sq, ← real_inner_self_eq_norm_sq]
    exact hc s t
  exact (sq_eq_sq₀ (norm_nonneg _) (norm_nonneg _)).1 h2

example (v w a b : ℝ → EuclideanSpace ℝ (Fin 3)) (hv : ∀ t, HasDerivAt v (a t) t)
    (hw : ∀ t, HasDerivAt w (b t) t) (h : ∀ t, inner ℝ (a t) (w t) + inner ℝ (v t) (b t) = 0)
    (s t : ℝ) : inner ℝ (v s) (w s) = inner ℝ (v t) (w t) := by
  have hd : ∀ x, HasDerivAt (fun t => inner ℝ (v t) (w t)) 0 x := by
    intro x
    have := (hv x).inner ℝ (hw x)
    rwa [add_comm, h x] at this
  exact is_const_of_deriv_eq_zero (fun x => (hd x).differentiableAt) (fun x => (hd x).deriv) s t
```
:::
