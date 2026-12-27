---
title: 统计与它们的规律
---

兰兰从一大批到货中称了16袋大米，并计算平均重量。她得到的数值取决于她选中的是哪16袋。换另外16袋会得到另一个平均值。在称重之前，平均值是一个随机变量，并且有它的分布规律。这个规律告诉兰兰，她的平均值可能偏离整批大米的平均值多远。

## 统计学

一个样本是若干个随机变量组成的列表$X_1, \ldots, X_n$。在本书的大部分内容中，这些$X_i$相互独立，并且服从同一分布，即总体的分布律。我们称这个样本是独立同分布的（i.i.d.）。该分布含有未知的数值，例如其均值$\mu$和方差$\sigma^2$。这些数值称为参数。

::: definition def:sdist-statistic (统计)
设$X_1, \ldots, X_n$为一个样本。一个**统计量**是随机变量$T = g(X_1, \ldots, X_n)$，其中$g$是从$\mathbb{R}^n$到$\mathbb{R}^m$的一个固定函数，且不依赖于未知参数。
:::

::: lean def:sdist-statistic
:::

一个统计量是我们在看到数据后可以计算出的一个数字，或一组数字。第一章中的样本均值和样本方差（@def:desc-sample-variance）都是统计量：
$$ \overline{X} = \frac1n \sum_{i=1}^n X_i , \qquad S^2 = \frac{1}{n - 1} \sum_{i=1}^n (X_i - \overline{X})^2 . $$ {#eq:sdist-mean-variance}
最大的值$\max_i X_i$、中位数以及数对$(\overline{X}, S^2)$也都是统计量。当需要表示样本大小时，我们写作$\overline{X}_n$和$S_n^2$。函数$g$必须是可测的；本书中的所有函数都是可测的。

::: definition def:sdist-sampling-distribution (抽样分布)
统计量$T$的**抽样分布**是$T$作为随机变量的分布律：即对取值的集合$B$，概率为$\mathbb{P}(T \in B)$。
:::

::: lean def:sdist-sampling-distribution
:::

抽样分布取决于样本的规律以及$n$。对于固定的规律，它说明了$T$在不同样本之间如何变化。

::: pitfall pit:sdist-statistic-parameter (一个统计量不能包含未知参数)
量$\frac{\overline{X} - \mu}{\sigma / \sqrt n}$是一个随机变量，但当$\mu$或$\sigma$未知时，它不是统计量：我们无法从数据中计算它。我们经常使用这样的量，因为它们的分布规律往往是已知的，而统计量的分布规律则不一定。第五章把它们称为枢轴量。
:::

## 样本均值的均值与方差

接下来两个结论对每一个方差有限的分布都成立。它们不需要正态分布。

::: proposition prop:sdist-mean-of-mean (样本均值的均值与方差)
设$X_1, \ldots, X_n$是独立同分布的随机变量，其均值为$\mu$，方差为$\sigma^2 < \infty$。则
$$ \mathbb{E}[\overline{X}] = \mu , \qquad \operatorname{Var}(\overline{X}) = \frac{\sigma^2}{n} . $$
:::

::: proof
均值是线性的，因此$\mathbb{E}[\overline{X}] = \frac1n \sum_i \mathbb{E}[X_i] = \frac{n\mu}{n} = \mu$。各个$X_i$相互独立，因此它们之和的方差等于方差之和（@thm:variance-of-sum）。由$\operatorname{Var}(cY) = c^2 \operatorname{Var}(Y)$，可得
$$ \operatorname{Var}(\overline{X}) = \frac{1}{n^2} \sum_{i=1}^n \operatorname{Var}(X_i) = \frac{n\sigma^2}{n^2} = \frac{\sigma^2}{n} . $$
:::

::: lean prop:sdist-mean-of-mean
:::

P1 把这一结果记为@ex:jd-sample-mean。$\overline{X}$的标准差是$\frac{\sigma}{\sqrt n}$，即均值的标准误。要把标准误减半，兰兰必须称的袋数是原来的四倍。

::: proposition prop:sdist-unbiased-s2 (样本方差是无偏的)
设$X_1, \ldots, X_n$相互独立同分布，方差为$\sigma^2 < \infty$，且设$n \ge 2$。则$\mathbb{E}[S^2] = \sigma^2$。
:::

::: proof
设$\mu$为均值。写出$X_i - \mu = (X_i - \overline{X}) + (\overline{X} - \mu)$，平方后对$i$求和。交叉项之和为$2(\overline{X} - \mu) \sum_i (X_i - \overline{X}) = 0$，因为$\sum_i (X_i - \overline{X}) = n\overline{X} - n\overline{X} = 0$。所以
$$ \sum_{i=1}^n (X_i - \overline{X})^2 = \sum_{i=1}^n (X_i - \mu)^2 - n (\overline{X} - \mu)^2 . $$ {#eq:sdist-sum-squares}
取期望。每个$\mathbb{E}[(X_i - \mu)^2]$等于$\sigma^2$，且由@prop:sdist-mean-of-mean，有$\mathbb{E}[(\overline{X} - \mu)^2] = \operatorname{Var}(\overline{X}) = \frac{\sigma^2}{n}$。右侧的均值为$n\sigma^2 - \sigma^2 = (n - 1)\sigma^2$。再除以$n - 1$。
:::

::: lean prop:sdist-unbiased-s2
:::

这个证明说明了除数$n - 1$的由来。相对于位于数据中间的$\overline{X}$，偏差平均起来小于相对于$\mu$的偏差。损失是每个$n$项各少一个$\overline{X}$的方差，共$\sigma^2$。第三章把均值正确的估计量称为无偏估计量。

::: example ex:sdist-two-dice (两枚骰子点数平均值的精确分布规律)
Minh掷一枚均匀的骰子两次。平均值$\overline{X} = \frac{X_1 + X_2}{2}$取值$1, 1.5, \ldots, 6$。36种结果等可能出现，和为$s$的结果有$6 - |s - 7|$个，所以
$$ \mathbb{P}\Big(\overline{X} = \frac{s}{2}\Big) = \frac{6 - |s - 7|}{36} , \qquad s = 2, \ldots, 12 . $$
这就是整个抽样分布：一个顶点在3.5的帐篷形。一枚骰子有$\mu = 3.5$和$\sigma^2 = \frac{35}{12}$，所以由@prop:sdist-mean-of-mean得$\mathbb{E}[\overline{X}] = 3.5$和$\operatorname{Var}(\overline{X}) = \frac{35}{24} \approx 1.46$。两个数的样本方差是$S^2 = \frac{(X_1 - X_2)^2}{2}$。它的均值是$\frac{35}{12}$，正如@prop:sdist-unbiased-s2所述。
:::

## 通过模拟研究抽样分布

对于两枚骰子我们可以列出结果；对于16袋大米则不行。如同第8章的S22所述，计算机仍然可以展示这个分布规律：抽取一个大小为$n$的样本，计算统计量，记录其值，并重复多次。这些值的直方图近似于抽样分布的密度。

@fig:sdist-mean-histograms展示了指数分布样本均值的结果。单次抽样呈偏斜分布，右尾很长。4次抽样的均值偏斜较小，16次抽样的均值接近正态曲线。分散程度按$\frac{1}{\sqrt n}$缩小，正如@prop:sdist-mean-of-mean所预测的。

::: figure fig:sdist-mean-histograms {fig=p2-sdist-mean-histograms width=1}
$\overline{X}$的直方图，基于20000个样本，样本大小为$n = 1, 4, 16$，来自均值为1的指数分布。每个面板中的曲线是均值为1、方差为$\frac1n$的正态密度。这20000个均值的标准差为1.00、0.50和0.25。直方图的偏度分别为2.0、1.0和0.5，即$\frac{2}{\sqrt n}$。
:::

其中有两个事实对每一种分布都成立：$\overline{X}$的均值保持在$\mu$，其标准差为$\frac{\sigma}{\sqrt n}$。形状则不同。由中心极限定理（@thm:clt），它趋于正态形状，但对每个固定的$n$，形状取决于样本的分布规律。对于一类分布，形状对每个$n$都是精确的：如果$X_i$服从正态分布，那么$\overline{X}$也服从正态分布。本章其余部分先求正态样本的精确分布，然后在@sec:sdist-large-samples中回到任意分布的大样本情形。

::: check chk:sdist-statistics
1. 安娜班级学生的身高服从均值为未知$\mu$的分布。下列哪些是统计量：$\overline{X}$、$\overline{X} - \mu$、$\max_i X_i - \min_i X_i$、$\frac{\overline{X}}{S}$？
2. 某个分布的$\sigma = 12$。要使$\overline{X}$的标准误差至多为 1.5，$n$必须有多大？
3. 汤姆从具有$\sigma^2 = 10$的分布中抽取样本量为 5 的样本，并计算$\frac1n \sum_i (X_i - \overline{X})^2$。他的这个统计量的均值是多少？
:::
