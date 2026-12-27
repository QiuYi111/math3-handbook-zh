---
title: Rao-Blackwell 和 Lehmann-Scheffé
---

一个帮助台随机接收来电，不同分钟内的来电次数相互独立，且都服从分布$\operatorname{Poisson}(\lambda)$。汤姆想求某一分钟没有来电的概率，即$g(\lambda) = P_\lambda(X = 0) = e^{-\lambda}$。他记录了$n$分钟的来电次数$X_1, \dots, X_n$。一种粗糙的无偏估计只看了第一分钟：
$$ \delta = 1\{X_1 = 0\} , \qquad E_\lambda \delta = P_\lambda(X_1 = 0) = e^{-\lambda} . $$
它是无偏的，但只取 0 和 1 两个值，并且忽略了$n - 1$分钟的数据。它的方差是$e^{-\lambda}(1 - e^{-\lambda})$，不随$n$增大而减小。

## 对充分统计量进行条件化

设$T$是$\theta$的充分统计量，又设$\delta$是$g(\theta)$的任意估计量，且对$E_\theta \delta^2 < \infty$。令
$$ \delta^*(T) = E_\theta(\delta \mid T) . $$
一般来说，在$P_\theta$下的条件期望依赖于$\theta$。这里并不依赖，因为给定$T$时数据的条件分布对所有$\theta$（@def:pest-sufficient）都相同。所以$\delta^*$仅是数据的函数：它是一个估计量。

::: theorem thm:pest-rao-blackwell (Rao-Blackwell 定理)
设$T$为充分统计量，设$\delta$为$g(\theta)$的估计量，且对所有$\theta$有$E_\theta \delta^2 < \infty$，并设$\delta^* = E(\delta \mid T)$。则对任意$\theta$：

1. $E_\theta \delta^* = E_\theta \delta$，所以$\delta^*$与$\delta$具有相同的偏倚；
2. $\operatorname{MSE}_{\delta^*}(\theta) = \operatorname{MSE}_\delta(\theta) - E_\theta \operatorname{Var}_\theta(\delta \mid T) \le \operatorname{MSE}_\delta(\theta)$;
3. 当且仅当在$P_\theta$下，$\delta = \delta^*$以概率1成立时，等式在2中成立。
:::

::: proof
固定$\theta$。由塔式法则（@thm:tower-rule）得$E_\theta \delta^* = E_\theta E_\theta(\delta \mid T) = E_\theta \delta$，其值为 1。再由条件方差公式（@thm:total-variance）：
$$ \operatorname{Var}_\theta \delta = E_\theta \operatorname{Var}_\theta(\delta \mid T) + \operatorname{Var}_\theta E_\theta(\delta \mid T) = E_\theta \operatorname{Var}_\theta(\delta \mid T) + \operatorname{Var}_\theta \delta^* . $$
由于$\delta$和$\delta^*$有相同的偏差，@thm:pest-bias-variance就把方差的相等式化为式 2 中均方误差的相等式。项$\operatorname{Var}_\theta(\delta \mid T) = E_\theta\big( (\delta - \delta^*)^2 \mid T \big)$非负（@def:conditional-variance），因此不等式成立。等号成立意味着$E_\theta(\delta - \delta^*)^2 = 0$，所以$\delta = \delta^*$以概率 1 成立。
:::

::: lean thm:pest-rao-blackwell
:::

这是**拉奥-布莱克威尔定理**，源自C. R. 拉奥（1945）和戴维·布莱克威尔（1947）。

