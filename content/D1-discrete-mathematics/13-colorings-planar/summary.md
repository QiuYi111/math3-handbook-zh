---
title: 本章小结
---

- 用$k$种颜色的着色给每个顶点分配$\{1, \dots, k\}$中的颜色，使每条边的两端颜色不同（@def:coloring）。色数$\chi(G)$是这样的$k$中最小的一个（@def:chromatic-number）。
- 团迫使$\chi(G) \ge \omega(G)$，小独立集迫使$\chi(G) \ge n / \alpha(G)$（@prop:col-lower-bounds）。
- 贪心算法按固定顺序给顶点着色，每个顶点都用最小的可用颜色（@alg:greedy-coloring）。它至多用$\Delta(G) + 1$种颜色（@thm:greedy-bound）。顺序很重要（@ex:col-crown）。
- 一个图是2可着色的，当且仅当它是二部图，也当且仅当它不含奇圈（@thm:col-two-colorable）。圈$C_n$在$n$为偶数时$\chi = 2$，在$n$为奇数时$\chi = 3$（@prop:odd-cycle-chromatic）。
- 布鲁克斯定理：一个既不是完全图也不是奇圈的连通图满足$\chi(G) \le \Delta(G)$（@thm:brooks）。
- 平面图是指没有交叉的图，其绘制将平面划分为若干面（@def:plane-graph，@def:face）。
- 欧拉公式：一个连通的平面图有 $v - e + f = 2$（@thm:euler-formula）。
- 一个连通的平面图若具有$v \ge 3$，则具有$e \le 3v - 6$，且$e \le 2v - 4$不含三角形（@prop:planar-edge-bound）。因此$K_5$和$K_{3,3}$不是平面图（@cor:col-k5-k33），且每一个平面图都存在一个度数至多为5的顶点（@cor:col-degree-five）。
- 每一个平面图都是五染色的（@thm:five-color），通过归纳法以及沿凯梅链交换两种颜色（@lem:col-kempe-swap）。四种颜色也足够（@thm:four-color），但所有已知的证明都依赖计算机。
- 边着色使相邻的边具有不同的颜色（@def:edge-coloring）。图的色指数满足 $\Delta \le \chi'(G) \le \Delta + 1$（@thm:col-vizing），且在偶数 $n$时满足 $\chi'(K_n) = n - 1$，通过轮转制（@prop:col-round-robin）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\chi(G)$ | 图的色数$G$，使得$k$能用$G$种颜色进行正常着色的最少$k$ | @sec:vertex-colorings |
| $\alpha(G)$ | 图的独立数$G$，顶点独立集的最大大小 | @sec:vertex-colorings |
| $\chi'(G)$ | 图$G$的色指数，即图$G$能用$k$种颜色正常作边着色时$k$的最小值 | @sec:edge-colorings |
