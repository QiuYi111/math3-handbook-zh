---
title: 答案与解法
---

## 自我检测

::: answer chk:varp-opening
1. 当$a = 0$时，时间为$\sqrt{2b/g}$。从静止开始的自由下落满足$b = \frac12 gT^2$，结果相同。
2. $T^2 = \frac2g\big(\frac{a^2}{b} + b\big)$。函数对$b$的导数是$\frac2g(1 - a^2/b^2)$，因此最小值出现在$b = a$，此时导线下降的角度为$45$度。时间为$2\sqrt{a/g}$。
3. 被积函数是$\sqrt{1 + 4s^2}/(\sqrt{2g}\,s)$，其积分在$s = 0$处发散。起点的珠子静止在导线水平的位置。沿导线方向没有力作用，珠子就停在那里。
:::

::: answer chk:varp-first-variation
1. $\delta S(q)[h] = \int_0^1 2q'h' \, dt = 2\int_0^1 h' \, dt = 2(h(1) - h(0)) = 0$.
2. $\delta S(q)[h] = \int_0^1 h \, dt$。对于$h = t(1 - t)$，它对每个$q$都是$\frac16 \ne 0$。
3. 被积函数是$q^2/2$的导数。因此$S(q) = \frac12(q(b)^2 - q(a)^2)$，在端点固定的变分中它不变。由公式得$\delta S(q)[h] = \int_a^b (q'h + qh') \, dt = [qh]_a^b = 0$。
:::

::: answer chk:varp-euler-lagrange
1. 方程是$(t\,q')' = 0$。因此$q' = A/t$和$q = A\log t + B$。拉格朗日量依赖于$t$。这里$q'L_v - L = \frac12 t\,q'^2 = A^2/(2t)$在$A \ne 0$时不为常数。
2. 不对。沿$y = c$有$L_v = 0$，但$L_y = -\frac{1}{2\sqrt{2g}}\,c^{-3/2} \ne 0$。这就是@pit:varp-constants。
3. 参数为$r = 1$的摆线在$\theta_1 = \pi/2$时经过这个点。由@prop:varp-brachistochrone的第2部分可知，只有它满足条件。时间为$\frac\pi2/\sqrt{9.81} = 0.501517$秒。
:::

::: answer chk:varp-hamilton
1. 运动是$x = dt/T$，作用量为$\frac12 m(d/T)^2 T = md^2/(2T)$。对于满足$h(0) = h(T) = 0$的$h$，混合项是$m\frac dT\int h' \, dt = 0$。因此$S(x + h) = S(x) + \frac m2\int h'^2 \, dt$，当$h \ne 0$时更大。
2. $x = 0$的作用量是$0$。由@eq:varp-second-variation-sine可知，曲线$\sin(\pi t/4)$的作用量是$\frac12 I = -0.383150$。曲线$\sin(\pi t/2)$有$I = \frac42(\frac{4\pi^2}{16} - 1) = 2.934802$，其作用量是$1.467401$。
3. 每条曲线在$[a, b]$上的作用量改变$-c(b - a)$。所有曲线的改变量相同，因此驻曲线不变。
:::

::: answer chk:varp-constraints
1. 这里$L = y'^2$且$K = y$。对$G$没有驻曲线，因为$K_y = 1$。因此$2y'' = -\lambda$，配合端点条件$y = \frac\lambda4 x(1 - x)$。约束条件给出$\frac{\lambda}{24} = 1$。因此$\lambda = 24$和$y = 6x(1 - x)$。
2. 对轴上方的半圆沿顺时针方向，$y_0 = 0$。在最高点$x'/\lvert v \rvert = 1$且$y = R$，因此$\lambda = R = \ell/\pi$。又有$A(\ell) = \ell^2/(2\pi)$和$A'(\ell) = \ell/\pi$。所以$\lambda = A'(\ell)$：乘子就是面积关于绳长的增长率。
3. 隐函数定理需要$\partial_u\Phi(0, 0) = \delta G(q)[h_1] \ne 0$。它然后通过$h_1$的倍数修正$q + sh$，使得约束成立。
:::

::: answer chk:varp-geodesics
1. 由$L = \frac12(r'^2 + r^2\theta'^2)$得$r'' - r\theta'^2 = 0$和$(r^2\theta')' = 0$，即$\theta'' + \frac2r r'\theta' = 0$。因此$\Gamma^r_{\theta\theta} = -r$和$\Gamma^\theta_{r\theta} = \Gamma^\theta_{\theta r} = 1/r$。其余符号都是$0$。
2. 取角度$\varphi$和高度$z$，度量为$d\varphi^2 + dz^2$。因此$\varphi'' = z'' = 0$，且$\varphi$和$z$是$t$的仿射函数。运动包括静止、圆周、竖直线和螺旋线。从$(1, 0, 0)$到$(1, 0, 1)$的测地线转过$2\pi k$，其中$k$为整数。这样的测地线有无穷多条，长度为$\sqrt{1 + 4\pi^2k^2}$。
3. 雅可比度量是$2gy(dx^2 + dy^2)$，下落时间是$(dx^2 + dy^2)/(2gy)$的长度。这两个因子互为倒数。第一个度量的测地线是自由飞行的路径，即抛物线和竖直线；第二个度量的测地线包含摆线。
:::

