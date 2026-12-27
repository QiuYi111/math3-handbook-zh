---
title: 本章小结
---

- 特征表是一个方阵，其中的值为$\chi_i(g_j)$，行是不可约特征，列是共轭类（@def:ctab-table）。
- 列也相互正交：当$g$与$h$共轭时$\sum_\chi \chi(g)\overline{\chi(h)}$为$|C_G(g)|$，否则为$0$。所以表格给出了共轭类的大小，并且缺少的一行可由其余各行推出（@thm:ctab-column-orthogonality）。
- 核$\ker\chi = \{g : \chi(g) = \chi(1)\}$可以直接从所在的行读出，正规子群则是若干核的交。表格表明$G$是否为单群（@prop:ctab-kernel、@thm:ctab-normal-subgroups、@cor:ctab-simple）。
- 中心由满足对所有$\chi$都有$|\chi(g)| = \chi(1)$的元素组成，而$G'$是线性特征的核的交（@prop:ctab-centre，@prop:ctab-derived）。
- $G$中具有$N$在核内的特征，是$G/N$（@prop:ctab-lift）的提升。
- $G \times H$的表是这两个群的表的乘积，而$D_4$和$Q_8$有相同的表（@prop:ctab-direct-product，@prop:ctab-d4-q8）。
- $A_5$的表中有元素$\varphi = (1 + \sqrt{5})/2$和$1 - \varphi$，它再次表明$A_5$是单群（@thm:ctab-a5）。
- 类常数$a_{ijk}$统计$xy = g_k$在两个给定类中的解数，表格给出了这些数。共有$k|G|$对可交换的元素（@thm:ctab-class-constants，@prop:ctab-commuting-pairs）。
- 类矩阵两两可交换，它们的公共特征向量给出表的各行。Dixon方法在模一个满足$p \equiv 1 \pmod e$的素数下进行，并能恢复精确值（@alg:ctab-dixon，@alg:ctab-check）。
- 表格不给出元素的阶，也不给出幂映射，$D_4$和$Q_8$说明了这一点（@sec:ctab-limits）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $U_{\chi C}$ | 加权表，$\chi(g_C)$乘以 $C$的大小的平方根除以 $G$的阶，一个酉矩阵 | @sec:ctab-columns |
| $\ker\chi$ | 一个特征的核 $\chi$，具有 $g$ 的元素 $\chi(g) = \chi(1)$ | @sec:ctab-kernels |
| $\tilde{\chi}$ | 提升字符$\psi$：将$G \to G/N$与$G/N$的特征$\psi$复合 | @sec:ctab-kernels |
| $\varphi$ | 黄金比例 $(1 + \sqrt{5})/2$ | @sec:ctab-small |
| $a_{ijk}$ | 类常数，$z_k$在$z_i z_j$中的系数 | @sec:ctab-class-algebra |
