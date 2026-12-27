---
title: 答案与解法
---

## 自我检测

::: answer chk:kam-opening
1. $\varphi = \varphi_0 + \nu t$和$I' = \varepsilon\sin\varphi$。所以当$\nu \ne 0$时，$I = I_0 + \frac\varepsilon\nu\bigl( \cos\varphi_0 - \cos(\varphi_0 + \nu t) \bigr)$成立，且对所有$t$，变化量最多为$2\varepsilon/\lvert\nu\rvert$。界$\varepsilon t$在$t$较大时效果不佳。
2. 这里$\varphi_2$是常数，$I_2' = \varepsilon\sin\varphi_2$也是常数。作用量与$t$成正比，且对$\varphi_2 = \pi/2$的界限是紧的。频率向量$(1, 0)$是共振的。
3. 将级数按$u = \varepsilon t$的幂展开。由$u$的泰勒公式，到$k$次幂后的误差最多为$u^{k + 1}/(k + 1)!$。当$u = 1$且$k = 6$时，该误差为$1/5040$。所以七项就够了。
:::

::: answer chk:kam-averaging
1. $\cos^2t$的平均值是$\frac12$。所以$Y' = \frac12Y^2$和$Y = 1/(1 - \tau/2)$。这在$\tau < 2$时存在，因此每个$T < 2$都是允许的，而有界区间作为$D$。
2. 周期使$G(x, t) = \int_0^tg\,ds$有界。对于$f(t) = \cos(\ln(1 + t))$，在$[0, t]$上的平均值会永远振荡。于是$x(T/\varepsilon) - x(0) = \varepsilon\int_0^{T/\varepsilon}f\,dt$当$\varepsilon \to 0$时没有极限，也没有任何平均方程能给出它。
3. $V$的最大值在$\cos\psi = 2g\ell/(d\,\Omega)^2 = 2 \cdot 9.81 \cdot 0.2/9 \approx 0.436$处取得。所以杆最多可以倾斜到约$64^\circ$。
:::

::: answer chk:kam-adiabatic
1. 在平面内，$q$和$p$的轨道是一个边长为$L$和$2v$的矩形。因此$I = Lv/\pi$。如果$L$变为原来的一半，则$v$加倍，能量变为原来的四倍。
2. 孩子每次摆动移动两次。该参数不会缓慢变化，因为其变化速率与摆动频率相当。
:::

::: answer chk:kam-small-divisors
1. 指数是$\pm(1, 0)$和$\pm(1, -1)$，对应的因数是$\pm1$和$\pm(1 - \alpha)$。所以$S = -\sin\varphi_1 - \frac1{1 - \alpha}\sin(\varphi_1 - \varphi_2)$。$\alpha = 1$无解。
2. 不对。对于$z = (1, 1, -1)$我们有$\langle z, \nu\rangle = 0$。所以$\nu$是共振的。
3. 当$x_0 = A\cos s$时，一阶方程右边为$r_1 = 2\nu_1A\cos s + A\sin s$。含有$\sin s$的项对每个$\nu_1$都保持不变，因此算法终止。事实上，解会衰减，且没有周期解。
:::

::: answer chk:kam-theorem
1. 第一个矩阵是$\operatorname{diag}(1, 0)$，其行列式为$0$，所以不行。第二个矩阵是$\operatorname{diag}(1, -1)$，其行列式为$-1$，所以可以。
2. 那些属于$D_0$且其频率向量满足@eq:kam-diophantine的固定$\gamma$与$\tau$的情况。其他环面仅因没有扰动而得以存活。
3. 设$H_0'(I_*) \ne 0$。由隐函数定理和圆周的紧性，当$\varepsilon$很小时，水平集$H = H_0(I_*)$在$I_*$附近是一条闭曲线$I = I(\varphi)$。在这条曲线上$\varphi' \ne 0$，因此轨道会绕完整条曲线一周。
:::

::: answer chk:kam-standard-map
1. $(\pi/2, 0) \mapsto (\pi, \pi/2) \mapsto (3\pi/2, \pi/2) \mapsto (3\pi/2, 0)$。例如，最后一步有$\sin(3\pi/2) = -1$。
2. 轮子在两次踢击之间完成一次完整转动。在踢击瞬间，它始终处于角度$\pi$，其中$\sin q = 0$。
3. 迹是 $2 - K = 2\cos\frac\pi2 = 0$，所以 $K = 2$。
:::

