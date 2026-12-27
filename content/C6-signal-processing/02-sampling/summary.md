---
title: 本章小结
---

- 以速率$F$，音调$\nu$和$|\nu - jF|$具有相同的余弦样本。恰好一个这样的频率位于$[0, \frac F2]$（@prop:smpl-folding，@alg:smpl-fold）之中。
- 样本的频谱是$F$乘以$\hat f$的各个副本之和，这些副本沿$F$的倍数移动（@thm:smpl-spectrum）。
- 函数$\sqrt F \operatorname{sinc}(Ft - n)$是$\mathcal{B}_F$的一组完备标准正交系（@thm:smpl-orthonormal）。因此，采样前的理想滤波器给出最佳逼近（@prop:smpl-prefilter）。
- 在$\lambda > 1$倍奈奎斯特速率时，存在快速核，且样本中的小误差保持小（@prop:smpl-fast-kernel）。有限个丢失的样本是线性方程组（@thm:smpl-missing）的解。
- 保持器具有因子$\operatorname{sinc}(\frac \xi F)$，它在$\frac F2$处为$-3.92$dB。内插时取它的平方（@prop:smpl-hold）。
- 用$B$位时，若误差是均匀分布的（@prop:smpl-quantization-snr），则满幅正弦的信噪比为$6.02\, B + 1.76$dB。减去抖动使其变得均匀，并与输入无关（@thm:smpl-dither）。
- sigma-delta 转换器发送比特，并在$[-1, 1]$中保持一个状态（@lem:smpl-sigma-delta-state）。滤波后的比特误差至多为$\frac C\lambda$（@thm:smpl-sigma-delta）。
- 位于频带$\pm[a, b]$中的信号，当$\frac{a}{b - a}$为整数时需要速率$2(b - a)$（@prop:smpl-bandpass）。间隔至多为$\delta < \frac1W$的不均匀样本通过乘数因子$\delta W$的迭代确定$f$（@thm:smpl-irregular）。
- 降采样会添加$M$拉伸的频谱副本，而升采样则压缩频谱（@prop:smpl-resampling）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{B}_F$ | 在$L^2(\mathbb{R})$中且带限于$[-F/2, F/2]$的函数构成的空间 | @sec:smpl-space |
| $P_F$ | 理想滤波器，保留$[-F/2, F/2]$中的频率，去除其他频率 | @sec:smpl-space |
| $Hx$ | 信号$x$的零阶保持，将每个采样值保持至下一个采样点 | @sec:smpl-hold |
| $Lx$ | 将信号样本$x$用直线连接而成的函数 | @sec:smpl-hold |
| $Q(x)$ | 均匀量化器：与$x$最接近的$\Delta$的整数倍 | @sec:smpl-quantization |
| $\downarrow_M x$ | 下采样，保留信号$x$在$M$的倍数处的值 | @sec:smpl-rate |
| $\uparrow_M x$ | 上采样：在信号$x$的每个值之后添入$M - 1$个零 | @sec:smpl-rate |
