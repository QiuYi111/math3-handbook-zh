---
title: 似然
---

一个统计模型为数据提供一个分布$P_\theta$，对应参数$\theta \in \Theta$（@def:pest-model）的每一个取值。在观察数据之前，我们固定$\theta$，并询问每个结果发生的概率。在观察数据之后，角色发生改变：结果$x$是固定的，而$\theta$是未知的。似然是同一个公式以相反方式读出的结果。

## 定义

::: definition def:mle-likelihood (似然)
设$\{f(\cdot\,; \theta) : \theta \in \Theta\}$由质量函数或密度函数给出，设$x$为观测数据。$\theta$的**似然函数**是函数
$$ L(\theta) = L(\theta; x) = f(x; \theta) , \qquad \theta \in \Theta . $$
对于一个独立观测样本$x = (x_1, \dots, x_n)$，其具有共同的质量函数或密度函数$f(\cdot\,; \theta)$时，似然函数是乘积。
$$ L_n(\theta) = \prod_{i=1}^n f(x_i; \theta) . $$
在$L_n(\theta) > 0$处，**对数似然**是$\ell_n(\theta) = \ln L_n(\theta) = \sum_{i=1}^n \ln f(x_i; \theta)$，并在$L_n(\theta) = 0$处规定$\ell_n(\theta) = -\infty$。
:::

::: lean def:mle-likelihood
:::

该乘积源于独立性：独立同分布样本的联合质量或密度函数是边缘函数的乘积（@def:desc-iid-sample）。取对数将乘积转化为和，使得求导更简便，也更容易利用大数定律进行研究。对数是单调递增的，因此$L_n$和$\ell_n$在相同点上取得最大值。

::: example ex:mle-seeds
在开头问题中，$X$具有规律$\operatorname{Bin}(20, p)$和$x = 7$。其可能性为$L(p) = \binom{20}{7} p^7 (1-p)^{13}$在$[0, 1]$上，对数可能性在$(0, 1)$上是
$$ \ell(p) = \ln \binom{20}{7} + 7 \ln p + 13 \ln(1 - p) . $$
假设明记录了每粒种子而不是计数，作为20个伯努利观测值$x_i \in \{0, 1\}$，其中$\sum x_i = 7$。然后$L_{20}(p) = \prod_i p^{x_i} (1-p)^{1-x_i} = p^7 (1-p)^{13}$。两个似然函数相差一个因子$\binom{20}{7}$，该因子与$p$无关。
:::

最后一个例子展示了一个一般规则。一个与$\theta$无关的因子不包含关于$\theta$的任何信息。两个相差这样一个因子的似然函数会得出相同的结论，因此我们常常省略常数，写作$L(p) \propto p^7 (1-p)^{13}$。有意义的是比值$\frac{L(\theta_1)}{L(\theta_2)}$。它说明在$\theta_1$下观测数据比在$\theta_2$下观测数据更可能多少倍。在种子的例子中，$\frac{L(0.35)}{L(0.5)} = 0.7^7 \cdot 1.3^{13} \approx 2.5$。

## 连续数据

对于一个密度而言，$f(x; \theta)$不是一个概率。测量仪器只能按一定精度$\delta$记录一个值，因此观测到的事件是$X$落在$x$附近的一个小区间内。当$f$在$x$处连续时，该事件的概率约为$f(x; \theta) \, \delta$。因子$\delta$与$\theta$无关，因此这些概率的比值等于密度的比值。这就是为什么密度在定义中扮演了质量函数的角色。

::: example ex:mle-exponential-likelihood
兰测量了五个求助台呼叫之间的时间（单位：分钟）：1.2，0.4，2.3，0.9 和 1.7。在速率为 $\lambda > 0$（@def:exponential-law）的指数模型中，密度为 $\lambda e^{-\lambda t}$，适用于 $t \ge 0$。时间之和为 $6.5$，所以
$$ L_5(\lambda) = \prod_{i=1}^5 \lambda e^{-\lambda t_i} = \lambda^5 e^{-6.5 \lambda} , \qquad \ell_5(\lambda) = 5 \ln \lambda - 6.5 \lambda . $$
似然只通过数字5和总和6.5依赖于数据。
:::

似然函数仅通过少数几个数值依赖于数据，并非偶然。根据因子分解定理（@thm:pest-factorization），一个统计量$T$是充分统计量，当且仅当$f(x; \theta) = g(T(x); \theta) \, h(x)$。因此，似然函数（除常数因子$h(x)$外）是充分统计量的函数。任何仅使用似然函数的方法，实际上仅使用了充分统计量。

## 数据越多，似然越“尖锐”

@fig:mle-likelihood-n显示了相同成功概率$0.3$下的二项分布可能性，以及三个样本量的情况。每条曲线都除以其最大值，因此每条曲线在$p = 0.3$处达到峰值1。在10次试验中出现3次成功时，值$p = 0.5$的相对可能性为$\big(\frac{0.5}{0.3}\big)^3 \big(\frac{0.5}{0.7}\big)^7 \approx 0.44$，这是一个合理的取值。在40次试验中出现12次成功时，该比值为四次方，即$0.44^4 \approx 0.037$。在160次试验中出现48次成功时，其值约为$2 \cdot 10^{-6}$。对数似然值是$n$个项的和，因此其在最大值处的曲率增长类似于$n$，而曲线的宽度则缩小类似于$\frac{1}{\sqrt n}$。@sec:mle-information衡量了这种曲率，而@sec:mle-asymptotic将其转化为标准误。

::: figure fig:mle-likelihood-n {fig=p2-mle-likelihood-n width=1}
在$n = 10$、40和160次试验中成功率为30%的二项似然，每条曲线除以各自的最大值。每当$n$增大到四倍，曲线约收窄一半。
:::

::: pitfall pit:mle-not-probability (似然不是$\theta$的密度函数)
似然是$\theta$的函数，但它不是$\Theta$上的概率分布。它的积分不必等于1。20次试验中成功7次时，由beta积分可得$\int_0^1 \binom{20}{7} p^7 (1-p)^{13} \, dp = \frac{1}{21}$。改变参数就能清楚看出这一区别。如果用$q = p^2$改写模型，那么$q$处的似然等于$p = \sqrt q$处的似然。$p$的密度会多出因子$\frac{dp}{dq} = \frac{1}{2\sqrt q}$，似然则不会。像“$\theta$以概率0.95落在这个区间内”这样的说法，要么依赖第5章的重复抽样，要么需要第7章的先验分布。
:::

::: check chk:mle-likelihood
1. 小金在四分钟内分别数到2、0、3和1辆车，符合均值（即期望）为$\lambda$的泊松模型。写出$L_4(\lambda)$，并去掉与$\lambda$无关的因子。
2. 对于在$(0, \theta)$上的均匀分布和数据 2 与 5，求$L_2(3)$和$L_2(6)$。
3. 在种子的例子中，$p = 0.2$或$p = 0.5$哪一个更可能？计算它们的似然比。
:::
