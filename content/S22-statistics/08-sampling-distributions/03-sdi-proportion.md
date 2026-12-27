---
title: 样本比例的分散程度
---

第 2 节的模拟表明，$\hat{p}$的中心是$p$，样本量变为原来的四倍时，分散程度变为原来的一半。本节我们将证明这两个事实。所用的工具是独立随机变量之和的方差法则。

回顾 S21：随机变量$X$的期望值为$\mu = E(X)$，方差为$\operatorname{Var}(X) = E\big((X - \mu)^2\big)$，标准差为$\sqrt{\operatorname{Var}(X)}$。若$c$是一个数，则$cX$的期望值为$c\mu$，因此$\operatorname{Var}(cX) = E\big((cX - c\mu)^2\big) = c^2\operatorname{Var}(X)$。

## 独立随机变量

::: definition def:sdi-independent (独立随机变量)
设一个样本空间上的随机变量$X_1, X_2, \ldots, X_n$。如果对所有取值$a_1, a_2, \ldots, a_n$，都有下面的等式成立，则称它们为**独立随机变量**：
$$ P(X_1 = a_1 \text{ and } X_2 = a_2 \text{ and } \ldots \text{ and } X_n = a_n) = P(X_1 = a_1)P(X_2 = a_2) \cdots P(X_n = a_n) . $$
:::

设$X_i$在有放回抽样中，第$i$次抽到的成员具有该性质时为 1，否则为 0。各次抽取是独立试验，因此事件“$X_1 = a_1$”、……、“$X_n = a_n$”相互独立，并且$X_1, \ldots, X_n$是相互独立的随机变量。对于任何$n$次抽取的取值也成立这一点，比如有放回地随机抽取的$n$个苹果的重量。

如果$X_1, \ldots, X_n$相互独立，那么其中任意两个也相互独立。对于$X_1$和$X_2$，把定义中的等式对所有取值$a_3, \ldots, a_n$求和。左边得到$P(X_1 = a_1 \text{ and } X_2 = a_2)$，因为$(a_3, \ldots, a_n)$取不同值时对应的事件互不重叠，并且合起来正好是事件“$X_1 = a_1$且$X_2 = a_2$”。右边每个和$\sum_{a} P(X_i = a)$都等于 1，因此得到$P(X_1 = a_1)P(X_2 = a_2)$。

::: lemma lem:sdi-product (乘积的期望值)
如果$X$和$Y$是只取有限多个值的独立随机变量，则$E(XY) = E(X)E(Y)$。
:::

::: proof
按数对$(X, Y) = (a, b)$对样本空间的结果进行分组。在数对$(a, b)$这一组中，乘积$XY$的值为$ab$，且该组的概率为$P(X = a \text{ and } Y = b)$。所以
$$ E(XY) = \sum_{a}\sum_{b} ab \, P(X = a \text{ and } Y = b) = \sum_{a}\sum_{b} a P(X = a) \cdot b P(Y = b) . $$
双重求和等于乘积 $\left(\sum_a aP(X = a)\right)\left(\sum_b bP(Y = b)\right) = E(X)E(Y)$。
:::

::: theorem thm:sdi-variance-sum (和的方差)
如果$X_1, X_2, \ldots, X_n$是只取有限多个值的独立随机变量，则
$$ \operatorname{Var}(X_1 + X_2 + \cdots + X_n) = \operatorname{Var}(X_1) + \operatorname{Var}(X_2) + \cdots + \operatorname{Var}(X_n) . $$
:::

::: proof
设$\mu_i = E(X_i)$和$D_i = X_i - \mu_i$，那么$E(D_i) = 0$且$E(D_i^2) = \operatorname{Var}(X_i)$。由期望的线性性质，和$S = X_1 + \cdots + X_n$满足$E(S) = \mu_1 + \cdots + \mu_n$，所以$S - E(S) = D_1 + \cdots + D_n$。展开平方：
$$ (D_1 + \cdots + D_n)^2 = \sum_{i} D_i^2 + \sum_{i \ne j} D_iD_j . $$
对于$i \ne j$，变量$D_i$和$D_j$相互独立，因为$D_i = a - \mu_i$当且仅当$X_i = a$；而$X_i$和$X_j$相互独立。由@lem:sdi-product得$E(D_iD_j) = E(D_i)E(D_j) = 0$。所以由期望的线性性质，
$$ \operatorname{Var}(S) = E\big((S - E(S))^2\big) = \sum_i E(D_i^2) + 0 = \sum_i \operatorname{Var}(X_i) . $$
:::

对于不独立的变量之和，这个法则不成立。设$X$为一枚均匀硬币抛一次时出现正面的次数，且$Y = X$。那么$\operatorname{Var}(X + Y) = \operatorname{Var}(2X) = 4\operatorname{Var}(X)$，而不是$2\operatorname{Var}(X)$。

## 二项分布与样本比例