::: answer chk:kam-resonances
1. $z = (1, -1)$，对于共振 $I_1 = I_2$。然后 $a = 1 + 1 = 2$ 和 $c = 1$，且在 $J$ 中的宽度为 $4\sqrt{\varepsilon/2}$ 至 $O(\varepsilon)$。动作沿 $(1, -1)$ 进行，且 $I_1 + I_2$ 保持不变。
2. 共振出现在$p = 0$和$p = 1$，两者均有$a = 1$和$c = 1$。若$4\sqrt\varepsilon = 1$成立，则岛屿相切，因此$\varepsilon = \frac1{16}$。
3. 矩阵可以是不定的。对于$H_0 = \frac12I_1^2 - \frac12I_2^2$和$z = (1, 1)$，我们有$a = 1 - 1 = 0$。
:::

## 练习题

::: solution exr:kam-mean-sin
由于 $\sin^2t = \frac12 - \frac12\cos2t$，均值是 $\frac12$。平均方程为 $Y' = -\frac12Y$，因此 $Y(\varepsilon t) = e^{-\varepsilon t/2}$。精确解为 $x(t) = e^{-\varepsilon(t/2 - \frac14\sin2t)}$。故 $\lvert x - Y\rvert = e^{-\varepsilon t/2}\lvert e^{\frac\varepsilon4\sin2t} - 1\rvert \le e^{\varepsilon/4} - 1$，且在 $\varepsilon \le 1$条件下小于 $\varepsilon/2$。
:::

::: solution exr:kam-rotor-area
由$p' = p + K\sin q$和$q' = q + p + K\sin q$可知，$(q, p)$中的导数是
$$ \begin{pmatrix}1 + K\cos q & 1\\K\cos q & 1\end{pmatrix} , $$
其行列式为$1$。该变换是剪切$(q, p) \mapsto (q, p + K\sin q)$，接着是剪切$(q, p) \mapsto (q + p, p)$。其逆变换则以相反顺序撤销它们：$q = q' - p'$和$p = p' - K\sin q$。
:::

::: solution exr:kam-fixed-points
在柱面上，固定点要满足$K\sin q = 0$和$p' = p \in 2\pi\mathbb{Z}$。因此$q \in \{0, \pi\}$且$p \in 2\pi\mathbb{Z}$。行列式是$1$。特征值满足$\lambda^2 - s\lambda + 1 = 0$，其中$s$是迹。在$q = 0$处有$s = 2 + K > 2$。所以$\lambda = 1 + \frac K2 \pm \sqrt{K + \frac{K^2}4}$都是实数、正数，且不等于$1$，该点是鞍点。在$q = \pi$处有$s = 2 - K$和$\lambda = 1 - \frac K2 \pm \sqrt{\frac{K^2}4 - K}$。当$0 < K < 4$时，特征值不是实数，模为$1$，所以该点是椭圆点。当$K > 4$时，特征值是实数且为负数，乘积为$1$，所以该点是鞍点。当$K = 4$时，有一个二重特征值$-1$，矩阵不可对角化。
:::

::: solution exr:kam-accelerator
在$q = \pi/2$处，踢动使$p$加上$2\pi$。因此，每次踢动后$p$都是$2\pi$的倍数，而$q$在圆周上保持不变。经过$j$次踢动后，轨道到达$(\pi/2, 2\pi j)$，且$p$无界。围绕圆柱的不变圆周有无穷多个副本，彼此相差$2\pi$的整数倍。其中两个副本会把起点夹在中间，轨道将始终位于它们之间。这就产生了矛盾。
:::

::: solution exr:kam-kapitza
*断言1。* 由@eq:kam-kapitza-w和@eq:kam-kapitza，
$$ w' = \phi'' + \frac{a\,\Omega}\ell\cos\Omega t\sin\phi + \frac a\ell\sin\Omega t\cos\phi\;\phi' = \frac g\ell\sin\phi + \frac a\ell\sin\Omega t\cos\phi\;\phi' , $$
由于$d\,\Omega^2 = a\,\Omega$。结合$\phi' = w - \frac a\ell\sin\Omega t\sin\phi$和$s = \Omega t$，便得到@eq:kam-kapitza-system。$\sin s$的均值是$0$，$\sin^2s$的均值是$\frac12$。因此，以慢时间$\tau = s/\Omega = t$表示的慢平均系统为
$$ \psi' = \bar w , \qquad \bar w' = \frac g\ell\sin\psi - \frac{a^2}{2\ell^2}\sin\psi\cos\psi = -V'(\psi) . $$
初始值为$\psi(0) = \phi(0)$和$\bar w(0) = w(0) = \phi'(0)$，因为$\sin0 = 0$。函数$\frac12\bar w^2 + V(\psi)$是常数，$V$有界，所以存在某个$R_0$，使得$\lvert\bar w\rvert \le R_0$。取$D = \mathbb{R} \times (-R_0 - 2, R_0 + 2)$和$\rho = 1$。在$D$上，去掉因子$1/\Omega$后，@eq:kam-kapitza-system的右端及其一阶导数都有界。现在，把$\varepsilon = 1/\Omega$代入@thm:kam-averaging，得到对$0 \le s \le T\Omega$的结论，从而对$0 \le t \le T$也成立。

