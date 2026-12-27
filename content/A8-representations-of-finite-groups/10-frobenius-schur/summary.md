---
title: 本章小结
---

- 若实矩阵能给出该不可约表示，则称为实类型；若其特征标非实值，则称为复类型；否则称为四元数类型（@def:fsi-type）。
- $\chi$是实值的当且仅当$V \cong V^*$，也当且仅当$V$具有非零不变双线性型。这个双线性型在相差一个标量的意义下唯一：实类型时为对称型，四元数类型时为交替型（@prop:fsi-self-dual，@prop:fsi-form-type，@thm:fsi-real-realizable）。
- 对于三种类型，示性数$\nu(\chi) = \frac{1}{|G|}\sum_g \chi(g^2)$分别为$1$、$0$或$-1$（@thm:fsi-indicator）。
- $g$的平方根的个数为$\sum_\chi \nu(\chi)\chi(g)$；在$S_n$中，平方等于$1$的元素有$\sum_\lambda f^\lambda$个（@thm:fsi-square-roots，@cor:fsi-symmetric-involutions）。
- 实值不可约特征的个数等于实类的个数（@prop:fsi-real-count，@cor:fsi-odd-order）。
- 对于每个实型或四元数型特征标，或每个复型特征标对，$\mathbb{R}[G]$在$\mathbb{R}$、$\mathbb{H}$或$\mathbb{C}$上相应有一个因子。当为$Q_8$时，舒尔指数$m_{\mathbb{Q}}(\psi)$为$2$（@thm:fsi-real-wedderburn，@def:fsi-schur-index）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\nu(\chi)$ | 一个特征的弗罗贝尼乌斯-施图尔指标 $\chi$ | @sec:fsi-indicator |
| $W_{\mathbb{C}}$ | 实表示的复化 $W$ | @sec:fsi-real-algebra |
| $m_F(\chi)$ | $\chi$在域$F$上的舒尔指数 | @sec:fsi-real-algebra |
