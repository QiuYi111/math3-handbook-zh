---
title: 练习
---

::: exercise exr:ode-verify {level=1}
验证每个函数在给定区间上是否满足方程。

1. $y = x e^x$在$\mathbb{R}$上是$y' = y + e^x$的解。
2. $y = 1/(1 + x^2)$在$\mathbb{R}$上是$y' = -2x y^2$的解。
3. $y = \sqrt{x}$在$(0, \infty)$上是$2 x y' = y$的解。
4. $y = 3 \cos x - \sin x$满足$y'' + y = 0$，且$y(0) = 3$，$y'(0) = -1$。
:::

::: exercise exr:ode-separable-practice {level=1}
求解，并给出包含 0 的最大区间，使得解存在。

1. $y' = x^2/y$, $y(0) = 1$.
2. $y' = 1 + y^2$, $y(0) = 1$.
3. $y' = y \cos x$, $y(0) = 2$.
:::

::: exercise exr:ode-linear-practice {level=1}
用积分因子求解。

1. $y' + 3y = 6$, $y(0) = 0$.
2. $y' - 2xy = x$, $y(0) = 0$.
3. 在$(0, \infty)$上解$x y' + y = x^2$，且$y(1) = 1$。
:::

::: exercise exr:ode-euler-hand {level=1}
取$h = 0.25$，对$y' = -2xy$、$y(0) = 1$做四步欧拉法。将$y_4$与$x = 1$处的解$e^{-x^2}$比较。
:::

::: exercise exr:ode-cooling {level=2}
根据牛顿冷却定律，房间温度恒为$A$时，物体的温度$T$满足$T' = -k(T - A)$，其中常数$k > 0$。

1. 在$T(0) = T_0$条件下解这个方程。
2. 一杯茶在$90\,^\circ\mathrm{C}$时，房间温度为$20\,^\circ\mathrm{C}$，五分钟后变为$80\,^\circ\mathrm{C}$。求$k$。
3. 茶何时到达$50\,^\circ\mathrm{C}$？
:::

::: exercise exr:ode-logistic-solve {level=2}
1. 通过求导验证@eq:ode-logistic-solution满足每个$y_0 > 0$的逻辑斯蒂方程。
2. 证明对于$0 < y_0 < K/2$，解在$K/2$处穿过$t^* = \ln(K/y_0 - 1)/r$，且其图像关于点$(t^*, K/2)$：$y(t^* + s) + y(t^* - s) = K$对称。
3. $y_0 < 0$的情况是什么？这对一个种群有重要意义吗？
:::

::: exercise exr:ode-oscillator {level=2}
设 $\omega > 0$。

1. 设$y'' + \omega^2 y = 0$在$\mathbb{R}$上，且设$z(x) = y(x/\omega)$。证明$z'' + z = 0$，并由此得出@thm:sin-cos-ode得$y = a \cos \omega x + b \sin \omega x$。
2. 0.5 公斤的质量悬挂在弹簧上，弹簧每米提供 $\kappa = 50$ 牛顿的力。求其周期。
:::

::: exercise exr:ode-blow-up {level=2}
1. 解$y' = y^3$，$y(0) = 1$。解趋近于无穷大时在哪里？
2. 求解 $y' = y^3$、$y(0) = c$以得 $c > 0$，并证明该解在 $(-\infty, 1/(2c^2))$上存在。
3. 用@thm:linear-first-order说明：若$p$和$q$在$\mathbb{R}$上连续，则这样的线性方程没有这种解。
:::

::: exercise exr:ode-picard-practice {level=2}
1. 计算$\varphi_1, \varphi_2, \varphi_3$的皮卡迭代，对于$y' = x + y$、$y(0) = 0$。
2. 猜测$\varphi_n$，并求它的极限。
3. 以线性方程求解该方程，并进行比较。
:::

::: exercise exr:ode-bernoulli {level=2}
一个具有实数$m \ne 0, 1$的方程$y' + p(x) y = q(x) y^m$称为伯努利方程。

1. 证明对于正解$y$，函数$v = y^{1 - m}$满足线性方程$v' + (1 - m) p\, v = (1 - m) q$。
2. 将逻辑方程写成这种形式，解出$v = 1/y$，并再次得到@eq:ode-logistic-solution。
:::

