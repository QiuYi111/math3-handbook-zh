---
title: 比较估计量
---

本章开头展示了硬币参数$p$的三个估计量，它们的误差曲线互相交叉。这是常态，并非偶然。再看一个例子。设$\bar X$是来自正态样本的均值，$\operatorname{Var} \bar X = 1$，因此$\bar X \sim \mathcal{N}(\theta, 1)$，并设$0 < c < 1$。收缩估计量$c\bar X$把均值拉向 0，它的偏差为$(c - 1)\theta$，方差为$c^2$，所以
$$ \operatorname{MSE}_{c\bar X}(\theta) = c^2 + (1 - c)^2 \theta^2 . $$
在$\theta = 0$处，这是$c^2 < 1$，优于$\bar X$。对于大的$|\theta|$，它无界增长。曲线在1处穿过水平线，此时$(1 - c)^2\theta^2 = 1 - c^2$，即在$|\theta| = \sqrt{\frac{1 + c}{1 - c}}$：在$|\theta| = 3$处当$c = 0.8$，以及在$|\theta| = \sqrt3 \approx 1.73$处当$c = 0.5$。@fig:pest-mse-crossing展示了三条曲线。

::: figure fig:pest-mse-crossing {fig=p2-pest-mse-crossing width=0.75}
$\bar X$、$0.8 \bar X$和$0.5 \bar X$作为正态均值$\theta$的估计量，在$\operatorname{Var} \bar X = 1$情况下的均方误差。每个收缩估计量在$\theta = 0$附近优于$\bar X$，但在大$|\theta|$时表现变差。$0.8\bar X$的曲线在$\theta = \pm 3$处与直线相交。
:::

## 没有一个估计量在所有地方都是最好的。

有没有某个估计量$T^*$能在每一个$\theta$上都具有最小的均方误差？它必须优于常数$\theta_0$，该常数在$\theta_0$处误差为0，因此在$P_{\theta_0}$下以概率1满足$T^* = \theta_0$。在正态模型中，所有$P_\theta$的零集都相同，所以在每一个$P_\theta$下满足$T^* = \theta_0$，并且对任何其他$\theta_1$也满足$T^* = \theta_1$。因此在这个模型中，没有任何估计量能在每一个$\theta$上都是最优的。

有三条出路，每条路都通向统计学的一个部分。

1. 限制估计量的类别。在无偏估计量中，往往存在一个最优的估计量，正如@thm:pest-lehmann-scheffe所示。常数$\theta_0$被排除，因为它是有偏的。
2. 比较最坏情况。如果一个估计量在$\Theta$上的最大均方误差是最小的，就称它为极小极大估计量。开篇提出的第三个估计量$\frac{X + \sqrt n / 2}{n + \sqrt n}$，对$n = 10$的误差恒为$\frac{1}{4(\sqrt n + 1)^2} \approx 0.0144$，低于$\frac Xn$的最大误差$\frac{1}{4n} = 0.025$。它确实是极小极大估计量，P7 给出了证明所需的工具。
3. 比较平均值。为每个$\theta$赋予一个权重，并最小化$\operatorname{MSE}(\theta)$的加权平均值。这引出贝叶斯估计量，第7章在共轭先验中介绍，P7则一般性地讨论。

还有一种较弱的比较，不需要先做选择。如果另一个估计量$T'$对所有$\theta$都有$\operatorname{MSE}_{T'}(\theta) \le \operatorname{MSE}_T(\theta)$，且对某些$\theta$取严格不等式，就称估计量$T$为不可容许的。没有理由使用不可容许的估计量。由@prop:pest-s2-mse可知，在均方误差准则下，$S_n^2$对正态分布的方差是不可容许的，因为$\hat\sigma_n^2$在每一个$\sigma^2$处都更好。

## 相对效率

当两个相合估计量的误差都是$\frac{1}{\sqrt n}$阶时，我们对大的$n$比较它们的方差。假设$\operatorname{Var}_\theta T_{1,n} \approx \frac{v_1(\theta)}{n}$和$\operatorname{Var}_\theta T_{2,n} \approx \frac{v_2(\theta)}{n}$，且偏差很小。$T_2$相对于$T_1$的相对效率是
$$ e(T_2, T_1) = \frac{v_1(\theta)}{v_2(\theta)} . $$
它有一个直接的含义：$T_1$用$n$个观测值时，方差与$T_2$用$\frac{v_2}{v_1} n$个观测值时的方差大致相同。若$e = 0.5$，则要达到相同的精度，$T_2$所需的数据量是$T_1$的两倍。

经典例子是关于$\theta$对称的分布中，均值与中位数的比较。两者都估计中心$\theta$。均值的方差为$\frac{\sigma^2}{n}$。中位数需要用到极限定理。我们用 P1 中的依分布收敛（@def:convergence-in-distribution）。

::: proposition prop:pest-median-efficiency (中位数与均值) {lean="none: rests on prop:sdist-quantile-asymptotic"}
设$X_1, X_2, \dots$相互独立，分布函数为$F(x - \theta)$，其中$F$有密度$f$，该密度在 0 处连续且为正，并且$F(0) = \frac12$。设$\operatorname{Med}_n$是$n$为奇数时的样本中位数。则
$$ \sqrt n (\operatorname{Med}_n - \theta) \to \mathcal{N}\Big( 0, \frac{1}{4 f(0)^2} \Big) \quad \text{in distribution.} $$
如果该分布还有方差$\sigma^2$，那么中位数相对于均值的相对效率是$4 f(0)^2 \sigma^2$。对正态分布，它是$\frac2\pi \approx 0.64$；对密度为$\frac{1}{2b} e^{-|x|/b}$的拉普拉斯分布，它是 2。
:::

