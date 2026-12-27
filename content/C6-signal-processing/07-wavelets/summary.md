---
title: 本章小结
---

- 哈尔变换的一步把每一对数变成它们的和与差，再除以$\sqrt2$。它保持能量（@prop:wvlt-haar-step）。只有一个跳跃的记录在每个尺度上至多有一个非零的差值。
- 多分辨率分析是一组递增的空间$V_j$，具有一个尺度函数$\varphi$。其滤波器满足$|m_0(\omega)|^2 + |m_0(\omega + \pi)|^2 = 1$（@prop:wvlt-refinement）。
- 滤波器$g[n] = (-1)^n \overline{h[1 - n]}$产生一个小波$\psi$，所有$\psi_{j, k}$是$L^2(\mathbb{R})$（@thm:wvlt-mallat-meyer）的正交归一基。
- 降采样滤波器在少于$4LN$次运算内计算出$N$个样本的所有系数，并通过上采样将其还原（@thm:wvlt-fast）。
- 具有和$\sqrt2$的有限共轭镜像滤波器，若$m_0$在$[-\frac\pi2, \frac\pi2]$（@thm:wvlt-cohen）内无零点，则可得到支撑有界的尺度函数，其值由级联计算得出。
- $\psi$至少有$p$个消失矩，当且仅当$m_0$在$\pi$（@prop:wvlt-strang-fix）处有至少$p$阶零点。具有霍尔德阶数$\alpha \le p$的函数的系数至多为$C \, 2^{-j(\alpha + 1/2)}$（@thm:wvlt-decay）。在跳跃处，它们衰减如$2^{-j/2}$。
- 对于$p$个消失矩，一个实滤波器需要$2p$个抽头，而$2p$个足够（@thm:wvlt-daubechies）。
- 除了双抽头的对称实滤波器，其他对称实滤波器都需要两组滤波器（@prop:wvlt-symmetric）。提升法用容易逆转的步骤构建变换，也可以用整数计算（@prop:wvlt-lifting）。
- 在平面上有三种细节类型，分别为水平边、垂直边和倾斜边（@prop:wvlt-two-dimensions）。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f_{j, k}$ | 尺度$j$上的函数$f$，平移了$k$ | @sec:wvlt-mra |
| $\varphi$ | 尺度函数 | @sec:wvlt-mra |
| $\psi$ | 小波 | @sec:wvlt-basis |
| $V_j$ | 尺度$j$的空间 | @sec:wvlt-mra |
| $W_j$ | $V_j$与$V_{j+1}$之间的细节 | @sec:wvlt-basis |
| $P_j$ | 在$V_j$上的正交投影 | @sec:wvlt-mra |
| $h$ | 尺度函数的低通滤波器 | @sec:wvlt-mra |
| $g$ | 小波的高通滤波器 | @sec:wvlt-basis |
| $m_0$, $m_1$ | $h$和$g$的变换，除以根号 2 | @sec:wvlt-basis |
| $a_j[k]$ | 尺度$j$上的平均值 | @sec:wvlt-fast |
| $d_j[k]$ | 尺度$j$上的细节 | @sec:wvlt-fast |
| $\Phi$ | 无穷乘积，尺度函数的变换 | @sec:wvlt-cascade |
| $B_p$ | 具有$p$个消失矩的最简多项式 | @sec:wvlt-daubechies |
| $\tilde h$ | 双正交滤波器对中用于分析的低通滤波器 | @sec:wvlt-lifting |
| $\tilde\psi$ | 双正交滤波器对中用于分析的小波 | @sec:wvlt-lifting |
