---
title: 本章小结
---

- Schur：每个复方阵都可写成$A = QTQ^*$，其中$Q$是酉矩阵，$T$是上三角矩阵，且$\lVert A \rVert_F^2 = \sum |\lambda_j|^2 + \sum_{j < k} |t_{jk}|^2$。
- 算子是正规的当且仅当$T^*T = TT^*$。这当且仅当对每个$v$都有$\lVert Tv \rVert = \lVert T^*v \rVert$，也当且仅当$T = A + iB$的两部分$A$和$B$可交换。
- 复谱定理：算子有由特征向量构成的正交规范基，当且仅当它是正规的。此时$T = \lambda_1P_1 + \dots + \lambda_mP_m$，其中$P_j$是正交投影。
- 正规算子的数值域是以特征值为顶点的凸多边形。
- 实正规算子在某个正交规范基下的矩阵由实数和对角线上的块$\begin{pmatrix} a & -b \\ b & a \end{pmatrix}$组成。
- 可交换的正规算子族有同一个由特征向量构成的正交规范基。正规矩阵可以通过 Hermite 矩阵$A + cB$和 Jacobi 方法对角化。
- 算子是正的当且仅当它是自伴的且$\langle v, Tv \rangle \ge 0$。这当且仅当它的特征值都不小于 0，也当且仅当$T = R^*R$。正算子有唯一的正平方根$\sqrt T$。
- 极分解：$T = U\sqrt{T^*T}$，其中$U$是酉矩阵。正因子唯一；当$T$可逆时，$U$也唯一。
- 算子的奇异值分解：$Tv = \sum_k \sigma_k\langle e_k, v \rangle f_k$，其中$e_k$和$f_k$是正交规范基，$\sigma_k$是奇异值。
- 牛顿法$X \leftarrow \frac12(X + X^{-*})$收敛到酉极因子，在接近收敛时，每一步正确数字的位数大约翻倍。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\sqrt{T}$ | 正算子的正平方根 | @sec:spec-positive |
| $\lVert A \rVert_F$ | 矩阵的弗罗贝尼乌斯范数 | @sec:spec-schur |
