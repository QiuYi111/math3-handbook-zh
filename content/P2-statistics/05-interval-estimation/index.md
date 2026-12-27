---
title: 置信区间
---

在 Student（戈塞特）的睡眠研究中，十名患者使用第二种药物时平均比使用第一种药物多睡$\bar x = 1.58$小时（@ex:desc-sleep-data）。1.58 是一个点估计。换另外十名患者会得到另一个均值，所以报告需要一个合理取值的范围。Student 的方法给出区间$[0.70, 2.46]$小时。该方法的设计使得它产生的所有可能样本区间中，有95%包含真实均值。@fig:cint-hundred-intervals展示了该方法在100个模拟研究中的运行情况。

::: figure fig:cint-hundred-intervals {fig=p2-cint-opening width=1}
一百个95%的$t$区间，每个区间来自一个大小为10的模拟正态样本，其均值为$\mu = 1.58$，标准差为$\sigma = 1.23$。垂直线为$\mu$。六个以强调色标出的区间没有覆盖它；预期数量为5。
:::

P1 采用第一个区间$\bar X_n \pm 1.96 \frac{S_n}{\sqrt n}$作为中心极限定理的应用（@def:confidence-interval）。它的水平只是近似的，且只适用于较大的$n$。本章根据第2章的定律，为小样本的正态数据构造具有精确水平的区间。本章讨论两样本、比例，以及任何有似然函数的模型。本章还说明，一种方法可能大幅偏离它声称的水平，并说明如何计算真实水平。

本章从“水平是方法本身的一个属性”这一含义开始（@sec:cint-meaning）。枢轴把一个分布定律转化为一个区间（@sec:cint-pivots）：先用于一个正态样本，再用于两个样本（@sec:cint-two-samples）。比例需要小心处理，因为数据是离散的（@sec:cint-proportion）。对于大样本，第4章的最大似然估计在每一种正则模型中都能给出区间：或者由其标准误得到（@sec:cint-wald），或者由似然本身得到（@sec:cint-likelihood）。最后两节讨论预测一个新观测值、选择样本量，以及一次给出多个区间。

## 目标

学完本章后，你可以：

- 说明置信区间的水平意味着什么，以及它不意味着什么；
- 利用枢轴构造一个区间，并推导出$t$区间、方差区间以及指数分布率参数的区间；
- 比较两个均值时，使用合并区间、Welch区间和配对区间；比较两个方差时，使用$F$定律；
- 给出比例的 Wald 区间、Wilson 区间和 Clopper-Pearson 区间，并用 Go 计算它们的精确覆盖概率；
- 利用最大似然估计构建瓦尔德区间和似然区间，并使用一种稳定方差的变换；
- 给出预测区间，求出达到所选宽度所需的样本量，并让多个区间同时成立。

## 预备知识

从P1你需要第一个置信区间（@def:confidence-interval），二项分布、泊松分布、正态分布和贝塔分布（@def:binomial、@def:poisson、@def:normal-law、@def:beta-law），并集界（@thm:union-bound），中心极限定理（@thm:clt）以及依分布收敛（@def:convergence-in-distribution）。从第一章你需要睡眠数据（@ex:desc-sleep-pairs），顺序统计量的分布律（@prop:desc-order-statistic-cdf）和DKW不等式（@thm:desc-dkw）。从第二章你需要正态样本的分布律（@thm:sdist-normal-sample、@cor:sdist-t-normal-sample），$t$和$F$分布（@def:sdist-t、@def:sdist-f），Slutsky定理（@thm:sdist-slutsky）以及delta方法（@prop:sdist-delta-method）。从第四章你需要Fisher信息以及最大似然估计的渐近正态性（@def:mle-fisher-information、@thm:mle-asymptotic-normal）。点$z_\alpha$、$t_{k,\alpha}$、$\chi^2_{k,\alpha}$和$F_{m,n,\alpha}$位于书末的表格中（@sec:p2-tables）。
