---
title: 答案与解法
---

## 自我检测

::: answer chk:ode-intro
1. $y' = 2x \cdot Ce^{x^2} = 2xy$条件$y(0) = C = 3$给出$y = 3e^{x^2}$。
2. 在$(1, 2)$处的斜率为$1 + 4 = 5$。斜率$x^2 + y^2$仅在原点处为0。
3. 由@ex:ode-antiderivative，$y = 2 + \int_0^x \cos t\,dt = 2 + \sin x$。
:::

::: answer chk:ode-exponential
1. $T_{1/2} = (\ln 2)/0.1 = 6.93$天。
2. 由@eq:ode-exp-solution，$y = 2e^{-3(x - 1)}$。
3. 每年$k = (\ln 2)/20$，而$e^{kt} = 10$提供$t = 20 \ln 10 / \ln 2 = 66.4$年。
:::

::: answer chk:ode-separable
1. $e^y y' = 1$，所以 $e^y = x + C$，而 $y(0) = 0$给出 $C = 1$。因此 $y = \ln(1 + x)$，在 $(-1, \infty)$上。
2. $y y' = x$，所以 $y^2 = x^2 + 1$。由于 $y(0) = 1 > 0$，$y = \sqrt{x^2 + 1}$，在 $\mathbb{R}$。
3. 由@eq:ode-logistic-solution，当$9 e^{-0.5t} = 1$时，得$y = 50$，因此为$t = 2 \ln 9 = 4.39$年。
:::

::: answer chk:ode-linear
1. $(e^{2x} y)' = 4e^{2x}$，所以 $e^{2x} y = 2e^{2x} - 2$ 和 $y = 2 - 2e^{-2x}$。
2. $(y/x)' = (y' - y/x)/x = 1$，所以 $y/x = x + C$ 和 $y = x^2 + Cx$。
3. 由@ex:ode-forced，$y(x) - \tfrac12(\sin x - \cos x) = Ce^{-x}$与$C = y(0) + \tfrac12$。
:::

::: answer chk:ode-oscillator
1. $y = 2 \cos x - \sin x$，由@thm:sin-cos-ode得出。
2. $R = \sqrt 2$ 和 $\cos \varphi = \sin \varphi = 1/\sqrt 2$，所以 $\varphi = \pi/4$ 和 $\cos x + \sin x = \sqrt 2 \cos(x - \pi/4)$。
3. $(\sin 2x)'' = -4 \sin 2x$，所以 $y'' + y = -3 \sin 2x$，不等于 0。该函数满足 $y'' + 4y = 0$。
:::

::: answer chk:ode-picard
1. $\varphi_1 = 1 + x^2$, $\varphi_2 = 1 + \int_0^x 2t(1 + t^2)\,dt = 1 + x^2 + x^4/2$, $\varphi_3 = 1 + x^2 + x^4/2 + x^6/6$。这些是级数$e^{x^2}$的部分和，即解。
2. 是的，根据$L = 1$，因为$\big| |y| - |z| \big| \le |y - z|$。否对于$\sqrt{|y|}$：由$z = 0$可知，商$\sqrt{|y|}/|y| = 1/\sqrt{|y|}$在$y \to 0$时无界。
3. 在$R$上，我们有$|1 + y^2| \le 2 = M$和$|y^2 - z^2| \le 2|y - z|$，所以$L = 2$和$h = \min(1, \tfrac12) = \tfrac12$。解$\tan x$存在于$(-\pi/2, \pi/2)$上，该区间更长。
:::

::: answer chk:ode-euler
1. $y_1 = 1 + 0.5 \cdot 1 = 1.5$和$y_2 = 1.5 + 0.5 \cdot (0.5 + 1.5) = 2.5$。解具有$y(1) = 2e - 2 = 3.4366$，因此误差为$0.94$。
2. $s_1 = 1$和$s_2 = 1 + h$，所以$y_1 = 1 + \tfrac12 h (2 + h) = 1 + h + h^2/2$。这是$e^h$系列的开端，差异约为$h^3/6$。
3. 欧拉法的误差约为$ch$，所以$h$必须缩小10倍。赫恩法的误差约为$ch^2$，其缩放因子为$\sqrt{10} = 3.16$。
:::