*断言2和3。* 设$c = \cos\psi$和$W(c) = \frac g\ell c + \frac{a^2}{4\ell^2}(1 - c^2)$。则$V(\psi) = W(\cos\psi)$成立，且$W'(c) = \frac g\ell - \frac{a^2}{2\ell^2}c$只在$c_* = 2g\ell/a^2$处为零。因此$W$当$c < c_*$时严格递增，当$c > c_*$时严格递减。若$a^2 > 2g\ell$，则$0 < c_* < 1$。在$\psi = 0$附近有$c_* < \cos\psi \le 1$。在$\cos\psi$取最大值的地方，$V$取得严格最小值，即在$\psi = 0$处。随着$\lvert\psi\rvert$增大，$V$先增大，直到$\cos\psi = c_*$，然后减小。若$a^2 \le 2g\ell$，则$c_* \ge 1$，且$W$在$[-1, 1]$上严格递增。所以$V$在$\psi = 0$处取得严格最大值。
:::

::: solution exr:kam-section-area
*断言1*是@exr:kam-rotor-area。

*断言2。* 设$g^t$把时刻$0$的状态映到时刻$t$的状态，且$M(t) = Dg^t(x)$。则$M' = AM$，其中
$$ A = \begin{pmatrix}H_{pq} & H_{pp}\\-H_{qq} & -H_{qp}\end{pmatrix} , $$
沿着解求导。由$A$的迹为$0$，得$(\det M)' = 0$，从而$\det M(t) = \det M(0) = 1$。当$t = T$时，这就是所需的结论。

*断言3。* 因为$\partial H/\partial p_2 > 0$，可以在$q^2 = c$上从$H = E$解出$p_2$，而$(q^1, p_1)$是坐标。因为$(q^2)' = \partial H/\partial p_2 \ne 0$，由隐函数定理可知，首次返回的时间$\vartheta(x)$是光滑的。返回映射是$P(x) = g^{\vartheta(x)}(x)$。对截面的切向量$v$，
$$ DP\,v = Dg^\vartheta v + d\vartheta(v)X_H . $$
设$\omega = dq^1 \wedge dp_1 + dq^2 \wedge dp_2$。数$\omega(X_H, u)$等于$\pm dH(u)$，所以对曲面$H = E$的每个切向量$u$，它都等于$0$。向量$Dg^\vartheta v$、$Dg^\vartheta w$和$X_H$都与该曲面相切。因此
$$ \omega(DP\,v, DP\,w) = \omega(Dg^\vartheta v, Dg^\vartheta w) = \omega(v, w) , $$
因为流保持$\omega$。在截面上$dq^2 = 0$，所以$\omega$在那里等于$dq^1 \wedge dp_1$。
:::

::: solution exr:kam-homological
我们有$\cos\varphi_1\cos\varphi_2 = \frac12\cos(\varphi_1 + \varphi_2) + \frac12\cos(\varphi_1 - \varphi_2)$。当$S = b\sin\langle z, \varphi\rangle$时，@eq:kam-homological的左端为$b\langle z, \nu\rangle\cos\langle z, \varphi\rangle$；当$S = b\cos\langle z, \varphi\rangle$时，左端为$-b\langle z, \nu\rangle\sin\langle z, \varphi\rangle$。所以
$$ S = -\frac{\sin(\varphi_1 + \varphi_2)}{2(1 + \sqrt2)} - \frac{\sin(\varphi_1 - \varphi_2)}{2(1 - \sqrt2)} + \frac{\cos(3\varphi_1 - 2\varphi_2)}{3 - 2\sqrt2} . $$
这些系数的大小约为$0.21$、$1.21$和$5.83$。最后一个最大，因为$3 - 2\sqrt2 \approx 0.17$是小除数。若$\nu_1 = -\nu_2$、$\nu_1 = \nu_2$或$3\nu_1 = 2\nu_2$，则无解。
:::

