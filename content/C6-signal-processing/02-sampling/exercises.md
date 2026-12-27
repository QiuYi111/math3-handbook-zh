---
title: 练习
---

::: exercise exr:smpl-five-thousand {level=1}
音调 $\sin(2\pi \cdot 5000\, t)$ 以每秒 $8000$ 个样本的采样率采样。你听到的是哪个音调，符号是什么？用 $n = 0, 1, 2$ 的样本验证你的答案。
:::

::: exercise exr:smpl-eighty-decibels {level=1}
一个均匀量化器要实现至少$80$分贝的信噪比（对于全幅度正弦波），需要多少位？使用该位数时，信噪比变为多少？
:::

::: exercise exr:smpl-every-second {level=1}
设 $w = (\dots, 1, 0, 1, 0, \dots)$，其中对偶数$n$有 $w[n] = 1$，并设 $x \in \ell^1$。

1. 把$(-1)^n$写成$w[n]$的形式，并证明信号$w[n]\, x[n]$的变换是$\frac12 \big( \hat x(\omega) + \hat x(\omega + \pi) \big)$。
2. 设$\hat x(\omega) = 0$对$\frac\pi2 \le |\omega| \le \pi$成立。哪个滤波器能把$w[n]\, x[n]$还原成$x$？
:::

::: exercise exr:smpl-radio-band {level=1}
采用调频的广播电台使用从$88$到$108$兆赫的频段。整个频段的速率如@sec:smpl-irregular所示。频率为$100$兆赫的电台会折叠到哪个频率？
:::

::: exercise exr:smpl-folding {level=2}
证明@prop:smpl-folding。在第2部分中，要小心处理边界$\nu_0 = \frac F2$。
:::

::: exercise exr:smpl-folded-phase {level=2}
设$\nu_0$和$s$是$\nu$和$F$中的元素，如@prop:smpl-folding所述。

1. 证明$\cos(2\pi\nu t + \varphi)$以速率$F$采样得到的样本，就是$\cos(2\pi\nu_0 t + s\varphi)$的样本。由此推出正弦函数相位符号的规则。
2. 以速率$8000$取样$\sin(2\pi \cdot 3000\, t) + \sin(2\pi \cdot 5000\, t)$。你会得到什么？
3. 当$\nu = \frac F2$时，$\cos(2\pi\nu t + \varphi)$的样本能告诉你关于$\varphi$的什么信息？
:::

::: exercise exr:smpl-hold {level=2}
证明 @prop:smpl-hold。

1. 求这样一个函数的变换并求和：它在$[\frac nF, \frac{n+1}{F})$上等于$1$，在其他地方等于$0$。
2. 证明 $Lx(t) = \sum_n x[n]\, \Lambda(Ft - n)$ 成立，其中三角形函数 $\Lambda = \mathbf{1}_{[-1/2, 1/2]} * \mathbf{1}_{[-1/2, 1/2]}$，并求它的变换。
3. 对于两个样本$a = \frac nF$与$b = \frac{n+1}{F}$之间的时刻$t$，选$c$，使$\varphi(s) = f(s) - Lx(s) - c(s - a)(s - b)$在$s = t$处等于$0$。两次应用罗尔定理，推出该界。
:::

::: exercise exr:smpl-lost-sample-three {level=2}
函数$f$限带于$[-\frac16, \frac16]$，并在整数点采样，所以$\lambda = 3$。样本$f(0)$丢失了。

1. 写出$f(0)$的公式。
2. 用$|n| \le 2$中的项和$|n| \le 5$中的项分别检验$f(t) = \operatorname{sinc}(\frac t6)^2$的公式。
:::

::: exercise exr:smpl-downsampling {level=2}
证明@prop:smpl-resampling的第2部分。然后对信号在$n \ge 0$时$x[n] = a^n$、在$n < 0$时$x[n] = 0$（其中$|a| < 1$）检查$M = 2$的公式。
:::

::: exercise exr:smpl-exchange-rates {level=2}
设$L, M \ge 1$。证明：对所有信号$x$，$\downarrow_M \uparrow_L x = \uparrow_L \downarrow_M x$成立，当且仅当$L$和$M$没有大于$1$的公因数。
:::

::: exercise exr:smpl-sigma-delta-state {level=3}
证明 @lem:smpl-sigma-delta-state。

1. 证明$|u[n-1]| \le 1$蕴含$|u[n]| \le 1$。
2. 已知$u[n]$，且$|u[n]| \le 1$。根据$u[n] - x[n]$的符号选取$q[n]$，再求$u[n-1]$。由此得出结论。
3. 逆向构造是否也满足@eq:smpl-sigma-delta中关于$q[n]$的规则？找出不符合的地方。
:::

