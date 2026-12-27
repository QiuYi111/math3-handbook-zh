---
title: 本章小结
---

- 变换将$P(\partial)u = f$转化为对符号$P(2\pi i\xi)$的除法。符号的实零点及增长解是障碍（@sec:pfs-opening）。
- $t > 0$的热核，以及$0$的$t \le 0$，是$\partial_t - \Delta$（@prop:pfs-heat）的前向基本解。它是唯一的 tempered 前向基本解，但不是唯一的前向基本解。
- 对于$n = 1, 2, 3$，波核分别是恒定密度、边缘无尽的密度和球面。它们有同一个变换（@thm:pfs-wave）。$W$是$\Box$（@prop:pfs-forward）的唯一前向基本解。
- 对于$n \ge 3$，热核在所有时间上的积分是$\Phi$，具有$-\Delta\Phi = \delta$（@prop:pfs-laplace）。
- $\frac{e^{ik|x|}}{4\pi|x|}$是$-\Delta - k^2$在$\mathbb{R}^3$上的一个基本解。Sommerfeld条件恰好选出辐射解（@prop:pfs-helmholtz）。
- 每一个$P(\partial)$与$P \ne 0$都有一个基本解，由显式公式（@thm:pfs-malgrange）给出。
- $P(\partial)$是亚椭圆的，当且仅当它有一个基本解，在$0$之外光滑（@thm:pfs-hypoelliptic）。拉普拉斯算子和热算子都是亚椭圆的，而波动算子不是。
- 波峰以$\frac{\omega}{|k|}$运动，波包以$\nabla\omega$（@def:pfs-dispersion）运动。对克莱因-戈登方程而言，前者大于$1$，后者小于$1$（@prop:pfs-klein-gordon）。
- 周期求解器在时间上是精确的；对于整条直线上的数据，误差是由周期造成的（@alg:pfs-spectral）。

## 记号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $P(\partial)$ | 常数系数多项式$P$的微分算子 | @sec:pfs-opening |
| $\Box$ | 速度为1的波动算子，$t$中的二阶导数减去$x$中的拉普拉斯算子 | @sec:pfs-wave |
| $S_t(\xi)$ | $\sin(2\pi t \lvert \xi \rvert)/(2\pi \lvert \xi \rvert)$，波核的变换 | @sec:pfs-wave |
| $W_t$ | 在时间 $t$处的波核，是定义在 $\mathbb{R}^n$ 上的一个正测度 | @sec:pfs-wave |
| $W$ | 波算子的前向基本解 | @sec:pfs-wave |
| $E_k$ | 霍尔姆霍兹方程的点源解 $e^{ik \lvert x \rvert}/(4\pi \lvert x \rvert)$ | @sec:pfs-helmholtz |
| $P_m$ | 次数为 $m$ 的项，取自次数为 $m$ 的多项式 $P$ | @sec:pfs-malgrange |
| $\omega(k)$ | 平面波的波矢为$k$时的频率 | @sec:pfs-dispersion |
