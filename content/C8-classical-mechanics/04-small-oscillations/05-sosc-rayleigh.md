---
title: 瑞利原理
---

当梁的刚度增大，或某一点被固定时，桥的频率如何变化？这些频率是某个函数的极值点，由此可以给出答案。

## 频率作为极值

对于列向量$x \ne 0$设
$$ R(x) = \frac{U_2(x)}{T_2(x)} = \frac{x \cdot U_0x}{x \cdot T_0x} . $$ {#eq:sosc-quotient}
对于$T_0 = I$，这是A1的瑞利商。如果$s$是某模的形状，那么$R(s) = \lambda = \nu^2$。梯度是
$$ \nabla R(x) = \frac{2}{x \cdot T_0x}\bigl( U_0x - R(x)\,T_0x \bigr) . $$ {#eq:sosc-stationary}
所以$R$在$x$处为驻点，当且仅当$x$满足$U_0x = \lambda T_0x$，且$\lambda = R(x)$。这就是瑞利原理：模态的形状是$R$的驻点。

::: proposition prop:sosc-minmax (平方频率的极小极大值)
设$\lambda_1 \le \dots \le \lambda_n$和$s_1, \dots, s_n$如@thm:sosc-normal-modes所述。对于$k = 1, \dots, n$，
$$ \lambda_k = \min_{\dim S = k}\ \max_{x \in S, \, x \ne 0} R(x) = \max_{\dim S = n - k + 1}\ \min_{x \in S, \, x \ne 0} R(x) , $$ {#eq:sosc-minmax}
其中$S$遍历给定维度的$\mathbb{R}^n$的子空间。特别地，$\lambda_1 = \min R$和$\lambda_n = \max R$。
:::

::: proof
对 $x = \sum_i y_is_i$，由 @eq:sosc-diagonal 得 $R(x) = \sum_i\lambda_iy_i^2 \big/ \sum_iy_i^2$；它是 $\lambda_i$ 以 $y_i^2$ 为权的加权平均。设 $S_k$ 是 $s_1, \dots, s_k$ 的张成空间，设 $S_k'$ 是 $s_k, \dots, s_n$ 的张成空间。在 $S_k$ 上，$R$ 的最大值是 $\lambda_k$；在 $S_k'$ 上，最小值是 $\lambda_k$。

设$\dim S = k$。则$\dim S + \dim S_k' = n + 1$，所以$S$和$S_k'$有公共向量$x \ne 0$。对它，$R(x) \ge \lambda_k$。因此$R$在$S$上的最大值至少是$\lambda_k$，且对$S = S_k$取等号。对第二个公式，设$\dim S = n - k + 1$。则$S$和$S_k$有公共向量$x \ne 0$，且$R(x) \le \lambda_k$。因此$S$上的最小值至多是$\lambda_k$，且对$S = S_k'$取等号。
:::

::: lean prop:sosc-minmax
:::

对$T_0 = I$，最后一句就是@thm:rayleigh；而@eq:sosc-minmax是 Courant–Fischer 定理的实数形式（@thm:man-courant-fischer）。

取一个试探形状$x$，就得到一个界：$\lambda_1 \le R(x)$。即使猜得粗略，这个界也很好：在$x = s_1$处梯度为$0$，所以形状的误差大小为$\varepsilon$时，$R$只改变$\varepsilon^2$的一个倍数。

::: example ex:sosc-trial (一次猜测估出链的最低频率)
对五个质量的链，取$k = m = 1$，试用抛物线$x_i = i(6 - i)$，即$x = (5, 8, 9, 8, 5)$。取墙在$0$处，相邻项之差为$5, 3, 1, -1, -3, -5$。因此$R(x) = \frac{70}{259}$，即相邻项之差的平方和除以各项的平方和，且$\sqrt{R(x)} = 0.519875$。真值为$\nu_1 = 0.517638$，比它低不到半个百分点。
:::

## 更刚或更重的系统

::: proposition prop:sosc-stiffer (更刚或更重的系统)
设$\lambda_k$为$(T_0, U_0)$的根。

1. 若$U_0' - U_0$半正定，则对所有$k$，$(T_0, U_0')$的根$\lambda_k'$满足$\lambda_k' \ge \lambda_k$。
2. 若$T_0' - T_0$和$U_0$都半正定，则对所有$k$，$(T_0', U_0)$的根$\lambda_k'$满足$\lambda_k' \le \lambda_k$。
:::

::: lean prop:sosc-stiffer
:::

所以，刚度增大绝不会使频率降低，质量增大绝不会使频率升高。证明见@exr:sosc-stiffer。在第二部分中，需要对$U_0$加一个条件：如果$U_0$是负定的，则$\lambda_k$都是负的，质量增大可使它们更接近$0$，即向上。

## 一个约束条件

现在固定系统中的一个点，或用一根杆连接两个点。一个完整约束（holonomic constraint）经过$p$，它的一阶部分为$c \cdot q = 0$，对应一个列向量$c \ne 0$。受约束的系统仍是自然系统，只是所在流形的维数少一。它在$p$处的二次部分是限制在超平面$H = \{ q : c \cdot q = 0 \}$上的形式$T_2$和$U_2$。在$U$这一情形中，这里用到了$p$是驻点这一事实：此时约束的二阶项不影响结果。

::: proposition prop:sosc-interlace (一个约束条件)
设$n \ge 2$。设$\lambda_1' \le \dots \le \lambda_{n-1}'$是将$T_2$和$U_2$限制在超平面$H$上得到的根。则
$$ \lambda_1 \le \lambda_1' \le \lambda_2 \le \lambda_2' \le \dots \le \lambda_{n-1}' \le \lambda_n . $$ {#eq:sosc-interlace}
位于$H$中的每个形状$s_k$也是约束系统某个模态的形状，且$\lambda_k$不变。
:::

::: lean prop:sosc-interlace
:::

在@exr:sosc-interlace中你能用@prop:sosc-minmax证明这一点。新频率位于旧频率之间，但不一定严格位于之间。如果$\lambda_k = \lambda_{k+1}$是重根，则对任意约束都有$\lambda_k' = \lambda_k$。如果某个模态本来已经满足约束，约束对它就不起作用。

::: example ex:sosc-interlace (固定链中的一个质量)
取五个质量的链，令$k/m = 1$，并固定第一个质量。剩下一个两端固定的四质量链，频率为$0.618034$，$1.175571$，$1.618034$，$1.902113$。它们把@ex:sosc-chain-five中的五个数隔开。

现在改为固定中间的质量。剩下两段各含两个质量的链，每段各有频率$1$和$\sqrt3$。所以四个频率是$1, 1, \sqrt3, \sqrt3$。全链的模态$2$和$4$中，中间质量静止，所以它们满足约束，保持不变。@fig:sosc-interlace画出了这两种情形。
:::

::: figure fig:sosc-interlace {fig=c8-sosc-interlace width=0.95}
五个质量的链的频率（中行）：固定第一个质量时（上行），固定中间质量时（下行）。带圆环的点表示两个相等的频率。虚线标出全链的频率。
:::

::: check chk:sosc-rayleigh
1. 对双摆试用形状$(1, 1)$。你得到$\nu_1$的哪个界？
2. 两端固定的链，在两个质量之间再加一根弹簧。频率会怎样变化？
3. 在@ex:sosc-co2中固定分子的第一个质量。数$0, 1, \frac{11}{3}$中哪些可以保留？
:::
