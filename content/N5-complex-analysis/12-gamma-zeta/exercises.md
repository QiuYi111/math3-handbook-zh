---
title: 练习
---

::: exercise exr:gz-series-continuation {level=1}
1. 将 $f(z) = \sum_{n \ge 0} z^n$在 $b = -\frac12$处展开，并求出新级数的收敛半径。新圆盘中哪一部分位于 $D(0, 1)$之外？
2. 设$g(z) = \sum_{n \ge 0} (-1)^n z^{2n}$在$D(0, 1)$处。求其关于$b = 1$的级数的半径，以及$g$在单位圆上的奇点。
3. 证明$h(z) = \sum_{n \ge 1} \frac{z^n}{n}$在$D(0, 1)$上与$-\operatorname{Log}(1 - z)$一致，并找出$(h, D(0, 1))$到包含$-2$的圆盘的一种直接延拓。
:::

::: exercise exr:gz-half-integers {level=1}
1. 证明对每个整数 $n \ge 0$都成立 $\Gamma(n + \frac12) = \frac{(2n)!}{4^n \, n!} \sqrt\pi$。
2. 计算 $\Gamma(\frac52)$ 和 $\Gamma(-\frac52)$。
3. 在$z = n + \frac12$处使用倍角公式@thm:gz-duplication，再次验证第1部分。
:::

::: exercise exr:gz-residues {level=1}
1. 求$\Gamma(2z)$的极点及其留数。
2. 对@eq:gz-weierstrass求对数导数，证明$\Gamma'(1) = -\gamma$。
3. 求$\Gamma(z)^2$在$0$处的留数。
:::

::: exercise exr:gz-zeta-four {level=1}
1. 使用@thm:res-series-sum与$f(z) = \frac{1}{z^4}$，以及@eq:laur-cot，证明$\zeta(4) = \frac{\pi^4}{90}$。
2. 对$f(z) = \frac{1}{z^6}$进行相同操作，并将结果与@eq:gz-zeta-even对比以得到$k = 3$。
:::

::: exercise exr:gz-zeta-values {level=1}
使用$B_6 = \frac{1}{42}$和$B_8 = -\frac{1}{30}$。

1. 计算 $\zeta(6)$、$\zeta(-5)$ 和 $\zeta(-6)$。
2. 在$s = 2$处由@eq:gz-asymmetric验证$\zeta(-1) = -\frac{1}{12}$。
3. $\zeta(-2k - 1)$是正数还是负数？从$(-1)^{k + 1} B_{2k} > 0$找出符号。
:::

::: exercise exr:gz-log-paths {level=2}
从元素$\log 1 = 0$开始，沿每条路径延拓$\log z$。给出终点的值。

1. 沿单位圆的上半圆从$1$到$-1$。
2. 沿闭合多边形路径，依次经过$1$到$i$、$-1$、$-i$、$1$，再到$i$。
3. 沿一条顺时针绕$0$两圈、终止于$e$的路径。
4. 从$\sqrt 1 = 1$出发，沿第2部分和第3部分的路径延拓$\sqrt{z} = \exp(\frac12 \log z)$。
:::

::: exercise exr:gz-beta {level=2}
1. 对实数$a, b > 0$证明@prop:gz-beta-gamma。说明变量替换和使用Fubini定理的依据。
2. 将恒等式扩展到$\operatorname{Re} a > 0$、$\operatorname{Re} b > 0$，利用恒等定理。
3. 证明 $\int_0^{\pi/2} \sin^{2a - 1} \theta \cos^{2b - 1} \theta \, d\theta = \frac12 B(a, b)$，并计算 $\int_0^{\pi/2} \sin^4 \theta \, d\theta$。
:::

::: exercise exr:gz-gamma-critical {level=2}
1. 证明 $|\Gamma(\frac12 + it)|^2 = \frac{\pi}{\cosh \pi t}$ 对于实数 $t$ 成立。
2. 证明 $|\Gamma(it)|^2 = \frac{\pi}{t \sinh \pi t}$ 对于实数 $t \ne 0$ 成立。
3. 由此推出，当$|t| \to \infty$时，$|\Gamma(\frac12 + it)| \sim \sqrt{2\pi} \, e^{-\pi |t|/2}$。
:::

::: exercise exr:gz-eta {level=2}
1. 证明 $(2m - 1)^{-s} - (2m)^{-s} = s \int_{2m - 1}^{2m} x^{-s - 1} \, dx$，并推得当项取成对时，级数 @eq:gz-eta在 $\operatorname{Re} s > 0$上局部一致收敛。
2. 证明该级数不配对时也在那里收敛，并且其和是全纯的。
3. 因子$1 - 2^{1 - s}$在$s_k = 1 + \frac{2\pi i k}{\ln 2}$处为零。证明对每个整数$k \ne 0$，交错和在$s_k$处也为零。
:::

::: exercise exr:gz-prime-sums {level=2}
1. 证明 $\prod_{p \le N} (1 - \frac1p)^{-1} \ge \sum_{n \le N} \frac1n > \ln N$。
2. 由此推出，对$N \ge 2$，$\sum_{p \le N} \frac1p \ge \ln \ln N - 1$。对$0 \le x \le \frac12$使用$-\ln(1 - x) \le x + x^2$，并利用$\sum_p \frac{1}{p^2} < 1$。
3. 证明当$\sigma \to 1^+$时，$\sum_p p^{-\sigma} = \ln \frac{1}{\sigma - 1} + O(1)$。
:::

::: exercise exr:gz-hardy-zeros {level=2 compute=true}
使用程序@alg:gz-zeta。

