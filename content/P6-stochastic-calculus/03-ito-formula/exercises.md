---
title: 练习
---

::: exercise exr:itof-cube {level=1}
用伊藤公式写出$B_t^3$，其中$B$是$\mathbb{R}$中的布朗运动，从$0$出发。由此推出$B_t^3 - 3 \int_0^t B_s \, ds$是连续局部鞅，并与@exr:itoi-cube中得到的差比较。
:::

::: exercise exr:itof-tb {level=1}
用乘积法则 $t B_t$ 写出 @eq:itof-product，并推导出 $\int_0^t s \, dB_s = t B_t - \int_0^t B_s \, ds$，即 @exr:itoi-parts 的恒等式。
:::

::: exercise exr:itof-exp-b {level=1}
用伊藤公式写出$e^{B_t}$。证明$e^{B_t - t/2}$是连续局部鞅：一次用@cor:itof-time证明，一次把乘积法则用于$e^{B_t}$和$e^{-t/2}$证明。
:::

::: exercise exr:itof-independent {level=1}
设$(B^1, B^2)$是在$\mathbb{R}^2$中从$0$出发的布朗运动。证明$B^1_t B^2_t = \int_0^t B^1_s \, dB^2_s + \int_0^t B^2_s \, dB^1_s$，且不含括号项；并用两种方法证明$\mathbb{E} (B^1_t B^2_t)^2 = t^2$：一是利用$B^1_t$与$B^2_t$的独立性，二是利用等距性质。
:::

::: exercise exr:itof-heat-exp {level=2}
设 $g(t, x) = \exp(\theta x - \theta^2 t/2)$。

1. 证明$g$是反向热方程@eq:itof-backward-heat的解，并由@prop:itof-heat推出$\mathcal{E}(\theta B)$是连续局部鞅。
2. 证明$f(t, x) = \cos(\theta x) \, e^{\theta^2 t/2}$也满足@eq:itof-backward-heat，且$f(t, B_t)$是鞅。由此推出：当$B_0 = 0$时，$\mathbb{E} \cos(\theta B_t) = e^{-\theta^2 t/2}$，这是$B_t$的特征函数。
:::

::: exercise exr:itof-hermite-four {level=2}
设 $H_4(t, x) = x^4 - 6t x^2 + 3t^2$。

1. 验证$H_4$是@eq:itof-backward-heat的解，并写出$B_0 = 0$情形下的$H_4(t, B_t) = \int_0^t (4 B_s^3 - 12 s B_s) \, dB_s$。
2. 利用@prop:itof-moments证明四个时空多项式$H_n(t, B_t)$（$n = 1, \dots, 4$）是鞅，并证明$\mathbb{E} H_4(t, B_t)^2 = 24 t^4$。
:::

::: exercise exr:itof-even-moments {level=2}
用第二种方法证明$\mathbb{E} B_t^{2k} = (2k - 1)!! \, t^k$：利用@prop:itof-moments(2)，把$\mathbb{E} e^{\theta B_t} = e^{\theta^2 t/2}$两边分别按$\theta$的幂展开，并说明平均与求和可以交换顺序。
:::

::: exercise exr:itof-exp-bounded {level=2}
设$H$为循序可测过程，且$\lvert H \rvert \le c$对常数$c$成立；并设$Z = \mathcal{E}(H \cdot B)$，其中$B$是$\mathbb{R}$中的布朗运动。

1. 证明 $Z_t^2 \le e^{c^2 t} \, \mathcal{E}(2 H \cdot B)_t$，并推导出 $\mathbb{E} Z_t^2 \le e^{c^2 t}$。
2. 推出$Z = 1 + \int Z H \, dB$是鞅。
:::

::: exercise exr:itof-squared-bessel {level=2}
设$R$为从$r > 0$出发、维数为$d \ge 2$的贝塞尔过程，即满足$dR = dW + \frac{d - 1}{2R} \, dt$，其中$\langle W \rangle_t = t$。利用伊藤公式，由这个方程直接推导@eq:itof-squared-bessel对$Z = R^2$的表达式，不必回到$B$。
:::

::: exercise exr:itof-bessel-mean {level=2}
设$B$是从$x$出发的$\mathbb{R}^d$中的布朗运动，且$R = \lvert B \rvert$。证明$R_t^2 - dt$是连续局部鞅，并且是鞅。推出$\mathbb{E} R_t^2 = \lvert x \rvert^2 + dt$，并与$\mathbb{E} R_1^2 = 4.0277$比较；后者是标准误差$0.0504$，为测试`TestBesselMean`在`examples/P6/itoformula`上对$d = 3$和$\lvert x \rvert = 1$得到的结果。
:::

