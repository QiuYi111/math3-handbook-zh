---
title: 练习
---

::: exercise exr:rv-cdf-die {level=1}
设$X$为公平骰子显示的数字。

1. 求$F_X(x)$（对所有实数$x$），并画出它的图像。
2. 利用$F_X$求$\mathbb{P}(2 < X \le 4)$、$\mathbb{P}(X < 3.5)$和$\mathbb{P}(X \ge 5)$。
3. 求$Y = \lvert X - 3 \rvert$的概率质量函数及分布函数。
:::

::: exercise exr:rv-density-constant {level=1}
设$f(x) = c x^2$（当$0 \le x \le 2$时），其他地方令$f(x) = 0$。

1. 求常数$c$，使得$f$为概率密度函数。
2. 求随机变量 $X$ 的分布函数 $F$。
3. 求$\mathbb{P}(X > 1)$、$\mathbb{P}(X = 1)$以及$X$的中位数。
:::

::: exercise exr:rv-events-preimage {level=1}
掷一枚均匀的骰子，即$\Omega = \{1, 2, \ldots, 6\}$上取均匀概率，并令$X(\omega) = (\omega - 3)^2$。

1. 列出 $X$ 的取值，并求其概率质量函数。
2. 将事件$\{X \le 1\}$、$\{X = 4\}$和$\{X \in (0.5, 5)\}$写成$\Omega$的子集，并求它们的概率。
3. 找出一个 Borel 集$B$，使得$\{X \in B\} = \{1, 5\}$。是否存在 Borel 集$B$，使得$\{X \in B\} = \{1\}$？
:::

::: exercise exr:rv-cdf-check {level=1}
下列函数中哪些是分布函数？对于每一个是分布函数的函数，找出其跳跃点，并说明它是否具有概率密度。

1. $F(x) = \frac{1}{1 + e^{-x}}$.
2. 当$x \le 0$时$F(x) = 0$，当$x > 0$时$F(x) = 1$。
3. $F(x) = \frac12 + \frac{1}{\pi} \arctan x$.
4. 当$x < 0$时$F(x) = 0$，当$0 \le x < 1$时$F(x) = \frac{1 + x}{4}$，当$x \ge 1$时$F(x) = 1$。
5. $F(x) = e^{-e^{-x}}$.
:::

::: exercise exr:rv-pmf-constant {level=1}
设$p(k) = \frac{c}{k(k + 1)}$（当$k = 1, 2, 3, \ldots$时）。

1. 求$c$，使得$p$成为概率质量函数。使用$\frac{1}{k(k+1)} = \frac1k - \frac{1}{k+1}$。
2. 设随机变量$X$的概率质量函数为$p$，求$\mathbb{P}(X \ge n)$（对每个$n \ge 1$）。
3. 求满足$\mathbb{P}(X \le n) \ge 0.99$的最小$n$。
:::

::: exercise exr:rv-linear-density {level=2}
设$X$的分布函数为$F_X$，并设$Y = aX + b$，其中$a < 0$。

1. 证明$F_Y(y) = 1 - \mathbb{P}\big(X < \frac{y - b}{a}\big)$，并用$F_X$和左极限把它写出来。
2. 设$X$有连续密度$f_X$。证明对任意$a \ne 0$，$f_Y(y) = \frac{1}{\lvert a \rvert} f_X\big(\frac{y - b}{a}\big)$是$Y$的密度。
3. 若对所有$x$都有$f(-x) = f(x)$，则称密度$f$是对称的。证明这时$X$和$-X$同分布。
:::

::: exercise exr:rv-square-density {level=2}
设$X$的密度为$f_X$，在$\mathbb{R}$上连续，且$Y = X^2$。

1. 证明当$y \ge 0$时$F_Y(y) = F_X(\sqrt y) - F_X(-\sqrt y)$。
2. 证明$Y$具有密度
$$ f_Y(y) = \frac{f_X(\sqrt y) + f_X(-\sqrt y)}{2 \sqrt y} \quad \text{for } y > 0 , $$
以及当$y \le 0$时$f_Y(y) = 0$。检验它是否与@ex:rv-square一致。
3. 求$T^2$的概率密度，其中$T$服从速率为1的指数分布。这里$f_T$在0处有跳跃；解释为什么第2部分的公式对$y > 0$仍然成立。
:::

