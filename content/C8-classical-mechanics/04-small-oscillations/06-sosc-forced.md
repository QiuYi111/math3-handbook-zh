---
title: 受迫振动
---

在简正坐标下，每个模态对一个周期力的响应都像一根弹簧。

## 一个力，多个振子

设一个力以角频率$\Omega > 0$作用在线性化系统上，它用常数列向量$f$表示对每个坐标的作用强度。设摩擦取最简形式$-\gamma T_0q'$，其中$\gamma \ge 0$。方程为
$$ T_0q'' + \gamma T_0q' + U_0q = \cos(\Omega t)\,f . $$ {#eq:sosc-forced}
令$q = \sum_k y_ks_k$，并乘以$s_k$。由@eq:sosc-orthogonal，方程分解为：
$$ y_k'' + \gamma y_k' + \lambda_ky_k = f_k\cos\Omega t , \qquad f_k = s_k \cdot f . $$ {#eq:sosc-forced-modes}
力作用在模态$k$静止的点上时，$f_k = 0$，不会激发这个模态。

::: proposition prop:sosc-forced (对周期力的响应)
1. 设$\gamma = 0$，并对每个满足$f_k \ne 0$的$k$有$\Omega^2 \ne \lambda_k$。则
$$ q(t) = \cos(\Omega t)\sum_{f_k \ne 0}\frac{f_k}{\lambda_k - \Omega^2}\,s_k $$ {#eq:sosc-response}
是@eq:sosc-forced的一个解，其周期等于力的周期。
2. 设$\gamma = 0$，且对某个满足$f_k \ne 0$的$k$，$\Omega^2 = \lambda_k$。则@eq:sosc-forced的每个解都无界，且都不是周期的。
3. 设$\gamma > 0$，且设$U_0$为正定矩阵。则存在唯一一个周期为$2\pi/\Omega$的解，且所有解在$t \to \infty$时趋近于该解。在此解中，$y_k$是一个振幅为的振荡。
$$ \frac{\lvert f_k\rvert}{\sqrt{(\nu_k^2 - \Omega^2)^2 + \gamma^2\Omega^2}} . $$ {#eq:sosc-amplitude}
若$f_k \ne 0$且$\gamma^2 < 2\nu_k^2$，则在$\Omega = \sqrt{\nu_k^2 - \gamma^2/2}$处最大。
:::

::: proof
1. 函数$y_k = f_k\cos(\Omega t)/(\lambda_k - \Omega^2)$解@eq:sosc-forced-modes关于$f_k \ne 0$，而$y_k = 0$解$f_k = 0$。

2. 由 @prop:lsys-resonance，这个 $k$ 对应方程的一个解是 $f_kt\sin(\Omega t)/(2\Omega)$。它的每个其他解与它相差 $A\cos(\Omega t - \delta)$，而这个差是有界的。因此，对每个解，$y_k$ 都是无界的，$q$ 也是。连续周期函数是有界的。

3. 对每个$k$，方程@eq:sosc-forced-modes有振幅为@eq:sosc-amplitude的周期解，由公式@eq:lsys-amplitude的振幅乘以$\lvert f_k\rvert$得到。两个解之差是$y'' + \gamma y' + \nu_k^2y = 0$的一个解。它的特征根实部为负，因为$\gamma > 0$和$\nu_k^2 > 0$，所以差值趋于$0$。趋于$0$的周期函数只能是$0$，因此只有一个周期解。最大值的位置体现在@prop:lsys-resonance的表述中。
:::

::: lean prop:sosc-forced
:::

在无摩擦的共振情况下，解像$t$那样增长。在实际系统中，摩擦或非线性项会阻止这种增长。

## 两个质量

::: example ex:sosc-resonance (作用于两个质量之一上的力)
取链状结构@eq:sosc-chain与$n = 2$和$k/m = 1$，并在第一质量上施加力$\cos\Omega t$。各模态具有$\lambda_1 = 1$与$s_1 = \frac{1}{\sqrt2}(1, 1)$的耦合，以及$\lambda_2 = 3$与$s_2 = \frac{1}{\sqrt2}(1, -1)$的耦合。因此$f_1 = f_2 = \frac{1}{\sqrt2}$，而@eq:sosc-response给出
$$ q_1 = \frac{2 - \Omega^2}{(1 - \Omega^2)(3 - \Omega^2)}\cos\Omega t , \qquad q_2 = \frac{1}{(1 - \Omega^2)(3 - \Omega^2)}\cos\Omega t . $$ {#eq:sosc-two-masses}
振幅在$\Omega$趋近于$1$或$\sqrt3$时无界增长。有摩擦时，两个峰值是有限的（@fig:sosc-resonance）。当$\Omega = \sqrt2$时，我们推动的第一个质量保持静止。第二个质量按$-\cos\sqrt2t$运动，两者之间的弹簧在每一时刻抵消作用力。数值$\sqrt2$是第一个质量固定时第二个质量的振动频率。由@prop:sosc-interlace可知，它介于$1$和$\sqrt3$之间。
:::

::: figure fig:sosc-resonance {fig=c8-sosc-resonance width=0.85}
第一个质量在@ex:sosc-resonance中的振幅随力的速率$\Omega$的变化，图中无摩擦且有$\gamma = 0.1$。虚线标出固有频率$1$和$\sqrt3$。无摩擦时，振幅在这些频率附近无界，且在$\Omega = \sqrt2$处为$0$。
:::

::: pitfall pit:sosc-resonance (在共振时没有周期性响应。)
公式@eq:sosc-response在$\Omega^2 = \lambda_k$处分母为零。这并不表示无限振幅的周期运动，因为根本不存在周期解。运动$t\sin(\Omega t)/(2\Omega)$从静止开始，每个时刻都是有限的，并随$t$增长。
:::

::: check chk:sosc-forced
1. @ex:sosc-resonance中的力以相同的效果作用于两个质量，$f = (1, 1)$。在哪些速率$\Omega$下会发生共振？
2. @ex:sosc-co2分子感受到沿该直线方向的力$\cos(\Omega t)\,(1, 0, 0)$，且无摩擦。零模起什么作用？
3. 对于$y'' + 0.1y' + y = \cos\Omega t$，求$\Omega = 1$处的振幅，并与$0$附近的$\Omega$进行比较。
:::
