---
title: 随机级数
---

设$X_1, X_2, \ldots$为相互独立的随机变量，并设$S_n = X_1 + \cdots + X_n$。级数$\sum_n X_n$是一个**随机级数**：对每个结果$\omega$，它都是实数项级数，可能收敛，也可能发散。事件$\{\sum_n X_n \text{ converges}\}$在改变有限项后不变，因此是尾事件。由柯尔莫哥洛夫的0-1定律（@thm:indep-kolmogorov-01），该事件的概率为$0$或$1$。@ex:indep-sign-series中的级数在模拟中展示了这两种情形。本节找出区分这两种情形的量。

## 部分和的均值与方差

对于符号等概率取正的级数，设$X_k = \varepsilon_k a_k$，其中系数为$a_k$，独立符号为$\varepsilon_k = \pm 1$。每个部分和的均值都是$0$。由@prop:indep-variance-pairwise可知方差可以相加，因此
$$ \operatorname{Var}(S_n) = \sum_{k \le n} a_k^2 . $$

::: example ex:slaw-sign-variances (带符号的级数)
当$a_k = 1/k$时，$S_n$的方差为$\sum_{k \le n} 1/k^2$，并增长到$\pi^2/6 = 1.6449$。当$a_k = 1/\sqrt{k}$时，方差为$\sum_{k \le n} 1/k$，它按$\log n$的量级增长，没有极限。

在@fig:slaw-opening中，第一个级数的二十条路径最后散布在约$\pm 2.5$的范围内，约为$\sqrt{1.6449} = 1.28$的两倍标准差。对于第二个级数，当$n = 10^5$时，标准差为$\sqrt{\sum_{k \le 10^5} 1/k} = \sqrt{12.09} = 3.48$，并且无界增长。
:::

方差有界本身并不能证明路径收敛。切比雪夫不等式限制的是单个部分和$S_n$的偏差，而收敛说的是某一项之后的所有部分和。而@sec:slaw-maximal同时限制所有这些部分和。

## 极限定律

当级数几乎必然收敛时，其和$S = \sum_n X_n$是一个随机变量。对于符号为$a_k = 1/k$的情况，$S$的分布是随机调和级数的分布。

::: example ex:slaw-harmonic-law (随机调和级数)
程序用种子$12$抽取$10^5$个$S_{1000} = \sum_{k \le 1000} \varepsilon_k / k$的样本。在$1000$之后的尾项方差为$\sum_{k > 1000} 1/k^2 < 0.001$，因此$S_{1000}$接近$S$。这些样本的均值为$0.0027$，方差为$1.6427$，接近精确值$0$和$\sum_{k \le 1000} 1/k^2 = 1.6439$。落在$[-0.05, 0.05]$内的样本比例除以$0.1$，可估计出$0$处的密度为$0.254$。在$2$附近，该估计值为$0.121$。

@fig:slaw-harmonic绘制了直方图。密度在$0$附近平坦，值接近$\frac14$，在$\pm 2$之后迅速下降。这个分布不是正态分布，因为方差为$1.64$的正态分布在$0$处的密度为$0.311$。
:::

::: figure fig:slaw-harmonic {fig=p3-slaw-harmonic width=0.8}
$10^5$个$\sum_{k \le 1000} \varepsilon_k / k$的样本的直方图，其中的符号等概率取正，并与方差同为$\pi^2/6$的正态密度（虚线）作对比。直方图在$0$附近平坦，在尾部下降得更快。
:::

## 为何级数决定强定律

强大数定律是关于平均值的陈述，而平均值来自一个级数。设$X_1, X_2, \ldots$相互独立，均值为$\mu$，并令$Y_k = (X_k - \mu)/k$。则
$$ \frac{S_n}{n} - \mu = \frac1n \sum_{k \le n} (X_k - \mu) = \frac1n \sum_{k \le n} k \, Y_k . $$
克罗内克引理（@lem:slaw-kronecker）指出，只要$\sum_k Y_k$收敛，右边就趋于$0$。因此，由随机级数$\sum_k (X_k - \mu)/k$收敛可推出强大数定律。若$X_k$的方差为$\sigma^2$，则该级数的方差和为$\sigma^2 \sum_k 1/k^2 < \infty$，与带符号的调和级数相同。

N6证明了对同分布、均值有限的成对独立变量成立的强大数定律（@thm:fub-strong-law），这是P1中大数定律（@thm:strong-law）的一般形式。其Etemadi证明用到截断和子序列。本章给出柯尔莫哥洛夫通过级数得到的经典证明。它需要相互独立，但能处理不同分布的变量（@thm:slaw-kolmogorov），并判定每个独立项级数是否收敛（@thm:slaw-three-series）。

::: check chk:slaw-random-series
1. 对于哪些实数$a$，$\sum_k \operatorname{Var}(\varepsilon_k / k^a)$是有限的？
2. 设$X_k$相互独立，满足$\mathbb{P}(X_k = 2^k) = \mathbb{P}(X_k = -2^k) = 2^{-k-1}$，其余情况下$X_k = 0$。求$\operatorname{Var}(X_k)$。$\sum_k X_k$是否几乎必然收敛？
3. 为什么和$S = \sum_k \varepsilon_k / k$不是尾变量，而级数收敛的事件却是尾事件？
:::
