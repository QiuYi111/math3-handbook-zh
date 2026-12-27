---
title: 稀疏表示
---

一个包含256个样本的信号从$0$上升到$2.4$，下降到$-2$，然后跃升至$3$（@fig:sprs-coefficients）。我们保留其在正交基中的20个最大系数，舍去其余236个。在样本基中，误差占信号范数的92%；在傅里叶基中为20%；在哈尔基中为2.9%。

::: figure fig:sprs-coefficients {fig=c6-sprs-coefficients width=0.95}
左：信号。右：其在三个正交基中最大的60个系数的大小，按降序排列，对数尺度。
:::

一个信号在某个基底下可能只需要少数几项，在另一个基底下则需要许多项。我们首先测量$k$项能表现得有多好，然后通过去掉小的系数来去除噪声。接着我们离开正交基底。更大的向量族提供了更多表示信号的方式，我们寻找其中项数最少的一种。这种搜索在一般情况下是困难的。当向量彼此远离平行时，有两种方法可以解决这个问题：一种是贪心法，另一种是线性规划。最后，我们从数据中学习这个向量族。

## 目标

学完本章后，你可以：

- 求向量的最佳近似，使用$k$项，并对其误差进行界估。
- 比较哈尔基和傅里叶基在含跳跃的信号上的表现；
- 通过门限处理来清理噪声记录，并解释该门限值的选择依据。
- 计算矩阵的火花（spark）和相干性（coherence），并判断稀疏表示是否唯一。
- 手动和程序运行正交匹配追踪；
- 将基追踪（basis pursuit）表述为一个线性规划问题，并用一个证书证明某个向量是其解。
- 从数据中学习词典，并说明该方法所保证的内容。

## 先决条件

从 A1 中，你需要最小二乘法（@thm:least-squares-unique）和零空间（@def:null-space）；从 N7 中，你需要正交投影（@thm:hilb-decomposition）、帕塞瓦尔恒等式（@thm:hilb-parseval）和哈尔系（@prop:hilb-haar-complete）；从 P1 中，你需要正态分布律（@def:normal-law）和事件并集的上界（@thm:union-bound）；从 C4 中，你需要软阈值化（@def:prox-soft-thresholding）和线性规划（@def:lpsx-linear-program）。@sec:sprs-uncertainty继续讨论多诺霍-斯塔克（Donoho-Stark）不等式（@thm:uncp-donoho-stark）。

这里$\mathbb{K}$是$\mathbb{R}$或$\mathbb{C}$，并且$\langle u, v \rangle = \sum_i \overline{u_i} v_i$。不带下标的范数$\lVert x \rVert$是欧氏范数。矩阵$A$有$m$行、N$N$列$a_1, \dots, a_N$。对指标集合$S$，$A_S$是由列$a_j$组成、满足$j \in S$的矩阵；$x_S$存放$x$中这些指标对应的元素。