::: example ex:pest-poisson-rao-blackwell
在泊松模型中，$T = X_1 + \dots + X_n$是充分统计量（@ex:pest-poisson-sufficient）。给定$T = t$时，这些计数在$n$分钟中的分布，就如同$t$个球随机落入$n$个盒子。因此，在$T = t$给定的条件下，$X_1$服从分布$\operatorname{Bin}(t, \frac1n)$（@def:binomial）。并且
$$ \delta^*(t) = P(X_1 = 0 \mid T = t) = \Big( 1 - \frac1n \Big)^t . $$
改进后的估计量是$(1 - \frac1n)^T$。取$s = 1 - \frac1n$和$T \sim \operatorname{Poisson}(n\lambda)$时，由公式$E s^T = e^{n\lambda(s - 1)}$得$E_\lambda \delta^* = e^{-\lambda}$，这与定理的结论一致，而且
$$ E_\lambda (\delta^*)^2 = E_\lambda \big( s^2 \big)^T = e^{n\lambda(s^2 - 1)} = e^{-2\lambda + \lambda/n} , \qquad \operatorname{Var}_\lambda \delta^* = e^{-2\lambda} \big( e^{\lambda/n} - 1 \big) . $$
利用$n = 10$和$\lambda = 1$，粗略估计量的方差为$e^{-1}(1 - e^{-1}) \approx 0.2325$，改进后的估计量方差为$e^{-2}(e^{0.1} - 1) \approx 0.01423$，约小16倍。@fig:pest-rao-blackwell展示了两种抽样规律。由于$n \to \infty$、$n \operatorname{Var}_\lambda \delta^* \to \lambda e^{-2\lambda}$，误差呈$\frac{1}{\sqrt n}$下降。
:::

::: figure fig:pest-rao-blackwell {fig=p2-pest-rao-blackwell width=1}
当$n = 10$和$\lambda = 1$时，泊松计数的$e^{-\lambda}$的两个无偏估计量的抽样规律。原始估计量$1\{X_1 = 0\}$（灰色）只取 0 和 1。它的拉奥-布莱克威尔版本$(1 - \frac{1}{10})^T$（彩色）取值为$0.9^t$，接近目标值$e^{-1} \approx 0.37$（虚线）。
:::

## 完全统计量与最优无偏估计量

拉奥-布莱克威尔定理能改进一个估计量，但从不同的起点出发，可能得到$T$的不同函数。要证明所得结果是最优的，我们需要$T$的一个性质，使得它只有一个无偏函数。

::: definition def:pest-complete (完全统计量)
一个统计量$T$是该模型的**完备统计量**，当且仅当，对于每一个函数$\phi$，若对所有$\theta$都有$E_\theta |\phi(T)| < \infty$，则该函数恒为零。
$$ E_\theta \phi(T) = 0 \ \text{ for all } \theta \in \Theta \quad \text{implies} \quad P_\theta\big( \phi(T) = 0 \big) = 1 \ \text{ for all } \theta \in \Theta . $$
:::

::: lean def:pest-complete
:::

因此，除了常数 0 以外，$T$的任何函数都不是 0 的无偏估计量。等价地说，$T$的两个函数如果都是同一$g(\theta)$的无偏估计，则它们以概率 1 相同，因为它们的差是 0 的无偏估计。

::: example ex:pest-complete-cases
1. 泊松分布。$T = \sum_i X_i$服从分布$\operatorname{Poisson}(n\lambda)$。若对所有$\lambda > 0$有$E_\lambda \phi(T) = e^{-n\lambda} \sum_t \phi(t) \frac{(n\lambda)^t}{t!} = 0$，则幂级数$\sum_t \phi(t) \frac{n^t}{t!} \lambda^t$在$(0, \infty)$上恒为 0。所以它的所有系数都为 0，即对每个$t$有$\phi(t) = 0$。因此统计量$T$是完全的。
2. 在$(0, \theta)$上均匀分布。$M_n$的概率密度为$n m^{n-1} \theta^{-n}$。若$\int_0^\theta \phi(m) m^{n-1} \, dm = 0$对每一个$\theta > 0$成立，且$\phi$连续，则$\theta$中的导数给出$\phi(\theta) \theta^{n-1} = 0$，因此$\phi = 0$。若不连续，则对几乎所有的$\theta$仍成立，且$M_n$是完备的。
3. 不完全。对于伯努利样本，当$n = 2$时，全部数据$(X_1, X_2)$是充分的，但$\phi(X_1, X_2) = X_1 - X_2$对每个$p$的均值都为 0，而它并不恒等于 0。
:::

