---
title: Cramér-Rao下界
---

第3章通过方差比较无偏估计量，并用Lehmann-Scheffé定理在某些模型中找到了最好的估计量。本节给出每个无偏估计量方差的下界。该下界只依赖模型，通过Fisher信息体现。如果某个估计量达到这个下界，就没有无偏估计量能做得更好。

## 下界

::: theorem thm:mle-cramer-rao (Cramér-Rao下界)
假设@sec:mle-information中的正则条件成立，且$0 < I(\theta) < \infty$。设$T = t(X_1, \dots, X_n)$是$g(\theta)$的无偏估计量，满足$\operatorname{Var}_\theta T < \infty$，并假设$\frac{d}{d\theta} \int t(x) f_n(x; \theta) \, dx = \int t(x) \frac{\partial}{\partial\theta} f_n(x; \theta) \, dx$，其中$f_n$是样本的联合密度。则$g$可微，且
$$ \operatorname{Var}_\theta T \ge \frac{g'(\theta)^2}{n \, I(\theta)} \qquad \text{for every } \theta \in \Theta . $$
:::

::: proof
设$S_n = S_n(\theta)$为样本得分。如同@prop:mle-score-mean-zero，有$S_n f_n = \frac{\partial}{\partial\theta} f_n$。由对$T$的假设，
$$ g'(\theta) = \frac{d}{d\theta} E_\theta T = \int t(x) \frac{\partial}{\partial\theta} f_n(x; \theta) \, dx = E_\theta (T S_n) . $$
因为$E_\theta S_n = 0$，所以$E_\theta(T S_n) = \operatorname{Cov}_\theta(T, S_n) = E_\theta[(T - g(\theta)) S_n]$。由Cauchy-Schwarz不等式（@thm:cauchy-schwarz-expectation）得
$$ g'(\theta)^2 = \big( E_\theta[(T - g(\theta)) S_n] \big)^2 \le E_\theta (T - g(\theta))^2 \; E_\theta S_n^2 = \operatorname{Var}_\theta T \cdot n I(\theta) , $$
这一步由@prop:mle-information-additive得到。再除以$n I(\theta) > 0$。
:::

::: lean thm:mle-cramer-rao
:::

数$\frac{g'(\theta)^2}{n I(\theta)}$是$g(\theta)$的**Cramér-Rao下界**。当$g(\theta) = \theta$时，它是$\frac{1}{n I(\theta)}$，即样本信息的倒数。该下界只通过均值的导数$g'(\theta)$用到无偏性。对偏差为$b(\theta)$的估计量，同样的证明给出$\operatorname{Var}_\theta T \ge \frac{(g'(\theta) + b'(\theta))^2}{n I(\theta)}$（@exr:mle-biased-bound）。

::: example ex:mle-poisson-bound
对泊松计数，$I(\lambda) = \frac1\lambda$，所以用$n$个计数得到的$\lambda$的每个无偏估计量，方差至少为$\frac{\lambda}{n}$。样本均值的方差为$\frac{\operatorname{Var} X}{n} = \frac\lambda n$，达到该下界。样本方差$S^2$也是$\lambda$的无偏估计量，因为泊松分布的均值和方差都等于$\lambda$。由泊松分布的四阶中心矩，它的方差为$\frac{\lambda}{n} + \frac{2\lambda^2}{n-1}$。@fig:mle-cramer-rao对$n = 10$的情况比较了这两个估计量和它们的平均。在$\lambda = 2$处，三个方差分别是$0.2$、$0.42$和$1.09$。
:::

::: figure fig:mle-cramer-rao {fig=p2-mle-cramer-rao width=1}
$n = 10$次计数下泊松均值的三个无偏估计量的方差：样本均值$\bar X$、样本方差$S^2$及两者的平均。样本均值的方差为$\frac\lambda n$，即Cramér-Rao下界。
:::

## 高效估计量

::: definition def:mle-efficient (高效估计量)
当无偏估计量$T$对每个$\theta \in \Theta$的方差都等于Cramér-Rao下界$\frac{g'(\theta)^2}{n I(\theta)}$时，称它为$g(\theta)$的**有效估计量**。
:::

::: lean def:mle-efficient
:::

有效估计量是第3章中的最小方差无偏估计量，但反之不成立：最佳无偏估计量未必能达到该界限。@thm:mle-cramer-rao的证明说明了何时能达到该界限。柯西-施瓦茨不等式取等号，当且仅当两个随机变量成比例。

::: corollary cor:mle-efficiency (当达到上限时)
在@thm:mle-cramer-rao的假设下，若满足$g'(\theta) \neq 0$，则$T$是$g(\theta)$的无偏估计量，当且仅当存在一个函数$a(\theta) \neq 0$，使得
$$ S_n(\theta) = a(\theta) \, \big( T - g(\theta) \big) \qquad \text{with probability 1, for every } \theta . $$
若此式成立，则该模型是指数族，其充分统计量为$T$。
:::

::: proof
Cauchy-Schwarz 不等式中的等号成立当且仅当 $S_n$ 和 $T - g(\theta)$ 几乎必然线性相关。几乎必然地，两者均不为零：$\operatorname{Var} S_n = nI(\theta) > 0$，且 $\operatorname{Var} T > 0$ 由上界得出。因此，等号成立当且仅当 $S_n = a(\theta)(T - g(\theta))$ 对某个数 $a(\theta) \neq 0$ 成立。若对每一个 $\theta$ 都成立，则取一点 $\theta_0$，并在 $\theta$ 上积分：
$$ \ln f_n(x; \theta) - \ln f_n(x; \theta_0) = T(x) \int_{\theta_0}^\theta a(u) \, du - \int_{\theta_0}^\theta a(u) g(u) \, du . $$
因此$f_n(x; \theta) = f_n(x; \theta_0) \exp(\eta(\theta) T(x) - B(\theta))$，这正是@def:pest-exponential-family的形式。
:::

::: lean cor:mle-efficiency
:::

该推论解释了@ex:mle-information-examples。在$T = \bar X$的伯努利、泊松和正态模型中，得分函数为$a(\theta)(\bar X - \theta)$，其中$a = \frac{n}{p(1-p)}$、$\frac{n}{\lambda}$和$\frac{n}{\sigma^2}$。所以$\bar X$是有效估计量，其方差为$\frac{1}{nI}$，而$I$是单个观测值方差的倒数。

有效估计量在指数族之外极少出现；即使在指数族内，也至多对一个函数$g$成立（相差仿射变换）。对于$g(\lambda) = e^{-\lambda}$的泊松模型，界限为$\frac{\lambda e^{-2\lambda}}{n}$。得分函数$\frac{n}{\lambda}(\bar X - \lambda)$不是任何统计量$T$的形式$a(\lambda)(T - e^{-\lambda})$，所以$e^{-\lambda}$没有无偏估计量能达到该界限，尽管根据第3章存在最佳无偏估计量。

::: pitfall pit:mle-cr-regularity (该界限需要满足正则性条件。)
在$(0, \theta)$上的均匀模型中，估计量$T = \frac{n+1}{n} \max_i X_i$是无偏的，方差为$\frac{\theta^2}{n(n+2)}$。该方差以$\frac{1}{n^2}$的速度衰减，比任何形式为$\frac{c(\theta)}{n}$的界都衰减得更快。这并不矛盾：支撑集$(0, \theta)$随$\theta$移动，导数与积分的交换不成立。由支持集上的$\ln f = -\ln\theta$算出的形式“信息量”$E S^2 = \frac{1}{\theta^2}$给出界限$\frac{\theta^2}{n}$，而$T$对每个$n$都优于该界限。引用该界前，请先验证条件。
:::

::: check chk:mle-cramer-rao
1. 求由$n$次伯努利试验得到的$p$的Cramér-Rao下界。哪个估计量能达到该下界？
2. 对于$\sigma = 2$已知的正态样本，在$n = 25$时$\mu$的界限是多少？
3. 当$n = 5$时，$X_1$是泊松均值的有效估计量吗？把它的方差与界限比较。
:::
