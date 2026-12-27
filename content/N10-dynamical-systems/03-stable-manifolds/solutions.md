---
title: 答案与解法
---

## 自我检测

::: answer chk:stm-stable-sets
1. 由$(2, 4)$：$(1, 1)$，$(\frac12, \frac14)$，$(\frac14, \frac1{16})$，且始终有$y - x^2 = 0$。由$(2, 3)$：$(1, -1)$，$(\frac12, -\frac{15}4)$，$(\frac14, -\frac{127}{16})$，有$y - x^2 = -1, -2, -4, -8$。
2. 汇点$p$有一个邻域$U$，其中所有点都趋于$p$（@prop:hgr-sink）。点属于$W^s(p)$当且仅当存在某个$f^k(x)$属于$U$，所以$W^s(p) = \bigcup_k f^{-k}(U)$，是若干开集的并。
3. $f'(x) = \frac12 + \frac32 x^2 > 0$ 和 $f(x) \to \pm\infty$ 作为 $x \to \pm\infty$，因此 $f$ 是一个微分同胚。其不动点满足 $x^3 = x$：它们是 $0$，一个具有 $f'(0) = \frac12$ 的吸引点，以及 $\pm 1$，两个具有 $f'(\pm 1) = 2$ 的排斥点。由于 $f(x) - x = \frac12 x(x^2 - 1)$，在 $(0, 1)$ 中的轨道趋于 $0$，在 $(1, \infty)$ 中的轨道趋于 $\infty$，且对负的 $x$ 对称地成立。所以 $W^s(0) = (-1, 1)$、$W^u(1) = (0, \infty)$ 和 $W^u(-1) = (-\infty, 0)$。
:::

::: answer chk:stm-graph-transform
1. 点$ma + a$，带有$ma \in E^s$和$a \in E^u$，映射到$\frac m2 a + 2a$，这是$\frac m4 c + c$对于$c = 2a$而言。因此$\Gamma\sigma(c) = \frac m4 c$，迭代值为$\frac{m}{4^k} c$；图形收敛于$E^u$。
2. 用最大范数，$\lVert v \rVert = \max(\lVert v_s \rVert, \lVert v_u \rVert)$，以及$\lVert v_s \rVert \le \lVert v_u \rVert$在$C^u$中。
3. $\sigma_1(x) = -\frac x8 + \frac78 x^2$和$\sigma_2(x) = -\frac{x}{32} + \frac{63}{64} x^2$。由归纳法得$\sigma_k(x) = -\frac{x}{2 \cdot 4^k} + (1 - 8^{-k}) x^2$，它在有界集上一致趋于$x^2$。
:::

::: answer chk:stm-smoothness
1. $A$将点$a + Pa$映射到$A_u a + A_s P a$，这是$c + A_s P A_u^{-1} c$对于$c = A_u a$而言。因此$A_* P = A_s P A_u^{-1}$和$(A_*)^j P = A_s^j P A_u^{-j}$，其范数至多为$\lambda^{2j} \lVert P \rVert$。
2. 若$\mu < 0$，点$f(a)$位于$p$的另一侧，相对于$a$，从$a$到$f(a)$的线段接近$p$并穿过$E^s$。地图$f \circ f$在相同方向上具有特征值$\mu^2 > 1$，并保持每条分支在其一侧。
3. 抛物线在$0$处的斜率为$2x = 0$，因此与$x$轴相切，这说明导数$\operatorname{diag}(\frac12, 2)$在$E^s$处为零。全局不稳定流形是$y$轴，依据@prop:stm-parabola。
:::

::: answer chk:stm-perron
1. $x_{k+1} = A x_k + F(x_k)$的不稳定部分给出$(x_k)_u = A_u^{-1} (x_{k+1})_u - A_u^{-1} F_u(x_k)$。将此结果再次应用于$(x_{k+1})_u$，
$$ (x_k)_u = A_u^{-2} (x_{k+2})_u - A_u^{-2} F_u(x_{k+1}) - A_u^{-1} F_u(x_k) . $$
经过$m$步后，第一项为$A_u^{-m} (x_{k+m})_u$，对于有界轨道，它趋近于$0$，且总和变为@eq:stm-sum的最后一项。
2. 这里 $A_s = \frac12$、$A_u = 2$、$F_s = 0$ 和 $F_u(x, y) = x^2$。所以 $x_k = \xi / 2^k$ 和 $y_k = -\sum_{j \ge 0} 2^{-(j+1)} \xi^2 4^{-(k+j)} = -\frac47 \xi^2 4^{-k}$。稳定集是抛物线 $y = -\frac47 x^2$，其上的轨道满足 $y_k = -\frac47 x_k^2$。
3. 若$(x_{k+m})_u$无界，$A_u^{-m} (x_{k+m})_u$未必趋近于$0$，且导致其下降的步骤会失效。事实上，@eq:stm-sum中的级数可能发散。
:::

