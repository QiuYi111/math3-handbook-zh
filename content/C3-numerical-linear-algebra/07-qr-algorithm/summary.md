---
title: 本章小结
---

- QR算法$A_{k - 1} - s_k I = Q_k R_k$、$A_k = R_k Q_k + s_k I$是关于$I$的同时迭代；其最后一行进行带有位移$s_k$（@sec:qra-subspace）的逆迭代。
- 用反射将$A$化为赫申伯格形式，需要$10 n^{3} / 3$次浮点运算；将对称矩阵化为三对角形式，需要$4 n^{3} / 3$次浮点运算。两者的逆向误差都较小（@thm:qra-hessenberg-reduction）。
- 对一个Hessenberg矩阵进行QR步骤需要$6 n^{2}$次浮点运算（@prop:qra-step-cost）。根据隐式Q定理，$Q$的第一列决定了未约化矩阵的步骤（@thm:qra-implicit-q）。
- 雷利移位在局部上呈二次收敛，对称矩阵则呈三次收敛（@thm:qra-rayleigh-quadratic），但可能停滞（@prop:qra-rayleigh-fails）。威尔金森移位对每一个对称三对角矩阵均能收敛（@thm:qra-wilkinson-global）。
- 弗朗西斯步在实数运算中，通过让鼓包逐步向对角线前进，实现两个共轭移位（@def:qra-francis-step，@prop:qra-double-shift-real）。消去需要一个舍入（@prop:qra-deflation），而发生异常移位时会打破循环。
- 每个实矩阵都有实Schur型（@thm:qra-real-schur）。回代可求出特征向量（@alg:qra-schur-vectors）；多项式的根就是其伴随矩阵的特征值。
- 分治法把三对角矩阵拆成两半，再加上一个秩一改动。后者的特征值是secular方程（@thm:qra-secular）的根。分治法约需$4 n^{3} / 3$次浮点运算（@prop:qra-cuppen-cost）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\bar Q_k$ | $k$个QR步骤的正交因子的乘积$Q_1 \cdots Q_k$ | @sec:qra-subspace |