::: exercise exr:rv-max-uniforms {level=2}
设$U_1, \ldots, U_n$是相互独立的随机变量，每个都在$[0, 1]$上均匀分布；并设$M = \max(U_1, \ldots, U_n)$和$L = \min(U_1, \ldots, U_n)$。

1. 证明 $\{M \le x\} = \{U_1 \le x\} \cap \cdots \cap \{U_n \le x\}$，求出 $F_M$ 和 $M$ 的密度。
2. 求$F_L$以及$L$的密度。利用$\{L > x\}$。
3. 对于$n = 10$，求$\mathbb{P}(M > 0.9)$和$\mathbb{P}(L > 0.1)$。
4. 画出$n = 1, 2, 5$时$M$的密度图像。当$n$增大时，概率向哪里移动？
:::

::: exercise exr:rv-products {level=2}
设$X$和$Y$是同一个概率空间上的随机变量。

1. 证明$X^2$是随机变量：把$\{X^2 \le y\}$写成形如$\{X \le x\}$和$\{X < x\}$的事件的组合。
2. 证明$XY$是随机变量。利用$XY = \frac14 \big( (X + Y)^2 - (X - Y)^2 \big)$和@prop:rv-sums。
3. 设对所有$\omega$都有$Y(\omega) \ne 0$。证明$X / Y$是随机变量。
:::

::: exercise exr:rv-broken-stick {level=2}
一根长度为1的木棒在$U$处断裂，该点在$[0, 1]$上均匀分布。设$S$为较短的一段长度，$L = 1 - S$为较长的一段长度。

1. 证明$S$在$[0, \frac12]$上是均匀分布的，且$L$在$[\frac12, 1]$上是均匀分布的。
2. 求比值$R = S / L$的分布函数及其密度。
3. 求$R$的中位数。它是否等于$S$的中位数与$L$的中位数的比值？
:::

::: exercise exr:rv-lean-cdf-limits {level=2 lean=true}
在 Mathlib 中，$\mathbb{R}$ 上的概率是一个带有实例 `IsProbabilityMeasure μ` 的测度 `μ : Measure ℝ`，其分布函数为 `ProbabilityTheory.cdf μ`。证明下面两个命题。第一个是 @thm:cdf-properties 的第 3 部分；请查阅 `ProbabilityTheory.tendsto_cdf_atTop` 和 `ProbabilityTheory.tendsto_cdf_atBot`。对于第二个命题，使用第一个极限与 1 的邻域。

```lean
open MeasureTheory ProbabilityTheory Filter Topology

example (μ : Measure ℝ) [IsProbabilityMeasure μ] :
    Tendsto (cdf μ) atTop (𝓝 1) ∧ Tendsto (cdf μ) atBot (𝓝 0) := by
  sorry

example (μ : Measure ℝ) [IsProbabilityMeasure μ] :
    ∃ x : ℝ, 1 / 2 < cdf μ x := by
  sorry
```

本章的哪一个定理说明第二句话中的点$x$是中位数$F^{-1}(\frac12)$的上界？
:::

::: lean exr:rv-lean-cdf-limits
:::

::: exercise exr:rv-ecdf-compute {level=2 compute=true}
编写一个程序，绘制$n$的等待时间，并利用分位数变换得到分布函数$F(x) = 1 - e^{-x}$，计算其经验分布函数到$F$的距离$D_n = \sup_x \lvert F_n(x) - F(x) \rvert$。

1. 计算 $D_n$ 和 $\sqrt{n} \, D_n$ 对于 $n = 10, 100, \ldots, 10^5$。与 @sec:rv-quantiles 表中的数据比较。
2. 故意出错：用$-\frac12 \ln(1 - u)$代替$-\ln(1 - u)$。当$n$增大时，$D_n$会发生什么变化？用手算求它的极限。
3. 评估$F_n - F$只需在样本点及其左侧相邻点处进行即可。
:::

::: exercise exr:rv-cdf-determines {level=3}
令 $X$ 和 $Y$ 具有相同的分布函数 $F$。

1. 证明每个区间 $I$ 的 $\mu_X(I) = \mu_Y(I)$，无论区间是有界还是无界，是开区间、闭区间还是半开半闭区间。使用 @sec:rv-distribution-functions 中区间公式。
2. 证明对每个有限区间的并集$A$，都有$\mu_X(A) = \mu_Y(A)$。
3. 利用概率的连续性，可得$\mu_X(O) = \mu_Y(O)$对每个开集$O \subseteq \mathbb{R}$成立。
:::

