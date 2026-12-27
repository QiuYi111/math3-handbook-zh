---
title: 本章小结
---

- 在长度为$n$的输入上，最多访问$s \geq 1$个工作格子的机器至多有$(n + 2) \, 2^{cs}$种配置（@lem:spcx-configurations）。
- 设$S$是空间可构造的。若$S(n) \geq n + 1$，则$\mathrm{NTIME}(S) \subseteq \mathrm{SPACE}(S)$。若$S(n) \geq \log n$，则$\mathrm{NSPACE}(S)$包含于各$\mathrm{DTIME}(2^{cS})$类的并集中（@thm:spcx-space-time）。
- 如果$g(n) \geq \log n$是空间可构造的且$1 \leq f(n) = o(g(n))$，则$\mathrm{SPACE}(f) \subsetneq \mathrm{SPACE}(g)$（@thm:spcx-hierarchy）。所以$\mathrm{L} \subsetneq \mathrm{PSPACE}$（@cor:spcx-l-pspace）。
- $\le_{\ell}$是传递的（@prop:spcx-log-composition），且$\mathrm{PATH}$是NL完全的（@thm:spcx-path-nl-complete）。
- 如果$S(n) \geq \log n$是空间可构造的，则$\mathrm{NSPACE}(S) \subseteq \mathrm{SPACE}(S^2)$（@thm:spcx-savitch）且$\mathrm{NSPACE}(S) = \mathrm{coNSPACE}(S)$（@thm:spcx-immerman-szelepcsenyi）。所以$\mathrm{NPSPACE} = \mathrm{PSPACE}$和$\mathrm{NL} = \mathrm{coNL}$。
- $\mathrm{TQBF}$与广义地理问题在$\le_p$归约下都是 PSPACE-完全的（@thm:spcx-tqbf，@thm:spcx-geography）。
- 设$p$为质数，设$P$是$\mathbb{F}_p$上的多项式，且$\deg P < p - 1$。那么$P(\lambda \tau + v)$对$\lambda = 1, \dots, p - 1$求和的结果是$-P(v)$（@lem:spcx-dirty-sum）。当$m \geq 1$时，不超过$2m$的质数至少有$m / \log(2m)$个（@lem:spcx-primes）。
- 取一棵高度不超过$h$的树，每个顶点至多有$d \geq 2$个子节点，每个节点的值为$b$位。若它的数据在空间$\sigma$中计算，则根节点的值可在空间$O(db + h \log(db) + \sigma)$中计算（@thm:spcx-cook-mertz）。
- 若$T(n) \geq n$，且$\operatorname{bin}(T(n))$在空间$O(\sqrt{T \log T})$中计算，则$\mathrm{DTIME}(T) \subseteq \mathrm{SPACE}(\sqrt{T \log T})$（@thm:spcx-williams）。因此，$\mathrm{SPACE}(n)$中有些集合不属于$\mathrm{DTIME}(n^{2 - \varepsilon})$，对任何$\varepsilon > 0$都如此（@cor:spcx-williams-lower）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathrm{SPACE}(S)$, $\mathrm{NSPACE}(S)$ | 用空间$O(S(n))$判定的集合，分别对应无猜测和有猜测的情形 | @sec:spcx-classes |
| $\mathrm{L}$, $\mathrm{NL}$ | $\mathrm{SPACE}(\log n)$和$\mathrm{NSPACE}(\log n)$ | @sec:spcx-classes |
| $\mathrm{PSPACE}$, $\mathrm{NPSPACE}$ | 用多项式空间判定的集合，分别对应无猜测和有猜测的情形 | @sec:spcx-classes |
| $A \le_{\ell} B$ | $A$在对数空间内归约到$B$ | @sec:spcx-log-space |
| $\mathrm{PATH}$ | 有向图中的路径问题 | @sec:spcx-log-space |
| $\mathrm{coNSPACE}(S)$, $\mathrm{coNL}$ | $\mathrm{NSPACE}(S)$和$\mathrm{NL}$中集合的补集 | @sec:spcx-counting |
| $R_i$, $r_i$ | 从$s$出发最多经过$i$条边所能到达的顶点，及其数量 | @sec:spcx-counting |
| $\mathrm{TQBF}$ | 真实的量化布尔公式 | @sec:spcx-tqbf |
| $v_u$, $f_u$ | 树中顶点$u$的值与函数 | @sec:spcx-tree |
| $q_j(i)$, $g_j(i)$ | 头$j$在区间$i$开始时的方块，以及它在该区间内的移动 | @sec:spcx-williams |