::: answer chk:stm-periodic-orbits
1. $W^s(\Gamma)$是去掉原点的平面$z = 0$，其中$r \to 1$和$z$保持$0$。$W^u(\Gamma)$是柱面$r = 1$，其中$z = z_0 e^{0.1 t} \to 0$作为$t \to -\infty$。由于$\theta' = 1$与$r$无关，点$(r, \theta, 0)$具有渐近相位$(1, \theta, 0)$。
2. 不。由@thm:dep-liouville可知，两个非平凡乘子的乘积为$\exp \int_0^T \operatorname{div} F > 0$，因此它们符号相同。当乘子为正时，这两个流形均为环面；当乘子为负时，均为莫比乌斯带。
3. 庞加莱映射是线性的，因此在坐标$(u, z)$中穿越是$(-e^{-0.4\pi} \cdot 0.1, \, -e^{0.2\pi} \cdot 0.1) = (-0.02846, -0.18745)$。
:::

::: answer chk:stm-homoclinic
1. 鞍点的稳定流形和不稳定流形都是轨道。如果它们相交于一点，则经过该点的轨道同时属于这两个流形，且两条曲线在该点都与向量场相切。它们的切线重合，因此不能张成平面。
2. 利用$u = \tanh t$、$du = \operatorname{sech}^2 t \, dt$，积分是$\int_{-1}^1 u^2 \, du = \frac23$。
3. $\gamma / \delta > \frac{4 \cosh \pi}{3\sqrt2 \, \pi \cdot 2} = 1.7394$.
:::

::: answer chk:stm-center
1. 特征值是 $-1$ 和 $0$，所以 $E^c$ 是 $y$ 轴。将 $x = h(y) = c y^2 + d y^4 + \cdots$ 代入 $h'(y) y^3 = -h(y) + y^2$：$y^2$ 的系数得到 $c = 1$，$y^4$ 的系数得到 $2c = -d$。因此 $h(y) = y^2 - 2y^4 + \cdots$，而简化方程 $y' = y^3$ 表明原点是不稳定的。
2. 在$x > 0$上，承载解的曲线$y = C e^{1/x}$在$x \to 0^+$处无界，除非$C = 0$。由时间反向的局部不变性可知，在一个小区间$(0, x_0]$内，中心流形包含经过其每一点的此类曲线的弧段。它同时也是某个函数的图像，该函数在$0$处趋于$0$。因此$C = 0$。
3. 是的。$E^u = 0$，且简化后的方程$x' = x^2$具有$0$个不稳定解，因为具有$x > 0$的解会远离原点。所以原点是不稳定的。
:::

## 练习题

::: solution exr:stm-linear-sets
对于$\operatorname{diag}(3, \frac13)$，$W^u(0)$是$x$轴，$W^s(0)$是$y$轴。第二个矩阵的特征值为$\frac{3 \pm \sqrt5}{2}$，即$2.618$和$0.382$，对应的特征向量分别为$(1, \frac{\sqrt5 - 1}{2})$和$(1, -\frac{1 + \sqrt5}{2})$。$W^u(0)$是经过第一点和$W^s(0)$的直线，是经过第二点的直线。第三个矩阵是一个汇点：$W^s(0) = \mathbb{R}^2$和$W^u(0) = \{ 0 \}$。
:::

::: solution exr:stm-conjugate-sets
1. 若$f^k(x) \to p$，则由$h$的连续性得$g^k(h(x)) = h(f^k(x)) \to h(p)$。逆命题利用$h^{-1}$，将$g$共轭至$f$。不稳定集由$h \circ f^{-1} = g^{-1} \circ h$推出。
2. $h(f(x, y)) = (2x, \, \frac12 y + x^2 - 4c x^2)$和$A h(x, y) = (2x, \, \frac12 y - \frac c2 x^2)$。当$1 - 4c = -\frac c2$时，它们相等，即$c = \frac27$。
3. 对于$A$，$W^s(0)$是$y$轴，$W^u(0)$是$x$轴。它们在$h$下的原像分别是$W^s(0) = \{ x = 0 \}$和$W^u(0) = \{ y = \frac27 x^2 \}$。
:::