::: proof
我们可以取$\theta = 0$。设$n = 2m + 1$，并固定$x$。中位数至多为$\frac{x}{\sqrt n}$，当且仅当至少有$m + 1$个观测值不大于$\frac{x}{\sqrt n}$。这样的观测值个数$B_n$服从$\operatorname{Bin}(n, p_n)$，其中$p_n = F(\frac{x}{\sqrt n})$，所以
$$ P\big( \sqrt n \operatorname{Med}_n \le x \big) = P(B_n \ge m + 1) = 1 - P(B_n \le m) . $$
由于$f$在 0 处连续，$p_n = \frac12 + \frac{x}{\sqrt n}\big( f(0) + \varepsilon_n \big)$，其中$\varepsilon_n \to 0$。将$B_n$用其均值$np_n$和标准差$s_n = \sqrt{n p_n (1 - p_n)}$标准化，并令
$$ z_n = \frac{m - np_n}{s_n} = \frac{-\frac12 - x\sqrt n \, (f(0) + \varepsilon_n)}{s_n} , $$
于是，$P(B_n \le m)$就是标准化和至多为$z_n$的概率。

由于$\frac{s_n}{\sqrt n} \to \frac12$，得到$z_n \to -2 f(0) x$。Berry–Esseen 界（@prop:berry-esseen）对$B_n$中的$n$个伯努利项适用，每个项都属于$n$。对大$n$，比值$\frac{\rho}{\sigma^3} = \frac{p_n^2 + (1 - p_n)^2}{\sqrt{p_n(1 - p_n)}}$始终小于 3，因为$p_n \to \frac12$。所以
$$ \big| P(B_n \le m) - \Phi(z_n) \big| \le \frac{0.4748 \cdot 3}{\sqrt n} \to 0 . $$
因此$P(\sqrt n \operatorname{Med}_n \le x) \to 1 - \Phi(-2f(0)x) = \Phi(2 f(0) x)$，它就是$\mathcal{N}(0, \frac{1}{4f(0)^2})$在$x$处的分布函数。

方差$\frac{\sigma^2}{n}$与$\frac{1}{4 f(0)^2 n}$之比为$4 f(0)^2 \sigma^2$。对$\mathcal{N}(0, \sigma^2)$，$f(0) = \frac{1}{\sqrt{2\pi}\sigma}$，效率为$\frac{4\sigma^2}{2\pi\sigma^2} = \frac2\pi$。对拉普拉斯分布，$f(0) = \frac{1}{2b}$且$\sigma^2 = 2b^2$，所以效率为$4 \cdot \frac{1}{4b^2} \cdot 2b^2 = 2$。
:::

在正态分布中，中位数大约需要$\frac{\pi}{2} \approx 1.57$倍的观测值才能达到均值的精度。在拉普拉斯分布中，由于尾部更重，仅需一半的观测值。@fig:pest-mean-median展示了学生$t$分布中具有$\nu$个自由度时的效率，该定义见第二章。对于$\nu = 3$，中位数表现更好，其效率约为1.62。对于柯西分布，$t$分布具有$\nu = 1$，均值根本没有方差：$\bar X_n$相当于单个观测值的柯西分布，它是不一致的，而中位数是稳定的。

::: figure fig:pest-mean-median {fig=p2-pest-mean-median width=0.75}
学生$t$分布（自由度为$\nu = 3, \dots, 30$）中，中位数相对于均值的相对效率$4 f(0)^2 \sigma^2$。在值为 1 的直线之上，中位数更好。各点从$\nu = 3$处的约 1.62 向正态分布的值$\frac2\pi \approx 0.64$（虚线）下降。
:::

## 高效还是抗干扰

均值是正态分布中心的最佳无偏估计量（@ex:pest-umvu-cases）。在正态分布下，中位数损失约三分之一的信息，但它抗干扰。一个极端值可以让均值偏移任意远，但它最多把中位数移到相邻的观测值。当尾部较重，或少数数值可能出错时，中位数更好。第 1 章的截尾均值（@def:desc-trimmed-mean）介于两者之间。

选择取决于我们对数据的看法，这又是模型的问题（@pit:pest-model-assumption）。P7 研究在一整类模型上都保持高效的估计量。

::: pitfall pit:pest-efficiency-asymptotic (相对效率是大样本下的度量)
效率$\frac2\pi$是当$n \to \infty$时的极限。对小样本，方差的精确比值不同。对大小为 3 的正态样本，中位数的方差为$0.449\,\sigma^2$，均值为$0.333\,\sigma^2$，所以比值为$0.74$，而不是$0.64$。对大小为 11 的样本，比值为$0.66$。对小样本，可以用 Go 包中的`MonteCarlo`和估计量`Median`做模拟。
:::

::: check chk:pest-comparison
1. 对于$\bar X \sim \mathcal{N}(\theta, 1)$，在$\theta$处，$0.9\bar X$的均方误差小于$\bar X$吗？
2. 101个正态观测值的样本中位数的方差大约与多少个观测值的均值的方差相同？
3. 求对数分布的相对效率，其中中位数相对于均值，分布指定为$F(x) = \frac{1}{1 + e^{-x}}$，其方差为$\frac{\pi^2}{3}$。
:::
