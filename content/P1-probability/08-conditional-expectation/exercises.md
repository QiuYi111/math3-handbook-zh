---
title: 练习
---

::: exercise exr:ce-table {level=1}
这对$(X, Y)$的联合概率质量函数如下。

| | $y = 0$ | $y = 1$ | $y = 2$ |
| --- | --- | --- | --- |
| $x = 0$ | 0.1 | 0.2 | 0.1 |
| $x = 1$ | 0.2 | 0.1 | 0.3 |

1. 求 $p_{Y \mid X}(\cdot \mid 0)$ 和 $p_{Y \mid X}(\cdot \mid 1)$。
2. 求 $\mathbb{E}[Y \mid X = x]$ 对 $x = 0, 1$ 的导数，将 $\mathbb{E}[Y \mid X]$ 表示为 $X$ 的函数，并验证塔式法则。
3. 求 $p_{X \mid Y}(\cdot \mid 2)$。
4. $X$和$Y$是否独立？
:::

::: exercise exr:ce-density {level=1}
设 $(X, Y)$ 在正方形 $[0, 1]^2$ 上的密度为 $x + y$。

1. 求 $f_X$ 和 $f_{Y \mid X}(\cdot \mid x)$。
2. 求 $\mathbb{E}[Y \mid X = x]$，并验证塔式法则。
3. 求 $\mathbb{P}(Y > \frac12 \mid X = 0)$ 和 $\mathbb{P}(Y > \frac12 \mid X = 1)$。
:::

::: exercise exr:ce-dice {level=1}
掷两个公平的骰子 $X_1$ 和 $X_2$，并设 $S = X_1 + X_2$。

1. 求 $\mathbb{E}[S \mid X_1]$ 和 $\operatorname{Var}(S \mid X_1)$。
2. 求在$S = 9$条件下$X_1$的条件分布律。
3. 说明为何成立$\mathbb{E}[X_1 \mid S] = \mathbb{E}[X_2 \mid S]$，并推导出$\mathbb{E}[X_1 \mid S] = \frac{S}{2}$。
:::

::: exercise exr:ce-two-heads {level=2}
掷一枚公平硬币，直到出现两个连续的正面为止，设$T$为抛掷的次数。

1. 根据第一次抛掷的情况，以及第一次出现正面时第二次抛掷的情况，证明$m = \mathbb{E}[T]$满足$m = \frac12 (1 + m) + \frac14 \cdot 2 + \frac14 (2 + m)$。求$m$。
2. 证明 $\mathbb{P}(T > 2k) \le (\frac34)^k$，因此 $m < \infty$。
3. 求出现“正面、反面”这一模式所需的平均抛掷次数。为何它更小？
4. 求一枚硬币出现正面的概率$\mathbb{E}[T]$，其中正面的概率为$p$。
:::

::: exercise exr:ce-normal-regression {level=2}
父亲的身高$X$与他们成年儿子的身高$Y$服从双变量正态分布，均值为175厘米，标准差为7厘米，相关系数为$\rho = 0.5$。

1. 父亲身高为189厘米。求其儿子身高的平均值及其条件标准差。
2. 已知$X = 189$，求儿子身高超过父亲的概率，使用$\Phi(1.15) \approx 0.875$。
3. 兰兰身高为189厘米。求他父亲的平均身高。
4. 第1部分和第3部分并不矛盾。
:::

::: exercise exr:ce-binning-sim {level=2 compute=true}
本题使用了`examples/P1/condmean`包中的@sec:ce-densities。

1. 点$(X, Y)$带$Y \ge 0$在单位圆盘上半部分的密度为$\frac2\pi$。证明当$-1 \le a < b \le 1$时，
$$ \mathbb{E}[Y \mid a \le X < b] = \frac{\int_a^b (1 - x^2) \, dx}{2 \int_a^b \sqrt{1 - x^2} \, dx} . $$
2. 用$10^3$和$10^5$个点，以及10个区间进行估计。每个区间的最大误差如何变化，原因是什么？
3. 使用50个区间，每个区间为$10^5$点。哪些区间更差，原因是什么？
4. 将程序修改为通过 $Y$ 的分箱来估计 $\mathbb{E}[\,|X| \mid Y = y]$，并找出精确函数。
:::

