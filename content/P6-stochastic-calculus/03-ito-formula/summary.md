---
title: 本章小结
---

- 链式法则在布朗运动路径上失效：对于$f \in C^2$、$f(B_t) = f(B_0) + \int_0^t f'(B_s) \, dB_s + \frac12 \int_0^t f''(B_s) \, ds$，因为平方增量相加等于经过的时间（@eq:itof-one、@ex:itof-exp）。
- 伊藤乘积法则：$X_t Y_t = X_0 Y_0 + \int_0^t X \, dY + \int_0^t Y \, dX + \langle X, Y \rangle_t$适用于连续半鞅（@thm:itof-product）。
- 伊藤公式：设$X = (X^1, \dots, X^d)$是取值在开集$U$中的连续半鞅，且$f \in C^2(U)$，则$f(X_t) = f(X_0) + \sum_i \int_0^t \partial_i f(X) \, dX^i + \frac12 \sum_{i, j} \int_0^t \partial_{ij} f(X) \, d\langle X^i, X^j \rangle$（@thm:itof-ito）。证明先用乘积法则处理多项式，再用多项式及其导数逼近$f$（@lem:itof-approx）。对于$\mathbb{R}^d$中的布朗运动，表格为$dB^i \, dB^j = \delta_{ij} \, dt$（@eq:itof-brownian）。
- 对于$f \in C^{1,2}$，公式多出项$\int_0^t \partial_t f(s, X_s) \, ds$（@cor:itof-time）。过程$f(t, B_t)$是连续局部鞅，当且仅当$\partial_t f + \frac12 \Delta f = 0$（@prop:itof-heat）；对调和函数$h$，$h(B)$是连续局部鞅（@prop:itof-harmonic）。时空多项式$B_t$、$B_t^2 - t$、$B_t^3 - 3t B_t$和$B_t^4 - 6t B_t^2 + 3t^2$都是鞅（@ex:itof-space-time）。
- 随机指数$\mathcal{E}(X) = \exp(X - X_0 - \frac12 \langle X \rangle)$是方程$Z = 1 + \int Z \, dX$的解。对于连续局部鞅，它是正局部鞅，也是上鞅；当且仅当其期望保持为$1$时，它是鞅（@thm:itof-exponential）。$\mathcal{E}(\theta B)$是鞅（@prop:itof-exp-bm），尽管对$\theta = 1$，它在$t = 4$处的中位数为$e^{-2} = 0.1353$。
- 在$\mathbb{R}^d$中（$d \ge 2$），点是布朗运动的极集，环形区域公式给出了退出球面（@prop:itof-polar）。在$\mathbb{R}^3$中，从距原点$1$处出发，先到达半径为$1/2$的球面而不是半径为$4$的球面的概率为$3/7 = 0.4286$（@ex:itof-annulus）。
- 贝塞尔过程$R = \lvert B \rvert$满足$dR = dW + \frac{d - 1}{2R} \, dt$，平方贝塞尔过程$Z = R^2$满足$dZ = 2 \sqrt Z \, dW + d \, dt$（@def:itof-bessel）。在$\mathbb{R}^3$中，逆距离$1/\lvert B \rvert$是严格局部鞅（@prop:itof-inverse-strict）。
- 由伊藤公式，关于时间的递推给出期望值：$\mathbb{E} B_t^{2k} = (2k - 1)!! \, t^k$，因此$\mathbb{E} B_t^4 = 3t^2$，$\mathbb{E} B_t^6 = 15 t^3$，$\mathbb{E} e^{\theta B_t} = e^{\theta^2 t/2}$，且$\mathbb{E} (\int_0^1 B \, dB)^2 = 1/2$（@prop:itof-moments，@eq:itof-moment-recursion）。在$200000$次抽样中，$\mathbb{E} e^{B_1} = 1.6487$的估计为$1.6456$（@ex:itof-sample-moments）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $C^{1,2}$ | 一阶连续可导的函数 $f(t, x)$，在 $t$ 中为一阶，在 $x$ 中为二阶 | @sec:itof-time |
| $\mathcal{E}(X)$ | 连续半鞅 $X$ 的随机指数 $\exp(X - X_0 - \frac12 \langle X \rangle)$ | @sec:itof-exponential |
| $R_t$ | 兰兰的贝塞尔过程 $\lvert B_t \rvert$ 为布朗运动 $B$ 在 $\mathbb{R}^d$ | @sec:itof-bessel |
