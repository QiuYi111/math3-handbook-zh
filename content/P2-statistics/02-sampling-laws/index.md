---
title: 抽样分布：卡方分布、t 分布和 F 分布
---

从正态分布中取五个数，计算两个统计量：均值$\overline{X}$和样本方差$S^2$。这样做1000次，画出这1000个点$(\overline{X}, S^2)$。然后用指数分布的五个数做同样的事。@fig:sdist-opening显示了这两个点云。左图中，均值大并不能说明数据的离散程度大。右图中，均值大的点往往方差也大。

::: figure fig:sdist-opening {fig=p2-sdist-opening width=1}
每个点代表一个大小为5的样本：横轴是该样本的均值$\overline{X}$，纵轴是它的样本方差$S^2$，共1000个样本。左图：样本来自$\mathcal{N}(1, 1)$。这1000对数值的相关系数是0.00，点云没有倾斜。右图：样本来自均值为1的指数分布，它的方差也是1。相关系数为0.70，点云向右上方延伸。
:::

左图体现的是一条定理。对正态样本，$\overline{X}$和$S^2$是相互独立的随机变量，而且各自的分布完全已知：$\overline{X}$服从正态分布，$S^2$是某个卡方变量的倍数。右图说明这条定理需要正态分布这一条件。对指数分布来说，一个样本里如果出现很大的值，它的均值和离散程度会同时变大。

这种独立性是小样本统计方法的基础。1908年，都柏林吉尼斯公司的酿酒师W. S. Gosset需要知道由四个或十个数组成的样本的$\frac{\overline{X} - \mu}{S}$的分布。如果$\overline{X}$和$S$相互独立，这个分布就不依赖于未知的$\sigma$，它服从学生$t$分布。本书中正态模型下的每一个精确检验和置信区间，都遵循同样的模式。

## 目标

学完本章后，你可以：

- 计算任意分布下$\overline{X}$和$S^2$的均值和方差，并分清统计量和参数；
- 使用多元正态分布：仿射变换、密度、互不相关的块之间的独立性、旋转；
- 证明：标准正态向量作投影后，它的长度平方服从卡方分布；并证明正态样本的$\overline{X}$与$S^2$相互独立；
- 推导$t$分布和$F$分布，并在Go中计算它们的分布点；
- 对大样本使用Slutsky定理和delta方法。

## 预备知识

你需要P1中的正态分布、伽马分布、贝塔分布、卡方分布和柯西分布（@def:normal-law、@def:gamma-law、@def:beta-law、@def:cl-chi-squared、@def:cauchy-law），还需要变量替换（@thm:jd-change-of-variables）、协方差（@def:covariance、@thm:variance-of-sum）和矩母函数（@def:mgf、@thm:mgf-sum-independent、@thm:mgf-uniqueness）。极限定理是@thm:weak-law和@thm:clt，以及@def:convergence-in-distribution和@def:convergence-in-probability。你需要A1中的正交矩阵和投影矩阵（@def:orthogonal-matrix、@prop:orth-projection-matrix）、迹（@def:trace）、半正定矩阵（@def:positive-semidefinite）和Cholesky分解（@thm:cholesky）。你需要N2中$\mathbb{R}^n$上的变量替换（@thm:change-of-variables）。第一章定义了独立同分布样本（@def:desc-iid-sample）、样本均值$\overline{X}$和样本方差$S^2$，后者的除数是$n - 1$（@def:desc-sample-variance）。
