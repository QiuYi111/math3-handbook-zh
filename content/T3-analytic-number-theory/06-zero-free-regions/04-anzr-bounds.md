---
title: 无零点区域中的界
---

不含零点的区域只有配上其中$\frac{\zeta'}{\zeta}$和$\frac1\zeta$的界才有用。第七章在该区域内沿一条直线积分$\frac{\zeta'}{\zeta}$。在直线$\sigma = 1$上，数值很小。表中列出$2 \le t \le T$在步长为$0.02$的网格上的最大值。

| $T$ | $10$ | $100$ | $1000$ |
|---|---|---|---|
| $\lvert \frac{\zeta'}{\zeta}(1 + it) \rvert$ | $0.471$ | $1.626$ | $1.889$ |
| $\lvert \zeta(1 + it) \rvert^{-1}$ | $1.568$ | $3.067$ | $3.205$ |
| $\log(T + 2)$ | $2.485$ | $4.625$ | $6.910$ |

这些数值保持在$\log T$以下。我们证明阶为$\log|t|$的界，略偏于直线左侧也成立。为此，我们只向下走到距区域边缘一半的地方，因为靠近零点时$\frac{\zeta'}{\zeta}$无界。

::: proposition prop:anzr-bounds (经典区域中的界)
设$0 < c \le \frac1{16}$为使得@thm:anzr-zeta成立的常数。当$|t| \ge 2$且$\sigma \ge 1 - \frac{c}{2 \log(|t| + 2)}$时，
$$ \frac{\zeta'}{\zeta}(s) = O(\log|t|) , \qquad \frac{1}{\zeta(s)} = O(\log|t|) . $$ {#eq:anzr-bounds}
这些常数仅依赖于$c$。
:::

::: proof
想法是将 $s$ 与一个位于 $\sigma = 1$ 正右方且高度相同的点 $s'$ 进行比较。在该点处，欧拉乘积给出上下界。设 $\ell = \log(|t| + 2)$、$\eta = \frac c\ell$ 和 $s' = 1 + \eta + it$。由于 $\ell \ge \log 4$，故有 $\eta < \frac{1}{16}$。

*在$s'$的右侧。* 设$\sigma \ge 1 + \eta$。由@eq:anzr-pole知，对$\sigma \le 2$有$\big| \frac{\zeta'}{\zeta}(s) \big| \le -\frac{\zeta'}{\zeta}(\sigma) \le \frac1\eta$；对更大的$\sigma$，$2$处的值是一个界。又有$\frac{1}{|\zeta(s)|} \le \zeta(\sigma) \le 1 + \frac1\eta$。两者都是$O(\ell)$。

*附近的零点。* 现在令$1 - \frac\eta2 \le \sigma \le 1 + \eta$。对@eq:anzr-center的选取使用@lem:anzr-local。该圆盘远离极点，因为其中的高度绝对值至少为$\frac32$。由@cor:anzf-polynomial-growth，$M = O(\ell)$。设$\rho$是满足$|\rho - s_0| \le \frac14$的零点。它的高度绝对值至多为$|t| + \frac14$，且$\log(|t| + \frac94) < \frac{\ell}{0.9}$。所以由@thm:anzr-zeta，$\beta \le 1 - 0.9 \eta$。由此得$\sigma - \beta \ge 0.4 \eta$，而$|s' - s| \le 1.5 \eta$。因此$|s' - \rho| \le |s - \rho| + 1.5 \eta \le 5 |s - \rho|$，且
$$ \Big| \frac{1}{s - \rho} - \frac{1}{s' - \rho} \Big| = \frac{|s' - s|}{|s - \rho| |s' - \rho|} \le \frac{7.5 \, \eta}{|s' - \rho|^2} \le 7.5 \operatorname{Re} \frac{1}{s' - \rho} , $$ {#eq:anzr-compare}
因为$s' - \rho$的实部至少为$\eta$。

*对数导数。* 由$s'$处的局部公式得右边各项之和的界：$\sum_\rho \operatorname{Re} \frac{1}{s' - \rho} \le \big| \frac{\zeta'}{\zeta}(s') \big| + 32M = O(\ell)$。将$s$和$s'$处的局部公式相减，并用@eq:anzr-compare：
$$ \Big| \frac{\zeta'}{\zeta}(s) \Big| \le \Big| \frac{\zeta'}{\zeta}(s') \Big| + 7.5 \sum_\rho \operatorname{Re} \frac{1}{s' - \rho} + 64 M = O(\ell) . $$

*倒数。* 从$s$到$s'$的线段位于该区域内，其长度至多为$1.5 \eta$。所以
$$ \log \frac{1}{|\zeta(s)|} = \log \frac{1}{|\zeta(s')|} + \int_\sigma^{1 + \eta} \operatorname{Re} \frac{\zeta'}{\zeta}(x + it) \, dx \le \log \Big( 1 + \frac1\eta \Big) + 1.5 \, \eta \cdot O(\ell) . $$
最后一项是$O(1)$，且$\frac{1}{|\zeta(s)|} = O(\ell)$。最后，当$|t| \ge 2$时，$\ell \le 2 \log|t|$。
:::

$1$处的极点正是条件$|t| \ge 2$的来由。当$|t| \le 2$时，函数$\frac{\zeta'}{\zeta}(s) + \frac{1}{s - 1}$和$\frac{1}{\zeta(s)}$在同一区域内有界：它们在满足$\sigma \le 3$的紧致部分上连续，在其右侧，狄利克雷级数给出界。同样地，$\log \zeta(s) = O(\log\log(|t| + 2))$（@exr:anzr-log-zeta）。

::: check chk:anzr-bounds
1. 如果走到区域的边缘$\sigma = 1 - \eta$，证明在哪里失效？
2. 为什么在$[\sigma, 1 + \eta]$上的积分有界，尽管$\frac{\zeta'}{\zeta}$可以达到$\log|t|$？
:::
