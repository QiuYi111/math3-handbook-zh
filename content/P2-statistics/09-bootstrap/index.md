---
title: 自助法
---

Student 的睡眠数据是10个睡眠时长的差值：1.2，2.4，1.3，1.3，0.0，1.0，1.8，0.8，4.6 和 1.4（@ex:desc-sleep-data）。它们的均值为1.58，中位数为1.3。对于均值，第二章给出标准误$s/\sqrt{n} = 0.389$。对于中位数，没有这样的公式。@prop:sdist-quantile-asymptotic的大样本公式需要用到分布在中位数处的密度，而十个数值无法告诉我们这个密度。

自助法用计算来回答。从数据中有放回地抽取十个值，使某些值出现两次或更多次，另一些值不出现，然后计算统计量。反复进行。结果的离散程度估计统计量的离散程度。@fig:boot-opening展示了三个这样的重采样样本，以及2000个重采样样本的均值。它们的标准差为0.371，接近公式值。把中位数换成统计量做同样的计算，得到中位数的标准误约为0.23。

::: figure fig:boot-opening {fig=p2-boot-opening width=0.82}
(a) 睡眠数据（第一行）以及三个自助抽样样本，每个样本由数据中十次有放回的抽取组成。被抽到两次或更多次的值用堆叠的点表示。(b) 2000个自助样本均值的直方图，其中标注了数据的均值1.58。直方图的右尾较长，这是由数值4.6引起的。
:::

基本思想是把数据当作总体。数据定义了经验分布$F_n$，它在每个取值上的质量为$\frac1n$。我们无法从未知分布$F$中抽取新样本，但可以从$F_n$中抽取任意多的样本。如果$F_n$接近$F$，统计量在$F_n$下的表现应接近它在$F$下的表现。第一章的 Glivenko-Cantelli 定理表明，当$n$很大时，$F_n$接近$F$。

本章从代入原理开始：许多参数是分布的函数$T(F)$，而$T(F_n)$用来估计它们。自助法把同样的原理用于统计量的抽样分布。我们用重采样计算标准误、偏差和四种区间，并证明自助法对均值给出正确答案，对最大值给出错误答案。随后介绍参数自助法、较早的刀切法以及重抽样检验。

## 目标

学完本章后，你可以：

- 将参数写成一个函数$T(F)$，并求它的代入估计值；
- 描述一个统计量的自助分布，对小样本精确计算，对大样本采用蒙特卡洛方法计算，并将统计误差与蒙特卡洛误差区分开来。
- 计算自助标准误、偏差和区间，并选择重抽样次数；
- 证明样本均值的自助法是一致的，而样本最大值的自助法不是。
- 使用参数自助法、刀切法和自助检验；
- 用带种子的生成器编写这些方法。

## 先决条件

在 P1 中，你需要总方差定律（@thm:total-variance）、强大数定律（@thm:strong-law），以及带 Berry-Esseen 界的中心极限定理（@thm:clt、@prop:berry-esseen、@prop:clt-polya）。你还需要极限$(1 + c_n/n)^n \to e^c$（@lem:clt-exp-limit）、置信区间（@def:confidence-interval）和蒙特卡洛方法（@def:monte-carlo-estimator、@thm:monte-carlo-error）。在第一章中，你需要经验分布函数、次序统计量、样本分位数和 Glivenko-Cantelli 定理（@def:desc-ecdf、@def:desc-order-statistics、@def:desc-sample-quantile、@thm:desc-glivenko-cantelli）。在第二章中，你需要抽样分布、delta 方法和 Slutsky 定理（@def:sdist-sampling-distribution、@prop:sdist-delta-method、@thm:sdist-slutsky）。在第三章和第四章中，你需要偏差、均方误差和最大似然估计量（@def:pest-bias、@def:pest-mse、@def:mle-mle）。
