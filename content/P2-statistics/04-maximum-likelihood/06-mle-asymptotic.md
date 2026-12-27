---
title: 渐近正态性
---

一致性说明最大似然估计接近$\theta_0$。为了给出标准误，我们需要知道接近的程度以及误差服从什么分布。所有正规模型的答案都一样：误差近似服从正态分布，方差为$\frac{1}{n I(\theta_0)}$。这就是@sec:mle-cramer-rao中的Cramér-Rao下界，所以在大样本下，没有正规的无偏估计量能做得更好。

::: definition def:mle-asymptotic-normal (渐近正态估计量)
一个估计量序列$\hat\theta_n$是$\theta$的**渐近正态估计量**，其渐近方差为$v(\theta) > 0$，当
$$ \sqrt n \, (\hat\theta_n - \theta) \to \mathcal N(0, v(\theta)) \quad \text{in distribution under } P_\theta , \text{ for every } \theta \in \Theta . $$
:::

::: lean def:mle-asymptotic-normal
:::

方差为$\sigma^2$的分布的样本均值渐近服从正态分布，方差为$v = \sigma^2$（中心极限定理，@thm:clt）。渐近正态估计量是一致的，因为$\hat\theta_n - \theta = \frac{1}{\sqrt n} \cdot \sqrt n(\hat\theta_n - \theta)$依概率趋于0。

## 定理

::: theorem thm:mle-asymptotic-normal (最大似然估计的渐近正态性) {lean="none: Mathlib has no asymptotic theory of the likelihood; the proof is long"}
假设满足@sec:mle-information的正则条件，并且满足$0 < I(\theta_0) < \infty$。假设三阶导数$\frac{\partial^3}{\partial\theta^3} \ln f(x; \theta)$存在，且存在$\delta > 0$和一个函数$K$，其满足$E_{\theta_0} K(X) < \infty$和
$$ \Big| \frac{\partial^3}{\partial\theta^3} \ln f(x; \theta) \Big| \le K(x) \qquad \text{for all } x \text{ and all } |\theta - \theta_0| < \delta . $$
设$\hat\theta_n$为估计量，以概率$\hat\theta_n \to \theta_0$收敛于$P_{\theta_0}(S_n(\hat\theta_n) = 0) \to 1$。则
$$ \sqrt n \, (\hat\theta_n - \theta_0) \to \mathcal N\Big(0, \frac{1}{I(\theta_0)}\Big) \quad \text{in distribution under } P_{\theta_0} . $$
:::

