---
title: 训练误差的乐观性
---

训练误差过小，因为每个拟合值都曾看到其对应的响应值。本节通过衡量这一偏差，并将其转化为一个修正项：Mallows 的 Cp。

## 样本内误差和乐观度

保持设计 $x_1, \dots, x_n$ 不变，令 $y_i = f(x_i) + \varepsilon_i$，其中 $\varepsilon_i$ 与均值 0 无关，方差为 $\sigma^2$。设 $y^0$ 为在同一位置上的第二个响应向量，与 $y$ 独立且具有相同的分布。拟合使用 $y$，得到拟合值 $\hat y_i = \hat f(x_i)$。

::: definition def:msel-optimism (乐观)
拟合的样本内误差为
$$ \operatorname{Err}_{\text{in}} = \frac{1}{n} \sum_{i=1}^n E\big[(y^0_i - \hat y_i)^2 \mid y\big] . $$
**训练误差的乐观量**是$\operatorname{op} = \operatorname{Err}_{\text{in}} - \overline{\operatorname{err}}$，它在$y$上的均值$\omega = E\,\operatorname{op}$是期望乐观量。
:::

::: lean def:msel-optimism
:::

样本内误差求的是在原有点上的新响应值，并非新点上的响应值。对于固定设计，它是合适的目标；一般来说，它也是选择模型的好指导。

