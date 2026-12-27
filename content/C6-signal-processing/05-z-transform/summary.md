---
title: 本章小结
---

- z 变换 $X(z) = \sum_n x[n] z^{-n}$ 是环域上的洛朗级数，该环域可能为空。公式和环域共同确定信号，可通过积分或留数计算（@def:ztrf-z-transform、@prop:ztrf-region、@thm:ztrf-inversion）。
- 延迟乘以$z^{-1}$，卷积变为乘积（@prop:ztrf-rules）。
- 零初值递推关系的传递函数为 $H = B/A$。除有限个样本外（@def:ztrf-transfer-function、@thm:ztrf-rational），其脉冲响应是 $n$ 的多项式与极点幂次的乘积之和。
- 化为最简形式时，它稳定的充要条件是所有非零极点位于$|z| < 1$。Schur 和 Cohn 判据通过系数（@thm:ztrf-stability、@thm:ztrf-schur-cohn、@alg:ztrf-schur-cohn）判断这一点。
- 增益是到零点和极点距离的比值。 notch滤波器在圆上具有零点，且极点靠近这些零点。全通滤波器的增益为 $1$ (@prop:ztrf-distances, @def:ztrf-notch, @def:ztrf-all-pass, @prop:ztrf-all-pass)。
- 三角多项式$R \ge 0$是有限滤波器的平方增益。所有零点位于闭合盘内的因子具有最小相位，且最早能量（@thm:ztrf-fejer-riesz，@alg:ztrf-spectral-factor，@def:ztrf-minimum-phase，@prop:ztrf-energy-delay）。
- 巴特沃斯滤波器的极点位于半圆上。映射$s = \frac{z-1}{z+1}$将其转化为相同阶数的稳定递推关系，具有$\Omega = \tan\frac\omega2$（@def:ztrf-butterworth，@prop:ztrf-butterworth，@prop:ztrf-bilinear，@alg:ztrf-bilinear）。
- 四舍五入将简单极点沿误差除以到其他极点距离乘积的方向移动。二阶节段保持这些距离较大（@prop:ztrf-sensitivity，@def:ztrf-sections，@alg:ztrf-sections）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $X(z)$ | 信号 $x$ 的 z 变换 | @sec:ztrf-transform |
| $H(z)$ | 过滤器的传递函数 | @sec:ztrf-difference |
| $A(z)$ | 传递函数的分母 $H$ | @sec:ztrf-difference |
| $B(z)$ | 传递函数的分子 $H$ | @sec:ztrf-difference |
| $P^*(z)$ | 反向多项式 $z^N\, \overline{P(1/\bar z)}$ | @sec:ztrf-stability |
| $\gamma_n$ | 施尔特与科恩的测试数值 | @sec:ztrf-stability |
| $H_p(z)$ | 全通滤波器具有极点 $p$ | @sec:ztrf-geometry |
| $\Omega$ | 连续时间的频率 | @sec:ztrf-bilinear |
| $\Omega_c$ | 连续时间滤波器的边缘 | @sec:ztrf-bilinear |
