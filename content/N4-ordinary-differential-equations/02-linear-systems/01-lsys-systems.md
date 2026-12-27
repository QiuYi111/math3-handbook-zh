---
title: 高阶系统与高阶方程
---

一阶微分方程组含有若干关于一个变量$t$的未知函数$x_1, \dots, x_n$，并给出每个未知函数的导数作为$t$及全部未知函数的函数。把未知函数归入向量$\mathbf{x}(t) \in \mathbb{R}^n$，并将方程组写成$\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$。向量函数的导数逐个分量求取。本章讨论$\mathbf{f}$关于$\mathbf{x}$为仿射的系统，其中矩阵为常数矩阵。

::: definition def:lsys-linear-system (常系数线性系统)
设$A$为一个实$n \times n$矩阵，设$\mathbf{b}$为从区间$J$到$\mathbb{R}^n$的连续函数。该系统
$$ \mathbf{x}'(t) = A\mathbf{x}(t) + \mathbf{b}(t) \qquad (t \in J) $$ {#eq:lsys-system}
是一个**常系数线性系统**。解是一个可微函数$\mathbf{x} \colon J \to \mathbb{R}^n$，它在每个$t \in J$处满足@eq:lsys-system。若$\mathbf{b} = \mathbf{0}$，则系统是齐次的；$\mathbf{b}$是强迫项。
:::

::: lean def:lsys-linear-system
:::

线性性质推出两个事实。齐次系统$\mathbf{x}' = A\mathbf{x}$的解构成一个向量空间，因为解的组合$c\mathbf{x} + d\mathbf{y}$仍然是解。如果$\mathbf{x}_p$是@eq:lsys-system的一个解，那么@eq:lsys-system的解恰好是形如$\mathbf{x}_p + \mathbf{y}$的函数，其中$\mathbf{y}$是齐次系统的解：两个@eq:lsys-system的解之差满足$\mathbf{y}' = A\mathbf{y}$。因此，整个问题分成两部分：齐次系统和一个特解。这与N1中关于一个线性方程的分法相同。

## 高阶方程

