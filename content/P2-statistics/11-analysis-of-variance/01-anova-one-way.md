---
title: 比较多个均值
---

兰兰的问题是这类问题中的一个例子。医生比较三种治疗方法，工程师比较四种合金，教师比较五种教分数的方法。在每种情况下，$k$组单位接受$k$种处理，我们希望知道这些处理是否改变了平均响应。S22研究了这类实验，其原因在于要随机分配处理。

## 模型

把组$i$中单位$j$的响应记为$Y_{ij}$，其中$i = 1, \ldots, k$、$j = 1, \ldots, n_i$。单位总数为$N = n_1 + \cdots + n_k$。

::: definition def:anova-one-way-model (单向模型)
**单向方差分析**模型为
$$ Y_{ij} = \mu + \alpha_i + \varepsilon_{ij} , \qquad i = 1, \ldots, k , \quad j = 1, \ldots, n_i , $$ {#eq:anova-one-way}
其中误差$\varepsilon_{ij}$相互独立$\mathcal{N}(0, \sigma^2)$，且参数满足侧条件$\sum_i n_i\alpha_i = 0$。数$\alpha_i$是组$i$的**处理效应**，而$\mu_i = \mu + \alpha_i$是组$i$的均值。
:::

::: lean def:anova-one-way-model
:::

组均值$\mu_1, \ldots, \mu_k$是$k$自由数。模型用$k + 1$个参数表示它们，因此需要一个条件来固定$\mu$和$\alpha_i$。在附加条件下，$\mu = \frac1N\sum_i n_i\mu_i$是各组均值的加权平均，且$\alpha_i = \mu_i - \mu$。模型假设各组仅在均值上不同：所有组的方差$\sigma^2$相同。@sec:anova-assumptions检验这一点。

兰兰所提的问题可写成原假设
$$ H_0 : \alpha_1 = \cdots = \alpha_k = 0 , $$
即$\mu_1 = \cdots = \mu_k$。备择假设是至少有两个均值不同。

## 估计量

用$\overline{Y}_{i\cdot} = \frac{1}{n_i}\sum_j Y_{ij}$表示第$i$组的均值，用$\overline{Y}_{\cdot\cdot} = \frac1N\sum_{i,j} Y_{ij}$表示总均值。点号表示对该指标取平均。和$\sum_{i,j}(Y_{ij} - \mu_i)^2$可拆成$k$个和，每组一个；第$i$组的和在$\mu_i = \overline{Y}_{i\cdot}$时最小。因此，最小二乘估计为
$$ \hat\mu_i = \overline{Y}_{i\cdot} , \qquad \hat\mu = \overline{Y}_{\cdot\cdot} , \qquad \hat\alpha_i = \overline{Y}_{i\cdot} - \overline{Y}_{\cdot\cdot} . $$
它们满足边值条件，因为$\sum_i n_i\overline{Y}_{i\cdot} = N\overline{Y}_{\cdot\cdot}$。每个$\hat\mu_i$是无偏的，方差为$\frac{\sigma^2}{n_i}$。

::: example ex:anova-lan-estimates (兰兰的估计)
兰兰的收获量（单位：kg）为 A：20, 22, 19, 23, 21；B：24, 26, 23, 25, 27；C：22, 20, 24, 21, 23；D：27, 24, 29, 26, 24。各组均值为 21, 25, 22 和 26，总均值为 23.5。估计的处理效应为$\hat\alpha = (-2.5, 1.5, -1.5, 2.5)$，它们之和为 0。
:::

::: example ex:anova-unequal-groups (各组大小不等)
一位老师对4人、8人和12人的三个班分别使用一种方法，三组的平均分分别为60、66和72。总均值为$\frac{4 \cdot 60 + 8 \cdot 66 + 12 \cdot 72}{24} = 68$，而不是三个组均值的简单平均66。处理效应为$\hat\alpha = (-8, -2, 4)$，且$4 \cdot (-8) + 8 \cdot (-2) + 12 \cdot 4 = 0$。$\mu_1$的估计最不精确，其方差为$\frac{\sigma^2}{4}$，是$\hat\mu_3$的三倍。
:::

其他书采用约束条件$\sum_i \alpha_i = 0$，这使$\mu$成为$\mu_i$的简单平均。对这位老师来说，由此得到$\mu = 66$，处理效应为$(-6, 0, 6)$。两种条件给出相同的组均值$\mu_i$，下面关于$H_0$的检验只依赖于这些组均值。各组大小相等时，两种条件一致。

## 为什么不用多次t检验

兰兰可以用两样本$t$检验（见@prop:hyt-two-sample）对各组进行两两比较。当$k = 4$时，共有$\binom42 = 6$对。每个检验的显著性水平都是 0.05，但至少有一个检验拒绝的概率更大。这个概率就是@def:hyt-fwer中的族系错误率。

::: pitfall pit:anova-many-t-tests (多次t检验会发现并不存在的差异)
我们模拟了 20000 组数据，每组数据含四个组，每组 5 个单位，且各组均值相等。然后对每组数据在 0.05 的水平上做六次$t$检验。在 20.5% 的数据组中，至少有一个检验拒绝原假设。当有十个组、45 对时，这一比例升至 63%。组数越多，我们越可能发现“差异”。
:::

这六个检验并不独立，因为每个组均值都出现在其中三个检验中，所以这个概率低于$1 - 0.95^6 = 0.26$。但它仍是名义水平的四倍。方差分析用一次检验对全部数据提出一个问题，检验的精确水平为$\alpha$。当它拒绝原假设时，@sec:anova-contrasts会指出哪些均值不同，并控制族系错误率。

::: check chk:anova-one-way
1. 一项研究有3个组，分别包含4、6和10个单位。求模型的$N$及参数个数$\mu_1, \mu_2, \mu_3, \sigma^2$。
2. 组均值为10、12和15。求$\hat\mu$和$\hat\alpha_i$，其中约束条件为$\sum_i n_i\alpha_i = 0$。
3. 为什么需要约束条件？
:::
