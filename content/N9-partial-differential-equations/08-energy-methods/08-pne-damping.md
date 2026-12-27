---
title: 阻尼与能量的两部分
---

## 阻尼波

实际的弦最终会停下来。最简单的模型加入与速度成正比的摩擦力，
$$ u_{tt} + a \, u_t = \Delta u \ \text{ in } U \times [0, \infty) , \qquad u = 0 \ \text{ on } \partial U \times [0, \infty) , $$ {#eq:pne-damped}
其中$a > 0$是常数。同@eq:pne-wave-energy一样，可得$E' = -a \int_U u_t^2 \, dx \le 0$。但$E$衰减得多快？在$u_t = 0$的时刻，它完全不衰减。解决办法是稍改一下能量。

::: proposition prop:pne-damped (指数衰减) {lean="none: needs the energy identity for the damped wave equation on a bounded domain, which Mathlib does not have"}
设$U$有界且边界光滑，设$\lambda_1$是它的第一狄利克雷特征值，设$u$是@eq:pne-damped的一个解，且在$\bar U \times [0, \infty)$上属于$C^2$类。设$0 < \beta \le \frac a2$，$\gamma = \beta (a - \beta) < \lambda_1$。则
$$ E(t) \le \frac{6 \lambda_1}{\lambda_1 - \gamma} \, e^{-2\beta t} \, E(0) \qquad (t \ge 0) . $$ {#eq:pne-damped-decay}
:::

@exr:pne-damped要求给出证明。改变后的能量是$F = \frac12 \int_U \big( (u_t + \beta u)^2 + |\nabla u|^2 - \gamma u^2 \big) \, dx$。它满足$F' \le -2\beta F$，且由庞加莱不等式，它与$E$等价。

这给出了哪些衰减率？如果$a < 2\sqrt{\lambda_1}$，则允许取$\beta = \frac a2$，因为$\gamma = \frac{a^2}{4}$。衰减率是$a$。如果$a \ge 2\sqrt{\lambda_1}$，则每个低于$\beta$的
$$ \beta^* = \frac{a - \sqrt{a^2 - 4\lambda_1}}{2} $$ {#eq:pne-best-rate}
都允许，因为$\beta^* (a - \beta^*) = \lambda_1$。所以所有低于$2\beta^*$的衰减率都能实现。第一个模态说明这些衰减率是最优的。设$\varphi_1$是第一特征函数，并假设它在$\bar U$上属于$C^2$类，例如在区间上就是如此。则当$\beta^2 - a\beta + \lambda_1 = 0$时，$e^{-\beta t} \varphi_1$是@eq:pne-damped的解。当$a < 2\sqrt{\lambda_1}$时，两根的实部为$\frac a2$，能量以$e^{-at}$的速度衰减，至多差一个有界因子。当$a > 2\sqrt{\lambda_1}$时，较小的根是$\beta^*$。当$a = 2\sqrt{\lambda_1}$时，根是二重的，$(1 + \frac a2 t) \, e^{-at/2} \varphi_1$也是解。它的能量量级为$t^2 e^{-at}$。所以这里衰减率$a$本身不成立，任何更小的衰减率都成立。

所以$a = 2\sqrt{\lambda_1}$最好。摩擦更大时，弦会慢慢回到静止状态。

::: example ex:pne-damped-string (弦的最佳阻尼)
设$U = (0, 1)$，于是$\lambda_1 = \pi^2$。最佳阻尼是$a = 2\pi$，即第一模态的*临界阻尼*。于是当$t$较大时，能量每单位时间衰减的倍数接近$e^{-2\pi} = 0.0019$。若第一模态从静止开始，则由于项$\frac a2 t$，第一个单位时间只衰减到$0.050$倍。当$a = 1$时，衰减率为$1$。当$a = 20$时，衰减率为$20 - \sqrt{400 - 4\pi^2} = 1.013$，几乎没有提高。@fig:pne-damped画出了所有$a$下的衰减率。
:::

::: figure fig:pne-damped {fig=n9-pne-damped width=0.75}
长度为$1$的阻尼弦：其能量衰减率随阻尼$a$的变化。衰减率为$a \le 2\pi$时对应$a$，$a \ge 2\pi$时对应$a - \sqrt{a^2 - 4\pi^2}$。最大值是$2\pi$，在$a = 2\pi$处取得。细曲线是第二模态的衰减率，其中用$4\pi^2$代替$\pi^2$。它总不低于第一模态。
:::

## 动能与势能

现在设$a = 0$。能量的每一半各有什么变化？

::: example ex:pne-plucked (拨动的弦)
在@ex:pwv-plucked中，长度为$1$的弦被拉到高度$1$处，在$x = \frac14$点，且$c = 1$。其正弦系数为$b_k = \frac{32 \sin(k\pi/4)}{3 k^2 \pi^2}$。将$g$的级数代入该例的公式中，则得$u = \sum_k b_k \cos k\pi t \, \sin k\pi x$，如同@prop:psv-string所示，尽管$g$此处存在一个拐角。模式$k$始终具有能量$\frac14 k^2 \pi^2 b_k^2$，其中动能部分为$\frac14 k^2 \pi^2 b_k^2 \sin^2 k\pi t$。总能量为
$$ E = \sum_{k=1}^\infty \frac{k^2 \pi^2 b_k^2}{4} = \frac{256}{9\pi^2} \sum_{k=1}^\infty \frac{\sin^2 (k\pi/4)}{k^2} = \frac{256}{9\pi^2} \cdot \frac{3\pi^2}{32} = \frac83 . $$
这就是$\frac12 \int_0^1 g'^2 \, dx = \frac12 \big( 16 \cdot \frac14 + \frac{16}{9} \cdot \frac34 \big)$。开始时全部是势能。对于$0 < t < \frac14$，只有两个角之间的部分在移动。它的长度是$2t$，向下速度为$\frac83$，因此动能是$\frac{64}{9} t$。动能增长到$\frac{16}{9}$，此时$t = \frac14$；保持到$t = \frac34$，再下降到$0$，此时$t = 1$。之后如此重复。@fig:pne-string展示了这一点。两部分仅在个别时刻相等，但它们在$0 \le t \le 1$上的平均值均为$\frac43$。
:::

::: figure fig:pne-string {fig=n9-pne-string width=0.8}
用级数的$4000$项计算@ex:pne-plucked中被拨动的弦的动能和势能，以及它们的和$\frac83$。
:::

整体上，波会逐渐消散，然后达到平衡。

::: proposition prop:pne-equipartition (相等的一半) {lean="none: needs the Fourier transform solution of the wave equation in R^n with the Riemann-Lebesgue lemma for the energies, a long computation not done here"}
设$g \in C^2(\mathbb{R})$和$h \in C^1(\mathbb{R})$为$0$对于$|x| \ge R$，且设$u$满足$u_{tt} = u_{xx}$的这些数据。则对所有$t \ge R$
$$ \frac12 \int_{\mathbb{R}} u_t^2 \, dx = \frac12 \int_{\mathbb{R}} u_x^2 \, dx = \frac E2 . $$ {#eq:pne-equipartition}
:::

这是**能量均分**：每部分获得相同的能量。原因在于达朗贝尔公式：$u$是向左传播的波加上向右传播的波。对于其中一项$u_t = \pm u_x$，因此它的两半相等。在时间$R$时，这两部分已分离（@exr:pne-equipartition）。

::: check chk:pne-damping
1. 对于哪个$a$，边长为$1$的正方形膜阻尼效果最佳？最佳阻尼率是多少？
2. 设 $U = (0, 1)$ 和 $a = 3$。求 $\beta$ 和 $\omega > 0$，使得 $e^{-\beta t} \cos(\omega t) \sin \pi x$ 满足 @eq:pne-damped。@prop:pne-damped 给出的速率是多少？
3. 设$g = 0$，并设$h \ne 0$对所有$|x| \ge R$满足$h = 0$。在$t = 0$和$t = R$时，两部分各是多少？
:::
