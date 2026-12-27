---
title: 练习
---

::: exercise exr:itoi-parts {level=1}
证明 $\int_0^t s \, dB_s = t B_t - \int_0^t B_s \, ds$。使用左矩形求和计算积分，并利用恒等式 $t_{k+1} B(t_{k+1}) - t_k B(t_k) = t_k \Delta_k + B(t_{k+1})(t_{k+1} - t_k)$。
:::

::: exercise exr:itoi-mean-square {level=1}
用两种方法证明$\mathbb{E} (\int_0^1 B_s \, dB_s)^2 = 1/2$：用等距性质，以及用@eq:itoi-bdb和$B_1$的矩。
:::

::: exercise exr:itoi-elementary-martingale {level=1}
设 $a < b$，设 $\xi$为 $\mathcal{F}_a$-可测且满足 $\mathbb{E} \xi^2 < \infty$。证明 $Y_t = \xi (B_{t \wedge b} - B_{t \wedge a})$是鞅，其期望为 $\mathbb{E} Y_t^2 = \mathbb{E} \xi^2 \, (t \wedge b - t \wedge a)$，尽管 $\xi$不一定有界。
:::

::: exercise exr:itoi-stopped-indicator {level=1}
设$\tau$为停时，且$\tau \le T$，其中$T$为常数。证明$\int_0^T \mathbf{1}_{[0, \tau]}(s) \, dB_s = B_\tau$，并推出$\mathbb{E} B_\tau = 0$和$\mathbb{E} B_\tau^2 = \mathbb{E} \tau$。
:::

::: exercise exr:itoi-uniqueness {level=2}
1. 证明$H \cdot M$也是满足@eq:itoi-riesz的唯一$X \in \mathbb{H}^2$。所以这个恒等式本身就决定了该积分。
2. 证明只需对$\mathbb{H}^2$的一个稠密子集里的所有$N$要求@eq:itoi-characterization即可。
:::

::: exercise exr:itoi-associativity {level=2}
证明@eq:itoi-associativity：对$M \in \mathbb{H}^2$、$H \in L^2(M)$以及满足$KH \in L^2(M)$的循序可测$K$，证明$K \cdot (H \cdot M) = (KH) \cdot M$。
:::

::: exercise exr:itoi-cube {level=2}
用左矩形求和证明$\int_0^t B_s^2 \, dB_s \ne B_t^3/3$，并求出差值。使用$b^3 - a^3 = 3a^2(b - a) + 3a(b - a)^2 + (b - a)^3$。
:::

::: exercise exr:itoi-exp-variance {level=2}
求$\int_0^1 e^s \, dB_s$的分布，并给出其方差，保留四位小数。
:::

::: exercise exr:itoi-sign {level=2}
证明$\mathbb{E} (\int_0^t \operatorname{sgn}(B_s) \, dB_s)^2 = t$。为什么$\operatorname{sgn}(B)$属于$L^2(B^t)$，尽管它不连续？
:::

::: exercise exr:itoi-strat-bb {level=2}
由@def:itoi-stratonovich和@eq:itoi-bdb推导$\int_0^t B_s \circ dB_s = B_t^2/2$，并用@exr:itoi-cube计算$\int_0^t B_s^2 \circ dB_s$。
:::

::: exercise exr:itoi-ou-covariance {level=2}
由@eq:itoi-wiener-covariance推导@eq:itoi-ou-covariance。然后证明，当$s, t \to \infty$且$t - s$固定时，$\operatorname{Cov}(X_s, X_t) \to e^{-|t - s|}/2$。
:::

::: exercise exr:itoi-stopping-elementary {level=2}
直接从@eq:itoi-elementary-integral出发，对一个初等$H$证明$(H \cdot M)^\tau = H \cdot M^\tau$。
:::

::: exercise exr:itoi-dyadic-as {level=3}
设$L_n$为$\int_0^1 B \, dB$在含$2^n$个区间的二进制划分上的左和。用切比雪夫不等式和 Borel-Cantelli 引理证明$L_n \to (B_1^2 - 1)/2$几乎必然成立。
:::

::: exercise exr:itoi-lambda-point {level=3}
设 $0 \le \lambda \le 1$，且设 $S_n = \sum_k B(t_k + \lambda (t_{k+1} - t_k)) \Delta_k$。证明当网格趋于 $0$时，$S_n \to (B_t^2 - t)/2 + \lambda t$在 $L^2$中成立。
:::

::: exercise exr:itoi-random-interval {level=3}
设$\sigma \le \tau \le T$为停时，其中$T$为常数。证明$\int_0^T \mathbf{1}_{(\sigma, \tau]}(s) \, dB_s = B_\tau - B_\sigma$，且$\mathbb{E}(B_\tau - B_\sigma)^2 = \mathbb{E}(\tau - \sigma)$。
:::

::: exercise exr:itoi-finite-variation-needed {level=4}
设$g$是$[0, 1]$上的连续函数，$\pi_n$为二进制划分$t_k = k 2^{-n}$。假设对每个连续函数$f$，$T_n f = \sum_k f(t_k)(g(t_{k+1}) - g(t_k))$都收敛。证明$g$有限变差。所以斯蒂尔杰斯方法无法用布朗路径对所有连续函数$f$积分。
:::

::: exercise exr:itoi-three-sums-mc {level=2 compute=true}
取$1000$条$[0, 1]$上的样本路径，计算在$n = 10$、$100$和$1000$时第2.1节的三个和。给出$L_n$、$M_n$和$R_n$的均值和标准差，并与$[0, 1]$上的精确值$\operatorname{Var} L_n = (n - 1)/(2n)$、$\operatorname{Var} M_n = (2n + 1)/(4n)$和$\operatorname{Var} R_n = (n + 3)/(2n)$比较。
:::

::: exercise exr:itoi-discrete-ito {level=2 lean=true}
对于一个实数序列 $B_0, B_1, \dots$，使用 Lean 与 Mathlib 证明离散伊藤公式
$$ \sum_{k < n} B_k (B_{k+1} - B_k) = \frac{B_n^2 - B_0^2}{2} - \sum_{k < n} \frac{(B_{k+1} - B_k)^2}{2} . $$
:::

## 谈谈它

- 在金融中，必须在价格变动前选择仓位。第2.1节的三个和中，哪一个模拟交易收益？为什么？
- 一位物理学家用光滑噪声来建模一个带噪声的电路，然后让噪声变为白噪声。极限方程应使用哪个积分，由@thm:itoi-wong-zakai决定？
- 项目：使用精确采样器对`examples/P6/itointegral`，估计$\mathbb{E} \int_0^1 X_s^2 \, ds$，该估计来自欧仁-乌伦贝克过程的$1$，并与@ex:itoi-ou的均值和方差的积分进行比较。
