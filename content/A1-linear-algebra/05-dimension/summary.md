---
title: 本章小结
---

- 向量$\mathbf{v}_1, \dots, \mathbf{v}_k$线性无关，是指只有平凡组合才得到$\mathbf{0}$（@def:linearly-independent）。它们线性相关，当且仅当其中一个是其余向量的线性组合。在张成空间外添加一个向量，仍保持列表线性无关。
- $A$的列向量线性无关，当且仅当$N(A) = \{\mathbf{0}\}$，即每列都是主元列（@prop:independence-test）。
- 交换引理：$m$个线性无关的向量在$n$个向量的张成空间中满足$m \le n$（@thm:exchange）。证明将问题转化为一个未知数个数多于方程个数的齐次线性方程组。
- 一组基是线性无关且能张成空间的向量列表。每个向量表示成基的线性组合的方式唯一。每个有限的生成列表都包含一组基，每个线性无关的列表都能扩展成一组基（@thm:basis-exists）。
- 有限维空间的所有基都有相同的长度，即其维数：$\dim \mathbb{R}^n = n$，$\dim \mathcal{P}_n = n + 1$，$\dim \mathbb{R}^{m \times n} = mn$。一个子空间的维数比整个空间小，除非它就是整个空间。在维数为$n$的空间中，$n$个向量只要线性无关，或者能张成空间，就构成一组基。
- $A$的主元列构成$C(A)$的一组基，特解构成$N(A)$的一组基。因此$\dim C(A) = \operatorname{rank} A$，并且$\dim N(A) = n - \operatorname{rank} A$。
- 坐标向量$[\mathbf{x}]_{\mathcal{B}}$列出了$\mathbf{x}$关于基$\mathcal{B}$的线性组合系数。坐标保持向量加法和数乘，因此一个维数为$n$的空间的作用类似于$\mathbb{F}^n$。在$\mathbb{R}^n$中，$[\mathbf{x}]_{\mathcal{B}} = B^{-1}\mathbf{x}$。
- 一个秩为$r$的$m \times n$矩阵有四个基本子空间。行空间$C(A^{\mathsf T})$和零空间$N(A)$位于$\mathbb{R}^n$中，其维数分别为$r$和$n - r$。列空间$C(A)$和左零空间$N(A^{\mathsf T})$位于$\mathbb{R}^m$中，其维数分别为$r$和$m - r$。对$[\,A \mid I\,]$进行一次化简可得到每个子空间的一组基。行秩等于列秩（@thm:row-rank-column-rank）。
- 对于子空间$U$和$W$，有$\dim (U + W) + \dim (U \cap W) = \dim U + \dim W$（@thm:dimension-of-sum）。因此，在$\mathbb{R}^3$中，过$\mathbf{0}$的两个平面至少相交于一条直线。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\dim V$ | $V$的维数，基中向量的个数 | @sec:dimension-of-a-space |
| $[\mathbf{x}]_{\mathcal{B}}$ | $\mathbf{x}$在基$\mathcal{B}$下的坐标向量 | @sec:coordinate-vectors |
| $C(A^{\mathsf T})$ | $A$的行空间，即其各行张成的空间 | @sec:four-subspaces |
| $N(A^{\mathsf T})$ | $A$的左零空间，即满足$\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$的向量$\mathbf{y}$所构成的空间 | @sec:four-subspaces |