::: theorem thm:msel-optimism (乐观性是一种协方差)
如果每个$\hat y_i$都有有限的二阶矩，则
$$ \omega = \frac{2}{n} \sum_{i=1}^n \operatorname{Cov}(\hat y_i, y_i) . $$ {#eq:msel-optimism}
:::

::: proof
代入 $f_i = f(x_i)$。由于 $y^0_i - f_i$的均值为 0 且与 $\hat y_i$独立，
$$ E(y^0_i - \hat y_i)^2 = E(y^0_i - f_i)^2 + E(f_i - \hat y_i)^2 = \sigma^2 + E(f_i - \hat y_i)^2 . $$
对于旧的回答，$y_i - \hat y_i = \varepsilon_i + (f_i - \hat y_i)$，所以
$$ E(y_i - \hat y_i)^2 = \sigma^2 + E(f_i - \hat y_i)^2 - 2 E(\varepsilon_i \hat y_i) . $$
由于$E\varepsilon_i = 0$，有$E(\varepsilon_i \hat y_i) = \operatorname{Cov}(\varepsilon_i, \hat y_i) = \operatorname{Cov}(y_i, \hat y_i)$。用第一个方程减去第二个方程，对$i$求和，再除以$n$。
:::

::: lean thm:msel-optimism
:::

拟合越紧跟$y_i$，$\hat y_i$与$y_i$的协方差就越大，乐观度也越大。忽略$y$的拟合有$\omega = 0$。

## 线性平滑器与自由度

在设计点处的线性平滑器为$\hat y = S y$，其中$n \times n$矩阵$S$依赖于设计但不依赖于$y$。最小二乘的帽子矩阵是其中之一，岭回归的矩阵$H_\lambda$是另一个。

::: proposition prop:msel-smoother-optimism (线性平滑器的乐观性)
若$\hat y = S y$具有固定矩阵$S$，则$\omega = 2\sigma^2 \operatorname{tr}(S)/n$。
:::

::: proof
$y$的协方差是$\sigma^2 I$，因此$\operatorname{Cov}(\hat y_i, y_i) = \sum_j S_{ij} \operatorname{Cov}(y_j, y_i) = \sigma^2 S_{ii}$。对$i$求和，并使用@thm:msel-optimism。
:::

::: lean prop:msel-smoother-optimism
:::

迹$S$表示线性拟合所使用的参数数量。对于最小二乘法，当有$p$列时，其值为$p$。在岭回归中，迹@def:rgl-effective-df表示有效自由度。@eq:msel-optimism将这一计数推广到任意拟合，如同$\operatorname{df} = \sum_i \operatorname{Cov}(\hat y_i, y_i)/\sigma^2$。

## 马洛斯的Cp

::: definition def:msel-cp (马洛斯的Cp)
设$\hat y = Sy$为一个线性平滑器，且$\hat\sigma^2$用于估计$\sigma^2$。**Mallows 的 Cp** 是
$$ C_p = \overline{\operatorname{err}} + \frac{2\hat\sigma^2}{n} \operatorname{tr} S . $$ {#eq:msel-cp}
:::

::: lean def:msel-cp
:::

Mallows 将准则写成$\operatorname{RSS}/\hat\sigma^2 - n + 2p$，其中$p = \operatorname{tr} S$。它等于上面的 Cp 乘以$n/\hat\sigma^2$，再减去$n$，因此两种形式选出的模型相同。

::: theorem thm:msel-cp-unbiased (Cp 无偏)
若$\hat y = Sy$具有固定矩阵$S$和$E\hat\sigma^2 = \sigma^2$，则$E\,C_p = E\,\operatorname{Err}_{\text{in}}$。
:::

::: proof
根据乐观性的定义，$E\,\operatorname{Err}_{\text{in}} = E\,\overline{\operatorname{err}} + \omega$。由@prop:msel-smoother-optimism、$\omega = 2\sigma^2 \operatorname{tr}(S)/n = E\big[2\hat\sigma^2 \operatorname{tr}(S)/n\big]$，因为$\operatorname{tr} S$是一个固定数值。
:::

::: lean thm:msel-cp-unbiased
:::

该定理仅要求$\hat\sigma^2$的均值。在所研究的最大模型成立的线性模型中，该模型的$\hat\sigma^2 = \operatorname{RSS}/(n - p)$具有均值$\sigma^2$，我们将其用于所有较小的模型。

我们利用五次多项式和已知的$\sigma^2 = 0.25$对@sec:msel-bias-variance的定理进行模拟检验。从种子5出发，生成2000组响应向量$y$和$y^0$。在这些配对中，$C_p$的均值为0.279，$y^0$的平均误差为0.281。均值差的标准误差为0.0017，因此两者在模拟误差范围内一致。测试`TestCpSimulation`验证了这一点。

## 葡萄酒的套索回归

第四章将岭回归拟合到1199个训练葡萄酒样本上，标准化方式同第一章的@def:dmx-standardized，并在400个测试葡萄酒样本上进行评估。截距项$\bar y$也是一个拟合参数，因此平滑器的迹为$1 + \operatorname{df}(\lambda)$。由包含十一项测量的最小二乘法得到的$\hat\sigma^2 = 0.416$，使得@fig:msel-optimism沿着权重$\lambda = 10^{k/20}$、$k = -40, \dots, 120$的三个误差得以体现。

::: figure fig:msel-optimism {fig=c5-msel-optimism width=0.85}
1199 个训练葡萄酒样本的岭回归：训练误差、400 个测试葡萄酒样本上的测试误差，以及 Mallows 的 Cp 随有效自由度的变化。训练误差一直下降到最小二乘法的水平。Cp 与测试误差很接近，且在$\operatorname{df} = 10.2$处最小。
:::

在$\lambda = 10^6$处，拟合几乎$\bar y$：训练误差为0.656，测试误差为0.634。在$\lambda = 10^{-2}$处，拟合接近最小二乘法，测试误差为0.436，比训练误差高0.024。这个差距是额外样本造成的，因为测试葡萄酒是新的数据点。值$2\hat\sigma^2 \cdot 12/1199 = 0.008$是样本内乐观度，对应同一行的新响应，因此这两个数值衡量的是不同的内容。

Cp 在 $\lambda = 35.5$处最小，为 $\operatorname{df} = 10.2$。此时 Cp 为 0.420，训练误差为 0.412，测试误差为 0.433。这是 @sec:rgl-choose的选择。截距项的个数会增加一个常数 $2\hat\sigma^2/n$到 Cp 中，因此不会改变最小点的位置。路径上最小的测试误差为 0.430，出现在 $\operatorname{df} = 8.07$，任何诚实的规则都无法达到这一结果，因为该规则使用了测试集。

::: check chk:msel-optimism
1. 一个拟合令$\hat y = y$。它的训练误差、迹和乐观度分别是多少？
2. 为什么把$\operatorname{tr} S$换成非零系数的个数后，@thm:msel-cp-unbiased对于 lasso 不成立，至少就这里给出的证明而言？
3. 两个模型的Cp值相差0.001，分别为$n = 1199$和$\hat\sigma^2 = 0.416$。你更倾向于选择Cp值较小的模型吗？
:::
