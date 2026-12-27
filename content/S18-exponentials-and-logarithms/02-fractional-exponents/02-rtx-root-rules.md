---
title: 方根的运算法则
---

取一个边长为$s$、体积为$V = s^3$的立方体。把每条棱加长到原来的两倍。新立方体由8个旧立方体拼成，如@fig:rtx-scale所示，因此它的体积是$8V$。它的棱长为$2s$。所以$\sqrt[3]{8V} = 2\sqrt[3]{V} = \sqrt[3]{8} \cdot \sqrt[3]{V}$。积的立方根等于各因数的立方根的积。本节证明这条法则以及另外三条法则。

::: figure fig:rtx-scale {fig=s18-rtx-scale width=0.85}
(a) 棱长为$s$、体积为$V$的立方体。(b) 棱长为$2s$的立方体由8个这样的立方体拼成，所以它的体积是$8V$，且$\sqrt[3]{8V} = 2\sqrt[3]{V}$。
:::

所有证明都基于同一个思路。要证明数$x$是$\sqrt[n]{a}$，需验证$x^n = a$；若$n$为偶数，还需验证$x \ge 0$。由@prop:rtx-power-order可知，没有其他数能通过这一检验。本节偶次根号下的数都是非负数。

## 积与商

::: proposition prop:rtx-product (积的方根)
设 $n \ge 2$。对于 $a \ge 0$ 和 $b \ge 0$，以及所有实数 $a$ 和 $b$，当 $n$ 为奇数时，

$$\sqrt[n]{ab} = \sqrt[n]{a} \cdot \sqrt[n]{b}.$$
:::

::: proof
设$x = \sqrt[n]{a} \cdot \sqrt[n]{b}$。由S15的法则$(uv)^n = u^n v^n$，得$x^n = \left(\sqrt[n]{a}\right)^n \left(\sqrt[n]{b}\right)^n = ab$。当$n$为偶数时，两个根都是 0 或正数，因此$x \ge 0$。所以$x$是$ab$的$n$次方根。
:::

::: proposition prop:rtx-quotient (商的方根)
在相同条件下，且$b \ne 0$，有$\sqrt[n]{\dfrac{a}{b}} = \dfrac{\sqrt[n]{a}}{\sqrt[n]{b}}$。
:::

::: proof
设$x = \frac{\sqrt[n]{a}}{\sqrt[n]{b}}$。由法则$\left(\frac{u}{v}\right)^n = \frac{u^n}{v^n}$，得$x^n = \frac{a}{b}$；当$n$为偶数时，$x \ge 0$。
:::

这些是S15中关于@prop:surd-product和@prop:surd-quotient的法则，对每个根指数都成立。我们像那里一样用它们，把完全幂从根号中提出。

::: example ex:rtx-simplify
化简 (a) $\sqrt[3]{54}$，(b) $\sqrt[4]{48}$，(c) $\sqrt[3]{-250}$ 和 (d) $\sqrt[3]{16} + \sqrt[3]{54}$。

（a）$54 = 27 \cdot 2$，所以 $\sqrt[3]{54} = \sqrt[3]{27} \cdot \sqrt[3]{2} = 3\sqrt[3]{2}$。

（b）$48 = 16 \cdot 3$，所以 $\sqrt[4]{48} = 2\sqrt[4]{3}$。

（c）$-250 = (-125) \cdot 2$，所以 $\sqrt[3]{-250} = -5\sqrt[3]{2}$。

（d）$\sqrt[3]{16} = 2\sqrt[3]{2}$和$\sqrt[3]{54} = 3\sqrt[3]{2}$。它们是同类根式，具有相同的根指数和相同的被开方数，因此它们的和是$5\sqrt[3]{2}$。
:::

如同S15所述，当根号下的因数都不是除1以外的$n$次幂，且分母中没有根号时，根式已化为最简形式。

::: example ex:rtx-denominator
把$\dfrac{6}{\sqrt[3]{2}}$写成不含根号分母的形式。