对于指数族，有一个一般性结论。如果一个$k$参数族的自然参数空间包含$\mathbb{R}^k$的一个开集，则@prop:pest-expfam-sufficient的和向量是完备的[@lehmann1998，第1.6节]。这涵盖了伯努利、泊松、指数、正态和伽马分布的@ex:pest-expfam-cases模型。

一个无偏估计量$\delta^*$是$g(\theta)$的**最小方差无偏估计量**，当对$\operatorname{Var}_\theta \delta^* \le \operatorname{Var}_\theta \delta$中的每一个无偏估计量$\delta$of$g(\theta)$以及每一个$\theta \in \Theta$都成立。许多书籍称其为“一致最小方差无偏估计量”，或简称UMVU，因为不等式在每个$\theta$处都成立。

::: theorem thm:pest-lehmann-scheffe (莱姆曼-谢夫定理)
设$T$为完全充分统计量，$\psi(T)$为$g(\theta)$的无偏估计量，且对所有$\theta$有$E_\theta \psi(T)^2 < \infty$。则$\psi(T)$是$g(\theta)$的最小方差无偏估计量，并且是唯一的：任何在每个$\theta$处方差都相同的无偏估计量，都与$\psi(T)$以概率 1 相等。
:::

::: proof
设$\delta$是$g(\theta)$的任意无偏估计量，且方差有限，令$\delta^* = E(\delta \mid T)$为$T$的函数。由@thm:pest-rao-blackwell，$\delta^*$是无偏的，且$\operatorname{Var}_\theta \delta^* \le \operatorname{Var}_\theta \delta$成立。$\delta^*$和$\psi(T)$都是$T$的无偏函数，所以对所有$\theta$有$E_\theta\big( \delta^* - \psi(T) \big) = 0$。由完备性得，$\delta^* = \psi(T)$以概率 1 成立。因此对每个$\theta$有$\operatorname{Var}_\theta \psi(T) = \operatorname{Var}_\theta \delta^* \le \operatorname{Var}_\theta \delta$。若对每个$\theta$都取等号，则由@thm:pest-rao-blackwell的第 3 部分得，$\delta = \delta^* = \psi(T)$以概率 1 成立。
:::

::: lean thm:pest-lehmann-scheffe
:::

该定理（@lehmann1950）给出了一个方法：先找一个完全充分统计量$T$，再解$E_\theta \psi(T) = g(\theta)$，或者对任意无偏估计量关于$T$取条件期望。

::: example ex:pest-umvu-cases
1. 泊松分布。$(1 - \frac1n)^T$是$e^{-\lambda}$的最小方差无偏估计量，$\bar X_n = \frac Tn$是$\lambda$的最小方差无偏估计量。
2. 均匀分布。$\frac{n+1}{n} M_n$是完全充分统计量$M_n$的无偏函数，所以它是$\theta$的最小方差无偏估计量。特别地，它优于$2\bar X_n$，正如@prop:pest-uniform-max直接计算所得。
3. $(\sum_i X_i, \sum_i X_i^2)$是完备且充分的，而$\bar X_n$和$S_n^2$是它的无偏函数。因此$\bar X_n$是$\mu$的最小方差无偏估计量，$S_n^2$是$\sigma^2$的最小方差无偏估计量。
:::

::: check chk:pest-rao-blackwell
1. 对于伯努利样本，从$\delta = X_1$出发，关于$T = \sum_i X_i$取条件期望。$E(X_1 \mid T)$等于什么？
2. 对于伯努利样本，若$n \ge 2$成立，则可证明$\frac{T(T - 1)}{n(n - 1)}$是$p^2$的无偏估计量。为何它是方差最小的无偏估计量？
3. 用$n = 10$个泊松分钟和$T = 4$次呼叫，计算$(1 - \frac1n)^T$和$e^{-\bar X_n}$。
:::
