---
title: 练习
---

::: exercise exr:mle-three-models {level=1}
在每种情况下求最大似然估计（MLE），并用二阶导数检验其是否为极大值。

1. 7次成功的伯努利试验，共20次。
2. 泊松计数：2，0，3，1，1，4，2，3。
3. 四只电池的寿命（单位：年），用速率为$\lambda$的指数模型描述：3.1，5.4，2.2，4.3。
:::

::: exercise exr:mle-uniform-max {level=1}
设$X_1, \dots, X_n$在$(0, \theta)$上服从均匀分布，并令$M = \max_i X_i$。

1. 证明$P(M \le t) = (\frac t\theta)^n$对$0 \le t \le \theta$成立，并且$E M = \frac{n}{n+1}\theta$。
2. 求汤姆的数据 2.1、4.7、0.8、3.9、3.2 中分布均值的最大似然估计$\frac\theta2$，并与$\bar x$比较。
3. $\theta$的极大似然估计是否无偏？是否一致？
:::

::: exercise exr:mle-bernoulli-information {level=1}
1. 证明一次伯努利试验的信息为$I(p) = \frac{1}{p(1-p)}$。
2. 对于哪个$p$，信息最小？它的值是多少？
3. 多少次试验能使$\hat p$的渐近标准误差对每个$p$都不超过$0.02$？
:::

::: exercise exr:mle-normal-hessian {level=2}
设$x_1, \dots, x_n$是来自$\mathcal N(\mu, v)$的样本，其中$v = \sigma^2$。

1. 通过求解两个似然方程，求$(\mu, v)$的最大似然估计。
2. 计算最大似然估计（MLE）处$\ell_n(\mu, v)$的海森矩阵，并证明其为负定矩阵。
3. 在坐标 $(\mu, \sigma)$下计算最大似然估计（MLE）处的海森矩阵，并与 @ex:mle-normal进行比较。
:::

::: exercise exr:mle-function {level=2}
使用@exr:mle-three-models中的电池寿命和指数模型。

1. 求中位数寿命的极大似然估计 $\frac{\ln 2}{\lambda}$。
2. 求电池寿命超过5年的概率的最大似然估计。
3. 用delta方法求第2部分估计量的渐近方差。
:::

::: exercise exr:mle-normal-information {level=2}
1. 当$\sigma$已知时，对于$\mathcal N(\mu, \sigma^2)$，证明$I(\mu) = \frac{1}{\sigma^2}$，并证明$\bar X$是有效的。
2. 当$v$未知时，对于$\mathcal N(0, v)$，求$I(v)$、最大似然估计$\hat v$及其方差。$\hat v$是否有效？
3. 对于$\mathcal N(0, \sigma^2)$，使用参数变换的规则，找出关于$\sigma$的信息。
:::

::: exercise exr:mle-poisson-cr {level=2}
设$X_1, \dots, X_n$服从泊松分布，均值为$\lambda$，并令$T = \sum_i X_i$。

1. 求 $\lambda$ 和 $g(\lambda) = e^{-\lambda}$ 的 Cramér-Rao 下界。
2. 证明$\big(1 - \frac1n\big)^T$是$e^{-\lambda}$的无偏估计，使用生成函数$E s^T = e^{n\lambda(s - 1)}$。
3. 证明其方差为$e^{-2\lambda}(e^{\lambda/n} - 1)$，且该值高于该界限。
:::

::: exercise exr:mle-kl-normal {level=2}
1. 证明：$D\big(\mathcal N(\mu_1, \sigma_1^2) \,\|\, \mathcal N(\mu_2, \sigma_2^2)\big) = \ln\frac{\sigma_2}{\sigma_1} + \frac{\sigma_1^2 + (\mu_1 - \mu_2)^2}{2\sigma_2^2} - \frac12$。
2. 当$\sigma_1 = \sigma_2$时化简。
3. 计算$\mathcal N(0, 1)$与$\mathcal N(0, 4)$之间的两个散度。
:::

::: exercise exr:mle-hardy-weinberg {level=2}
在平衡群体中，基因型 AA、Aa 和 aa 的概率分别为 $\theta^2$、$2\theta(1 - \theta)$ 和 $(1 - \theta)^2$。一个由 $n$ 人组成的样本中，各类别的数量分别为 $n_1$、$n_2$ 和 $n_3$。

1. 证明最大似然估计为$\hat\theta = \frac{2n_1 + n_2}{2n}$，即A基因在$2n$个基因中的比例。
2. 证明一个人的信息量为$\frac{2}{\theta(1 - \theta)}$。
3. 对于构造的数值 298、489 和 213，计算 $\hat\theta$及其标准误。
:::

::: exercise exr:mle-gamma-compute {level=2 compute=true}
使用包 `examples/P2/mle`。

