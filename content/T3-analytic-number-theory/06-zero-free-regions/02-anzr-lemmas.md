---
title: 全纯函数的两个引理
---

我们对$\zeta(s)$在$\sigma = 1$附近的了解，是$|\zeta(s)|$的一个上界。零点体现在$\frac{\zeta'}{\zeta}$中。从第一个到第二个的路径要经过$\log|\zeta(s)|$，即一个对数的实部。所以我们先问：实部能告诉我们关于整个函数的什么信息？

## 实部控制函数

函数$f(z) = \frac{2z}{1 + z}$将圆盘$|z| < 1$映射到半平面$\operatorname{Re} w < 1$上。它的实部小于$1$，但$f(-0.9) = -18$。因此，$\operatorname{Re} f$的上界不能给出整个圆盘上的界。在较小的圆盘$|z| \le \frac12$上则可以：有$|f(z)| \le 2$，在$z = -\frac12$处取等号。在满足$f(0) = 0$的函数中，这个例子是最坏的。**博雷尔-卡拉泰奥德里引理**说明，每个圆盘都如此。

::: lemma lem:anzr-borel-caratheodory (博雷尔和卡拉泰奥德里)
设$0 < r < R$。设$f$在包含圆盘$|z - a| \le R$的开集上全纯，并在圆周$|z - a| = R$上满足$\operatorname{Re} f(z) \le A$。

1. 若$f(a) = 0$，则对$|z - a| \le r$
$$ |f(z)| \le \frac{2r A}{R - r} , \qquad |f'(z)| \le \frac{2R A}{(R - r)^2} . $$ {#eq:anzr-borel-caratheodory}
2. 对任意值$f(a)$，当$|z - a| \le r$时有$|f(z)| \le \frac{2r A}{R - r} + \frac{R + r}{R - r} |f(a)|$。
:::

::: proof
我们可以取$a = 0$。对第一部分，令$f(z) = \sum_{n \ge 1} c_n z^n$。由@thm:cif-analytic，该级数在$|z| \le R$上一致收敛。在圆周上，$\operatorname{Re} f(R e^{i\theta})$是$c_n R^n e^{in\theta}$与这些项的共轭之和的一半。逐项积分：$\operatorname{Re} f(R e^{i\theta})$在$[0, 2\pi]$上的积分是$0$，而当$n \ge 1$时，$\operatorname{Re} f(R e^{i\theta}) \, e^{-in\theta}$的积分是$\pi c_n R^n$。在第二个积分中，我们可以把$\operatorname{Re} f$换成$\operatorname{Re} f - A$。函数$A - \operatorname{Re} f$不是负的，因此
$$ \pi |c_n| R^n \le \int_0^{2\pi} \big( A - \operatorname{Re} f(R e^{i\theta}) \big) \, d\theta = 2\pi A . $$
因此，当$n \ge 1$时有$|c_n| \le \frac{2A}{R^n}$。取$x = \frac rR$可得
$$ |f(z)| \le 2A \sum_{n \ge 1} x^n = \frac{2A x}{1 - x} , \qquad |f'(z)| \le \frac{2A}{R} \sum_{n \ge 1} n x^{n - 1} = \frac{2A}{R (1 - x)^2} , $$
这两个就是两个界。对第二部分，对$f - f(0)$使用第一部分，它的实部至多为$A + |f(0)|$（@exr:anzr-borel-shift）。
:::

柯西估计@eq:cif-estimates需要在圆周上有$|f|$。这里实部的上界就够了，因为它的平均值为$0$。施瓦茨引理给出第二种证明（@exr:anzr-borel-equality）。达到界的函数见@fig:anzr-borel。

::: figure fig:anzr-borel {fig=t3-anzr-borel width=0.95}
函数$f(z) = \frac{2z}{1 + z}$。左图：单位圆盘内半径为$\frac14$（实线）、$\frac12$（虚线）和$0.7$（点线）的圆。右图：它们在半平面$\operatorname{Re} w < 1$中的像。点是$z = -\frac12$和$f(-\frac12) = -2$，在那里达到界$\frac{2r}{1 - r}$。
:::

主要定理只用$f'$的界，而@exr:anzr-entire用第二部分。

## 靠近零点时

在$f$的零点$\rho$附近，$\frac{f'}{f}$是什么样子？对于$\zeta$和它的第一个满足$\gamma_1 = 14.1347\ldots$的零点$\rho_1 = \frac12 + i\gamma_1$，程序在$s = \sigma + i\gamma_1$处给出下面的数。

| $\sigma$ | $0.51$ | $0.6$ | $0.75$ | $1$ |
|---|---|---|---|---|
| $\frac{\zeta'}{\zeta}(s)$ | $99.595 - 0.082i$ | $9.601 - 0.079i$ | $3.609 - 0.074i$ | $1.624 - 0.066i$ |
| $\frac{1}{s - \rho_1}$ | $100$ | $10$ | $4$ | $2$ |

项$\frac{1}{s - \rho_1}$解释了大的部分，其余部分有界。下一个引理对每个有已知界的全纯函数证明这一点。

::: lemma lem:anzr-local (局部公式)
设$R > 0$，设$f$在包含圆盘$|s - s_0| \le R$的开集上全纯。设$f(s_0) \neq 0$，并且
$$ \Big| \frac{f(s)}{f(s_0)} \Big| \le e^M \qquad (|s - s_0| \le R) . $$ {#eq:anzr-local-bound}
设$\rho$遍历$f$的零点，满足$|\rho - s_0| \le \frac R2$，每个零点按重数重复出现。那么当$s$不是零点时，对$|s - s_0| \le \frac R4$
$$ \Big| \frac{f'}{f}(s) - \sum_\rho \frac{1}{s - \rho} \Big| \le \frac{16 M}{R} . $$ {#eq:anzr-local}
:::

::: proof
*除以零点。*$\rho$只有有限多个，因为$f$在$s_0$附近不等于$0$（@thm:cif-identity）。令
$$ g(s) = \frac{f(s)}{f(s_0)} \prod_\rho \frac{s_0 - \rho}{s - \rho} . $$
填上可去奇点后，$g$在$f$全纯处也全纯，$g(s_0) = 1$，并且$g$在满足$|s - s_0| \le \frac R2$的区域内没有零点。

*界仍然成立。*在圆周$|s - s_0| = R$上有$|s - \rho| \ge R - \frac R2 \ge |s_0 - \rho|$。所以每个因子的绝对值至多为$1$，且在此圆周上有$|g| \le e^M$。由@cor:cif-maximum-boundary，在整个圆盘上有$|g| \le e^M$。$f$在半径$R$的圆周上的零点没有妨碍，因为我们只除以满足$|\rho - s_0| \le \frac R2$的零点。

*取对数。*$g$在大圆盘内的零点有有限多个，且与$s_0$的距离大于$\frac R2$。所以在以$s_0$为中心、半径略大于$\frac R2$的某个开圆盘内，$g$没有零点。在该圆盘内，$g = e^h$，其中$h$全纯且$h(s_0) = 0$（@cor:cint-log-simply-connected）。此外，$\operatorname{Re} h = \log|g| \le M$。

*用第一个引理。*@lem:anzr-borel-caratheodory的第一部分对$h$取半径$\frac R4 < \frac R2$，给出当$|s - s_0| \le \frac R4$时的$|h'(s)| \le 2 \cdot \frac R2 \cdot M \cdot (\frac R4)^{-2} = \frac{16M}{R}$。最后$h' = \frac{g'}{g} = \frac{f'}{f} - \sum_\rho \frac{1}{s - \rho}$。
:::

::: example ex:anzr-local (只有一个零点的函数)
设$f(z) = (1 - 4z) e^z$，$s_0 = 0$，$R = 1$。在单位圆盘上有$|f| \le 5e$，所以$M = 1 + \log 5 = 2.609\ldots$。零点$\frac14$近到足以计入，并且$\frac{f'}{f}(z) = \frac{1}{z - 1/4} + 1$。@eq:anzr-local中的真实差值是$1$，引理允许$16M = 41.8$。
:::

三个半径见@fig:anzr-local。对$\zeta(s)$和$L(s, \chi)$，我们总是取
$$ s_0 = \tfrac{17}{16} + it , \qquad R = \tfrac12 . $$ {#eq:anzr-center}
那么大圆盘位于$\frac{9}{16} \le \sigma \le \frac{25}{16}$内，公式对$\frac{15}{16} \le \sigma \le \frac{19}{16}$在$\sigma + it$处成立。误差至多为$32M$。

::: figure fig:anzr-local {fig=t3-anzr-local width=0.6}
@lem:anzr-local的三个圆以$s_0 = \frac{17}{16} + it$为圆心，取$R = \frac12$。函数在实线圆内有界，虚线圆内的零点计入和式，公式在点线圆内成立。五个零点（叉号）是虚构的。
:::

## 一次处理一个零点

设$s = \sigma + it$位于和式中所有零点$\rho = \beta + i\gamma$的右侧。那么每一项都有正的实部：
$$ \operatorname{Re} \frac{1}{s - \rho} = \frac{\sigma - \beta}{(\sigma - \beta)^2 + (t - \gamma)^2} > 0 . $$ {#eq:anzr-positive}
因此，我们可以去掉任何不想要的零点：
$$ - \operatorname{Re} \frac{f'}{f}(s) \le \frac{16M}{R} - \sum_{\rho \in S} \operatorname{Re} \frac{1}{s - \rho} $$ {#eq:anzr-one-sided}
对零点$\rho$的任意集合$S$都成立。我们不需要知道零点有多少个。

::: check chk:anzr-lemmas
1. 设$f(0) = 0$，在$|z| = 1$上有$\operatorname{Re} f \le 1$。当$|z| \le \frac13$时，$|f|$最大能有多大？
2. 在@lem:anzr-local的证明中，哪里用到了乘积中的零点满足$|\rho - s_0| \le \frac R2$？
3. 为什么$-\operatorname{Re} \frac{f'}{f}(s)$没有像@eq:anzr-one-sided那样的下界？
:::
