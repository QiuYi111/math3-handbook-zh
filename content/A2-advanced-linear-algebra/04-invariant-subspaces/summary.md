---
title: 本章小结
---

- 子空间的和$V_1 + \dots + V_k$是直和，当且仅当其中每个向量的分解方式唯一。以下五个条件等价：分解唯一；只有$0 + \dots + 0$这种分法得到零；每个$V_j$与前面各子空间的和的交只有$0$；维数相加；各组基拼在一起是一组基（@thm:inv-direct-sum-many）。两两交为零还不够。
- 外直和的空间由所有列表$(v_1, \dots, v_k)$构成。子空间的直和是它的一个副本。
- 每个有限维空间的子空间都有一个补空间，且通常有多个（@thm:inv-complement-exists）。
- 投影是满足$P^2 = P$的算子。投影与互补子空间对一一对应：$V = \operatorname{im} P \oplus \ker P$，并且$I - P$沿$\operatorname{im} P$投影到$\ker P$上（@thm:inv-projection-correspondence）。在$F^n$中，用$U$和$W$的基把$P = M \operatorname{diag}(I, 0) M^{-1}$写成矩阵$M$。$\mathbb{R}^n$上的投影是正交投影，当且仅当$P^{\mathsf T} = P$。
- 一个子空间$U$在$T$作用下是不变的，当且仅当$T$将其映射到自身。核、像空间和特征子空间都是不变的，不变直线是特征向量所在的直线。$v, Tv, T^2 v, \dots$的张成空间是包含$v$的最小不变子空间。
- 不变子空间给出分块上三角矩阵$\begin{bmatrix} A & B \\ 0 & D \end{bmatrix}$，其中$A$是限制$T|_U$的矩阵，$D$是商算子$T/U$的矩阵。两个互相补的不变子空间给出分块对角矩阵。特征多项式是$\chi_{T|_U} \chi_{T/U}$。
- 算子可三角化，当且仅当其特征多项式能分解成一次因式，因此在$\mathbb{C}$上总是可以（@thm:inv-triangularization）。对角线元素就是特征值。约化法每次算出一个特征向量，逐步得到三角形式。实算子有一个维数为$1$或$2$的不变子空间。
- 交换的算子会保持彼此的核、像和特征子空间。在$\mathbb{C}$上，它们有公共特征向量和公共三角基；交换的可对角化算子有公共的特征向量基。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $V_1 \oplus \dots \oplus V_k$ | 几个空间的直和，内部或外部 | @sec:inv-direct-sums |
| $T\rvert_U$ | 在不变子空间上的算子限制 | @sec:inv-invariant |
| $T/U$ | 商空间 $V/U$ 上由 $T$ 所诱导的算子 | @sec:inv-block-triangular |
