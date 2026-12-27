---
title: 本章小结
---

- 规格指定了通带、阻带、过渡带以及允许的误差（@def:fltr-specification）。
- 理想低通滤波器的抽头为$\frac{\sin \omega_c n}{\pi n}$，它既非因果也非稳定（@prop:fltr-ideal）。因果稳定滤波器在任何频率区间上都不可能是$0$，除非它的所有抽头都为$0$（@thm:fltr-causal-gap）。
- 理想滤波器的截断响应在跃变处有约9%的超调，抽头数是几个都一样（@ex:fltr-gibbs）。
- 对称和反对称抽头使所有频率延迟$\frac M2$。类型I的幅度是$\cos \omega$的多项式。类型II、III和IV分别在$\pi$处，在$0$和$\pi$处，以及在$0$处有强制零点（@prop:fltr-four-types）。
- 窗函数会模糊理想响应（@prop:fltr-window）。凯撒规则用来选择窗函数和长度（@alg:fltr-kaiser）。
- 最小加权均方误差来自线性系统（@prop:fltr-least-squares）。当各处权重相等时，它给出截断的理想滤波器。
- 最小的最大误差恰好在加权误差在$r + 1$个点上交替时达到（@thm:fltr-alternation）。任何交替误差都给出一个下界（@prop:fltr-lower-bound），交换法在网格上找到最佳滤波器（@alg:fltr-exchange）。
- 对于我们的频带和60 dB，三种方法分别需要75、83和67个抽头（@ex:fltr-three-methods）。
- 滤波器将功率谱密度乘以其增益的平方，如@eq:fltr-filtered-density所示。在抽头数给定的情况下，最优去噪滤波器求解方程$\sum_j c_y[k-j]\, h[j] = g[k]$（@thm:fltr-wiener）。当抽头数不限制时，其响应为$\frac{S_x}{S_x + S_w}$（@prop:fltr-wiener-infinite）。
- 最小均方算法对每个样本走一步（@alg:fltr-lms）。抽头的均值在$0 < \mu < \frac{2}{\lambda_{\max}}$时收敛（@prop:fltr-lms-mean），但均方需要更小的步长，如@eq:fltr-lms-square所示。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\omega_p, \omega_s$ | 通带结束与阻带开始 | @sec:fltr-opening |
| $\delta_p, \delta_s$ | 通带和阻带中的最大误差 | @sec:fltr-opening |
| $\omega_c$ | 理想低通滤波器的截止频率 | @sec:fltr-ideal |
| $A(\omega)$ | 线性相位滤波器的幅度，一个实值函数，其大小为增益 | @sec:fltr-linear-phase |
| $W$ | 设计滤波器时误差的权重 | @sec:fltr-least-squares |
| $E$ | 在紧集上的最小最大误差 | @sec:fltr-equiripple |
| $c_x[k]$ | 宽平稳序列的自协方差 $x$ | @sec:fltr-wiener |
| $S_x(\omega)$ | 宽平稳序列的功率谱密度 $x$ | @sec:fltr-wiener |
| $h_n$ | 样本$n$之前学习滤波器的抽头 | @sec:fltr-lms |