::: solution exr:kam-golden
$x^2 + x - 1$的根是$\alpha$和$\alpha' = -1 - \alpha$，且$\alpha + \alpha' = -1$、$\alpha\alpha' = -1$。所以
$$ (z_1 + z_2\alpha)(z_1 + z_2\alpha') = z_1^2 - z_1z_2 - z_2^2 . $$
这是一个整数。当$z \ne 0$时，它不等于$0$，因为$\alpha$和$\alpha'$都是无理数。所以它的绝对值至少为$1$。另外
$$ \lvert z_1 + z_2\alpha'\rvert \le \lvert z\rvert(1 + \lvert\alpha'\rvert) = \lvert z\rvert(2 + \alpha) = \lvert z\rvert\,\frac{3 + \sqrt5}2 . $$
因此$\lvert z_1 + z_2\alpha\rvert \ge \frac2{3 + \sqrt5}\cdot\frac1{\lvert z\rvert} = \frac{3 - \sqrt5}2\cdot\frac1{\lvert z\rvert}$。当$z = (1, -1)$时取到等号，因为$1 - \alpha = (3 - \sqrt5)/2$。所以这个常数是最佳的。
:::

::: solution exr:kam-duffing
*级数。* 令$s = \nu t$，方程化为$\nu^2x_{ss} + x + \varepsilon x^3 = 0$。$0$阶给出$x_0 = A\cos s$。$1$阶给出
$$ x_1'' + x_1 = -2\nu_1x_0'' - x_0^3 = 2\nu_1A\cos s - A^3\bigl( \tfrac34\cos s + \tfrac14\cos3s \bigr) . $$
含$\cos s$的项在$\nu_1 = \frac38A^2$时消失。方程$x_1'' + x_1 = -\frac14A^3\cos3s$有一个解为$\frac1{32}A^3\cos3s$。结合$x_1(0) = x_1'(0) = 0$，得到$x_1 = \frac1{32}A^3(\cos3s - \cos s)$。

*界的估计。* 能量$\frac12x'^2 + \frac12x^2 + \frac14\varepsilon x^4$是常数，所以
$$ x'^2 = (A^2 - x^2)\bigl( 1 + \tfrac12\varepsilon(A^2 + x^2) \bigr) . $$
对于$x = A\sin u$，这给出$u'^2 = 1 + w$，其中$w = \frac12\delta(1 + \sin^2u) \ge 0$。经过一个周期，$u$增加$2\pi$。因此$2\pi/\nu = \int_0^{2\pi}(1 + w)^{-1/2}\,du$，而$1/\nu$是$(1 + w)^{-1/2}$关于$u$的平均值。$\sin^2u$和$\sin^4u$的平均值分别为$\frac12$和$\frac38$。所以$w$的平均值是$\frac34\delta$，$w^2$的平均值是$\frac14\delta^2(1 + 1 + \frac38) = \frac{19}{32}\delta^2$。

函数$(1 + w)^{-1/2}$是凸函数。由 Jensen 不等式，$1/\nu \ge (1 + \frac34\delta)^{-1/2}$，所以$\nu \le \sqrt{1 + \frac34\delta} \le 1 + \frac38\delta$。对于另一个界，由泰勒公式，当$w \ge 0$时可用$(1 + w)^{-1/2} \le 1 - \frac12w + \frac38w^2$。因此
$$ \frac1\nu \le 1 - y , \qquad y = \tfrac38\delta - \tfrac{57}{256}\delta^2 . $$
由于$1/\nu > 0$，我们有$y < 1$，并且$\nu \ge 1/(1 - y) \ge 1 + y$。这两个界给出真实频率的$\nu = 1 + \frac38\delta + O(\delta^2)$。
:::

::: solution exr:kam-rope
当$q$很小时，函数@eq:kam-rope在忽略高阶项后为$-g\ell + \frac{p^2}{2\ell^2} + \frac12g\ell q^2$。能量比最低点高$E$的曲线是一个椭圆，半轴为$\sqrt{2E/(g\ell)}$和$\ell\sqrt{2E}$。它的面积是$2\pi E\sqrt{\ell/g}$，所以$I = E\sqrt{\ell/g} = E/\nu$。若$I$是常数，则$E \propto \ell^{-1/2}$。由$E = \frac12g\ell q_{\max}^2$得到$q_{\max}^2 \propto \ell^{-3/2}$，所以$q_{\max} \propto \ell^{-3/4}$。水平位移$\ell q_{\max}$与$\ell^{1/4}$成正比；当$\ell$加倍时，它变为原来的$1.19$倍。

