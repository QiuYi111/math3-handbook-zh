---
title: 本章小结
---

- 图的谱给出了$n$、$m$和三角形的个数，但不能确定图本身：$K_{1,4}$与$C_4 + K_1$是共谱的。
- 柯西-比奈公式：$\det(MN) = \sum_S \det M_S \det N^S$。结合$L_v = B_v^{\mathsf T}B_v$可证明矩阵树定理：$\tau(G)$是$L$的每一个余子式，且$\tau(G) = \mu_2 \cdots \mu_n/n$。这得到$\tau(K_n) = n^{n-2}$和$\tau(Q_3) = 384$。
- 对于有向图，$\tau_r(D) = \det L^{+}_r$。最佳方案：$\operatorname{ec}(D) = \tau_r(D)\prod_v(\deg^{+}(v) - 1)!$适用于连通且平衡的$D$。存在$(k!)^{k^{n-1}}/k^n$个德布鲁因序列。
- Tutte定理：$\det T(G) \ne 0$当且仅当$G$存在完美匹配。结合Schwartz-Zippel定理，在模素数$q$下取随机值，可检验是否存在完美匹配，错误概率至多为$n/q$。$T(G)$的秩为$2\nu(G)$。Kasteleyn计算了矩形的多米诺铺砖方案。
- $\bar d \le \lambda_1 \le \Delta$。对于连通的$G$，其Perron向量为正，且$\lambda_1$是单重的。二部图的谱关于原点对称。不同特征值的个数多于直径。诱导子图间满足交错关系。
- 兰兰：$\chi \le 1 + \lambda_1$。本：$\chi \ge 1 - \lambda_1/\lambda_n$。比值界限：$\alpha \le n(-\lambda_n)/(k - \lambda_n)$适用于$k$-正则$G$。对于彼得森图，$\alpha = 4$和$\chi = 3$。
- 代数连通性$\mu_2$在连通图中为正，且对于非完全图有$\mu_2 \le \kappa$。Fiedler向量给出一个谱割，Cheeger不等式将$\mu_2$与瓶颈联系起来。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lambda_i$ | 图的邻接矩阵的第$i$大特征值 | @sec:gmx-matrices |
| $\mu_i$ | 图的拉普拉斯矩阵的第$i$小特征值 | @sec:gmx-matrices |
| $\tau(G)$ | 图的生成树个数 | @sec:gmx-matrix-tree |
| $\tau_r(D)$ | $D$中以$r$为根的有向树的棵数 | @sec:gmx-best |
| $\operatorname{ec}(D)$ | 有向图的欧拉回路数目 | @sec:gmx-best |
| $T(G)$ | 图$G$的Tutte矩阵：对每条边$ij$，把$x_{ij}$放在$(i, j)$处，把$-x_{ij}$放在$(j, i)$处 | @sec:gmx-tutte-matrix |
