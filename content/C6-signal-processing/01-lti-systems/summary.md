---
title: 本章小结
---

- 线性时不变系统是作用于信号的线性映射，它与移位$S$可交换（@def:ltis-signal，@def:ltis-lti）。它的脉冲响应是$h = T\delta$（@def:ltis-impulse-response）。
- 当$1 \le p < \infty$时，$\ell^p$上每个有界LTI系统都是与$h$的卷积。在$\ell^\infty$上这一结论不成立：Banach极限给出一个脉冲响应为$0$的系统，并保持常数（@thm:ltis-convolution，@prop:ltis-banach-limit）。
- 与$h \in \ell^1$卷积把$\ell^p$映射到$\ell^p$，并满足$\lVert h * x \rVert_p \le \lVert h \rVert_1 \lVert x \rVert_p$。在$\ell^1$之外，结合律可能失效（@def:ltis-convolution，@prop:ltis-convolution-rules）。有限滤波器和递推滤波器按@alg:ltis-filter（@def:ltis-causal）计算。
- 滤波器稳定当且仅当$h \in \ell^1$；它对有界信号的最大放大为$\lVert h \rVert_1$（@def:ltis-stable，@thm:ltis-stability）。
- 音调是特征向量：$h * e_\omega = \hat h(\omega)\, e_\omega$。$\ell^2$上的有界LTI系统就是把$\hat x$乘以函数$m \in L^\infty$，其范数为$\lVert m \rVert_\infty$。希尔伯特滤波器就是其中之一，且不稳定（@def:ltis-frequency-response，@prop:ltis-eigenvectors，@thm:ltis-multiplier，@prop:ltis-hilbert-filter）。
- 增益是$\lvert \hat h \rvert$，以分贝计为$20 \log_{10} \lvert \hat h \rvert$。群延迟$\tau = -\theta'$是增益为驻值的频率处慢包络的延迟（@def:ltis-group-delay，@prop:ltis-group-delay）。
- 方差为$\sigma^2$的白噪声通过滤波器后，输出方差为$\sigma^2 \lVert h \rVert_2^2$。滤波器$\overline{s[-n]}$给出最优的信噪功率比$\lVert s \rVert_2^2/\sigma^2$，并计算与$s$的相关（@def:ltis-correlation，@prop:ltis-autocorrelation，@def:ltis-white-noise，@thm:ltis-matched-filter，@alg:ltis-matched）。
- 电路$RC\,v' + v = u$的频率响应为$\frac{1}{1 + 2\pi i RC \xi}$。对于在采样之间保持恒定的输入，它恰好是一个递归系统，其递归因子为$e^{-T/RC}$（@prop:ltis-rc，@prop:ltis-rc-sampled）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $x[n]$ | 信号在时间$n \in \mathbb{Z}$的样本 $x$ | @sec:ltis-opening |
| $S$ | 移动，$(Sx)[n] = x[n-1]$ | @sec:ltis-opening |
| $\ell^p$, $\lVert x \rVert_p$ | 信号 $x$ 为 $\lvert x[n] \rvert^p$ 的有限和，其范数 | @sec:ltis-opening |
| $e_\omega$ | 调度 $e_\omega[n] = e^{i\omega n}$ | @sec:ltis-opening |
| $\delta$ | 单位脉冲，$\delta[0] = 1$ 和 $\delta[n] = 0$ 其他情况 | @sec:ltis-impulse |
| $h$ | 系统的冲激响应 | @sec:ltis-impulse |
| $x * h$ | 序列的卷积，$\sum_k x[k]\, h[n-k]$ | @sec:ltis-convolution |
| $\hat x(\omega)$ | 变换 $\sum_n x[n]\, e^{-in\omega}$ | @sec:ltis-frequency |
| $T_m$ | $\ell^2$上的系统，将$\hat x$乘以$m$ | @sec:ltis-frequency |
| $\theta(\omega)$ | 过滤器的相位，$\hat h(\omega)$的角度 | @sec:ltis-delay |
| $\tau(\omega)$ | 过滤器的群延迟（以采样为单位） | @sec:ltis-delay |
| $r_{xy}$, $r_x$ | 交叉相关 $\sum_n x[n+k]\, \overline{y[n]}$, 和自相关 $r_{xx}$ | @sec:ltis-matched |
| $\tilde s$ | 反转信号 $\tilde s[n] = \overline{s[-n]}$ | @sec:ltis-matched |
