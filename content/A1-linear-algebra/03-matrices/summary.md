---
title: 本章小结
---

- 一个$m \times n$矩阵$A$是一张数的表格，它作用于$\mathbb{R}^n$。向量$A\mathbf{x}$是$A$的各列以$\mathbf{x}$的元素为权重的组合。这些列是$\mathbf{e}_1, \dots, \mathbf{e}_n$的像，所以它们决定了这个映射。
- 平面的旋转、反射、剪切、伸缩和投影都是矩阵。每一个都保持网格线笔直、平行且等距。
- 乘积$AB$是“先做$B$，再做$A$”（@thm:product-composition）的矩阵。它的列是$A\mathbf{b}_j$，也可以按元素、按行，或按列乘行之和来计算。一般情况下$AB \neq BA$。
- 如果一个方阵$A$有某个$B$使$AB = BA = I$成立，它就是可逆的。对于方阵，两个方程中只需一个（@thm:one-sided-inverse）。乘积的逆是$(AB)^{-1} = B^{-1}A^{-1}$，顺序相反。
- 每个行初等变换都是在左边乘以一个初等矩阵。一个方阵可逆，当且仅当它是初等矩阵的乘积，也当且仅当它的行简化阶梯形是$I$；对$[\,A \;\, I\,]$进行高斯-约当消元可求出逆矩阵。
- 转置将行变为列，且$(AB)^{\mathsf T} = B^{\mathsf T}A^{\mathsf T}$。矩阵$A^{\mathsf T}A$对所有$A$都是对称的。
- 矩阵可以切成块，当切口对齐时逐块相乘。分块乘积能充分利用计算机的内存。
- 若消元不需要换行，则$A = LU$，乘数在$L$中，消元的结果在$U$中。若需要换行，则$PA = LU$。一个因式分解可解多个方程组，每个方程组需要两次三角求解。
- 对于图的邻接矩阵$A$，$A^k$的$(i, j)$元是从$i$到$j$长度为$k$的行走的条数。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $AB$ | 矩阵乘积，先算$B$，再算$A$ | @sec:product |
| $I_n$ | $n \times n$单位矩阵 | @sec:product |
| $I$ | 单位矩阵，其尺寸已明确 | @sec:product |
| $A^{-1}$ | $A$的逆 | @sec:inverses |
| $P_{ij}$ | 将第$i$行与第$j$行互换的初等矩阵 | @sec:elementary-matrices |
| $D_i(c)$ | 将第$i$行乘以$c \neq 0$的初等矩阵 | @sec:elementary-matrices |
| $E_{ij}(c)$ | $R_i \to R_i + cR_j$的初等矩阵 | @sec:elementary-matrices |
| $A^{\mathsf T}$ | $A$的转置 | @sec:transpose |
