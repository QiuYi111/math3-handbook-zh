---
title: 本章小结
---

- 有限群的阶分布列出了每个$d$对应的阶为$d$的元素个数（@def:cls-order-profile）。它是同构不变量，且@alg:cls-order-profile能从一个表格中计算出它。在拉格朗日、柯西和西罗定理的基础上，阶分布是本章的主要工具。
- 阶为素数$p$的群是循环群（@prop:cls-prime）。阶为$p^2$的群只有$\mathbb{Z}/p^2$或$\mathbb{Z}/p \times \mathbb{Z}/p$两种（@prop:cls-p-squared）。
- 设$p$为奇素数，则阶为$2p$的群是$\mathbb{Z}/2p$或$D_p$（@prop:cls-2p）。当$p < q$为素数时，若$p \nmid q - 1$，阶为$pq$的群是循环群；若$p \mid q - 1$，则还有一个群$\mathbb{Z}/q \rtimes \mathbb{Z}/p$（@thm:cls-pq）。
- 共有五种阶为8的群：$\mathbb{Z}/8$、$\mathbb{Z}/4 \times \mathbb{Z}/2$、$(\mathbb{Z}/2)^3$、$D_4$以及四元数群$Q_8$（@thm:cls-order-eight）。
- 阶为12的群有五个：$\mathbb{Z}/12$、$\mathbb{Z}/2 \times \mathbb{Z}/6$、$A_4$、$D_6$和双循环群$\mathrm{Dic}_3 = \mathbb{Z}/3 \rtimes \mathbb{Z}/4$（@def:cls-dicyclic，@thm:cls-order-twelve）。Sylow 3-子群的个数$n_3$把它们分开：仅对$A_4$，$n_3 = 4$，它是$S_4$中唯一的12阶子群（@lem:cls-s4-twelve）。
- 阶不超过 15 的群共有 28 个（@thm:cls-table）。同阶$n \leq 15$的两个群同构，当且仅当它们具有相同的阶分布（@prop:cls-profiles-differ）；@fig:cls-decision说明，至多问两个问题就能指出一个阶为 8 或 12 的群是哪个。@alg:cls-isomorphic通过搜索生成元的像，检验两个小群是否同构。
- 对每个素数$p$（@prop:cls-p-cubed），阶为$p^3$的群都有五种，而阶为 16 的群有十四种。在阶 16 时，阶分布已不能决定同构：$\mathbb{Z}/4 \rtimes \mathbb{Z}/4$和$\mathbb{Z}/4 \times \mathbb{Z}/4$的阶分布相同（@ex:cls-sixteen）。在 2 的幂次处，群的个数增长很快；阶不超过 2000 的群已由计算机列出。
