---
title: 本章小结
---

- *Adams 方法。* 在上一步区间上，对过去若干步的$f$值构造插值多项式并积分。显式 Adams-Bashforth 方法用$k$步，阶数为$k$；隐式 Adams-Moulton 方法使用相同的过去值，阶数为$k + 1$，误差常数更小（@prop:lmm-adams-coefficients）。预测-校正对每步只需两次求值，并用 Milne 技巧 @eq:lmm-milne估计误差。
- *一般形式。* 线性$k$步法由特征多项式$\rho$和$\sigma$给出（@def:lmm-method，@def:lmm-characteristic）。当常数$C_0, \dots, C_p$为零时（@thm:lmm-order-conditions），其阶数为$p$，误差常数为$C_{p + 1}/\sigma(1)$（@def:lmm-error-constant）。后向差分公式用$y$代替$f$进行插值，阶数为$k$。
- *相容性。* 当$\rho(1) = 0$和$\rho'(1) = \sigma(1)$时，方法相容，即阶数至少为1（@prop:lmm-consistency）。此时局部误差为$o(h)$。
- *零稳定性。* $y' = 0$上的方法是线性差分方程，其解由$n^{l} \zeta^{n}$构成，其中$\zeta$取$\rho$的根（@thm:lmm-difference-equation）。根条件要求所有根位于闭单位圆盘内，且圆周上的根为单根（@def:lmm-root-condition）。该条件成立当且仅当伴随矩阵的幂有界（@lem:lmm-companion-norm）。
- *Dahlquist 等价定理。* 一个方法收敛，当且仅当它相容且零稳定（@thm:lmm-equivalence）。一个阶数为$p$、初值误差为$O(h^{p})$的零稳定方法，其全局误差为$O(h^{p})$（@thm:lmm-order-convergence）。
- *第一障碍。* 零稳定的$k$步法：当$k$为偶数时，阶数至多为$k + 2$；当$k$为奇数时，阶数至多为$k + 1$；若为显式方法（@thm:lmm-first-barrier），则阶数至多为$k$。处于该障碍上的方法（如 Milne-Simpson）是弱不稳定的。BDF$k$仅在$k \le 6$时零稳定（@prop:lmm-bdf-zero-stable）。
- *评注。* 多步法需要初值，改变步长或阶数时需谨慎。当$f$的求值代价高且问题光滑时，多步法才划算。在偏心率小的开普勒问题上，6 阶 PECE 对优于自适应 Runge-Kutta 对；偏心率较大时，自适应对胜出。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\rho(\zeta)$ | 一个线性多步法的第一个特征多项式 | @sec:lmm-general |
| $\sigma(\zeta)$ | 一个线性多步法的第二个特征多项式 | @sec:lmm-general |
| $C_q$ | 线性多步法的第$q$个常数，即局部误差中$h^q y^{(q)}(t)$的系数 | @sec:lmm-general |
| $\tau_{n + k}$ | 线性多步法在第$n$步的局部截断误差 | @sec:lmm-general |
