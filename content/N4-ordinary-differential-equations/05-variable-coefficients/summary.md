---
title: 本章小结
---

- 系数在区间$J$上连续的线性系统$\mathbf{x}' = A(t)\mathbf{x} + \mathbf{b}(t)$，对每个初值，在$J$上恰有一个解，且满足界@eq:lvar-bound（@thm:lvar-global）。在$J$内不会发生爆破。
- 齐次系统的解构成一个$n$维空间；取定一个时刻，在该时刻取值，是从这个解空间到$\mathbb{R}^n$的同构（@thm:lvar-dimension）。一组基就是基本解系。主矩阵解$\Phi(t, s) = X(t) X(s)^{-1}$（@def:lvar-fundamental-matrix，@prop:lvar-principal）把时刻$s$的状态变为时刻$t$的状态。一般地，$\Phi(t, s) \ne \exp \int_s^t A$（@ex:lvar-noncommuting）。
- Wronskian行列式$W = \det X$满足阿贝尔公式$W(t) = W(s) \exp \int_s^t \operatorname{tr} A$（@thm:lvar-abel）。对于$y'' + py' + qy = 0$，公式的形式为$W = C e^{-\int p}$。解的Wronskian行列式要么从不为零，要么恒为零（@prop:lvar-wronskian-zero）。
- 常数变易法给出受迫系统的解$\mathbf{x}_p(t) = \int_{t_0}^t \Phi(t, s) \mathbf{b}(s) \, ds$（@thm:lvar-variation）。对于二阶方程，这是以$G(t, s)$为核的积分，见@eq:lvar-green。
- 若有一个无零点的解，降阶法可给出第二个解（@prop:lvar-reduction）。欧拉方程$t^2 y'' + a t y' + b y = 0$的解为$t^r$，其中指数是$r(r - 1) + ar + b = 0$的根；当根为重根时出现$\ln t$，当根为复根时出现$\cos(\beta \ln t)$和$\sin(\beta \ln t)$（@prop:lvar-euler-cauchy）。
- 若矩阵的周期为$T$，单值矩阵$M = \Phi(T, 0)$将每个解推进一个周期（@def:lvar-monodromy）。每个可逆矩阵都有复对数（@lem:lvar-log），Floquet定理把基本解矩阵写成$\Phi(t) = P(t) e^{tB}$的形式，其中$P$的周期为$T$（@thm:lvar-floquet）。
- $M$的特征值称为Floquet乘子，它们的乘积为$\exp \int_0^T \operatorname{tr} A$（@def:lvar-floquet-multiplier）。它们像常系数矩阵$e^{TA}$的特征值那样决定稳定性（@prop:lvar-multiplier-stability），但冻结矩阵$A(t)$的特征值不行（@ex:lvar-frozen）。
- 对于希尔方程$y'' + Q(t) y = 0$，当$|\operatorname{tr} M| < 2$时所有解有界，当$|\operatorname{tr} M| > 2$时某些解增长（@thm:lvar-hill）。Mathieu方程的稳定性图在$a = k^2$处有不稳定区域，这解释了参数共振和倒立摆的稳定（@fig:lvar-mathieu-chart）。
