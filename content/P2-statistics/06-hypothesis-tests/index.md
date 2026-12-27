---
title: 假设检验与 p 值
---

在学生睡眠研究中，十名患者用第二种药物时平均比用第一种药物多睡1.58小时（@ex:desc-sleep-data）。第五章将这个均值转化为区间$[0.70, 2.46]$小时。医生可能会问一个更具体的问题：到底有没有效果，还是当两种药物作用相同时，偶然也可能造成1.58小时的平均增益？假设检验用一个在看数据之前就定好的规则来回答这个问题。

::: figure fig:hyt-opening {fig=p2-hyt-opening width=1}
检验统计量$Z$在零假设下的分布为$\mathcal N(0, 1)$，在备择假设下的分布为$\mathcal N(2.5, 1)$。当$Z > 1.645$时，检验拒绝零假设。深色区域0.05是错误拒绝真零假设的概率；浅色区域0.196是漏掉备择假设（未能拒绝）的概率。
:::

如果数据落在零假设下不太可能出现的区域，检验就拒绝零假设。它可能以两种方式出错，@fig:hyt-opening把这两种错误都显示为面积。本章让其中一个面积保持很小，并让另一个尽可能小。

S22 把检验作为一种学校方法进行了介绍。本章证明该方法所用的事实。当零假设成立时，p 值为何服从均匀分布？为何$t$检验是检验正态均值的正确检验？卡方检验的自由度数目从何而来？

本章从检验的组成部分及其两种错误（@sec:hyt-logic）和 p 值（@sec:hyt-p-values）开始。Neyman-Pearson引理找出一种分布律对另一种分布律的最优检验（@sec:hyt-neyman-pearson），单调似然比将其推广到单侧假设（@sec:hyt-ump）。接着介绍正态数据的检验（@sec:hyt-t-tests）。对于其他模型，似然比给出一种检验，并具有卡方极限分布（@sec:hyt-likelihood-ratio）；皮尔逊对计数数据的检验就是它的一个特例（@sec:hyt-chi-squared）。最后一节把检验与第五章的区间联系起来，并同时讨论多种检验（@sec:hyt-duality）。

## 目标

学完本章后，你可以：

- 陈述一个问题的零假设与备择假设，并给出检验的显著性水平和功效函数。
- 计算一个p值，说明它衡量的是什么，以及它不衡量的是什么。
- 证明Neyman-Pearson引理，并利用单调似然比来寻找单侧假设的UMP检验；
- 在 Go 中执行单样本、配对和双样本$t$检验、Welch 检验以及$F$检验，并计算$t$检验的功效；
- 构建似然比检验，并利用威尔克斯定理求其近似显著性水平。
- 用皮尔逊统计量检验模型的拟合优度以及两个因素的独立性。
- 把检验转化为置信集，也能反过来做；并用霍尔方法控制多个检验中任何错误拒绝的概率。

## 预备知识

你需要二项分布、泊松分布和正态分布（@def:binomial、@def:poisson、@def:normal-law），以及分布函数和分位数变换（@def:distribution-function、@thm:quantile-transform）。你还需要并集上界（@thm:union-bound）、中心极限定理（@thm:clt）以及计数表的卡方统计量（@def:sim-chi-squared）。这些都来自P1。第一章的睡眠数据（@ex:desc-sleep-pairs）。第二章的正态样本的分布律（@thm:sdist-normal-sample、@cor:sdist-t-normal-sample）、$t$分布和$F$分布（@def:sdist-t、@def:sdist-f）以及Slutsky定理（@thm:sdist-slutsky）。第三章的指数族（@def:pest-exponential-family）。第四章的似然函数和最大似然估计的渐近分布（@def:mle-likelihood、@thm:mle-asymptotic-normal）。第五章的枢轴量和两样本区间（@thm:cint-pivot-interval、@thm:cint-two-sample-t、@prop:cint-welch），以及似然区间（@prop:cint-likelihood-asymptotic）。分位点$z_\alpha$、$t_{k,\alpha}$、$\chi^2_{k,\alpha}$和$F_{m,n,\alpha}$列在本书末尾的表中（@sec:p2-tables）。