我们需要分母的根号内有一个立方数。把分子和分母都乘以$\sqrt[3]{4}$：那么$\sqrt[3]{2} \cdot \sqrt[3]{4} = \sqrt[3]{8} = 2$。所以$\dfrac{6}{\sqrt[3]{2}} = \dfrac{6\sqrt[3]{4}}{2} = 3\sqrt[3]{4}$。只乘以$\sqrt[3]{2}$是不够的，因为$\sqrt[3]{2} \cdot \sqrt[3]{2} = \sqrt[3]{4}$不是整数。
:::

## 根的根与根的幂

81的平方根的平方根是多少？它是$\sqrt{9} = 3$，也等于$\sqrt[4]{81}$。@fig:rtx-root-root用两台串联的机器来表示这件事。

::: figure fig:rtx-root-root {fig=s18-rtx-root-root width=0.85}
两个串联的平方根机器，相当于一个四次方根机器：$81 \to 9 \to 3$和$81 \to 3$。同样，立方根之后再接平方根，相当于六次方根：$64 \to 4 \to 2$。
:::

::: proposition prop:rtx-root-root (根的根)
设$m, n \ge 2$为整数且$a \ge 0$，则$\sqrt[m]{\sqrt[n]{a}} = \sqrt[mn]{a}$。
:::

::: proof
设 $x = \sqrt[m]{\sqrt[n]{a}}$。则 $x \ge 0$，且 $x^{mn} = \left(x^m\right)^n = \left(\sqrt[n]{a}\right)^n = a$。所以 $x$是 $a$的 $mn$次方根。
:::

::: proposition prop:rtx-power-root (根的幂)
设$n \ge 2$为一个整数，$m$为一个整数。设$a \ge 0$；当$m \le 0$时，设$a > 0$。则$\left(\sqrt[n]{a}\right)^m = \sqrt[n]{a^m}$。
:::

::: proof
设 $x = \left(\sqrt[n]{a}\right)^m$。则 $x \ge 0$，且由整数指数的法则 $\left(u^m\right)^n = u^{mn} = \left(u^n\right)^m$，得 $x^n = \left(\left(\sqrt[n]{a}\right)^n\right)^m = a^m$。因此 $x$是 $a^m$的 $n$次方根。
:::

所以$\left(\sqrt[3]{8}\right)^2 = 2^2 = 4$和$\sqrt[3]{8^2} = \sqrt[3]{64} = 4$。第一种方法手算更容易：数还小时先开方。

## 和不能这样拆

::: pitfall pit:rtx-sum ($\sqrt[3]{8 + 27}$等于$\sqrt[3]{8} + \sqrt[3]{27}$吗？)
不对。这些法则只适用于积与商。这里$\sqrt[3]{8} + \sqrt[3]{27} = 2 + 3 = 5$，但$5^3 = 125$，而不是35。事实上$\sqrt[3]{35} \approx 3.27$。@fig:rtx-sum-pitfall说明了这一点：棱长为 5 的立方体，其体积远大于两个小立方体的体积之和。
:::

::: figure fig:rtx-sum-pitfall {fig=s18-rtx-sum-pitfall width=0.9}
(a) 棱长为 2 和 3 的两个立方体，体积为 8 和 27。(b) 体积为$8 + 27 = 35$的一个立方体，其棱长为$\sqrt[3]{35} \approx 3.27$，而不是$2 + 3 = 5$。虚线方框表示棱长 5。
:::

::: check chk:rtx-root-rules
1. 化简$\sqrt[3]{40}$、$\sqrt[4]{162}$和$\sqrt[5]{-64}$。
2. 计算$\sqrt[3]{4} \cdot \sqrt[3]{16}$和$\dfrac{\sqrt[4]{48}}{\sqrt[4]{3}}$。
3. 把$\sqrt{\sqrt[3]{5}}$写成一个根式，并计算$\left(\sqrt[5]{32}\right)^3$。
4. 把$\dfrac{10}{\sqrt[3]{5}}$写成不含根号分母的形式。
:::