::: corollary cor:sdi-binomial (二项分布的均值和方差)
如果$X$服从二项分布，其中$n$，$p$，则$E(X) = np$且$\operatorname{Var}(X) = np(1 - p)$。
:::

::: proof
写成$X = X_1 + \cdots + X_n$，其中$X_i$在第$i$次试验成功时为 1，失败时为 0。每个$X_i$都有$E(X_i) = 1 \cdot p + 0 \cdot (1 - p) = p$。由于$X_i^2 = X_i$，也有$E(X_i^2) = p$，所以$\operatorname{Var}(X_i) = E(X_i^2) - E(X_i)^2 = p - p^2 = p(1 - p)$。各次试验相互独立，所以$X_i$相互独立。由期望的线性性质得$E(X) = np$，再由@thm:sdi-variance-sum得$\operatorname{Var}(X) = np(1 - p)$。
:::

::: theorem thm:sdi-proportion (样本比例的中心与分散程度)
设$\hat{p}$是从比例为$p$的总体中有放回地抽取的、样本量为$n$的随机样本的样本比例。则
$$ E(\hat{p}) = p \quad \text{and} \quad \text{the SD of } \hat{p} \text{ is } \sqrt{\frac{p(1 - p)}{n}} . $$
:::

::: proof
由第1节，$\hat{p} = \frac{X}{n}$，其中$X$服从参数为$n$和$p$的二项分布。由@cor:sdi-binomial，$E(\hat{p}) = \frac{np}{n} = p$和
$$ \operatorname{Var}(\hat{p}) = \frac{1}{n^2}\operatorname{Var}(X) = \frac{np(1 - p)}{n^2} = \frac{p(1 - p)}{n} . $$
标准差是方差的平方根。
:::

第一部分说明$\hat{p}$没有偏差：在所有样本上平均而言，它能命中目标。第二部分衡量单个样本通常与目标之间的距离。

::: definition def:sdi-standard-error (标准误差)
统计量的**标准误差**，是其抽样分布的标准差。记作$\operatorname{SE}$。由@thm:sdi-proportion，$\operatorname{SE}(\hat{p}) = \sqrt{\frac{p(1 - p)}{n}}$。
:::

::: example ex:sdi-se-school (再看这所学校)
对于$p = 0.4$和$n = 25$，$\operatorname{SE}(\hat{p}) = \sqrt{\frac{0.4 \cdot 0.6}{25}} = \sqrt{0.0096} \approx 0.098$。对于$n = 100$，$\operatorname{SE}(\hat{p}) = \sqrt{0.0024} \approx 0.049$。第2节模拟的标准差为0.095和0.049，接近这些数值。
:::

## 平方根法则

::: proposition prop:sdi-square-root (平方根法则)
对固定的$p$，样本量变为原来的$k^2$倍时，标准误差变为原来的$k$分之一。特别地，样本量变为四倍，标准误差减半。
:::

::: proof
$\sqrt{\frac{p(1 - p)}{k^2 n}} = \frac{1}{k}\sqrt{\frac{p(1 - p)}{n}}$.
:::

@fig:sdi-sqrt展示了$p = 0.5$时的情况。样本中最早抽到几百人时，误差会大幅减小。此后，每再减小一步，所需增加的样本量更多：要把误差从0.025降到0.0125，民意调查需再多询问1200人。

::: figure fig:sdi-sqrt {fig=s22-sdi-sqrt width=1}
$p = 0.5$时$\hat{p}$的标准误差与样本量$n$的关系图。从$n = 100$到$n = 400$再到$n = 1600$，标准误差由0.05降到0.025，再降到0.0125。
:::

::: example ex:sdi-poll-se (一项民意调查的误差)
一项民意调查询问了$n = 1000$名选民，真实比例接近0.5。此时$\operatorname{SE}(\hat{p}) \approx \sqrt{\frac{0.25}{1000}} \approx 0.0158$，约为1.6个百分点。因子$p(1 - p)$在$p = 0.5$时最大，所以无论$p$取何值，误差最多约为1.6个百分点。
:::

注意，公式中没有总体规模。由1000名选民组成的随机样本，在5万人的城镇和5000万人的国家中，标准误差相同。这令多数人惊讶。样本结果的可能性只取决于比例$p$和$n$，与未被询问的人数无关。

::: pitfall
样本量变为两倍，误差不会减半，而是除以$\sqrt{2} \approx 1.41$。要使误差减半，样本量需变为四倍。
:::

::: check chk:sdi-proportion
1. 求$p = 0.1$和$n = 400$时$\operatorname{SE}(\hat{p})$的值。
2. 一项对600人的调查的标准误差约为0.02。需要询问多少人，才能使标准误差约为0.01？
3. 设$X$和$Y$相互独立，具有$\operatorname{Var}(X) = 4$和$\operatorname{Var}(Y) = 9$。求$\operatorname{Var}(X + Y)$及$X + Y$的标准差。$X + Y$的标准差是否等于$2 + 3$？
:::
