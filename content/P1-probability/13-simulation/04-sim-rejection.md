---
title: 拒绝采样
---

逆变换需要分位函数，但许多分布没有可用形式的分位函数。$\operatorname{Beta}(2, 4)$分布的密度为多项式$20 x (1 - x)^3$，但其分布函数是五次多项式，其反函数没有公式。拒绝采样只需要密度函数，再加一个在其上方的较简单分布。

## 采样器

设$f$为要生成的密度，即目标密度；设$g$为可采样的密度，即提议密度。假设存在常数$M$，使得
$$ f(x) \le M g(x) \quad \text{for all } x . $$ {#eq:sim-envelope}
函数$M g$是包络。由于$f$与$g$的积分都为1，故$M \ge 1$，且等号仅在$M = 1$时成立，此时$f = g$。

::: definition def:rejection-sampler (拒绝采样器)
设$f$、$g$和$M$满足@eq:sim-envelope。针对$f$、以$g$为提议分布的**拒绝采样器**重复以下步骤：以密度$g$抽取$Y$，并抽取$V$，使其在$[0, 1]$上均匀分布，且与$Y$及此前所有抽取独立。若$V M g(Y) \le f(Y)$，则接受并返回$X = Y$；否则拒绝并重新开始。停机时间$N$是直到第一次接受为止的轮数。
:::

::: lean def:rejection-sampler
:::

点$(Y, V M g(Y))$在$M g$下方均匀分布：其第一个坐标的密度为$g$，在给定第一个坐标时，高度在$M g(Y)$内均匀分布。该检验保留$f$下方的点。这些点在$f$下方均匀分布，并且在$f$下方均匀分布的点，其第一个坐标的密度为$f$。图@fig:rejection显示了这些点。

::: figure fig:rejection {fig=p1-rejection width=1}
对$\operatorname{Beta}(2, 4)$进行拒绝采样，其中$f(x) = 20 x (1 - x)^3$，提议分布是$g = 1$上的均匀密度$[0, 1]$，取$M = 2.109375$为$f$的最大值。（a）抽取600个提议$(Y, V M)$。$f$下方的279个点被接受（实心），其余被拒绝（空心）。期望接受数为$600 / M \approx 284$。（b）接受$10^4$个提议的取值直方图，并与$f$比较。
:::

## 正确性与成本

::: theorem thm:rejection-correct (拒绝采样是正确的)
设$f$、$g$和$M$满足@eq:sim-envelope，运行拒绝采样器。则：

1. 每轮以概率$\frac1M$被接受，且$N$服从参数为$\frac1M$的几何分布。因此$\mathbb{E}[N] = M$。
2. 输出$X$的密度为$f$。
3. $X$和$N$是独立的。
:::

::: proof
考虑一轮，抽取$Y$和$V$。令$a(y) = f(y) / (M g(y))$，其中$g(y) > 0$；令$a(y) = 0$，其中$g(y) = 0$。由@eq:sim-envelope，$0 \le a(y) \le 1$，且当$g(y) = 0$时$f(y) = 0$。当$V \le a(Y)$时，该轮被接受。由@thm:independence-product-density，$(Y, V)$的联合密度为$g(y)$，其中$y \in \mathbb{R}$且$0 \le v \le 1$。因此，对每个$x$，
$$ \mathbb{P}(Y \le x, \ V \le a(Y)) = \int_{-\infty}^{x} \int_0^{a(y)} g(y) \, dv \, dy = \int_{-\infty}^{x} g(y) a(y) \, dy = \frac1M \int_{-\infty}^{x} f(y) \, dy = \frac{F(x)}{M} , $$ {#eq:sim-accept-joint}
其中$F$是$f$的分布函数。当$x \to \infty$时，一轮被接受的概率为$\frac1M$。

各轮使用相互独立的抽取，因此是独立试验，每次成功的概率为$\frac1M$。停机时间$N$是第一次成功所在轮数，它是参数为$\frac1M$的几何分布随机变量（@def:geometric），均值为$M$（@prop:dl-geometric-mean-variance）。这是第1部分。

对于第2和第3部分，事件$\{N = k, X \le x\}$表示第$1$轮到第$k - 1$轮都拒绝，第$k$轮接受且$Y_k \le x$。由独立性及@eq:sim-accept-joint，
$$ \mathbb{P}(N = k, \ X \le x) = \Big( 1 - \frac1M \Big)^{k-1} \frac{F(x)}{M} = \mathbb{P}(N = k) \, F(x) . $$
对$k \ge 1$求和：$\mathbb{P}(X \le x) = F(x)$，这就是第2部分。于是最后一个式子为$\mathbb{P}(N = k, X \le x) = \mathbb{P}(N = k) \mathbb{P}(X \le x)$，这正是$N$与$X$的独立性（@thm:jd-independence-criterion）。
:::

::: lean thm:rejection-correct
:::

::: algorithm alg:rejection (拒绝抽样)
输入：目标密度$f$，带采样器的提议密度$g$，以及满足$f \le M g$的$M$。输出：$f$的一个样本，以及轮数。

1. 对于$k = 1, 2, \dots$：
2. | 从$g$抽取$Y$，并从$[0, 1)$上均匀抽取$V$。
3. | 若 $V M g(Y) \le f(Y)$，返回 $Y$ 和 $k$。
:::

::: lean alg:rejection
:::

包的Go函数`Reject`是该算法。它将测试写成$V M g(Y) \le f(Y)$，不包含除法，因此当$g(Y)$较小时或为0时，测试依然有效。

## 最佳包络

由第1部分，平均成本为$M$轮。因此最佳常数是最小的那个，即$M = \sup_x f(x)/g(x)$，而好的提议分布的形状应接近$f$的形状。

::: example ex:sim-normal-rejection (例题：用指数分布抽取正态样本)
半正态密度$f(x) = \sqrt{2/\pi} \, e^{-x^2/2}$在$x \ge 0$上的分布，是标准正态$Z$取绝对值后的分布$|Z|$。取$x \ge 0$上的提议分布$g(x) = e^{-x}$，它可用逆变换法采样。比值
$$ \frac{f(x)}{g(x)} = \sqrt{\frac2\pi} \, e^{x - x^2/2} = \sqrt{\frac2\pi} \, e^{\frac12} \, e^{-(x - 1)^2/2} $$
在$x = 1$处最大，因此$M = \sqrt{2e/\pi} \approx 1.3155$。检验为$V \le e^{-(Y - 1)^2/2}$。然后随机取正号$+$或负号$-$，两者概率各为$\frac12$，把$|Z|$变成$Z$。接受率为$1/M \approx 0.760$。用该包检验，在$10^5$个样本中发现$0.7590$，这些样本通过了@sec:sim-testing对$\Phi$的检验。
:::

当$f$只确定到常数倍时，拒绝采样仍然适用。设$\tilde f = c f$，其中$c > 0$未知，并设$\tilde f \le \tilde M g$。检验$V \tilde M g(Y) \le \tilde f(Y)$就是@def:rejection-sampler与$M = \tilde M / c$的检验，因此采样器是正确的。只有成本$\tilde M / c$未知，运行一次即可测出。@sec:sim-metropolis用马尔可夫链处理这类密度。

## 均匀点与维度的代价

要在盒子$B$内的区域$A$中抽取均匀点，就在$B$中不断抽取均匀点，直到有一个落在$A$中。这就是拒绝采样，其中$f$和$g$分别是$A$和$B$上的均匀密度，且$M = \operatorname{vol}(B) / \operatorname{vol}(A)$。

在高维中，同样的想法会失效。对于立方体$[-1, 1]^{10}$中的单位球，接受率约为$0.0025$，而在20维时约为$2.5 \cdot 10^{-8}$，因为立方体的大部分体积位于角落。@sec:sim-metropolis的 Metropolis 算法是通常的解决办法。

::: pitfall pit:sim-wrong-envelope (包络过低)
若$f(x) > M g(x)$在某些点成立，采样器仍会运行并返回数值，但其分布是错的。在这些点上，接受概率被截断为1，输出的密度与$\min(f, M g)$成正比。程序不会给出任何错误提示。请通过证明来检查@eq:sim-envelope，或至少在细网格上计算$\sup f / g$来检查，并按@sec:sim-testing的方法检验输出。
:::

::: check chk:sim-rejection
1. 一个拒绝采样器平均每10个提议中接受4个。$M$是多少？一个样本需要超过3轮的概率是多少？
2. 使用均匀提议分布，求$f(x) = 6x(1 - x)$在$[0, 1]$上的最佳$M$。
3. 当$f$的取值大于1时，采样器为什么不能使用$V \le f(Y)$，其中$V$在$[0, 1]$上均匀分布？
:::