1. 用`GammaSample`从形状为2.5、速率为1的伽马分布中抽取100个值，并固定随机种子。用`GammaFit`拟合这些值，并在`GammaProfile`上运行`Newton`，一次带信息函数，一次不带。比较两种情况的路径。
2. 重复2000次。将$\hat a$的方差与公式$\frac{a}{n(a\psi'(a) - 1)}$进行比较。
3. 在同样的样本上计算矩估计量$\frac{m^2}{v}$，并将其方差与delta方法的公式$\frac{2a(a+1)}{n}$比较。哪个估计量更好？好了多少？
:::

::: exercise exr:mle-biased-bound {level=3}
1. 设$T$的均值为$g(\theta) + b(\theta)$。在@thm:mle-cramer-rao的条件下，证明$\operatorname{Var}_\theta T \ge \frac{(g'(\theta) + b'(\theta))^2}{n I(\theta)}$。
2. 对于泊松计数和$T = \frac{n}{n+1}\bar X$，将$T$的方差与这个下界以及$\frac{\lambda}{n}$进行比较。
3. 证明当$\lambda < 2 + \frac1n$时$T$的均方误差低于$\frac\lambda n$。为什么这不违背Cramér-Rao下界？
:::

::: exercise exr:mle-gibbs-discrete {level=3}
1. 用不等式$\ln u \le u - 1$证明概率质量函数的@thm:mle-gibbs，等号仅当$u = 1$时成立，而不使用Jensen不等式。
2. 对于伯努利定律，证明 $D(\operatorname{Ber}(p) \,\|\, \operatorname{Ber}(q)) \ge 2(p - q)^2$。
:::

::: exercise exr:mle-exponential-asymptotic {level=3}
设$X_1, \dots, X_n$服从速率为$\lambda$的指数分布，并令$\hat\lambda_n = \frac{1}{\bar X_n}$。

1. 用中心极限定理和delta方法求$\sqrt n(\hat\lambda_n - \lambda)$的渐近分布，并用@thm:mle-asymptotic-normal再求一次。
2. 已知$G = \sum_i X_i$服从分布$\operatorname{Gamma}(n, \lambda)$，证明对$n \ge 3$，有$E \hat\lambda_n = \frac{n\lambda}{n-1}$和$\operatorname{Var} \hat\lambda_n = \frac{n^2 \lambda^2}{(n-1)^2(n-2)}$。
3. 证明$\frac{n-1}{G}$是无偏的，其方差为$\frac{\lambda^2}{n-2}$。它是否有效？是否渐近有效？
:::

::: exercise exr:mle-cauchy-two {level=3}
两个观测值$-a$和$a$，其中$a > 0$，来自中心为$\theta$、尺度为1的柯西分布。

1. 证明误差得分仅在$\theta = 0$时为0；并且当$a > 1$时，在$\theta = \pm\sqrt{a^2 - 1}$处也为0。
2. 证明当$a > 1$时最大似然估计（MLE）不唯一，且$\theta = 0$是局部极小值。
3. $a \le 1$会发生什么？
:::

::: exercise exr:mle-laplace-median {level=3}
中心为$\theta$的拉普拉斯分布具有密度$\frac12 e^{-|x - \theta|}$。

1. 证明每一个$\theta$的极大似然估计（MLE）都是样本中位数，且当$n$为奇数时，MLE 唯一。
2. 对数密度在$x = \theta$处不可导。证明得分$\operatorname{sign}(x - \theta)$的期望仍为0，且$I(\theta) = 1$。
3. 对于密度为$f$、中位数为$\theta$的分布，样本中位数的渐近方差为$\frac{1}{4f(\theta)^2}$。证明这里的最大似然估计是渐近有效的，尽管@thm:mle-asymptotic-normal不适用。
:::

::: exercise exr:mle-fisher-likelihood {level=4 source=fisher1922}
Fisher于1922年提出了最大似然法 [@fisher1922]。在此之前的那十年里，他对这一方法的论证发生了变化，他放弃了逆概率法，该法把$\theta$看作具有先验分布的随机变量 [@aldrich1997]。本练习说明，似然函数与$\theta$的密度函数行为不同。取20次试验中7次成功。

1. 证明 $\int_0^1 \binom{20}{7} p^7 (1-p)^{13} \, dp = \frac{1}{21}$。
2. 在$p$上的均匀先验分布下，$p$的后验密度为$21 \binom{20}{7} p^7 (1-p)^{13}$。证明其众数为$\hat p = 0.35$。
3. 设$\phi = \ln\frac{p}{1-p}$。求$\phi$的极大似然估计（MLE）。然后在第2部分的后验分布下，求$\phi$的密度，并证明其众数不在$\phi$的MLE处。
:::

::: exercise exr:mle-rao-cramer {level=4 source=rao1945}
C. R. 拉奥于1945年利用柯西-施瓦茨不等式证明了@thm:mle-cramer-rao的界限，哈拉尔德·克拉默于1946年在其著作中独立得出了这一结果[@rao1945; @cramer1946; @kannan2021]。本练习证明关于参数$\theta \in \mathbb R^k$的版本。

1. 设$T$是$g(\theta)$的无偏估计，其梯度为$u = \nabla g(\theta)$，且$I_n$可逆。证明对任意$c \in \mathbb R^k$，有$\operatorname{Cov}(T, c \cdot S_n) = c \cdot u$，其中$S_n$是得分向量。
2. 推导出$(c \cdot u)^2 \le \operatorname{Var} T \; c^\top I_n c$，并推导出$\operatorname{Var} T \ge u^\top I_n^{-1} u$。
3. 对于均值和方差都未知的正态样本，求$\mu$和$\sigma^2$的界限。$\bar X$和$S^2$中哪一个能达到其界限？
:::

## 讨论

- 方差的最大似然估计是有偏的，而无偏的$S^2$不是最大似然估计。你会报告哪一个？如果只需要标准误，答案会改变吗？
- 一个程序通过最大似然法拟合模型，并打印出估计值及其标准误。在信任输出之前，你会问哪些问题？
- @pit:mle-consistency-model说明，即使模型错误，也仍然存在最佳拟合。讨论在什么情况下，错误模型中的最佳拟合是有用的，在什么情况下会误导。