1. 找出@eq:gz-hardy-z的 Hardy 函数 $Z$ 在 $[40, 50]$ 上的符号变化，并用二分法把它们精化。
2. 用$n = 10$、$20$和$30$计算$|\zeta(\frac12 + 14.134725i)|$。误差下降得多快？
3. 比较$n = 30$和$n = 80$时的$\zeta(\frac12 + 40i)$。为什么同一个$n$在$t = 40$处的精度比在$t = 14$处低？
:::

::: exercise exr:gz-lean {level=2 lean=true}
Mathlib 将反射公式表述为 `Complex.Gamma_mul_Gamma_one_sub`：对每一个复数 `s`，都有 `Gamma s * Gamma (1 - s) = π / sin (π * s)`。

1. 用这个引理在 Lean 中证明$\Gamma(\frac12)^2 = \pi$。
2. 由`Real.Gamma_mul_Gamma_one_sub`证明实伽马函数的$\Gamma(\frac14) \Gamma(\frac34) = \pi \sqrt 2$。
3. 这个引理没有假设 $s \notin \mathbb{Z}$。解释为什么它在 Mathlib 中仍然成立，其中$\Gamma(-n) = 0$和$\frac{\pi}{0} = 0$。
:::

::: lean exr:gz-lean
:::

::: exercise exr:gz-monodromy-proof {level=3}
完成@thm:gz-monodromy第一部分的证明。

1. 证明类似证明中的$\varepsilon > 0$存在。利用每一段$\gamma_t([s_j, s_{j+1}])$的紧致性。
2. 证明在$\gamma_t$的$\varepsilon$邻域内的路径经过同一串圆盘，并且沿它的延拓以同一元素结束。
3. 证明集合 $t$（其中在$b$附近有$g_t = g_0$）在$[0, 1]$中既开又闭。
4. 在$\mathbb{C} \setminus \{0\}$上举一个例子，说明去掉$U$单连通的假设后，第2部分不成立。
:::

::: exercise exr:gz-factorial-series {level=3}
设 $f(z) = \sum_{n \ge 1} z^{n!}$。

1. 证明$f$的半径为$1$。
2. 设 $w = e^{2\pi i p/q}$，其中整数$p$和$q \ge 1$。证明当 $r \to 1^-$ 时，$|f(rw)| \to \infty$。
3. 由此推出单位圆是$f$的自然边界。@thm:gz-gap也能得到这一点吗？
:::

::: exercise exr:gz-reflection-product {level=3}
用另一种方法证明@thm:gz-reflection。利用@eq:gz-weierstrass和欧拉乘积$\sin \pi z = \pi z \prod_{k \ge 1} (1 - \frac{z^2}{k^2})$，后者由整函数一章证明。

1. 证明 $\frac{1}{\Gamma(z) \Gamma(-z)} = -z^2 \prod_{k \ge 1} (1 - \frac{z^2}{k^2})$。
2. 推导反射公式，使用$\Gamma(1 - z) = -z \Gamma(-z)$。
3. 在$z = \frac12$处使用第1部分，求出$\frac{\pi}{2}$的沃利斯乘积。
:::

::: exercise exr:gz-no-zeros {level=3}
完成@thm:gz-no-zeros-line的证明。

1. 证明双重和 @eq:gz-log-zeta 的指数等于$\zeta(s)$，其中$\operatorname{Re} s > 1$。
2. 证明恒等式 $3 + 4 \cos \phi + \cos 2\phi = 2(1 + \cos \phi)^2$。
3. 由不等式$1 + \cos \phi \ge 0$用同样的方法可得$|\zeta(\sigma) \zeta(\sigma + it)| \ge 1$。为什么这不能证明该定理？
:::

::: exercise exr:gz-bohr-mollerup {level=4 source=artin1931}
设$f \colon (0, \infty) \to (0, \infty)$满足$f(1) = 1$和$f(x + 1) = x f(x)$，且设$\ln f$为凸函数。

1. 证明$\ln \Gamma$在$(0, \infty)$上为凸函数。对欧拉积分使用赫尔德不等式。
2. 对于$0 < x \le 1$和$n \ge 2$，利用$\ln f$在点$n - 1$、$n$、$n + x$和$n + 1$上的凸性来证明
$$ \frac{(n - 1)^x \, (n - 1)!}{x (x + 1) \cdots (x + n - 1)} \le f(x) \le \frac{n^x \, (n - 1)!}{x (x + 1) \cdots (x + n - 1)} . $$
3. 由@eq:gz-gauss可得$f = \Gamma$在$(0, \infty)$上成立。
:::

::: exercise exr:gz-theta-proof {level=4 source=edwards1974}
本题证明@prop:gz-theta。设$t > 0$。

1. 对实数$a$，沿顶点为$\pm R$和$\pm R + \frac{ia}{t}$的矩形对$e^{-\pi t z^2}$积分。利用@thm:gaussian-integral证明$\int_{-\infty}^{\infty} e^{-\pi t x^2} e^{-2\pi i a x} \, dx = t^{-1/2} e^{-\pi a^2/t}$。
2. 设 $g(x) = \sum_{n \in \mathbb{Z}} e^{-\pi t (x + n)^2}$。证明$g$的周期为$1$，且其傅里叶系数为$\int_0^1 g(x) e^{-2\pi i m x} \, dx = t^{-1/2} e^{-\pi m^2/t}$。
3. 周期函数若具连续导数，则其傅里叶级数收敛于该函数。利用此结论在$x = 0$处，证明@eq:gz-theta-transform。
:::
