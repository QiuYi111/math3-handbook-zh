---
title: 应用：协方差估计与稀疏恢复
---

在$\mathbb{R}^n$中取$N$个点作为样本，只能部分看出分布的形状。@fig:aps-opening给出了平面中一个高斯向量的三组样本。若$n$很大，且每个方向上的形状都必须正确，那么$N$至少要多大的规模？

::: figure fig:aps-opening {fig=p8-aps-opening width=0.9 panels=3}
平面中高斯向量的椭圆$\langle x, \Sigma^{-1} x \rangle = 4$用虚线画出，同一椭圆用样本矩阵$\Sigma_N$求出，用实线画出。圆点表示样本。(a) $N = 5$。(b) $N = 20$。(c) $N = 200$。框外的点没有画出。
:::

本章的第二个问题数据量少于未知数。我们已知向量在$\mathbb{R}^n$中的$m$个线性测量值，且$m$远小于$n$。如果该向量仅有少数非零坐标，则可通过凸优化程序从这些测量值中恢复出该向量。

两个答案都用到行相互独立的随机矩阵，这样的矩阵几乎保持某集合中各向量的长度。第一个问题中的集合是整个球面。第二个问题中的集合只是球面的一小部分，Gordon 定理把这部分的宽度转化为足够多的测量次数。

## 目标

本章结束时，你将能够：

- 说出对子高斯向量和有界向量要得到协方差矩阵，需要多少个样本；
- 用特征值间隙界定第一主成分的误差；
- 用凸锥和矩阵的核描述向量的精确恢复；
- 计算稀疏向量和低秩矩阵所需的足够多的高斯测量次数；
- 证明随机矩阵的受限等距性质，并将它同时用于所有稀疏向量；
- 界定了有界集的一个随机截面的规模，以及含噪声恢复的误差；
- 计算最小$\ell^1$范数解。

## 先决条件

第一章：@prop:sgv-norm、@sec:sgv-psi1、@lem:sgv-product、@eq:sgv-bernstein-weights。第二章：@sec:rvd-isotropic、@def:rvd-sub-gaussian、@prop:rvd-product、@ex:rvd-basis。第五章：@thm:lsi-herbst、@thm:lsi-poincare。第六章：@prop:rmn-volume、@eq:rmn-net-symmetric、@ex:rmn-coupon、@cor:rmn-isometry、@thm:rmn-davis-kahan。第七章：@cor:mci-expectation、@eq:mci-effective-rank。第八章：@thm:gcp-sudakov-fernique、@thm:gcp-gaussian-matrix、@prop:gcp-width、@prop:gcp-width-table、@thm:gcp-escape、@exr:gcp-sparse。A1：@thm:spectral-real、@thm:norm-sigma。A2：@cor:man-weyl。P1：@thm:union-bound。

向量是列向量，$\lvert x \rvert$是欧几里得长度，且$\lVert x \rVert_1 = \sum_i \lvert x_i \rvert$。矩阵的范数等于其最大奇异值。$x$的支撑集是$\{ i : x_i \ne 0 \}$；若支撑集至多有$s$个元素，则称$x$为$s$-稀疏向量。如同第8章，$a_k$是标准高斯向量在$\mathbb{R}^k$中的平均长度，因此$\sqrt{k - 1} \le a_k \le \sqrt k$。程序在`examples/P8/recovery/`中。
