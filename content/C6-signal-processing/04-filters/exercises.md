---
title: 练习
---

::: exercise exr:fltr-read {level=1}
看@fig:fltr-specification中的（b）。

1. 读出两带两端的频率$\omega_p$和$\omega_s$，以及误差$\delta_p$和$\delta_s$。求以分贝计的衰减。
2. 数出两个带中误差的极值点个数，包括带的端点。这是某个权重下11个抽头的最佳滤波器吗？
:::

::: exercise exr:fltr-one-two-one {level=1}
求抽头$(1, 2, 1)$的幅值。这个滤波器属于哪种类型？计算$0$、$\frac\pi2$和$\pi$处的增益。该类型是否迫使零点出现在$\pi$处？
:::

::: exercise exr:fltr-sixty-decibels {level=1}
一个滤波器的衰减为60 dB。它把阻带中一个音的幅度缩小多少倍？把它的能量缩小多少倍？衰减为多少时，一个音减弱50倍？
:::

::: exercise exr:fltr-high-pass {level=2}
设$h$为一个线性相位滤波器，具有$M + 1$个抽头，且$g[n] = (-1)^n h[n]$。

1. 证明 $\hat g(\omega) = \hat h(\omega - \pi)$。
2. 设$h$满足低通滤波器的指标@eq:fltr-specification。$g$的各带是什么？
3. 若$h$是I型，$g$是哪种类型？若$h$是II型，又是哪种类型？与@prop:fltr-four-types中强制为零的位置比较。
:::

::: exercise exr:fltr-type-two {level=2}
证明@prop:fltr-four-types的（b）部分。
:::

::: exercise exr:fltr-window {level=2}
证明 @prop:fltr-window。你在何处使用了 $w$ 是有限的这一条件？
:::

::: exercise exr:fltr-kaiser-eighty {level=2}
用凯撒准则计算衰减80 dB、过渡带宽度为$0.05\pi$时的结果。该准则给出多少个抽头？I型需要多少个抽头？在每秒8000个样本的采样率下，I型滤波器的输出延迟是多少？
:::

::: exercise exr:fltr-two-taps {level=2}
信号$x$的协方差为$0.9^{\lvert k \rvert}$，记录为$y = x + w$，其中包含方差为$1$的白噪声。求具有抽头$h[0]$和$h[1]$的维纳滤波器及其误差。将该误差与单抽头最优滤波器的误差进行比较。
:::

::: exercise exr:fltr-predict {level=2}
设$x$和$y$与@exr:fltr-two-taps中相同。

1. 由$x[n], x[n-1], \dots, x[n-L+1]$预测$x[n+2]$，无噪声。求出最佳抽头及误差。
2. 现在只已知$y$。证明：由$y[n], \dots, y[n-L+1]$对$x[n+1]$的最佳预测，等于由同一组数对$x[n]$的最佳估计的$0.9$倍。
3. 设$e$为对$x[n]$的最佳估计的误差。证明预测的误差为$0.19 + 0.81\, e$。对$L = 2$计算它。
:::

::: exercise exr:fltr-two-intervals {level=2}
寻找适用于通带$[0, \frac\pi4]$和$[\frac{3\pi}{4}, \pi]$、且满足$W = 1$条件的三抽头滤波器。给出其误差，并用@thm:fltr-alternation证明它是最优的。将其与切比雪夫理想滤波器进行比较。
:::

::: exercise exr:fltr-least-squares {level=3}
证明@prop:fltr-least-squares。

1. 证明$J(a) = a^{\mathsf T} Q a - 2 b^{\mathsf T} a + \int_0^\pi W D^2\, d\omega$。
2. 证明$a^{\mathsf T} Q a > 0$对$a \ne 0$成立。为什么只在某一点满足$W \ne 0$还不够？
3. 配方，完成证明。
:::

::: exercise exr:fltr-lower-bound {level=3}
证明@prop:fltr-lower-bound。假设一个次数不超过$r - 1$的多项式$q$的最大误差小于$\min_i \lvert e(x_i) \rvert$。计算$q - p$的零点个数。
:::

