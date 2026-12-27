---
title: 本章小结
---

- 预条件子$M$使$M^{-1} A$更接近单位矩阵，代价是每步求解一次$M$。在$63 \times 63$模型问题上，IC(0)、MIC和SSOR把118步CG减少到51、36和34步。
- PCG在$\mathcal{K}_k(M^{-1} A, M^{-1} b)$上最小化误差的能量范数，其残差在$M^{-1}$内积下正交，其系数给出$\hat{A}$的Lanczos矩阵（@prop:pcd-pcg）。
- 左、右及分裂预条件GMRES搜索同一个空间，并分别最小化$\lVert M^{-1} r \rVert$、$\lVert r \rVert$和$\lVert M_1^{-1} r \rVert$（@prop:pcd-left-right-norms）。灵活GMRES允许$M$每步都改变（@def:pcd-flexible-gmres）。
- 具有常数$c_1$和$c_2$的谱等价给出$\kappa(M^{-1} A) \le c_2 / c_1$（@thm:pcd-equivalence）。Jacobi缩放在最佳对角缩放的因子$q$以内（@thm:pcd-van-der-sluis）。
- 不完全因式分解舍去模式之外的填入。它们对M矩阵存在，并给出正则分裂（@thm:pcd-meijerink），但对其他正定矩阵可能中断。ILU($p$)按填充层次扩大模式，ILUT则按大小扩大模式。
- IC(0)使$\kappa$保持在$h^{-2}$量级。MIC和SSOR取合适的$\omega$可达到$h^{-1}$（@thm:pcd-mic，@prop:pcd-ssor-symmetric）。
- 多项式预条件子只需要与$A$的乘积（@prop:pcd-neumann）。稀疏近似逆对每一列解一个小最小二乘问题（@prop:pcd-spai-columns）。
- 兰兰提出的块预条件子$\operatorname{diag}(A, S)$使鞍点矩阵只剩三个特征值，因此MINRES三步就结束（@thm:pcd-saddle-three）。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $M$ | 预条件子 | @sec:pcd-opening |
| $\hat{A}$ | $M = C C^{\mathsf T}$时的预处理矩阵$C^{-1} A C^{-\mathsf T}$ | @sec:pcd-forms |
| $M_1, M_2$ | 分裂预处理子的左因子和右因子 | @sec:pcd-forms |
| $Z_k$ | 灵活GMRES的预条件向量$z_1, \dots, z_k$ | @sec:pcd-forms |
| $c_1, c_2$ | 谱等价的常数 | @sec:pcd-equivalence |
| $\mathcal{S}$ | 不完全因式分解的模式 | @sec:pcd-incomplete |
| $R$ | 不完全因式分解的余项$L U - A$ | @sec:pcd-incomplete |
| $\operatorname{lev}_{ij}$ | 位置$(i, j)$的填充级数 | @sec:pcd-incomplete |
| $\check{L}$ | SSOR预条件子的因子 | @sec:pcd-splitting |
| $K$ | 鞍点矩阵 | @sec:pcd-saddle |
| $S$ | Schur补$B A^{-1} B^{\mathsf T}$ | @sec:pcd-saddle |
| $P$ | 块对角预条件子 $\operatorname{diag}(A, S)$ | @sec:pcd-saddle |
