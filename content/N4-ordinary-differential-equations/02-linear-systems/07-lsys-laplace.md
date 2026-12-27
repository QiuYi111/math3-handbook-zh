---
title: 拉普拉斯变换
---

拉普拉斯变换能把常系数线性方程连同初值化为一个代数方程。它适合从时刻$0$开始、受力会接通或突然变化的问题，例如电路和控制问题。这里只考虑定义在$[0, \infty)$上、增长不太快的函数。

## 变换

函数$f \colon [0, \infty) \to \mathbb{C}$若$\alpha$阶指数增长，指的是存在常数$M$和$\alpha$，使$|f(t)| \le Me^{\alpha t}$对所有$t \ge 0$成立。若每个有界区间内$f$只有有限多个跳跃点，每个跳跃点都有单侧极限，且$f$在其他处连续，则它是分段连续的。

::: definition def:lsys-laplace (拉普拉斯变换)
设$f$在$[0, \infty)$上分段连续，且$\alpha$阶指数增长。$f$的**拉普拉斯变换**是函数
$$ F(s) = \mathcal{L}\{f\}(s) = \int_0^\infty e^{-st} f(t) \, dt \qquad (s > \alpha) . $$ {#eq:lsys-laplace}
:::

::: lean def:lsys-laplace
:::

这个积分是广义积分。当$s > \alpha$时它绝对收敛，因为$|e^{-st}f(t)| \le Me^{-(s - \alpha)t}$且$\int_0^\infty Me^{-(s - \alpha)t} \, dt = M/(s - \alpha)$。同样的界给出$|F(s)| \le M/(s - \alpha)$，所以当$s \to \infty$时$F(s) \to 0$。该变换是线性的：$\mathcal{L}\{af + bg\} = aF + bG$。

::: example ex:lsys-laplace-table (第一组变换)
1. 对于$f = e^{at}$，其中$a$为复数，$F(s) = \int_0^\infty e^{-(s - a)t} \, dt = \dfrac{1}{s - a}$，对$s > \operatorname{Re} a$成立。当$a = 0$时，$\mathcal{L}\{1\} = 1/s$。
2. 取$a = \pm ib$，利用线性性质，可得$\mathcal{L}\{\cos bt\} = \frac12\big(\frac{1}{s - ib} + \frac{1}{s + ib}\big) = \dfrac{s}{s^2 + b^2}$和$\mathcal{L}\{\sin bt\} = \dfrac{b}{s^2 + b^2}$，对$s > 0$成立。
3. 对于$f = t^n$，分部积分得$\mathcal{L}\{t^n\} = \frac{n}{s}\mathcal{L}\{t^{n-1}\}$，所以$\mathcal{L}\{t^n\} = \dfrac{n!}{s^{n+1}}$对$s > 0$成立。
4. 平移法则：$\mathcal{L}\{e^{at}f\}(s) = F(s - a)$，直接由定义得出。所以$\mathcal{L}\{t^n e^{at}\} = n!/(s - a)^{n + 1}$。
:::

## 导数变为乘积

::: theorem thm:lsys-laplace-derivative (导数的变换)
设$f$在$[0, \infty)$上连续，且$\alpha$阶指数增长；设$f'$分段连续且指数增长。那么当$s > \alpha$时，
$$ \mathcal{L}\{f'\}(s) = sF(s) - f(0) . $$ {#eq:lsys-laplace-derivative}
:::

::: proof
设 $T > 0$，令$t_1 < \dots < t_k$为$f'$在$(0, T)$中的跳跃点。在相邻两个跳跃点之间，$f$连续可微。对每一段应用分部积分，得
$$ \int_0^T e^{-st}f'(t) \, dt = \Big[e^{-st}f(t)\Big]_0^T + s\int_0^T e^{-st}f(t) \, dt , $$
由于$f$是连续的，跳跃点处的边界项相互抵消。现在令$|e^{-sT}f(T)| \le Me^{-(s - \alpha)T} \to 0$，即$T \to \infty$。对$T \to \infty$，左边趋于$\mathcal{L}\{f'\}(s)$，右边趋于$-f(0) + sF(s)$。
:::

两次应用该定理，当$f$和$f'$连续时，可得$\mathcal{L}\{f''\} = s^2F - sf(0) - f'(0)$。一般情形为
$$ \mathcal{L}\{f^{(n)}\} = s^n F(s) - s^{n-1}f(0) - s^{n-2}f'(0) - \dots - f^{(n-1)}(0) . $$
所以$p(D)y$的变换等于$p(s)Y(s)$减去一个关于$s$的多项式，其系数由初始值决定。

要从$Y$回到$y$，需要用到变换的单射性。我们不加证明地陈述：若两个指数阶连续函数对所有足够大的$s$有相同的变换，则它们相等。有了这一点，反向查变换表即可得到解。

::: example ex:lsys-laplace-solve (一个初值问题)
求初值问题$y'' + 3y' + 2y = 1$，其中$y(0) = y'(0) = 0$。由@thm:lsys-variation-constants和@eq:lsys-exp-bound，该解是指数阶的，因此可对两边取变换：
$$ s^2Y + 3sY + 2Y = \frac{1}{s}, \qquad Y(s) = \frac{1}{s(s + 1)(s + 2)} = \frac{1/2}{s} - \frac{1}{s + 1} + \frac{1/2}{s + 2} , $$
用部分分式法，变换表给出$y(t) = \frac12 - e^{-t} + \frac12 e^{-2t}$。它满足$y(0) = 0$和$y'(0) = 0$，并且$y \to \frac12$，即强迫方程的平衡解。
:::

该方法一步完成了@sec:lsys-order-n分三步做的事：求齐次解、求一个特解、确定初始值。工作转到了有理函数的部分分式分解上。其分母的根既是特征多项式的根，也是$G$的分母的根。

## 卷积

::: proposition prop:lsys-convolution (卷积的变换)
设$f$和$g$分段连续，指数阶为$\alpha$，并设
$$ (f * g)(t) = \int_0^t f(t - u)g(u) \, du . $$
则对每个$\alpha' > \alpha$，$f * g$的指数阶为$\alpha'$，并且当$s > \alpha$时，$\mathcal{L}\{f * g\}(s) = F(s)G(s)$。
:::

::: proof
由$|f|, |g| \le Me^{\alpha t}$得$|(f * g)(t)| \le M^2 te^{\alpha t}$，当$\alpha' > \alpha$时，它至多是$e^{\alpha' t}$的常数倍。对$s > \alpha$，把$F(s)G(s)$写成$e^{-s(v + u)}f(v)g(u)$在区域$u, v \ge 0$上的二重积分，并令$t = u + v$。新区域为$0 \le u \le t$，由富比尼定理（@thm:fubini-region，先在三角形$t \le T$上，再令$T \to \infty$）可得
$$ F(s)G(s) = \int_0^\infty e^{-st} \int_0^t f(t - u)g(u) \, du \, dt = \mathcal{L}\{f * g\}(s) . $$
可以交换积分顺序，因为$|e^{-s(u+v)}f(v)g(u)|$的积分至多为$M^2/(s - \alpha)^2$。
:::

对于初值为零的方程 $p(D)y = g$，有 $p(s)Y(s) = G(s)$，所以
$$ Y(s) = H(s)G(s), \qquad H(s) = \frac{1}{p(s)} . $$ {#eq:lsys-transfer}
函数$H$是该方程的[传递函数]{.idx}，其反变换$h$是[脉冲响应]{.idx}。由@prop:lsys-convolution，解为$y = h * g$，即外力与脉冲响应的卷积。这仍是常数变易法：对系统$\mathbf{x}' = A\mathbf{x} + \mathbf{b}$，当$s$很大时，$e^{tA}$的变换为$(sI - A)^{-1}$，而@eq:lsys-variation中的积分是$e^{tA}$与$\mathbf{b}$的卷积。在虚轴上，$H(i\omega)$是@ex:lsys-forced-spring的复振幅$Y$，而$|H(i\omega)|$是共振曲线。

## 一个阶跃输入

[单位阶跃]{.idx}$u(t)$在$t < 0$时为$0$，在$t \ge 0$时为$1$；在$t = 0$时刻接通的电池给出电压$E\,u(t)$。考虑@eq:lsys-rlc中的电路，其中$L = 1$、$R = 0.5$、$C = 1$、$E = 1$，且在$t = 0$时处于静止状态。由$q(0) = q'(0) = 0$，
$$ (s^2 + 0.5s + 1)Q(s) = \frac{1}{s}, \qquad Q(s) = \frac{1}{s} - \frac{s + 0.5}{s^2 + 0.5s + 1} . $$
配方，得$s^2 + 0.5s + 1 = (s + 0.25)^2 + \beta^2$，其中$\beta = \sqrt{15}/4 \approx 0.968$。再用平移法则：
$$ q(t) = 1 - e^{-t/4}\Big(\cos \beta t + \frac{1}{4\beta}\sin \beta t\Big) . $$ {#eq:lsys-rlc-step}
电荷上升超过其最终值$1$，再回落到其下方，然后趋于稳定，如@fig:lsys-laplace-step所示。第一个最大值出现在$\beta t = \pi$，此时$q = 1 + e^{-\pi/(4\beta)} \approx 1.44$。$44$% 的超调是小电阻的代价。

::: figure fig:lsys-laplace-step {fig=n4-lsys-laplace-step width=0.8}
阶跃输入$E\,u(t)$，其中$E = 1$（虚线）；以及 RLC 电路的电荷$q(t)$，其中$L = 1$、$R = 0.5$、$C = 1$（实线）。电荷在$t = \pi/\beta \approx 3.24$时超调至$1.44$，并最终稳定在$1$，振荡以$e^{-t/4}$的方式衰减。
:::

::: pitfall pit:lsys-laplace-initial
变换从$t = 0$开始，@eq:lsys-laplace-derivative从右侧取$f(0)$。若初始值设在另一时刻$t_0$，需先作平移$t \mapsto t - t_0$。变换对$f$在$t < 0$上的取值毫无察觉：两个在$[0, \infty)$上相等的函数有相同的变换。
:::

::: check chk:lsys-laplace
1. 求 $\mathcal{L}\{e^{-t}\cos 2t\}$。
2. 用变换法，由$y' + y = 1$和$y(0) = 0$求解。
3. $y'' + 4y = g$的传递函数是什么？其脉冲响应是什么？
:::