::: solution exr:stm-henon-tangents
$DH(p_+)$的行是$(-2.8 \cdot 0.6314, 1) = (-1.7678, 1)$和$(0.3, 0)$，特征值为$\lambda_u = -1.9237$和$\lambda_s = 0.1559$。由第二行可知，对应$\lambda$的特征向量是$(1, 0.3 / \lambda)$：$(1, -0.1559)$对应$\lambda_u$，$(1, 1.9237)$对应$\lambda_s$。由于$\lambda_u \lambda_s = -0.3$，两条斜率分别为$-\lambda_s$和$-\lambda_u$。在$p_+ = (0.6314, 0.1894)$处的切线为
$$ W^u : \ y - 0.1894 = -0.1559 \, (x - 0.6314) , \qquad W^s : \ y - 0.1894 = 1.9237 \, (x - 0.6314) , $$
稳定直线是更陡的那一条。
:::

::: solution exr:stm-flow-sets
在$y = c x^2$上，$y' = 2c x x' = -2c x^2$，系统要求$y' = y + x^2 = (c + 1) x^2$。因此$c = -\frac13$。设$w = y + \frac13 x^2$。则$w' = y + x^2 - \frac23 x^2 = w$，所以$w = w_0 e^t$。解仅当$w_0 = 0$时趋近于$0$，而在$w = 0$上，有$x = \xi e^{-t} \to 0$和$y = -\frac13 x^2 \to 0$。所以$W^s(0)$是抛物线$y = -\frac13 x^2$。反向地，$x = \xi e^{-t}$除非$\xi = 0$否则无界，且在$y$轴上，当$t \to -\infty$时，$y = y_0 e^t \to 0$。所以$W^u(0)$是$y$轴。
:::

::: solution exr:stm-cone-check
1. $A(v_u, v_s) = (3 v_u, \frac12 v_s)$和$|\frac12 v_s| \le \frac12 |v_u| = \frac16 |3 v_u|$。在欧几里得范数下，$|Av|^2 \ge 9 v_u^2$和$|v|^2 = v_u^2 + v_s^2 \le 2 v_u^2$，因此$|Av| \ge \frac{3}{\sqrt2} |v|$。
2. $(v_u, v_s)$的像为$(3v_u + 0.1 v_s, \, 0.1 v_u + 0.5 v_s)$。用$t = v_s / v_u \in [-1, 1]$可得两部分的比值为$|0.1 + 0.5t| / |3 + 0.1t|$，该比值在$t = 1$时最大。因此$\gamma' = \frac{0.6}{3.1} = \frac{6}{31} = 0.1935$。
:::

::: solution exr:stm-invariance-maps
1. 图像在$f(x, \sigma(x)) = (2x, \frac12 \sigma(x) + x^3)$位于其上时保持不变，即$\sigma(2x) = \frac12 \sigma(x) + x^3$。对于$\sigma = c x^3$，这表示为$8c = \frac c2 + 1$，因此$c = \frac{2}{15}$。令$w = y - \frac{2}{15} x^3$。则$w \circ f = \frac12 y + x^3 - \frac{16}{15} x^3 = \frac12 w$，所以$w(f^{-k}(z)) = 2^k w(z)$，且反向轨道趋近于$0$当且仅当$w = 0$。在$w = 0$上，反向轨道是$(x / 2^k, \frac{2}{15} x^3 / 8^k) \to 0$。因此，不稳定集是曲线$y = \frac{2}{15} x^3$。
2. $f(x, 0) = (2x, 0)$，所以$x$轴是不变的，并且它是不稳定流形。当$x = \tau(y)$时，曲线是不变的，满足$\tau(\frac12 y) = 2\tau(y) + y^2$。对于$\tau = c y^2$，这表示为$\frac c4 = 2c + 1$，因此$c = -\frac47$，稳定流形是$x = -\frac47 y^2$。
:::

::: solution exr:stm-linear-graph-transform
1. $A(x, sx) = (2x, \, x + \frac s2 x)$位于斜率为$\frac{1 + s/2}{2} = \frac12 + \frac s4$的直线上。
2. 映射$s \mapsto \frac12 + \frac s4$是以$\frac23$为不动点的压缩映射，因此由$s_0 = 0$可得$s_k = \frac23 (1 - 4^{-k})$，以及$s_k - \frac23 = -\frac23 \cdot 4^{-k}$。直线$y = \frac23 x$由$(3, 2)$张成，它是$A$对应特征值$2$的特征向量：$A(3, 2) = (6, 4)$。速率$\frac14$是稳定特征值与不稳定特征值之比$\frac{1/2}{2}$。
:::

