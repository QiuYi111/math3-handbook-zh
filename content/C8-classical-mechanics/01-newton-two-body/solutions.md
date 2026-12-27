---
title: 答案与解法
---

## 自我检测

::: answer chk:nwtn-opening
1. 都不是。映射$(t, \mathbf{x}) \mapsto (2t, \mathbf{x})$把每个时间间隔加倍。映射$(t, \mathbf{x}) \mapsto (t, \mathbf{x} + (t^2, 0, 0))$保持时间间隔以及同时事件之间的距离，但它不是仿射的，因此不具有形式@eq:nwtn-galilean。
2. 仅当$\mathbf{u} = \mathbf{0}$时成立。先平移再匀速运动得到$(t + 1, \mathbf{x} + \mathbf{u}(t + 1))$。另一种顺序得到$(t + 1, \mathbf{x} + \mathbf{u}t)$。
3. 不。由@ex:nwtn-inertia可知，单个质点所受的力在每个惯性系中都是$\mathbf{0}$。力$-\mathbf{x}$需要原点处有第二个物体，此时单质点系统不封闭。
:::

::: answer chk:nwtn-energy
1. $\mathbf{X} = (1 \cdot (0, 0, 0) + 3 \cdot (4, 0, 0))/4 = (3, 0, 0)$.
2. $U = x^2/2 + 2y^2$，因为$-\nabla U = (-x, -4y, 0)$。能量是$E = \frac12 \cdot 1 + U(1, 0, 0) = 1$。
3. 不对。场$(P, Q) = (-y, x)$有$\partial Q/\partial x - \partial P/\partial y = 2 \ne 0$，因此它不是梯度场。在圆上，速度$s(-y, x, 0)$的速率为$s > 0$，所以$T' = \mathbf{F} \cdot \mathbf{x}' = s(x^2 + y^2) = s > 0$。动能不断增大，每转一圈增加$2\pi$，由@eq:nwtn-work给出。
:::

::: answer chk:nwtn-one-degree
1. 能量为$E > 0$的运动在$\pm\sqrt{E}$处折返，而@eq:nwtn-period给出$T = \sqrt4 \int_{-\sqrt E}^{\sqrt E} dx/\sqrt{E - x^2} = 2\pi$，对所有振幅都成立。
2. 它在$x^4/4 = 1/4$处折返，位置为$x = \pm 1$，此时$U'(\pm1) = \pm1 \ne 0$。由@eq:nwtn-period和对称性，$T = \sqrt2 \cdot 2 \int_0^1 dx/\sqrt{(1 - x^4)/4} = 4\sqrt2 \int_0^1 dx/\sqrt{1 - x^4} = 7.416299$。@exr:nwtn-quartic以闭式求出这个值。
3. $K(k) \to \infty$，由@exr:nwtn-pendulum-elliptic可知。因此，接近分界线的摆动耗时越来越长。在分界线上，单摆永远到不了竖直位置：该位置是平衡点，由@thm:exu-picard-lindelof可知，没有其他解能在有限时间内到达它。
:::

::: answer chk:nwtn-central
1. $\mathbf{M} = (2, 0, 0) \times (0, 0.5, 0.5) = (0, -1, 1)$。运动位于平面$-y + z = 0$内，即$y = z$，这是因为@prop:nwtn-central-planar。
2. 面积是$\pi ab = 8.995992$，扫过速率为$M/(2m) = 0.6$，因此时间是$14.99332$，周期为$T$。
3. $U_{\mathrm{eff}} = -1/r + 1/(2r^2)$具有$U_{\mathrm{eff}}' = 1/r^2 - 1/r^3$，它在$r = 1$处为零。该处的圆轨道具有$E = U_{\mathrm{eff}}(1) = -1/2$。
:::

::: answer chk:nwtn-two-body
1. $\mu = 1/2$。由@eq:nwtn-bodies得$\mathbf{x}_1 = \mathbf{x}/2$和$\mathbf{x}_2 = -\mathbf{x}/2$。
2. 轻质物体位于$-\frac34\mathbf{x}$，且满足$\lvert\mathbf{x}\rvert \le r_{\max} = 18/7$。因此它的最大距离是$\frac34 \cdot \frac{18}{7} = 27/14 = 1.928571$。
3. 由$\mu = 1/2$和$U' = 1/r^2$，@eq:nwtn-relative给出$\mathbf{x}'' = -2\mathbf{x}/\lvert\mathbf{x}\rvert^3$。对于$m_1 = 2$，$\mu = 2/3$，且$\mathbf{x}'' = -\frac32 \mathbf{x}/\lvert\mathbf{x}\rvert^3$。
:::

