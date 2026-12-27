---
title: 得分与信息
---

最大似然估计是对数似然函数斜率为0的点。在观察数据之前，该斜率是$\theta$的随机函数。本节研究它取真实值时的分布。它的均值为0，方差即Fisher信息，衡量一次观测能告诉我们多少关于$\theta$的信息。

本节及接下来三节中，参数是开区间$\Theta$内的一个实数。我们假设正则条件：$\{x : f(x; \theta) > 0\}$不依赖于$\theta$；对每个$x$，函数$\theta \mapsto f(x; \theta)$二阶连续可导；可以在积分号下对$\int f(x; \theta) \, dx$求导两次（@lem:tech-differentiate-under）。对概率质量函数，积分就是求和。区间$(0, \theta)$上的均匀模型不满足第一个条件。

## 得分

::: definition def:mle-score (得分)
一个样本的**得分**是对数似然的导数，
$$ S_n(\theta) = \ell_n'(\theta) = \sum_{i=1}^n \frac{\partial}{\partial\theta} \ln f(x_i; \theta) . $$
我们用$S(\theta; x) = \frac{\partial}{\partial\theta} \ln f(x; \theta)$表示一个观测值的得分。
:::

::: lean def:mle-score
:::

::: example ex:mle-poisson-score
对泊松计数，$\ln f(x; \lambda) = x \ln\lambda - \lambda - \ln x!$，所以$S(\lambda; x) = \frac{x}{\lambda} - 1$，且$S_n(\lambda) = \frac{T}{\lambda} - n$，其中$T = \sum_i x_i$。@fig:mle-score画出了从参数$\lambda = 3$的分布中抽取的 5 个容量为 20 的模拟样本的$S_{20}$。每条曲线都下降，并各自在自己的均值$\frac{T}{20}$处穿过 0：分别是 3.35、2.6、3.25、2.8 和 3.3。在真值$\lambda = 3$处，五个得分散布在 0 附近。
:::

::: figure fig:mle-score {fig=p2-mle-score width=1}
均值为3的五个泊松模拟样本（样本量20）的得分$S(\lambda) = \frac{T}{\lambda} - 20$。每条曲线都在样本均值处穿过0，该样本均值就是最大似然估计. 在真实值$\lambda = 3$处，得分在0附近散开。
:::

::: proposition prop:mle-score-mean-zero (得分的均值为 0)
在正则条件下，$E_\theta S(\theta; X) = 0$对每一个$\theta \in \Theta$成立。
:::

::: proof
在$f > 0$的集合上，有$S(\theta; x) f(x; \theta) = \frac{\partial}{\partial\theta} f(x; \theta)$。所以
$$ E_\theta S(\theta; X) = \int \frac{\partial}{\partial\theta} f(x; \theta) \, dx = \frac{d}{d\theta} \int f(x; \theta) \, dx = \frac{d}{d\theta} 1 = 0 , $$
其中我们通过正则性条件交换导数与积分。
:::

::: lean prop:mle-score-mean-zero
:::

在泊松例子中，$E_\lambda S(\lambda; X) = \frac{E X}{\lambda} - 1 = 0$。只有真实值处均值才是0。在$P_3$下，参数为$\lambda = 2.5$时得分对每次观测的均值是$\frac{3}{2.5} - 1 = 0.2$。

## Fisher 信息

::: definition def:mle-fisher-information (Fisher 信息)
一次观测的**Fisher信息**是
$$ I(\theta) = E_\theta \big[ S(\theta; X)^2 \big] = \operatorname{Var}_\theta S(\theta; X) . $$
一个样本 $X_1, \dots, X_n$ 的信息是 $I_n(\theta) = \operatorname{Var}_\theta S_n(\theta)$。
:::

::: lean def:mle-fisher-information
:::

两种形式由@prop:mle-score-mean-zero可知一致。信息大意味着得分随数据变化很大。这时$\ell_n$在$\theta$处的斜率是很灵敏的信号，数据能把$\theta$与其邻近值清楚地区分开。下一定理给出第二个公式，它通常更容易计算，并把信息与$\ell$的曲率联系起来。

::: theorem thm:mle-information-identity (信息同一性)
在正则条件下，
$$ I(\theta) = -E_\theta \Big[ \frac{\partial^2}{\partial\theta^2} \ln f(X; \theta) \Big] . $$
:::

::: proof
记$f'$和$f''$为$f(x; \theta)$对$\theta$的一阶和二阶导数。在$f > 0$处，
$$ \frac{\partial^2}{\partial\theta^2} \ln f = \frac{\partial}{\partial\theta} \frac{f'}{f} = \frac{f''}{f} - \Big(\frac{f'}{f}\Big)^2 = \frac{f''}{f} - S^2 . $$
在$P_\theta$下取均值。第一项由交换求导和积分的次序得均值为$\int f''(x; \theta) \, dx = \frac{d^2}{d\theta^2} \int f(x; \theta) \, dx = 0$。所以$E_\theta \frac{\partial^2}{\partial\theta^2} \ln f = -E_\theta S^2 = -I(\theta)$。
:::

