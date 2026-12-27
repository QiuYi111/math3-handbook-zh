---
title: 练习
---

::: exercise exr:lmm-ab2 {level=1}
由@eq:lmm-ab推导出 AB² 的系数：在$t_n$和$t_{n + 1}$处对$f$进行插值，并在$[t_{n + 1}, t_{n + 2}]$上积分。然后计算@prop:lmm-adams-coefficients的$\gamma_2$。
:::

::: exercise exr:lmm-am-polys {level=1}
写出 AM2 和 AM3 的$\rho$和$\sigma$，并验证两种方法都是一致的。
:::

::: exercise exr:lmm-consistency-three {level=1}
哪些方法是相容的？哪些是零稳定的？

1. $y_{n + 2} - y_n = 2h f_{n + 2}$.
2. $y_{n + 3} - y_n = 3h f_{n + 1}$.
3. $y_{n + 2} - 2 y_{n + 1} + y_n = h (f_{n + 1} - f_n)$.
:::

::: exercise exr:lmm-bdf2-roots {level=1}
求 BDF2 的 $\rho$ 的根。用 $y_0 = 1$ 和 $y_1 = 1 + \varepsilon$ 求解 BDF2 的递推关系式 $y' = 0$，并求 $y_n$ 的极限。
:::

::: exercise exr:lmm-leapfrog-order {level=2}
计算显式中点法则 $y_{n + 2} - y_n = 2h f_{n + 1}$ 的 $C_0, \dots, C_3$。给出其阶数和误差常数，并判断其是否零稳定。
:::

::: exercise exr:lmm-error-constants {level=2}
利用@eq:lmm-constants计算 AB2 和 AM2 的误差常数，并用这些常数解释@fig:lmm-adams-errors中阶数为 2 的两条曲线之间的因子 5。
:::

::: exercise exr:lmm-double-root {level=2}
求 $x_{n + 2} - 2 x_{n + 1} + x_n = 0$ 的通解，以及满足 $x_0 = 1$、$x_1 = 1.1$ 的解。然后解释为何使用 $\rho(\zeta) = (\zeta - 1)^{2}$ 的方法无法收敛。
:::

::: exercise exr:lmm-milne-stable {level=2}
证明米尔恩-辛普森方法是零稳定的。然后求解$\rho(\zeta) - h \lambda \sigma(\zeta)$在$h \lambda$到一阶的两个根。
:::

::: exercise exr:lmm-pece2 {level=2}
对$y' = -y$、$h = 0.1$、$y_0 = 1$、$y_1 = e^{-0.1}$采用AB2和AM2方法做一个PECE步。将米尔恩估计@eq:lmm-milne与真实误差$y_2$进行比较。
:::

::: exercise exr:lmm-bdf3 {level=2}
由@eq:lmm-bdf推导出BDF3，並利用@eq:lmm-constants驗證其階數為3，誤差常數為$-\frac{1}{4}$。
:::

::: exercise exr:lmm-barrier-compute {level=2 compute=true}
使用 `examples/C1/multistep/` 中的 `New`、`Order`、`ErrorConstant`、`RootCondition`、`AdamsMoulton` 和 `BDF`。

1. 求$y_{n + 3} - y_n = \frac{3h}{8} (f_{n + 3} + 3 f_{n + 2} + 3 f_{n + 1} + f_n)$的阶数和误差常数。
2. 求隐式三步法的六阶顺序条件及显式四步法的七阶顺序条件，使用精确分数表示，并验证两者均不具备零稳定性。
3. 求 AM5（4 步）和 BDF4 的阶数，并验证两者均满足屏障条件。
:::

::: exercise exr:lmm-repeated-root {level=3}
不用若尔当标准形证明@thm:lmm-difference-equation。证明当$\zeta$是$m > l$重根时，$n^{l} \zeta^{n}$是@eq:lmm-difference的解，并证明这$k$个数列线性无关。
:::

::: exercise exr:lmm-explicit-two {level=3}
在显式二步法中，恰好存在一种三阶方法，即@prop:lmm-unstable-example法；且每一个零稳定的显式二步法的阶数至多为2。
:::

::: exercise exr:lmm-wrong-equation {level=3}
设$\rho(1) = 0$，设$\rho$满足根条件且设$\sigma(1) \ne 0$。证明方法$(\rho, \sigma)$收敛于$y' = K f(t, y)$的解，收敛阶为$K = \sigma(1)/\rho'(1)$，并将其应用于$y_{n + 2} - y_n = h f_{n + 1}$。
:::

::: exercise exr:lmm-leapfrog {level=3}
用显式中点法则求解$y' = -y$、$y(0) = 1$。求$\zeta^{2} + 2h \zeta - 1$的根$\zeta_1, \zeta_2$，证明$\zeta_2 \approx -e^{h}$，并解释为何计算解呈现振荡，其振幅增长类似于$e^{t}$。用Go代码对$h = 0.01$进行验证，直至$t = 20$。
:::

::: exercise exr:lmm-dahlquist {level=4 source=dahlquist1956}
阅读 Dahlquist 论文中关于顺序障碍的证明。完成文中@sec:lmm-first-barrier所概述的通用证明，包括$z / \log \frac{1 + z}{1 - z}$中系数的符号。
:::

::: exercise exr:lmm-adams-history {level=4 source=bashforth1883}
兰兰在1883年巴什福特所著的一本关于流体滴落的书中解释了他的方法。找出他使用的是几阶方法以及他的方法是如何开始的，并将他的公式与@hairer1993第III章中阿达姆斯方法的后向差分形式进行比较。
:::

## 谈谈它

- @fig:lmm-opening 方法的局部误差比 AB2 小，却仍然失效。你该如何向一个相信方法阶数的人解释这一点？
- 零稳定性仅取决于$\rho$，而阶数取决于$\rho$和$\sigma$。为何屏障仍涉及两者？
- 同事在处理衰减解的问题时，使用了米尔恩-辛普森方法，发现计算后期出现剧烈振荡。我建议：检查步长是否过大，考虑改用更稳定的数值方法，例如龙格-库塔法或线性多步法中的阿达姆斯法。此外，可尝试引入阻尼项或调整边界条件以抑制振荡。若问题具有强衰减特性，也可考虑采用自适应步长控制策略。
- 小项目：编写一个Adams PECE算法代码，采用Milne方法进行步长控制，并通过插值改变步长，同时与Dormand-Prince方法在开普勒问题上进行比较，使用$e = 0.5$和$e = 0.9$。
