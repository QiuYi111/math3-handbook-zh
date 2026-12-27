---
title: 本章小结
---

- 一个元素的分解中的两部分都是其自身的分解（@lem:ssla-derivation-parts）。因此，在$\mathbb{C}$上的半单$L$中，每个$x$都是$x_s + x_n$，其中$\operatorname{ad} x_s$可对角化，$\operatorname{ad} x_n$幂零，且$[x_s, x_n] = 0$（@thm:ssla-abstract-jordan）。
- $\mathbb{C}$上半单代数的忠实模的迹形式$\beta_V$非退化（@prop:ssla-trace-nondegenerate）。因此，一组基$x_i$有对偶基$y_i$。
- 卡西米尔元素 $\sum_i x_iy_i$ 与 $L$ 可交换（@prop:ssla-casimir-commutes）。对于$\mathbb{C}$上的忠实不可约$V$，有 $c_V = \dim L/\dim V$（@prop:ssla-casimir-scalar）。
- 对于$\mathfrak{sl}_2$（$\mathbb{C}^2$上的$\operatorname{tr}(xy)$），$c = ef + \tfrac12h^2 + fe$在$V(m)$上是$\tfrac12m(m + 2)$。对于$\mathfrak{sl}_3$（$\mathbb{C}^3$上的$\operatorname{tr}(xy)$），它在$\mathbb{C}^3$上是$\tfrac83$，在伴随模上是$6$。
- 韦伊定理：在$\mathbb{C}$上，半单代数的有限维模的每个子模都有补子模（@thm:ssla-weyl）。余维数为$1$的情形利用卡西米尔元素的核（@lem:ssla-codim-one）。一般情形使用$\operatorname{Hom}(V, W)$。
- 若$L \subseteq \mathfrak{gl}(V)$在$\mathbb{C}$上是半单的，则它包含其元素的分解部分（@prop:ssla-parts-in-l）。每个表示都保持$x_s$和$x_n$（@thm:ssla-preserve-jordan）。
- 在$\mathbb{C}$上的每个有限维模中，三元组$e, h, f$中的元素$h$的特征值为整数（@cor:ssla-integer-eigenvalues）。
- 从半单$L$到$\mathbb{C}$上有限维模的每个导数都是$x \mapsto xv$，其中$v$为某个向量（@prop:ssla-whitehead）。
- 韦伊定理对非半单代数在特征$p$以及无限维情形下不成立（@ex:ssla-no-complement，@ex:ssla-char-p，@ex:ssla-infinite）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $x_s$ | 半单李代数中元素$x$的半单部分 | @sec:ssla-jordan |
| $x_n$ | 半单李代数中元素$x$的幂零部分 | @sec:ssla-jordan |
| $c_\beta$ | 李代数上的非退化对称不变形式 $\beta$ 的卡西米尔元素，即 $x_i y_i$ 在对偶基上的和 | @sec:ssla-casimir |
| $c_V$ | 忠实模 $V$ 的迹形式的卡西米尔元素 | @sec:ssla-casimir |
