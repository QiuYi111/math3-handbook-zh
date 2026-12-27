---
title: 本章小结
---

- $L^1(\mathbb{R})$中紧支集的函数，其变换是整函数，所以$f$和$\hat f$不可能同时有紧支集，除非$f = 0$（@prop:uncp-compact-support）。
- 海森堡不等式$\lVert f \rVert^2 \le 4\pi \lVert xf \rVert \lVert \xi \hat f \rVert$在$L^2(\mathbb{R})$上成立，且$\Delta(f) \Delta(\hat f) \ge \frac{1}{4\pi}$（@thm:uncp-heisenberg）。只有高斯函数才能取等（@prop:uncp-equality）。
- Hermite 函数是谐振子的特征函数，特征值为$2\pi(2n + 1)$。最低的一个给出海森堡不等式（@prop:uncp-oscillator）。
- 两个高斯界在$ab = 1$时只剩$c \, e^{-\pi a x^2}$，在$ab > 1$时只剩$0$（@thm:uncp-hardy）。证明在扇形中使用了最大值原理（@prop:uncp-phragmen-lindelof）。
- 一个在$L^2(\mathbb{R})$中的函数恰好是带限到$[-M, M]$的，当且仅当它可延拓为一个指数型为$2\pi M$的整函数（@thm:uncp-paley-wiener）。
- 在$\mathbb{Z}/N\mathbb{Z}$上，$f$和$\hat f$的支集大小之积至少为$N$（@thm:uncp-donoho-stark），子群时取等（@prop:uncp-subgroups）。
- 短时傅里叶变换保持能量并确定$f$（@prop:uncp-stft-inversion）。每个原子占据的区域面积至少为$\frac1\pi$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mu(f)$ | 函数在$L^2$中的密度的平均值 | @sec:uncp-heisenberg |
| $\Delta(f)$ | 函数在 $L^2$ 中的展开 | @sec:uncp-heisenberg |
| $C$ | 创造算符 $x - \frac{1}{2\pi} \frac{d}{dx}$ | @sec:uncp-oscillator |
| $D$ | 消灭算符 $x + \frac{1}{2\pi} \frac{d}{dx}$ | @sec:uncp-oscillator |
| $\operatorname{supp} f$ | $f$ 不为零的点 | @sec:uncp-finite |
| $V_g f$ | 具有窗函数$g$的短时傅里叶变换 | @sec:uncp-gabor |