::: exercise exr:fltr-wiener-infinite {level=3}
证明 @prop:fltr-wiener-infinite。

1. 设 $u = (\delta - h) * x$ 和 $v = h * w$ 与 $h \in \ell^1$。证明 $\mathbb{E}\, \lvert u[n] - v[n] \rvert^2 = c_u[0] + c_v[0]$，并将此数值表示为频率上的积分。
2. 证明 @eq:fltr-complete-square。
3. 用@thm:gelf-wiener证明$\frac{S_x}{S_x + S_w}$是$\ell^1$中序列的变换。完成证明，并说明其唯一性。
:::

::: exercise exr:fltr-step-bound {level=3}
一个两抽头的学习滤波器，其输入的协方差为$0.9^{\lvert k \rvert}$。假设@prop:fltr-lms-mean的条件成立。

1. 求$R$、它的特征值和特征向量，以及步长$\mu$的上界。
2. 如果不知道误差的方向，哪个步长使平均误差减小得最快？要使误差缩小到原来的$\frac{1}{1000}$，需要多少步？
3. 方差为$1$的白噪声，使用最佳步长时，需要多少步？
:::

::: exercise exr:fltr-parks-mcclellan {level=4 source=parksmcclellan1972}
写一份关于Parks和McClellan方法的报告。说明该方法如何将滤波器设计转化为逼近问题，以及它如何寻找下一个参考点。将此过程与@alg:fltr-exchange中的第4步和第5步比较。然后为类型II的滤波器编写程序：将期望响应除以$\cos \frac\omega2$，并改变权重。用74个抽头和@ex:fltr-kaiser中的频带进行测试。
:::

::: exercise exr:fltr-lms-square {level=4 source=widrowhoff1960}
我们研究学习滤波器在多步之后，对于输入和噪声的@eq:fltr-lms-square的误差。

1. 证明$\mathbb{E}\, e[n]^2 = \sigma^2 + \mathbb{E}\, \lVert u_n \rVert^2$，并求$0 < \mu < \frac{2}{L+2}$时的极限。当$\mu$很小时，在$\sigma^2$中增加了多大一部分？
2. 现在设输入向量相互独立，其协方差矩阵为一般的正定矩阵$R$。当$\mu$较小时，矩阵$C = \lim \mathbb{E}\, [u_n u_n^{\mathsf T}]$接近于方程$RC + CR = \mu \sigma^2 R$的解。解释原因，求解该方程，并求增加的误差$\operatorname{tr} RC$。
3. 用程序检验结果，先用独立的向量，再用一个信号的连续窗口。
4. 阅读源码，了解机器中的权重是如何调整的，并将其规则与@eq:fltr-lms比较。
:::

::: exercise exr:fltr-exchange-run {level=2 compute=true}
为@alg:fltr-exchange编写程序。设计抽头数分别为 33、63 和 67 的滤波器，通带到$0.45\pi$，阻带从$0.55\pi$开始，权重为$W = 1$。输出衰减、误差的交替极值个数和步数。你注意到每隔一个抽头有什么规律吗？
:::

::: exercise exr:fltr-lean {level=2 lean=true}
滤波器$y[n] = x[n] + a\, y[n-1]$的抽头为$a^n$，用于$n \ge 0$。其在$\omega = 0$处的响应是这些抽头的和。在Lean中陈述并证明：对于一个实数$x$满足$\lvert x \rvert < 1$，级数$\sum_n x^n$收敛，且和为$\frac{1}{1 - x}$。
:::

::: lean exr:fltr-lean
:::

## 谈谈它

- 向朋友解释：为什么没有滤波器能完全去除 100 Hz 以下的所有音调、同时保留 100 Hz 以上的所有音调？衰减为 40 dB 的滤波器能起到什么替代作用？
- 你给一个只学过直线的班级讲解交替定理。用最佳常量和最佳直线在两个区间上说明，为什么交替次数太少的误差可以变得更小。
- 项目：在风扇或电源线旁边录制你的声音。观察频谱，写出技术规格，并设计一个最短的滤波器。聆听处理后的结果。