变化必须比一次摆动慢得多。周期是$2\pi\sqrt{\ell/g}$：当$\ell = 1$时约为$2$秒，当$\ell = 2$时约为$2.8$秒。按表中的单位，时间单位是$\sqrt{\ell/g} \approx 0.32$秒，而$\varepsilon = 0.01$对应$100$个单位，约为$32$秒。在这段时间里，那里的作用量变化小于$1$%。所以取半分钟是合适的。
:::

::: solution exr:kam-averaging
*均值为$0$的函数的界。* 设$h(t)$的周期为$2\pi$，均值为$0$，且$\lvert h\rvert \le M$。则对所有$t$，$\lvert\int_0^th\rvert \le \pi M$。事实上，我们可以取$0 \le t \le 2\pi$。当$t \le \pi$时，这个界显然成立；当$t > \pi$时，积分等于$-\int_t^{2\pi}h$。

设$g = f - \bar f$和$G(x, t) = \int_0^tg(x, s)\,ds$。则$\lvert g\rvert \le 2B$和$\lVert\partial_xg\rVert \le 2L$，且两者在$t$中的均值为$0$。所以$\lvert G\rvert \le 2\pi B$和$\lVert\partial_xG\rVert \le 2\pi L$。

*沿平均系统的积分。* 设$y(t) = Y(\varepsilon t)$，则$y' = \varepsilon\bar f(y)$。由$\frac d{ds}G(y(s), s) = g(y(s), s) + \varepsilon\,\partial_xG\,\bar f(y(s))$，当$0 \le t \le T/\varepsilon$时得到
$$ \Bigl\lvert\int_0^tg(y(s), s)\,ds\Bigr\rvert \le 2\pi B + \varepsilon t \cdot 2\pi L \cdot B \le 2\pi B(1 + LT) . $$

*差值。* 只要$x(s)$存在，并且位于以$y(s)$为中心、半径为$\rho$的闭球内，这个闭球就是$D$的凸子集，且$\lvert f(x, s) - f(y, s)\rvert \le L\lvert x - y\rvert$。因为$x' - y' = \varepsilon\bigl( f(x, t) - f(y, t) \bigr) + \varepsilon g(y, t)$和$x(0) = y(0)$，
$$ \lvert x(t) - y(t)\rvert \le \varepsilon L\int_0^t\lvert x - y\rvert\,ds + 2\pi B(1 + LT)\varepsilon . $$
格罗沃尔不等式（@cor:dep-gronwall-affine）给出 $\lvert x(t) - y(t)\rvert \le 2\pi B(1 + LT)e^{\varepsilon Lt}\varepsilon \le C\varepsilon < \rho$。

*解不会离开。* 设$\lvert x - y\rvert$在首次到达时刻$t_1 \le T/\varepsilon$取到值$\rho$。在此之前，即直到$t_1$，估计成立，所以$\lvert x(t_1) - y(t_1)\rvert \le C\varepsilon < \rho$，矛盾。因此$x$始终位于以点$y(t)$、$0 \le t \le T/\varepsilon$为中心的闭球之并中。这是$D$的一个紧子集。由@thm:exu-blowup，任何在时刻$T/\varepsilon$之前结束的解都会离开每个紧集。所以$x$在$[0, T/\varepsilon]$上存在，且估计在该区间上成立。
:::

::: solution exr:kam-adiabatic
写出$I = \mathcal{I}(q, p, \tau)$和$\varphi = \Phi(q, p, \tau)$，其反函数为$q = Q(\varphi, I, \tau)$和$p = P(\varphi, I, \tau)$。

*方程组。* 对于冻结的$\tau$，有$I' = 0$和$\varphi' = \nu(I, \tau)$。在$\tau = \varepsilon t$的情况下，多出项$\varepsilon\,\partial_\tau\mathcal{I}$和$\varepsilon\,\partial_\tau\Phi$。因此有$I' = \varepsilon g(\varphi, I, \tau)$和$\varphi' = \nu(I, \tau) + \varepsilon h(\varphi, I, \tau)$，其中$g$和$h$是光滑的，并且在$\varphi$中具有周期$2\pi$。

