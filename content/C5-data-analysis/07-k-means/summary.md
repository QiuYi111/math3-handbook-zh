---
title: 本章小结
---

- k均值问题要求在至多$k$个簇的划分中使簇内平方和$W_k$最小（@def:kmc-objective）。均值是最佳中心（@prop:kmc-mean），且$T = W + B$（@eq:kmc-total）。
- 给定中心时，Voronoi 划分是最好的，且$\min_M \varphi(M) = W_k$（@prop:kmc-voronoi）。该问题是 NP 难的。
- Lloyd 算法从不使成本上升，并且会终止。没有并列时，它终止于$\varphi$的一个局部极小点（@alg:kmc-lloyd，@thm:kmc-lloyd-terminates）。这个局部极小点可能很差。
- k-means++ 通过 $D^2$ 抽样选取种子，并具有性质$E \, \varphi(M) \le 8 (\ln k + 2) W_k$（@alg:kmc-plusplus、@thm:kmc-plusplus）。
- 凝聚聚类按连接准则合并两个最接近的聚类，采用 Lance-Williams 更新公式（@def:kmc-linkage、@thm:kmc-lance-williams、@prop:kmc-ward）。单链接是最小生成树的割（@thm:kmc-single-mst）。
- 轮廓法和间隙统计量选择$k$，调整兰德指数比较两个划分（@def:kmc-silhouette、@eq:kmc-gap、@def:kmc-ari）。
- 没有聚类函数同时满足尺度不变、丰富性和一致性（@thm:kmc-kleinberg）。k-means 偏好形状圆整、分散程度相似的簇。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $W(\mathcal{C})$ | 划分或单个簇的簇内平方和 | @sec:kmc-problem |
| $W_k$ | 划分为至多 $k$ 个簇时，各划分中最小的簇内平方和 | @sec:kmc-problem |
| $V_j$ | 中心$m_j$的 Voronoi 胞腔，即没有更近中心的点 | @sec:kmc-problem |
| $\varphi(M)$ | 以$M$为中心的 k-means 代价，即各点到其最近中心的平方距离之和 | @sec:kmc-problem |
| $D(x)$ | 点 $x$ 到迄今所选最近中心的距离 | @sec:kmc-plusplus |
| $d(A, B)$ | 两个不相交聚类$A$和$B$的连接不相似度 | @sec:kmc-hierarchical |
| $s(i)$ | 划分中点$x_i$的轮廓系数 | @sec:kmc-validity |
| $\operatorname{Gap}(k)$ | 间隙统计量，即均匀参考集的平均$\log W_k$减去数据的$\log W_k$ | @sec:kmc-validity |
| $\operatorname{ARI}(\mathcal{U}, \mathcal{V})$ | 同一组点集的两种划分的调整兰德指数 | @sec:kmc-validity |
