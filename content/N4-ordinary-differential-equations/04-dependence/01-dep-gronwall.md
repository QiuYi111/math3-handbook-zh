---
title: 格伦沃尔不等式
---

N1证明了：满足$u(t) \le C + L \int_{a}^t u$的连续函数$u \ge 0$至多为$C e^{L(t - a)}$（@thm:gronwall）。常数$C$和常数$L$对本章来说太死板。扰动方程的两个解之差满足一个不等式，其中多出一项，它随$t$增长；解的导数则满足一个不等式，其系数沿解变化。本节证明一般形式。

## 积分形式

::: theorem thm:dep-gronwall (格伦沃尔不等式)
设$u$、$\alpha$和$\beta$在$[a, b]$上连续，且$\beta \ge 0$，设
$$ u(t) \le \alpha(t) + \int_a^t \beta(s) u(s) \, ds \qquad \text{for all } t \in [a, b] . $$ {#eq:dep-gronwall-hyp}
则
$$ u(t) \le \alpha(t) + \int_a^t \alpha(s) \beta(s) \exp\Big( \int_s^t \beta(r) \, dr \Big) \, ds \qquad \text{for all } t \in [a, b] . $$ {#eq:dep-gronwall-general}
如果$\alpha$还是递增的，则$u(t) \le \alpha(t) \exp\big( \int_a^t \beta(r) \, dr \big)$。
:::

::: proof
设 $v(t) = \int_a^t \beta(s) u(s) \, ds$ 和 $B(t) = \int_a^t \beta(r) \, dr$。由微积分基本定理 $v' = \beta u$，以及 @eq:dep-gronwall-hyp 和 $\beta \ge 0$，
$$ v'(t) = \beta(t) u(t) \le \beta(t) \alpha(t) + \beta(t) v(t) . $$
$e^{-B(t)} v(t)$的导数是$e^{-B(t)} \big( v'(t) - \beta(t) v(t) \big) \le e^{-B(t)} \alpha(t) \beta(t)$。从$a$积分到$t$，并使用$v(a) = 0$：
$$ e^{-B(t)} v(t) \le \int_a^t e^{-B(s)} \alpha(s) \beta(s) \, ds . $$
乘以 $e^{B(t)}$。由于 $B(t) - B(s) = \int_s^t \beta$，因此得到 $v(t) \le \int_a^t \alpha(s) \beta(s) e^{\int_s^t \beta} \, ds$，而 @eq:dep-gronwall-general可由 $u \le \alpha + v$推出。

如果$\alpha$是递增的，则$\alpha(s) \le \alpha(t)$对于$s \le t$成立，因此@eq:dep-gronwall-general中的积分至多为
$$ \alpha(t) \int_a^t \beta(s) e^{B(t) - B(s)} \, ds = \alpha(t) \Big[ -e^{B(t) - B(s)} \Big]_{s = a}^{s = t} = \alpha(t) \big( e^{B(t)} - 1 \big) . $$
然后 $u(t) \le \alpha(t) + \alpha(t)(e^{B(t)} - 1) = \alpha(t) e^{B(t)}$。
:::

我们称@thm:dep-gronwall及其特殊情况为**格伦沃尔不等式**。该定理不需要$u \ge 0$，且$\alpha$可以为负。当$\alpha = C$和$\beta = L$为常数时，它还原为N1的形式：$u(t) \le C e^{L(t - a)}$。这个界可以达到：$u(t) = C e^{L(t - a)}$满足假设且取等号。

@fig:dep-gronwall展示了一个满足假设$C = L = 1$的函数，以及假设的右端和界。右端$U(t) = 1 + \int_0^t u$位于$u$和$e^t$之间。证明的顺序是：先证$u \le U$，再通过对$U$的微分不等式证$U \le e^t$。

::: figure fig:dep-gronwall {fig=n4-dep-gronwall width=0.55}
函数$u(t) = \exp\big( t/2 + \tfrac18 \sin 4t \big)$在$[0, 2]$上，满足$u' = \tfrac12(1 + \cos 4t) u \le u$，因此$u(t) \le 1 + \int_0^t u$。虚线表示右边$U(t) = 1 + \int_0^t u$，上方曲线是格罗沃尔不等式的上界$e^t$。在$t = 2$处，三个值约为$3.1$、$4.5$和$7.4$。
:::

## 具有恒定速率和恒定误差的形式

两个不同方程的两个解的差满足一个假设，其中包含一个随$t$线性增长的项。下一个形式处理这种情况。这是Mathlib中使用的形式，称为`gronwallBound`。

::: corollary cor:dep-gronwall-affine (一个速率与一个误差)
设$u$在$[a, b]$上连续，设$C \ge 0$，$L > 0$和$\varepsilon \ge 0$，且设
$$ u(t) \le C + \int_a^t \big( L u(s) + \varepsilon \big) \, ds \qquad \text{for all } t \in [a, b] . $$
然后
$$ u(t) \le C e^{L(t - a)} + \frac{\varepsilon}{L} \big( e^{L(t - a)} - 1 \big) \qquad \text{for all } t \in [a, b] . $$ {#eq:dep-gronwall-affine}
:::

::: proof
令$w = u + \varepsilon / L$。则
$$ w(t) \le C + \frac{\varepsilon}{L} + L \int_a^t u(s) \, ds + \varepsilon (t - a) = C + \frac{\varepsilon}{L} + L \int_a^t w(s) \, ds . $$
用常数$\alpha = C + \varepsilon/L$和$\beta = L$对@thm:dep-gronwall应用，得到$w(t) \le (C + \varepsilon/L) e^{L(t - a)}$。减去$\varepsilon / L$。
:::

::: lean cor:dep-gronwall-affine
:::

## 微分形式

信息常常是对导数的限制。若$u$可导，在$[a, b]$上满足$u' \le \beta u + \gamma$，且$\beta$和$\gamma$连续，则积分给出$u(t) \le u(a) + \int_a^t \gamma + \int_a^t \beta u$，即@eq:dep-gronwall-hyp。当$\beta \ge 0$时，定理适用。但对微分形式，$\beta$的符号无关紧要，证明更短。

::: proposition prop:dep-gronwall-differential (微分形式)
设$u$在$[a, b]$上可导，且$u'(t) \le \beta(t) u(t)$成立，其中$\beta$是任意符号的连续函数。则$u(t) \le u(a) \exp\big( \int_a^t \beta \big)$在$[a, b]$上成立。
:::

::: proof
由$B(t) = \int_a^t \beta$，$e^{-B} u$的导数为$e^{-B}(u' - \beta u) \le 0$。所以$e^{-B(t)} u(t) \le u(a)$。
:::

::: lean prop:dep-gronwall-differential
:::

积分形式需要$\beta \ge 0$。在$[0, 1]$上取$\beta = -1$和$\alpha = 1$时，常数$u = \tfrac12$满足$u(t) \le 1 - \int_0^t u = 1 - t/2$。定理的结论会是$\tfrac12 \le e^{-t}$，但它在$t = 1$处不成立。微分形式不能用于这个$u$，因为$u' = 0$并不至多为$-u$。

::: example ex:dep-gronwall-norm (线性方程组解的范数)
设$\mathbf{x}$在$[a, b]$上满足$\mathbf{x}' = A(t) \mathbf{x}$，其中$A$是连续矩阵函数。积分方程给出
$$ \lVert \mathbf{x}(t) \rVert \le \lVert \mathbf{x}(a) \rVert + \int_a^t \lVert A(s) \rVert \, \lVert \mathbf{x}(s) \rVert \, ds , $$
式中范数为算子范数$\lVert A(s) \rVert$。用常数$\alpha = \lVert \mathbf{x}(a) \rVert$对@thm:dep-gronwall应用，得到$\lVert \mathbf{x}(t) \rVert \le \lVert \mathbf{x}(a) \rVert \exp \int_a^t \lVert A(s) \rVert \, ds$。对常数矩阵，这就是$\lVert e^{(t - a)A} \mathbf{x}(a) \rVert \le e^{(t - a) \lVert A \rVert} \lVert \mathbf{x}(a) \rVert$，即第2章的界。
:::

::: check chk:dep-gronwall
1. 一个连续的$u$在$u(t) \le 2 + \int_0^t 3u(s) \, ds$上满足$[0, 1]$。给出$u(1)$的一个界。
2. 一个连续的$u$在$[0, 2]$上满足$u(t) \le t + \int_0^t u(s) \, ds$。从@cor:dep-gronwall-affine给出$u(t)$的界。
3. 格罗滕瓦尔德不等式中的界限一般无法改进的原因是什么？
:::
