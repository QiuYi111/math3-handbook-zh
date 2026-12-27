---
title: A5 的特征
---

## A5 的特征 {#sec:chor-a5-link link=A5}

本节将本章与A5章节联系起来，其余部分不依赖于此内容。

A5 第六章把从群到域的非零元素的同态$\lambda: G \to F^{\times}$称为$G$的特征。对有限群和$F = \mathbb{C}$，这些就是@def:rgal-linear-character的线性特征，即本章意义下次数为$1$的特征。由@thm:rgal-abelian-degree-one，它们是阿贝尔群的不可约特征。高次数的特征不是同态，而弗罗贝尼乌斯把原来的名称保留给了这些新函数。

A5 证明了特征的独立性（戴德金、阿廷）：不同的同态$\lambda_1, \dots, \lambda_k: G \to F^{\times}$作为$G$上的函数线性无关。证明如下。假设它们线性相关。在非平凡关系中，选非零系数最少的一个，并将$\lambda_i$编号，使该关系为$\sum_{i \le r} c_i\lambda_i = 0$，其中所有$c_i \ne 0$。则$r \ge 2$，因为$\lambda_1(1) = 1$。取$h$使$\lambda_1(h) \ne \lambda_2(h)$。在$hg$处计算该关系，再减去$\lambda_1(h)$倍的该关系在$g$处的值。由此对所有$g$得到$\sum_{2 \le i \le r}c_i(\lambda_i(h) - \lambda_1(h))\lambda_i(g) = 0$。这是一个更短的关系，且它在$\lambda_2$处的系数不为$0$，矛盾。

对于有限群在$\mathbb{C}$上的情形，@thm:chor-orthogonality给出了另一种证明：不同的线性特征标是不同的不可约特征标，因此它们是正交的。第一种证明无需有限性，适用于任意域，这对A5所需的域自同构而言是必要的。第二种证明还提供了更多内容：它可推广到更高度的特征标，而这些特征标并非同态。

人物起源于一个行列式。戴德金为每个$g \in G$取一个变量$x_g$，构造了群行列式$\det(x_{gh^{-1}})_{g, h}$。对阿贝尔群，它是线性形式$\sum_g \lambda(g)x_g$在线性特征$\lambda$上的乘积。对$S_3$，他发现了不能分解为线性形式的因子，并在1896年把问题交给了弗罗贝尼乌斯。@exr:chor-group-determinant记录了弗罗贝尼乌斯的解答：每个不可约表示给出一个因子，其指数等于该表示的次数。

对$C_2 = \{1, s\}$，群行列式为
$$ \det\begin{pmatrix} x_1 & x_s \\ x_s & x_1 \end{pmatrix} = x_1^2 - x_s^2 = (x_1 + x_s)(x_1 - x_s), $$
每个线性特征对应一个因子。对$C_3 = \{1, r, r^2\}$，矩阵是循环矩阵，其行列式$x_1^3 + x_r^3 + x_{r^2}^3 - 3x_1x_rx_{r^2}$是三个形式$x_1 + \lambda(r)x_r + \lambda(r)^2x_{r^2}$的乘积，其中$\lambda(r) = 1, \omega, \omega^2$。对$S_3$，行列式次数为$6$。由@exr:chor-group-determinant，它是来自$1$和$\operatorname{sgn}$的两个一次形式的乘积，再乘以来自平面的次数为$2$的形式的平方。
