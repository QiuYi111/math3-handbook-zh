---
title: 练习
---

::: exercise exr:cl-normal-table {level=1}
测验的成绩为$\mathcal{N}(100, 225)$，平均数为100，标准差为15。使用@sec:cl-normal表。

1. 求得分高于130的概率。
2. 求得分在 85 到 115 之间的概率。
3. 求得分不超过 92.5 的概率。
4. 找出仅有5%的人超过的分数。
:::

::: exercise exr:cl-exponential-waits {level=1}
在出租车站，下一辆出租车的等待时间服从指数分布，平均为5分钟。

1. 求每分钟的速率$\lambda$。
2. 求等待时间超过10分钟的概率，以及等待时间最多为1分钟的概率。
3. 你已经等了8分钟。求还要再等至少5分钟的概率。
:::

::: exercise exr:cl-uniform-basics {level=1}
设$X \sim \operatorname{Unif}(2, 8)$。

1. 写出$X$的密度和分布函数。
2. 求$\mathbb{P}(3 < X \le 5)$，以及$X$的均值和方差。
3. 求$\mathbb{P}(X > 5 \mid X > 3)$。它等于$\mathbb{P}(X > 4)$吗？这个结果说明了什么关于“记忆”的问题？
:::

::: exercise exr:cl-gamma-beta-values {level=1}
1. 计算$\Gamma(5)$和$\Gamma(\frac52)$。使用$\Gamma(\frac12) = \sqrt\pi$。
2. 用 @prop:cl-beta-function 计算 $\mathrm{B}(3, 3)$，并用 @eq:cl-beta-gamma 验证。
3. 求$\operatorname{Gamma}(3, \frac12)$和$\operatorname{Beta}(3, 3)$的均值和方差。
:::

::: exercise exr:cl-normal-moments {level=2}
设$Z \sim \mathcal{N}(0, 1)$。

1. 利用$\varphi'(t) = -t \varphi(t)$做分部积分，证明对每个整数$n \ge 0$，都有$\mathbb{E}[Z^{n + 2}] = (n + 1) \, \mathbb{E}[Z^n]$。
2. 求$\mathbb{E}[Z^3]$和$\mathbb{E}[Z^4]$，并求$\mathbb{E}[Z^{2m}]$的公式。
3. 求 $\mathbb{E}[\lvert Z \rvert]$。
:::

::: exercise exr:cl-exponential-min-max {level=2}
两盏灯的寿命$X$和$Y$相互独立，都服从$\operatorname{Exp}(\lambda)$。

1. 求$\min(X, Y)$的规律。
2. 求$M = \max(X, Y)$的分布函数。
3. 使用@prop:tail-formula求$\mathbb{E}[M]$。
4. 每盏灯的平均寿命为1000小时。求两盏灯都失效前的平均时间，以及1000小时后两盏灯都仍然工作的概率。
:::

::: exercise exr:cl-geometric-rounding {level=2}
设 $T \sim \operatorname{Exp}(\lambda)$，设 $N = \lceil T \rceil$为 $T$向上取整后的整数。这是 @prop:exponential-geometric-limit的逆命题。

1. 证明对整数$n \ge 0$，$\mathbb{P}(N > n) = e^{-\lambda n}$成立，从而得出$N \sim \operatorname{Geom}(1 - e^{-\lambda})$。
2. 求$\mathbb{E}[N]$，并证明当$\lambda \to 0$时，$\mathbb{E}[N] - \mathbb{E}[T] \to \frac12$。
3. 一台机器将零件的寿命记录为整数天，向上取整。寿命服从指数分布，平均值为10天。求记录值为1天的概率。
:::

::: exercise exr:cl-lognormal {level=2}
设 $X \sim \mathcal{N}(\mu, \sigma^2)$ 和 $Y = e^X$。

1. 证明$Y$的中位数是$e^\mu$。
2. 通过完成平方项，可证明对每个实数$s$，有$\mathbb{E}[e^{sX}] = e^{s\mu + s^2 \sigma^2 / 2}$。
3. 求 $\mathbb{E}[Y]$ 和 $\operatorname{Var}(Y)$。
4. 一年后股票的价格是今天价格的$Y$倍，其中$\mu = 0$，$\sigma = 0.2$。求$Y$的中位数和均值。
:::

::: exercise exr:cl-normalcdf-compute {level=2 compute=true}
本题使用了`examples/P1/normalcdf`这个包。

1. 运行 `ErrorTable`，输入 $x = 1$、2 和 3，以及 $n = 2, 4, \ldots, 64$，并检查 @sec:cl-normal 的表格。
2. 找出使得 `Phi(3, n)` 与 `PhiErf(3)` 之间距离小于 $10^{-10}$ 的最小偶数 $n$。找出使得 `Bound(3, n)` 小于 $10^{-10}$ 的最小偶数 $n$，并进行比较。
3. 计算$1 - \Phi(5)$和$1 - \Phi(10)$有两种方法：作为`1 - Phi(x, 64)`，以及作为`PhiErf(-x)`。解释它们的区别。为何`PhiErf`使用`math.Erfc`而不是`math.Erf`？
:::

::: exercise exr:cl-lean-normal-integrates {level=2 lean=true}
数学库将正态密度定义为 `ProbabilityTheory.gaussianPDFReal μ v`，其中 `v` 是方差，类型为 `ℝ≥0`。以数学库中的定理形式完成 @thm:normal-density-integrates 的证明。为何该命题需要假设 `hv`？