::: solution exr:stm-perron-flow
这里 $B = \operatorname{diag}(-1, 1)$、$G_s = 0$ 和 $G_u(x, y) = x^2$。这个方程是
$$ x(t) = e^{-t} \xi , \qquad y(t) = -\int_t^\infty e^{t - \tau} x(\tau)^2 \, d\tau . $$
以$x(\tau) = \xi e^{-\tau}$为基准，积分变为$\xi^2 e^t \int_t^\infty e^{-3\tau} \, d\tau = \frac13 \xi^2 e^{-2t}$，因此$y(t) = -\frac13 \xi^2 e^{-2t} = -\frac13 x(t)^2$。在$t = 0$处，有界解从$y = -\frac13 x^2$开始，如@exr:stm-flow-sets所示。
:::

::: solution exr:stm-twisted
1. 反射 $S(\theta)$等于 $R(\theta) S(0)$，且 $S(0) R(\phi) = R(-\phi) S(0)$。所以 $R(-\phi) S(\theta) R(\phi) = R(\theta - \phi) R(-\phi) S(0) = S(\theta - 2\phi)$。旋转彼此可交换，且 $J = R(\frac\pi2)$。
2. 写出矩阵@eq:stm-twisted的$w = (u, z)$、$\tilde w = R(-\theta/2) w$和$M(\theta)$。由于$\theta' = 1$，$\frac{d}{dt} R(\theta/2) = \frac12 J R(\theta/2)$，所以$w' = \frac12 J w + R(\theta/2) \tilde w'$。因此
$$ \tilde w' = R(-\tfrac\theta2) M(\theta) R(\tfrac\theta2) \tilde w - \tfrac12 J \tilde w = \big( -0.05 \, I - 0.15 \, S(0) \big) \tilde w , $$
由第一部分可知，且$S(0) = \operatorname{diag}(1, -1)$给出$\tilde u' = -0.2 \tilde u$和$\tilde z' = 0.1 \tilde z$。
3. 相同的计算用$\tilde w = R(-\theta) w$得到相同的对角系统。经过一次旋转$R(2\pi) = I$，因此庞加莱映射为$(u, z) \mapsto (e^{-0.4\pi} u, e^{0.2\pi} z)$，其正乘子为$0.2846$和$1.8745$。稳定流形是满足$\tilde z = 0$的集合，即在角度为$\theta$的半平面内方向为$(\cos\theta, \sin\theta)$的直线。当$\theta$绕行一圈时，它闭合成为圆环，不稳定流形也是如此。
:::

::: solution exr:stm-nonhyperbolic
对于$x_0 < 0$，当$t \to \infty$且$y(t) = y_0 e^{-t} \to 0$时，$x(t) = x_0 / (1 - x_0 t)$趋于$0$。对于$x_0 > 0$，$x(t)$在$t = 1/x_0$处发散。对于$x_0 = 0$，解趋于$0$。因此$W^s(0)$是闭半平面$x \le 0$。其中点$0$的任何邻域都不与开区间或开圆盘同胚，所以它在$0$附近不是流形。在$0$处导数的特征值为$0$和$-1$，因此该平衡点不是双曲的，而@thm:stm-stable-manifold-flows要求它是双曲的。
:::

