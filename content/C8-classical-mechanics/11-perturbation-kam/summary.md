---
title: 本章小结
---

- 在可积系统附近，角度变量变化迅速，而作用量变化缓慢：$\varphi' = \nu(I) + O(\varepsilon)$和$I' = O(\varepsilon)$（@eq:kam-equations）。关于$\varepsilon$的幂级数，在固定频率下会出现随$t$增长的长期项。
- 平均法用快振荡的平均值替代其快速振荡。对于一个快角，误差最多为$C\varepsilon$，直到时间$T/\varepsilon$（@thm:kam-averaging）。对于多个角度，这仅是一种原则，且在共振时失效（@def:kam-averaging-principle，@ex:kam-averaging-fails）。
- 一个具有快速振动支点的单摆，在平均势能 $V$中运动。竖直位置是 $V$的极小值，当且仅当 $d^2\Omega^2 > 2g\ell$（@prop:kam-kapitza）。
- 若参数变化缓慢，则作用量是绝热不变量（@def:kam-adiabatic-invariant，@prop:kam-adiabatic）。能量则不是。
- 要消去$\varepsilon H_1$，需解齐次方程，其中包含小除数$\langle z, \nu\rangle$（@prop:kam-homological）。
- 小除数总是存在的（@prop:kam-dirichlet），但对于几乎所有的$\nu$，丢番图条件会控制这些小除数（@def:kam-diophantine，@prop:kam-diophantine-measure）。
- 林德斯特特级数在每一阶修正频率（@def:kam-lindstedt-series，@alg:kam-lindstedt）。杜芬振子有$\nu \approx 1 + \frac38\varepsilon A^2$（@prop:kam-lindstedt-duffing）。
- 若$H_0$是非退化的，则对于小的$\varepsilon$，具有丢番图频率的环面得以保留，其余部分的测度很小（@def:kam-nondegenerate，@thm:kam-kam）。退化开普勒问题需要更多内容。
- 受踢转子是一个保持面积的映射（@def:kam-kicked-rotor，@prop:kam-section-area）。它的不变圆是“墙”，且在小$K$（@thm:kam-twist）时存在。
- 靠近共振时，该系统是一个宽度为 $4\sqrt{\varepsilon\lvert c/a\rvert}$（@prop:kam-resonance-pendulum）的单摆。当这些层重叠时，可能出现大尺度混沌。
- 对于$n = 2$，环面将能量面分割。对于$n \ge 3$，它们不进行分割，且可能发生阿诺德扩散。

## 符号表

| 符号 | 意义 | 章节 |
| --- | --- | --- |
| $H_0$, $H_1$ | 哈密顿函数的可积部分，以及扰动 | @sec:kam-opening |
| $\varepsilon$ | 小参数 | @sec:kam-opening |
| $\bar f$, $\bar g$ | 函数对时间的平均，以及对环面的平均 | @sec:kam-averaging |
| $V$ | 振动摆的几何平均势能 | @sec:kam-averaging |
| $S$, $h_z$ | 同调方程的解，以及一个傅里叶系数 | @sec:kam-small-divisors |
| $\lvert z\rvert$ | 整数向量分量的最大$\lvert z_j\rvert$ | @sec:kam-small-divisors |
| $\gamma$, $\tau$ | 丢番图条件的常数 | @sec:kam-small-divisors |
| $\nu_*$, $I_*$ | 环面的频率向量及其作用量 | @sec:kam-theorem |
| $K$ | 转子的踢的强度 | @sec:kam-standard-map |
| $\psi$, $J$ | 共振处的慢角及其动量 | @sec:kam-resonances |