::: answer chk:varp-maupertuis
1. 动量是$mv$，所以$S_0 = mvd = d\sqrt{2mE}$。作用量为$S = \frac12 mv^2T = ET = md^2/(2T)$。所以$S_0 = 2ET$。
2. 从$A$到$B$的所有光滑曲线族，都以恒定速率$\sqrt{2E/m}$运行。时间等于长度除以速率，所以其他任何曲线都比线段耗时更长。
3. 当$\sin\alpha_1 > \frac34$时$\sin\alpha_2 = \frac43\sin\alpha_1$大于$1$，即$\alpha_1$大于$48.59$度。此时光线在表面发生反射。
:::

## 练习题

::: solution exr:varp-lines
这里$L_y = 0$且$L_v = y'/\sqrt{1 + y'^2}$。方程是$\frac{d}{dx}\big(y'/\sqrt{1 + y'^2}\big) = 0$。函数$w/\sqrt{1 + w^2}$在$w$上严格递增，其导数为$(1 + w^2)^{-3/2}$。所以$y'/\sqrt{1 + y'^2}$为常数当且仅当$y'$是常数$m$，即$y = mx + c$。
:::

::: solution exr:varp-oscillator-equation
$L_v = x'$和$L_x = -x$，所以方程是$x'' = -x$。第一积分是$x' \cdot x' - L = \frac12 x'^2 + \frac12 x^2$，即能量。满足$x(0) = 0$的解是$x = c\sin t$，且$x(T) = c\sin T$。如果$T$不是$\pi$的倍数，则恰有一条驻曲线，即$\sin t/\sin T$。如果$T = k\pi$且$k \ge 1$，则对每个$c$都有$x(T) = 0$，此时不存在驻曲线。
:::