::: exercise exr:ce-lean-tower {level=2 lean=true}
在 Mathlib 中，关于`Y`对σ-代数`m`的条件期望是`P[Y | m]`，源自`MeasureTheory.condExp`，如同@def:ce-general中将σ-代数`m`代替$\sigma(X)$。条件`hm : m ≤ m₀`说明`m`是事件σ-代数的一部分。塔法则即定理`MeasureTheory.integral_condExp`。完成证明。

```lean
open MeasureTheory

example {Ω : Type*} [m₀ : MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (m : MeasurableSpace Ω) (hm : m ≤ m₀) (Y : Ω → ℝ) :
    ∫ ω, (P[Y | m]) ω ∂P = ∫ ω, Y ω ∂P := by
  sorry
```
:::

::: lean exr:ce-lean-tower
:::

::: exercise exr:ce-prediction {level=2}
设$\mathbb{E}[X^2]$和$\mathbb{E}[Y^2]$为有限量，且$\operatorname{Var}(X) > 0$成立。

1. 证明$\mathbb{E}[(Y - a - bX)^2]$在$b = \operatorname{Cov}(X, Y)/\operatorname{Var}(X)$和$a = \mathbb{E}[Y] - b \, \mathbb{E}[X]$中最小，且最小值为$\operatorname{Var}(Y)(1 - \rho^2)$，其中$\rho$为相关系数。
2. 若$\mathbb{E}[Y \mid X] = \alpha + \beta X$对某些数$\alpha$和$\beta$成立，则$\alpha = a$和$\beta = b$成立。
3. 求$Y$由$X$对@sec:ce-discrete的四次抛掷的最佳线性预测值。
:::

::: exercise exr:ce-poisson-split {level=2}
某店一天有$N$位顾客，$N$服从均值为$\lambda$的泊松分布（@def:poisson）。每位顾客购买商品的概率为$p$，且与其他顾客及$N$都独立。设$K$为购买者人数，$L = N - K$，并设$q = 1 - p$。

1. 证明 $\mathbb{P}(K = k, L = l) = e^{-p\lambda} \frac{(p\lambda)^k}{k!} \cdot e^{-q\lambda} \frac{(q\lambda)^l}{l!}$。这说明了 $K$ 和 $L$ 的什么？
2. 求 $\mathbb{E}[K \mid N]$ 和 $\mathbb{E}[N \mid K]$。
:::

::: exercise exr:ce-general-check {level=2}
设 $U$ 在 $(0, 1)$ 和 $W = \max(U, \frac12)$ 上服从均匀分布，如 @ex:ce-general-examples 所示。

1. 检验@def:ce-general中的性质2，针对文中给出的$\mathbb{E}[U \mid W]$的版本$g(W)$。
2. 设$\tilde g = g$，除了点$0.7$外，有$\tilde g(0.7) = 5$。$\tilde g(W)$也是另一种形式吗？
3. 你可以在$\frac12$点改变$g$吗，仍然有版本？
:::

::: exercise exr:ce-variance-zero {level=2}
设$\mathbb{E}[Y^2] < \infty$，且设$X$为离散型，或设$(X, Y)$具有联合密度。

1. 证明 $\mathbb{E}[\operatorname{Var}(Y \mid X)] = \mathbb{E}[(Y - \mathbb{E}[Y \mid X])^2]$。
2. 可推得 $\operatorname{Var}(\mathbb{E}[Y \mid X]) = \operatorname{Var}(Y)$ 当且仅当 $Y = \mathbb{E}[Y \mid X]$，概率为 1。
:::

::: exercise exr:ce-slice-limit {level=3}
设$(X, Y)$具有联合密度$f$，设$y$为一个数，设$x$为一个点，其坐标为$f_X(x) > 0$。假设$f_X$及函数$F(s) = \int_{-\infty}^{y} f(s, t) \, dt$在$x$处连续。证明
$$ \lim_{h \to 0^+} \mathbb{P}(Y \le y \mid x \le X \le x + h) = \int_{-\infty}^{y} f_{Y \mid X}(t \mid x) \, dt . $$
:::

::: exercise exr:ce-random-sum-variance {level=3}
1. 设$N$服从均值为$\lambda$的泊松分布，且与相互独立的随机变量$X_1, X_2, \dots$独立，这些随机变量服从具有$\mathbb{E}[X_1^2] < \infty$的同一分布。证明$\operatorname{Var}(S) = \lambda \, \mathbb{E}[X_1^2]$对$S = X_1 + \cdots + X_N$成立。
2. 抛一枚公平硬币，设$X_i$为第$i$次投掷出现正面的指示变量，设$N$为首次出现正面的投掷次数。证明$N$是停时，并且$S = 1$。比较$\operatorname{Var}(S)$与$\mathbb{E}[N] \sigma^2 + \mu^2 \operatorname{Var}(N)$。
3. 说明在第二部分中，哪一步证明@thm:wald-identity失败了。
:::

