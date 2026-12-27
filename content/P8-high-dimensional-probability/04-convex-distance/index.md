---
title: 塔拉格兰的凸距离不等式
---

一个有$200$行、每行$200$列的矩阵有$40{,}000$个元素。每个元素由掷一枚均匀硬币选为$1$或$-1$。该矩阵的算子范数最大可达$200$。在$1{,}000$次运行中，它始终介于$26.9$与$28.8$之间。@fig:tcd-norms给出了这些取值，以及三个较小规模下的取值。

::: figure fig:tcd-norms {fig=p8-tcd-norms width=1.0 panels=4}
随机$n \times n$个符号矩阵的算子范数直方图，对应$n = 25$、$50$、$100$和$200$，每个$n$各取$1{,}000$个矩阵。各图宽度相同，均为$4$个单位。中位数（竖线）分别为$9.19$、$13.43$、$19.39$和$27.79$，标准差分别为$0.34$、$0.35$、$0.34$和$0.31$。
:::

改变一个元素，范数至多改变$2$。有界差分不等式只用到这一点，它允许的波动是数量级$200$的，所以在这里几乎说明不了什么。但范数还是凸的，并且是元素在欧几里得距离下的利普希茨函数。

本章用能体现凸性的方法，测量点到乘积空间中集合的距离。存在一个适用于所有乘积空间、且不依赖维度的不等式，对该距离成立。它为随机矩阵的范数以及穿过$N$个随机点的最短路径长度，给出了宽度恒定的窗口。

## 目标

学完本章后，你可以：

- 计算点到有限集合的凸距离；小集合用手算，较大的集合用算法。
- 对坐标个数作归纳，证明塔拉格兰德不等式；
- 证明：一个凸的利普希茨函数，在独立且有界变量下，无论在哪个维度，其值都接近其中位数。
- 寻找能证明函数值的权重，并据此得到其尾部概率的一个界；
- 将其应用于随机矩阵的范数、递增子序列和最短路径；
- 说明该方法不提供什么。

## 先决条件

第3章：@lem:cms-median-mean、@prop:cms-cube、@thm:cms-gauss。P1：@sec:rv-quantiles、@thm:markov-inequality、@thm:union-bound、@thm:hoeffding、@thm:clt。P3：@exr:mart-mcdiarmid。A1：@thm:norm-sigma、@thm:spectral-real。N3：@thm:cpt-heine-borel、@thm:cpt-sequential-equivalence。N6：@thm:lsp-holder、@thm:fub-tonelli、@thm:rmk-regular、@thm:lsp-projection。N7：@thm:hahn-norming。

本章中，$S_1, \ldots, S_n$ 是 $\mathbb{R}^d$ 的非空闭子集，且 $S = S_1 \times \cdots \times S_n$。随机点 $X = (X_1, \ldots, X_n)$ 的坐标相互独立，且 $X_i$ 的取值在 $S_i$ 中。我们记 $\mathbb{P}(A)$ 表示 $\mathbb{P}(X \in A)$。如同第3章，$\lvert x - y \rvert$ 表示欧几里得距离，$d_H(x, y)$ 表示 $x$ 和 $y$ 取值不同的坐标个数，$Mf$ 是 $f(X)$ 的中位数。若 $x_i \ne y_i$，则数 $\mathbf{1}_{x_i \ne y_i}$ 为 $1$；否则为 $0$。

程序位于`examples/P8/convexdist/`。