::: answer chk:nwtn-kepler
1. $p = 1$、$e = \sqrt{1 - 1} = 0$、$a = 1/(2 \cdot 0.5) = 1$和$T = 2\pi$。轨道是单位圆。
2. $r_{\min} = a(1 - e) = 0.1a = 0.5$，所以 $a = 5$，$r_{\max} = a(1 + e) = 9.5$ 和 $T = 2\pi \cdot 5^{3/2} = 70.248$。
3. 圆有$a = 2$和$T = 2\pi \cdot 2^{3/2} = 17.772$。另一个轨道有$E = 0.845 - 1 = -0.155$，所以$a = 1/0.31 = 3.2258$和$T = 36.403$。第二个周期更长，因为$T$随$a$增长。
:::

::: answer chk:nwtn-runge-lenz
1. $\mathbf{M} = (0, 0, 1)$和$\mathbf{x}' \times \mathbf{M} = (0, 1, 0) \times (0, 0, 1) = (1, 0, 0)$，所以$\mathbf{A} = \mathbf{0}$。由@cor:nwtn-orbit-from-a可知，轨道是圆$r = p = 1$。
2. $\mathbf{M} = (0, 0, 1.6)$和$\mathbf{x}' \times \mathbf{M} = (2.56, 0, 0)$，所以$\mathbf{A} = (1.56, 0, 0)$和$e = 1.56$，是一条双曲线。
3. 不对。运动 $\mathbf{x} = (\alpha\cos\omega t, \beta\sin\omega t, 0)$ 与 $\omega = \sqrt2$ 解决了 $\mathbf{x}'' = -2\mathbf{x}$，且 $\mathbf{M} = \alpha\beta\omega\mathbf{e}_3$。然后 $\mathbf{x}' \times \mathbf{M} = \alpha\beta\omega^2(\beta\cos\omega t, \alpha\sin\omega t, 0)$。在 $t = 0$ 时，向量是 $(\alpha\beta^2\omega^2 - k, 0, 0)$，在 $\omega t = \pi/2$ 时是 $(0, \alpha^2\beta\omega^2 - k, 0)$。两者仅当 $\alpha = \beta$ 时才为零。因此对于 $\alpha \ne \beta$，没有任何 $k$ 能使其保持不变。
:::

::: answer chk:nwtn-kepler-equation
1. $u = \pi$，因为$\pi - e\sin\pi = \pi$，且解由@prop:nwtn-kepler-unique唯一确定。该点是$(-a(1 + e), 0)$，即最远点，此处$r = a(1 + e)$。
2. 由@prop:nwtn-kepler-unique和@ex:nwtn-kepler-quarter的对称性，得$u(-\pi/2) = -1.975289$和$u(5\pi/2) = 2\pi + 1.975289 = 8.258475$。
3. 在$t_0 + T/2$处，$\ell = nT/2 = \pi$。由第1部分，$u = \pi$，即最远点。
:::

## 练习题

::: solution exr:nwtn-center-of-mass
总质量是$6$。因此$\mathbf{X}(0) = (1 \cdot (0, 0, 0) + 2 \cdot (3, 0, 0) + 3 \cdot (0, 2, 0))/6 = (1, 1, 0)$和$\mathbf{P} = (1, 0, 0) + (0, 2, 0) + (0, 0, 3) = (1, 2, 3)$。在封闭系统中，内力成对出现，所以@prop:nwtn-momentum给出
$$ \mathbf{X}(t) = (1, 1, 0) + \frac{t}{6}(1, 2, 3) = \Bigl(1 + \frac{t}{6}, \ 1 + \frac{t}{3}, \ \frac{t}{2}\Bigr) . $$
:::

::: solution exr:nwtn-escape-speed
由@ex:nwtn-escape，得$v_{\mathrm{esc}} = \sqrt{2k/(mr)} = \sqrt{1/2} = 0.707107$。初速度为$1$的运动具有$E = \frac12 - \frac14 = \frac14 > 0$，因此其轨道是双曲线，且$r \to \infty$。随后$\frac12 v^2 = E + 1/r \to E$，故速度趋于$v_\infty = \sqrt{2E} = 0.707107$。一般地，$v_\infty^2 = v^2 - v_{\mathrm{esc}}^2$。
:::

::: solution exr:nwtn-circular-energy
由@ex:nwtn-circular、$k/r_0^2 = M^2/(mr_0^3)$和$v = M/(mr_0)$得。因此$mv^2 = M^2/(mr_0^2) = k/r_0$，动能为$\frac12 mv^2 = k/(2r_0)$。接着$E = k/(2r_0) - k/r_0 = -k/(2r_0) = U/2$，动能为$E - U = -E$。
:::

