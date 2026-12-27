---
title: 幂级数
---

当$|x| < 1$时，几何级数给出$1 + x + x^2 + \cdots = \frac{1}{1 - x}$；当$|x| \ge 1$时它发散。这很自然，因为$1/(1 - x)$在$x = 1$处没有定义。现在把$x$换成$-x^2$：
$$ 1 - x^2 + x^4 - x^6 + \cdots = \frac{1}{1 + x^2} \qquad\text{for } |x| < 1 . $$
函数$1/(1 + x^2)$在整个$\mathbb{R}$上有定义且光滑，但级数以同样的方式在$|x| = 1$处停止。@fig:ps-opening同时展示了这两种情况。为什么第二个级数会在函数没有任何问题的地方停止？

::: figure fig:ps-opening {fig=n1-geometric-partial-sums width=1}
两个几何级数的部分和。(a) $1/(1 - x)$以及$\sum x^n$的部分和$s_2$、$s_5$和$s_{10}$。它们在$(-1, 1)$内与该函数一致，而函数在$x = 1$处无界增长。(b) $1/(1 + x^2)$以及$\sum (-1)^n x^{2n}$的4次、10次和20次部分和。它们在$|x| = 1$处与函数分离，尽管函数在那里没有任何问题。
:::

幂级数$\sum c_n x^n$是无限次的多项式。本章说明：幂级数在关于0对称的区间上收敛，收敛半径由系数决定。在区间内，级数的行为像多项式：它在更小的区间上一致收敛，且可以逐项求导和积分。由此得到$\ln(1 + x)$和$\arctan x$的级数、二项式级数、端点处的阿贝尔定理，以及$\pi$的1000位数字。附注用复数回答了@fig:ps-opening的问题。

## 目标

学完本章后，你可以：

- 求幂级数的收敛半径，并检验两个端点；
- 在其区间内逐项求导和积分幂级数；
- 求函数的泰勒级数，并证明其收敛于该函数。
- 用二项式级数计算根。
- 用阿贝尔定理求级数在端点处的和。
- 相乘幂级数，并用已证明的误差界计算$\pi$。

## 先决条件

第四章需要级数及其判别法（@def:series-converges、@prop:ser-geometric、@thm:comparison-test、@thm:ratio-test、@thm:alternating-series-test、@def:absolute-convergence）以及柯西乘积（@thm:cauchy-product）。第二、三章需要$\sqrt[n]{n} \to 1$（@prop:seq-nth-root-n）以及上极限（@def:limsup、@prop:limsup-characterization）。第七至十一章需要导数（@def:derivative、@thm:derivative-rules、@thm:chain-rule、@def:higher-derivative、@def:class-ck、@prop:zero-derivative-constant）、泰勒定理（@thm:taylor-lagrange）和基本定理（@thm:ftc-second）。第十四章需要一致收敛及其定理（@def:uniform-convergence、@thm:weierstrass-m-test、@thm:uniform-limit-continuous、@thm:uniform-limit-integral、@thm:uniform-limit-derivative）。函数$\exp$、$\ln$、$\sin$、$\cos$和$\arctan$只出现在例题和习题中。第十六章定义了这些函数，本章的任何定理都不依赖于它们。
