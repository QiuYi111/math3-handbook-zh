---
title: 练习
---

::: exercise exr:ecff-x3-plus-1-f7 {level=1}
列出$\mathbb{F}_7$中的立方，以计算$y^2 = x^3 + 1$在$\mathbb{F}_7$上的点数。求$a_7$。
:::

::: exercise exr:ecff-a5 {level=1}
列出$y^2 = x^3 + x + 1$在$\mathbb{F}_5$上的点，并求出$a_5$。用@eq:ecff-legendre-count检验答案。
:::

::: exercise exr:ecff-x3-minus-x-f7 {level=1}
列出$y^2 = x^3 - x$在$\mathbb{F}_7$上的8个点。曲线在$\mathbb{F}_7$上是否为超奇异？
:::

::: exercise exr:ecff-lean-nine {level=1 lean=true}
在 Lean 中，用`decide`证明满足$y^2 = x^3 + x + 1$的$(x, y) \in \mathbb{Z}/5 \times \mathbb{Z}/5$共有 8 个。加上$O$后，该曲线在$\mathbb{F}_5$上有 9 个点。
:::

::: exercise exr:ecff-no-twenty {level=1}
证明：定义在$\mathbb{F}_{11}$上的椭圆曲线没有 20 个点。哈塞界允许哪些点数？
:::

::: exercise exr:ecff-char-two {level=1}
曲线$y^2 + y = x^3$的判别式为$-27$，因此它是定义在$\mathbb{F}_2$上的椭圆曲线。计算它在$\mathbb{F}_2$上的点数，判断它是否超奇异，并用@thm:ecff-extension-count求$\#E(\mathbb{F}_4)$。
:::

::: exercise exr:ecff-group-x3-plus-2 {level=2}
在$\mathbb{F}_7$上取曲线$y^2 = x^3 + 2$，设$P = (0, 3)$。(a) 用切线公式计算$2P$，并由此得到$3P = O$。(b) 证明$Q = (3, 1)$也满足$3Q = O$，且$Q$不是$P$的倍数。(c) 不计算其他点的阶，由此推出$E(\mathbb{F}_7) \cong \mathbb{Z}/3 \times \mathbb{Z}/3$。
:::

::: exercise exr:ecff-extension-2x-plus-1 {level=2}
曲线$y^2 = x^3 + 2x + 1$在$\mathbb{F}_5$上有 7 个点。求它的迹、根$\alpha$和$\bar{\alpha}$，以及$\#E(\mathbb{F}_{25})$和$\#E(\mathbb{F}_{125})$。
:::

::: exercise exr:ecff-order-0-1 {level=2}
在$\mathbb{F}_{101}$上的$y^2 = x^3 + x + 1$上，对$P = (0, 1)$运行@alg:ecff-order。你可以使用$2P = (76, 62)$、$3P = (72, 5)$、$7P = (28, 8)$、$21P = O$和$82P = -2P$。给出第 5 步后的$M$、第 7 步的检验结果，以及$P$的阶。
:::

::: exercise exr:ecff-all-f5 {level=2}
对全部 25 组$(a, b)$，计算$y^2 = x^3 + ax + b$在$\mathbb{F}_5$上的点数。哪些组不是椭圆曲线？出现了哪些点数？哈塞界允许的每个点数是否都出现，如@thm:ecff-deuring所预测？
:::

::: exercise exr:ecff-37a-compute {level=2 compute=true}
对除 37 以外的每个素数$p < 10^5$，在$y^2 + y = x^3 - x$上从`examples/T4/ecfp`运行`Traces`。在每个素数$p$处检验$|a_p| \le 2\sqrt{p}$。给出$a_p/(2\sqrt{p})$的最大值和最小值、$p$中满足$a_p = 0$的素数个数，以及在$[-1, 1]$上把$0.2$等分为十个区间时的频数。将这些频数与@fig:ecff-sato-tate的半圆作比较。
:::

