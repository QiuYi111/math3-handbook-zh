---
title: 条件期望与遍历分解
---

若一个系统不是遍历的，就存在一个测度严格介于$0$和$1$之间的集合，任何轨道都不会离开它。如果这部分本身也不遍历，可以再往下分。这个过程会结束吗？会不会以遍历系统结束？环面上的映射$(x, y) \mapsto (x, y + x)$说明了难点所在。它保持每一条由@fig:edc-opening定义的圆周，而且在几乎每个圆周上都是遍历的。但圆周有不可数多个，每个的测度都是$0$。

本章借助条件期望，在每个部分上构造一个测度。因此，标准空间上的每个系统都是遍历系统的一种平均，且这种表示方式唯一。在每个因子上，一个系统就是各纤维上测度组成的一族。由此得到因子上的连接，以及以因子上的函数为标量的线性代数。第11章用这些工具证明 Furstenberg 定理。

::: figure fig:edc-opening {fig=n16-edc-opening width=0.95}
四个圆周上$(x, y) \mapsto (x, y + x)$的轨道各自的前$60$个点。在圆周$x = \frac13$上，轨道有三个点。在另外三个圆周上，$x$是无理数，轨道均匀地布满该圆周。
:::

## 目标

学完本章后，你可以：

- 从一个不变 σ-代数得到因子映射，反过来也从因子映射得到不变 σ-代数；
- 计算条件测度，并证明它们在标准空间上存在；
- 求系统的遍历部分，并证明它们遍历且唯一；
- 构建关于因子的相对独立连接，并用于乘积条件期望的积分；
- 通过比较两个系统的特征函数，证明它们不相交。

## 预备知识

从本卷中，你需要：标准系统和可逆系统，以及因子（@def:mps-standard、@def:mps-invertible、@def:mps-factor）；σ-代数$\mathcal{I}$（@def:bkh-invariant-algebra、@lem:bkh-invariant）；点态遍历定理（@thm:bkh-birkhoff）。@sec:edc-joinings还用到了弱混合系统（@thm:wmx-eigenfunctions）、离散谱（@def:kpm-discrete）和连接的定义（@def:orn-joining）。@sec:edc-unique用到了极点（@thm:uqe-extreme）和熵（@def:kse-entropy）。从 P3 中，你需要条件期望（@thm:cexp-existence-l1、@thm:cexp-properties）；从 N6 中，你需要 Riesz 关于测度的定理（@thm:rmk-riesz）。

本章中$(X, \mathcal{B}, \mu, T)$是一个系统，即一个带有保持测度的映射的概率空间。标准空间是紧度量空间的博雷尔子集，并在其博雷尔集合上定义了一个概率测度。在每一条陈述中，我们会说明该空间是否必须是标准空间，以及$T$是否必须可逆。
