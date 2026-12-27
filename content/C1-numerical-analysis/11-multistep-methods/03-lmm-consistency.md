---
title: 一致性
---

单步法若其增量函数在 $h \to 0$ 时趋于 $f$（@def:osm-consistent），则称为一致的。对于多步法，同样的思想转化为特征多项式上的两个条件。

## 两个关于系数的条件

我们称方法@eq:lmm-method为一致方法，如果
$$ \rho(1) = 0 \qquad \text{and} \qquad \rho'(1) = \sigma(1) . $$ {#eq:lmm-consistent}
第一个条件说明，$y' = 0$ 的常数解在 $f = 0$ 时满足该方法：将 $y_{n + j} = c$ 代入 @eq:lmm-method，左边为 $c \rho(1)$。第二个条件说明，$y' = 1$ 的解 $y = t$ 也满足它：取 $y_{n + j} = t_n + jh$ 和 $f_{n + j} = 1$，左边为 $t_n \rho(1) + h \rho'(1)$，右边为 $h \sigma(1)$。当 $k = 1$ 且 $\rho(\zeta) = \zeta - 1$ 时，条件 $\sigma(1) = 1$ 即 $\beta_0 + \beta_1 = 1$，而单步法 $y_{n + 1} = y_n + h (\beta_0 f_n + \beta_1 f_{n + 1})$ 的增量函数趋于 $(\beta_0 + \beta_1) f$。所以这两个概念一致。

::: proposition prop:lmm-consistency (一致性) {lean="none: this library has only the condition `C_0 = C_1 = 0` for the two polynomials, not the order or the bound of the local error"}
1. 方法 @eq:lmm-method 一致，当且仅当 $C_0 = C_1 = 0$，也当且仅当其阶至少为 1。
2. 设该方法是一致的，且@eq:osm-ivp的解$y$在$C^{1}[t_0, T]$中。设$\omega(\delta)$为$\lvert y'(s) - y'(t) \rvert$在$s, t \in [t_0, T]$上满足$\lvert s - t \rvert \le \delta$的最大值。则
$$ \lvert \tau_{n + k} \rvert \le c \, h \, \omega(kh) , \qquad c = \sum_{j = 0}^{k} \big( j \lvert \alpha_j \rvert + \lvert \beta_j \rvert \big) , $$ {#eq:lmm-tau-small}
对所有满足 $t_{n + k} \le T$ 的 $n$ 成立，且当 $h \to 0$ 时 $\omega(kh) \to 0$。
:::

::: proof
由 @eq:lmm-constants，有 $C_0 = \sum_j \alpha_j = \rho(1)$ 和 $C_1 = \sum_j j \alpha_j - \sum_j \beta_j = \rho'(1) - \sigma(1)$。所以第 1 部分由 @thm:lmm-order-conditions 在 $p = 1$ 时可得。对于第 2 部分，写出 $t = t_n$ 和
$$ y(t + jh) = y(t) + jh \, y'(t) + \int_0^{jh} \big( y'(t + s) - y'(t) \big) \, ds , \qquad y'(t + jh) = y'(t) + r_j , $$
其中积分的大小至多为 $jh \, \omega(kh)$ 和 $\lvert r_j \rvert \le \omega(kh)$。将其代入 @eq:lmm-operator。$y(t)$ 和 $h y'(t)$ 的项分别带有因子 $C_0 = 0$ 和 $C_1 = 0$，剩下的部分至多为 $\sum_j (j \lvert \alpha_j \rvert h + \lvert \beta_j \rvert h) \, \omega(kh)$。最后，$y'$ 在闭区间上连续，因而一致连续，且当 $\delta \to 0$ 时 $\omega(\delta) \to 0$。
:::

第 2 部分只要求 $y \in C^{1}$，只要 $f$ 连续就成立。这是收敛性证明中使用的形式：局部误差为 $o(h)$，所以它们在 $(T - t_0)/h$ 步上的总和趋于 0。

## 一种解错方程的方法

具有 $\rho(1) = 0$ 但 $\rho'(1) \ne \sigma(1)$ 的方法可以收敛，但收敛到错误的函数。取
$$ y_{n + 2} - y_n = h f_{n + 1} , \qquad \rho(\zeta) = \zeta^{2} - 1 , \quad \sigma(\zeta) = \zeta . $$
这里 $\rho'(1) = 2$，且 $\sigma(1) = 1$。除以 2：$y_{n + 2} - y_n = 2h \cdot \frac{1}{2} f_{n + 1}$。这就是方程 $y' = \frac{1}{2} f(t, y)$ 的显式中点法。中点法收敛，所以在 $y' = y$、 $y(0) = 1$ 上，这种方法给出的值接近 $e^{t/2}$，而不是 $e^{t}$。在 @sec:lmm-equivalence 中，我们证明了一般的结论：收敛的方法必须满足 $\rho'(1) = \sigma(1)$。

## 一致还不够

@fig:lmm-opening 的阶数为 3，所以它是一致的，却仍然失效。它的第一个特征多项式 $\rho(\zeta) = (\zeta - 1)(\zeta + 5)$ 有根 1，这符合一致性的要求，还有一个根 $-5$。@fig:lmm-roots 展示了四个两步法的 $\rho$ 的根。其余三个方法都收敛，它们的第二个根位于闭单位圆盘内。

::: figure fig:lmm-roots {fig=c1-lmm-roots width=0.85}
四个一致的两步法的第一个特征多项式 $\rho$ 与单位圆。 (a) AB2，根为 $0$ 和 $1$；(b) BDF2，根为 $\frac{1}{3}$ 和 $1$；(c) Milne-Simpson，根为 $-1$ 和 $1$，都在圆上；(d) @fig:lmm-opening 的方法，根为 $1$ 和 $-5$（带重音符号），远在圆外。
:::

根 1 属于解的一部分：它表示对 $y$ 的近似值。其他根只属于递推关系，称为[寄生根]{.idx}。下一节说明 $\rho$ 的一个根如何成为该方法的解，以及为什么圆外的根是致命的。

::: check chk:lmm-consistency
1. 检验 AB3、BDF2 和 Milne-Simpson 方法是否满足条件 @eq:lmm-consistent。
2. $y_{n + 2} - y_{n + 1} = h (2 f_{n + 1} - f_n)$ 一致吗？它的阶是多少？
3. 求 $\beta_0$，使 $y_{n + 2} - y_n = h (f_{n + 2} + \beta_0 f_n)$ 一致。
:::
