---
title: 本章小结
---

- 导出列$L^{(i)}$每一步都将每一项与自身作括号（@def:nsol-derived-series），当它达到$0$时，$L$是可解的（@def:nsol-solvable）。可解代数的子代数、商代数和扩张都是可解的，可解理想之和也是可解的（@prop:nsol-solvable-closed）。因此$L$有最大的可解理想$\operatorname{Rad} L$（@prop:nsol-radical）。
- 下中心列$L^i$每一步都与$L$作括号（@def:nsol-lower-central），当它达到$0$时，$L$是幂零的（@def:nsol-nilpotent）。幂零代数是可解的（@prop:nsol-nilpotent-solvable），但$\mathfrak{b}_2$不是幂零的。若$L \ne 0$，则$Z(L) \ne 0$（@prop:nsol-center）。
- 若$x$是幂零矩阵，则$\operatorname{ad} x$是幂零的（@lem:nsol-ad-of-nilpotent）。由幂零映射构成的李代数，在适当的基下包含在$\mathfrak{n}_n$中（@thm:nsol-engel-common，@cor:nsol-strict-triangular）。恩格尔定理：在任意域上，$L$是幂零的，当且仅当每个元素都是 ad-幂零的（@thm:nsol-engel）。
- 在$\mathbb{C}$上，由线性映射构成的可解代数有一个公共特征向量（@lem:nsol-invariance，@thm:nsol-lie）。因此，在适当的基下它包含在$\mathfrak{b}_n$中（@cor:nsol-triangular），且$[L, L]$是幂零的（@cor:nsol-derived-nilpotent）。其有限维不可约模的维数为$1$（@cor:nsol-irreducible-one）。
- 李定理在特征$p$（@prop:nsol-char-p）和实数域$\mathbb{R}$上不成立。代数$\mathfrak{sl}_2$有一组由幂零矩阵构成的基，但它不是幂零的。
- 在$\mathbb{C}$上，$[L, L]$的维数对维数为$3$的李代数进行分类（@prop:nsol-dim-three）。
- 当$L \ne 0$且$\operatorname{Rad} L = 0$时，$L$是半单的（@def:nsol-semisimple）。若$L$不可解，则$L/\operatorname{Rad} L$是半单的（@prop:nsol-quotient-semisimple）。此外，$L$是半单的，当且仅当它没有非零的阿贝尔理想（@prop:nsol-no-abelian）。莱维定理把$\operatorname{Rad} L$分解出来，并补上一个半单子代数。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $L^{(i)}$ | 李代数$L$的导出列的第$i$项，其中$L^{(0)} = L$，$L^{(i + 1)} = [L^{(i)}, L^{(i)}]$ | @sec:nsol-solvable |
| $L^{i}$ | 李代数$L$的下中心列的第$i$项，其中$L^0 = L$，$L^{i+1} = [L, L^i]$ | @sec:nsol-nilpotent |
| $\operatorname{Rad} L$ | 有限维李代数$L$的根基，即它的最大可解理想 | @sec:nsol-solvable |
