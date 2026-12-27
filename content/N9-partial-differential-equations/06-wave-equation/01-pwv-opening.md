---
title: 一根被拨动的弦
---

## 这个方程

一根弦沿$x$轴放置，在张力$\tau$下，单位长度质量为$\rho$。设$u(x, t)$是它偏离轴的位移。$x$右侧的部分沿弦方向以力$\tau$拉它。在小斜率时，它垂直于轴的分量近似为$\tau u_x$。长为$[x, x + \ell]$的一段质量为$\rho\ell$，由牛顿定律得到
$$ \rho \ell \, u_{tt} \approx \tau u_x(x + \ell, t) - \tau u_x(x, t) . $$
除以$\ell$，令$\ell \to 0$。结果是波动方程，即一维波动方程，如同@eq:pcl-wave：
$$ u_{tt} = c^2 u_{xx} , \qquad c = \sqrt{\tau / \rho} . $$ {#eq:pwv-string}
商$\tau/\rho$的单位是$\mathrm{m^2/s^2}$，所以$c$是速度。

方程对$t$有两个导数。所以我们给出初始的两个函数：形状$g$和速度$h$：
$$ u(x, 0) = g(x) , \qquad u_t(x, 0) = h(x) . $$ {#eq:pwv-data}
拨动的弦有$h = 0$。钢琴的锤子给出$g = 0$和一点附近的速度$h$。

## 两个因数

设$u$属于$C^2$类。混合导数$u_{xt}$和$u_{tx}$相等，因此
$$ (\partial_t - c \, \partial_x)(\partial_t + c \, \partial_x) u = u_{tt} - c^2 u_{xx} . $$ {#eq:pwv-factors}
每个因子是一个传输算子。方程$v_t - cv_x = 0$说明$v$在直线$x + ct = \text{const}$上为常数，方程$w_t + cw_x = 0$说明$w$在直线$x - ct = \text{const}$上为常数。因此，对在$\mathbb{R}$上属于$C^2$类的任意$F$和$G$，函数
$$ u(x, t) = F(x + ct) + G(x - ct) $$ {#eq:pwv-two-waves}
满足@eq:pwv-string。第一个波以速度$c$向左传播，第二个向右传播，且都不改变形状。

::: example ex:pwv-standing (驻波)
两个相向而行的相等等幅波，看起来弦上好像什么都没有动。由加法公式
$$ \sin k(x + ct) + \sin k(x - ct) = 2 \sin kx \cos kct . $$
满足$\sin kx = 0$的点保持静止。其他所有点以周期$\frac{2\pi}{kc}$摆动。当$k = \frac{\pi}{L}$时，点$0$和$L$保持静止，这是两端固定的长度为$L$的弦的运动。其周期为$\frac{2L}{c}$。

吉他 A 弦最低音的频率为$110 \, \mathrm{Hz}$，弦长为$0.65 \, \mathrm{m}$米。所以$c = 2 \cdot 0.65 \cdot 110 = 143$米每秒。
:::

## 速度一

在$n$维时，波动方程是$u_{tt} = c^2 \Delta u$。可以选择时间单位使$c = 1$。令$s = ct$和$v(x, s) = u\big( x, \frac sc \big)$。则$v_s = \frac1c u_t$和$v_{ss} = \frac{1}{c^2} u_{tt}$，所以
$$ v_{ss} = \Delta v , \qquad v(x, 0) = g(x) , \qquad v_s(x, 0) = \tfrac1c h(x) . $$ {#eq:pwv-scale}
反过来，方程@eq:pwv-scale的每个解$v$都给出速度为$c$的方程的$u(x, t) = v(x, ct)$。因此速度$1$的公式可给出速度$c$的公式：将$t$换成$ct$，将$h$换成$\frac hc$。在$1$维中保留$c$。在$\mathbb{R}^2$和$\mathbb{R}^3$的证明中取$c = 1$。

::: check chk:pwv-opening
1. 弦的张力变为原来的四倍。速度$c$如何变化，@ex:pwv-standing中的驻波周期又如何变化？
2. 下列函数$(x - ct)^3$、$x^2 + c^2t^2$、$\sin x \sin t$中，哪些对每个$c > 0$都满足@eq:pwv-string？
3. 在$\mathbb{R}^3$中，函数$v = s$是$v_{ss} = \Delta v$的解，且在$s = 0$处满足$v = 0$和$v_s = 1$。它给出速度为$c$的方程的哪个解？$h$是什么？
:::
