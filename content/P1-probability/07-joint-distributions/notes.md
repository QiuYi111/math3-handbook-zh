---
title: 补充阅读
---

## 历史

约瑟夫·贝特朗在他1889年出版的概率论著作的开头部分提出了他的弦问题[@bertrand1889]。在他看来，这三个答案说明：在说明如何选取之前，“一条随机弦”没有意义。这个问题后来成为提醒人们不要对无限集合随意使用“随机”一词的经典例子。

伊雷内-朱尔·比安奈梅于1853年证明，一组独立误差之和的方差等于各个误差的方差之和[@bienayme1853]。他用这个结论来估计平均值的误差，如@ex:jd-sample-mean所示。

奥古斯丁-路易·柯西于1821年证明了他的求和形式的不等式，赫尔曼·阿曼杜斯·施瓦茨于1888年证明了积分形式的一个不等式[@steele2004，第1章]。用关于$t$的二次式给出@thm:cauchy-schwarz-expectation的证明，沿用的是施瓦茨的方法。

## 后续内容与本节的联系

第8章讨论在给定一个变量的条件下另一个变量的分布。$Y$在给定$X = x$时的条件密度是$f_{X,Y}(x, y) / f_X(x)$；对于二元正态分布，它是正态分布，均值为$\rho x$。这就是高尔顿回归线。第9章给出@sec:jd-sums的第二个证明：相互独立的随机变量之和的生成函数等于各自生成函数的乘积。第10章用@thm:variance-of-sum证明弱大数定律，第11章证明大量相互独立的随机变量之和近似服从正态分布。N2第11章证明了@sec:jd-change-of-variables中用到的平面变量替换。 N2

## 进一步阅读

威廉·费勒（1968）论述了离散变量的联合分布、和与协方差，并附有许多例题 [@feller1968]。格雷戈里·格里姆特和戴维·斯蒂扎克（2020）介绍了联合密度、变量变换以及二维正态分布律 [@grimmett2020]。约瑟夫·布利茨斯坦和杰西卡·韩（2019）通过故事解释了联合分布和多元正态分布律 [@blitzstein2019]。帕特里克·比灵斯利（1995）基于测度论构建了乘积测度与独立性 [@billingsley1995]。

## 兰兰

Mathlib把两个随机变量的独立性写作`ProbabilityTheory.IndepFun X Y μ`，记号为`X ⟂ᵢ[μ] Y`。期望的乘积是`ProbabilityTheory.IndepFun.integral_mul_eq_mul_integral`。协方差是`ProbabilityTheory.covariance X Y μ`，记号为`cov[X, Y; μ]`。于是，`ProbabilityTheory.IndepFun.covariance_eq_zero`是@prop:jd-covariance-rules的第4部分，`ProbabilityTheory.IndepFun.variance_add`是@thm:variance-of-sum在二元情形下的特例。相互独立的随机变量之和的分布律是测度的卷积`MeasureTheory.Measure.conv`，而`ProbabilityTheory.gaussianReal_conv_gaussianReal`就是@ex:jd-normal-sum。
