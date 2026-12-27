---
title: 期望均方和功效
---

在$H_0$下，两个均方都估计同一个量$\sigma^2$，且$F$接近1。当均值不同时，$\operatorname{MSB}$会增大。本节计算它增大多少，并据此求出检验的效力。

## 均方的平均值

::: theorem thm:anova-expected-mean-squares (期望均方)
假设$Y_{ij} = \mu + \alpha_i + \varepsilon_{ij}$且$\sum_i n_i\alpha_i = 0$，误差项互不相关，均值为0，方差为$\sigma^2$。则
$$ \mathbb{E}[\operatorname{MSW}] = \sigma^2 , \qquad \mathbb{E}[\operatorname{MSB}] = \sigma^2 + \frac{1}{k - 1}\sum_{i=1}^k n_i\alpha_i^2 . $$
:::

::: proof
设$P$是秩为$r$的投影矩阵，$\mathbf{Y} = \boldsymbol{\mu} + \boldsymbol{\varepsilon}$，且$\mathbb{E}[\boldsymbol{\varepsilon}] = \mathbf{0}$、协方差矩阵为$\sigma^2 I$。因为$P$是对称的且满足$P^2 = P$，所以
$$ \mathbb{E}\lVert P\mathbf{Y} \rVert^2 = \lVert P\boldsymbol{\mu} \rVert^2 + 2\boldsymbol{\mu}^{\mathsf T}P\,\mathbb{E}[\boldsymbol{\varepsilon}] + \mathbb{E}[\boldsymbol{\varepsilon}^{\mathsf T}P\boldsymbol{\varepsilon}] = \lVert P\boldsymbol{\mu} \rVert^2 + \sigma^2 \operatorname{tr} P , $$
因为$\mathbb{E}[\boldsymbol{\varepsilon}^{\mathsf T}P\boldsymbol{\varepsilon}] = \sum_{a,b} P_{ab}\mathbb{E}[\varepsilon_a\varepsilon_b] = \sigma^2\sum_a P_{aa}$，且$\operatorname{tr} P = r$。利用@thm:anova-f-null的证明中的投影。取$P = I - P_T$时，$P\boldsymbol{\mu} = \mathbf{0}$，且$r = N - k$，所以$\mathbb{E}[\operatorname{SSW}] = (N - k)\sigma^2$。取$P = P_T - P_0$时，$P\boldsymbol{\mu}$在第$i$组的$n_i$个位置上取值为$\mu_i - \mu = \alpha_i$，因为$\mu$是各$\mu_i$的加权平均。所以$\lVert P\boldsymbol{\mu} \rVert^2 = \sum_i n_i\alpha_i^2$，$r = k - 1$，从而$\operatorname{MSB}$的公式成立。
:::

::: lean thm:anova-expected-mean-squares
:::

这一定理不需要正态性假设。它说明：$\operatorname{MSB}$估计的是$\sigma^2$再加上各效应离散程度的一个度量，权重为$n_i$。这就是$F$偏大时不利于$H_0$的原因，也是拒绝域取单侧的原因。

::: example ex:anova-ems (一项事先设计的实验)
健二计划做四组实验，每组10株幼苗。他预期的效应为$(-1.5, -0.5, 0.5, 1.5)$厘米和$\sigma = 2.8$厘米。于是$\mathbb{E}[\operatorname{MSB}] = 7.84 + \frac{10 \cdot 5}{3} = 24.5$，与$\mathbb{E}[\operatorname{MSW}] = 7.84$相比。两个均方之比为3.1，接近5%的分位点$F_{3,36,0.05} = 2.866$，所以这项检验常常检测不出这些效应。
:::

## 固定效应与随机效应

到目前为止的模型中，效应$\alpha_i$是固定的数：兰兰选定了她的四种肥料，问题只针对这四种肥料。有时，各组是从一个很大的总体中随机抽取的样本，例如供应商出售的许多批种子中的四批。此时问题针对的是种子批次的总体，而不是数据中的这四批。

