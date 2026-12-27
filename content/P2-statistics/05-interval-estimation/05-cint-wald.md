---
title: 基于似然的大样本区间
---

具有精确分布的枢轴量很少。第四章在每一个正规模型中给出了一个近似的例子：最大似然估计量$\hat\theta_n$近似服从正态分布，其方差为$\frac{1}{n I(\theta)}$（@thm:mle-asymptotic-normal）。本节将这一事实转化为置信区间，并展示如何通过改变参数来改进这些区间。

::: theorem thm:cint-wald-asymptotic (沃尔区间) {lean="none: rests on thm:mle-asymptotic-normal"}
假设@thm:mle-asymptotic-normal中的条件成立，且Fisher信息量$I$在$\Theta$上连续且为正。则对任意$\theta \in \Theta$，
$$ P_\theta\Bigl( \hat\theta_n - \frac{z_{\alpha/2}}{\sqrt{n I(\hat\theta_n)}} \le \theta \le \hat\theta_n + \frac{z_{\alpha/2}}{\sqrt{n I(\hat\theta_n)}} \Bigr) \to 1 - \alpha \quad (n \to \infty) . $$
当$\frac{J_n(\hat\theta_n)}{n} \to I(\theta)$依概率成立时，用观测信息$J_n(\hat\theta_n)$代替$n I(\hat\theta_n)$，同样的结论仍然成立。
:::

::: proof
由@thm:mle-asymptotic-normal可知，$\sqrt{n I(\theta)}(\hat\theta_n - \theta)$依分布趋近于$\mathcal N(0, 1)$。估计量是一致的，且$I$是连续且正的，因此$\sqrt{I(\hat\theta_n) / I(\theta)} \to 1$依概率成立。由Slutsky定理（@thm:sdist-slutsky）可知，乘积$Z_n = \sqrt{n I(\hat\theta_n)} (\hat\theta_n - \theta)$依分布趋近于$\mathcal N(0, 1)$。题设事件为$\{|Z_n| \le z_{\alpha/2}\}$。正态分布函数是连续的，故其概率依@def:convergence-in-distribution趋近于$\Phi(z_{\alpha/2}) - \Phi(-z_{\alpha/2}) = 1 - \alpha$。使用$J_n$的证明过程相同。
:::

区间$\hat\theta_n \pm z_{\alpha/2} \operatorname{se}$，根据信息计算的标准误，是一般模型的瓦尔德区间。对于二项模型，$I(p) = \frac{1}{p(1-p)}$，它是@sec:cint-proportion的区间。该定理仅在极限情况下保证置信水平，该部分展示了极限收敛速度可能非常缓慢。

::: example ex:cint-horse-kicks (马踢死亡)
博尔特凯维奇的200个军团-年数据中，平均死亡人数为$\bar x = 0.61$（@ex:desc-horse-kicks）。在泊松模型中，$\hat\lambda = \bar x$，且$I(\lambda) = \frac1\lambda$，因此标准误为$\sqrt{\frac{0.61}{200}} = 0.0552$。95%的沃尔区间为每个军团-年$0.61 \pm 0.108 = [0.502, 0.718]$人死亡。
:::

## 参数的函数

要估计$g(\theta)$，其中$g$可微且$g'(\theta) \ne 0$，使用 delta 方法（@prop:sdist-delta-method）。由不变性，$g(\theta)$的最大似然估计是$g(\hat\theta_n)$，其标准误为$\lvert g'(\hat\theta_n) \rvert \operatorname{se}$。区间
$$ g(\hat\theta_n) \pm z_{\alpha/2} \lvert g'(\hat\theta_n) \rvert \operatorname{se} $$
具有渐近置信水平$1 - \alpha$，论证见@thm:cint-wald-asymptotic。

