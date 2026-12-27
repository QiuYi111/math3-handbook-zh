---
title: 练习
---

::: exercise exr:osm-by-hand {level=1}
设$y' = t - y$，$y(0) = 1$，其解为$y = t - 1 + 2 e^{-t}$。

1. 用$h = 0.5$做两步欧拉法，并比较$y_2$与$y(1)$。
2. 用$h = 1$做一步经典龙格-库塔法。给出$k_1, \dots, k_4$以及$y_1$的误差。
:::

::: exercise exr:osm-heun-tableau {level=1}
1. 写出 Heun 方法（@alg:heun-method）的 Butcher 表，并检验@eq:osm-order-conditions中的二阶条件。哪个三阶条件不成立？
2. 若$f$是以$L$为 Lipschitz 常数的 Lipschitz 函数，证明其增量函数关于$y$是以$\Lambda = L (1 + \frac{1}{2} h L)$为常数的 Lipschitz 函数。
:::

::: exercise exr:osm-midpoint-lte {level=1}
计算中点法$y_{n + 1} = y_n + h f(t_n + \frac{1}{2} h, y_n + \frac{1}{2} h f(t_n, y_n))$的局部截断误差：

1. 对于$y' = \lambda y$，计算到$h^{4}$阶；
2. 对于$y' = 3 t^{2}$和$t_n = 0$，精确成立。

结果与二阶相符吗？
:::

::: exercise exr:osm-pendulum-system {level=1}
把单摆方程$u'' = -\sin u$，$u(0) = 1$，$u'(0) = 0$写成一阶方程组，并写出初始值。证明右端在最大范数下关于$L = 1$是 Lipschitz 的，且$E = \frac{1}{2} y_2^{2} - \cos y_1$沿解保持不变。
:::

::: exercise exr:osm-two-stage-order {level=2}
求具有$c = (0, \frac{2}{3})$、$a_{21} = \frac{2}{3}$和$b = (\frac{1}{4}, \frac{3}{4})$的方法的阶数。哪些三阶条件成立，哪个不成立？用$y' = y$验证你的答案。
:::

::: exercise exr:osm-two-stage-family {level=2}
求所有2级2阶的显式龙格-库塔方法。证明其中没有一个具有3阶。其中哪几个是 Heun 方法和中点法？
:::

::: exercise exr:osm-taylor-two {level=2}
对于$y' = t + y^{2}$，$y(0) = 0$：

1. 写出二阶泰勒方法。
2. 取$h = 0.1$做一步。
3. 解有展开式$y = \frac{1}{2} t^{2} + \frac{1}{20} t^{5} + \dots$。比较，并解释为何误差小于$h^{3}$。
:::

::: exercise exr:osm-implicit-newton {level=2}
设 $y' = -y^{2}$, $y(0) = 1$，解为 $1/(1 + t)$。

1. 写出步长为$h = 0.1$时一个隐式欧拉步的方程，并精确求解。
2. 从$z^{(0)} = 1$出发做两次牛顿迭代，并比较。
3. 证明当$hL < 1$时，隐式欧拉法的增量函数是以$\Lambda = L / (1 - hL)$为常数的 Lipschitz 函数。
:::

::: exercise exr:osm-discrete-gronwall {level=2}
一个带步长控制的程序使用步长$h_0, h_1, \dots$，其中$t_{n + 1} = t_n + h_n$。设$a_{n + 1} \le (1 + h_n \Lambda) a_n + \delta_n$，其中所有数$\ge 0$。证明
$$ a_n \le e^{\Lambda (t_n - t_0)} \Big( a_0 + \sum_{j = 0}^{n - 1} \delta_j \Big) . $$
对固定步长和$\delta_j = C h^{p + 1}$，由此得到什么？与@lem:osm-discrete-gronwall相比如何？
:::

::: exercise exr:osm-half-steps {level=2}
设一个$p$阶方法的局部误差为$C(t_n) h^{p + 1} + O(h^{p + 2})$，其中$C$光滑。推导出两个半步结果$w$的估计式@eq:osm-half-steps。然后证明$w + (w - y_h)/(2^{p} - 1)$的局部误差为$O(h^{p + 2})$。
:::

::: exercise exr:osm-arenstorf-work {level=2 compute=true}
用 Go 包`examples/C1/ode`在一个周期内求解 Arenstorf 问题@eq:osm-arenstorf，并在最大范数下测量误差$\lvert y(T) - y(0) \rvert$。

