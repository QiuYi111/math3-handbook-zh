---
title: 练习
---

::: exercise exr:exu-quadratic-t {level=1}
求解初值问题$y' = 2ty^2$、$y(0) = c$，并求出每个$c \in \mathbb{R}$的最大区间。对哪些$c$，解在整个$\mathbb{R}$上存在？
:::

::: exercise exr:exu-abs-lipschitz {level=1}
证明$f(t, y) = |y|$在$\mathbb{R}^2$上关于$y$满足利普希茨条件，尽管它在直线$y = 0$上不可导。求出满足$y(0) = c$的$y' = |y|$的所有解。
:::

::: exercise exr:exu-flow-scalar {level=1}
求$x' = x$在$\mathbb{R}$上的流$\varphi_t$，以及$x' = -x + 1$在$\mathbb{R}$上的流。验证@eq:exu-group，并求出两者的轨道和平衡点。
:::

::: exercise exr:exu-tan-interval {level=2}
求出满足$y(t_0) = y_0$的$y' = 1 + y^2$的最大解及其最大区间。证明对任意初始点，这个区间的长度都是$\pi$，并与关于$(t_0, 0)$的最佳盒子下由@thm:exu-picard-lindelof给出的区间作比较。
:::

::: exercise exr:exu-t2-y2 {level=2}
证明$y' = t^2 + y^2$在$\mathbb{R}$上不存在解。证明每条解的最大区间都包含在$(-1 - \pi, 1 + \pi)$内。提示：当$|t| \ge 1$时，与$y' = 1 + y^2$作比较，并考虑$\arctan y$。
:::

::: exercise exr:exu-sin-global {level=2}
证明每个$x' = \sin x + t$的解在整个$\mathbb{R}$上都存在，并且两个在$t = 0$处取值不同的解永远不会相交。$x' = \sin(x^2) + t^3$是否也是如此？
:::

::: exercise exr:exu-flow-matrix {level=2}
设$A$是$n \times n$矩阵。利用@thm:lsys-exp-solution证明$\mathbf{x}' = A\mathbf{x}$的流为$\varphi_t(\boldsymbol{\xi}) = e^{tA}\boldsymbol{\xi}$。再用@thm:exu-flow重新证明$e^{(t + s)A} = e^{tA}e^{sA}$。这个证明用到了关于$e^{tA}$的哪些事实？
:::

::: exercise exr:exu-log-lipschitz {level=2}
设 $f(y) = -y\log|y|$ 对于 $y \ne 0$ 和 $f(0) = 0$。

1. 证明：当$|y|, |z| \le e^{-2}$且$y \ne z$时，$|f(y) - f(z)| \le 3|y - z| \log(1/|y - z|)$成立。提示：当$y$和$z$同号时，把$f(y) - f(z)$写成$f'$的积分，并利用$|\log s|$在$(0, 1)$上递减这一事实。
2. 由@thm:exu-osgood可得，$y = 0$是经过直线$y = 0$上一点的$y' = f(y)$的唯一解。
3. 用代换$u = \log y$求解初值问题$y' = f(y)$、$y(0) = y_0 > 0$。证明该解对所有$t$都存在，永远到不了$0$，并且当$t \to \infty$时趋于$1$。
:::

::: exercise exr:exu-sqrt-nonunique {level=2}
求出满足$y(0) = 0$的$y' = \sqrt{|y|}$的所有解，以及满足$y(0) = -1$的所有解。证明满足$y(0) = -1$的问题在$(-\infty, 2)$上恰好有一个解，而在$\mathbb{R}$上有无穷多个解。
:::

::: exercise exr:exu-hard-spring {level=2}
把$x'' = -x - x^3$写成方程组，并证明$H = \tfrac12 y^2 + \tfrac12 x^2 + \tfrac14 x^4$是首次积分。证明它的等值集是紧集，并由此推出所有解对所有时间都存在。右端是否满足@prop:exu-linear-growth的增长条件？
:::

::: exercise exr:exu-blowup-compute {level=2 compute=true}
用经典龙格-库塔方法跟随满足$y(0) = 1$的$y' = y^2 - t$的解直到爆破，并把爆破时间估计到四位数字。接近爆破时，步长必须缩小，或者程序必须切换到$w = 1/y$：推导出$w$的方程并使用它。再对$y(0) = 0.8$和$y(0) = 0.75$重复这一过程。当$y(0)$趋于$0.7290$（即@fig:foe-opening的取值）时，爆破时间会怎样？
:::

::: exercise exr:exu-lean {level=2 lean=true}
在 Lean 的 Mathlib 中，定理`ODE_solution_unique`指出：如果$\mathbf{x}' = \mathbf{v}(t, \mathbf{x})$在$[a, b]$上的两个解在$a$处取值相同，并且$\mathbf{v}(t, \cdot)$在包含这两个解的一个集合上是利普希茨的，那么这两个解在$[a, b]$上一致。用它证明：满足$f' = f$、$g' = g$和$f(0) = g(0)$的两个函数$f, g \colon \mathbb{R} \to \mathbb{R}$对每个$b$都在$[0, b]$上一致。再推出满足$f' = f$和$f(0) = 1$的函数在$[0, b]$上是$\exp$。
:::

