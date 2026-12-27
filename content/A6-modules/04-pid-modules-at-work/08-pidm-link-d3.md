---
title: D3中的生成树
---

## D3中的生成树 {#sec:pidm-d3-link link=D3}

本节把本章与图论卷联系起来，书中其余部分不依赖本节。D3第10章证明了Kirchhoff矩阵树定理（@thm:gmx-matrix-tree）。取连通图$G$及任一顶点$v$。该定理说，约化拉普拉斯矩阵的行列式$\det L_v$等于图$G$的生成树数$\tau(G)$。生成树是$G$中包含其全部顶点的树。代入@thm:pidm-critical-order，得到
$$ |K(G)| = \det L_q = \tau(G) . $$
所以临界群是一个阶等于生成树数的群；由@thm:pidm-recurrent-group，沙堆模型的循环构型数与生成树数一样多。

@sec:pidm-critical中的例子与D3的计数一致。圈$C_n$有$n$棵生成树，每去掉一条边就得到一棵，且$K(C_n) \cong \mathbb{Z}/n$（@prop:pidm-cycle）。完全图$K_n$由Cayley公式有$n^{n-2}$棵生成树（@cor:gmx-cayley-third），且$K(K_n) \cong (\mathbb{Z}/n)^{n-2}$（@prop:pidm-complete）。带一条对角线的正方形是$K_4$去掉一条边；@fig:gmx-cauchy-binet画出了它的$8$棵生成树，其中顶点用了不同的名称；它的临界群是$\mathbb{Z}/8$。轮图@exr:pidm-compute的生成树数为$16, 45, 121, 320, \dots$。

计数$\tau(G)$无法确定群：循环图$C_{16}$和完全图$K_4$都有$16$棵生成树，但它们的临界群分别为$\mathbb{Z}/16$和$\mathbb{Z}/4 \oplus \mathbb{Z}/4$。