::: solution exr:varp-beltrami
沿$C^2$曲线$q$，函数$L_v$和$L$关于$t$是$C^1$。由于$L$不依赖$t$，链式法则给出$\frac{d}{dt}L = L_q \cdot q' + L_v \cdot q''$。所以
$$ \frac{d}{dt}\big(q' \cdot L_v - L\big) = q'' \cdot L_v + q' \cdot \frac{d}{dt}L_v - L_q \cdot q' - L_v \cdot q'' = q' \cdot \Big(\frac{d}{dt}L_v - L_q\Big) . $$
如果$q$满足欧拉-拉格朗日方程，则右边为$0$，左边是常数的导数。

反过来，设$n = 1$，且第一积分成立。$q'$与连续函数$f = \frac{d}{dt}L_v - L_q$的乘积为$0$。因此，对每个满足$q'(t) \ne 0$的$t$，都有$f(t) = 0$。这样的点在每个子区间内都有，因而稠密，由连续性得$f = 0$。
:::

::: solution exr:varp-total-derivative
沿$C^1$曲线$q$，附加项是$\frac{d}{dt}F(q(t), t)$。因此这两个泛函满足$\tilde{S}(q) = S(q) + F(q(b), b) - F(q(a), a)$。固定端点的变分中，最后两项不变。所以在$s = 0$处$\tilde{S}(q_s)$和$S(q_s)$的导数相同，驻曲线也相同。附加项$\sum_i F_{q^i}v^i + F_t$是$C^1$，所以$\tilde{L}$是@def:varp-functional意义下的拉格朗日量。
:::

::: solution exr:varp-catenary
设$D = \sqrt{1 + y'^2}$。则$L_y = D$和$L_v = yy'/D$。由于$\frac{d}{dx}(y'/D) = y''/D^3$，方程为
$$ \frac{y'^2}{D} + \frac{y\,y''}{D^3} = D . $$
乘以$D^3$：$y'^2D^2 + y\,y'' = D^4$。由于$D^4 - y'^2D^2 = D^2(D^2 - y'^2) = D^2$，这就是$y\,y'' = 1 + y'^2$。每一步都可逆。

悬链线$y = c\cosh((x - x_0)/c)$满足$y' = \sinh((x - x_0)/c)$和$y'' = \frac1c\cosh((x - x_0)/c)$。因此$y\,y'' = \cosh^2((x - x_0)/c) = 1 + y'^2$。

现设$y$为任一解，取一点$x_1$，使$y(x_1) = y_1 > 0$且$y'(x_1) = m$。令$c = y_1/\sqrt{1 + m^2}$，并选$x_0$使$\sinh((x_1 - x_0)/c) = m$。以这些常数为参数的悬链线在$x_1$处斜率为$m$，函数值为$c\sqrt{1 + m^2} = y_1$。方程$y'' = (1 + y'^2)/y$在$y > 0$时右端光滑。由@thm:exu-picard-lindelof，初值相同的两个解在其公共区间上一致。所以$y$是这条悬链线的一段。
:::

::: solution exr:varp-half-circles
设$D = \sqrt{1 + y'^2}$和$L = D/y$。则$L_v = y'/(yD)$和$L_y = -D/y^2$。方程为
$$ \frac{y''}{yD^3} - \frac{y'^2}{y^2D} = -\frac{D}{y^2} . $$
乘以$y^2D^3$。由于$D^4 - y'^2D^2 = D^2$，它变为$y\,y'' = -(1 + y'^2)$。

在半圆$y = \sqrt{R^2 - (x - x_0)^2}$上，有$y\,y' = -(x - x_0)$；再求一次导，得$y'^2 + y\,y'' = -1$。所以，中心在轴上的半圆都是解。设$y$是满足$y(x_1) = y_1$和$y'(x_1) = m$的任一解。满足$x_0 = x_1 + y_1m$和$R = y_1\sqrt{1 + m^2}$的半圆在$x_1$处有相同的值。方程$y'' = -(1 + y'^2)/y$在$y > 0$上是光滑的，因此由@thm:exu-picard-lindelof知，$y$是这个半圆的一段弧。它不能越过端点，因为在那里$y$会是$0$。
:::

::: solution exr:varp-fundamental
假设 $f \ne 0$。由连续性可知，存在一个分量 $i$ 和一个点 $t_0$，满足 $a < t_0 < b$ 和 $f^i(t_0) \ne 0$。若需要，可改变 $f$ 的符号，使得 $f^i(t_0) = 2\mu > 0$。由连续性可知，存在 $R > 0$，使得对 $\lvert t - t_0 \rvert \le R$ 内的所有点都有 $[t_0 - R, t_0 + R] \subset (a, b)$ 和 $f^i(t) \ge \mu$。令 $\beta(t) = b_{R/2,R}(t - t_0)$，其中在 $n = 1$ 上定义了 bump 函数 @eq:pou-bump-rn。由 @lem:pou-step 知，它在 $[0, 1]$ 中光滑，且在 $\lvert t - t_0 \rvert \le R/2$ 上满足 $1$，在 $\lvert t - t_0 \rvert \ge R$ 上满足 $0$。令 $h$，其包含分量 $h^i = \beta$，其余分量均为 $0$。它是光滑的，并在 $a$ 和 $b$ 附近消失。但
$$ \int_a^b f \cdot h \, dt = \int_{t_0 - R}^{t_0 + R} f^i\beta \, dt \ge \int_{t_0 - R/2}^{t_0 + R/2} \mu \, dt = \mu R > 0 , $$
矛盾。所以$f = 0$在$(a, b)$上成立，再由连续性，在$[a, b]$上成立。
:::

::: solution exr:varp-great-circles
拉格朗日量$L = \sqrt{1 + \sin^2\theta\,\varphi'^2}$不依赖于$\varphi$。所以
$$ L_{\varphi'} = \frac{\sin^2\theta\,\varphi'}{\sqrt{1 + \sin^2\theta\,\varphi'^2}} = k $$
是常数。若$k = 0$，则$\varphi$是常数，曲线位于一条子午线上，即在通过中心的平面内。设$k \ne 0$。反射$\varphi \to -\varphi$改变$k$的符号，所以设$k > 0$。该公式给出沿曲线的$k < \sin\theta \le 1$。解出$\varphi' > 0$得
$$ \varphi' = \frac{k}{\sin\theta\sqrt{\sin^2\theta - k^2}} . $$
令$w = \cot\theta$，则$dw/d\theta = -1/\sin^2\theta$且$\sin^2\theta = 1/(1 + w^2)$。于是
$$ \frac{d\varphi}{dw} = -\frac{k\sin\theta}{\sqrt{\sin^2\theta - k^2}} = -\frac{k}{\sqrt{1 - k^2 - k^2w^2}} . $$
这是$\arccos(w/A)$对$A = \sqrt{1 - k^2}/k$的导数。所以$\varphi - \varphi_0 = \arccos(w/A)$，即$\cot\theta = A\cos(\varphi - \varphi_0)$。乘以$\sin\theta$。结合$x = \sin\theta\cos\varphi$、$y = \sin\theta\sin\varphi$和$z = \cos\theta$，得
$$ z = A(x\cos\varphi_0 + y\sin\varphi_0) , $$
过中心的平面方程。
:::

::: solution exr:varp-tautochrone
由能量守恒，参数$\theta$处的速度为$\sqrt{2g(y(\theta) - y(\theta_0))} = \sqrt{2gr(\cos\theta_0 - \cos\theta)}$。弧长微元为$r\sqrt{2(1 - \cos\theta)} \, d\theta$。所以时间是
$$ T = \sqrt{\frac rg}\int_{\theta_0}^\pi \sqrt{\frac{1 - \cos\theta}{\cos\theta_0 - \cos\theta}} \, d\theta . $$
设$w = \cos(\theta/2)$和$w_0 = \cos(\theta_0/2) \in (0, 1]$。则$1 - \cos\theta = 2\sin^2(\theta/2)$、$\cos\theta_0 - \cos\theta = 2(w_0^2 - w^2)$和$dw = -\frac12\sin(\theta/2) \, d\theta$。在$[\theta_0 + \delta, \pi]$上作代换得$2\int_0^{w_1} dw/\sqrt{w_0^2 - w^2} = 2\arcsin(w_1/w_0)$，其中$w_1 = \cos((\theta_0 + \delta)/2)$。当$\delta \to 0$时，$w_1 \to w_0$，其值趋于$\pi$。所以该广义积分收敛，且对每个$\theta_0$都有$T = \pi\sqrt{r/g}$。取$r = 1$和$g = 9.81$，这等于$1.00303$秒。惠更斯证明了摆线的这一性质，并把它用于他的摆钟。
:::

::: solution exr:varp-snell
时间是
$$ T(x) = \frac{\sqrt{x^2 + a^2}}{v_1} + \frac{\sqrt{(d - x)^2 + b^2}}{v_2} . $$
函数$\sqrt{x^2 + a^2}$的二阶导数为$a^2(x^2 + a^2)^{-3/2} > 0$，第二项也是这样。所以$T'' > 0$，且$T'$在$\mathbb{R}$上严格递增。现在
$$ T'(x) = \frac{1}{v_1}\frac{x}{\sqrt{x^2 + a^2}} - \frac{1}{v_2}\frac{d - x}{\sqrt{(d - x)^2 + b^2}} , $$
所以$T'(0) < 0 < T'(d)$。由介值定理，$T'$在$(0, d)$中有一个零点$x^*$，且只有一个。因为$x^*$左侧$T' < 0$，右侧$T' > 0$，所以$x^*$是唯一的极小值点。$T'(x^*)$中的两个分式分别是$\sin\alpha_1$和$\sin\alpha_2$，由此得@eq:varp-snell。
:::

::: solution exr:varp-short-minimum
*第1步.* 设$c_k = \cos\frac{k\pi t}{T}$和$s_k = \sin\frac{k\pi t}{T}$，其中$k \ge 1$。在$[0, T]$上连续函数的空间中，内积为$\int_0^T fg \, dt$，函数$\sqrt{2/T}\,c_k$构成一组标准正交列，$\sqrt{2/T}\,s_k$也构成一组标准正交列。由于$h(0) = h(T) = 0$，分部积分给出
$$ \frac2T\int_0^T h'c_k \, dt = \frac2T \cdot \frac{k\pi}{T}\int_0^T h\,s_k \, dt = \frac{k\pi}{T}\,b_k . $$
对$h'$应用贝塞尔不等式，对每个$N$有$\frac T2\sum_{k \le N} \frac{k^2\pi^2}{T^2}b_k^2 \le \int_0^T h'^2 \, dt$，因此对无穷和也有相应结论。

*第2步.* 把$h$先作为奇函数延拓到$[-T, T]$，再以周期$2T$延拓到$\mathbb{R}$。该延拓是连续的，因为$h(0) = h(T) = 0$。设$\varepsilon > 0$。经尺度变换，@cor:sw-trigonometric给出一个周期为$2T$的实三角多项式$P$，满足$\lvert h - P \rvert < \varepsilon$。奇部$\frac12(P(t) - P(-t))$是$s_1, \dots, s_N$的线性组合，其中$N$取某些值。它也比$\varepsilon$更接近$h$，因为$h$是奇函数。在$s_1, \dots, s_N$的所有线性组合中，正交投影$\sum_{k \le N} b_ks_k$在内积范数下最接近$h$。所以
$$ 0 \le \int_0^T h^2 \, dt - \frac T2\sum_{k \le N} b_k^2 = \int_0^T \Big( h - \sum_{k \le N} b_ks_k \Big)^2 dt \le \varepsilon^2T . $$
由于$\varepsilon$是任意的，所以$\int_0^T h^2 \, dt = \frac T2\sum_{k \ge 1} b_k^2$。

*第3步.* 两步合起来给出
$$ \int_0^T h'^2 \, dt \ge \frac T2\sum_{k \ge 1}\frac{k^2\pi^2}{T^2}b_k^2 \ge \frac{\pi^2}{T^2}\int_0^T h^2 \, dt . $$
所以对每个$T$，有$I(h) \ge (1 - T^2/\pi^2)\int_0^T h'^2 \, dt$。

设$T < \pi$。若$h \ne 0$，则$h$不是常数，因为$h(0) = 0$。所以$\int h'^2 \, dt > 0$，且$I(h) > 0$。由@eq:varp-second-variation，该运动使作用量取最小值，且没有其他曲线具有这一作用量。

设$T = \pi$。则$I(h) \ge \frac\pi2\sum_k (k^2 - 1)b_k^2 \ge 0$。若$I(h) = 0$，则对$k \ge 2$有$b_k = 0$。由第2步，$\int_0^\pi (h - b_1\sin t)^2 \, dt = 0$，所以$h = b_1\sin t$。反之，$I(c\sin t) = c^2\int_0^\pi \cos 2t \, dt = 0$。

设$T > \pi$。当$h = s_k$时，有$I(s_k) = \frac T2\big(\frac{k^2\pi^2}{T^2} - 1\big)$。它在$k = 1$时为负，在$k > T/\pi$时为正。由于$I(\eta h) = \eta^2I(h)$，可以任意接近$x$的曲线$x + \eta s_k$具有更小的作用量，而其他曲线具有更大的作用量。
:::

::: solution exr:varp-hamilton-principle
设$\gamma$为一个运动，$\gamma_s$为端点固定的变分。其场$h(t) = \partial_s\gamma_s(t)|_{s=0}$是$Q$在$\gamma(t)$处的切向量。曲线$\gamma$被开坐标图覆盖。由紧致性，存在一组切点$a = t_0 < \dots < t_k = b$，使得$\gamma([t_{i-1}, t_i])$位于某个坐标图$q_{(i)}$的定义域内。再由紧致性，当$\lvert s \rvert$足够小时，$\gamma_s([t_{i-1}, t_i])$也位于同一定义域内。在该坐标图中，在$[t_{i-1}, t_i]$上使用@thm:varp-first-variation。因为$\gamma$满足拉格朗日方程，@eq:varp-first-variation-parts中的积分等于$0$。所以
$$ \frac{d}{ds}S(\gamma_s)\Big|_{s=0} = \sum_{i=1}^k \big[ L_v \cdot h \big]_{t_{i-1}}^{t_i} , $$
其中$L_v \cdot h$在第$i$个坐标图中计算。但
$$ L_v \cdot h = \frac{d}{d\eta}L\big(\gamma(t), \gamma'(t) + \eta\,h(t), t\big)\Big|_{\eta=0} . $$
右侧仅使用向量空间$T_{\gamma(t)}Q$，因此在每张坐标图中值相同。$t_1, \dots, t_{k-1}$处的项相互抵消，且$h(a) = h(b) = 0$。导数为$0$。

反之，设$\gamma$为驻定的，设$q$是一个坐标图，其定义域包含$\gamma([c, d])$，其中$a \le c < d \le b$。设$h \colon [c, d] \to \mathbb{R}^n$光滑，并在$c$和$d$附近为零。在该坐标图中，令$[c, d]$上$\gamma_s = q + sh$，在其余地方令$\gamma_s = \gamma$。当$\lvert s \rvert$足够小时，这是一个端点固定的变分。由@thm:varp-first-variation，$\int_c^d (L_q - \frac{d}{dt}L_v) \cdot h \, dt = 0$。由@lem:varp-fundamental，$\gamma$在坐标图$q$中的$[c, d]$上满足拉格朗日方程。对$\gamma$经过的每个坐标图，每一时刻都落在这样的区间内。所以$\gamma$是一个运动。
:::

::: solution exr:varp-jacobi-metric
设$\gamma_s$是$\gamma$的端点固定的变分。由于在紧区间$[a, b]$上$U(\gamma) < E$，当$\lvert s \rvert$足够小时，曲线$\gamma_s$保持在$Q_E$中。能量条件表明$\lvert\gamma'\rvert_g^2 = 2(E - U(\gamma)) > 0$，所以$\gamma$是正则的，当$\lvert s \rvert$足够小时$\gamma_s$也是正则的。所以$A = \sqrt{2(E - U(\gamma_s))}$和$B = \lvert\gamma_s'\rvert_g$是$(s, t)$的正光滑函数，且当$s = 0$时$A = B$。曲线$\gamma_s$在$g_E$下的长度为$\int_a^b AB \, dt$。作用量为
$$ S(\gamma_s) = \int_a^b \big( \tfrac12B^2 - U(\gamma_s) \big) \, dt = \int_a^b \tfrac12(A^2 + B^2) \, dt - E(b - a) . $$
当$s = 0$时，
$$ \partial_s(AB) = B\,\partial_sA + A\,\partial_sB = A\,\partial_sA + B\,\partial_sB = \partial_s\big( \tfrac12(A^2 + B^2) \big) . $$
所以$g_E$下的长度和作用量在$s = 0$处对每个变分都有相同的导数。对所有变分，其中一个为零当且仅当另一个为零。由@thm:varp-hamilton-principle，这就是要证的结论。
:::

::: solution exr:varp-isoperimetric-circle
1. 正则闭曲线不是长度的驻定曲线。由@ex:varp-lines，驻定曲线是单向走的一段，且两端点不同。所以@prop:varp-isoperimetric适用于$L = y\,v_x$和$K = \lvert v \rvert$。方程为@eq:varp-dido，与@ex:varp-semicircle-multiplier中一样，它们给出$(x - x_0)^2 + (y - y_0)^2 = \lambda^2$。这里$\lambda \ne 0$，因为正则曲线不是一点。所以曲线在圆上运动。它正则，所以单向行进。它起止都在$P$，所以绕整圆一圈或更多圈。
2. 由@thm:arc-length-parametrization，可设曲线在$[0, 2\pi]$上速度恒定。设$P$和$P'$是曲线在时刻$0$和$\pi$的点。旋转并平移平面，使$P$和$P'$落在$x$轴上。这不改变有向面积。每一半的长度为$\ell/2$，两端都在轴上。由@prop:varp-semicircle，对每一半有$\int y\,x' \, dt \le (\ell/2)^2/(2\pi) = \ell^2/(8\pi)$。相加得$A \le \ell^2/(4\pi)$。

   若等式成立，则它对两部分都成立。每部分都是一个端点在轴上的半圆，均按顺时针方向运行，长度为$\ell/2$，因此半径为$\ell/(2\pi)$。第一个从$P$到$P'$，第二个从$P'$到$P$，所以两者的直径都是$PP'$。两者都按顺时针方向运行，因此一个在轴上方，另一个在轴下方。合起来就是一个按顺时针方向绕行一周的圆。反过来，这样的圆满足$A = \pi R^2$和$\ell = 2\pi R$，因此$\ell^2 = 4\pi A$。
:::

::: solution exr:varp-bernoulli
1. 在相邻两层之间的每个分界面上，由两层的速度，@eq:varp-snell给出$\sin\alpha/v = \sin\alpha'/v'$。由$v = \sqrt{2gy}$可知，商$\sin\alpha/\sqrt y$在所有层中相同。取极限时，我们要求光滑射线沿其满足$\sin\alpha/\sqrt y$保持不变。射线与竖直方向的夹角满足$\sin\alpha = dx/\sqrt{dx^2 + dy^2} = 1/\sqrt{1 + y'^2}$。该常数为正数。把它记为$1/\sqrt{2r}$，再平方得$y(1 + y'^2) = 2r$。
2. 当射线向下时，$y' = \sqrt{(2r - y)/y}$，因此$dx = \sqrt{y/(2r - y)} \, dy$。当$y = r(1 - \cos\theta)$时，$0 < \theta < \pi$。
$$ \sqrt{\frac{y}{2r - y}} = \sqrt{\frac{1 - \cos\theta}{1 + \cos\theta}} = \tan\frac\theta2 , \qquad dx = \tan\frac\theta2 \cdot r\sin\theta \, d\theta = 2r\sin^2\frac\theta2 \, d\theta = r(1 - \cos\theta) \, d\theta . $$
令$x = 0$取$\theta = 0$，即得$x = r(\theta - \sin\theta)$，这就是摆线。
3. 设$A$为原点，令$B = (a, b)$且$a, b > 0$，并设拱的半径为$r_0$。拱上的点位于直线$AB$上，当且仅当$x/y = a/b$成立。在@prop:varp-brachistochrone第2部分的证明中，我们看到这恰好对一个$\theta_1 \in (0, 2\pi)$成立。因此，这样的点$Q$恰好有一个，其距离为$AQ > 0$。从$A$以$\rho = AB/AQ$为比例缩放，把$Q$变为$B$。它把半径为$r_0$的拱变为从$A$出发、半径为$\rho r_0$的拱，因为两个坐标都与半径成正比。因此，缩放后的拱是命题第2部分中的摆线；由第3部分可知，它在所有图形中最快。
4. 它不能证明第3部分。折射定律是路径为驻定路径的条件，而且对光滑射线来说，它是在取极限之后才成立的，这一步需要证明。因此，这个论证只找出了唯一的候选者。摆线比任何其他图形都更快，这是一个单独的命题，由@prop:varp-brachistochrone用凸性加以证明。
:::

::: solution exr:varp-euler
1. 长度微元为$\sqrt{r^2 + r'^2} \, d\theta$，因此积分为$\int v(r)\sqrt{r^2 + r'^2} \, d\theta$。其拉格朗日量与$\theta$无关。第一积分是
$$ r'\,\frac{v\,r'}{\sqrt{r^2 + r'^2}} - v\sqrt{r^2 + r'^2} = -\frac{v\,r^2}{\sqrt{r^2 + r'^2}} . $$
所以$v\,r^2/\sqrt{r^2 + r'^2} = C$是常数。
2. 在轨道上的某一点，单位向量$\mathbf{e}_r$和$\mathbf{e}_\theta$给出切向方向$(r'\mathbf{e}_r + r\mathbf{e}_\theta)/\sqrt{r^2 + r'^2}$。该位置为$r\mathbf{e}_r$。中心到切线的距离等于$r\mathbf{e}_r$中垂直于切线的部分的长度，即$P = r \cdot r/\sqrt{r^2 + r'^2}$。因此$vP = C$：速度与中心到切线的距离成反比。对于单位质量，$vP = \lvert\mathbf{x} \times \mathbf{x}'\rvert$是角动量的长度。由@cor:nwtn-areal可知，它等于两倍的扫过面积的速率，所以欧拉的结果就是面积定律。
3. 这里 $v^2 = 2(E + u)$与$u = 1/r$。由于$r' = -u'/u^2$，我们有$r^2 + r'^2 = (u^2 + u'^2)/u^4$，第一部分变为$C^2 = v^2/(u^2 + u'^2)$。所以
$$ u'^2 + u^2 = \frac{2(E + u)}{C^2} . $$
导数为$2u'(u'' + u - 1/C^2) = 0$。满足$u' = 0$的点是孤立的，因此由连续性可知$u'' + u = 1/C^2$处处成立。解为$u = \frac{1}{C^2}(1 + e\cos(\theta - \theta_0))$，其中$e > 0$，即
$$ r = \frac{C^2}{1 + e\cos(\theta - \theta_0)} . $$
这些就是@thm:nwtn-kepler-orbit中满足$p = C^2 = \lvert\mathbf{M}\rvert^2$的二次曲线。
4. 这个原理要求速度只依赖于位置，正如能量定律所给出的那样。有阻力$-kv$且没有其他力时，$v\,dv/ds = -kv$。因此$v = v_0 - ks$，其中$s$是物体已经走过的路径长度。一点处的速度取决于到达该点的路径。于是$\int v \, ds$不是某个只依赖于位置和方向的函数的积分，能量也不守恒。@thm:varp-maupertuis不适用。
:::

::: solution exr:varp-compute
1. 对于单摆，$U = -\cos q$，因此$U' = \sin q$、$U'' = \cos q$。该调用为`DiscretePath(math.Sin, math.Cos, 0, 1, 2, n)`。它没有负的主元，其值为

   | $n$ | $q(1)$ | $v_h$ |
   | --- | --- | --- |
   | $20$ | $0.844864$ | $0.995157$ |
   | $200$ | $0.844489$ | $0.996138$ |

2. 设$F(v)$为`Shoot(math.Sin, 0, v, 2, 2000)`减去$1$。在$0.5$和$1.9$之间二分，得$v = 0.996148$，运动满足$q(1) = 0.844485$。$q(1)$的误差为$3.8 \cdot 10^{-4}$和$3.8 \cdot 10^{-6}$，$v_h$的误差为$9.9 \cdot 10^{-4}$和$9.9 \cdot 10^{-6}$。当$n$增大$10$时，两者都减小约$100$，正如阶为$h^2$的误差那样。
3. 设$q$为一个运动，$\eta \ne 0$为一个满足$\eta(0) = \eta(2) = 0$的$C^1$函数。由于$U'' = \cos q \le 1$，由泰勒定理得$U(q + \eta) \le U(q) + U'(q)\eta + \frac12\eta^2$。项$\int (q'\eta' - U'(q)\eta) \, dt$等于$0$，因为$q$是一个运动。因此
$$ S(q + \eta) - S(q) \ge \tfrac12\int_0^2 (\eta'^2 - \eta^2) \, dt > 0 $$
由@prop:varp-short-minimum的第1部分可知，当$2 < \pi$时可推出这个结论。因此，该运动是唯一使作用量最小的曲线；在给定端点的情况下，运动也只有一个。
:::

::: solution exr:varp-lean-stationary
实函数在局部极小点处的导数为$0$，而`hmin.hasDerivAt_eq_zero`对`HasDerivAt`的情形陈述了这一点。

```lean
example {E : Type*} [AddCommGroup E] [Module ℝ E]
    (S : E → ℝ) (q h : E) (d : ℝ)
    (hmin : IsLocalMin (fun s : ℝ => S (q + s • h)) 0)
    (hd : HasDerivAt (fun s : ℝ => S (q + s • h)) d 0) :
    d = 0 :=
  hmin.hasDerivAt_eq_zero hd
```
:::
