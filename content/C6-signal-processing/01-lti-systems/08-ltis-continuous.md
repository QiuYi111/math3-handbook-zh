---
title: 电路
---

第 1.1 节中的平滑器是程序。电阻和电容对电压起同样的作用。

## 一个电阻和一个电容

一个电容，其电容为$C$，电压为$v$，所带电量为$Cv$，因此电流$Cv'$流入其中。一个电阻$R$在两端电压为$u$和$v$时通过电流$(u - v)/R$。在电路@fig:ltis-rc中，两个电流相同，因此电容上的电压$v(t)$满足
$$ RC\, v'(t) + v(t) = u(t) . $$ {#eq:ltis-rc}
乘积$RC$是一个时间。

在连续时间中，信号是函数$f(t)$，卷积是@def:fub-convolution的积分$\int h(s)\, u(t - s)\, ds$，这里$h$可积，$u$有界。

::: figure fig:ltis-rc {fig=c6-ltis-rc width=1}
(a) 包含电阻和电容的电路。 (b) 在时间 $0$，输入发生阶跃变化从 $0$ 到 $1$，时间间隔为 $RC = 1$ 毫秒，递推关系 @eq:ltis-rc-recursion 在每 $8000$ 秒的采样点上的值，这些点位于曲线上。
:::

::: proposition prop:ltis-rc (这个电路作为滤波器) {lean="none: Mathlib has no existence and uniqueness of bounded solutions of a linear differential equation with a piecewise continuous input, given by an integral against an exponential kernel"}
设$u$在$\mathbb{R}$上有界且分段连续。在所有有界连续函数$v$中，恰有一个函数在$u$连续的每一点都满足@eq:ltis-rc，它就是
$$ v(t) = \int_0^\infty h(s)\, u(t-s)\, ds, \qquad h(t) = \frac{1}{RC}\, e^{-t/RC} \ \text{ for } t > 0, \quad h(t) = 0 \ \text{ for } t < 0 . $$ {#eq:ltis-rc-response}
频率为$u(t) = e^{2\pi i \xi t}$的信号给出$v = \hat h(\xi)\, u$，其中
$$ \hat h(\xi) = \frac{1}{1 + 2\pi i RC\, \xi} . $$ {#eq:ltis-rc-frequency}
:::

::: proof
将@eq:ltis-rc乘以$\frac{1}{RC} e^{t/RC}$。左边变为$e^{t/RC} v(t)$的导数，因此对于$t_0 < t$
$$ e^{t/RC}\, v(t) - e^{t_0/RC}\, v(t_0) = \frac{1}{RC} \int_{t_0}^t e^{r/RC}\, u(r)\, dr . $$ {#eq:ltis-rc-integrated}
这在$u$的跳跃处也成立，因为$v$连续。若$v$有界，则当$t_0 \to -\infty$时，第二项趋于$0$。除以$e^{t/RC}$并令$r = t - s$，得到@eq:ltis-rc-response。反之，@eq:ltis-rc-response的$v$受$\sup \lvert u \rvert$限制，因为$h \ge 0$及$\int h = 1$。它满足@eq:ltis-rc-integrated，求导得@eq:ltis-rc。

对单频信号，有$v(t) = e^{2\pi i \xi t} \int_0^\infty h(s)\, e^{-2\pi i \xi s}\, ds$，积分为$\frac{1}{RC} \cdot \frac{1}{1/RC + 2\pi i \xi}$。
:::

因此频率响应是$h$在直线上的傅里叶变换（@def:ftr-fourier-transform），其中$t$以秒为单位时$\xi$以赫兹为单位。增益为$(1 + (2\pi RC\, \xi)^2)^{-1/2}$。在$2\pi RC\, \xi = 1$时，功率降到一半，即$-3.01$dB。若$RC = 1$ms，则在$\xi = \frac{1}{2\pi RC} = 159.155$赫兹处。

## 采样时刻的电路

现在设输入在两个采样之间保持不变，就像数模转换器输出的电压那样。我们只在时刻$nT$看电容。

::: proposition prop:ltis-rc-sampled (该电路是一个递推滤波器。) {lean="none: the recursion needs the solution formula of the circuit equation from prop:ltis-rc, which the Lean files do not state"}
设$T > 0$和$a = e^{-T/RC}$。设$v$是@eq:ltis-rc的连续解，其中输入在$[nT, (n+1)T)$上为$u(t) = x[n]$。那么对每个$n$，精确地有
$$ v((n+1)T) = a\, v(nT) + (1 - a)\, x[n] . $$ {#eq:ltis-rc-recursion}
:::

::: proof
用@eq:ltis-rc-integrated，取$t_0 = nT$和$t = (n+1)T$。右边是$x[n]\, (e^{(n+1)T/RC} - e^{nT/RC})$。除以$e^{(n+1)T/RC}$。
:::

这是第1.1节的递推关系，其中将$0.9$替换为$a$，只是$x[n]$作用于下一个样本。

::: example ex:ltis-circuit (电路及其递推关系)
取$RC = 1$ms，每秒$8000$个采样，所以$T = \frac{1}{8000}$s，且$a = e^{-1/8} = 0.8825$。对从$0$到$1$的阶跃，递推给出$1 - a^n$，电路给出$1 - e^{-t/RC}$。它们在每个$t = nT$处一致，如@fig:ltis-rc所示。对 200 步的随机输入，`examples/C6/lti/`中的检验得到一致到$10^{-12}$。
:::

只有当输入在采样之间保持不变时，二者才完全一致。单频信号不是这样的输入。频率为$\xi$赫兹的单频信号，每个采样相位变化$\omega = 2\pi \xi T$弧度。在$4000$赫兹处，此时$\omega = \pi$，递推的增益为$-24.09$dB，电路为$-28.01$dB。

::: check chk:ltis-continuous
1. 电路的输入在所有时刻都是$5$伏。由@eq:ltis-rc-frequency，电容上的电压是多少？
2. 一个电路有$R = 1000$欧姆和$C = 10^{-6}$法拉。在哪个频率下功率减半？
:::