```lean
open MeasureTheory ProbabilityTheory NNReal

example (μ : ℝ) (v : ℝ≥0) (hv : v ≠ 0) :
    ∫ x, gaussianPDFReal μ v x = 1 := by
  sorry
```
:::

::: lean exr:cl-lean-normal-integrates
:::

::: exercise exr:cl-memoryless-characterization {level=3}
设随机变量$T$的取值在$[0, \infty)$中，对所有$t \ge 0$有$G(t) = \mathbb{P}(T > t) > 0$。假设$T$无记忆性：对所有$s, t \ge 0$有$\mathbb{P}(T > s + t \mid T > s) = \mathbb{P}(T > t)$。

1. 证明对所有$s, t \ge 0$，有$G(s + t) = G(s) \, G(t)$，且$G(0) = 1$。
2. 设 $q = G(1)$。证明对所有整数 $m \ge 0$ 和 $n \ge 1$，有 $G(m/n) = q^{m/n}$。
3. 利用$G$是非增的性质，可得$G(t) = q^t$对所有实数$t \ge 0$成立。
4. 证明$0 < q < 1$，并得出$T \sim \operatorname{Exp}(\lambda)$，其中包含$\lambda = -\ln q$。
:::

::: exercise exr:cl-normal-square {level=3}
设 $Z \sim \mathcal{N}(0, 1)$。

1. 证明 $\mathbb{P}(Z^2 \le y) = 2\Phi(\sqrt y) - 1$ 对于 $y > 0$。
2. 求导，并证明$Z^2$在$y > 0$上具有密度$\frac{1}{\sqrt{2\pi y}} e^{-y/2}$。从而得出$Z^2 \sim \chi^2(1)$。
3. 在@ex:cl-dart、$R^2 \sim \operatorname{Exp}(\frac12)$中。求$R$的密度及其期望。
:::

::: exercise exr:cl-mills-ratio {level=3 source=feller1968}
本题给出了正态分布尾部的界限 [@feller1968]。设 $x > 0$。

1. 证明$-\varphi(t)/t$的导数是$(1 + t^{-2}) \varphi(t)$，且$-(t^{-1} - t^{-3}) \varphi(t)$的导数是$(1 - 3t^{-4}) \varphi(t)$。
2. 证明如下：
$$ \Big( \frac1x - \frac{1}{x^3} \Big) \varphi(x) < 1 - \Phi(x) < \frac{\varphi(x)}{x} . $$
3. 计算$x = 2$、3 和 4 的两个界限，并与@sec:cl-normal中的表格进行比较。
4. 证明 $x \big( 1 - \Phi(x) \big) / \varphi(x) \to 1$ 等于 $x \to \infty$。
:::

::: exercise exr:cl-beta-order-statistics {level=3}
设$U_1, \ldots, U_n$相互独立且$\operatorname{Unif}(0, 1)$，令$U_{(k)}$为它们中的第$k$小的，对$1 \le k \le n$而言。

1. 证明 $\mathbb{P}(U_{(k)} \le x) = \sum_{j=k}^{n} \binom{n}{j} x^j (1 - x)^{n - j}$ 对于 $0 \le x \le 1$。
2. 对和式求导，证明各项相消后得到密度$n \binom{n-1}{k-1} x^{k-1} (1 - x)^{n-k}$。从而得出$U_{(k)} \sim \operatorname{Beta}(k, n + 1 - k)$。
3. 求$\mathbb{E}[U_{(k)}]$。用$n$个点把$[0, 1]$分成$n + 1$段的图来解释答案。
:::

::: exercise exr:cl-maxwell {level=4 source=maxwell1860}
1860年，麦克斯韦从两个假设出发，得出了气体分子速度的规律@maxwell1860。速度的三个分量$V_1$$V_2$$V_3$相互独立，且具有相同的密度$g$。联合密度$g(x) g(y) g(z)$仅依赖于$x^2 + y^2 + z^2$。

1. 假设$g$为正且可导。令$h = \ln g$，使得$h(x) + h(y) + h(z) = H(x^2 + y^2 + z^2)$对某个函数$H$成立。在$x$中求导，并证明$h'(x) / x$对$x \ne 0$为常数。
2. 推导出$g(x) = C e^{-a x^2}$，其中$a > 0$，因此每个分量都服从$\mathcal{N}(0, \sigma^2)$，其中$\sigma > 0$。
3. 设$S$为速度$\sqrt{V_1^2 + V_2^2 + V_3^2}$。利用@sec:cl-normal-functions中关于$\chi^2(3)$的事实，求出$S$的密度，并求出$\mathbb{E}[S]$。
4. 讨论这些假设。对于气体而言，各组成部分的独立性是否是自然的？寻找另一个能得出相同定律的论据，并与这一论据进行比较。
:::

## 谈谈它

- 向朋友解释：为什么无记忆的等待时间一定是指数分布。找出你生活中一个“有记忆”的等待时间，以及一个似乎“没有记忆”的等待时间。
- 向一个不懂概率的人解释，68、95和99.7法则说的是什么，以及为什么它只对接近正态的分布成立。
- 小项目：在一条安静的道路上，测量50辆经过某一点的汽车之间的时间间隔。画出直方图，并用数据的平均值拟合指数分布。