$g$的平均值是$0$。对$\mathcal{I}(Q, P, \tau) = I$在$\tau$中求导，得到$g = -\mathcal{I}_qQ_\tau - \mathcal{I}_pP_\tau$。雅可比行列式为$1$，因此逆矩阵具有$Q_\varphi = \mathcal{I}_p$和$P_\varphi = -\mathcal{I}_q$。故得$g = P_\varphi Q_\tau - Q_\varphi P_\tau$。面积条件对所有$\tau$成立，即$2\pi I = \int_0^{2\pi}PQ_\varphi\,d\varphi$。对其在$\tau$中求导，并分部积分：
$$ 0 = \int_0^{2\pi}(P_\tau Q_\varphi + PQ_{\varphi\tau})\,d\varphi = \int_0^{2\pi}(P_\tau Q_\varphi - P_\varphi Q_\tau)\,d\varphi = -\int_0^{2\pi}g\,d\varphi . $$

一个更好的变量。所以$G(\varphi, I, \tau) = \int_0^\varphi g\,d\varphi$在$\varphi$中具有周期$2\pi$。令$J_* = I - \varepsilon G/\nu$。由于$I'$和$\tau'$是$O(\varepsilon)$和$\varphi' = \nu + O(\varepsilon)$，
$$ J_*' = \varepsilon g - \frac\varepsilon\nu\,g\,\nu + O(\varepsilon^2) = O(\varepsilon^2) . $$
选择$a < a'' < a'$和$b' < b'' < b$。在紧集$a'' \le I \le b''$上，$0 \le \tau \le 1$存在常数满足$\lvert J_*'\rvert \le C_1\varepsilon^2$和$\lvert I - J_*\rvert \le C_2\varepsilon$。因此，只要解保持在此集合内且$t \le 1/\varepsilon$，
$$ \lvert I(t) - I(0)\rvert \le C_1\varepsilon^2t + 2C_2\varepsilon \le (C_1 + 2C_2)\varepsilon = C\varepsilon . $$
选择 $\varepsilon_0$与$C\varepsilon_0 < \min(a' - a'', b'' - b')$。则解无法达到 $I = a''$或$I = b''$。它保持在一个紧集内，因此存在到时间 $1/\varepsilon$，且该界在此时成立。
:::

::: solution exr:kam-diophantine-measure
固定 $R > 0$，设 $B_R$为以 $0$为中心、半径为 $R$的球。对 $\gamma > 0$，设 $E_\gamma$为所有满足 $\lvert\langle z, \nu\rangle\rvert < \gamma\lvert z\rvert^{-\tau}$的 $\nu \in B_R$组成的集合，其中存在 $z \ne 0$。

对于一个$z$，这些$\nu$位于两个平行超平面之间的薄板内。其厚度为$2\gamma\lvert z\rvert^{-\tau}$除以$z$的欧几里得长度，因此至多为$2\gamma\lvert z\rvert^{-\tau - 1}$。位于$B_R$部分的体积处于一个旋转后的长方体中，其余各边为$2R$，其体积至多为$2\gamma\lvert z\rvert^{-\tau - 1}(2R)^{n - 1}$。

若$\lvert z\rvert = m$，则某一项为$\pm m$，其余各项至多有$2m + 1 \le 3m$个值。因此这样的$z$至多有$2n\,3^{n - 1}m^{n - 1}$个。所有体积之和至多为
$$ C_R\,\gamma , \qquad C_R = 4n(6R)^{n - 1}\sum_{m = 1}^\infty m^{n - 2 - \tau} . $$
该级数收敛，因为$\tau > n - 1$。一个体积为$v$的旋转盒子可以被有限多个边与坐标轴平行的盒子覆盖，这些盒子的总体积至多为$2v$。因此，$E_\gamma$可以被总体积为$2C_R\gamma$的可数个盒子覆盖。

一个满足@eq:kam-diophantine的$B_R$中的向量，对任意$\gamma$都不在$E_\gamma$中，对每个$\gamma > 0$皆然。因此，这些向量的集合测度为零（@rem:mult-measure-zero）。整个集合是$R = 1, 2, 3, \dots$的并集。可数个测度为零的集合的并集仍测度为零：用体积为$2^{-k}\eta$的盒子覆盖第$k$个集合。
:::

::: solution exr:kam-resonance-pendulum
*命题1.* 哈密顿方程是 $\varphi' = \nu(I)$ 和 $I' = \varepsilon cz\sin\langle z, \varphi\rangle$。因此 $I'$ 的方向是 $z$，而 $I = I_* + Jz$ 保持在直线上，且满足 $J' = \varepsilon c\sin\psi$。设 $G(J) = H_0(I_* + Jz)$。则 $\psi' = \langle z, \nu(I_* + Jz)\rangle = G'(J)$。这些是 $\psi' = \partial\mathcal{K}/\partial J$ 和 $J' = -\partial\mathcal{K}/\partial\psi$ 关于 $\mathcal{K} = G(J) + \varepsilon c\cos\psi$ 的方程。另外有 $G'(0) = \langle z, \nu(I_*)\rangle = 0$ 和 $G''(0) = a$，泰勒公式给出 @eq:kam-pendulum。

