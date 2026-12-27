---
title: 本章小结
---

- 对于给定的$\varepsilon$，若同一个$\delta$对函数族中的每个函数都适用，则称该函数族在该点处等度连续（@def:asc-equicontinuous-at，@def:asc-equicontinuous）。若同一个$\delta$还适用于所有点，则称其一致等度连续（@def:asc-uniformly-equicontinuous）。具有同一利普希茨常数的函数族一致等度连续（@prop:asc-lipschitz-family）。在紧空间上，等度连续就是一致等度连续（@thm:asc-uniform-equicontinuity）。
- 逐点有界的函数族不一定一致有界（@def:asc-pointwise-bounded，@ex:asc-pointwise-not-uniform）。在紧空间上，若等度连续的函数族逐点有界，则它一致有界（@prop:asc-uniform-bound）。逐点收敛的极限保持等度连续性和逐点有界性（@lem:asc-closure）。
- 若一个集合的闭包是紧的，则称它为相对紧的（@def:asc-relatively-compact）。在完备空间中，这等价于完全有界（@prop:asc-relatively-compact）。对角线法使一个子列在可数集上收敛（@prop:asc-diagonal），等度连续性把收敛从稠密集推广到一致收敛（@lem:asc-dense-convergence）。
- 阿扎拉-阿斯科利定理：对紧度量空间 $K$，$C(K)$ 中的函数集相对紧，当且仅当它有界且等度连续；它是紧的，当且仅当它还是闭的（@thm:asc-arzela-ascoli）。具有同一利普希茨常数和同一界的函数集是相对紧的，而 $C[0, 1]$ 的单位球不是（@ex:asc-compact-sets）。
- 对于$y' = f(t, y)$且$f$连续的情形，欧拉多边形始终位于矩形内，斜率绝对值不超过$M$（@lem:asc-euler-polygons）。一个子列收敛到一个解，这就是皮亚诺存在性定理（@thm:asc-peano）。如果解唯一，则所有多边形都收敛到该解（@cor:asc-euler-convergence）。问题$y' = \sqrt{|y|}$，$y(0) = 0$有无穷多个解（@ex:asc-sqrt-solutions）。算法将步长减半，并检查点是否在矩形内以及斜率是否不超过上界（@alg:asc-euler-polygon）。
- 线性映射在将单位球映射到一个相对紧集时是紧算子（@def:asc-compact-operator）。有限秩算子以及权重趋于$0$的对角算子都是紧算子，而无限维空间中的恒等算子不是（@ex:asc-compact-operators）。具有连续核的积分算子在$C[a, b]$上是紧算子（@thm:asc-integral-operator），紧算子的范数极限仍是紧算子（@prop:asc-compact-limit）。
- $c_0$ 中的集合相对紧，当且仅当它有界且尾部一致地小（@prop:asc-c0-compact）。长度在一致收敛下是下半连续的（@lem:asc-length-lsc），因此具有同一利普希茨常数的紧集内的曲线中有一条最短的（@thm:asc-shortest-curve），但它不一定唯一（@ex:asc-shortest-curve）。