::: exercise exr:ce-wald-proof {level=3}
设$X_1, X_2, \dots$独立同分布，均值为$\mu$，设$N$为停时：对每个$n$，事件$\{N = n\}$由$X_1, \dots, X_n$决定。

1. 证明$\{N \ge i\}$与$X_i$相互独立。
2. 设$N \le m$对某个数$m$成立。由$S = \sum_{i=1}^{m} X_i \mathbf{1}_{\{N \ge i\}}$推出$\mathbb{E}[S] = \mathbb{E}[N] \mu$。
3. 设$X_i$非负且$\mathbb{E}[N] < \infty$，并且对$N$没有上界。将第2部分应用于$\min(N, m)$，并令$m \to \infty$。
:::

::: exercise exr:ce-mean-independence {level=3}
当$\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$时，称$Y$均值独立于$X$。设$X$为离散型，且$X$与$Y$具有有限二阶矩。

1. 证明独立性意味着均值独立。
2. 证明均值独立性蕴含$\operatorname{Cov}(X, Y) = 0$。
3. 设$X$在$\{-1, 0, 1\}$上均匀分布，且$Y = X^2$。证明$\operatorname{Cov}(X, Y) = 0$，但$Y$不均值独立于$X$。$X$均值独立于$Y$吗？
4. 用@prop:independent-conditioning后面的例题说明第一个蕴含关系不能反过来。
:::

::: exercise exr:ce-conditional-jensen {level=3}
设$X$为离散型，$\varphi$在$\mathbb{R}$上为凸函数，且$Y$与$\varphi(Y)$有期望值。

1. 证明条件Jensen不等式$\varphi(\mathbb{E}[Y \mid X]) \le \mathbb{E}[\varphi(Y) \mid X]$。
2. 推导$\mathbb{E}\big[\mathbb{E}[Y \mid X]^2\big] \le \mathbb{E}[Y^2]$和$\mathbb{E}\big[|\mathbb{E}[Y \mid X]|\big] \le \mathbb{E}[|Y|]$。
3. 将第二部分与@fig:ce-projection的图片进行比较。
:::

::: exercise exr:ce-borel-kolmogorov {level=4 source=kolmogorov1933}
本题推导@rem:ce-borel-kolmogorov悖论，柯尔莫哥洛夫于1933年[@kolmogorov1933, 第V章]对此作了解释。一个点在单位球面上均匀分布，经度为$\Lambda \in [-\pi, \pi)$，纬度为$\Phi \in [-\frac\pi2, \frac\pi2]$。

1. 当角度变化$d\lambda$和$d\varphi$时，点$(\cos\varphi \cos\lambda, \cos\varphi \sin\lambda, \sin\varphi)$分别移动$\cos \varphi \, d\lambda$和$d\varphi$。说明为什么数对$(\Lambda, \Phi)$具有密度$\frac{1}{4\pi} \cos \varphi$。
2. 求在$|\Phi| < \varepsilon$条件下$\Lambda$的条件分布，并求其当$\varepsilon \to 0$时的极限。
3. 求在$|\Lambda| < \varepsilon$条件下$\Phi$的条件分布及其极限。
4. 旋转球面，使第3部分中的大圆变成赤道。在新视角下描述第2部分和第3部分的两族事件，并解释答案为何不同。
5. 一个设备测量该点的纬度时有微小误差，并报告“位于赤道”。哪个答案适用？测量经度的设备会如何报告经线的位置？
:::

## 讨论一下

- 用骰子和硬币向朋友解释，为什么各组平均值的平均值等于总体平均值。在什么情况下，直接对各组平均值求平均会得出错误答案？
- 与同伴讨论：一所学校报告称，学生在第二年的进步比第一年小，一则新闻报道将责任归咎于教师。回归均值如何解释这一点？什么数据能解决这个问题？
- 小组讨论博雷尔与柯尔莫哥洛夫的悖论。“大圆上的均匀点”是一个提法恰当的问题吗？每人应为一种答案辩护。
