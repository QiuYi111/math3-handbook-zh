---
title: 正态样本
---

我们现在可以证明@fig:sdist-opening左栏所体现的事实。设$X_1, \ldots, X_n$为独立同分布的$\mathcal{N}(\mu, \sigma^2)$。数据向量$\mathbf{X} = (X_1, \ldots, X_n)^{\mathsf T}$是$\mathcal{N}_n(\mu\mathbf{1}, \sigma^2 I)$：它是由$\mu\mathbf{1} + \sigma\mathbf{Z}$与一个标准正态向量$\mathbf{Z}$构成的。样本均值和样本方差是$\mathbf{X}$沿$\mathbf{1}$及其正交补空间的划分的两个部分，这正是@fig:sdist-helmert为$n = 3$所绘制的分界线。

## 定理

::: theorem thm:sdist-normal-sample (正态样本的均值与方差)
设$X_1, \ldots, X_n$为相互独立同分布的$\mathcal{N}(\mu, \sigma^2)$，其分布为$n \ge 2$，设$\overline{X}$和$S^2$分别为样本均值和样本方差。则

1. $\overline{X} \sim \mathcal{N}(\mu, \frac{\sigma^2}{n})$;
2. $\frac{(n - 1)S^2}{\sigma^2} \sim \chi^2(n - 1)$;
3. $\overline{X}$和$S^2$是独立的。
:::

::: proof
写$\mathbf{X} = \mu\mathbf{1} + \sigma\mathbf{Z}$，其中$\mathbf{Z} = \frac{\mathbf{X} - \mu\mathbf{1}}{\sigma}$是$\mathbb{R}^n$中的标准正态向量。设$P = \frac1n \mathbf{1}\mathbf{1}^{\mathsf T}$，这是所有元素均为$\frac1n$的$n \times n$矩阵。它是投影到由$\mathbf{1}$（@prop:orth-projection-formula）张成的直线（秩为1）的投影矩阵。对于任意向量$\mathbf{z}$，有$P\mathbf{z} = \overline{z}\mathbf{1}$，其中$\overline{z}$是各分量的均值，$(I - P)\mathbf{z} = \mathbf{z} - \overline{z}\mathbf{1}$是偏差向量。

将此应用于$\mathbf{Z}$。由于$\overline{X} = \mu + \sigma\overline{Z}$和$X_i - \overline{X} = \sigma(Z_i - \overline{Z})$，
$$ \overline{X} = \mu + \frac{\sigma}{n} \mathbf{1}^{\mathsf T}P\mathbf{Z} , \qquad \frac{(n - 1)S^2}{\sigma^2} = \sum_{i=1}^n (Z_i - \overline{Z})^2 = \lVert (I - P)\mathbf{Z} \rVert^2 . $$
由@thm:sdist-projection-chi-squared与$r = 1$，得$\lVert (I - P)\mathbf{Z} \rVert^2 \sim \chi^2(n - 1)$，这是第二部分。由同一定理可知，$P\mathbf{Z}$与$(I - P)\mathbf{Z}$相互独立。均值$\overline{X}$是$P\mathbf{Z}$的函数，$S^2$是$(I - P)\mathbf{Z}$的函数，因此它们相互独立（@prop:jd-functions-independent）。这是第三部分。第一部分由@thm:sdist-mvn-affine得出，因为$\overline{X} = \frac1n \mathbf{1}^{\mathsf T}\mathbf{X}$是正常数向量的线性函数，其均值和方差为@prop:sdist-mean-of-mean。
:::

::: lean thm:sdist-normal-sample
:::

$n$的偏差$X_i - \overline{X}$相加为0，因此它们位于一个维度为$n - 1$的子空间中：这就是$n - 1$的来源。兰兰的@sec:sdist-orthogonal变换矩阵是这样一个基，而@exr:sdist-normal-sample-helmert则用它重新证明了该结论。

