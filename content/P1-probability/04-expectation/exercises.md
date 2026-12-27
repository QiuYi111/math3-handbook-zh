---
title: 练习
---

::: exercise exr:exp-means-variances {level=1}
求下列各随机变量的期望值和方差。

1. $X$在$\{1, 2, \ldots, n\}$上均匀分布。
2. $X$在$[0, 1]$上有密度$3x^2$。
3. $X$满足$\mathbb{P}(X = -1) = \mathbb{P}(X = 1) = \frac14$和$\mathbb{P}(X = 0) = \frac12$。
:::

::: exercise exr:exp-lotus-compute {level=1}
设$X$在$[0, 2]$上均匀分布。用@thm:lotus求$\mathbb{E}[X^3]$、$\mathbb{E}[e^X]$和$\mathbb{E}\big[\frac{1}{1 + X}\big]$。再把每个结果与$\mathbb{E}[X] = 1$的函数值比较。
:::

::: exercise exr:exp-indicators {level=1}
设$A$和$B$为事件。

1. 证明对每个$k \ge 1$成立$\mathbb{E}[\mathbf{1}_A^k] = \mathbb{P}(A)$。
2. 当$\mathbb{P}(A)$取何值时，$\operatorname{Var}(\mathbf{1}_A)$最大？
3. 证明$\mathbf{1}_A \mathbf{1}_B = \mathbf{1}_{A \cap B}$和$\mathbf{1}_{A \cup B} = \mathbf{1}_A + \mathbf{1}_B - \mathbf{1}_{A \cap B}$。两边取期望，并与@thm:probability-properties比较。
:::

::: exercise exr:exp-markov-chebyshev {level=1}
一小时内来商店的顾客数$X \ge 0$满足 E[X] = 5。

1. 用马尔可夫不等式估计$\mathbb{P}(X \ge 20)$的上界。
2. 现在再假设$\operatorname{Var}(X) = 4$。用切比雪夫不等式估计$\mathbb{P}(X \ge 20)$的上界。
3. 求$\mathbb{P}(1 < X < 9)$的下界。
:::

::: exercise exr:exp-geometric-tail {level=2}
设$N$为一枚硬币第一次出现正面所需的抛掷次数，该硬币出现正面的概率为$q \in (0, 1]$。

1. 求 $\mathbb{P}(N \ge n)$，并利用 @prop:tail-formula 求 $\mathbb{E}[N]$。
2. 对整数$m \ge 1$，用尾部公式求$\mathbb{E}[\min(N, m)]$。
3. 兰兰不断掷硬币，直到第一次出现正面，但最多掷$m$次。当$q = \frac12$时，$m$至少为多少，才能使平均抛掷次数不少于$\mathbb{E}[N]$的$99\%$？
:::

::: exercise exr:exp-affine-variance {level=2}
1. 由@def:variance证明$\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$，不用公式$\mathbb{E}[X^2] - \mathbb{E}[X]^2$。
2. 某次考试的分数$X$的平均值为50，标准差为10。求数$a > 0$和$b$，使$aX + b$的平均值为100，标准差为15。
3. 设$\sigma_X > 0$。证明$Z = (X - \mu)/\sigma_X$的期望为0，方差为1。
:::

::: exercise exr:exp-empty-boxes {level=2}
把$n$个球放进$n$个盒子，每个球随机放进一个盒子，彼此独立。

1. 用指示变量证明空盒子的期望数为$n (1 - \frac1n)^n$。
2. 证明这个数除以$n$趋近于$\frac1e$。
3. 求恰好有一个球的盒子的期望数量。
:::

::: exercise exr:exp-best-constant {level=2}
设 $\mathbb{E}[X^2] < \infty$ 和 $\mu = \mathbb{E}[X]$。

1. 证明对每个数 $c$都成立 $\mathbb{E}[(X - c)^2] = \operatorname{Var}(X) + (\mu - c)^2$。
2. 可得，均值是$X$在均方误差意义下的最佳常数猜测。
3. 设$X$在$\{0, 1, 5\}$上均匀分布。比较用$\mu$猜测时与用中位数1猜测时的均方误差。
:::

::: exercise exr:exp-exponential-moments {level=2}
设$X$服从速率为$\lambda > 0$的指数分布。对$k$用归纳法并用分部积分，证明$\mathbb{E}[X^k] = \frac{k!}{\lambda^k}$对$k = 0, 1, 2, \ldots$成立。然后求第三阶中心矩$\mathbb{E}[(X - \frac1\lambda)^3]$。
:::

::: exercise exr:exp-running-means {level=2 compute=true}
本题使用了`examples/P1/runningmean`这个包。

1. 设$U$在$(0, 1)$上均匀分布。证明$\tan(\pi(U - \frac12))$的分布函数为$\frac12 + \frac1\pi \arctan x$，因此它服从柯西分布。
2. 编写程序，计算$10^6$个柯西分布样本和$10^6$个标准正态分布样本的部分均值。在$n = 10, 100, \ldots, 10^6$时打印出来，并与@sec:exp-densities中的表格比较。
3. 对两种分布，各做400组模拟，每组1000个样本，统计哪几组的最终均值落在$[-1, 1]$之外。解释统计结果。
:::