*命题2.* 坐标为$J = 0$和$\sin\psi = 0$的点是平衡点。当取$\cos\psi = \sigma = \pm1$时，线性部分为$u' = aJ$，对$\psi$的偏离$u$有$J' = \varepsilon c\sigma u$。因此$u'' = \varepsilon ac\sigma u$。对于$\sigma = -\operatorname{sign}(ac)$，这是一个频率为$\sqrt{\varepsilon\lvert ac\rvert}$的振子。那里$\mathcal{K}$有严格极小或极大值，因为$a$和$-\varepsilon c\sigma$符号相同。所以靠近该点的轨道是闭合曲线，这是一个中心点。当符号相反时，该点是鞍点。

*命题3.* 我们可假设$a > 0$，否则我们取$-\mathcal{K}$。鞍点具有$c\cos\psi = \lvert c\rvert$和$J = 0$。通过它的$\mathcal{K}$水平是
$$ G(J) - G(0) = \varepsilon(\lvert c\rvert - c\cos\psi) =: u , \qquad 0 \le u \le 2\varepsilon\lvert c\rvert . $$
在$0$附近，函数$G$是严格凸的，最小值出现在$J = 0$。因此，对于较小的$\varepsilon$，每个$u > 0$恰好属于一个$J_+ > 0$和一个$J_- < 0$，且位于$0$附近。由$G(J) - G(0) = \frac12aJ^2(1 + O(J))$可得$J_\pm = \pm\sqrt{2u/a} + O(u)$。宽度$J_+ - J_-$随$u$增大而增长。其最大值出现在$u = 2\varepsilon\lvert c\rvert$，即中心处，为$2\sqrt{4\varepsilon\lvert c\rvert/a} + O(\varepsilon) = 4\sqrt{\varepsilon\lvert c/a\rvert} + O(\varepsilon)$。
:::

::: solution exr:kam-kolmogorov
生成函数给出，在$\varphi$处的导数为，
$$ I = I' + \varepsilon\Bigl( \frac{\partial X}{\partial\varphi} + \xi + \frac{\partial\langle Y, I'\rangle}{\partial\varphi} \Bigr) , \qquad \varphi' = \varphi + \varepsilon Y(\varphi) . $$
对于小的 $\varepsilon$，这在单位元附近定义了一个辛映射。写出 $\partial_\nu = \langle\nu, \partial/\partial\varphi\rangle$，并将 $I$代入 $H$。在 $O(\varepsilon^2)$范围内，对于有界的 $I'$，
$$ H = \langle\nu, I'\rangle + \tfrac12\langle QI', I'\rangle + \varepsilon\bigl( \partial_\nu X + \langle\nu, \xi\rangle + A \bigr) + \varepsilon\Bigl\langle\partial_\nu Y + Q\Bigl( \frac{\partial X}{\partial\varphi} + \xi \Bigr) + B, \; I'\Bigr\rangle + \varepsilon R , $$
其中$R = \langle QI', \partial\langle Y, I'\rangle/\partial\varphi\rangle$关于$I'$是二次的。

*选择$X$。* 设$\bar A$为$A$的平均值。解$\partial_\nu X = -(A - \bar A)$。光滑函数的傅里叶系数比$\lvert z\rvert$的任意次幂衰减得更快。因此由@prop:kam-homological可知存在解。对每一阶导数的相同估计表明$X$是光滑的。

*选择$\xi$和$Y$。* 我们需要$\partial_\nu Y = -Q(\partial X/\partial\varphi + \xi) - B$。左边有平均值$0$。所以$\xi$必须满足
$$ \bar Q\xi = -\overline{Q\,\partial X/\partial\varphi} - \bar B , $$
其中条线表示均值。由于$\bar Q$可逆，因此该方程有解，这也是唯一使用到它的地方。然后$Y$存在且如前所述是光滑的。