随机效应模型取$Y_{ij} = \mu + A_i + \varepsilon_{ij}$，其中$A_1, \dots, A_k$是相互独立的$\mathcal{N}(0, \sigma_A^2)$，并且与误差项独立。当各组大小相等、均为$n$时，组均值$\overline{Y}_{i\cdot} = \mu + A_i + \overline{\varepsilon}_{i\cdot}$的方差为$\sigma_A^2 + \frac{\sigma^2}{n}$，且这$k$个组均值相互独立。各组均值的样本方差的期望等于该方差，而$\operatorname{MSB}$是该样本方差的$n$倍。因此
$$ \mathbb{E}[\operatorname{MSB}] = \sigma^2 + n\sigma_A^2 , \qquad \mathbb{E}[\operatorname{MSW}] = \sigma^2 . $$
现在的原假设是$\sigma_A^2 = 0$。在原假设下，比值$F$仍服从与以前相同的$F_{k-1,N-k}$分布。检验方法不变，但含义变了。$\operatorname{MSB} - \operatorname{MSW}$除以$n$是$\sigma_A^2$的无偏估计量。它可能为负，这说明$\sigma_A^2$较小。

::: example ex:anova-seed-lots (批次间的方差)
假设兰兰的四组来自随机抽取的四批种子，数据与@ex:anova-lan-table中的$\operatorname{MSB} = 28.33$和$\operatorname{MSW} = 3$相同。批次间方差的估计值为$\frac{28.33 - 3}{5} = 5.07$。一个地块的方差中由批次造成的比例为$\frac{5.07}{5.07 + 3} = 0.63$。费舍尔把这个比例称为组内相关系数，因为它是同一批次中两个地块之间的相关系数。
:::

## 统计功效

在备择假设下，$\frac{\operatorname{SSB}}{\sigma^2}$不再服从卡方分布，而是服从非中心卡方分布；$F$则服从非中心$F$分布，非中心参数为$\lambda = \frac{1}{\sigma^2}\sum_i n_i\alpha_i^2$。第12章会推导这些分布。检验的功效只通过$\lambda$依赖于各效应。各组大小相等、均为$n$时，可以方便地写成$\lambda = nkf^2$，其中效应量为
$$ f = \frac{1}{\sigma}\sqrt{\frac1k\sum_i \alpha_i^2} . $$
功效很容易用模拟来估计：从备择假设下抽取许多组数据，数一数$F > F_{k-1,N-k,\alpha}$出现的次数。函数`PowerSim`（位于`examples/P2/anova`中）就是这样做的，@fig:anova-power给出了结果。

::: figure fig:anova-power {fig=p2-anova-power width=0.8}
在$k = 4$组、每组$n = 5$、10和20个观测值这三种情形下，$F$检验在显著性水平0.05下针对效应量$f$的功效。每个点由4000个模拟数据集得到，这些数据集的效应取值与$(-3, -1, 1, 3)$成正比。当$f = 0$时，功效等于显著性水平0.05。当$f = 0.4$时，功效约为0.22、0.50和0.84。
:::

兰兰的效果有$f = \frac{\sqrt{1.25}}{2.8} = 0.40$。每组10株时，其能力仅约为一半。每组20株时，能力上升至约0.84。此类能力研究应预先进行，在实验开始时，当组的规模仍可调整时。

::: pitfall pit:anova-no-difference (大p值并不表示均值相等)
未拒绝原假设的$F$检验说明数据与均值相等的假设相容。它并不表示均值确实相等。每组5块地，且$f = 0.4$时，该检验每4次有3次会漏掉真实差异。报告差值的区间（@sec:anova-contrasts），以显示这些差值可能有多大。
:::

::: check chk:anova-expected
1. 三组每组6个，产生效果$(-2, 0, 2)$和$\sigma = 3$。求$\mathbb{E}[\operatorname{MSB}]$和$\mathbb{E}[\operatorname{MSW}]$。
2. 求问题1的效应量$f$。
3. @thm:anova-expected-mean-squares需要正态误差吗？@thm:anova-f-null呢？
:::
