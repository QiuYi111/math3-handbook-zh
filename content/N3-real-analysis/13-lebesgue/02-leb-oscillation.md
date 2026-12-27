---
title: 振幅
---

在一点处连续，意味着$f$在该点附近的值彼此接近。振幅衡量它们彼此能分得多开。它把连续性这个“是或否”的问题变成一个数，而这个数较大的集合是闭集。

## 一点处的振幅

N1 在有界函数于区间$J$上的上确界与下确界之间使用了差$M - m = \sup \{ |f(y) - f(z)| : y, z \in J \}$（@lem:ri-oscillation）。我们称它为$f$在$J$上的振幅，记作$\operatorname{osc}(f, J)$。区间越短，振幅越小或不变。

::: definition def:leb-oscillation (振幅)
设$f$在$[a, b]$上有界，并设$x \in [a, b]$。对每个$\delta > 0$，令$J_\delta = [a, b] \cap (x - \delta, x + \delta)$。函数$f$在$x$处的**振幅**是
$$ \omega_f(x) = \lim_{\delta \to 0^+} \operatorname{osc}(f, J_\delta) = \inf_{\delta > 0} \operatorname{osc}(f, J_\delta) . $$ {#eq:leb-oscillation}
:::

::: lean def:leb-oscillation
:::

该极限存在，因为$\operatorname{osc}(f, J_\delta)$随着$\delta$的减小而减小，且至少为$0$。

::: proposition prop:leb-oscillation-continuity (振荡与连续性)
在 $[a, b]$ 上有界的函数 $f$ 在 $x$ 处连续当且仅当 $\omega_f(x) = 0$。
:::

::: proof
设$f$在$x$处连续，并设$\varepsilon > 0$。存在某个$\delta > 0$，使得对$y \in J_\delta$有$|f(y) - f(x)| < \varepsilon$。于是对$y, z \in J_\delta$有$|f(y) - f(z)| < 2 \varepsilon$，所以$\omega_f(x) \le 2 \varepsilon$。反之，若$\omega_f(x) = 0$且$\varepsilon > 0$，可取某个$\delta$使$\operatorname{osc}(f, J_\delta) < \varepsilon$成立。由$x \in J_\delta$，对一切$y \in J_\delta$都有$|f(y) - f(x)| < \varepsilon$。
:::

::: lean prop:leb-oscillation-continuity
:::

::: example ex:leb-oscillations (振幅)
1. 设$f$在$x$处有跳跃：单侧极限$f(x^-)$和$f(x^+)$存在且不相等，并且$f(x)$介于二者之间。那么$\omega_f(x) = |f(x^+) - f(x^-)|$，即跳跃的大小。
2. 设$f(x) = \sin(1/x)$在$x \ne 0$时，且$f(0) = 0$。围绕$0$的每个区间中，都既有满足$f = 1$的点，也有满足$f = -1$的点。所以$\omega_f(0) = 2$。
3. 托梅函数$T$在每一点都有$\omega_T(x) = T(x)$：在每一点处，$T$的极限都是$0$（@prop:cont-thomae），所以$x$附近除$T(x)$以外的值都接近$0$。
4. 狄利克雷函数在每一点的振幅都等于$1$。
:::

@fig:leb-oscillation展示了前两种情形。

::: figure fig:leb-oscillation {fig=n3-leb-oscillation width=0.9}
(a) 在$x = 1$处有大小为$1$的跳跃的函数。在$1$周围的每个区间$J_\delta$上，函数值形成一个高度接近$1$的带状区域，所以$1$处的振幅为$1$。(b) 函数$\sin(1/x)$在$0$处取值为$0$。围绕$0$的每个区间都包含值$1$和$-1$，所以$0$处的振幅为$2$。
:::

## 振幅较大的集合

::: proposition prop:leb-oscillation-closed (振幅较大是一个封闭条件)
设$f$在$[a, b]$上有界，并设$\varepsilon > 0$。集合$D_\varepsilon = \{ x \in [a, b] : \omega_f(x) \ge \varepsilon \}$是闭集。函数$f$不连续的点所成的集合$D$，是各集合$D_{1/n}$（$n \ge 1$）的并集。
:::

::: proof
我们证明$D_\varepsilon$在$[a, b]$中的补集在$[a, b]$中是相对开集。设$\omega_f(x) < \varepsilon$，取$\delta > 0$使$\operatorname{osc}(f, J_\delta) < \varepsilon$。设$x' \in [a, b]$满足$|x' - x| < \delta / 2$。以$x'$为中心、半径为$\delta/2$的区间包含在以$x$为中心、半径为$\delta$的区间内。所以$\omega_{f}(x') \le \operatorname{osc}(f, J_\delta) < \varepsilon$，且$x' \notin D_\varepsilon$。因此$D_\varepsilon$在$[a, b]$中是闭集，进而在$\mathbb{R}$中也是闭集。由@prop:leb-oscillation-continuity，$x \in D$当且仅当$\omega_f(x) > 0$，即当且仅当对某个$n$有$\omega_f(x) \ge 1/n$。
:::

一个有界函数的间断点集合是一个$F_\sigma$集（@def:baire-f-sigma）。这与@thm:baire-continuity-points一致，它表明连续点构成一个$G_\delta$集。集合$D_\varepsilon$是闭且有界的，因此是紧集。勒贝格准则利用了这一紧性。

::: check chk:leb-oscillation
1. 求$\omega_f(0)$：分别对$[-1, 1]$上的$f(x) = \lfloor x \rfloor$，以及满足$f(0) = 0$的$f(x) = x \sin(1/x)$。
2. 设$f$为$[0, \frac12]$在$[0, 1]$上的指示函数。对$0 < \varepsilon \le 1$求集合$D_\varepsilon$。
3. 设托梅函数定义在$[0, 1]$上的，描述$D_{1/3}$。
:::
