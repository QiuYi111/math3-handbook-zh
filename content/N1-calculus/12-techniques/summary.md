---
title: 本章小结
---

- 反导数表中的每一项都有其依据，即来自第七章或第十六章的求导法则（@prop:tech-table）。线性法则、$g'/g$的法则以及$g^r g'$的法则扩展了该表。同一个积分可以有不同的原函数，它们看起来不同，但只相差一个常数。
- 每个有理函数都等于一个多项式加上若干形如$\frac{A}{(x - a)^k}$和$\frac{Bx + C}{(x^2 + px + q)^k}$的简单分式之和（@thm:partial-fractions）。因此，它有一个由有理函数、$\ln$和$\arctan$构成的原函数（@cor:tech-rational-antiderivative）。当分子的次数不小于分母时，先做除法。
- 半角公式可用来积分$\sin$和$\cos$的幂。代换$x = \sin \theta$消去$\sqrt{1 - x^2}$，而代换$x = \tan \theta$消去$1 + x^2$。要检查平方根的符号。
- 广义积分是$[a, b]$上的积分当$b \to \infty$时，或当端点趋于$f$无界的点时（@def:improper-integral）的极限。有两个广义端点时，要拆分，并分别取两个独立的极限。$\int_1^\infty x^{-p}$在$p > 1$时收敛，$\int_0^1 x^{-p}$在$p < 1$时收敛。
- 对于$0 \le f \le g$，$\int g$的收敛性给出$\int f$的收敛性（@prop:improper-comparison）。绝对收敛推出收敛（@prop:tech-absolute-convergence），但反之不成立。
- 积分判别法：对于$f \ge 0$递减的情形，$\sum f(k)$和$\int_1^\infty f$共同收敛，并且级数的余项介于两个积分之间（@thm:integral-test）。它给出$H_n = \ln n + \gamma + \varepsilon_n$，其中$\varepsilon_n \approx \frac{1}{2n}$，欧拉常数$\gamma \approx 0.5772$（@cor:euler-constant）。
- $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt \pi$（@thm:gaussian-integral）。证明中在积分号下求导（@lem:tech-differentiate-under）。
- 伽马函数 $\Gamma(x) = \int_0^\infty t^{x-1} e^{-t} \, dt$满足 $\Gamma(n + 1) = n!$ 和 $\Gamma(\tfrac12) = \sqrt \pi$（@def:gamma-function，@prop:gamma-factorial）。
- 瓦利斯乘积$\frac21 \cdot \frac23 \cdot \frac43 \cdot \frac45 \cdots = \frac\pi2$来自$\sin^n$的积分（@thm:wallis-product）。斯特林公式$n! \sim \sqrt{2\pi n} \, (n/e)^n$来自$\ln$下方的梯形，其中的常数来自瓦利斯乘积（@thm:stirling）。

## 符号表

| 符号 | 含义 | 节 |
| --- | --- | --- |
| $\int_{a}^{\infty} f$ | $f$在$[a, \infty)$上的广义积分，即$[a, b]$上的积分当$b \to \infty$时的极限 | @sec:tech-improper |
| $\gamma$ | 欧拉常数，即$H_n - \ln n$的极限，约为 0.5772 | @sec:tech-integral-test |
| $\Gamma(x)$ | 伽马函数，即$t^{x - 1} e^{-t}$在$(0, \infty)$上带有$\Gamma(n + 1) = n!$的积分 | @sec:tech-gamma-stirling |
