---
title: 资料来源
---

## 源是许多个初始时刻

现在物体内部以速率$f(x, t)$产生热量。我们来求解
$$ u_t = \Delta u + f \ \text{ for } t > 0 , \qquad u(x, 0) = 0 . $$ {#eq:pht-source}
在从$s$到$s + ds$的短时间间隔内，源在点$y$处使温度增加了$f(y, s) \, ds$。这一温度增量像在时刻$s$给出的初值一样传播开来。我们把所有$y$和$s$上的贡献相加：
$$ u(x, t) = \int_0^t \int_{\mathbb{R}^n} K_{t-s}(x - y) f(y, s) \, dy \, ds . $$ {#eq:pht-duhamel}

::: definition def:pht-duhamel (杜哈梅原理) {lean="none: an informal description of a method, not a definition to state"}
**杜哈梅原理**处理带源$f$和初值$0$的线性演化方程。该原理说的是，解可以表示成这样的积分：对所有$s$积分；积分中的每一项都是无源方程的解，该解在时刻$s$以数据$f(\cdot, s)$作为初值。
:::

对于线性常微分方程组，这就是常数变易法（@thm:lsys-variation-constants）。@fig:pht-duhamel用四个初值展示了这个原理。

::: figure fig:pht-duhamel {fig=n9-pht-duhamel width=0.8}
源取为$f(x, s) = e^{-x^2}$，其中$0 \le s \le 2$，我们要计算$t = 2$处的温度。把源换成四个初值：它们在时刻$s = \frac14, \frac34, \frac54, \frac74$分别以数据$\frac12 e^{-x^2}$为初值。细线是前一个、前两个、前三个和前四个初值对应的解的和。粗线是精确温度@eq:pht-duhamel。当$x = 0$时，四个初值给出$0.984$，而精确值是$1$。
:::

::: example ex:pht-duhamel (两个源)
设$n = 1$。当$f(x, t) = \cos x$时，从时刻$s$开始的初值$\cos x$到时刻 t 已变为$e^{-(t - s)} \cos x$。因此$u(x, t) = \int_0^t e^{-(t-s)} \, ds \, \cos x = (1 - e^{-t}) \cos x$。

当$f(x, t) = e^{-x^2}$时，@eq:pht-gaussian-solution给出$u(0, t) = \int_0^t \frac{dr}{\sqrt{1 + 4r}} = \frac12 \big( \sqrt{1 + 4t} - 1 \big)$，其中$r = t - s$。在$t = 2$处，这个值是$1$。$0$处的温度无界增长，其增长方式约为$\sqrt t$。
:::

## 证明

我们有$\int |\partial_t K_r(z)| \, dz = \frac{c}{r}$，其中常数$c > 0$满足 c>0，并且$\frac1r$在$r = 0$附近不可积。因此不能在积分号下对@eq:pht-duhamel求两次导数，而是要把一个导数作用到$f$上。核的一阶导数在$r = 0$附近可积：
$$ \int_{\mathbb{R}^n} |\partial_{z_i} K_r(z)| \, dz = \frac{1}{2r} \int_{\mathbb{R}^n} |z_i| K_r(z) \, dz = \frac{1}{\sqrt{\pi r}} . $$ {#eq:pht-kernel-gradient}
确实，对其他变量积分之后，最后一个积分就是$2 \int_0^\infty \frac{z}{\sqrt{4\pi r}} e^{-z^2/(4r)} \, dz = \frac{4r}{\sqrt{4\pi r}}$。

::: theorem thm:pht-duhamel (杜哈梅公式) {lean="none: Mathlib has no Duhamel formula and no differentiation of the parameter integral of a heat convolution"}
设$f$在$\mathbb{R}^n \times [0, \infty)$上连续且有界，其偏导数$f_{x_1}, \dots, f_{x_n}$在此区间上也连续且有界。设$u$由@eq:pht-duhamel在$t > 0$上给出，且$u(x, 0) = 0$。

1. $u$在$\mathbb{R}^n \times [0, \infty)$上连续，且$|u(x, t)| \le t \sup |f|$。
2. 导数$u_t$、$u_{x_i}$和$u_{x_i x_j}$在$\mathbb{R}^n \times (0, \infty)$上存在且连续。
3. 在$\mathbb{R}^n \times (0, \infty)$上，$u_t = \Delta u + f$。
:::

::: proof
设$|f| \le F$和$|f_{x_i}| \le F_1$对所有$i$成立。方案如下。步骤1至3给出$u$的界，并在$x$中处理它的导数，其中一个导数作用在核函数上，另一个作用在$f$上。步骤4截去最后的一小段时间$\varepsilon$，计算$t$中的导数，并令$\varepsilon \to 0$。

步骤1。对$0 \le s < t$，设
$$ h(x, t, s) = \int_{\mathbb{R}^n} K_{t-s}(x - y) f(y, s) \, dy = \int_{\mathbb{R}^n} K_{t-s}(z) f(x - z, s) \, dz . $$ {#eq:pht-one-start}
这是从时间$s$出发、以数据$f(\cdot, s)$为初值的解。由@thm:pht-cauchy的第4部分，$|h| \le F$。所以$u(x, t) = \int_0^t h(x, t, s) \, ds$满足$|u| \le tF$，这也说明$u$在满足$t = 0$的点处连续。

在$h$的第二种形式中，可以在积分号下求导，因为$|f_{x_i}| \le F_1$，且$K_{t-s}$可积。所以
$$ h_{x_i}(x, t, s) = \int_{\mathbb{R}^n} K_{t-s}(x - y) f_{x_i}(y, s) \, dy , \qquad |h_{x_i}| \le F_1 . $$
这又是@thm:pht-cauchy的形式，数据为有界连续的$f_{x_i}(\cdot, s)$。因此
$$ h_{x_i x_j}(x, t, s) = \int_{\mathbb{R}^n} \partial_{x_j} K_{t-s}(x - y) \, f_{x_i}(y, s) \, dy , \qquad |h_{x_i x_j}| \le \frac{F_1}{\sqrt{\pi(t - s)}} $$ {#eq:pht-second-derivative}
由@eq:pht-kernel-gradient。这两个界在$0 < s < t$上可积，且与$x$无关。应用@thm:mct-parameter-derivative两次，得$u_{x_i} = \int_0^t h_{x_i} \, ds$和$u_{x_i x_j} = \int_0^t h_{x_i x_j} \, ds$。

步骤3。令$r = t - s$，$z = x - y$。则
$$ u_{x_i x_j}(x, t) = \int_0^\infty \int_{\mathbb{R}^n} \mathbf{1}_{\{r < t\}} \, \partial_{z_j} K_r(z) \, f_{x_i}(x - z, t - r) \, dz \, dr . $$
设$t \le T$。当$r < T$时，被积函数至多为$F_1 \, |\partial_{z_j} K_r(z)|$；当$r \ge T$时，至多为$0$。这个函数可积，因为它的积分是$F_1 \int_0^T \frac{dr}{\sqrt{\pi r}} = 2F_1 \sqrt{T/\pi}$。对固定的$(r, z)$（满足$r \ne t_0$），被积函数关于$(x, t)$在$(x_0, t_0)$处连续。所以由@thm:mct-parameter-continuity，$u_{x_i x_j}$连续。用$K_r$代替$\partial_{z_j} K_r$，同样的论证给出$u$和$u_{x_i}$的连续性。

步骤4。固定$0 < t_0 < T$，令$0 < \varepsilon < t_0$，并对$t_0 \le t \le T$令$u_\varepsilon(x, t) = \int_0^{t - \varepsilon} h(x, t, s) \, ds$。这里$t - s \ge \varepsilon$，所以核函数没有奇点。由@thm:pht-cauchy，$h_t = \Delta h$，其中拉普拉斯算子作用于$x$。由控制收敛定理及界@eq:pht-envelope，当$s \le t - \varepsilon$时，$h$和$h_t$关于$(t, s)$连续。因此可在积分号下求导。对上限和被积函数应用链式法则，得
$$ \partial_t u_\varepsilon(x, t) = h(x, t, t - \varepsilon) + \int_0^{t - \varepsilon} \Delta h(x, t, s) \, ds . $$ {#eq:pht-cut-derivative}

设$\varepsilon \to 0$，其中$x$固定。由@eq:pht-second-derivative，该积分与$\int_0^t \Delta h \, ds = \Delta u(x, t)$之差至多为$nF_1 \int_0^\varepsilon \frac{dr}{\sqrt{\pi r}} = 2nF_1 \sqrt{\varepsilon/\pi}$。第一项是$\int_{\mathbb{R}^n} K_\varepsilon(z) f(x - z, t - \varepsilon) \, dz$，它在$t_0 \le t \le T$上一致趋于$f(x, t)$。为看出这一点，在紧集$|z| \le \delta$上利用$f$的一致连续性，其余部分用界$2F \int_{|z| > \delta} K_\varepsilon \, dz$，如@eq:pht-near-far所述。

所以$\partial_t u_\varepsilon \to \Delta u + f$在$[t_0, T]$上一致成立，且$|u_\varepsilon - u| \le \varepsilon F$。由@thm:uniform-limit-derivative，$u_t$存在且等于$\Delta u + f$。由步骤3，这个函数连续。
:::

如果$f$只是连续的，$u$可能没有二阶导数。这时该公式作为较弱意义下解的定义。

设$g$如@thm:pht-cauchy所述且连续，设$0 < T < T_a$，并设$f$如@thm:pht-duhamel所述。由线性性，对$t \le T$，@eq:pht-solution与@eq:pht-duhamel之和解$u_t = \Delta u + f$，且满足$u(x, 0) = g(x)$。

::: check chk:pht-duhamel
1. 求满足$u(x, 0) = 0$的$u_t = u_{xx} + e^{-t} \cos x$的解。
2. 证明中为何使用$f_{x_i}$有界这一条件？
3. 对于源$f(x, t) = 1$，有$u = t$。这时@eq:pht-cut-derivative中哪些项在$0$处不成立？
:::
