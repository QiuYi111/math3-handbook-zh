---
title: 平均法
---

慢变量只能通过快速振荡的平均值来感受到它。本节将这句话精确化，给出误差界，并用它来解释为什么一个被摇晃的单摆可以头朝下倒立。

## 定理

考虑方程$x' = \varepsilon f(x, t)$，其中$f$在$t$中具有周期$2\pi$。在一个周期内，$x$移动约$\varepsilon$。因此，$f$在整整一个周期内看到的几乎都是相同的$x$，所以我们可以期望只有平均值起作用：
$$ \bar f(x) = \frac1{2\pi}\int_0^{2\pi}f(x, t)\,dt . $$ {#eq:kam-mean}

::: theorem thm:kam-averaging (平均法)
设$D \subseteq \mathbb{R}^m$为开集，设$f \colon D \times \mathbb{R} \to \mathbb{R}^m$属于$C^1$类，在$t$中具有周期$2\pi$，且满足$\lvert f\rvert \le B$和$\lVert\partial f/\partial x\rVert \le L$，其中$B, L > 0$为常数。设$Y$满足$Y' = \bar f(Y)$，以及在$[0, T]$上有$Y(0) = x_0$，并设$D$包含所有点$Y(\tau)$的半径为$\rho > 0$的闭球。令
$$ C = 2\pi B(1 + LT)e^{LT} . $$ {#eq:kam-averaging-constant}
那么当$0 < \varepsilon < \rho/C$时，$x' = \varepsilon f(x, t)$满足$x(0) = x_0$的解在$[0, T/\varepsilon]$上存在，并且
$$ \lvert x(t) - Y(\varepsilon t)\rvert \le C\varepsilon \qquad \text{for } 0 \le t \le \frac T\varepsilon . $$ {#eq:kam-averaging-bound}
:::

::: lean thm:kam-averaging
:::

你将在@exr:kam-averaging中证明这一点。要点很简短。设$y(t) = Y(\varepsilon t)$，$g = f - \bar f$。积分$G(x, t) = \int_0^tg(x, s)\,ds$在$t$中是周期的，因为$g$的平均值为$0$。因此它保持有界，尽管时间很长。点$y(s)$以至多$\varepsilon B$的速度移动，这又产生一个额外的有界项。于是$\varepsilon\int_0^tg(y(s), s)\,ds$的大小为$\varepsilon$，剩下的部分由格朗沃尔不等式完成。还必须证明$x$在时间$T/\varepsilon$之前不会离开$D$。

该定理控制的是阶为$1/\varepsilon$的时间，而不包含更长的时间。常数随$T$增长，其增长形式为$Te^{LT}$。

::: example ex:kam-averaging (涟漪般的衰减)
设$x' = -\varepsilon x(1 + 2\cos t)$和$x(0) = 1$。平均方程为$Y' = -Y$。两者均有公式：
$$ x(t) = e^{-\varepsilon(t + 2\sin t)} , \qquad Y(\varepsilon t) = e^{-\varepsilon t} . $$ {#eq:kam-ripples}
两者之差至多为$e^{2\varepsilon} - 1$，当$0 < \varepsilon \le 0.1$时，这个值小于$3\varepsilon$。这里该界对所有$t \ge 0$成立，但这只是运气好：两个解都趋于$0$。@fig:kam-averaging展示了两条曲线以及差值除以$\varepsilon$后的情况。
:::

::: figure fig:kam-averaging {fig=c8-kam-averaging width=0.95}
方程$x' = -\varepsilon x(1 + 2\cos t)$。(a) 当$\varepsilon = 0.1$时，到时间$30$为止的解（带阴影）及其平均值$e^{-\varepsilon t}$（虚线）。(b) 对于$\varepsilon = 0.1$和$\varepsilon = 0.02$（浅色），差值除以$\varepsilon$后随$\varepsilon t$的变化。两条曲线都保持在$-3$和$3$之间。程序对此进行了验证。
:::

::: example ex:kam-van-der-pol (范德波尔方程的极限环)
设$x'' + x = \varepsilon(1 - x^2)x'$。当$\varepsilon = 0$时，解为$x = r\cos(t + \theta)$、$x' = -r\sin(t + \theta)$，其中$r$和$\theta$为常数。当$\varepsilon > 0$时，我们使用同样的公式，但把$r$和$\theta$视为变量。由$r^2 = x^2 + x'^2$得到$rr' = \varepsilon(1 - x^2)x'^2$，于是令$\beta = t + \theta$时，
$$ r' = \varepsilon r\sin^2\beta\,(1 - r^2\cos^2\beta) , \qquad \theta' = \varepsilon\sin\beta\cos\beta\,(1 - r^2\cos^2\beta) . $$ {#eq:kam-van-der-pol}
对$t$的平均值是$\frac r2\bigl( 1 - \frac{r^2}4 \bigr)$和$0$。平均半径满足$R' = \frac R2\bigl( 1 - \frac{R^2}4 \bigr)$，因此
$$ R(\tau)^2 = \frac4{1 + (4/R(0)^2 - 1)e^{-\tau}} . $$ {#eq:kam-van-der-pol-radius}
从$R(0) > 0$出发的每个解都趋于$R = 2$。因此，在时间$T/\varepsilon$以内，无论初始条件如何，振子始终处在某个运动的$C\varepsilon$范围内，而这个运动的振幅趋于$2$。只要区域$D$中$r$有界且远离$0$，@thm:kam-averaging就适用。
:::

## 多个快角度

在@eq:kam-equations中，快变量是角度，共有$n$个。把对时间的平均换成对环面的平均。

::: definition def:kam-averaging-principle (平均原理)
考虑$\varphi' = \nu(I) + \varepsilon f(\varphi, I)$，其中$I' = \varepsilon g(\varphi, I)$在$T^n \times D$上。**平均原理**是指：在阶为$1/\varepsilon$的时间以内，把第二个方程替换为
$$ J' = \varepsilon\,\bar g(J) , \qquad \bar g(J) = \frac1{(2\pi)^n}\int_{[0, 2\pi]^n}g(\varphi, J)\,d\varphi_1 \cdots d\varphi_n . $$ {#eq:kam-torus-mean}
:::

::: lean def:kam-averaging-principle
:::

这是一个原理，而不是一个定理。对于非共振的$\nu$，@prop:larn-weyl使它看起来是合理的：对时间的平均就是对环面的平均。对于$n = 1$和$\nu(I) \ge \nu_0 > 0$，它是一个定理：可以把角度取作新的时间，于是@thm:kam-averaging适用到$dI/d\varphi$中大小为$\varepsilon^2$的项为止。对于$n \ge 2$，它可能是错的。

::: example ex:kam-averaging-fails (一种共振)
设$n = 2$，$\nu = (1, 1)$，并且对一个慢变量设$I' = \varepsilon(1 + \cos(\varphi_1 - \varphi_2))$。在环面上的平均值为$1$，因此该原理给出$J' = \varepsilon$。但$\varphi_1 - \varphi_2$是常数。如果它是$0$，那么$I' = 2\varepsilon$；如果它是$\pi$，那么$I' = 0$。在时刻$1/\varepsilon$，误差的大小为$1$。
:::

对于哈密顿系统$g = -\partial H_1/\partial\varphi$。它在环面上的平均值为$0$，因为$H_1$对每个角度都是周期的。因此该原理说明，在时间$1/\varepsilon$以内，作用量不会有有限大小的变化。这时界@eq:kam-trivial就太大了。例外情形是共振，我们将在@sec:kam-resonances中再回到它们。

## 被扰动的单摆

第四章中我们看到，如果支点上下运动得足够快，单摆可以竖直倒立。那个证明只对小角度成立，而且是对迹的计算。平均法给出了其中的道理，并且对所有角度都成立。

设$\phi$为相对竖直位置的角度，并设支点的高度为$d\cos\Omega t$。由@eq:sosc-pivot
$$ \phi'' = \frac{g - d\,\Omega^2\cos\Omega t}\ell\sin\phi . $$ {#eq:kam-kapitza}
我们保持支点的最大速度$a = d\,\Omega$不变，让$\Omega$增大。那么振幅$d = a/\Omega$很小。含有$\Omega^2$的项并不小，但它是导数。因此我们改用
$$ w = \phi' + \frac a\ell\sin\Omega t\sin\phi $$ {#eq:kam-kapitza-w}
代替$\phi'$。在经过时间$s = \Omega t$后，大项消失：
$$ \frac{d\phi}{ds} = \frac1\Omega\Bigl( w - \frac a\ell\sin s\sin\phi \Bigr) , \qquad \frac{dw}{ds} = \frac1\Omega\Bigl( \frac g\ell\sin\phi + \frac a\ell\sin s\cos\phi\,\bigl( w - \frac a\ell\sin s\sin\phi \bigr) \Bigr) . $$ {#eq:kam-kapitza-system}
这具有形式@thm:kam-averaging，其中$\varepsilon = 1/\Omega$。

::: proposition prop:kam-kapitza (平均势能)
固定 $g, \ell, a > 0$、$T > 0$以及值 $\phi(0)$和 $\phi'(0)$。让 $\psi$求解
$$ \psi'' = -V'(\psi) , \qquad V(\psi) = \frac g\ell\cos\psi + \frac{a^2}{4\ell^2}\sin^2\psi , $$ {#eq:kam-kapitza-potential}
利用$\psi(0) = \phi(0)$和$\psi'(0) = \phi'(0)$。

1. 存在$C$和$\Omega_0$，使得当$0 \le t \le T$且$\Omega \ge \Omega_0$时，$\lvert\phi(t) - \psi(t)\rvert \le C/\Omega$成立。
2. 若$d^2\Omega^2 > 2g\ell$，则$V$在$\psi = 0$处有严格局部极小值，最近的极大值点位于$\cos\psi = 2g\ell/(d^2\Omega^2)$。
3. 如果$d^2\Omega^2 \le 2g\ell$，那么$V$在$\psi = 0$处有严格局部极大值。
:::

::: lean prop:kam-kapitza
:::

你将在@exr:kam-kapitza中证明这一点。该条件是@prop:sosc-kapitza中的条件。新项有明确的含义。$\phi'$中的快变部分是$-\frac a\ell\sin\Omega t\sin\phi$，它的一半的平方的平均值为$\frac{a^2}{4\ell^2}\sin^2\phi$。因此平均势等于势能加上快变运动的平均动能，两者都除以$m\ell^2$。这个能量在$\phi = 0$处为$0$，对横放的单摆来说则很大。它把单摆推回竖直方向。

@fig:kam-kapitza展示了阈值$a^2 = 2g\ell$两侧的势能。

::: figure fig:kam-kapitza {fig=c8-kam-kapitza width=0.95}
平均化后的摆，取$g/\ell = \ell = 1$。(a) 势能$V$。对于$a = 1$（浅色），竖直位置$\psi = 0$是极大值；对于$a = 2$，它是两个极大值$\pm60^\circ$之间的极小值。(b) 对于$a = 2$、$\Omega = 20$和$\phi(0) = 0.5$（带阴影），角度$\phi$及其平均值$\psi$（虚线）。
:::

::: example ex:kam-kapitza (倒立的摆)
设$g/\ell = \ell = 1$和$a = 2$。则$V = \cos\psi + \sin^2\psi$。极大值出现在$\cos\psi = \frac12$，即在$\pm60^\circ$处，此时$V = 1.25$与$V(0) = 1$相对照。设单摆从静止开始，且$\phi(0) = 0.5$。对于$0 \le t \le 10$，$\phi$与$\psi$之间的最大差值，用龙格-库塔方法运行得到：

| $\Omega$ | 20 | 40 | 80 | 160 |
| --- | --- | --- | --- | --- |
| $d$ | 0.1 | 0.05 | 0.025 | 0.0125 |
| $\max\lvert\phi - \psi\rvert$ | 0.124 | 0.064 | 0.033 | 0.016 |

当$\Omega$加倍时，它减半，正如命题1所述。@fig:kam-kapitza展示了这些运行中的第一种。
:::

该命题是针对某一固定时刻的陈述$T$。它并未说明竖直位置对所有时间都稳定。要证明对所有时间都稳定，需要不变曲线，例如@thm:kam-twist中的那些曲线。

::: check chk:kam-averaging
1. 求平均 $x' = \varepsilon x^2\cos^2t$，并求解平均后的方程以得到 $x(0) = 1$。对于哪些 $T$ 可以使用 @thm:kam-averaging？
2. 证明中为何用到$f$具有周期这一条件？考虑$x' = \varepsilon f(t)$，其中有界的$f$没有平均值。
3. 一根长度为$\ell = 0.2$米的杆，其支点处速度为$d\,\Omega = 3$米/秒。它最多可以偏离竖直方向多少，仍受到一个指向竖直方向的平均力？取$g = 9.81$米/秒$^2$。
:::
