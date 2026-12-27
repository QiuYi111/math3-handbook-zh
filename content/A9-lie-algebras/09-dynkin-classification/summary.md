---
title: 本章小结
---

- 一个基本系的卡坦矩阵的元素是$c_{ij} = \langle\alpha_i, \alpha_j\rangle$（@def:dynk-cartan-matrix）。在同构意义下，它决定根系（@thm:dynk-cartan-determines）；它的主子式都为正（@prop:dynk-det）。
- 兰兰的科克斯特图中，$i$与$j$之间有$c_{ij}c_{ji}$条边。戴恩金图在箭头指向较短根的方向上添加箭头，它包含与矩阵（@def:dynk-diagram）相同的信息。戴恩金图连通，当且仅当根系不可约（@prop:dynk-connected）。
- 一个基本系的单位向量构成容许集。它的图没有圈，每个顶点至多有三条边，并且链可以缩短（@lem:dynk-admissible-rules）。
- 连通的戴恩金图是$A_n$、$B_n$、$C_n$、$D_n$、$E_6$、$E_7$、$E_8$、$F_4$和$G_2$（@thm:dynk-diagrams）。具有三条支臂的树满足$1/p + 1/q + 1/r > 1$。
- 它们各自在同构意义下恰好属于一个不可约根系（@thm:dynk-root-systems）。$F_4$、$E_8$、$E_7$和$E_6$分别有$48$、$240$、$126$和$72$个根（@prop:dynk-exceptional-roots）。
- 不可约根系有一个最高根，并且从每个正根出发，通过不断加上简单根都可以到达它（@prop:dynk-highest）。
- 在每一个半单李代数中，塞雷关系成立（@prop:dynk-serre-hold）。塞雷定理（未证明）指出，这些关系定义了一个具有给定根系的半单代数（@thm:dynk-serre）。
- 具有同构根系的半单代数是同构的（@thm:dynk-isomorphism）。
- 在$\mathbb{C}$上的单李代数是四个经典系列和五个例外代数，其维度分别为$14$、$52$、$78$、$133$和$248$（@thm:dynk-classification）。
- 图A、D、E也对只有有限多个不可分解表示的有向图进行分类（@prop:dynk-gabriel），折叠则给出其他类型。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $C = (c_{ij})$ | 卡坦矩阵，其中$\alpha_i$与$\alpha_j$的配对代入$(i, j)$ | @sec:dynk-cartan-matrix |
| $T_{p,q,r}$ | 具有三条支臂的树，三条支臂分别有$p$、$q$和$r$个顶点，且共用同一个顶点 | @sec:dynk-classification-diagrams |
| $E_6$, $E_7$, $E_8$, $F_4$ | 除$G_2$外的例外根系及其图示 | @sec:dynk-construction |
| $\theta$ | 最高根 | @sec:dynk-construction |
| $e_i$, $f_i$, $h_i$ | 属于简单根 $\alpha_i$ 的生成元 | @sec:dynk-isomorphism |
| $L(C)$ | 具有$C$的塞尔关系的李代数 | @sec:dynk-isomorphism |
| $\mathfrak{e}_6$, $\mathfrak{e}_7$, $\mathfrak{e}_8$, $\mathfrak{f}_4$, $\mathfrak{g}_2$ | 特殊李代数 | @sec:dynk-classification |
| $N$ | 正根的个数 | @sec:dynk-classification |
| $q(d)$ | 代数图的二次型 | @sec:dynk-ade |