::: exercise exr:ode-continuous-dependence {level=3}
设$f$满足@thm:picard-lindelof的条件，且$y$与$z$在$[x_0, x_0 + h]$上是满足$y(x_0) = y_0$与$z(x_0) = z_0$的解。

1. 证明 $|y(x) - z(x)| \le |y_0 - z_0|\, e^{L(x - x_0)}$。
2. 证明$y' = y$的界无法再改进。
3. 对于$y' = y - x$，经过$(0, 1)$和$(0, 1.001)$的解已知来自@ex:ode-linear-direction。它们在$x = 10$时相距多远？
:::

::: exercise exr:ode-lipschitz {level=3}
设 $R = [-1, 1] \times [-1, 1]$。

1. 在$y$上，关于$R$，函数$\sin(xy)$、$xy^2$、$\sqrt{|y|}$和$x|y|$中哪些满足利普希茨条件？给出一个常数，或者证明不存在这样的常数。
2. 求$y' = \sqrt{|y|}$、$y(0) = 0$的两个解。
:::

::: exercise exr:ode-euler-stability {level=3}
设$\lambda > 0$，考虑$y' = -\lambda y$，$y(0) = 1$。

1. 证明欧拉法给出$y_k = (1 - \lambda h)^k$；并证明当且仅当$h < 2/\lambda$时，才有当$k \to \infty$时$y_k \to 0$。
2. 证明海恩法给出$y_k = (1 - \lambda h + \tfrac12 \lambda^2 h^2)^k$。对于哪些$h$，它趋于0？
3. 兰兰使用$y_{k+1} = y_k + h f(x_{k+1}, y_{k+1})$。证明对该方程而言，它给出$y_k = (1 + \lambda h)^{-k}$，对于所有$h > 0$，其值趋于0。
:::

::: exercise exr:ode-heun-order {level=3 compute=true}
1. 使用`examples/N1/euler`的 Go 代码或自行编写程序，计算欧拉法和海恩法在$x = 2$处对$y' = -2xy$、$y(0) = 1$，以$h = 0.1 \cdot 2^{-j}$步长进行$j = 0, \dots, 6$时的误差。验证误差比值趋近于 2 和 4。
2. 证明对$y' = y$使用海恩法的一步具有局部误差$e^h - (1 + h + h^2/2)$，且该误差介于$h^3/6$与$h^3 e^h/6$之间。
3. 编写经典龙格-库塔法的程序，其中包含四个斜率$s_1 = f(x_k, y_k)$、$s_2 = f(x_k + h/2, y_k + h s_1/2)$、$s_3 = f(x_k + h/2, y_k + h s_2/2)$、$s_4 = f(x_k + h, y_k + h s_3)$和$y_{k+1} = y_k + h(s_1 + 2s_2 + 2s_3 + s_4)/6$。你发现哪个比值？
:::

::: exercise exr:ode-peano {level=4 source=peano1890}
证明皮亚诺定理：若$f$在矩形区域$R$上连续，且该区域满足@thm:picard-lindelof与$|f| \le M$，则初值问题在$J = [x_0, x_0 + h]$上至少存在一个解。使用步长为$h/n$的欧拉多边形$\psi_n$。

1. 证明每一个$\psi_n$都保持在$R$中，并且$|\psi_n(s) - \psi_n(t)| \le M|s - t|$。
2. 利用@thm:bolzano-weierstrass和对角线论证，找出在一个有理点集合$J$上逐点收敛的子列，然后在$J$上一致收敛。
3. 利用$f$在$R$上的一致连续性，证明该极限满足@eq:ode-integral-equation。
:::

## 谈谈它

- 方程$y' = 3y^{2/3}$有许多解来自$y(0) = 0$。与同伴讨论，这是否是模型的缺陷，还是自然界的真实情况？一个球在曲线$y = x^3$上会怎样？
- 用@fig:ode-direction-field向朋友解释：为什么$y' = y - x$的初值有一个小误差，到$x = 10$时就会变成大误差，以及为什么任何数值方法都无法避免这一点。
- 小项目：用欧拉法和海恩法、以越来越小的步长求解$y' = x^2 + y^2$，$y(0) = 0$。解在$x = 2.0$附近趋于无穷大。求这个点，精确到三位有效数字，并讨论你如何知道这三位数字是对的。