::: exercise exr:rv-probability-integral {level=3}
设$X$具有连续分布函数$F$。

1. 证明对每个$u \in (0, 1)$成立$\mathbb{P}(F(X) \le u) = u$。提示：设$x$为满足$F(x) = u$的最大点。
2. 可得$F(X)$在$[0, 1]$上是一致的。
3. 设$X$为投掷一枚公平硬币时出现正面的次数，其中$X = 1$表示正面，$X = 0$表示反面。求$F(X)$的分布，并证明它不是均匀分布。
:::

::: exercise exr:rv-jumps-countable {level=3}
设$F$为一个分布函数。

1. 证明对每一个$n \ge 1$，$F$至多有$n$个跳跃大小超过$\frac1n$。
2. 可得函数$F$不连续的点的集合是有限或可数的。
3. 给出一个跳跃点位于所有有理数上的分布函数。
:::

::: exercise exr:rv-halflines-other {level=3}
设$(\Omega, \mathcal{F})$为一个可测空间，$X : \Omega \to \mathbb{R}$为一个函数。

1. 证明$X$是可测的当且仅当$\{X < x\} \in \mathcal{F}$对每个$x \in \mathbb{R}$成立。
2. 用$\{X > x\}$代替$\{X < x\}$进行说明。
3. 证明只要知道每个有理数$q$对应的$\{X \le q\} \in \mathcal{F}$就足够了。
:::

::: exercise exr:rv-quantile-properties {level=3}
设$F$为一个分布函数，其分位数函数为$F^{-1}$。

1. 证明$F^{-1}$是非减且从左连续的。
2. 证明对每个$x$，当$0 < F(x) < 1$成立时，有$F^{-1}(F(x)) \le x$，并找出一个不等式严格成立的例子。
3. 证明：对所有 $u \in (0, 1)$，$F(F^{-1}(u)) = u$成立当且仅当 $F$连续。
4. 设$X$的分布函数为$F$。证明$\mathbb{P}(F^{-1}(F(X)) = X) = 1$。
:::

::: exercise exr:rv-cantor {level=4 source=cantor1884}
永远抛一枚公平硬币，如@thm:cp-coin-tossing所示。若第$k$次抛掷是正面，则定义$B_k = 1$；否则定义$B_k = 0$，并设
$$ X = \sum_{k=1}^{\infty} \frac{2 B_k}{3^k} . $$
点 $X$ 的三位制数字为 0 和 2，由硬币决定。

1. 证明$X$是取值于$[0, 1]$的随机变量。
2. 设$C_n$是从$[0, 1]$中每次去掉中间三分之一、经过$n$步后剩下的$2^n$个长为$3^{-n}$的闭区间的并。证明对每个$n$，都有$\mathbb{P}(X \in C_n) = 1$。
3. 证明每个 $x$ 对应的 $\mathbb{P}(X = x) = 0$，因此 $F_X$ 是连续的。
4. 证明$X$不存在密度。提示：若$f$是密度，则将$\int_{C_n} f$与$C_n$的总长度$(\frac23)^n$比较。
5. 证明$F_X$是@fig:rv-cantor的函数：对于$x = \sum_k 2 b_k 3^{-k}$在$b_k \in \{0, 1\}$下，$F_X(x) = \sum_k b_k 2^{-k}$。
:::

## 谈谈它

- 随机变量既不随机，也不是变量。向一位懂函数的朋友解释这个名称，并说明它“随机”在哪里。
- 两位学生回答“两个骰子点数之和的分布是什么？”这个问题。一位绘制了一个包含11个概率的表格，另一位绘制了一个分段函数图。这两个答案都是完整的吗？哪一个用于求$\mathbb{P}(S \le 7)$，哪一个用于求$\mathbb{P}(S = 7)$？
- 康托分布是连续的，但没有密度函数。对于应用而言，这样的分布存在是否重要？想想计算机以有限位数存储测量值的情况。
- 分位数变换可将一个均匀分布的数值转换为符合任意分布的数值。为何程序仍对某些分布采用其他方法？想想那些分位函数没有解析表达式的分布。