现在 $H = E' + \langle\nu, I'\rangle + \frac12\langle QI', I'\rangle + \varepsilon R + O(\varepsilon^2)$加上 $E' = \varepsilon(\bar A + \langle\nu, \xi\rangle)$。这里 $Q$和 $R$是 $\varphi = \varphi' + O(\varepsilon)$的函数。如果我们把它们写成 $\varphi'$的函数，只有与 $I'$二次相关的项在 $\varepsilon$阶发生变化。因此二次部分是 $\frac12\langle Q'(\varphi')I', I'\rangle$与 $Q' = Q + O(\varepsilon)$的组合，不含 $I'$且关于 $I'$为一次的项是 $O(\varepsilon^2)$。该步骤可以重复进行，因为对于较小的 $\varepsilon$，$\bar Q'$仍然可逆。
:::

::: solution exr:kam-poincare
（a）在标准坐标下 $\{F, H\} = \sum_j(\partial_{\varphi_j}F\,\partial_{I_j}H - \partial_{I_j}F\,\partial_{\varphi_j}H)$。顺序 $0$产生 $\langle\nu(I), \partial F_0/\partial\varphi\rangle = 0$。因此 $F_0$沿轨道保持不变 $\varphi + t\nu(I)$。若 $\nu(I)$是非共振的，则这些轨道在环面上稠密（@prop:larn-weyl），且 $\partial F_0/\partial\varphi = 0$在此处成立 $I$。映射 $\nu$是局部微分同胚，且非共振向量是稠密的。所以非共振 $I$在 $D$中稠密，且由连续性可知 $\partial F_0/\partial\varphi = 0$处处成立。

（b）顺序 $1$ 得到 $\langle\nu, \partial F_1/\partial\varphi\rangle - \langle\partial F_0/\partial I, \partial H_1/\partial\varphi\rangle = 0$。索引为 $z$ 的傅里叶系数是 $i\langle z, \nu\rangle f_z - i\langle z, \partial F_0/\partial I\rangle h_z = 0$。

(c) 设 $\nu(I)$ 为共振态，与 $\langle z, \nu(I)\rangle = 0$ 和 $z \ne 0$ 共振。由 (b) 及 $h_z(I) \ne 0$ 可知 $\langle z, \partial F_0/\partial I\rangle = 0$ 也成立。因此，$\mathbb{R}^2$ 中的两个向量 $\nu(I)$ 和 $\partial F_0/\partial I$ 均与同一向量 $z \ne 0$ 正交，且线性相关。故在所有共振态 $I$ 上均有 $\det(\partial H_0/\partial I, \partial F_0/\partial I) = 0$。这些态由 @prop:larn-resonant-dense 知是稠密的，因此行列式为 $0$ 在 $D$ 上成立。由于 $F_0$ 和 $H_0$ 仅依赖于 $I$，故 $dF_0$ 和 $dH_0$ 处处线性相关。因此，$F$ 系列不存在与 $H$ 独立的二阶积分，对 $\varepsilon \to 0$ 而言。

(d) 取 $H_1(\varphi) = \sum_{z \in \mathbb{Z}^2}e^{-\lvert z\rvert}\cos\langle z, \varphi\rangle$。$z$与$-z$项相等，因此 $h_z = e^{-\lvert z\rvert} > 0$。系数呈指数衰减，所以该级数对具有较小虚部的复数 $\varphi$收敛，且 $H_1$是解析的。
:::

::: solution exr:kam-compute-rotor
函数`Rotor`在`examples/C8/kam`中执行了这些步骤。图片是@fig:kam-rotor-small和@fig:kam-rotor-large。对于$K = 0.5$，最大的$\lvert p\rvert$出现在$1.44$和$1.47$之间。起点改变$10^{-9}$会使第$40$次踢击后的点变化小于$10^{-6}$。对于$K = 2$，最大的$\lvert p\rvert$在我们的运行中超过$50$。第$40$次踢击后，两个轨道不再有共同点，它们之间的距离大于$1$。因此你的数值会与我们的不同：舍入误差就像起点的改变。一致的是整体图像，以及$p$变得很大这一事实。
:::

::: solution exr:kam-lean
Mathlib 中的定理给出整数 $m$ 和 $b$，满足 $0 < b \le N$ 和 $\lvert bx - m\rvert \le 1/(N + 1)$。我们取 $a = -m$。

```lean
example (x : ℝ) (N : ℕ) (hN : 0 < N) :
    ∃ a b : ℤ, 0 < b ∧ b ≤ N ∧ |a + b * x| ≤ 1 / (N + 1) := by
  obtain ⟨m, b, hb, hbN, h⟩ := Real.exists_int_int_abs_mul_sub_le x hN
  refine ⟨-m, b, hb, hbN, ?_⟩
  have e : ((-m : ℤ) : ℝ) + b * x = b * x - m := by push_cast; ring
  rw [e]
  exact h
```
:::
