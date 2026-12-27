---
title: 初值问题
---

N1 研究了单个未知函数的初值问题@eq:ode-ivp。本章的未知量是函数$y : [t_0, T] \to \mathbb{R}^{n}$，问题为
$$ y'(t) = f(t, y(t)), \qquad y(t_0) = y_0 , $$ {#eq:osm-ivp}
其中$f : [t_0, T] \times \mathbb{R}^{n} \to \mathbb{R}^{n}$，$y_0 \in \mathbb{R}^{n}$。我们把变量写作$t$，表示时间；N1 中则写作$x$。

## 存在性与差值的增长

固定$\mathbb{R}^{n}$上的一个范数$\lvert \cdot \rvert$。程序使用最大范数。若函数$f$关于$y$满足 Lipschitz 条件，常数为$L$，即
$$ \lvert f(t, y) - f(t, z) \rvert \le L \, \lvert y - z \rvert \quad \text{for all } t \in [t_0, T] \text{ and } y, z \in \mathbb{R}^{n} . $$ {#eq:osm-lipschitz}
若$f$关于$y$具有连续偏导数，且 Jacobian 矩阵$\partial f / \partial y$在凸集上的算子范数至多为$L$，则@eq:osm-lipschitz在该集上成立。这是 N2 的中值不等式。

Picard–Lindelöf 定理（@thm:picard-lindelof）和 Grönwall 不等式（@thm:gronwall）的证明只通过三角不等式使用绝对值，即$\lvert \int g \rvert \le \int \lvert g \rvert$。该不等式对向量函数$g$和任意范数都成立：由三角不等式，它对黎曼和成立，因此对积分也成立。所以这两个结论在$\mathbb{R}^{n}$中逐字成立。若$f$连续且满足@eq:osm-lipschitz，则@eq:osm-ivp在$[t_0, T]$上恰有一个解，且两个解$y$和$z$满足
$$ \lvert y(t) - z(t) \rvert \le e^{L (t - t_0)} \, \lvert y(t_0) - z(t_0) \rvert . $$ {#eq:osm-growth}
起始值的差异会按因子$e^{L(t - t_0)}$增长，数值方法的误差也以同样方式增长。若 Lipschitz 条件仅在有界集上成立，则解存在到离开该集为止；我们的例子始终留在有界集内。

## 高阶方程

关于一个未知函数$u$的$m$阶方程
$$ u^{(m)} = g(t, u, u', \dots, u^{(m - 1)}) , $$
转化为$\mathbb{R}^{m}$中的一阶方程组，未知量为$y_1 = u$，$y_2 = u'$，…，$y_m = u^{(m - 1)}$：
$$ y_1' = y_2, \quad \dots, \quad y_{m - 1}' = y_m, \quad y_m' = g(t, y_1, \dots, y_m) . $$
初始值为$u(t_0), u'(t_0), \dots, u^{(m - 1)}(t_0)$。同样，关于$d$个未知函数的二阶方程组可转化为$\mathbb{R}^{2d}$中的一阶方程组。

非自治系统也可以[化为自治系统]{.idx}，即右端不含$t$：添加分量$y_{n + 1} = t$，满足$y_{n + 1}' = 1$。我们在@sec:osm-runge-kutta中用到这一点。

## 测试问题

- *衰减与增长。* 标量方程$y' = \lambda y$的解为$e^{\lambda t} y_0$。本章的每种方法作用于它都会化为$y_{n + 1} = R(h\lambda) \, y_n$，其中$R$是某个函数，从中可以看出方法的特点。当$\lambda = 1$时，它就是@fig:osm-opening中的问题。
- *单摆。* 在适当的单位下，单摆的角度$u$满足$u'' = -\sin u$。写成方程组为$y_1' = y_2$，$y_2' = -\sin y_1$。能量$E = \frac{1}{2} y_2^{2} - \cos y_1$沿解保持不变，因为$E' = y_2 y_2' + \sin y_1 \, y_1' = 0$。
- *开普勒问题。* 行星位于$q \in \mathbb{R}^{2}$，绕固定的太阳运动，满足$q'' = -q / \lvert q \rvert_2^{3}$。这是一个$\mathbb{R}^{4}$中的系统，能量$\frac{1}{2} \lvert q' \rvert_2^{2} - 1 / \lvert q \rvert_2$和角动量$q_1 q_2' - q_2 q_1'$都保持不变。从$q = (1 - e, 0)$和$q' = (0, \sqrt{(1 + e)/(1 - e)})$出发，轨道是一个椭圆，偏心率为$e$，周期为$2\pi$。

单摆展示了两种方法的第一个差别。每个解都沿$E$的一条闭合等值线运动。@fig:osm-pendulum展示了欧拉法和@sec:osm-runge-kutta中的经典四阶龙格-库塔法，两者步长都是$0.1$。欧拉法的解向外偏离，200步内能量增长了$1.2$，最后落在一条摆幅大得多的曲线上。

::: figure fig:osm-pendulum {fig=c1-osm-pendulum width=0.75}
单摆 $y_1' = y_2$，$y_2' = -\sin y_1$由$(1, 0)$出发，在$0 \le t \le 20$上求解，步长为 $h = 0.1$。灰色：能量 $E = \frac{1}{2} y_2^{2} - \cos y_1$ 的等值线。强调色：经典龙格-库塔法，能量变化小于 $10^{-4}$。黑色：欧拉法，它向外螺旋并增加能量 $1.2$。
:::

欧拉法在这里并没有错。正如N1所证明的，在固定时刻它的误差只有$h$大小，步长越小，螺旋就收得越紧。但在长时间区间上误差很大，而且方向固定：它会使能量增加。@sec:osm-long-time还会再讨论这个问题。

::: check chk:osm-ivp
1. 把$u''' + u u'' = 0$、$u(0) = 0$、$u'(0) = 0$、$u''(0) = 1$写成带初值的一阶系统。
2. 求单摆系统的最大范数下的利普希茨常数。
3. 一个满足$L = 2$的系统，它的两个解在$t = 0$时相差$10^{-8}$。在$t = 5$时，两个解的差最大可以是多少？
:::