::: lean exr:exu-lean
:::

::: exercise exr:exu-comparison {level=3}
设$f$在$\mathbb{R}^2$上连续且局部利普希茨，设$y$是$y' = f(t, y)$满足$y(t_0) = b$的最大解，定义在$(\omega_-, \omega_+)$上。

1. 设 $f(t, y) \ge y^2$ 对所有 $t$ 和所有 $y \ge 1$ 成立，且设 $b \ge 1$。证明 $\omega_+ \le t_0 + 1/b$。
2. 设$|f(t, y)| \le 1 + y^2$处处成立。证明$\omega_+ \ge t_0 + \pi/2 - \arctan|b|$。
3. 把两部分都用于$y' = y^2 + 1/(1 + t^2)$、$y(0) = 1$。
:::

::: exercise exr:exu-bounded-global {level=3}
设$\mathbf{f} \colon \mathbb{R}^n \to \mathbb{R}^n$局部利普希茨，设$\mathbf{x}$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$在$(\omega_-, \omega_+)$上的最大解。

1. 证明：如果$\mathbf{x}$在$[0, \omega_+)$上有界，那么$\omega_+ = \infty$。
2. 证明：如果$\omega_+ = \infty$，并且当$t \to \infty$时$\mathbf{x}(t) \to \mathbf{p}$，那么$\mathbf{f}(\mathbf{p}) = \mathbf{0}$。
3. 举一个满足$\omega_+ = \infty$但不收敛的有界解的例子。
:::

::: exercise exr:exu-periodic {level=3}
设$\mathbf{x}$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的最大解，对某个$t_1 < t_2$满足$\mathbf{x}(t_1) = \mathbf{x}(t_2)$，并设$T = t_2 - t_1$。证明$\mathbf{x}$在整个$\mathbb{R}$上有定义，对所有$t$都有$\mathbf{x}(t + T) = \mathbf{x}(t)$，并且轨道就是闭合曲线$\mathbf{x}([t_1, t_2])$。证明：如果$\mathbf{x}$不是常数，那么存在最小的$p > 0$，使得对所有$t$都有$\mathbf{x}(t + p) = \mathbf{x}(t)$。
:::

::: exercise exr:exu-sublevel {level=3}
设$\mathbf{f} \colon \mathbb{R}^n \to \mathbb{R}^n$局部利普希茨连续。

1. 设$H \colon \mathbb{R}^n \to \mathbb{R}$属于类$C^1$，且在$\nabla H \cdot \mathbf{f} \le 0$处处处成立，每个集合$\{ H \le c \}$均为紧集。证明这些集合是正不变的，且每条解对所有$t \ge 0$均存在。
2. 设 $\mathbf{x} \cdot \mathbf{f}(\mathbf{x}) < 0$ 对所有 $\mathbf{x}$ 满足 $\lVert \mathbf{x} \rVert = R$，以欧几里得范数计。证明闭球 $\bar B(\mathbf{0}, R)$ 是正不变的。
3. 证明每个以$\mathbf{0}$为中心的闭球对$x' = -x + y^2$、$y' = -y - xy$都是正不变的，并且每条解在$t \ge 0$上均存在。
:::

::: exercise exr:exu-osgood-paper {level=4 source=osgood1898}
奥斯古德在1898年的论文[@osgood1898]中证明：对连续的$f$，$dy/dx = f(x, y)$有解，无需利普希茨条件；他还给出了$f$上使解唯一的较弱条件。@def:exu-osgood-condition的条件不能再减弱，意思如下。设$\omega$在$[0, \infty)$上连续、递增且是凹函数，满足$\omega(0) = 0$，当$r > 0$时$\omega(r) > 0$，并且$\int_0^1 dr/\omega(r) < \infty$。

1. 证明：对$a, b \ge 0$，有$|\omega(a) - \omega(b)| \le \omega(|a - b|)$；并且$f(y) = \omega(|y|)$满足$|f(y) - f(z)| \le \omega(|y - z|)$。
2. 证明：除$y = 0$之外，$y' = \omega(|y|)$、$y(0) = 0$还有一个当$t > 0$时为正的解。
3. 哪些$\omega(r) = r^\alpha$满足@eq:exu-osgood-integral？
:::

::: exercise exr:exu-lindelof-paper {level=4 source=lindelof1894}
皮卡证明，他的迭代序列在区间$|t - t_0| \le h$上收敛，其中$h$小于$a$、$b/M$和$1/L$，$L$是利普希茨常数。林德罗夫的注记[@lindelof1894]去掉了界$1/L$。证明他的结果对一个方程成立：在矩形$|t - t_0| \le a$、$|y - y_0| \le b$上，且满足$h = \min(a, b/M)$。用归纳法证明迭代序列留在矩形内，并且
$$ |\varphi_{k+1}(t) - \varphi_k(t)| \le \frac{M L^k |t - t_0|^{k+1}}{(k + 1)!} , $$
并推出一致收敛。与 N3 的加权范数作比较（@def:cmap-weighted-norm）；那种方法能达到同样的区间。
:::