::: lean thm:mle-information-identity
:::

::: example ex:mle-information-examples
对一次伯努利试验，$\ln f(x; p) = x \ln p + (1 - x) \ln(1 - p)$，它的二阶导数是$-\frac{x}{p^2} - \frac{1-x}{(1-p)^2}$。其均值为$-\frac1p - \frac{1}{1-p}$，所以$I(p) = \frac{1}{p(1-p)}$。对泊松分布，二阶导数是$-\frac{x}{\lambda^2}$，所以$I(\lambda) = \frac{1}{\lambda}$。$\sigma$已知时，对$\mathcal N(\mu, \sigma^2)$，$\mu$中的二阶导数是常数$-\frac{1}{\sigma^2}$，所以$I(\mu) = \frac{1}{\sigma^2}$。每种情况下，信息都是一次观测方差的倒数。这是这三个模型中的一个巧合，下一节会解释。
:::

::: proposition prop:mle-information-additive (信息相加)
对于独立同分布样本，$I_n(\theta) = n \, I(\theta)$。
:::

::: proof
$S_n(\theta) = \sum_i S(\theta; X_i)$是独立项的和，所以由@thm:variance-of-sum，它的方差是各项方差之和。
:::

::: lean prop:mle-information-additive
:::

## 信息与曲率

信息恒等式表明，$I_n(\theta)$是平均曲率$-E_\theta \ell_n''(\theta)$。对观测到的数据，最大值处的曲率$-\ell_n''(\hat\theta)$衡量峰有多尖。@fig:mle-information比较了两个伯努利样本，各做40次试验。有4次成功时，$\hat p = 0.1$，曲率为$\frac{40}{0.1 \cdot 0.9} \approx 444$。有20次成功时，$\hat p = 0.5$，曲率为$\frac{40}{0.25} = 160$。第一个峰更尖。在$[0, 1]$边缘附近，一次试验提供的信息更多，因为$p(1-p)$，即一次试验的方差，在那里很小。

::: figure fig:mle-information {fig=p2-mle-information width=1}
两条伯努利对数似然曲线，$n = 40$，各自平移使最大值为0。有4次成功时，$\hat p = 0.1$处的峰曲率为444；有20次成功时，$0.5$处的峰曲率为160。虚线是曲率为这些值的抛物线。
:::

改变参数会改变信息。若$\theta = h(\psi)$，其中$h$可微，由链式法则得参数$\psi$下的得分$S(h(\psi); x) \, h'(\psi)$，所以
$$ I^{(\psi)}(\psi) = I(h(\psi)) \, h'(\psi)^2 . $$
在自然参数$\eta = \ln\frac{p}{1-p}$的伯努利模型中，$p = \frac{e^\eta}{1 + e^\eta}$具有$\frac{dp}{d\eta} = p(1-p)$，且$I^{(\eta)} = \frac{p^2(1-p)^2}{p(1-p)} = p(1-p)$。

## 几个参数

对于定义在$\mathbb R^k$中的参数$\theta = (\theta_1, \dots, \theta_k)$，得分是梯度$\nabla_\theta \ln f(x; \theta)$，这是一个均值为0的向量。费舍尔信息是$k \times k$矩阵。
$$ I(\theta)_{jl} = E_\theta \Big[ \frac{\partial \ln f}{\partial\theta_j} \, \frac{\partial \ln f}{\partial\theta_l} \Big] = -E_\theta \Big[ \frac{\partial^2 \ln f}{\partial\theta_j \, \partial\theta_l} \Big] , $$
即得分的协方差矩阵。证明与@prop:mle-score-mean-zero和@thm:mle-information-identity相同，只是对每个偏导数分别应用。对坐标$(\mu, \sigma^2)$下的$\mathcal N(\mu, \sigma^2)$，$\ln f = -\frac12 \ln \sigma^2 - \frac{(x - \mu)^2}{2\sigma^2} + c$的二阶导数给出
$$ I(\mu, \sigma^2) = \begin{pmatrix} 1/\sigma^2 & 0 \\ 0 & 1/(2\sigma^4) \end{pmatrix} . $$
对角线外的0说明，在一阶近似下，数据分别提供关于$\mu$和$\sigma^2$的信息。

::: check chk:mle-information
1. 求指数分布（速率参数为$\lambda$）中一个观测值的得分及其信息。
2. 对于泊松分布，直接由$E S^2$计算$I(\lambda)$，并与@ex:mle-information-examples比较。
3. 在40次伯努利试验中，当$p = 0.1$时，关于$p$的信息是什么？
:::
