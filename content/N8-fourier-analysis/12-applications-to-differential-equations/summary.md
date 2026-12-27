---
title: 本章小结
---

- $x$中的变换把常系数方程化为对每个频率$t$的一个常微分方程。用回到过去的解来检验，可以证明唯一性（@lem:fpde-product）。
- 对每个$f \in \mathcal{S}'(\mathbb{R}^n)$，$K_t * f$解热方程；它在适合$f$的意义下趋于$f$，但在$L^\infty$范数下不趋于它（@thm:fpde-heat）。它在$t > 0$时是光滑的（@cor:fpde-heat-smoothing），并且在多项式增长解中是唯一的（@prop:fpde-heat-uniqueness）。
- 波动方程有因子$\cos(2\pi t|\xi|)$和$\frac{\sin(2\pi t|\xi|)}{2\pi|\xi|}$（@thm:fpde-wave）。当$n = 1$时，这就是达朗贝尔公式（@prop:fpde-dalembert）。能量是常数（@prop:fpde-wave-energy）。
- $P_y * f$是半平面上唯一的有界调和函数，其有界连续边值为$f$（@thm:fpde-half-plane）。它的共轭的边值为$Hf$（@prop:fpde-conjugate）。
- 缓增增长的傅里叶乘子作用于$\mathcal{S}'$，有界乘子作用于$L^2$（@def:fpde-multiplier）。对于$u - \Delta u = f$，解的导数比$f$多两阶（@thm:fpde-elliptic）。
- 自由薛定谔方程保持每个$H^s$范数（@thm:fpde-schrodinger），而$|u| \le (4\pi|t|)^{-n/2} \lVert f \rVert_1$（@prop:fpde-dispersion）。

## 记号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $K_t$ | 全空间上的热核 | @sec:fpde-heat |
| $C_t$ | 波动方程中位置部分的因子 | @sec:fpde-wave |
| $S_t$ | 波动方程中速度部分的因子 | @sec:fpde-wave |
| $E(t)$ | 波在时间$t$时的能量 | @sec:fpde-wave |
| $P_y$ | 半平面的泊松核 | @sec:fpde-half-plane |
| $\tilde P_y$ | 半平面的共轭核 | @sec:fpde-half-plane |
| $T_m$ | 乘子为$m$的算子 | @sec:fpde-multipliers |
| $h_t$ | 自由薛定谔方程的乘子 | @sec:fpde-schrodinger |
| $g_z$ | 复时间$z$下的热核 | @sec:fpde-schrodinger |
