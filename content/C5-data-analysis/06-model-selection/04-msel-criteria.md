---
title: AIC 和 BIC
---

Cp 需要线性平滑器和平方损失。对于通过最大似然法拟合的模型，对数似然替代了训练误差，参数个数替代了迹。两种惩罚项产生具有不同目标的两种准则。

## 两个准则

一个具有$p$个自由参数的模型，在$n$次观测上取得最大似然估计$\hat\theta$，并在该点处的对数似然值为$\ell(\hat\theta)$。

::: definition def:msel-aic (AIC（赤池信息量准则）)
模型的**赤池信息准则**是
$$ \operatorname{AIC} = -2\ell(\hat\theta) + 2p . $$
:::

::: lean def:msel-aic
:::

::: definition def:msel-bic (BIC（贝叶斯信息量准则）)
模型的**贝叶斯信息准则**是
$$ \operatorname{BIC} = -2\ell(\hat\theta) + p \log n . $$
:::

::: lean def:msel-bic
:::

在多个模型中，每个标准都选择具有最小值的模型。对于$n \ge 8$我们有$\log n > 2$，因此BIC对每个参数的惩罚比AIC更严厉，并倾向于选择更小的模型。

对于有$q$个系数、方差未知的正态线性模型，$p = q + 1$，而在最大似然处
$$ -2\ell(\hat\theta) = n \log \frac{2\pi \operatorname{RSS}}{n} + n . $$ {#eq:msel-gauss-loglik}
若已知$\sigma^2$，则$-2\ell$等于$\operatorname{RSS}/\sigma^2$加上一个常数，且AIC等于$n/\sigma^2$乘以$C_p$再加上一个常数。因此，在两种情形下，AIC与Cp的校正项是相同的。

## AIC 估计的是什么

设数据$Y_1, \dots, Y_n$独立，其密度为$g$，模型为家族$f_\theta$。一个好的模型使@def:mle-kl的克劳威尔-莱布勒散度$D(g \,\|\, f_{\hat\theta})$较小。忽略与模型无关的项，$2n D(g \,\|\, f_{\hat\theta})$等于
$$ T(\hat\theta) = -2 n \, E_{Z}\big[\log f_{\hat\theta}(Z)\big] , $$
其中$Z$是从$g$中独立抽取的新样本，与数据无关。值$-2\ell(\hat\theta)$使用选择$\hat\theta$的相同数据来估计$T(\hat\theta)$，因此它会偏小，如同训练误差一样。

::: theorem thm:msel-aic (AIC 估计预期的发散) {lean="none: Mathlib has no asymptotic normality of maximum likelihood estimators and no convergence in law of the likelihood ratio, which the expansion of AIC needs"}
设 $g = f_{\theta_0}$ 为 $p$ 维参数集内的一个点 $\theta_0$，且若干参数形式的 @thm:mle-asymptotic-normal 在 @sec:mle-asymptotic 中的条件成立。假设 $2\ell(\hat\theta) - 2\ell(\theta_0)$ 和 $T(\hat\theta) - T(\theta_0)$ 具有有限的均值，且这些均值收敛于其极限分布的均值。则
$$ E\,T(\hat\theta) - E\big[-2\ell(\hat\theta)\big] \to 2p \qquad (n \to \infty) . $$
:::

我们给出一个概要，@exr:msel-aic要求详细内容。设$I$为单个观测的费舍尔信息（@def:mle-fisher-information）。对$\ell$在$\hat\theta$处进行泰勒展开得到$-2\ell(\theta_0) \approx -2\ell(\hat\theta) + n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$。对$T$在$\theta_0$处进行泰勒展开，其中$T$取最小值，得到$T(\hat\theta) \approx T(\theta_0) + n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$。由@thm:mle-asymptotic-normal的多参数形式可知，二次型依分布趋于$\chi^2_p$，其均值为$p$，因此两个差值都具有这一极限分布。且$E[-2\ell(\theta_0)] = T(\theta_0)$成立。由均值的假设可知，每个差值贡献$p$，两个差值合计为$2p$。

依分布收敛不能控制期望，所以这个假设是必要的。对伯努利数据，$\hat\theta = 0$的概率为$(1 - \theta_0)^n > 0$，于是$T(\hat\theta)$及其期望都是无穷大。

## BIC 近似什么

在贝叶斯观点中，每个模型$M$对其参数都有一个先验$\pi$，边际似然$m(y) = \int L(\theta)\pi(\theta)\,d\theta$衡量了模型对数据的预测能力。关于$\hat\theta$的积分的拉普拉斯近似给出
$$ -2 \log m(y) = -2\ell(\hat\theta) + p \log n + O(1) . $$
所以 BIC 等于负两倍对数边际似然加上一个有界项。先验权重相等时，BIC 最小的模型，后验概率大约最大。

::: theorem thm:msel-bic-consistent (BIC 找出真实模型) {lean="none: Mathlib has no asymptotics of the likelihood ratio of nested models, the Wilks theorem on which the limits for BIC and AIC rest"}
设$M_1 \subset M_2 \subset \cdots \subset M_K$为嵌套模型，参数个数为$p_1 < \cdots < p_K$。每个模型都满足@thm:mle-asymptotic-normal的多参数形式的条件。数据来自$M_{d}$中的分布，该分布不在$M_{d-1}$中，且各观测相互独立。则当$n \to \infty$时，BIC 选择$M_d$的概率趋于 1。若$d < K$成立，则 AIC 选择比$M_d$更大的模型的概率趋于一个正的极限。
:::

哈斯蒂、蒂布希拉尼和弗里德曼给出了 BIC 的半个写法@hastie2009。对较小的模型，$-2\ell$的增加量是$n$的若干倍，而两种惩罚项都太小，抵消不了这一增加。对较大的模型，$-2\ell$减少一项，该项的极限分布为$\chi^2$，它在概率上有界；而 BIC 的额外惩罚按$\log n$增长。AIC 的额外惩罚保持不变。只有一个额外的参数时，当$\chi^2_1 > 2$时 AIC 更偏向较大的模型，这一事件发生的概率为 0.157。

AIC 和 BIC 回答不同的问题。BIC 寻找列表中的真实模型。AIC 寻找预测效果最好的模型，且稍大一些的模型通常也能预测良好。

## 汽车数据上的两种准则

我们用次数为$d = 1, \dots, 10$的多项式拟合全部392辆汽车，共有$p = d + 2$个参数：$d + 1$个系数和方差。

::: algorithm alg:msel-criteria (多项式拟合的AIC与BIC值)
输入：数据$(x_i, y_i)$、$i = 1, \dots, n$，以及最高次数$D$。
1. 对于$d = 1, \dots, D$：
2. | 用最小二乘法拟合$d$次多项式，并计算它的RSS
3. | $m \leftarrow n \log(2\pi \operatorname{RSS}/n) + n$ 和 $p \leftarrow d + 2$
4. | $\operatorname{AIC}_d \leftarrow m + 2p$ 和 $\operatorname{BIC}_d \leftarrow m + p \log n$
5. 返回使$\operatorname{AIC}_d$最小和使$\operatorname{BIC}_d$最小的次数
:::

`examples/C5/selection/selection.go`中的函数`Criteria`执行第3和第4行。@fig:msel-criteria展示了结果。

::: figure fig:msel-criteria {fig=c5-msel-criteria width=0.85}
一至十次多项式拟合所有392辆汽车的AIC与BIC值。AIC与BIC从一次到二次的降幅都很陡峭。BIC在二次时最小，之后上升。AIC呈现平缓的谷值，在七次时最小。
:::

RSS 从 1 次的 9385.9 降到 2 次的 7442.0，再缓慢降到 7 次的 7086.6。BIC 在 2 次时最小，为 2290.2。AIC 在 7 次时最小，为 2265.2；2 次时为 2274.4。所以，RSS 从 2 次到 7 次下降了 4.8%。对 AIC 来说，这值得再多用五个参数；对 BIC 来说，不值得。@sec:msel-opening中的测试集也选了 2 次，但它在 50 辆车上衡量拟合效果，在那里大模型的方差代价要高得多。

::: check chk:msel-criteria
1. 两个嵌套的正态线性模型基于$n = 100$行数据，只相差一个系数。$-2\ell$要下降多少，AIC 才会更偏向较大的模型？BIC 呢？
2. 为什么@eq:msel-gauss-loglik使得判据仅通过$\log \operatorname{RSS}$依赖于RSS？
3. 兰兰的汽车模型的AIC能否与$\log \text{mpg}$的模型AIC进行比较？
:::
