---
title: 练习
---

::: exercise exr:ztrf-taps {level=1}
求抽头$(1, 2, 1)$的z变换及其零点。该滤波器滤除哪个频率？
:::

::: exercise exr:ztrf-growing {level=1}
求$n \ge 0$时$x[n] = 2^n$的z变换和收敛域，以及$n < 0$时$x[n] = 0$的z变换和收敛域。$x$是否有变换$\hat x$？
:::

::: exercise exr:ztrf-is-it-stable {level=1}
$y[n] = 1.5\, y[n-1] - 0.5\, y[n-2] + x[n]$是否稳定？若存在，请找出一个有界输入对应无界输出的例子。
:::

::: exercise exr:ztrf-shift {level=2}
证明 @prop:ztrf-rules[(a)]。
:::

::: exercise exr:ztrf-polynomial-factor {level=2}
找出针对$n \ge 0$的递推关系，其脉冲响应为$h[n] = n^2\, 2^{-n}$。使用@prop:ztrf-rules[(c)]两次。
:::

::: exercise exr:ztrf-triangle {level=2}
利用@alg:ztrf-schur-cohn证明：当$a_1$、$a_2$为实数时，$y[n] = a_1 y[n-1] + a_2 y[n-2] + x[n]$稳定当且仅当$|a_2| < 1$且$|a_1| < 1 - a_2$。
:::

::: exercise exr:ztrf-all-pass {level=2}
证明@prop:ztrf-all-pass。对于(b)，计算$|z^{-1} - \bar p|^2 - |1 - p z^{-1}|^2$。对于(c)，用$u = 1 - p e^{-i\omega}$写出$H_p(e^{i\omega}) = e^{-i\omega}\, \bar u / u$。
:::

::: exercise exr:ztrf-notch-60 {level=2}
对于每秒8000个样本的情况，写出$r = 0.99$时60 Hz陷波器的递推关系。它在50 Hz处的增益是多少？当$r = 0.99$和$r = 0.995$时，$r^n$降到$1$%分别需要多少个样本？
:::

::: exercise exr:ztrf-causal-or-stable {level=2}
求因果信号以及具有变换 $\frac{1}{(1 - 0.5/z)(1 - 2/z)}$ 的信号 $\ell^1$。是否存在一个同时具有这两个性质的信号？
:::

::: exercise exr:ztrf-three-factors {level=2}
找出所有具有三个抽头且平方增益为$33 + 40\cos\omega + 8\cos 2\omega$的实数滤波器。其中哪一个具有最小相位？
:::

::: exercise exr:ztrf-energy {level=3}
证明@eq:ztrf-energy-step，即@prop:ztrf-energy-delay中一对零点的情形。用$F$的抽头$f_n$和$f_{n-1}$写出$h_n$和$\tilde h_n$。
:::

::: exercise exr:ztrf-bilinear {level=3}
证明 @prop:ztrf-bilinear。
:::

::: exercise exr:ztrf-butterworth {level=3}
证明@prop:ztrf-butterworth。首先证明对所有$s \in \mathbb{C}$成立$Q(s)\, Q(-s) = 1 + \big( \frac{s}{i\Omega_c} \big)^{2N}$。
:::

::: exercise exr:ztrf-sensitivity {level=3}
证明@prop:ztrf-sensitivity。用儒歇定理统计靠近$p$的根。然后写出$P(z) = (z - p)\, S(z)$，并比较它在$p$和$\tilde p$处的值。
:::

::: exercise exr:ztrf-schur-algorithm {level=4 source=schur1917b}
设$f$在单位圆盘内全纯，且$|f| \le 1$在单位圆盘内成立，设$\gamma_0 = f(0)$满足$|\gamma_0| < 1$。定义$f_1(z) = \dfrac{f(z) - \gamma_0}{z\, (1 - \bar\gamma_0 f(z))}$。

1. 证明$|f_1| \le 1$在圆盘内。因此可以重复此步骤，得到数值$\gamma_0, \gamma_1, \dots$
2. 取$f = P/P^*$为一个首一$P$，其所有根均在开单位圆盘内。证明$f_1 = Q/Q^*$具有$Q$的@eq:ztrf-schur-step。
3. 查阅原始资料，看对哪些$f$，该过程会终止；并写一份报告，说明这些数$\gamma_n$反映了$f$的什么性质。
:::

::: exercise exr:ztrf-fejer-bound {level=4 source=fejer1916}
设 $1 + \lambda_1 \cos t + \dots + \lambda_n \cos nt \ge 0$ 对所有 $t$ 成立。费耶尔证明了 $|\lambda_1| \le 2\cos\frac{\pi}{n+2}$。

1. 直接证明$n = 1$。
2. 用@thm:ztrf-fejer-riesz把$\lambda_1$写成各因子的抽头形式。然后证明这个界，并对$n = 2$找出一个取等号的和。
3. 撰写一份报告，介绍论文中按这种方式得到的其他界。
:::

::: exercise exr:ztrf-rounding-run {level=2 compute=true}
将第5.8节中8阶滤波器的递推系数分别四舍五入到$3$、$4$、$5$和$6$位小数，直接形式和分段形式都做。打印每种情况下极点的最大模。
:::

::: exercise exr:ztrf-lean {level=2 lean=true}
在Lean中证明：$5 + 4\cos x = |2 + e^{ix}|^2$对实数$x$成立。使用`Complex.sq_norm`和`Complex.normSq_apply`。
:::

::: lean exr:ztrf-lean
:::

## 谈谈它

- 朋友说：“滤波器在$2$处有一个极点，但零点在$2$处将其抵消了，所以是安全的。” 你如何回答？
- 用自己的话讲解，为什么同一个公式可以属于两个信号。
- 项目：用程序去除所录拍手声中的回声，并画出两个图像。