1. 使用 RK4 方法，以$20{,}000$和$40{,}000$为固定步长。由两个误差值及四阶精度，估算达到$10^{-6}$误差时$f$的函数求值次数。
2. 使用`DoPri`，取$\mathrm{tol} = 10^{-8}, 10^{-10}, 10^{-11}$，记录函数求值次数和误差。
3. 比较得到六位正确数字所需的计算成本。
:::

::: exercise exr:osm-order-three {level=3}
求所有3级3阶、满足$c_2 = \frac{1}{2}$和$c_3 = 1$的显式龙格-库塔方法。证明：若$f$与$y$无关，则该方法是辛普森法则。
:::

::: exercise exr:osm-stage-barrier {level=3}
证明@prop:osm-butcher-barrier中的第一个命题：有$s$级的显式龙格-库塔方法，其阶数至多为$s$。特别地，不存在3级4阶的显式方法。然后证明：一个$s$级、$s$阶的方法在$y' = y$上给出$y_{n + 1} = (1 + h + \dots + h^{s}/s!) \, y_n$。
:::

::: exercise exr:osm-trapezoid-energy {level=3}
设$A$是满足$A^{\mathsf T} = -A$的实矩阵，于是$y' = A y$的解具有恒定的欧几里得范数。

1. 证明梯形法对每个$h > 0$都精确保持$\lvert y_n \rvert_2$不变。
2. 更一般地，设$Q(y) = y^{\mathsf T} S y$，其中$S$对称，且$S A + A^{\mathsf T} S = 0$。证明梯形法保持$Q$不变。
3. 证明欧拉法和RK4对谐振子都不保持$\lvert y_n \rvert_2$。
:::

::: exercise exr:osm-step-formula {level=3}
由模型$\mathrm{err} \approx C h^{q + 1}$（其中$C$为常数）推导步长公式@eq:osm-step-formula。若模型完全成立，下一步的$\mathrm{err}$是多少？为什么它小于1是好事？如果程序控制的是每单位步长的误差$\mathrm{err}/h$而非每步误差，公式会有什么变化？
:::

::: exercise exr:osm-rooted-trees {level=4 source=butcher1963}
有根树是指有一个顶点被标为根的树。对于有$\lvert \mathsf t \rvert$个顶点的树$\mathsf t$，定义密度$\gamma(\mathsf t)$为$\gamma(\bullet) = 1$和$\gamma(\mathsf t) = \lvert \mathsf t \rvert \, \gamma(\mathsf t_1) \cdots \gamma(\mathsf t_m)$，其中$\mathsf t_1, \dots, \mathsf t_m$是根上方的子树。Butcher 定理指出，该方法的阶为$p$当且仅当对每个顶点数不超过$p$的树，有$\Phi(\mathsf t) = 1/\gamma(\mathsf t)$，其中基本权重$\Phi(\mathsf t)$由$b$和$A$构成。

1. 画出顶点数不超过4的全部8棵有根树，并计算它们的密度。
2. 找出构造$\Phi(\mathsf t)$的规则，并检验八个方程是@eq:osm-order-conditions。
3. 数一数有5个顶点的树有多少棵。
:::

::: exercise exr:osm-dormand-prince {level=4 source=dormand1980}
用精确有理数运算验证@eq:osm-dopri的权$b$满足@eq:osm-order-conditions的八个条件，并验证$\hat b$也满足。然后阅读 Dormand 和 Prince 如何选取系数，并解释为什么他们的方法对是为局部外推而设计的，与较旧的 Fehlberg 方法对不同。
:::

## 讨论

- 在单摆上，欧拉法会增加能量，因此从定性上讲是错误的，尽管其误差为$O(h)$。再找一个一阶方法给出定性错误的问题。
- 用户要求提供$\mathrm{tol} = 10^{-6}$，并期望答案有六位正确数字。请向用户说明容差控制了什么，以及它不控制什么。
- 你会在什么情况下选择用自动微分计算的泰勒方法，而不是龙格-库塔法对？
- 小项目：编写程序，绘制开普勒问题在偏心率$0.5$、$0.9$和$0.99$下`DoPri`的步长，并把最小步长与近日点处的距离联系起来。
