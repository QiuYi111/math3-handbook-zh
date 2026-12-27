---
title: 负相关
---

本章的不等式需要乘积测度，或满足@thm:corr-fkg假设的测度。组合学中许多随机对象并不服从这样的分布律。本节介绍其中两个例子，并指出本章未涉及的内容。

## 均匀生成树

设$G$是连通图，边集为$E$，设$T$是在$G$的所有生成树中均匀选出的生成树。$T$的分布是$E$的子集上的测度，事件$e \in T$是递增的。如果@thm:corr-harris的结论对这个分布成立，两条边就会正相关。事实恰好相反。

::: proposition prop:corr-spanning-tree (均匀生成树的边) {lean="none: needs uniform spanning trees and electrical networks; the proof is long"}
设$G$是连通图，$T$是$G$的均匀随机生成树，$e \ne f$是$G$的边。则
$$ \mathbb{P}(e \in T, \, f \in T) \le \mathbb{P}(e \in T) \, \mathbb{P}(f \in T) . $$ {#eq:corr-spanning-tree}
:::

这里不证明该命题。它来自用电路网络描述生成树的方法，这一方法可追溯到G. Kirchhoff[@kirchhoff1847]。R. Burton与R. Pemantle在1993年证明：给定的$k$条边都在$T$中的概率是一个$k \times k$对称矩阵的行列式[@burtonpemantle1993]。其对角元为$\mathbb{P}(e \in T)$。当$k = 2$时，行列式为$\mathbb{P}(e \in T) \, \mathbb{P}(f \in T) - y^2$，其中$y$是非对角元，由此可得@eq:corr-spanning-tree。

::: example ex:corr-kite (一个风筝)
设$G$为$4$-圈$a, b, c, d$，其弦为$ac$，并设$e = ab$和$f = cd$。在$10$组每组$3$条边中，有两组含有一个三角形，因此$G$有$8$棵生成树（@fig:corr-spanning-tree）。边$e$出现在$5$棵中，边$f$出现在$5$棵中，两条边都出现在$3$棵中。所以$\mathbb{P}(e \in T, \, f \in T) = 3/8 = 24/64$，小于$\mathbb{P}(e \in T) \, \mathbb{P}(f \in T) = 25/64$。由@thm:corr-fkg可知，$E$的子集上的$T$不是对数超模的。
:::

::: figure fig:corr-spanning-tree {fig=d4-corr-spanning-tree width=1}
(a) $4$-圈$a, b, c, d$，其弦为$ac$；边$e = ab$和$f = cd$用重音标出。(b) 它的$8$棵生成树：$5$棵含有$e$，$5$棵含有$f$，$3$棵含有两条边，所以$3/8 < (5/8)^2$。
:::

## 随机完美匹配

@sec:corr-opening表明$G(n, m)$的两条边呈负相关。有些随机对象中，相关性的正负并不固定。

::: example ex:corr-matchings ($K_4$的完美匹配)
$[4]$个顶点上的完全图有三个完美匹配：$\{12, 34\}$、$\{13, 24\}$和$\{14, 23\}$。从其中均匀随机选一个，记为$M$。每条边以概率$1/3$出现在$M$中。边$12$和$13$共用一个顶点，所以它们永远不会同时出现在$M$中，且$0 < 1/9$。边$12$和$34$同时出现在$M$中的概率为$1/3 > 1/9$。
:::

所以对于$M$的分布，无论正相关还是负相关，都不存在对一切递增事件对都成立的不等式。

## 本章未涉及的内容

第九章在证明 Janson 不等式时使用了@thm:corr-harris。第十二章利用上集和测度$\mu_p$来定义阈值。更多事件的负相关性，以及连续分布的相关不等式，不在本书范围内。

::: check chk:corr-limits
1. 在@ex:corr-kite中，求$\mathbb{P}(ab \in T, \, ac \in T)$，并将其与$\mathbb{P}(ab \in T) \, \mathbb{P}(ac \in T)$进行比较。
2. 在@ex:corr-matchings中，哪些不同的边对是正相关的？
3. 直接证明：在@ex:corr-kite的$8$棵生成树上的均匀测度不是对数超模的。提示：取两棵不同的树。
:::
