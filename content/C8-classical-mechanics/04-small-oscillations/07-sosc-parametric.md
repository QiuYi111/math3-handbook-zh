---
title: 参数共振
---

一个坐在秋千上的孩子不需要外界的推力。每次摆动中两次站起和蹲下就够了。这会改变方程中的一个系数。

## 一个具有移动支点的单摆

我们取一个具有相同效果的简单模型：一个长度为$\ell$的单摆，其支点按高度$z(t)$上下移动。设摆角为$q$，从最低位置量起，
$$ L = \tfrac12m\bigl( \ell^2q'^2 + 2\ell z'q'\sin q + z'^2 \bigr) - mg(z - \ell\cos q) , \qquad q'' = -\frac{g + z''}{\ell}\sin q . $$ {#eq:sosc-pivot}
对于小角度，我们得到希尔方程
$$ q'' = -c(t)\,q , \qquad c(t) = \frac{g + z''(t)}{\ell} . $$ {#eq:sosc-hill}
如果$z$是周期函数，则$c$具有相同的周期，我们称之为$\tau$。

设$M$为@eq:sosc-hill（@def:lvar-monodromy）的单值矩阵：它将$(q, q')$在时刻$0$变换为$(q, q')$在时刻$\tau$。

::: proposition prop:sosc-trace (迹的检验)
设$c \colon \mathbb{R} \to \mathbb{R}$连续，周期为$\tau$，$M$为$q'' = -c(t)q$的单值矩阵。则$\det M = 1$。

1. 若$\lvert\operatorname{tr}M\rvert < 2$，则所有解及其导数在整个$t \in \mathbb{R}$上都有界。
2. 若$\lvert\operatorname{tr}M\rvert > 2$，则存在解$q \ne 0$满足$q(t + \tau) = \rho\,q(t)$和$\lvert\rho\rvert > 1$，因此它无界。
3. 设 $c(t) = \nu^2(1 + \varepsilon p(t))$，带有 $\nu > 0$ 和一个周期为 $\tau$ 的连续函数 $p$。若 $\nu$ 不是 $\pi/\tau$ 的倍数，则对所有足够小的 $\varepsilon$ 有 $\lvert\operatorname{tr}M\rvert < 2$。
:::

::: proof
$(q, q')$对应的系统，其矩阵的迹为$0$，所以由阿贝尔公式（@thm:lvar-abel）得$\det M = 1$。乘子是$\rho^2 - (\operatorname{tr}M)\rho + 1 = 0$的根，它们的乘积为$1$。

1. 这些根是$e^{\pm i\alpha}$，且$0 < \alpha < \pi$。它们互不相同，绝对值都为$1$。因此由@prop:lvar-multiplier-stability的第2部分，解在$[0, \infty)$上有界。对于$q(-t)$也一样：它的单值矩阵与$M^{-1}$相似，迹相同。

2. 根是实数且互异，其乘积为$1$，因此其中一个根具有$\lvert\rho\rvert > 1$。从$M$的特征向量出发进行$\rho$。解$q(t + \tau)$和$\rho\,q(t)$均从$t = 0$开始，因此二者相等。

3. 对于$\varepsilon = 0$，解$\cos\nu t$和$\sin(\nu t)/\nu$得到$\operatorname{tr}M = 2\cos\nu\tau$。这严格位于$-2$与$2$之间，因为$\nu\tau$不是$\pi$的倍数。迹关于$\varepsilon$是连续的（@thm:dep-continuous）。
:::

::: lean prop:sosc-trace
:::

这是N4的测试@thm:lvar-hill。情况$\lvert\operatorname{tr}M\rvert = 2$尚未确定。对于$c = 0$，轨迹是$2$，而$q = t$无界。对于$c = 1$和$\tau = 2\pi$，轨迹也是$2$，所有解都是有界的。

::: definition def:sosc-parametric-resonance (参数共振)
若一个振子$q'' = -\nu^2(1 + \varepsilon p(t))q$带有$\nu > 0$和一个周期函数$p$，且有界无界解，则称它处于**参数共振**。
:::

::: lean def:sosc-parametric-resonance
:::

由第3部分可知，只有当$\nu$在某个$j = 1, 2, \dots$下接近$j\pi/\tau$时，系数的微小改变才能做到这一点。以速率$\Omega = 2\pi/\tau$来说，这就是$\Omega \approx 2\nu/j$。当$p = \cos\Omega t$且$\varepsilon$较小时，最强的情况是$j = 1$：系数的变化频率是摆动频率的两倍。力在$\Omega = \nu$处共振，运动按$t$增长。这里运动的初值需要不同于$0$，之后每个周期增长$\lvert\rho\rvert$倍。

## 马蒂厄图

当$z''$与$\cos\Omega t$成正比时，我们选用$\Omega = 1$作为时间单位，得到
$$ x'' + (a + b\cos t)\,x = 0 , \qquad \tau = 2\pi . $$ {#eq:sosc-mathieu}
这是 N4 的马蒂厄方程，用$t$代替$2t$：若$x$满足@eq:sosc-mathieu，则$y(t) = x(2t)$满足$y'' + (4a + 4b\cos 2t)y = 0$。当$b = 0$时，迹为$2\cos(2\pi\sqrt{a})$，它在$a = j^2/4$处的绝对值为$2$。正是在那里，@fig:sosc-mathieu的不稳定舌与坐标轴相接。

::: figure fig:sosc-mathieu {fig=c8-sosc-mathieu width=0.85}
$x'' + (a + b\cos t)x = 0$的稳定性图。在阴影区域内$\lvert\operatorname{tr}M\rvert > 2$，存在无界解。不稳定舌分别在$a = \frac14$、$1$和$\frac94$处与轴$b = 0$相接（圆点处）。稳定区域有一条细长部分伸入$a < 0$，那里单摆倒立。
:::

::: example ex:sosc-swing (频率为自身两倍的秋千摆动)
设$a = \frac14$和$b = 0.05$。摆动的频率是$\frac12$，系数以$1$的变化率变化，上下波动$20$百分比。轨迹是$-2.02467$。较大的乘数具有$\lvert\rho\rvert = 1.17$，因此每半个摆动的运动增长$17$百分比。经过$15$个半摆动后，其值超过十倍。当有$a = 0.3$且相同的$b$时，轨迹是$-1.932$，运动保持有界。
:::

::: algorithm alg:sosc-floquet-trace (Floquet 轨迹)
1. 一个周期为 $\tau > 0$ 的连续函数 $c$，以及步数 $N \ge 1$
2. 设$h = \tau/N$，从两列$(x, v) = (1, 0)$和$(0, 1)$开始
3. 对$i = 0, \dots, N - 1$：对两列分别从$t = ih$出发，对$x' = v$、$v' = -c(t)x$，用@alg:foe-rk4走一步
4. 设$M$为两个列向量组成的矩阵。
5. 返回 $\operatorname{tr}M$ 和 $\det M$
:::

精确的行列式是$1$，所以用$\lvert\det M - 1\rvert$检验$N$。循环的每一步都这样做。

```go file=examples/C8/modes/modes.go region=trace
t := float64(i) * h
a0, a1, a2 := a(t), a(t+h/2), a(t+h)
for j := range x { // the two columns of the matrix
    x1, v1 := v[j], -a0*x[j]
    x2, v2 := v[j]+h/2*v1, -a1*(x[j]+h/2*x1)
    x3, v3 := v[j]+h/2*v2, -a1*(x[j]+h/2*x2)
    x4, v4 := v[j]+h*v3, -a2*(x[j]+h*x3)
    x[j] += h / 6 * (x1 + 2*x2 + 2*x3 + x4)
    v[j] += h / 6 * (v1 + 2*v2 + 2*v3 + v4)
}
```

## 倒立摆

一个竖直摆会下落。但如果其支点快速上下运动，它就能保持竖直状态。这时称为**卡皮察摆**。设$\phi$为偏离竖直位置的角度，$z = d\cos\Omega t$表示振幅$d > 0$。在@eq:sosc-pivot中令$q = \pi + \phi$，且对小量$\phi$
$$ \phi'' = \frac{g - d\,\Omega^2\cos\Omega t}{\ell}\,\phi . $$ {#eq:sosc-inverted}

::: proposition prop:sosc-kapitza (倒立摆（卡皮察摆）)
设$\alpha = d/\ell$和$\kappa = g\ell/(d^2\Omega^2)$，$M$为@eq:sosc-inverted在$\tau = 2\pi/\Omega$下的单值矩阵。对固定的$\kappa > 0$，
$$ \operatorname{tr}M = 2 - 4\pi^2\bigl( \tfrac12 - \kappa \bigr)\alpha^2 + O(\alpha^3) \qquad (\alpha \to 0) . $$ {#eq:sosc-kapitza-trace}
所以如果$d^2\Omega^2 > 2g\ell$，即$\kappa < \frac12$，且$\alpha$小到满足这个$\kappa$，那么@eq:sosc-inverted的所有解都是有界的。如果$d^2\Omega^2 < 2g\ell$且$\alpha$足够小，就存在一个无界的解。
:::

::: proof
令$s = \Omega t$，方程变为$d^2\phi/ds^2 = f(s)\phi$，其中$f = \beta - \alpha\cos s$和$\beta = g/(\ell\Omega^2) = \kappa\alpha^2$。时间变量的变换不改变迹。积分两次：解满足$\phi(s) = \phi(0) + \phi'(0)s + \int_0^s(s - r)f(r)\phi(r)\,dr$。对$M$的两列，把此公式反复代入自身，得到一个收敛级数$\operatorname{tr}M = 2 + I_1 + I_2 + \cdots$，其中
$$ I_n = \int_{0 < s_1 < \dots < s_n < 2\pi}(2\pi - s_n + s_1)(s_2 - s_1)\cdots(s_n - s_{n-1})\,f(s_1)\cdots f(s_n)\,ds_1\cdots ds_n . $$
当$f = F$为常数时，迹为$2\cosh(2\pi\sqrt{F})$，此时$I_n$就是$J_nF^n$，其中$J_n = 2(2\pi)^{2n}/(2n)!$。其余各项均为正，所以一般有$\lvert I_n\rvert \le J_n(\alpha + \beta)^n$。对$n \ge 3$求和得$O(\alpha^3)$。

第一项是$I_1 = 2\pi\int_0^{2\pi}f\,ds = 4\pi^2\beta$。在$I_2$中，把$h$按周期$2\pi$延拓后，含有$h(x) = x(2\pi - x)$的因子$h(s_2 - s_1)$关于$s_2 - s_1$是偶函数。所以$I_2$是整个正方形上积分的一半。含$\beta^2$的部分是$O(\alpha^4)$，含$\alpha\beta$的部分是$0$，因为$\cos$在一个周期上的积分为$0$。含$\alpha^2$的部分是
$$ \frac{\alpha^2}{2}\int_0^{2\pi}h(x)\int_0^{2\pi}\cos s\cos(s + x)\,ds\,dx = \frac{\pi\alpha^2}{2}\int_0^{2\pi}x(2\pi - x)\cos x\,dx = -2\pi^2\alpha^2 . $$
和是 @eq:sosc-kapitza-trace。对于 $\kappa < \frac12$ 和 较小的 $\alpha$，迹略低于 $2$，而对于 $\kappa > \frac12$，则略高于。现在使用 @prop:sosc-trace。
:::

::: lean prop:sosc-kapitza
:::

::: example ex:sosc-kapitza (一个移动距离为长度十分之一的支点)
设 $g/\ell = 1$ 和 $\alpha = d/\ell = 0.1$。极限条件为 $\Omega > \sqrt{2g\ell}/d = 14.142$。@alg:sosc-floquet-trace 与 $N = 2000$ 相结合得

| $\Omega$ | $10$ | $14$ | $14.5$ | $15$ | $20$ |
| --- | --- | --- | --- | --- | --- |
| $\operatorname{tr}M$ | $2.206$ | $2.005$ | $1.991$ | $1.979$ | $1.901$ |

在$\Omega = 10$处，竖直位置不稳定：解每经过一个支点周期就增长到原来的$1.568$倍。迹在$\Omega = 14.173$处经过$2$，略高于$14.142$。当$\alpha = 0.05$时，这两个数是$28.300$和$28.284$。@fig:sosc-kapitza给出了所有速率下的迹。
:::

::: figure fig:sosc-kapitza {fig=c8-sosc-kapitza width=0.85}
倒立摆在$d/\ell = 0.1$和$g/\ell = 1$时，迹随支点的速率$\Omega$变化。阴影部分的$\operatorname{tr}M < 2$。圆点标出$\Omega = 10$、$14$、$15$和$20$。虚线是$\sqrt{2g\ell}/d = 14.142$，靠近迹经过$2$的位置。
:::

该命题只在线性方程和$d/\ell$很小的极限下得到证明。$d/\ell = 0.1$时的数值已算出。这都不能证明非线性摆是稳定的，原因与@prop:lzn-center-fails相同。@prop:kam-kapitza解释了支点为什么能让摆保持直立，它对快速运动取平均，大角度时也适用。

::: check chk:sosc-parametric
1. 计算$M$，其中$c(t) = \nu^2$为常数，对任意$\tau > 0$，并验证$\det M = 1$。
2. 一个秋千的周期是$3$秒。它的支点应以什么周期运动，才能引发最强的参数共振？
3. 一根长$\ell = 0.2$米的杆可视为数学摆，其支点的振动振幅为$d = 3$毫米。估计使杆保持直立所需的电机最少每分钟转数，取$g = 9.81$米/秒$^2$。
:::
