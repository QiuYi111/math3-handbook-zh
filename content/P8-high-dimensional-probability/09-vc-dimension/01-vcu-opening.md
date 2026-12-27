---
title: 一个集合和所有集合
---

设$X_1, \ldots, X_N$是可测空间$S$中的独立随机点，它们都服从相同的分布$P$。样本的**经验测度**$P_N$给每个点赋予质量$\frac1N$。因此，对可测集$A$和可积函数$f$
$$ P_N(A) = \frac1N \sum_{i=1}^N \mathbf{1}_A(X_i) , \qquad P_N f = \frac1N \sum_{i=1}^N f(X_i) , $$ {#eq:vcu-empirical}
我们记$P(A)$和$Pf = \int f \, dP$为真实值。对一个集合$A$，霍夫丁不等式（@thm:hoeffding）说明
$$ \mathbb{P}\big( \lvert P_N(A) - P(A) \rvert \ge t \big) \le 2 e^{-2Nt^2} \qquad (t > 0) . $$ {#eq:vcu-one-set}
取$N = 1{,}000$和$t = 0.05$时，上界为$0.013$。现在让程序先查看样本，再选择集合$A$。此时集合依赖于样本，而@eq:vcu-one-set对此没有说明。问题在于：程序可能选择的所有集合上，误差的上确界能有多大。

::: example ex:vcu-half-lines (直线上的两类集合)
设$P$是$\mathbb{R}$上具有密度的概率分布。

*半直线。* 对集合$(-\infty, t]$，最大误差为$D_N = \sup_t \lvert F_N(t) - F(t) \rvert$，其中是$P_N$和$P$的分布函数。格利文科–坎特利定理说明$D_N \to 0$几乎必然成立（@prop:slaw-glivenko-cantelli）。在@fig:vcu-opening中，它以$1/\sqrt N$的速度下降。

*有限集合。* 集合$A = \{X_1, \ldots, X_N\}$有$P_N(A) = 1$，且$P(A) = 0$。因此，对每组样本和每个$N$，所有有限集合上的最大误差都是$1$。
:::

误差$\sqrt N (P_N f - Pf)$中心化并缩放后，其中$f$遍历某一类函数，这样得到的误差族称为**经验过程**。一类集合也是一类函数：取指示函数$\mathbf{1}_A$。

## 上确界法则

不可数多个随机变量的上确界未必可测。本章中，$\mathcal{A}$是$S$的非空可测子集类，$\mathcal{F}$是定义在$S \to \mathbb{R}$上的非空可测函数类。定理对这样的类取上确界时，都假定以下规则成立。

1. 存在一个可数子类，使得类中每个成员在$S$的每一点处，都是该子类中某个序列的极限。对集合来说，这是对指示函数而言。
2. 对类$\mathcal{F}$，存在函数$F$，使得对所有$f \in \mathcal{F}$，都有$\lvert f \rvert \le F$，且$PF < \infty$。

由控制收敛定理，$f_k \to f$给出$P f_k \to P f$，并且对每个样本也有$P_N f_k \to P_N f$。因此，本章中每个类上的上确界都等于可数子类上的上确界，且对每个样本以及对两个样本同时成立。它是期望有限的随机变量。

半直线$(-\infty, t]$满足这一规则：取递减到$t$的有理数$t_k$。同样的想法适用于矩形，也适用于平面上的紧凸集，它们是顶点为有理坐标的多边形的递减极限。对闭半空间$\{x : \langle a, x \rangle \le b\}$，取有理数$a_k \to a$和有理性$b_k > b$，使得$b_k \to b$且$\lvert a_k - a \rvert / (b_k - b) \to 0$。那么当$k$充分大时，每个$x$都在正确的一侧。全体$\mathbb{R}$的有限子集不满足这一规则，但对有密度的分布，其上确界是常数$1$。

::: check chk:vcu-opening
1. 设$\mathcal{A}$有$M$个成员。用联合界和@eq:vcu-one-set估计$\mathbb{P}(\sup_{A \in \mathcal{A}} \lvert P_N(A) - P(A) \rvert \ge t)$。取$N = 1{,}000$和$t = 0.05$，当$M$满足什么条件时，上述界小于$1$？
2. 为什么对每个集合$A$成立的强大数定律，不能给出对上确界的结论？
3. 设$P$是$S = \{0, 1\}$上均匀硬币的概率分布，并设$\mathcal{A}$包含$S$的所有子集。求样本中有$k$个1时的$\sup_{A} \lvert P_N(A) - P(A) \rvert$。
:::
