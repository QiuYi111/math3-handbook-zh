---
title: 本章小结
---

- 到阿贝尔群的同态无法区分 $a b$ 和 $b a$，因此八字形的群需要新的工具（@sec:svk-examples）。
- 群的自由积是由约化词构成的群，它是这些群的余积（@prop:svk-reduced-words、@thm:svk-free-product-universal、@alg:svk-reduce）。融合积则是用关系式 $i_1(h) = i_2(h)$ 对它取商所得的群，其呈现来自各个因子的呈现（@prop:svk-amalgam-presentation）。
- $\mathbb{Z}/2 \ast \mathbb{Z}/2$ 是无限二面体群，且 $\langle x, y \mid x^2 = y^3 \rangle$ 满射到 $\mathbb{Z}/2 \ast \mathbb{Z}/3$ 和 $S_3$（@ex:svk-infinite-dihedral、@ex:svk-amalgam-23）。
- 取一个由开的道路连通集构成的覆盖，其两两交集均为道路连通。各部分的群生成并集的群；当三重交集为道路连通时，关系只来自交集（@thm:svk-van-kampen）。
- 楔空间的群是各群的自由积，因此 $\pi_1(S^1 \vee S^1) = F_2$、$a b \neq b a$（@prop:svk-wedge、@ex:svk-figure-eight）。
- 连通图的群由极大树之外的边自由生成，对有限图而言其秩为 $E - V + 1$（@lem:svk-maximal-tree、@thm:svk-graph-free、@cor:svk-graph-rank）。
- 沿一个圈粘上一个圆盘会使其类变为平凡，维数为 $3$ 或更高的胞腔不改变任何东西，并且每个群都是某个维数为 $2$ 的空间的群（@thm:svk-attach-cell、@prop:svk-higher-cells、@thm:svk-every-group）。
- 若一个多边形的所有顶点属于同一类，则它的群以各字母为生成元，以该词为唯一关系（@lem:svk-polygon）。由此得到环面、$\mathbb{R}P^2$、克莱因瓶以及曲面 $M_g$ 和 $N_h$ 的群；而正方形 $a b a b$ 需要格外小心（@prop:svk-surfaces）。
- 一个呈现群的阿贝尔化来自指数矩阵的史密斯标准形，它可以区分不同的曲面（@lem:svk-abelianize、@alg:svk-abelianize、@cor:svk-abelianization-distinguishes）。
- 圆圈的补群的群是 $\mathbb{Z}$，三叶结的补群的群是 $\langle x, y \mid x^2 = y^3 \rangle$，后者不是阿贝尔群，因此三叶结是打结的（@prop:svk-circle-complement、@prop:svk-trefoil）。
- 该定理说明 $\pi_1$ 把空间的这类推出变成群的推出；借助群胚，它还能涵盖不连通的交集，本章最后一节将说明这一点。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $F(S)$、$F_n$ | 集合 $S$ 上的自由群，以及 $n$ 个字母上的自由群 | @sec:svk-examples |
| $G \ast H$ | 两个群的自由积 | @sec:svk-free-product |
| $\iota_\alpha$ | $G_\alpha$在自由积中的包含关系 | @sec:svk-free-product |
| $D_\infty$ | 无限二面体群 | @sec:svk-free-product |
| $G_1 \ast_H G_2$ | 两个群沿 $H$ 的融合自由积 | @sec:svk-free-product |
| $\Phi$ | 从各 $\pi_1(U_\alpha)$ 的自由积到 $\pi_1(X)$ 的同态 | @sec:svk-theorem |
| $\gamma_e$ | 图中经过极大树外一条边 $e$ 的圈 | @sec:svk-graphs |
| $\varphi_w$ | 圆圈花束中由词 $w$ 给出的圈 | @sec:svk-cells |
| $[a, b]$ | 换位子 $a b a^{-1} b^{-1}$ | @sec:svk-surfaces |
| $M_g$ | 亏格为 $g$ 的闭可定向曲面，其词为 $[a_1, b_1] \cdots [a_g, b_g]$ | @sec:svk-surfaces |
| $N_h$ | 亏格为 $h$ 的闭不可定向曲面，其词为 $a_1^2 \cdots a_h^2$ | @sec:svk-surfaces |
| $e_s(r)$ | 字母 $s$ 在词 $r$ 中的指数和 | @sec:svk-surfaces |
