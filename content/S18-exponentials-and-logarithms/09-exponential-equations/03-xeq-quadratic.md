---
title: 伪装成二次方程的方程
---

方程$4^x - 6 \cdot 2^x + 8 = 0$有两个不同底数的幂和一个常数。它不能写成$b^s = b^t$，而求和时取对数也没有用。但$4^x = \left(2^2\right)^x = \left(2^x\right)^2$。所以该方程是关于$2^x$这个数的二次方程。

## 代入 $u = b^x$

::: example ex:xeq-four-two
解$4^x - 6 \cdot 2^x + 8 = 0$。

代入$u = 2^x$。然后$4^x = u^2$，方程变为
$$ u^2 - 6u + 8 = 0, \qquad (u - 2)(u - 4) = 0. $$
由零积性质，$u = 2$或$u = 4$。现在回到$x$。由$2^x = 2$得$x = 1$，由$2^x = 4$得$x = 2$。检验：$4 - 12 + 8 = 0$和$16 - 24 + 8 = 0$。@fig:xeq-two-steps显示了这两步。
:::

::: figure fig:xeq-two-steps {fig=s18-xeq-two-steps width=0.95}
@ex:xeq-four-two的两个步骤。(a) 抛物线$y = u^2 - 6u + 8$在$u = 2$和$u = 4$处与$u$轴相交。(b) 曲线$u = 2^x$在$x = 1$和$x = 2$处与直线$u = 2$和$u = 4$相交。
:::

这种方法分两步，第二步很容易忘记。二次方程给出的是$u$的值，而不是$x$的值。$u$的每个值都对应一个新的指数方程$b^x = u$。

::: proposition prop:xeq-substitution (数解的个数)
设$b > 0$，其中$b \ne 1$；设$A \ne 0$、$B$和$C$为数。方程
$$ A \cdot b^{2x} + B \cdot b^x + C = 0 $$
的解是满足$b^x = u$的数$x$，其中$u$是$A u^2 + B u + C = 0$的正根。每个正根恰好给出一个解$x$，而根$u \le 0$不给出解。
:::

::: proof
由于$b^{2x} = \left(b^x\right)^2$，数$x$是方程的解，当且仅当$u = b^x$是$A u^2 + B u + C = 0$的根。$b^x$的值都是正数，所以根$u \le 0$永远不会是$b^x$的形式。对根$u > 0$，由@thm:expf-range可知恰有一个$x$满足$b^x = u$。两个不同的根给出两个不同的数$x$，因为$x \mapsto b^x$是函数。
:::

所以该方程最多有两个解，解的个数等于二次方程正根的个数。同样的思路在 S15 中解双二次方程时用过，用的是$u = x^2$（@def:qf-biquadratic）。当时我们舍去负根$u$，因为平方不会是负的。这里舍去它们，是因为幂$b^x$永远不会是负数或零。

::: example ex:xeq-reject
解$9^x - 3^x - 6 = 0$。

取$u = 3^x$，方程变为$u^2 - u - 6 = (u - 3)(u + 2) = 0$，所以$u = 3$或$u = -2$。根$u = -2$给出$3^x = -2$，无解。根$u = 3$给出$x = 1$。所以唯一的解是$x = 1$。@fig:xeq-reject说明了第二个根为何被舍去。
:::

::: figure fig:xeq-reject {fig=s18-xeq-reject width=0.6}
曲线$u = 3^x$与直线$u = 3$只相交一次，交点在$x = 1$。它不与直线$u = -2$相交，因为$3^x$的每个值都是正数。
:::

::: pitfall pit:xeq-stop-at-u (停在$u$)
本解$4^x - 6 \cdot 2^x + 8 = 0$时写下“解是 2 和 4”。这些是$u = 2^x$的值，不是$x$的值。把$x = 4$代入方程：$256 - 96 + 8 = 168$，而不是 0。最后一定要写出方程$2^x = 2$和$2^x = 4$。
:::

## 隐藏的形式

只要幂可以写成$b^x$和它平方的形式，就能用代换。注意找$b^{2x}$、找$b^{x + k} = b^k \cdot b^x$，以及找$b^{-x} = \frac{1}{b^x}$。

::: example ex:xeq-shifted
解$2^{2x + 1} - 5 \cdot 2^x + 2 = 0$。

由于$2^{2x + 1} = 2 \cdot \left(2^x\right)^2$，作代换$u = 2^x$得$2u^2 - 5u + 2 = (2u - 1)(u - 2) = 0$。所以$u = \frac{1}{2}$或$u = 2$，从而$x = -1$或$x = 1$。
:::

::: example ex:xeq-reciprocal
解$e^x + e^{-x} = 4$。

取$u = e^x$，得$e^{-x} = \frac{1}{u}$。把方程$u + \frac{1}{u} = 4$两边乘以$u > 0$：$u^2 - 4u + 1 = 0$。由求根公式得$u = 2 + \sqrt{3}$或$u = 2 - \sqrt{3}$。两者都是正数，因为$\sqrt{3} < 2$。所以有两个解：$x = \ln\left(2 + \sqrt{3}\right) \approx 1.317$和$x = \ln\left(2 - \sqrt{3}\right) \approx -1.317$。

两个解互为相反数，因为$\left(2 + \sqrt{3}\right)\left(2 - \sqrt{3}\right) = 1$。这并非偶然：把$x$换成$-x$时，左边不变。@fig:xeq-symmetric显示了曲线。
:::

::: figure fig:xeq-symmetric {fig=s18-xeq-symmetric width=0.65}
曲线$y = e^x + e^{-x}$关于$y$轴对称，最低点为$(0, 2)$。直线$y = 4$与它在$x \approx -1.317$和$x \approx 1.317$处相交。
:::

二次方程的判别式能告诉我们更多。对$e^x + e^{-x} = k$得$u^2 - ku + 1 = 0$，判别式为$k^2 - 4$。对$-2 < k < 2$，判别式为负，所以没有实根$u$。对$k \le -2$，有实根，但它们的积为$1$，和为$k$，所以两个根都是负数，而$u = e^x$永远不会是负的。所以$k < 2$无解。这证明了$e^x + e^{-x} \ge 2$对每个$x$都成立，如@fig:xeq-symmetric所示。

::: check chk:xeq-quadratic
1. 解$4^x - 3 \cdot 2^x + 2 = 0$。
2. 解$25^x + 5^x - 2 = 0$。
3. 解$3^x + 3^{2 - x} = 10$。
4. 对于哪些数$k$，方程$4^x - 2^x = k$有且仅有一个解？
:::
