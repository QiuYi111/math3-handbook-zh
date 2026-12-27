---
title: 本章小结
---

- 一个年轻表（Young tableau）用$1, \dots, n$填满一个图示，当其行和列均递增时称为标准表。行群$R_t$固定托布利德$\{t\}$，列群$C_t$与$R_t$在$1$处相交（@def:ytab-tableau，@def:ytab-standard，@def:ytab-row-column-groups）。
- polytabloid $e_t = \sum_{q \in C_t}\varepsilon(q)\{qt\}$满足 $\sigma e_t = e_{\sigma t}$，Specht 模 $S^\lambda$是它们在 $M^\lambda$中的张成（@def:ytab-polytabloid，@lem:ytab-polytabloid-action，@def:ytab-specht）。
- 每一个$M^\lambda$的子模包含$S^\lambda$或与之正交。因此$S^\lambda$具有特征$\chi^\lambda$且不可约，可表示为有理矩阵（@lem:ytab-submodule、@thm:ytab-irreducible、@cor:ytab-rational）。
- 标准表形的多表形构成$S^\lambda$的一组基，由表形的主导关系及加恩关系保证。因此$\chi^\lambda(1) = f^\lambda$可表示为整数矩阵（@lem:ytab-dominance-tabloids、@prop:ytab-garnir、@thm:ytab-standard-basis、@cor:ytab-dimension）。
- $\chi^\lambda$在$S_{n - 1}$上的限制是$\chi^\mu$的和，对应于被$\lambda$覆盖的$\mu$，且为$\sum_\lambda (f^\lambda)^2 = n!$（@thm:ytab-branching，@prop:ytab-sum-squares）。
- $\xi^\mu = \sum_\lambda K_{\lambda\mu}\chi^\lambda$，其中Kostka数计算内容为$\mu$的填法，其行弱递增，其列严格递增（@def:ytab-kostka，@thm:ytab-young-rule）。
- $f^\lambda = n!/\prod h(i, j)$，由钩子行走法证明（@def:ytab-hook，@thm:ytab-hook-length）。
- $\chi^\lambda$在共轭类上的值是边框条的带符号和；在$n$-循环上，它在钩子$(n - k, 1^k)$上取$(-1)^k$，其余处取$0$（@def:ytab-border-strip，@thm:ytab-murnaghan-nakayama，@prop:ytab-n-cycle）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $t(i, j)$ | 方格$(i, j)$中表图$t$的数值 | @sec:ytab-opening |
| $R_t$, $C_t$ | 表格 $t$ 的行组与列组 | @sec:ytab-opening |
| $\kappa_t$ | 列群$t$在群代数中的带符号和 | @sec:ytab-specht |
| $e_t$ | 一个表图的多表式 $t$ | @sec:ytab-specht |
| $S^\lambda$ | 分割 $\lambda$ 的斯佩特模块 | @sec:ytab-specht |
| $K_{\lambda\mu}$ | Kostka 数 | @sec:ytab-rules |
| $h(i, j)$ | 方格$(i, j)$的钩长 | @sec:ytab-hooks |
| $\operatorname{ht}(\gamma)$ | 一条边带的高度，其行数减一 | @sec:ytab-mn |
