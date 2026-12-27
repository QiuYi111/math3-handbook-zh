---
title: 图与矩阵
---

完全图$K_4$有多少棵生成树？@fig:gmx-opening中列出了它们：共16棵。对于有二十个顶点的图，无法一一列出，但一个大小为19的行列式能立即给出答案。G. 基尔霍夫于1847年发现了这一点，当时他求解了一个电路网络的方程组 [@kirchhoff1847]。

::: figure fig:gmx-opening {fig=d3-gmx-opening width=0.7}
$K_4$的16棵生成树。每个小方格显示$K_4$的四个顶点，一棵树的三条边用颜色表示，其余三条边用浅灰色表示。其中四棵是星形树。在十二棵路径树中，四棵沿方格的三条边，四棵用一条对角线，四棵用两条对角线。
:::

A1用图的矩阵来计算路径、找出连通分支。本章以两种方式使用这些矩阵。第一，行列式可以计算生成树和欧拉回路的数目，并能判断是否存在完美匹配。第二，特征值可以给色数、独立数、直径和连通度提供界。

## 目标

学完本章后，你可以：

- 求标准图的谱。
- 用柯西-比内公式证明矩阵-树定理，并用行列式或特征值计算生成树的数量。
- 计算有向图的树状图数目，并用BEST定理计算其欧拉回路。
- 用随机的Tutte矩阵检验一个图是否存在完美匹配，并利用Schwartz-Zippel引理给出误差的上界。
- 给最大特征值定界，通过谱识别二部图，并使用交错性质。
- 用特征值给色数和独立数定界，用代数连通度给连通度定界。

## 先决条件

从A1中你需要行列式（@thm:det-formula）、子式与代数余子式（@prop:adjugate）、特征多项式（@prop:eig-charpoly-coefficients）、对称矩阵的特征值（@thm:spectral-real）以及瑞利商（@thm:rayleigh）。你还需要邻接矩阵及路径计数（@thm:walks）。你需要关联矩阵和拉普拉斯矩阵（@prop:lap-incidence、@prop:laplacian-form、@thm:laplacian-components）。从D1中你需要生成树（@thm:tree-characterizations）、二部图（@thm:bipartite-odd-cycle）以及有限概率空间。从本卷中你需要连通度$\kappa(G)$（@def:kcon-connectivity）、Szekeres与Wilf的界（@thm:vcol-szekeres-wilf）以及德布鲁因图（@def:dig-de-bruijn-graph）。

本章中，图$G$的顶点为$1, \dots, n$，有$m$条边；除非特别说明，它没有环和重边。我们把邻接矩阵$A$的特征值记为$\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n$，把拉普拉斯矩阵$L$的特征值记为$\mu_1 \le \mu_2 \le \dots \le \mu_n$。A1中两者都记为$\lambda$；这里用两个字母加以区分。
