---
title: 本章小结
---

- 设$T$是时间可构造的，且$N$在非确定性时间$c \, T$内决定$A$。对每个长度为$n$的输入$x$，存在一个合取范式公式$\varphi_x$，包含$O(T(n) \log T(n))$个至多三个文字的子句（@thm:npcr-short-cook-levin）。该公式的满足赋值与$N$在$x$上的接受路径一一对应。该公式由两部分构成：一部分是仅依赖于$n$的公式$\Phi_n$，另一部分是$n$个单文字子句，用于固定$x$。若$\operatorname{bin}(T(n))$能从$\operatorname{bin}(n)$在$\log T(n)$的多项式时间内计算得出，则$\Phi_n$的第$j$个子句可从$\operatorname{bin}(n)$和$\operatorname{bin}(j)$在同样时间内计算得出。
- $\mathrm{E} = \mathrm{NE}$ 当且仅当 $\mathrm{NP}$ 中的每个计数集都在 $\mathrm{P}$（@thm:npcr-tally）中。
- 若$\mathrm{P} \neq \mathrm{NP}$，集合$\mathrm{NP}$中有些集合既不在$\mathrm{P}$中，也不是NP完全的（@thm:npcr-ladner）。
- 两个可以填充的集合若可相互归约，则在多项式时间内同构（@thm:npcr-berman-hartmanis）。$\mathrm{SAT}$、$\mathrm{3SAT}$和$\mathrm{CLIQUE}$都是可填充的（@prop:npcr-sat-paddable）。
- 如果$\mathrm{P} \neq \mathrm{NP}$，则不存在NP难的稀疏集（@thm:npcr-mahaney）。
- 一台机器在至多$c_A (t \log t + q(|\varphi|))$步内为每个可满足的$\varphi$找到一个满足赋值，如果一台机器$A$在$t \geq 2$步内找到一个满足赋值（@thm:npcr-levin-search）。这里$q$是一个固定的多项式，常数$c_A$仅依赖于$A$。
- $\mathrm{FACTOR} \in \mathrm{NP} \cap \mathrm{coNP}$（@prop:npcr-factoring）。如果$\mathrm{TFNP}$中的某个问题是 NP 难的，则$\mathrm{NP} = \mathrm{coNP}$（@prop:npcr-tfnp）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathrm{SAT}$, $\mathrm{3SAT}$ | 合取范式中可满足公式的编码，以及每条子句含三个文字的可满足公式的编码 | @sec:npcr-opening |
| $\Phi_n$, $\varphi_x$ | 长度为$n$的所有输入的公式，以及输入$x$的公式 | @sec:npcr-short |
| $U_A$ | $A$的计数集合 | @sec:npcr-tally |
| $H(n)$, $S$ | 慢慢增长的函数和 Ladner 定理证明中的集合 | @sec:npcr-ladner |
| $\mathrm{pad}$, $\mathrm{dec}$ | 一个集合及其解码器的填充函数 | @sec:npcr-isomorphism |
| $\mathrm{Left}$, $a^*$ | 左集为 $\mathrm{SAT}$，且最左满足的赋值 | @sec:npcr-sparse |
| $\mathrm{FACTOR}$ | 兰兰与本的配对 $\langle N, d \rangle$ 对于 $N$ 存在因数 $e$ 与 $1 < e \leq d$ | @sec:npcr-tfnp |
| $\mathrm{TFNP}$ | 总有多项式长度解的问题，其解可以在多项式时间内被验证 | @sec:npcr-tfnp |
| $\mathrm{PPAD}$ | 这类搜索问题：给定一个有向图中的路径起点，其中每个顶点最多有一条入边和一条出边，求另一端点 | @sec:npcr-tfnp |
