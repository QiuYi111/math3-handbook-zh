---
title: 链接：C5 中的谱聚类
---

本节比较一条链的电导与 C5 中顶点集的电导。后面的内容都不依赖它。

## 把图切成两半 {#sec:mixt-clustering-link link=C5}

C5 第 9 章寻找数据中的分组。它用权为 $w_{ij} \ge 0$ 的边连接相似的点，并在跨过边少的地方切开图。对顶点集 $S$，它定义电导（@def:spc-conductance）
$$ \varphi(S) = \frac{w(S, \bar S)}{\min(\operatorname{vol} S, \operatorname{vol} \bar S)} , \qquad \varphi(G) = \min_S \varphi(S) , $$
其中 $\operatorname{vol} S$ 是 $d_i = \sum_j w_{ij}$ 在 $S$ 中的度数之和。设图连通，且至少有两个顶点。图上的随机游走从 $i$ 走到 $j$ 的概率为 $w_{ij}/d_i$。它可逆，且 $\pi(i) = d_i/\operatorname{vol} V$。所以 $\pi(i) P(i, j) = w_{ij}/\operatorname{vol} V$，对每个集合
$$ Q(S, \bar S) = \frac{w(S, \bar S)}{\operatorname{vol} V} , \qquad \frac{Q(S, \bar S)}{\min(\pi(S), \pi(\bar S))} = \varphi(S) . $$
集合 $S$ 和 $\bar S$ 中有一个至多占总质量的一半，且两个方向的流量相同。所以，对质量至多为 $\frac12$ 的集合取最小值，就是对所有集合取最小值，且对这条游走有 $\Phi_* = \varphi(G)$。

差距也一致。C5 使用归一化拉普拉斯矩阵的第二个特征值$\lambda_2(L_{\mathrm{sym}})$，其元素对应于矩阵$A$的$I - A$，即@eq:mixt-symmetrized的矩阵。因此$\lambda_2(L_{\mathrm{sym}}) = 1 - \lambda_2(P) = \gamma$。C5 的不等式为：
$$ \tfrac12 \lambda_2(L_{\mathrm{sym}}) \le \varphi(G) \le \sqrt{2 \lambda_2(L_{\mathrm{sym}})} , $$
为 @thm:spc-cheeger，用这里的记号就是 @thm:mixt-cheeger，对电导求解。

因子 2 要小心，因为本章常用懒散游走。它的流量和间隙都减半：$\Phi_* = \frac12 \varphi(G)$ 和 $\gamma = \frac12 \lambda_2(L_{\mathrm{sym}})$。对立方体 $\{0, 1\}^3$，C5 有 $\varphi = \frac13$ 和 $\lambda_2 = \frac23$，这里的懒散游走有 $\frac16$ 和 $\frac13$。两种游走的间隙都是电导的两倍。

两章以相反方向使用同一个不等式。

| | C5 | 本章 |
| --- | --- | --- |
| 给定 | 数据的图 | 一条有人实际运行的链 |
| 想要 | 一个电导小的集合 | 证明不存在这样的集合，或给出警告 |
| 间隙小 | 好消息：图有两组 | 坏消息：链很慢 |
| 难的一半的证明 | 用扫掠给出割（@alg:spc-sweep） | 给出间隙的界 |

这里的证明与那里相同。集合 $A_u$ 是扫掠得到的集合，按阈值读出第二个特征向量。所以当没有图显示瓶颈时，特征向量 $f_2$ 也能找出链的瓶颈。对两个完全图拼成的链，$f_2$ 在一个上为正、在另一个上为负，在 $0$ 处切开得到最好的集合。对两个众数的目标，它在状态 $15$ 处为 $0$，两侧符号不同。