由@prop:sdist-chi-squared-mgf可知，$\frac{(n - 1)S^2}{\sigma^2}$的期望为$n - 1$，从而得到$\mathbb{E}[S^2] = \sigma^2$，其方差为$2(n - 1)$，从而得到
$$ \operatorname{Var}(S^2) = \frac{\sigma^4}{(n - 1)^2} \cdot 2(n - 1) = \frac{2\sigma^4}{n - 1} . $$ {#eq:sdist-var-s2}
对于$n = 10$，$S^2$的标准差是$\sigma^2\sqrt{2/9} \approx 0.47\sigma^2$。

::: example ex:sdist-bottles (一台灌装瓶子的机器)
本的机器灌装瓶子的体积服从$\mathcal{N}(\mu, \sigma^2)$，其中$\sigma = 2$毫升。他每小时测量$n = 10$个瓶子。

1. $\overline{X}$到$\mu$的距离在1毫升以内的概率是$\mathbb{P}(|Z| \le \frac{1}{2/\sqrt{10}}) = 2\Phi(1.581) - 1 \approx 0.886$。
2. 小金想要在机器运行良好时，为样本标准差$c$设定警告限值$S$，条件是$\mathbb{P}(S > c) = 0.025$。根据定理第2部分，$\frac{9S^2}{4} \sim \chi^2(9)$，以及$\chi^2_{9,0.025} = 19.023$。因此，$c^2 = \frac{4 \cdot 19.023}{9} = 8.455$和$c \approx 2.91$毫升。
3. 均值与$\mu$相差不超过1毫升且$S \le 2.91$同时成立且在同一小时内的概率，根据第3部分，是乘积$0.886 \cdot 0.975 \approx 0.864$。
:::

## 只有正态分布具有这一性质。

@fig:sdist-opening右图显示，部分3不满足指数分布律：存在$\operatorname{Cov}(\overline{X}, S^2) = \frac{\mu_3}{n}$，其第三阶中心矩为$\mu_3$（@exr:sdist-var-s2）。独立性刻画了正态分布。尤金·卢卡奇于1942年证明，若$X_1, \ldots, X_n$是相互独立且具有有限方差的随机变量，$n \ge 2$，且$\overline{X}$与$S^2$相互独立，则$X_1$的分布为正态分布[@lukacs1942]。我们在此陈述该结论而不予证明。

::: pitfall pit:sdist-variance-not-robust ($S^2$的卡方分布需要正态数据)
对于具有有限四阶矩且峰度超额为$\kappa = \frac{\mathbb{E}[(X - \mu)^4]}{\sigma^4} - 3$的分布，类似@prop:sdist-unbiased-s2的更详细计算可得
$$ \operatorname{Var}(S^2) = \sigma^4 \Big(\frac{2}{n - 1} + \frac{\kappa}{n}\Big) . $$
对于正态数据$\kappa = 0$，这就是@eq:sdist-var-s2。对于指数数据$\kappa = 6$，当$n = 10$时，方差为$0.82\sigma^4$，而不是$0.22\sigma^4$，几乎大了四倍。当$n$增大时，两项之比并不趋于0，因此对于尾部较重的分布，使用第2部分对$\sigma^2$作的置信区间和检验是错误的，即使样本量很大。针对$\mu$的$t$方法表现要好得多（@sec:sdist-large-samples）。
:::

::: check chk:sdist-normal-sample
1. 设$X_1, \ldots, X_{16}$为独立同分布的$\mathcal{N}(50, 64)$。给出$\overline{X}$与$\frac{15S^2}{64}$的分布律。$\mathbb{E}[S^2]$和$\operatorname{Var}(S^2)$是什么？
2. 在证明中，哪个投影矩阵表示偏差？它的迹是什么？
3. 安娜说：“对于任何样本，均值和方差都不相关，因为它们衡量的是不同的东西。”请给出一个她的说法不成立的分布。
:::
