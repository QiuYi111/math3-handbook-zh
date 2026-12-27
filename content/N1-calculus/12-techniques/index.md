---
title: 技巧与广义积分
---

第11章给出了求原函数的两个工具：分部积分法和代换法。本章把这些工具用于实践，然后把积分向两个方向推广。首先，我们整理一张原函数表，并证明表中每一项。我们证明每个有理函数都有一个原函数，它由有理函数、对数和反正切构成。然后，我们计算正弦和余弦的幂的积分。

后半部分讨论闭区间上的有界函数。函数$1/x^2$从1到无穷大的下方区域没有右端点，却有有限面积，而函数$1/x$则没有（@fig:tech-improper-tail）。我们把这类广义积分定义为极限，并将其与级数进行比较。这种比较得出积分判别法，由此引出欧拉常数$\gamma = \lim (H_n - \ln n)$，其中$H_n$是第$n$项调和级数。

::: figure fig:tech-improper-tail {fig=n1-improper-tail width=1}
$1/x^2$（深色）和$1/x$（浅色）在$[1, 8]$上的图像。在1到$b = 6$之间，$1/x^2$下方的阴影区域面积为$1 - 1/6 \approx 0.833$，直到$b$为止，所有$b$的面积始终小于1。在1到$b$之间，$1/x$下方的区域面积为$\ln b$，此处为$\ln 6 \approx 1.792$，且会无界增长。
:::

本章以三个经典结果结束。高斯积分 $\int_{-\infty}^{\infty} e^{-x^2} \, dx$ 等于 $\sqrt \pi$，我们仅用一元变量来证明它。伽马函数将阶乘从整数推广到正实数。瓦利斯乘积 $\frac21 \cdot \frac23 \cdot \frac43 \cdot \frac45 \cdots = \frac\pi2$ 和斯蒂尔切斯公式 $n! \approx \sqrt{2\pi n} \, (n/e)^n$ 来自正弦函数幂的积分。

## 目标

学完本章后，你可以：

- 利用不定积分表、分部积分法和换元法计算积分，并证明表中每一项。
- 将有理函数分解为部分分式并进行积分；
- 积分正弦与余弦的幂，并使用代换 $x = \sin \theta$；
- 判断一个反常积分是否收敛，使用定义和比较判别法。
- 使用积分判别法，将$H_n$用$\ln n + \gamma$来估算；
- 证明$\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt \pi$，证明$\Gamma(n + 1) = n!$，以及瓦利斯乘积和斯特林公式。

## 先决条件

你需要使用第11章的第二基本定理（@thm:ftc-second）、分部积分法（@thm:integration-by-parts）和代换法（@thm:substitution），以及线性代换（@cor:ftc-linear-substitution）。从第10章需要积分的性质（@thm:integral-properties）和单调函数的可积性（@thm:monotone-integrable）。从第8章需要中值定理（@thm:mean-value）、其推论（@prop:mvt-lipschitz）以及凸函数（@def:convex-function、@prop:convex-second-derivative）。从第5章需要无穷远处的极限（@def:limit-at-infinity）。从第16章需要指数函数（@def:exp）、自然对数（@def:log）、正弦和余弦函数（@def:sin、@def:cos）、常数$\pi$（@def:pi）及其导数。需要这些内容的例子会明确指出。
