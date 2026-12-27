---
title: 非线性问题
---

对于非线性方程，没有相应的二择一定理，而@fig:bvp-opening展示了一个有两个解的问题。格林函数仍能把该问题化为不动点方程。

## 积分方程

考虑
$$ y'' = f(t, y) , \qquad y(a) = \alpha , \qquad y(b) = \beta , $$ {#eq:bvp-nonlinear}
其中$f$在$[a, b] \times \mathbb{R}$上连续。设$\ell(t) = \alpha + \frac{t - a}{b - a} (\beta - \alpha)$为过两端点的直线，设$G_0$为$-y''$在$[a, b]$上的格林函数，见@ex:bvp-green-tent。对连续函数$y$，定义
$$ (T y)(t) = \ell(t) - \int_a^b G_0(t, s) \, f\big( s, y(s) \big) \, ds . $$ {#eq:bvp-fixed-point}

问题@eq:bvp-nonlinear等价于$y \in C[a, b]$上的$T y = y$。若$y$是解，则$y - \ell$满足$-(y - \ell)'' = -f(t, y)$且端值为零，由@thm:bvp-green作用于连续右端项$-f(t, y(t))$得到$y - \ell = -\int G_0 f(s, y(s)) \, ds$。反之，若$y = T y$，其中$y$连续，则$g(s) = f(s, y(s))$连续，且由@thm:bvp-green可知$T y$属于$C^2$类，满足$(T y)'' = f(t, y)$，端值为$\alpha$和$\beta$。

::: theorem thm:bvp-nonlinear (短区间内的唯一解)
设$f$在$[a, b] \times \mathbb{R}$上连续，关于$y$满足利普希茨条件，常数为$L$：
$$ |f(t, y) - f(t, z)| \le L |y - z| \qquad \text{for all } t, y, z . $$
如果
$$ \kappa = \frac{L (b - a)^2}{8} < 1 , $$ {#eq:bvp-contraction-condition}
那么对所有$\alpha$和$\beta$，问题@eq:bvp-nonlinear恰有一个解$y$。对每个$y_0 \in C[a, b]$，迭代序列$y_{k+1} = T y_k$一致收敛到$y$，其中
$$ \lVert y_k - y \rVert_\infty \le \frac{\kappa^k}{1 - \kappa} \lVert y_1 - y_0 \rVert_\infty . $$
:::

::: proof
空间$C[a, b]$配备范数$\lVert y \rVert_\infty = \max |y|$是完备的，且$T$将其映射到自身。对于$y, z \in C[a, b]$及每一个$t$，由于$G_0 \ge 0$，
$$ |T y(t) - T z(t)| \le \int_a^b G_0(t, s) \, L \, |y(s) - z(s)| \, ds \le L \lVert y - z \rVert_\infty \int_a^b G_0(t, s) \, ds . $$
由@ex:bvp-green-tent可知，最后一个积分是$\frac12 (t - a)(b - t)$，它在区间中点处取最大值$\frac18 (b - a)^2$。因此$\lVert T y - T z \rVert_\infty \le \kappa \lVert y - z \rVert_\infty$，且$T$是以$\kappa < 1$为常数的压缩映射。由@thm:cmap-banach（巴拿赫不动点定理）可知，$T$恰有一个不动点，迭代序列收敛到它，并且误差界成立。由上面的等价关系，$T$的不动点就是@eq:bvp-nonlinear的解。
:::

## 固定端的单摆

单摆与最低位置的夹角为$\theta(t)$，在适当的单位下满足$\theta'' = -\sin \theta$。这里改为固定两个时刻的角度，而不给定初始角度和速度：$\theta(0) = 0$和$\theta(b) = 1$。函数$f = -\sin\theta$的利普希茨常数为$L = 1$。

::: example ex:bvp-pendulum (一个解和三个)
当$b = 2$时，@eq:bvp-contraction-condition中的常数是$\kappa = \frac{4}{8} = \frac12$，由@thm:bvp-nonlinear可知解恰好一个。用@sec:bvp-numerics中的打靶法可求出它的初始速度$\theta'(0) = 0.996148$。当$b = 6$时，常数为$\kappa = 4.5$，定理不给出结论。扫描初始速度可找到三个解，对应的$\theta'(0) = 1.975844$、$-1.188247$和$-1.925728$分别如下。第一个解摆到$\theta = 2.830$后回到$1$。第二个解先摆到$-1.272$，再摆到$1.272$，最后到达$1$。第三个解摆到$-2.595$后折返。@fig:bvp-pendulum给出了$b$取两个值时的解。
:::

::: figure fig:bvp-pendulum {fig=n4-bvp-pendulum width=1.0}
单摆 $\theta'' = -\sin\theta$ 与 $\theta(0) = 0$ 和 $\theta(b) = 1$。（a）当 $b = 2$ 时，恰好有一个解，正如 @thm:bvp-nonlinear 所预测。（b）当 $b = 6$ 时，有三个解，初始速度分别为 $\theta'(0) = 1.976$（实线）、$-1.188$（虚线）和 $-1.926$（点线）。
:::

## 单调右端项与布拉图问题

唯一性的第二种方法，利用$\partial f / \partial y$的符号，而非其大小。若$f(t, y)$关于$y$非递减，则@eq:bvp-nonlinear的两个解$y$、$z$之差$e = y - z$满足$e(a) = e(b) = 0$和$e'' = f(t, y) - f(t, z)$，且该差的符号取决于$e$的符号。在$e > 0$处，函数$e$是凸的，因此它不能有正的最大值，同理也不能有负的最小值。所以$e = 0$，在每个区间上，对每个利普希茨常数都成立（@exr:bvp-monotone）。

布拉图于1914年研究了如下问题：
$$ u'' + \lambda e^u = 0 , \qquad u(0) = u(1) = 0 , $$ {#eq:bvp-bratu}
该问题含有参数$\lambda > 0$[@bratu1914]。这里$f = -\lambda e^u$关于$u$递减，且没有全局利普希茨常数，因此上述两种论证都不适用。该问题有如下显式解：
$$ u(t) = -2 \ln \frac{\cosh\big( (t - \frac12) \frac{\theta}{2} \big)}{\cosh \frac{\theta}{4}} , \qquad \theta = \sqrt{2\lambda} \, \cosh \frac{\theta}{4} , $$ {#eq:bvp-bratu-solution}
每个解对应二次方程的一个根$\theta > 0$。对于较小的$\lambda$，直线$\theta / \sqrt{2\lambda}$与曲线$\cosh(\theta / 4)$相交两次；在临界值$\lambda_c$处相切；当$\lambda > \lambda_c$时不再相交。因此，当$\lambda < \lambda_c$时有两个解，当$\lambda = \lambda_c$时有一个解，当$\lambda > \lambda_c$时没有解。

| $\lambda$ | $\theta$ | $u(\frac12)$ | 第二 $\theta$ | 第二 $u(\frac12)$ |
| --- | --- | --- | --- | --- |
| $1$ | $1.51716$ | $0.14054$ | $10.93870$ | $4.09147$ |
| $2$ | $2.35755$ | $0.32895$ | $8.50720$ | $2.89553$ |
| $3$ | $3.37351$ | $0.64015$ | $6.57657$ | $1.97527$ |

临界值是$\lambda_c = 3.513831$，对应$\theta_c = 4.798715$。布拉图将它写成$\lambda_c = 1.8745^2$，用于区间$[0, 1]$（@exr:bvp-bratu-paper）。

::: check chk:bvp-nonlinear
1. 证明：对所有端点值，$y'' = \frac12 \sin y + t$在$[0, 1]$上恰有一个解，并求出$\kappa$。
2. 对于哪些$b$，@thm:bvp-nonlinear适用于$[0, b]$上的$y'' = 2 \arctan y$？单调性论证能给出更多结论吗？
3. 对$[0, 1]$上满足$y(0) = y(1) = 0$的$y'' = y^2$，计算当$y_0 = 1$时的$T y_0$。
:::