::: solution exr:stm-pendulum-heteroclinic
1. $\frac{d}{dt} 4 \arctan e^t = \frac{4 e^t}{1 + e^{2t}} = 2 \operatorname{sech} t$。由$\theta / 2 = 2 \arctan e^t - \frac\pi2$，有$\cos\frac\theta2 = \sin(2 \arctan e^t) = \frac{2 e^t}{1 + e^{2t}} = \operatorname{sech} t$，故$\theta' = 2 \cos\frac\theta2$。求导得$\theta'' = -\sin\frac\theta2 \, \theta' = -2 \sin\frac\theta2 \cos\frac\theta2 = -\sin\theta$。当$t \to -\infty$时，$\arctan e^t \to 0$且$\theta \to -\pi$；当$t \to \infty$时，$\arctan e^t \to \frac\pi2$且$\theta \to \pi$。
2. 当$t = 0$时，解经过$(\theta, \theta') = (0, 2)$，所以该点在$W^u((-\pi, 0)) \cap W^s((\pi, 0))$中，是一个异宿点。在圆柱面上，$-\pi$和$\pi$是同一个点，而$(0, 2)$关于它是同宿的。
:::

::: solution exr:stm-center-family
1. 将$h(x) = x^2 + c x^4 + \cdots$代入$h'(x) \big( a x^3 + x h(x) \big) = -h(x) + x^2$。左边是$2(a + 1) x^4 + O(x^6)$，右边是$-c x^4 + O(x^6)$，所以$c = -2(a + 1)$。约化后的方程是$x' = a x^3 + x h(x) = (a + 1) x^3 - 2(a + 1) x^5 + O(x^7)$。
2. 由@thm:stm-center-manifold可知，原点在$a < -1$中是渐近稳定的，在$a > -1$中是不稳定的。
3. 对于$a = -1$和$y = x^2$，$x' = -x^3 + x^3 = 0$和$y' = -x^2 + x^2 = 0$。这条抛物线是平衡点曲线，也是中心流形，约化方程为$x' = 0$，其中$0$是稳定的，但不是渐近稳定的。由@thm:stm-center-manifold可知原点是稳定的。它不是渐近稳定的，因为平衡点$(x_0, x_0^2)$可以任意接近它。
:::

::: solution exr:stm-pendulum-melnikov
1. 未扰动向量场为$f = (y, -\sin\theta)$，扰动为$g = (0, \gamma\cos t - \delta y)$，且$f \wedge g = y \, (\gamma \cos t - \delta y)$。沿上分离轨线$y = 2 \operatorname{sech} t$，
$$ M(t_0) = 2\gamma \int_{\mathbb{R}} \operatorname{sech} t \cos(t + t_0) \, dt - 4\delta \int_{\mathbb{R}} \operatorname{sech}^2 t \, dt = 2\pi\gamma \operatorname{sech}\tfrac\pi2 \cos t_0 - 8\delta , $$
因为含$\sin t$的部分是奇函数，而$\int \operatorname{sech}^2 t \, dt = 2$。
2. 对于$\delta = 0$，$M(t_0) = 2\pi\gamma \operatorname{sech}\frac\pi2 \cos t_0 = 2.5041 \, \gamma \cos t_0$对每个$\gamma > 0$都有单零点$t_0 = \pm\frac\pi2$。由@thm:stm-melnikov可知，当$\varepsilon > 0$较小时，流形横截相交。下分支分离线给出相同结果，符号相反。
3. $M$在$2\pi\gamma \operatorname{sech}\frac\pi2 > 8\delta$时有单零点，即$\gamma / \delta > \frac{4 \cosh(\pi/2)}{\pi} = 3.1948$。
:::

::: solution exr:stm-duffing-frequency
1. 阈值记为$R(\omega) = \frac{4}{3\sqrt2\,\pi} \cdot \frac{\cosh(\pi\omega/2)}{\omega}$。当$\omega \to 0$时，因子$1/\omega$趋于无穷大；当$\omega \to \infty$时，因子$\cosh(\pi\omega/2)$指数增长。$M$的强迫项为$\int y_0(t) \cos\omega(t + t_0) \, dt$。慢变化的力在沿环路运动的过程中几乎保持不变。由于$y_0$是奇函数，常数部分不做净功：去程获得的能量在回程时被收回。快变化的力在通过过程中振荡多次，其做功平均为零；对于解析环路，该积分关于$\omega$是指数小的。
2. 令$x = \pi\omega/2$，则$R$是$\cosh x / x$的常数倍，其导数$(x \sinh x - \cosh x)/x^2$在$x \tanh x = 1$处为零。二分法得$x = 1.1997$，所以$\omega = 2x/\pi = 0.7637$，最小阈值为$R = 0.7113$，略低于$\omega = 1$处的值$0.7530$。
:::

::: solution exr:stm-compute-henon
1. 一支有 $11311$ 个点和长度 $15.58$，另一支有 $12082$ 个点和长度 $16.34$。经过 $4$ 次、$6$ 次和 $8$ 次分割后，一支的长度变为 $0.0186$、$0.238$ 和 $2.48$，因此长度大约以 $3.5$ 的倍数增长。每一段都是前一段在 $f \circ f$ 下的像，该变换在靠近 $p_+$ 处将曲线拉伸了 $\mu^2 = 3.70$ 倍。远离 $p_+$ 后，拉伸沿曲线变化，曲线发生折叠。
2. 所有$2000$个点都在曲线计算点的$0.011$范围内，$99.6$%在$0.01$范围内，平均距离为$0.0005$。吸引子位于不稳定流形上，如@fig:stm-opening所示。
3. 由于$\mu < 0$，$f$将每条分支映射到另一条分支。从$a$到$f(a)$的线段横穿$p_+$，其像不连成一条曲线，各部分在两个分支之间跳跃。
:::

::: solution exr:stm-lean
该映射将$(x, y)$映射为$(\frac x2, 2y - \frac74 x^2)$，且$w \circ f = 2y - \frac74 x^2 - \frac14 x^2 = 2w$是多项式恒等式，这由`ring`在展开后证明。若$w = 0$，则$w \circ f = 0$成立，这是抛物线的不变性。对于迭代过程，`Function.iterate_succ_apply'`将$f^{[k+1]}(p)$写成$f(f^{[k]}(p))$，归纳假设完成该步骤。该文件已与Mathlib核对。

```lean
import Mathlib

/-- The map f(x, y) = (x/2, 2y - 7x²/4) of the parabola example. -/
noncomputable def stmF (p : ℝ × ℝ) : ℝ × ℝ := (p.1 / 2, 2 * p.2 - 7 / 4 * p.1 ^ 2)

/-- The function w(x, y) = y - x² doubles along the map. -/
theorem stmF_doubles (p : ℝ × ℝ) :
    (stmF p).2 - (stmF p).1 ^ 2 = 2 * (p.2 - p.1 ^ 2) := by
  simp only [stmF]
  ring

/-- The parabola y = x² is invariant. -/
theorem stmF_parabola (p : ℝ × ℝ) (h : p.2 = p.1 ^ 2) :
    (stmF p).2 = (stmF p).1 ^ 2 := by
  have hw := stmF_doubles p
  rw [h, sub_self, mul_zero, sub_eq_zero] at hw
  exact hw

/-- Along an orbit, w(f^k(p)) = 2^k w(p). -/
theorem stmF_iterate (k : ℕ) (p : ℝ × ℝ) :
    (stmF^[k] p).2 - (stmF^[k] p).1 ^ 2 = 2 ^ k * (p.2 - p.1 ^ 2) := by
  induction k generalizing p with
  | zero => simp
  | succ k ih =>
    rw [Function.iterate_succ_apply', stmF_doubles, ih, pow_succ]
    ring
```
:::

::: solution exr:stm-hadamard
1. 阿达马考虑平面内固定点附近的一个点变换，它的两个乘子都是实数，一个模大于$1$，一个模小于$1$。这是可微映射的鞍点。@thm:stm-unstable-manifold只要求一个$C^1$微分同胚和一个双曲不动点，维数不限。
2. 他取一条过不动点、切于扩张方向的曲线，反复应用变换；相继的像收敛到一条不变曲线。这就是@prop:stm-global-graph中$\sigma_{k+1} = \Gamma\sigma_k$的迭代，其中把图的像看作一张新图。
3. 该注记指出，同样的方法在高维中给出不变曲面。@prop:stm-global-graph和@thm:stm-unstable-manifold在$\mathbb{R}^n$中证明了这一点，其中这些图是从$E^u$到$E^s$的映射。读者应核对注记中的确切表述。
:::

::: solution exr:stm-perron-paper
1. 佩龙研究$x' = Bx + g(t, x)$，其中在$0$附近$g(t, x)$相对于$\lVert x \rVert$较小，并对$t$一致成立。若$B$有$k$个特征值实部为负，且没有特征值在虚轴上，则趋于$0$的解构成一个含$k$个参数的族，这些参数就是初始稳定部分。
2. 他把解写成某个积分方程的不动点。该积分方程把稳定部分从初始时刻向前积分，把不稳定部分从无穷远向后积分。这就是@eq:stm-perron-flow，他用逐次逼近法求解它。
3. @thm:stm-stable-manifold-flows的收缩步骤仅使用$G$在$z$中的利普希茨常数的上界，并且当该上界在$t$中一致成立时有效。结论成为一个依赖于初始时间的稳定集。对于每一个$t_0$，从时间$t_0$开始并趋近于$0$的解，其轨迹位于一个从$E^s$到$E^u$的映射$\psi_{t_0}$的图上。通过时间一映射的光滑性步骤需要自治系统。
:::