::: solution exr:nwtn-equal-masses
由@eq:nwtn-relative-gravity，$\mathbf{x} = \mathbf{x}_1 - \mathbf{x}_2$按$\mathbf{x}'' = -2Gm\,\mathbf{x}/\lvert\mathbf{x}\rvert^3$运动。取$\mathbf{X} = \mathbf{0}$，@eq:nwtn-bodies给出$\mathbf{x}_1 = \mathbf{x}/2$和$\mathbf{x}_2 = -\mathbf{x}/2$，因此$\mathbf{x}$沿半径为$2R$的圆运动。由@prop:nwtn-third-law，取$a = 2R$和$m_1 + m_2 = 2m$，
$$ T = 2\pi\sqrt{\frac{(2R)^3}{2Gm}} = 4\pi\sqrt{\frac{R^3}{Gm}} . $$
:::

::: solution exr:nwtn-central-planar
这个场定义在$\mathbb{R}^3 \setminus \{\mathbf{0}\}$上，因此$\mathbf{x}(t) \ne \mathbf{0}$，且$r = \lvert\mathbf{x}\rvert$是$C^1$的$r' = \mathbf{x} \cdot \mathbf{x}'/r$函数。由（A1，@exr:double-cross），$\mathbf{x} \times (\mathbf{x} \times \mathbf{x}') = (\mathbf{x} \cdot \mathbf{x}')\mathbf{x} - r^2\mathbf{x}'$。左边是$\mathbf{0}$，因为$\mathbf{x} \times \mathbf{x}' = \mathbf{M}/m = \mathbf{0}$。所以$\mathbf{x}' = (\mathbf{x} \cdot \mathbf{x}')\mathbf{x}/r^2$。令$\mathbf{w} = \mathbf{x}/r$。则
$$ \mathbf{w}' = \frac{\mathbf{x}'}{r} - \frac{(\mathbf{x} \cdot \mathbf{x}')\mathbf{x}}{r^3} = \mathbf{0} . $$
所以$\mathbf{w}$是一个常数单位向量，而$\mathbf{x}(t) = r(t)\mathbf{w}$位于过$\mathbf{0}$且方向为$\mathbf{w}$的直线上。
:::

::: solution exr:nwtn-third-law
设$M > 0$和$E < 0$。轨道是椭圆$r = p/(1 + e\cos(\theta - \theta_0))$，由@eq:nwtn-m-polar，角度增大。状态$(\mathbf{x}, \mathbf{x}')$是$\theta$的函数，因为$r = r(\theta)$和$\theta' = M/(mr^2)$。所以每当$\theta$增加$2\pi$，运动恰好重复；在一个周期$T$内，线段扫过整个椭圆一次。由@cor:nwtn-areal，$\pi ab = MT/(2m)$。由$b = \sqrt{ap}$和$M = \sqrt{mkp}$，以及@eq:nwtn-p-e，
$$ T = \frac{2\pi m a\sqrt{ap}}{\sqrt{mkp}} = 2\pi\sqrt{\frac{ma^3}{k}} . $$
:::

::: solution exr:nwtn-hyperbola
这里$m = k = 1$，$E = 1.28 - 1 = 0.28$，$M = 1.6$，$p = 2.56$，且$e = \sqrt{1 + 2 \cdot 0.28 \cdot 2.56} = \sqrt{2.4336} = 1.56$。远处$\frac12 v^2 \to E$，因此$v_\infty = \sqrt{0.56} = 0.748331$，碰撞参数是$M/v_\infty = 2.138090$。

轨道是$r = 2.56/(1 + 1.56\cos\theta)$，其中$\lvert\theta\rvert < \theta_\infty$，$\cos\theta_\infty = -1/1.56$，因此$\theta_\infty = 2.266630$。当$r \to \infty$时，加速度在@eq:nwtn-polar-velocity中的分量$r\theta' = M/(mr)$趋于$0$，因此加速度沿$\pm\mathbf{e}_r$方向。该点沿$-\mathbf{e}_r(-\theta_\infty) = \mathbf{e}_r(\pi - \theta_\infty)$方向进入，沿$\mathbf{e}_r(\theta_\infty)$方向离开。两者之间的夹角是$\chi = 2\theta_\infty - \pi$，因此$\sin(\chi/2) = -\cos\theta_\infty = 1/e$。这里$\chi = 1.391668$，或$79.7367°$。
:::

::: solution exr:nwtn-virial
设$T = \frac12 m\lvert\mathbf{x}'\rvert^2$为动能。则
$$ (m\,\mathbf{x} \cdot \mathbf{x}')' = m\lvert\mathbf{x}'\rvert^2 + \mathbf{x} \cdot m\mathbf{x}'' = 2T - k\frac{\mathbf{x} \cdot \mathbf{x}}{\lvert\mathbf{x}\rvert^3} = 2T + U . $$
左边是周期函数的导数，因此其在一个周期内的平均值为 $0$。故得 $2\langle T \rangle + \langle U \rangle = 0$。结合 $\langle T \rangle + \langle U \rangle = E$，可得 $\langle U \rangle = 2E$ 和 $\langle T \rangle = -E$。对于运行轨道，有 $\langle U \rangle = -0.56$ 和 $\langle T \rangle = 0.28$。
:::

::: solution exr:nwtn-galilean-dimension
先应用$g' = g(s', \mathbf{u}', \mathbf{b}', R')$，再应用$g = g(s, \mathbf{u}, \mathbf{b}, R)$：
$$ g(g'(t, \mathbf{x})) = (t + s + s', \ RR'\mathbf{x} + (R\mathbf{u}' + \mathbf{u})t + R\mathbf{b}' + \mathbf{u}s' + \mathbf{b}) . $$
所以该乘积的参数是$(s + s', \mathbf{u} + R\mathbf{u}', \mathbf{b} + R\mathbf{b}' + \mathbf{u}s', RR')$。@prop:nwtn-galilean-structure的证明中的逆是$(t - s, R^{\mathsf T}\mathbf{x} - R^{\mathsf T}\mathbf{u}t + R^{\mathsf T}(\mathbf{u}s - \mathbf{b}))$，其参数为$(-s, -R^{\mathsf T}\mathbf{u}, R^{\mathsf T}(\mathbf{u}s - \mathbf{b}), R^{\mathsf T})$。

由@prop:nwtn-galilean-structure，从$\mathbb{R} \times \mathbb{R}^3 \times \mathbb{R}^3 \times O(3)$到群的参数映射是双射。由（G4，@prop:sie-orthogonal-group）取$n = 3$，$O(3)$是$3$维流形。因此，群带上传递过来的结构，是$1 + 3 + 3 + 3 = 10$维流形。上述公式是参数分量的多项式，所以乘法和逆运算都是光滑的。
:::

::: solution exr:nwtn-quartic
运动在$\pm1$处转向；由@eq:nwtn-period，利用对称性得$T = 4\sqrt2\int_0^1 dx/\sqrt{1 - x^4}$，如@chk:nwtn-one-degree所示。记$1 - x^4 = (1 - x^2)(1 + x^2)$，令$x = \cos\varphi$，$0 \le \varphi \le \pi/2$。则$dx = -\sin\varphi \, d\varphi$和$\sqrt{1 - x^2} = \sin\varphi$，所以
$$ \int_0^1 \frac{dx}{\sqrt{1 - x^4}} = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{1 + \cos^2\varphi}} = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{2 - \sin^2\varphi}} = \frac{1}{\sqrt2} K\Bigl(\frac{1}{\sqrt2}\Bigr) . $$
所以$T = 4K(1/\sqrt2)$。由于$\sin(\pi/4) = 1/\sqrt2$，这是@prop:nwtn-pendulum-period的$T(\pi/2) = 7.416299$。
:::

::: solution exr:nwtn-runge-lenz
设 $r = \lvert\mathbf{x}\rvert$，故 $r' = \mathbf{x} \cdot \mathbf{x}'/r$。由 @prop:nwtn-central-planar知，$\mathbf{M}$为常数，因此 $(\mathbf{x}' \times \mathbf{M})' = \mathbf{x}'' \times \mathbf{M}$。结合 $\mathbf{x}'' = -k\mathbf{x}/(mr^3)$与（A1，@exr:double-cross），
$$ \mathbf{x}'' \times \mathbf{M} = -\frac{k}{r^3}\,\mathbf{x} \times (\mathbf{x} \times \mathbf{x}') = -\frac{k}{r^3}\bigl((\mathbf{x} \cdot \mathbf{x}')\mathbf{x} - r^2\mathbf{x}'\bigr) = \frac{k\,\mathbf{x}'}{r} - \frac{k(\mathbf{x} \cdot \mathbf{x}')\mathbf{x}}{r^3} . $$
也
$$ \Bigl(k\frac{\mathbf{x}}{r}\Bigr)' = \frac{k\,\mathbf{x}'}{r} - \frac{k\,r'\mathbf{x}}{r^2} = \frac{k\,\mathbf{x}'}{r} - \frac{k(\mathbf{x} \cdot \mathbf{x}')\mathbf{x}}{r^3} . $$
两个导数一致，所以 $\mathbf{A}' = \mathbf{0}$。
:::

::: solution exr:nwtn-pendulum-elliptic
对每个$\varphi \in (0, \pi/2]$，@eq:nwtn-k的被积函数在$k$上严格递增，且在$k > 0$时大于$1$。因此$K$递增，且对$0 < k < 1$有$K(k) > \pi/2$。由于$\sin(A/2)$在$(0, \pi)$上递增，$T$递增，且$T(A) > 4 \cdot \pi/2 = 2\pi$。

设 $k' = \sqrt{1 - k^2}$。则 $1 - k^2\sin^2\varphi = \cos^2\varphi + k'^2\sin^2\varphi \le (\cos\varphi + k'\sin\varphi)^2$ 在 $[0, \pi/2]$ 上成立。因此，对每个 $\delta \in (0, \pi/2)$，
$$ K(k) \ge \int_0^{\pi/2 - \delta} \frac{d\varphi}{\cos\varphi + k'\sin\varphi} \to \int_0^{\pi/2 - \delta} \frac{d\varphi}{\cos\varphi} \quad (k \to 1) . $$
右边在$\pi/2 - \delta$处等于$\log(\sec\varphi + \tan\varphi)$；当$\delta$很小时，它可以任意大。因此当$k \to 1$时$K(k) \to \infty$，且当$A \to \pi$时$T(A) \to \infty$。

对于$0 \le s \le \frac12$，泰勒公式给出$(1 - s)^{-1/2} = 1 + s/2 + R(s)$，其中$0 \le R(s) \le \frac38 (\frac12)^{-5/2} s^2 \le 3s^2$。利用$s = k^2\sin^2\varphi$和$\int_0^{\pi/2}\sin^2\varphi \, d\varphi = \pi/4$，
$$ K(k) = \frac{\pi}{2}\Bigl(1 + \frac{k^2}{4}\Bigr) + O(k^4) . $$
因为$k^2 = \sin^2(A/2) = A^2/4 + O(A^4)$，$T(A) = 4K = 2\pi(1 + A^2/16) + O(A^4)$。
:::

::: solution exr:nwtn-rosette
这里$U(1/u) = -ku + cu^2$，所以$\frac{d}{du}U(1/u) = -k + 2cu$，而@eq:nwtn-binet-general给出$\ddot u + u = mk/M^2 - 2mcu/M^2$，即$\ddot u + \gamma^2 u = mk/M^2$，其中$\gamma > 0$。其解为
$$ u = \frac{mk}{M^2\gamma^2} + C\cos\bigl(\gamma(\theta - \theta_0)\bigr) , \qquad C \ge 0 . $$
当$C > 0$时，对整数$j$，$u$在$\theta = \theta_0 + 2\pi j/\gamma$处最大，$r$在该处最小。因此从一个近心点到下一个近心点，角度增加$2\pi/\gamma$，每个周期近心点转过$2\pi/\gamma - 2\pi$。

在@fig:nwtn-rosette中，有$m = k = 1$、$c = -0.05$和$M = 1.2$。所以有$\gamma^2 = 1 - 0.1/1.44 = 67/72$和$mk/(M^2\gamma^2) = 1/1.34 = 50/67$。起点有$u = 1$和$\dot u = -(m/M)r' = 0$，因此有$\theta_0 = 0$和$C = 17/67$。最小的$u$是$33/67$，所以有$r_{\max} = 67/33 = 2.030303$。转角是$2\pi\sqrt{72/67} - 2\pi = 0.230229$。由于$72 \cdot 67 = 4824$严格位于$69^2$和$70^2$之间，故$\sqrt{72/67} = \sqrt{4824}/67$是无理数。
:::

::: solution exr:nwtn-kepler-contraction
由中值定理，$\lvert\sin u - \sin v\rvert \le \lvert u - v\rvert$，所以$\lvert\varphi(u) - \varphi(v)\rvert \le e\lvert u - v\rvert$。然后$\lvert u_{j+1} - u_j\rvert \le e^j\lvert u_1 - u_0\rvert$，且对$i < j$，
$$ \lvert u_j - u_i\rvert \le \frac{e^i}{1 - e}\lvert u_1 - u_0\rvert . $$
所以$(u_j)$是柯西列，其极限为$L$。由连续性，$\varphi(L) = L$，即$L - e\sin L = \ell$，且由@prop:nwtn-kepler-unique得$L = u^*$。另外$\lvert u_j - u^*\rvert = \lvert\varphi(u_{j-1}) - \varphi(u^*)\rvert \le e^j\lvert u_0 - u^*\rvert$。当$u_0 = \ell$时，有$\lvert\ell - u^*\rvert = e\lvert\sin u^*\rvert \le e$，因此$\lvert u_j - u^*\rvert \le e^{j+1}$。

对于$e = 0.44$，$0.44^{j+1} \le 10^{-12}$需要$j + 1 \ge 12/\log_{10}(1/0.44) = 33.66$，所以取$j = 33$步。在@ex:nwtn-kepler-quarter处，经过$15$步后误差低于$10^{-12}$，因为在根附近因子为$e\lvert\cos u^*\rvert = 0.173$。
:::

::: solution exr:nwtn-bertrand
1. 设 $M > 0$。由 @prop:nwtn-effective-potential知，当 $r$从 $r_{\min}$增长到 $r_{\max}$时，$d\theta/dr = \theta'/r' = (M/r^2)/\sqrt{2(E - U_{\mathrm{eff}}(r))}$。令 $x = M/r$，则 $dx = -M\,dr/r^2$且 $U_{\mathrm{eff}}(M/x) = W(x)$。从最近点到最远点的角度为 $\int_{x_1}^{x_2} dx/\sqrt{2(E - W(x))}$，由时间上的对称性，返回时经过的角度相同。

2. 半径为$r$的圆在$x_0 = M/r$处有$W'(x_0) = 0$。现在$W'(x) = x - (M/x^2)U'(M/x)$，所以$x_0^3 = MU'(r)$且$U'(r) > 0$。接着$W''(x) = 1 + (2M/x^3)U' + (M^2/x^4)U''$。由于$M/x_0^3 = 1/U'(r)$和$M^2/x_0^4 = r/U'(r)$，
$$ W''(x_0) = \frac{3U'(r) + rU''(r)}{U'(r)} . $$
由@eq:nwtn-period及质量$1$，$\Phi$是运动$y'' = -W'(y)$的周期，其能量为$E$。对于$W''(x_0) > 0$和$E \to W(x_0)$，取$u = \pm\sqrt{2(W - W(x_0))}$并带有$x - x_0$的符号。这是关于$x_0$的一个光滑坐标，其中$du/dx = \sqrt{W''(x_0)}$位于$x_0$。由$u = \sqrt{2(E - W(x_0))}\sin\varphi$得$\Phi = 2\int_{-\pi/2}^{\pi/2} (dx/du)\,d\varphi \to 2\pi/\sqrt{W''(x_0)} = \Phi_c$。

3. 第二部分在每一个$r > 0$处都需要用到，因此我们首先证明，在每一个半径上都存在一个稳定的圆，其满足$W''(x_0) > 0$。取给定的一个有界轨道，它具有$M > 0$且不是圆。它是闭合的，所以它在$x_1 < x_2$与$W < E$之间有界。因此$W$在$[x_1, x_2]$上的最小值$W_0$在内部一点$x_0$处取得，且$W'(x_0) = 0$。假设$W''(x_0) = 0$。由泰勒公式，在$x_0$附近有$W(x) - W_0 \le C|x - x_0|^3$。取$E'$略高于$W_0$，并取$\delta = ((E' - W_0)/C)^{1/3}$。令$(x_1', x_2')$为包含$x_0$的区间，在其中$W < E'$成立，因此该区间包含$(x_0 - \delta, x_0 + \delta)$。如果$W' = 0$在端点处成立，那么在此区间内能量为$E'$的轨道是有界的，它趋向于一个圆，且不闭合。因此$W' \ne 0$在两个端点处都成立，第一部分给出$\Phi \ge 4\delta/\sqrt{2(E' - W_0)}$。当$E' \to W_0$时，它趋于$\infty$，但$\Phi$是常数。所以$W''(x_0) > 0$。

现在设$G$为所有满足$U'(r) > 0$和$3U'(r) + rU''(r) > 0$的$r > 0$组成的集合。由$M^2 = r^3U'(r)$可知，这些是稳定圆的半径，因此$G$是开集，且包含$M/x_0$。由第二部分，$\Phi_c = \Phi$在$G$上成立。设$\Phi = 2\pi c$，其中$c > 0$为常数。则$U'/(3U' + rU'') = c^2$在$G$上成立，所以$rU''/U' = \alpha - 1$满足$\alpha = 1/c^2 - 2 > -2$。设$I$为包含$M/x_0$的$G$的区间。在$I$上，$(\log U')' = (\alpha - 1)/r$且$U' = Cr^{\alpha - 1}$，其中$C > 0$。假设$I$有一个端点$r_2$，满足$0 < r_2 < \infty$。由连续性，在$r_2$处有$U'(r_2) = Cr_2^{\alpha - 1} > 0$且$3U' + rU'' = (\alpha + 2)U' > 0$。于是$r_2 \in G$，这对$I$的端点是不可能的。所以$I$是整个半直线$r > 0$。当$\alpha \ne 0$时，有$U = ar^\alpha$，其中$a = C/\alpha$为常数，至多相差一个常数。当$\alpha = 0$时，有$U = C\log r$，至多相差一个常数。在两种情况下都有$U'/(3U' + rU'') = 1/(\alpha + 2)$。

4. 设 $\alpha > 0$，所以 $a > 0$ 和 $W(x) = x^2/2 + aM^\alpha x^{-\alpha}$。因 $E \to \infty$，故 $x_2 \to \infty$ 与 $x_1 \to 0$。令 $x = x_2 y$。则 $2(E - W) = x_2^2\bigl((1 - y^2) - \varepsilon(y^{-\alpha} - 1)\bigr)$ 与 $\varepsilon = 2aM^\alpha x_2^{-\alpha - 2} \to 0$。令 $g(y) = (1 - y^2) - \varepsilon(y^{-\alpha} - 1)$，所以 $\Phi = 2\int_{y_1}^1 dy/\sqrt{g(y)}$ 与 $y_1 = x_1/x_2$。此处 $g$ 是凹函数，且 $g(y_1) = g(1) = 0$。固定 $\delta \in (0, 1)$。当 $\varepsilon$ 足够小时，有 $g(\delta) > 0$，因此 $y_1 < \delta$ 与 $g(y) \ge g(\delta)(y - y_1)/(\delta - y_1)$ 在 $[y_1, \delta]$ 上成立。于是 $\int_{y_1}^\delta dy/\sqrt{g} \le 2\delta/\sqrt{g(\delta)}$，且其趋于 $2\delta/\sqrt{1 - \delta^2}$。在 $[\delta, 1]$ 上，商式 $(y^{-\alpha} - 1)/(1 - y)$ 有界。因此 $g(y)/(1 - y^2) \to 1$ 在此区间上一致成立，且 $\int_\delta^1 dy/\sqrt{g} \to \int_\delta^1 dy/\sqrt{1 - y^2}$。现在令 $\delta \to 0$。则 $\Phi \to 2\int_0^1 dy/\sqrt{1 - y^2} = \pi$。

设$-2 < \alpha < 0$和$\beta = -\alpha$，则$U = -br^{-\beta}$，其中$b > 0$且$W(x) = x^2/2 - bM^{-\beta}x^\beta$。有界轨道满足$\min W < E < 0$。当$E \to 0$从下方趋近时，$x_1 \to 0$且$x_2^{2 - \beta} \to 2bM^{-\beta}$。令$x = x_2 y$，则$2(E - W) = x_2^2 g(y)$，其中$g(y) = \eta y^\beta - y^2 - (\eta - 1)$且$\eta = 2bM^{-\beta}x_2^{\beta - 2} \to 1$。在$z = y^\beta$中，$G(z) = \eta z - z^{2/\beta} - (\eta - 1)$是凹的，因为$2/\beta > 1$。它在$z_1 = y_1^\beta$和$1$处为零。固定$\delta \in (0, 1)$。如上所述，当$\eta$接近$1$时，$z_1 < \delta$且$G(z) \ge G(\delta)(z - z_1)/\delta$在$[z_1, \delta]$上成立。令$\gamma = 1/\beta - 1 > -1/2$，则$dy = z^\gamma dz/\beta$。于是$\int dy/\sqrt{g}$中满足$z \in [z_1, \delta]$的部分至多为$\beta^{-1}\sqrt{\delta/G(\delta)}\int_{z_1}^\delta z^\gamma(z - z_1)^{-1/2}\,dz \le C_\beta\,\delta^{1/\beta}/\sqrt{G(\delta)}$。这里$G(\delta) \to \delta - \delta^{2/\beta}$，且$1/\beta > 1/2$，所以这个上界当$\delta \to 0$时趋于$0$。常数$C_\beta$与$z_1$无关，因为当$\gamma \ge 0$时$z^\gamma \le \delta^\gamma$成立，当$\gamma < 0$时$z^\gamma \le (z - z_1)^\gamma$成立。当$y \ge \delta^{1/\beta}$时，$g(y)/(1 - y) \to (y^\beta - y^2)/(1 - y)$一致成立。该极限为正，在$y = 1$处的值为$2 - \beta$。因此，如同$\alpha > 0$的情况，$\Phi$趋于极限的积分。令$s = y^{(2 - \beta)/2}$。则
$$ \Phi \to 2\int_0^1 \frac{dy}{\sqrt{y^\beta - y^2}} = \frac{4}{2 - \beta}\int_0^1 \frac{ds}{\sqrt{1 - s^2}} = \frac{2\pi}{2 + \alpha} . $$
由于$\Phi$是常数且等于$\Phi_c$：当$\alpha > 0$时，$\pi = 2\pi/\sqrt{\alpha + 2}$给出$\alpha = 2$。当$\alpha < 0$时，$2\pi/(2 + \alpha) = 2\pi/\sqrt{2 + \alpha}$给出$\alpha = -1$，所以$U = -k/r$，其中$k = -a > 0$。当$U = C\log r$时，$\Phi = \Phi_c = 2\pi/\sqrt2$是$2\pi$的无理倍数，所以轨道不闭合。以第三部分给出的事实为前提，这就证明了@thm:nwtn-bertrand。
:::

::: solution exr:nwtn-newton-areas
1. 由两条规则，$\mathbf{x}_{j+1} \times \mathbf{v}_{j+1} = \mathbf{x}_{j+1} \times (\mathbf{v}_j + c_{j+1}\mathbf{x}_{j+1}) = \mathbf{x}_{j+1} \times \mathbf{v}_j = (\mathbf{x}_j + h\mathbf{v}_j) \times \mathbf{v}_j = \mathbf{x}_j \times \mathbf{v}_j$，这由@prop:cross-rules得到。三角形$\mathbf{0}\mathbf{x}_j\mathbf{x}_{j+1}$的面积为$\frac12\lvert\mathbf{x}_j \times h\mathbf{v}_j\rvert$，对所有$j$都相同。

2. 设 $S$ 为中心，物体在时间 $h$ 内从 $A$ 运动到 $B$。若无踢动，它会继续到达 $c$，其中 $Bc = AB$ 在同一直线上。三角形 $SAB$ 与 $SBc$ 的底边在同一直线上且相等，顶点同为 $S$，所以面积相等。在 $B$ 处的踢动沿 $BS$ 方向，所以物体到达点 $C$，且 $cC$ 与 $SB$ 平行。三角形 $SBC$ 与 $SBc$ 有公共底边 $SB$，且 $C$ 与 $c$ 在一条平行于它的直线上。所以它们的高相等，面积也相等。因此 $SAB$ 与 $SBC$ 面积相等，每一步都如此。

3. 由@eq:nwtn-torque，得$\mathbf{x} \times \mathbf{F} = \mathbf{M}' = \mathbf{0}$。由（A1，@exr:double-cross），得$\mathbf{0} = \mathbf{x} \times (\mathbf{x} \times \mathbf{F}) = (\mathbf{x} \cdot \mathbf{F})\mathbf{x} - \lvert\mathbf{x}\rvert^2\mathbf{F}$。所以$\mathbf{F} = (\mathbf{x} \cdot \mathbf{F}/\lvert\mathbf{x}\rvert^2)\,\mathbf{x}$，平行于$\mathbf{x}$。
:::

::: solution exr:nwtn-compute
`OrbitElements(1, 1, x0, v0)`返回$T = 14.993321$。用`Newton(1)`将`Step`做十期，得到$\mathbf{A}$和$E$在运行过程中的最大变化，以及结束时到起点的距离：

| $h$ | $\mathbf{A}$ 的变化 | $E$ 的变化 | 到起点的距离 |
| --- | --- | --- | --- |
| $T/1000$ | $2.0 \times 10^{-8}$ | $5.0 \times 10^{-10}$ | $3.4 \times 10^{-7}$ |
| $T/4000$ | $7.8 \times 10^{-11}$ | $1.1 \times 10^{-12}$ | $9.1 \times 10^{-10}$ |

当$h$缩小为原来的$4$时，三个误差分别缩小为原来的$256$、$456$和$377$。对于$4$阶方法@alg:foe-rk4，其因子$4^4 = 256$是预期的，而能量和距离在这里表现得稍好一些。程序包的测试`TestTenPeriods`会检查这两行。
:::

::: solution exr:nwtn-lean-torque
映射`crossProduct x`是线性的，所以`map_smul`把`crossProduct x (c • x)`变为`c • crossProduct x x`。然后`cross_self`给出`c • 0`，`smul_zero`给出`0`。

```lean
example (x : Fin 3 → ℝ) (c : ℝ) : crossProduct x (c • x) = 0 := by
  rw [map_smul, cross_self, smul_zero]
```
:::
