---
title: 本章小结
---

- 流网络是一个带容量的有向图，包含一个源点$s$和一个汇点$t$（@def:flw-network）。一个流遵守容量限制，并在每个中间顶点保持流量守恒，其值等于源点$s$的净流出量（@def:flw-flow）。
- 每条$s$-$t$割的净流量等于流量值（@def:flw-cut, @lem:flw-cut-flow）。因此，每条路径的流量不超过该割的容量，当且仅当前向弧满载而反向弧为空时，流量等于割的容量（@prop:flw-weak-duality）。
- 残差网络记录每条弧上的流量以及可取消的流量（@def:flw-residual）。沿其一条路径进行增广会将流量值增加残差容量（@prop:flw-augment）。福特-福尔克森方法重复这一过程，直到不存在路径为止（@alg:flw-ford-fulkerson），当容量为整数时，它最多经过$|f^*|$次增广后停止（@prop:flw-ford-fulkerson-integer）。
- 一个流是最大流，当且仅当其残差网络中不存在增广路径，且一个流的最大值等于某个割的最小容量（@thm:flw-max-flow-min-cut）。在最终的残差网络中进行搜索可得到一个最小割（@alg:flw-min-cut）。容量为整数时，存在整数最大流（@thm:flw-integrality）。
- 路径选择不当可能导致在四个顶点上进行 $2C$ 次增广。埃德蒙斯-卡普算法采用最短路径（@alg:flw-edmonds-karp）。残差网络中的距离永远不会减少（@lem:flw-distances），因此最多进行 $nm$ 次增广，总共需要 $O(nm^2)$ 步（@thm:flw-edmonds-karp）。迪尼茨算法在最多 $n - 1$ 个阶段中每次发送一个阻塞流，共需 $O(n^2 m)$ 步（@alg:flw-dinitz）。
- 一个二分图的最大匹配是单位容量网络中的整数最大流（@thm:flw-bipartite-matching，@alg:flw-bipartite-matching）。由最小割可得柯尼希定理和霍尔定理（@prop:flw-konig，@prop:flw-hall）。
- 弧不相交路径的最大数量等于切断所有路径所需的最少弧数（@thm:flw-menger-arcs）。带需求的环流存在，当且仅当每个顶点集都能满足其需求（@def:flw-circulation，@prop:flw-circulation）。最小割能找出最优的项目集合（@prop:flw-project-selection），并判断某支团队是否已被淘汰。
- Mathlib 中没有流的定义。在 Lean 中，一个基于 `Fin n` 的网络是一个容量函数，一个流是一个定义域相同的函数，而 `Finset.sum` 给出跨越一个割的净流量。霍尔定理是 `Finset.all_card_le_biUnion_card_iff_exists_injective`。