## 练习题

::: solution exr:ode-verify
1. $y' = e^x + x e^x = e^x + y$.
2. $y' = -2x/(1 + x^2)^2 = -2x y^2$.
3. $y' = 1/(2\sqrt x)$，所以 $2xy' = \sqrt x = y$。
4. $y'' = -3 \cos x + \sin x = -y$，$y(0) = 3$和$y'(0) = -3 \sin 0 - \cos 0 = -1$。
:::

::: solution exr:ode-separable-practice
1. $y y' = x^2$给出$y^2 = 1 + \tfrac23 x^3$，所以$y = \sqrt{1 + 2x^3/3}$，对于$x > -(3/2)^{1/3} = -1.1447$。
2. $y'/(1 + y^2) = 1$给出$\arctan y = x + \pi/4$，因此$y = \tan(x + \pi/4)$，在$(-3\pi/4, \pi/4)$上。
3. $y'/y = \cos x$给出$\ln(y/2) = \sin x$，因此$y = 2e^{\sin x}$，在$\mathbb{R}$上。
:::

::: solution exr:ode-linear-practice
1. $(e^{3x} y)' = 6e^{3x}$，所以 $y = 2 - 2e^{-3x}$。
2. 由$P = -x^2$：$(e^{-x^2} y)' = x e^{-x^2}$，得$e^{-x^2} y = \tfrac12 - \tfrac12 e^{-x^2}$和$y = \tfrac12 (e^{x^2} - 1)$。
3. $(xy)' = xy' + y = x^2$，所以 $xy = x^3/3 + C$，而 $y(1) = 1$给出 $C = \tfrac23$。因此 $y = x^2/3 + 2/(3x)$。
:::

::: solution exr:ode-euler-hand
步骤得出$y_1 = 1$、$y_2 = 0.875$、$y_3 = 0.65625$和$y_4 = 0.41015625$。解在$e^{-1} = 0.367879$处有$x = 1$，因此误差为$0.0423$。
:::

::: solution exr:ode-cooling
1. $u = T - A$满足$u' = -ku$，所以$T(t) = A + (T_0 - A) e^{-kt}$由@thm:exp-ode-unique。
2. $20 + 70 e^{-5k} = 80$ 每分钟给出 $k = \ln(7/6)/5 = 0.03083$。
3. $70 e^{-kt} = 30$给出$t = \ln(7/3)/k = 27.5$分钟。
:::

::: solution exr:ode-logistic-solve
1. 设$c = K/y_0 - 1$和$D = 1 + ce^{-rt}$，所以$y = K/D$。则$y' = Krce^{-rt}/D^2$，且$ry(1 - y/K) = r(K/D)(D - 1)/D = Krce^{-rt}/D^2$。也$y(0) = K/(1 + c) = y_0$。对于$y_0 > 0$我们有$c > -1$，所以$D > 0$对$t \ge 0$。
2. $y = K/2$当且仅当$ce^{-rt} = 1$，即$t = (\ln c)/r = t^*$，且当$y_0 < K/2$时$c > 1$。由于$ce^{-rt^*} = 1$，我们得到$y(t^* \pm s) = K/(1 + e^{\mp rs})$，以及$\dfrac{1}{1 + e^{-rs}} + \dfrac{1}{1 + e^{rs}} = 1$。
3. 对于$y_0 < 0$我们有$c < -1$，而$D$在$t_1 = \ln(-c)/r > 0$处为0。解值减小并趋近于$-\infty$，当$t \to t_1$趋于无穷大时。人口永远不会为负数，因此该情形对模型没有意义。
:::