::: exercise exr:exp-lean-chebyshev {level=2 lean=true}
在Mathlib中，`X`在测度`P`下的期望是积分`P[X]`，方差是`variance X P`。条件`MemLp X 2 P`表示$\mathbb{E}[X^2] < \infty$。切比雪夫不等式是定理`ProbabilityTheory.meas_ge_le_variance_div_sq`。请完成证明。

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (X : Ω → ℝ) (hX : MemLp X 2 P) (t : ℝ) (ht : 0 < t) :
    P {ω | t ≤ |X ω - P[X]|} ≤ ENNReal.ofReal (variance X P / t ^ 2) := by
  sorry
```
:::

::: lean exr:exp-lean-chebyshev
:::

::: exercise exr:exp-jensen-cases {level=3}
在本章的两种情形下，不用@def:expectation-general证明@thm:jensen。

1. 设$X$是取离散值的随机变量，取值在开区间$I$中；$\varphi$在$I$上是凸函数，满足$\sum |x| \, p_X(x) < \infty$和$\sum |\varphi(x)| \, p_X(x) < \infty$。只用求和证明$\varphi(\mathbb{E}[X]) \le \mathbb{E}[\varphi(X)]$。
2. 对$X$进行密度处理，仅使用积分。
3. 设$\varphi$是严格凸函数。证明等号成立当且仅当$\mathbb{P}(X = \mathbb{E}[X]) = 1$。
:::

::: exercise exr:exp-cauchy-no-mean {level=3}
设$f(x) = \frac{1}{\pi(1 + x^2)}$为柯西密度。

1. 证明对每个$b > 0$成立$\int_{-b}^{b} x f(x) \, dx = 0$。
2. 证明当$b \to \infty$时，$\int_{-b}^{2b} x f(x) \, dx \to \frac{\ln 2}{\pi}$。
3. 对每个数$L$，找出一种让积分两端趋于无穷的方法，使积分趋于$L$。解释为什么这说明柯西分布没有期望值。
4. 证明 $\mathbb{E}[|X|^r] < \infty$ 对于 $0 < r < 1$。
:::

::: exercise exr:exp-lyapunov {level=3}
设$0 < r < s$，且设$\mathbb{E}[|X|^s] < \infty$。使用@thm:jensen与$\varphi(y) = y^{s/r}$对$(0, \infty)$进行推导，以证明
$$ \big(\mathbb{E}[|X|^r]\big)^{1/r} \le \big(\mathbb{E}[|X|^s]\big)^{1/s} . $$
注意情形 $\mathbb{P}(X = 0) > 0$。与 @prop:exp-lower-moments 比较。
:::

::: exercise exr:exp-tail-moments {level=3}
1. 设$N$的取值属于$\{0, 1, 2, \ldots\}$。证明$\mathbb{E}[N^2] = \sum_{n \ge 1} (2n - 1) \, \mathbb{P}(N \ge n)$。
2. 设$X \ge 0$具有分段连续的密度。证明：对$k \ge 1$，有$\mathbb{E}[X^k] = \int_0^\infty k x^{k-1} \, \mathbb{P}(X > x) \, dx$。
3. 利用第1部分，求一枚正面概率为$q$的硬币首次出现正面$N$的方差。
:::

::: exercise exr:exp-st-petersburg {level=4 source=feller1945}
在@sec:exp-tail的圣彼得堡游戏中，单局游戏的收益为$Y = 2^N$[@bernoulli1738]。设$S_n$为$n$个独立游戏的总收益。威廉·费勒于1945年证明：$\frac{S_n}{n \log_2 n} \to 1$依概率趋于1：对任意$\varepsilon > 0$，$\mathbb{P}\big(\big|\frac{S_n}{n \log_2 n} - 1\big| > \varepsilon\big) \to 0$。

1. 设$b_n = n \log_2 n$，并将每个收益在$b_n$处截断：当$Y \le b_n$时$Y' = Y$，否则$Y' = 0$。证明$n$个收益中至少有一个超过$b_n$的概率趋于0。
2. 证明 $\mathbb{E}[Y'] = \log_2 b_n + O(1)$ 和 $\operatorname{Var}(Y') \le \mathbb{E}[Y'^2] \le 2 b_n$。
3. 对截断收益之和$S_n'$使用切比雪夫不等式，并利用第7章中“独立随机变量的方差可以相加”这一结论，完成证明。
4. 这个结果说明了当你玩$n$局游戏时，每局的公平价格是多少？
:::

## 讨论

- 向你朋友解释：为什么对于一枚永远不会显示3.5的骰子，均值3.5仍然有意义？利用@fig:exp-balance中的天平图。
- 与同伴讨论：你愿意花20欧元玩一次圣彼得堡游戏吗？如果玩一百万局，且每局支付20欧元，你愿意吗？将你的答案与@sec:exp-tail中的三个答案进行比较。
- 向不懂概率的人解释“平均收入”和“典型收入”的区别。当一个亿万富翁搬进一个小镇时，哪一个变化更大？
- 找出新闻中仅以平均值报告的一个量。你需要了解它的哪些离散程度？利用切比雪夫不等式，说明在没有其他数据的情况下，平均值能告诉你什么。
- 小项目：收集100个等待时间（等公交车、等电梯或等网页加载的时间）。计算累计均值和标准差，画出累计均值关于$n$的图，并说明它是否趋于稳定。