::: proof
设事件$B_n$为：$S_n(\hat\theta_n) = 0$且$|\hat\theta_n - \theta_0| < \delta$。由假设，$P(B_n) \to 1$。在$B_n$上，对$S_n$在$\theta_0$处应用泰勒定理（@thm:taylor-lagrange），可得位于$\theta_0$与$\hat\theta_n$之间的一点$\theta_n^*$，使得
$$ 0 = S_n(\hat\theta_n) = S_n(\theta_0) + (\hat\theta_n - \theta_0) \, S_n'(\theta_0) + \tfrac12 (\hat\theta_n - \theta_0)^2 \, S_n''(\theta_n^*) . $$
解出误差，并乘以 $\sqrt n$：
$$ \sqrt n \, (\hat\theta_n - \theta_0) = \frac{ \frac{1}{\sqrt n} S_n(\theta_0) }{ -\frac1n S_n'(\theta_0) - \frac12 (\hat\theta_n - \theta_0) \frac1n S_n''(\theta_n^*) } . $$
我们求每一部分的极限。

1. 分子是$\frac{1}{\sqrt n} \sum_i S(\theta_0; X_i)$，它是独立同分布项的加权和，这些项的均值为0（@prop:mle-score-mean-zero），方差为$I(\theta_0)$。根据中心极限定理，它在分布上趋近于$\mathcal N(0, I(\theta_0))$。
2. 分母的第一个项是独立同分布项的均值 $-\frac{\partial^2}{\partial\theta^2} \ln f(X_i; \theta_0)$。由弱大数定律和 @thm:mle-information-identity 可知，它以概率趋于 $I(\theta_0)$。
3. 在$B_n$上，$|\frac1n S_n''(\theta_n^*)| \le \frac1n \sum_i K(X_i)$，它依概率趋于$E K(X)$。它乘以$\hat\theta_n - \theta_0 \to 0$，所以分母的第二项依概率趋于0。

分母依概率趋于$I(\theta_0) > 0$。由Slutsky定理（@thm:sdist-slutsky），该比值趋于$\frac{1}{I(\theta_0)} \mathcal N(0, I(\theta_0)) = \mathcal N(0, \frac{1}{I(\theta_0)})$。在$B_n$之外公式可能失效，但$P(B_n^c) \to 0$，而在概率趋于0的事件上改变取值不影响分布的极限。
:::

证明展示了其机制。在真值处的得分是若干独立项的和，因此其分布近似正态，方差为$nI$。得分的斜率近似为常数$-nI$，因此得分的根$\hat\theta_n$近似为$\theta_0 + \frac{S_n(\theta_0)}{nI(\theta_0)}$。误差是正态变量除以$nI$，其方差为$\frac{nI}{(nI)^2} = \frac{1}{nI}$。

::: example ex:mle-exponential-asymptotic
对指数速率，$\ln f = \ln\lambda - \lambda x$且$\frac{\partial^2}{\partial\lambda^2} \ln f = -\frac{1}{\lambda^2}$，所以$I(\lambda) = \frac{1}{\lambda^2}$。三阶导数为$\frac{2}{\lambda^3}$，在任意$\lambda_0 > 0$附近有界。所以最大似然估计$\hat\lambda_n = \frac{1}{\bar X_n}$满足$\sqrt n(\hat\lambda_n - \lambda) \to \mathcal N(0, \lambda^2)$。当$n = 50$且$\lambda = 1$时，$\hat\lambda$的标准差约为$\frac{1}{\sqrt{50}} \approx 0.141$。
:::

这里已知精确分布规律，可以用来检验近似结果。求和式$G = \sum_i X_i$服从分布规律$\operatorname{Gamma}(n, \lambda)$，且满足$\hat\lambda = \frac nG$。对于$n = 50$和$\lambda = 1$，$\hat\lambda$的精确均值为$\frac{n}{n-1} \approx 1.020$，精确标准差为$0.147$。@fig:mle-asymptotic将$Z = \sqrt{50}(\hat\lambda - 1)$的精确分布与正态极限进行比较。

::: figure fig:mle-asymptotic {fig=p2-mle-asymptotic width=1}
$Z = \sqrt{50}\,(\hat\lambda - 1)$的精确分布，表示指数速率参数的极大似然估计值，在$\lambda = 1$和$n = 50$条件下，以宽度为0.5的区间分组，由伽马分布计算得出。曲线为正态极限$\mathcal N(0, 1)$。精确分布向右偏斜。
:::

::: pitfall pit:mle-asymptotic-tails (正态极限在尾部表现最差。)
在@fig:mle-asymptotic中，中心部分拟合得很好，但尾部不行。精确概率分别为$P(Z > 2) = 0.050$和$P(Z < -2) = 0.006$，而极限中各为$0.023$。总和$0.056$接近极限的$0.046$，但两侧的分配不对。换一个尺度拟合更好：$\ln \hat\lambda$比$\hat\lambda$更接近正态，而@sec:mle-standard-errors的轮廓似然能适应偏斜。
:::

## 参数的函数

由不变性，$g(\theta)$的极大似然估计是$g(\hat\theta_n)$。若$g$具有连续导数且$g'(\theta_0) \neq 0$，则由delta方法（@prop:sdist-delta-method）可得
$$ \sqrt n \, \big( g(\hat\theta_n) - g(\theta_0) \big) \to \mathcal N\Big( 0, \frac{g'(\theta_0)^2}{I(\theta_0)} \Big) . $$
渐近方差是$g(\theta)$的Cramér-Rao下界的$n$倍。对指数模型和均值$g(\lambda) = \frac1\lambda$，该公式给出$\frac{\lambda^{-4}}{\lambda^{-2}} = \frac{1}{\lambda^2}$，正是$\sqrt n \, \bar X_n$的精确方差。

一个其渐近方差等于$\frac{1}{I(\theta)}$且对每一个$\theta$都成立的渐近正态估计量称为渐近有效。该定理指出，在正规模型中，最大似然估计是渐近有效的。而矩法估计一般不是。对于伽马分布的形状参数，矩估计的渐近方差大于最大似然估计；@exr:mle-gamma-compute通过模拟来衡量这一差距。

## 几个参数

对于参数$\mathbb R^k$，用梯度和Hessian的相同证明可得
$$ \sqrt n \, (\hat\theta_n - \theta_0) \to \mathcal N_k\big( 0, I(\theta_0)^{-1} \big) , $$
在$\mathbb R^k$中服从正态分布，协方差矩阵为$I(\theta_0)^{-1}$。对单个坐标$\theta_j$，渐近方差是对角元$(I^{-1})_{jj}$。它至少为$\frac{1}{I_{jj}}$，也就是其他坐标已知时能得到的方差。未知的无关参数会降低精度，除非信息矩阵是对角阵，如@sec:mle-information中的正态模型。

::: check chk:mle-asymptotic
1. 求伯努利试验中$p$的极大似然估计量的渐近方差，以及$\ln\frac{p}{1-p}$的极大似然估计量的渐近方差。
2. 对于泊松模型，求 $\sqrt n(e^{-\bar X_n} - e^{-\lambda})$ 的渐近分布。
3. 为什么在$(0, \theta)$上的均匀模型不满足@thm:mle-asymptotic-normal？
:::