::: example ex:cint-no-death (没有死亡的一年)
对于马踢死亡，一个军团-年无死亡的概率为$g(\lambda) = e^{-\lambda}$。其估计为$e^{-0.61} = 0.543$，标准误为$e^{-0.61} \cdot 0.0552 = 0.0300$。95%区间为$[0.485, 0.602]$。观测比例为200个中的109个，即0.545，接近模型值。
:::

## 方差稳定变换

在沃尔区间中，标准误是估计出来的；当方差随$\theta$变化很快时，这个估计很差。改变参数可以使方差保持常数，从而无需估计任何量。

::: proposition prop:cint-variance-stabilizing (稳定方差)
设对每个$\theta$都有$\sqrt n(\hat\theta_n - \theta) \to \mathcal N(0, v(\theta))$，其中$v$连续且为正。设$g$满足$g'(\theta) = \frac{1}{\sqrt{v(\theta)}}$。则$\sqrt n\bigl(g(\hat\theta_n) - g(\theta)\bigr) \to \mathcal N(0, 1)$，且
$$ \Bigl\{ \theta : \lvert g(\hat\theta_n) - g(\theta) \rvert \le \frac{z_{\alpha/2}}{\sqrt n} \Bigr\} $$
是一个具有渐近置信水平$1 - \alpha$的置信集。
:::

::: proof
由 delta 方法，极限分布为$\mathcal N(0, g'(\theta)^2 v(\theta)) = \mathcal N(0, 1)$。于是变量$\sqrt n\bigl(g(\hat\theta_n) - g(\theta)\bigr)$是近似枢轴量，事件的概率如@thm:cint-wald-asymptotic中那样趋于$1 - \alpha$。由于$g$严格递增，该集合是端点为$g^{-1}\bigl(g(\hat\theta_n) \pm \frac{z_{\alpha/2}}{\sqrt n}\bigr)$的区间，并截取到$g$的取值范围。
:::

::: lean prop:cint-variance-stabilizing
:::

具有这一性质的映射$g$称为**方差稳定变换**。有两个经典例子。

- 对于泊松均值，$v(\lambda) = \lambda$，$g(\lambda) = 2\sqrt\lambda$。区间为$\bigl(\sqrt{\bar X} \pm \frac{z_{\alpha/2}}{2\sqrt n}\bigr)^2$。对于马踢数据，它是$(0.781 \pm 0.069)^2 = [0.507, 0.723]$，比沃尔区间略向右移。
- 对于比例，$v(p) = p(1 - p)$，$g(p) = \arcsin\sqrt p$，因为$\frac{d}{dp} \arcsin\sqrt p = \frac{1}{2\sqrt{p(1-p)}}$；常数因子$\frac12$只是缩放。$\arcsin\sqrt p$的区间为$\arcsin\sqrt{\hat p} \pm \frac{z_{\alpha/2}}{2\sqrt n}$。对于明的种子，它给出$p \in [0.162, 0.567]$，且从不会超出$[0, 1]$。

@fig:cint-stabilize展示了这一效果对$n = 30$的二项分布规律的影响。$\hat p$的标准差从0变化到0.091，而$\arcsin\sqrt{\hat p}$的标准差对大多数$p$都保持在$\frac{1}{2\sqrt{30}} = 0.091$附近。

::: figure fig:cint-stabilize {fig=p2-cint-stabilize width=1}
在$n = 30$下，$\hat p$（浅色）和$\arcsin\sqrt{\hat p}$（强调色）关于$p$的精确标准差。前者为$\sqrt{p(1-p)/30}$，在$p = \frac12$处最大。后者除两端外始终接近虚线$\frac{1}{2\sqrt{30}} = 0.091$。
:::

::: check chk:cint-wald
1. 一个包含50个指数等待时间的样本，均值为2.4分钟。给出速率$\lambda$的95%沃尔区间，其中$I(\lambda) = \frac{1}{\lambda^2}$。
2. 求指数速率的方差稳定变换。
3. 用它对来自相同数据的$\lambda$给出95%的置信区间。
:::
