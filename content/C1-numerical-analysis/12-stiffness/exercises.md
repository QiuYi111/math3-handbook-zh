---
title: 练习
---

::: exercise exr:stf-three-r {level=1}
求显式欧拉法、隐式欧拉法和梯形法的稳定性函数$R(z)$，分别从方法本身和@eq:stf-stability-function中的它们的表求出。
:::

::: exercise exr:stf-euler-step {level=1}
欧拉显式法应用于$y' = -100 \, y$。求出计算解不增长的最大步长$h$，以及解不改变符号的最大步长。
:::

::: exercise exr:stf-ab2-poly {level=1}
写出 AB2 的稳定性多项式$\rho(\zeta) - z \sigma(\zeta)$，并求它在$z = -1$处的根。$z = -1$是否位于 AB2 的稳定区域内？
:::

::: exercise exr:stf-midpoint {level=1}
显式中点法$y_1 = y_0 + h f(t_0 + \frac{1}{2} h, y_0 + \frac{1}{2} h f(t_0, y_0))$是 A-稳定的吗？隐式中点法则@sec:stf-implicit-rk是 A-稳定的吗？
:::

::: exercise exr:stf-rk4-r {level=2}
从 RK4 的表格形式@eq:stf-stability-function出发计算它的$R(z)$。再求其稳定性区间在实轴上的左端点，精确到三位数字。
:::

::: exercise exr:stf-trapezoid-l {level=2}
证明梯形法是 A-稳定的，但不是 L-稳定的。将其应用于$y' = -10^{4} (y - \cos t) - \sin t$，取$y(0) = 2$和$h = 0.1$，描述前五步的误差。
:::

::: exercise exr:stf-am1-locus {level=2}
求 AM1 的边界轨迹，AM1 即作为单步多步法的隐式欧拉法。曲线的哪一侧是绝对稳定区域？
:::

::: exercise exr:stf-bdf2-a-stable {level=2}
证明BDF2的边界轨迹满足$\operatorname{Re} z(\theta) = (1 - \cos \theta)^{2}$。利用@prop:stf-boundary-locus可得BDF2是A-稳定的。
:::

::: exercise exr:stf-gauss-one {level=2}
由@def:stf-collocation求出单级（一个阶段）的高斯方法，并证明它就是隐式中点法则。它的阶数是多少？
:::

::: exercise exr:stf-rk4-robertson {level=2}
在$t = 40$处，@eq:stf-robertson的解为$y \approx (0.7158, \, 9.186 \cdot 10^{-6}, \, 0.2842)$。写出该处的雅可比矩阵并求其特征值。估计RK4方法的最大稳定步长，以及若此步长在整个区间上保持不变，则在$[0, 40]$上所需的RK4步数。
:::

::: exercise exr:stf-robertson-compute {level=2 compute=true}
使用来自`examples/C1/stiff/`的`Radau`、`BDF2`、`Robertson`、`RobertsonJac`，以及来自`examples/C1/ode/`的`DoPri`。

1. 用 Radau IIA 和 BDF2 在相对容差$10^{-6}$和$10^{-8}$下求解@eq:stf-robertson在$[0, 40]$上的解，并用 Dormand-Prince 法在相对容差$10^{-6}$下求解。记录步数、函数求值次数和被拒绝的步数。
2. 说明每种隐式方法的步数如何随容差变化，并依据其阶数解释这种变化。
:::

::: exercise exr:stf-explicit-bound {level=3}
@thm:stf-explicit-not-a-stable指出显式龙格-库塔方法的区域是有界的。将这一结论量化：若一个具有$s$个阶段且阶数至少为1的显式方法在实区间$[-\beta, 0]$上稳定，则$\beta \le 2 s^{2}$。证明$R(z) = T_s(1 + z/s^{2})$达到该上界，其中$T_s$是切比雪夫多项式。
:::

::: exercise exr:stf-pade {level=3}
证明具有$s$个阶段的插值法的稳定性函数是一个分子次数不超过$s$、分母次数不超过$s$的有理函数。对于高斯方法，其稳定性函数是$e^{z}$的帕德逼近，分子次数为$s$，分母次数为$s$；对于拉达乌IIA方法，其稳定性函数的分子次数为$s - 1$，分母次数为$s$。
:::

::: exercise exr:stf-barrier-two {level=3}
手工证明@thm:stf-second-barrier中关于$k = 2$的结论。证明阶数至少为 3 的隐式二步法只能是$\rho(\zeta) = (\zeta - 1)(\zeta - a)$和$\sigma(\zeta) = \frac{1}{12} ((5 + a) \zeta^{2} + 8 (1 - a) \zeta - (1 + 5 a))$，且其中没有零稳定的方法能是 A-稳定的。
:::

::: exercise exr:stf-bdf3-angle {level=3}
由 BDF3 的边界轨迹计算角$\alpha$。求使$\lvert \arg(-z(\theta)) \rvert$最小的$\theta$值，以及该处的点$z$。
:::

::: exercise exr:stf-dahlquist {level=4 source=dahlquist1963}
阅读达尔奎斯特1963年的论文。将他的第二个障碍的证明与@sec:stf-second-barrier中的六步进行比较，找出他使用具有正实部函数性质的地方。
:::

::: exercise exr:stf-order-stars {level=4 source=wanner1978}
阅读 Wanner、Hairer 和 Nørsett 如何利用阶星判断$e^{z}$的哪些帕德逼近是 A-稳定的。解释他们对分子次数为 0、分母次数为 3 的逼近的论证，并画出它的阶星。
:::

## 谈谈它

- @fig:stf-opening展示了在光滑解上显式对偶经过30217步的情况。你如何向同事解释为何减小容差无法解决这个问题？
- 二阶屏障对多步法成立，但对隐式龙格-库塔法不成立。龙格-库塔法为获得高阶A稳定性付出什么代价？
- 梯形法对刚性问题是否是良好的选择？其缺乏L稳定性在什么情况下会带来影响？
- 小项目：为 BDF 代码添加步长控制，以及从 BDF1 到 BDF5 的变阶。将它和 Radau IIA 在罗伯逊问题以及热方程@eq:stf-heat（$N = 100$）上进行比较。
