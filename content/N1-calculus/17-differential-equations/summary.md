---
title: 本章小结
---

- 一阶微分方程是 $y' = f(x, y)$（@def:ode-first-order）。初值问题加上条件 $y(x_0) = y_0$（@def:solution-ivp）。方向场在每一点画出斜率 $f(x, y)$，解曲线就是沿着该斜率变化的曲线。
- $y' = ky$的解恰好是$Ce^{kx}$（@thm:exp-ode-unique）。这表示具有倍增时间$(\ln 2)/k$的指数增长，以及具有半衰期$(\ln 2)/|k|$的指数衰减。
- 可分离方程 $y' = g(x)h(y)$ 与 $h(y_0) \ne 0$ 通过 $\int_{y_0}^y dt/h(t) = \int_{x_0}^x g(t)\,dt$（@prop:ode-separable）求解。在 $h$ 的零点处的常数解可能丢失。逻辑方程 $y' = ry(1 - y/K)$ 具有 S 形解 @eq:ode-logistic-solution，其趋于 $K$。
- 一个具有连续$y' + p(x)y = q(x)$和$p$及$q$的线性方程，其积分因子为$e^{P}$，$P' = p$，且对每个初值（@thm:linear-first-order）在整个区间上恰有一个解。
- $y'' + y = 0$的解恰好是$a \cos x + b \sin x$，代入$a = y(0)$和$b = y'(0)$（@thm:sin-cos-ode）。能量$y^2 + (y')^2$为常数，唯一性再次证明了加法公式。
- 初值问题等价于一个积分方程（@lem:ode-integral-equation）。若$f$在$y$上连续且满足关于@def:lipschitz的利普希茨条件，则皮卡迭代在短区间内收敛到唯一解（@thm:picard-lindelof，@thm:gronwall）。缺乏利普希茨条件时，解的唯一性可能失效。
- 欧拉法沿着方向场以步长$h$（@def:euler-method，@alg:euler-method）前进。它在固定点的误差最多为$\frac{Kh}{2L}(e^{L(x - x_0)} - 1)$（@prop:euler-method-error），因此阶数为1。海恩法（@alg:heun-method）取两个斜率的平均值，阶数为2。

## 符号表

| 符号 | 含义 | 所在节 |
| --- | --- | --- |
| $y'$ | 方程 $y' = f(x, y)$ 中未知函数 $y$ 的导数 | @sec:ode-intro |
| $L$ | $f$ 关于 $y$ 的利普希茨常数 | @sec:ode-picard |
| $\varphi_n$ | 皮卡迭代的序号 $n$ | @sec:ode-picard |
| $h$ | 欧拉法和海恩法的步长 | @sec:ode-euler |
| $y_k$ | 在 $x_k = x_0 + kh$ 处对 $y(x_k)$ 的近似值 | @sec:ode-euler |