::: solution exr:ode-oscillator
1. 由链式法则得 $z'(x) = y'(x/\omega)/\omega$ 和 $z''(x) = y''(x/\omega)/\omega^2 = -y(x/\omega) = -z(x)$。因此 $z = a \cos + b \sin$，以及 $y(x) = z(\omega x) = a \cos \omega x + b \sin \omega x$。
2. 每秒$\omega = \sqrt{50/0.5} = 10$，所以周期为$2\pi/10 = 0.628$秒。
:::

::: solution exr:ode-blow-up
1. $y'/y^3 = 1$给出$\tfrac12(1 - y^{-2}) = x$，因此$y = 1/\sqrt{1 - 2x}$适用于$x < \tfrac12$。当$x \to \tfrac12$趋近于无穷大时，它趋于无穷。
2. 同样地，$y = c/\sqrt{1 - 2c^2 x}$，对于 $x < 1/(2c^2)$。
3. 由@thm:linear-first-order可知，解在整个$\mathbb{R}$上存在。它在该区间上连续，因此在每个闭区间上有界，由@thm:extreme-value可知，且它在有限点处不会趋于无穷大。
:::

::: solution exr:ode-picard-practice
1. $\varphi_1 = \int_0^x t\,dt = x^2/2$，$\varphi_2 = \int_0^x (t + t^2/2)\,dt = x^2/2 + x^3/6$，和$\varphi_3 = x^2/2 + x^3/6 + x^4/24$。
2. $\varphi_n = \sum_{k=2}^{n+1} x^k/k!$，由数学归纳法。极限为 $e^x - 1 - x$。
3. $(e^{-x} y)' = x e^{-x}$给出$e^{-x} y = 1 - (x + 1) e^{-x}$，所以$y = e^x - x - 1$，是同一个函数。
:::

::: solution exr:ode-bernoulli
1. $v' = (1 - m) y^{-m} y' = (1 - m) y^{-m} (q y^m - p y) = (1 - m)(q - p v)$.
2. 逻辑方程为 $y' - ry = -(r/K) y^2$，其中 $m = 2$、$p = -r$ 和 $q = -r/K$。因此 $v = 1/y$ 满足 $v' + rv = r/K$，解为 $v = 1/K + (1/y_0 - 1/K)e^{-rt}$，由 @thm:linear-first-order 得出。则 $y = 1/v$ 是 @eq:ode-logistic-solution。
:::

::: hint exr:ode-continuous-dependence
将@thm:gronwall应用于$u = |y - z|$，并结合$C = |y_0 - z_0|$。对于$y' = y$，其差值恰好是$(y_0 - z_0)e^{x - x_0}$。在第3部分中，距离是$0.001\, e^{10} = 22.0$。
:::

::: hint exr:ode-lipschitz
对于$\sin(xy)$和$xy^2$，使用@prop:mvt-lipschitz，结合导数$x \cos(xy)$和$2xy$代入$y$。对于$x|y|$，使用$\big| |y| - |z| \big| \le |y - z|$。对于$\sqrt{|y|}$，与$z = 0$比较。在第二部分，尝试$y = x^2/4$用于$x \ge 0$。
:::

::: hint exr:ode-euler-stability
第一部分，$|1 - \lambda h| < 1$当且仅当$0 < \lambda h < 2$。第二部分，借助$s = \lambda h$，数$1 - s + s^2/2$至少为$\tfrac12$，且它小于1当且仅当$0 < s < 2$。第三部分，解$y_{k+1} = y_k - \lambda h y_{k+1}$得$y_{k+1}$。
:::

::: hint exr:ode-heun-order
$x = 2$处的解是$e^{-4}$。在第2部分中，局部误差是$\sum_{k \ge 3} h^k/k!$。在第3部分中，比值趋近于16：该方法具有4阶精度。
:::

::: hint exr:ode-peano
在第2步中，对每个$\varepsilon > 0$选取有限个有理点$J$，且它们之间的间隔小于$\varepsilon/(3M)$；第1步的界控制了这些点之间的值。在第3步中，$\psi_n'$在每一步的左端等于$f$，而$f$（在矩形形式下为@thm:heine-cantor）的均匀连续性使得它与$f(t, \psi_n(t))$的差值很小。
:::