::: exercise exr:smpl-nyquist-loss {level=3}
设$f$限带于$[-\frac F2, \frac F2]$，以速率$F$采样，所以$\lambda = 1$。

1. 设$E \ne \emptyset$是整数的有限集。证明$n \notin E$的样本对$n \in E$的样本毫无信息。
2. 现在设$f$也可积，且$\sum_n |f(\frac nF)| < \infty$。证明$\sum_n (-1)^n f(\frac nF) = 0$。
3. 用$\operatorname{sinc}(t) + \operatorname{sinc}(t - 1)$证明，即使对于可积的$f$，也无法找到两个丢失的样本。
:::

::: exercise exr:smpl-constant-input {level=3}
设 $x = (m + \theta)\Delta$，其中 $m$ 为整数，$0 \le \theta < 1$。传感器发送 $x$ 至均匀量化器，始终使用相同的 $x$。

1. 不加抖动时，$N$个输出的平均值是多少？在哪些$x$下它等于$x$？
2. 设$D$在$[-\frac\Delta2, \frac\Delta2)$上服从均匀分布。证明$Q(x + D)$的均值为$x$，方差为$\theta(1 - \theta)\Delta^2$，尽管没有减去抖动。
3. 要使它们的平均值的标准差对每个$x$都不超过$\frac{\Delta}{100}$，需要多少个带独立抖动的输出？若减去了抖动，答案是什么？
:::

::: exercise exr:smpl-bad-folding {level=3}
设$\psi$是光滑函数，在$[-\frac12, \frac12]$之外等于$0$，且不是处处等于$0$。对$M \ge 1$，令$f_M$是其变换为$\sum_{k=1}^{M} \psi(\xi - k)$的函数。取速率$F = 1$。

1. 求 $P_1 f_M$ 和 $\lVert f_M - P_1 f_M \rVert$。
2. 按@prop:smpl-prefilter中的记号，求$f_M$的样本和$Sf_M$的范数。
3. 证明 $\lVert f_M - Sf_M \rVert = \sqrt{1 + M}\, \lVert f_M - P_1 f_M \rVert$。
:::

::: exercise exr:smpl-second-order {level=4 source=daubechiesdevore2003}
一个二阶 σ-δ 转换器有两个状态：$u[n] = u[n-1] + x[n] - q[n]$和$v[n] = v[n-1] + u[n]$。

1. 证明 $x[n] - q[n] = v[n] - 2v[n-1] + v[n-2]$。
2. 设对所有$n \in \mathbb{Z}$有$|v[n]| \le K$。设$g_1$如@thm:smpl-sigma-delta所述，二阶连续可微，且$g_1''$可积。证明滤波比特给出$f$，其误差至多为$\frac{K}{\lambda^2} \int |g_1''|$。
3. 比特的选取规则现在必须使$v$保持有界。请在源码中查阅$|x[n]| \le a < 1$时比特是如何选取的，并解释其证明。用程序测试该规则。
:::

::: exercise exr:smpl-landau {level=4 source=landau1967}
写一份关于@sec:smpl-irregular中 Landau 定理的报告。说明单个区间情形的定理陈述，以及两个频带$\pm[a, b]$的情形。然后说明证明思路：证明中计算的是谱落在$T$中、且几乎全部能量集中在一个长时间区间内的函数个数。
:::

::: exercise exr:smpl-sigma-delta-run {level=2 compute=true}
为@alg:smpl-sigma-delta编写一个程序。取@fig:smpl-sigma-delta中的函数$f$、核函数$g_1(s) = 2 \operatorname{sinc}(2s) \operatorname{sinc}(s)$、在$[-30, 30]$上的样本以及初始状态$0$。对$\lambda = 8, 16, 32, 64, 128$，求在$[-4, 4]$上的最大误差，并与$\frac C\lambda$比较。如果$q[n]$是$x[n]$的符号，会怎样？
:::

::: exercise exr:smpl-lean {level=2 lean=true}
Mathlib 中的`Real.sinc x`是$\frac{\sin x}{x}$，在$0$处的值为$1$。用 Lean 陈述并证明：对所有$x$，有$|\operatorname{sinc} x| \le 1$；在$0$处的值为$1$；且对每个整数$n \ne 0$，有`Real.sinc (π * n)`等于$0$。
:::

::: lean exr:smpl-lean
:::

## 讨论

- 一位朋友说：“我以每秒$8000$个样本的速率录制，之后用程序处理掉高频部分。” 解释这样做的问题。
- 舍入是一种误差，噪声也是一种误差，但在舍入之前加入噪声，反而使结果更好。请用$0.4$步的常数输入解释这一点。
- 项目：用手机以已知的每秒帧数拍摄一个旋转的轮子或风扇。列出所有符合的真实转速，并换用另一个帧率再拍一段影片，找出正确的那个。