::: exercise exr:itof-annulus-rd {level=2}
写出@eq:itof-annulus对$d = 2$和对$d \ge 3$的显式表达式。设$b \to \infty$，求$B$从$x$出发最终到达半径为$a < \lvert x \rvert$的球面的概率。与@prop:ctm-recurrence比较，并给出$d = 3$、$a = 1/2$和$\lvert x \rvert = 1$时的值。
:::

::: exercise exr:itof-log {level=2}
设$B$为从$x \ne 0$出发的$\mathbb{R}^2$中的布朗运动。证明$\ln \lvert B_t \rvert$是连续局部鞅。证明当$t \to \infty$时$\mathbb{E} \ln \lvert B_t \rvert - \frac12 \ln t \to \mathbb{E} \ln \lvert Z \rvert$，其中$Z$是$\mathbb{R}^2$中的标准正态变量；从而得出$\ln \lvert B \rvert$不是鞅。
:::

::: exercise exr:itof-inverse-l2 {level=3}
设$B$为从$x$出发的$\mathbb{R}^3$中的布朗运动，且$\lvert x \rvert = 1$、$N = 1/\lvert B \rvert$。证明$\sup_{t \ge 0} \mathbb{E} N_t^2 < \infty$，因此$N$一致可积。由@prop:itof-inverse-strict知$N$不是鞅，可见一致可积的连续局部鞅不一定是鞅。
:::

::: exercise exr:itof-exp-sup {level=3}
设$B$为从$0$出发、满足$Z = \mathcal{E}(B)$的$\mathbb{R}$中的布朗运动。证明当$t \to \infty$时$Z_t \to 0$几乎必然成立，且$\mathbb{P}(\sup_{t \ge 0} Z_t \ge a) = 1/a$对$a \ge 1$成立。利用$Z$首次到达$a$的时刻$T_a$和有界鞅$Z^{T_a}$。
:::

::: exercise exr:itof-taylor {level=3}
设$f \in C^2(\mathbb{R})$，其中$f''$有界；设$B$为$\mathbb{R}$中的布朗运动。沿$[0, t]$的划分证明@eq:itof-one，且划分的网格宽度趋于$0$。一阶和由@prop:itoi-riemann收敛。二阶和中把$(\Delta B)^2$换为$\Delta t$后，所得误差在$L^2$中趋于$0$。余项由$f''$在路径取值范围内的连续模控制。
:::

::: exercise exr:itof-c1 {level=4}
设$f \in C^1(\mathbb{R})$有绝对连续的导数$f'$，其几乎处处有定义的导数$f''$有界。证明对$\mathbb{R}$中的布朗运动$B$，以及$f''$的任意版本，@eq:itof-one都成立。把它用到$f(x) = x \lvert x \rvert / 2$上。
:::

::: exercise exr:itof-moments-mc {level=2 compute=true}
用$n = 10^3$、$10^4$、$10^5$、$10^6$个标准正态变量估计$\mathbb{E} B_1^4$和$\mathbb{E} B_1^6$，并给出标准误差。把标准误与@prop:itof-moments预测的$\sqrt{96/n}$和$\sqrt{10170/n}$比较，把均值与$3$和$15$比较。
:::

::: exercise exr:itof-discrete-product {level=2 lean=true}
对实数序列$x_0, x_1, \dots$和$y_0, y_1, \dots$，在 Lean 中用 Mathlib 证明离散乘积法则。
$$ x_n y_n - x_0 y_0 = \sum_{k < n} \bigl( x_k (y_{k+1} - y_k) + y_k (x_{k+1} - x_k) + (x_{k+1} - x_k)(y_{k+1} - y_k) \bigr) . $$
:::

## 谈谈它

- 法则$(dB)^2 = dt$往往是金融学学生学伊藤公式时最先接触的内容。如果把它理解为只针对一个增量，而不是针对许多增量之和，会丢掉什么？
- 一只遵循$\mathcal{E}(\sigma B)$的股票在所有时刻均值为$1$，但几乎每一条路径都趋向于$0$。如果你持有该股票很长时间，该如何向对方解释这一点？
- 平面上的布朗运动不会击中一个给定的点，但它可以无限接近该点。哪些函数@sec:itof-bessel分别体现这两个事实？
- 项目：在`examples/P6/itoformula`中用`BesselPath`估计维数为$3$、从$1$出发的贝塞尔过程在若干时刻的$\mathbb{E} R_t^{-1}$，并与@eq:qvs-inverse-norm-mean中$1/\lvert B_t \rvert$的期望公式比较。