阶数为$n$的方程给出了一个未知函数的$n$阶导数：
$$ y^{(n)} = F(t, y, y', \dots, y^{(n-1)}) . $$ {#eq:lsys-order-n}
把$y$的各阶导数作为新的未知量，它就变成一阶方程组。设$x_1 = y$、$x_2 = y'$、…、$x_n = y^{(n-1)}$。于是
$$ x_1' = x_2, \quad x_2' = x_3, \quad \dots, \quad x_{n-1}' = x_n, \quad x_n' = F(t, x_1, \dots, x_n) . $$ {#eq:lsys-reduction}
如果$y$满足@eq:lsys-order-n，那么$\mathbf{x} = (y, y', \dots, y^{(n-1)})$满足@eq:lsys-reduction。如果$\mathbf{x}$满足@eq:lsys-reduction，那么前$n - 1$个方程说明$x_k = x_1^{(k-1)}$，最后一个方程说明$y = x_1$满足@eq:lsys-order-n。因此，这两个问题的解相同。方程的初值$y(t_0), y'(t_0), \dots, y^{(n-1)}(t_0)$就是系统的初始向量$\mathbf{x}(t_0)$。

对于常系数线性方程，
$$ y^{(n)} + a_{n-1} y^{(n-1)} + \dots + a_1 y' + a_0 y = g(t) , $$ {#eq:lsys-linear-order-n}
该系统是线性的：$\mathbf{x}' = C\mathbf{x} + g(t)\mathbf{e}_n$，其伴随矩阵为【伴随矩阵】{.idx}
$$ C = \begin{bmatrix} 0 & 1 & 0 & \cdots & 0 \\ 0 & 0 & 1 & \cdots & 0 \\ \vdots & & & \ddots & \vdots \\ 0 & 0 & 0 & \cdots & 1 \\ -a_0 & -a_1 & -a_2 & \cdots & -a_{n-1} \end{bmatrix} . $$ {#eq:lsys-companion}
因此，关于线性方程组的每个结论，都适用于阶数为$n$的线性方程。@sec:lsys-order-n详细运用了这一点。

## 弹簧、电路与耦合的质量系统

::: example ex:lsys-spring (弹簧上的质量)
质量$m$悬挂在弹簧上，弹簧常数为$k > 0$。阻尼力是速度的$c \ge 0$倍，且有一个外力$f(t)$作用在质量上。设$y$为质点相对于平衡位置的位移。牛顿定律给出
$$ m y'' + c y' + k y = f(t) . $$ {#eq:lsys-spring}
取$\mathbf{x} = (y, y')$，则得到方程组
$$ \mathbf{x}' = \begin{bmatrix} 0 & 1 \\ -k/m & -c/m \end{bmatrix} \mathbf{x} + \begin{bmatrix} 0 \\ f(t)/m \end{bmatrix} . $$
该矩阵的迹为$-c/m$，行列式为$k/m$。A1在@ex:dyn-spring中使用了这个系统，来说明任何摩擦都会使自由弹簧最终停下来。
:::

::: example ex:lsys-rlc (RLC电路)
一个电阻$R$、一个线圈$L$和一个电容器$C$组成一个回路，回路中有一个电压源$E(t)$。设$q$为电容器上的电量，因此$i = q'$是电流。三个元件上的电压分别为$Ri$、$Li'$和$q/C$，根据基尔霍夫电压定律，它们的和为$E(t)$：
$$ L q'' + R q' + \frac{1}{C} q = E(t) . $$ {#eq:lsys-rlc}
这是@eq:lsys-spring换了名称。线圈相当于质量，电阻相当于摩擦，$1/C$相当于弹簧常数，电压相当于力。本章关于弹簧的每句话，也适用于电路。
:::

::: example ex:lsys-coupled (两个耦合的质量)
两个质量$m$分别挂在劲度系数为$k$的弹簧上，第三个劲度系数为$\kappa$的弹簧把它们连在一起。设$x_1$和$x_2$分别是它们偏离平衡位置的距离。连接弹簧被拉伸$x_2 - x_1$，它对第一个质量施加力$\kappa(x_2 - x_1)$，对第二个质量施加相反的力。因此
$$ m x_1'' = -k x_1 + \kappa (x_2 - x_1), \qquad m x_2'' = -k x_2 - \kappa (x_2 - x_1) . $$ {#eq:lsys-coupled}
作为一阶方程组，它有四个未知量$(x_1, x_2, x_1', x_2')$。和$u = x_1 + x_2$与差$v = x_1 - x_2$把它分开：
$$ m u'' = -k u, \qquad m v'' = -(k + 2\kappa) v . $$
这是两个无耦合的弹簧，角频率分别为$\omega_1 = \sqrt{k/m}$和$\omega_2 = \sqrt{(k + 2\kappa)/m}$。满足$v = 0$的解（此时两个质量一起运动）和满足$u = 0$的解（此时两个质量反向运动），是系统的两个【正常模】{.idx}。每个解都是这两个正常模的和。
:::

在@fig:lsys-opening中，有$m = k = 1$和$\kappa = 0.1$，所以$\omega_1 = 1$和$\omega_2 = \sqrt{1.2}$。初值$x_1(0) = 1$、$x_2(0) = 0$及零速度给出$u = \cos t$和$v = \cos \omega_2 t$。取$\delta = (\omega_2 - 1)/2$和$\sigma = (\omega_2 + 1)/2$，利用余弦的和差公式得到
$$ x_1 = \frac{\cos t + \cos \omega_2 t}{2} = \cos(\delta t) \cos(\sigma t), \qquad x_2 = \frac{\cos t - \cos \omega_2 t}{2} = \sin(\delta t) \sin(\sigma t) . $$
每个质量以角频率$\sigma \approx 1.05$摆动，但振幅按一个缓慢的包络变化。当$\delta t = \pi/2$时，即$t \approx 33$时，第一个质量停下来。耦合越弱，交换越慢。

用$u$和$v$把变量分离，这种基变换使系统的矩阵成为对角矩阵。接下来的几节对每个矩阵都这样做，也处理不能化为对角矩阵的矩阵。

::: pitfall pit:lsys-order-n-initial
阶数为$n$的方程需要$n$个初值。一个值$y(t_0)$不能确定$y'' = -y$的解：$\cos t$和$\cos t + \sin t$都从$1$开始。用系统的语言说，初值是向量$(y(t_0), y'(t_0))$，是平面上的一个点，而不是一个数。
:::

::: check chk:lsys-systems
1. 把$y'' + t y' - y = \sin t$写成一阶方程组。它是线性的吗？系数是常数吗？
2. $y''' - 2y'' + y = 0$的伴随矩阵是什么？
3. 在@ex:lsys-coupled中，哪些初值给出两个质量反向运动的纯正常模？
:::
