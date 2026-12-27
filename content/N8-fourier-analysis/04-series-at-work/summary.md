---
title: 本章小结
---

- Wirtinger 不等式：设函数在$\mathbb{T}$上连续且分段$C^1$，平均值为$0$，则$\lVert f \rVert_2 \le \lVert f' \rVert_2$，等号仅在$a \cos\theta + b \sin\theta$时取到（@thm:fwrk-wirtinger）。若端点为零，即在$[0, \pi]$上，则极值函数是$\sin x$（@prop:fwrk-wirtinger-interval）。
- 设$z$是周期为$2\pi$的闭合曲线，则$\frac{1}{2\pi} \int |z'|^2 = \sum n^2 |c_n|^2$，有向面积为$\pi \sum n |c_n|^2$（@prop:fwrk-area）。若曲线以恒定速度行进，由此得到 Hurwitz 恒等式$L^2 - 4\pi A = 4\pi^2 \sum (n^2 - n) |c_n|^2$，进而得等周不等式$4\pi A \le L^2$，等号仅在圆上取到（@thm:fwrk-isoperimetric）。
- 一个序列在模 $1$ 下是均匀分布的，当且仅当每个区间都获得其应有的分数部分（@def:fwrk-uniform-distribution）。根据韦伊准则，只需检验波形 $e^{2\pi i k x}$（@thm:fwrk-weyl-criterion）即可。无理数 $\alpha$ 的倍数 $n\alpha$ 通过几何级数（@thm:fwrk-equidistribution）经过。韦伊也证明了当多项式 $p$ 的某个系数（除常数项外）是无理数（@prop:fwrk-polynomial-sequences）时，其在模 $p(n)$ 下是均匀分布的。
- 对于$2^n$，首位数字$d$的极限频率为$\log_{10}(1 + \frac1d)$，因此有$30.1$%的幂以$1$开头（@cor:fwrk-benford）。
- 圆上的热方程通过将系数乘以 $e^{-n^2 t}$ (@eq:fwrk-heat-series) 来求解。对于可和系数，解在 $t > 0$ 上是光滑的，连续地取初始值，满足最大原理，并且是唯一的（@thm:fwrk-heat）。
- 解为$H_t * f$，圆上的热核为$H_t = \sum e^{-n^2 t} e^{in\theta}$（@def:fwrk-heat-kernel）。当$t \to 0$时，$(H_t)$是良好核族（@prop:fwrk-heat-kernel-good），所以对每个连续函数$f$都有$H_t * f \to f$。
- de la Vallée Poussin 核$T_N = 2F_{2N+1} - F_N$在$|n| \le N + 1$时精确保留系数（@def:fwrk-vallee-poussin）。在$f$可导的每一点，$(T_N * f)'$的增长至多为$\log N$的量级（@prop:fwrk-vallee-poussin）。由于$T_{b^n - 1}$把 Weierstrass 级数在第$n$项之后截断，所以对整数$b \ge 2$和$ab > 1$满足条件时，Weierstrass 函数在处处没有导数（@thm:fwrk-nowhere）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{A}(z)$ | 闭合曲线$z$的有向面积，即一个周期内$x y' - y x'$的积分的一半 | @sec:fwrk-isoperimetric |
| $H_t$ | 时刻$t$圆上的热核，即对所有$n$求和$e^{-n^2 t} e^{i n \theta}$ | @sec:fwrk-heat-kernel |
| $T_N$ | de la Vallée Poussin 核$2 F_{2N+1} - F_N$ | @sec:fwrk-nowhere |
