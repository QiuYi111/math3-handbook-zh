---
title: 本章小结
---

- 相似图是一个对称矩阵$W \ge 0$，对角元全为0。$\varepsilon$-邻域图、$k$最近邻图和高斯图都从数据构造它（@def:spc-similarity-graph，@alg:spc-graph）。后面的步骤能看到什么，取决于这个图。
- 拉普拉斯矩阵$L = D - W$、归一化拉普拉斯矩阵$L_{\mathrm{sym}}$和随机游走拉普拉斯矩阵$L_{\mathrm{rw}}$在变量变换$g = D^{-1/2} f$（@def:spc-normalized-laplacian，@prop:spc-quadratic-forms）下具有相同的二次型。后两者具有相同的特征值（@thm:spc-laplacians）。特征值0的重数等于连通分量的个数。
- $L_{\mathrm{sym}}$的特征值位于$[0, 2]$内，$L$的特征值位于$[0, 2 d_{\max}]$（@prop:spc-spectrum-range）内。
- 割比与归一化割对不平衡划分进行惩罚（@def:spc-ratio-cut，@def:spc-normalized-cut）。它们的松弛问题通过$L$和$L_{\mathrm{rw}}$的第二特征向量求解（@thm:spc-ratio-cut-relaxation，@thm:spc-ncut-relaxation）。
- 谱聚类把每个顶点映射到$L_{\mathrm{sym}}$的$k$个特征向量所构成的矩阵的一行，再缩放到长度为1，然后在那里运行k-means（@def:spc-embedding，@alg:spc-njw）。它能精确地找出图的连通分量（@thm:spc-ideal）。
- 在接近理想情形时，由Davis和Kahan（@thm:spc-perturbation），特征向量在典范角正弦上的变化至多为$\lVert E \rVert / \delta$。
- 电导满足$\lambda_2 / 2 \le \varphi(G) \le \sqrt{2 \lambda_2}$，而第二个特征向量的扫描割能找到一个电导至多为$\sqrt{2 \lambda_2}$的集合（@def:spc-conductance，@thm:spc-cheeger，@alg:spc-sweep）。
- Lanczos方法只需数百次与$L_{\mathrm{sym}}$的相乘，就能求得大型稀疏图的少数几个特征向量。

## 符号表

| 符号 | 含义 | 章节 |
| ------ | ------ | --- |
| $W$ | 相似图的权重矩阵$w_{ij}$ | @sec:spc-graphs |
| $d_i$ | 顶点$i$的度，即$i$处权重之和 | @sec:spc-graphs |
| $D$ | 度数的对角矩阵 | @sec:spc-graphs |
| $\operatorname{vol} A$ | 顶点集$A$的体积，即其各顶点度数之和 | @sec:spc-graphs |
| $w(A, B)$ | $w_{ij}$与$i$在$A$中的权重之和及$j$在$B$中的权重 | @sec:spc-graphs |
| $L_{\mathrm{sym}}$ | 正规拉普拉斯算子 $D^{-1/2} L D^{-1/2}$ | @sec:spc-laplacians |
| $L_{\mathrm{rw}}$ | 随机游走拉普拉斯算子 $D^{-1} L$ | @sec:spc-laplacians |
| $\lambda_j$ | 拉普拉斯算子的特征值，按从小到大排列 | @sec:spc-laplacians |
| $R(g)$ | Rayleigh 商 $g^{\mathsf T} L g / g^{\mathsf T} D g$ | @sec:spc-laplacians |
| $\operatorname{RatioCut}(A_1, \dots, A_k)$ | 比率切割，$w(A_j, \bar A_j) / \lvert A_j \rvert$的和 | @sec:spc-cuts |
| $\operatorname{Ncut}(A_1, \dots, A_k)$ | 归一化割，$w(A_j, \bar A_j) / \operatorname{vol} A_j$的和 | @sec:spc-cuts |
| $t_i$ | 顶点$i$在谱嵌入中的位置 | @sec:spc-algorithm |
| $E$ | 组间权重的拉普拉斯算子 | @sec:spc-perturbation |
| $\delta$ | 缺口 $\lambda_{k + 1}(L_0) - \lambda_k(L)$ | @sec:spc-perturbation |
| $\varphi(S)$ | 顶点集的电导 $S$ | @sec:spc-cheeger |
| $\varphi(G)$ | 图的导纳，集合的最小导纳 | @sec:spc-cheeger |