::: exercise exr:ecff-degree-form {level=3}
设$E$是定义在$\mathbb{F}_q$上的椭圆曲线，迹为$a$。(a) 证明：对所有整数$r$和$s$，有$\deg(r\varphi - s) = qr^2 - ars + s^2$。(b) 由此证明：对所有实数$x$和$y$，有$qx^2 - axy + y^2 \ge 0$。(c) 不用@eq:ecff-cauchy-schwarz，由 (b) 推出哈塞界。
:::

::: exercise exr:ecff-families {level=3}
(a) 设$p \equiv 3 \pmod 4$，$A \in \mathbb{F}_p$，且$A \ne 0$。证明$y^2 = x^3 + Ax$在$\mathbb{F}_p$上有$p + 1$个点。(b) 设$p \equiv 2 \pmod 3$，$p \ge 5$，且$B \in \mathbb{F}_p$，$B \ne 0$。证明$y^2 = x^3 + B$在$\mathbb{F}_p$上有$p + 1$个点。
:::

::: exercise exr:ecff-fp2-torsion {level=3}
设$p \equiv 3 \pmod 4$，取$E : y^2 = x^3 - x$定义在$\mathbb{F}_p$上。证明$\varphi^2 = -p$，证明$E(\mathbb{F}_{p^2}) = E[p + 1]$，并证明$E(\mathbb{F}_{p^2}) \cong \mathbb{Z}/(p + 1) \times \mathbb{Z}/(p + 1)$。对$p = 7$检验这个计数。
:::

::: exercise exr:ecff-fp-structure {level=3}
设$p \equiv 3 \pmod 4$，取$E : y^2 = x^3 - x$定义在$\mathbb{F}_p$上。证明$E(\mathbb{F}_p) \cong \mathbb{Z}/2 \times \mathbb{Z}/\tfrac{p + 1}{2}$。利用@thm:ecff-structure和阶为 2 的点。
:::

::: exercise exr:ecff-supersingular-counts {level=3}
设$p \ge 5$，并设$E$是定义在$\mathbb{F}_p$上的超奇异曲线。求当$n$为奇数和$n$为偶数时$\#E(\mathbb{F}_{p^n})$的值。证明$E(\mathbb{F}_{p^n})$在$\mathbb{F}_{p^n}$上满足哈塞界，且恰在$n$为偶数时取等号。
:::

::: exercise exr:ecff-hasse1936 {level=4 source=hasse1936}
Hasse 曾把他的定理表述为ζ函数的黎曼假设[@hasse1936]。本题说明，对所有扩张都成立的弱界可推出完整的界。设$E$是定义在$\mathbb{F}_q$上的椭圆曲线，迹为$a$，$\alpha$、$\beta$是$T^2 - aT + q$的根，不使用哈塞界。假设存在常数$C$，使$|\#E(\mathbb{F}_{q^n}) - q^n - 1| \le Cq^{n/2}$对所有$n \ge 1$成立。(a) 证明级数$\sum_{n \ge 1} (\alpha^n + \beta^n) T^n$在复数$|T| < q^{-1/2}$处收敛。(b) 证明它在该处等于$\alpha T/(1 - \alpha T) + \beta T/(1 - \beta T)$，并由此推出$|\alpha|, |\beta| \le \sqrt{q}$。(c) 由此推出$|\alpha| = |\beta| = \sqrt{q}$和$a^2 \le 4q$。
:::

::: exercise exr:ecff-deuring1941 {level=4 source=deuring1941}
Deuring 的论文[@deuring1941]详细研究了超奇异曲线。本练习给出一个判定它们的方法，不需要计数。设$p \ge 5$，$E : y^2 = f(x)$，其中$f = x^3 + ax + b$在$\mathbb{F}_p$上，并设$c$是$f^{(p-1)/2}$中$x^{p-1}$的系数。(a) 证明：当$k \ge 1$且$(p - 1) \mid k$时，$\sum_{x \in \mathbb{F}_p} x^k$为$-1$；对其余的$k \ge 1$，它为 0。(b) 证明$a_p \equiv c \pmod p$，因此$E$是超奇异的，当且仅当$c = 0$。(c) 利用 (b) 再次证明@prop:ecff-x3-minus-x，并求出$y^2 = x^3 - x$的$a_{13}$模 13 的值。
:::
