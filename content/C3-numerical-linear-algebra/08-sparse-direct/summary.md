---
title: 本章小结
---

- 压缩稀疏行格式（@def:spm-csr）存储$\operatorname{nnz}(A)$个值、$\operatorname{nnz}(A)$个索引和$n + 1$个指针。乘积$Ax$需要$2 \operatorname{nnz}(A)$次浮点运算（@prop:spm-csr-matvec）。
- 消去$G(A)$中的一个顶点（@def:spm-matrix-graph）会连接它的邻点。根据填充路径定理（@thm:spm-fill-path），$l_{ij} \ne 0$当且仅当存在一条从$i$到$j$的路径，其内部顶点都小于$j$。有$c_j$个非零元素的列需要$c_j^{2}$次浮点运算。
- $L$的各行是消去树（@def:spm-elimination-tree、@thm:spm-etree-rows）的子树。符号因式分解的代价是$O(\operatorname{nnz}(A) + \operatorname{nnz}(L))$（@prop:spm-symbolic），而消去树可以作为并行工作的调度。
- 按网格的自然顺序，$\operatorname{nnz}(L) = k^{3} + k - 1$（@prop:spm-band-grid）。因子保持在包络内（@thm:spm-envelope-fill），而反向 Cuthill-McKee 排序能使包络变小。
- 最小度还没有被证明的界，但它在我们的网格上给出的非零元素最少（@prop:spm-arrow）。
- 嵌套剖分（@def:spm-nested-dissection）在网格上给出$O(k^{2} \log k)$个非零元素和$O(k^{3})$次浮点运算（@thm:spm-nested-dissection-grid），而任何排序的浮点运算次数都不能少于$c k^{3}$（@thm:spm-hmr-lower）。平面分离器把这一结果推广到所有平面图（@prop:spm-planar-separator）。

## 记号

| 记号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{nnz}(A)$ | 矩阵中非零元素的个数 | @sec:spm-storage |
| $G(A)$ | 具有对称稀疏模式的矩阵所对应的图 | @sec:spm-graph |
| $\operatorname{parent}(j)$ | 消去树中第$j$列的父节点 | @sec:spm-etree |
| $\operatorname{Env}(A)$ | 对称矩阵的包络 | @sec:spm-rcm |
