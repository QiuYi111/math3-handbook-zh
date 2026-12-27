---
title: 本章小结
---

- $\mathbb{Z}/n$-模是被$n$零化的阿贝尔群（@prop:lmod-zn-modules）。$k[x]$-模是一个带有单个矩阵的空间，$k[x, y]$-模是一个带有两个可交换矩阵的空间，模同时共轭（@prop:lmod-commuting-pairs）。在$\mathbb{F}_2^2$上，有$88$个可交换对，分属$28$类。
- 一个环上的左模具有$(rs)m = r(sm)$（@def:lmod-left-module）。例子是$M_n(k)$上的列向量，其子模仅有$0$和$k^n$，以及$k[G]$上的模，这些是$G$（@prop:lmod-group-action）的表示。四元数是一个模，$k[x]$也是韦伊代数上的一个模，在特征$0$（@prop:lmod-weyl-no-finite）下没有非零有限维模。
- 右模满足$m(rs) = (mr)s$，并且是对偶环$R^{\mathrm{op}}$上的左模（@prop:lmod-right-is-left）。双模带有可交换的左作用与右作用（@def:lmod-bimodule）。
- 子模、商模、同构定理和直和适用于任意环。但$\operatorname{Hom}_R(M, N)$仅是一个阿贝尔群，而$m \mapsto rm$仅当$r$在中心时才是同态。
- $\operatorname{End}_R(R) \cong R^{\mathrm{op}}$（@thm:lmod-end-of-r）和$\operatorname{End}_R(R^n) \cong M_n(R^{\mathrm{op}})$（@thm:lmod-end-free）。$\operatorname{End}_R(M)$中的幂等元对应于分解$M = N \oplus K$（@thm:lmod-summands-idempotents）。@alg:lmod-commutant计算一组矩阵的交换子，而@alg:lmod-submodules列出有限模的子模。
- 箭图的表示就是其路径代数上的模（@prop:lmod-quiver-modules）。单箭头的表示是三个不可分解表示的和，由秩来计数（@prop:lmod-two-vertex）。
- 具有到除环的同态的环具有不变基数（@thm:lmod-ibn-division），每一个非零交换环也具有不变基数。可数维空间的自同态环具有$R \cong R^2$（@prop:lmod-no-ibn）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| ${}_RM$ | 一个左$R$-模$M$ | @sec:lmod-left |
| $M_R$ | 一个右$R$-模$M$ | @sec:lmod-right |
| ${}_RM_S$ | 一个$(R, S)$-双模$M$ | @sec:lmod-right |
| $V_A$ | 矩阵 $A$ 的 $k[x]$-模 | @sec:lmod-concrete |
| $k[G]$ | 群$G$在$k$上的群代数 | @sec:lmod-left |
| $\mathbb{H}$ | 四元数 | @sec:lmod-left |
| $A_1(k)$ | $k$上的Weyl代数 | @sec:lmod-left |
| $T_2(k)$ | 上三角 2 阶矩阵 | @sec:lmod-left |
| $R^{\mathrm{op}}$ | $R$的反环，其乘法为$r * s = sr$ | @sec:lmod-right |
| $\operatorname{End}_R(M)$ | $M$的自同态环 | @sec:lmod-endomorphisms |
| $\rho_a$ | 右乘$a$ | @sec:lmod-endomorphisms |
| $S'$, $S''$ | 矩阵集合的交换子与二次交换子 | @sec:lmod-endomorphisms |
| $kQ$ | 有向图$Q$在$k$上的路径代数 | @sec:lmod-quivers |
