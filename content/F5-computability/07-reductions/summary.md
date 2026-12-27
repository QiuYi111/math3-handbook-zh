---
title: 本章小结
---

- 从$A$到$B$的多一归约$f$是全函数且可计算的，满足$x \in A \iff f(x) \in B$；一一归约是单射的归约（@def:rice-many-one，@fig:rice-reduction）。归约可以复合；可判定性沿归约方向向下传递，因此不可判定性向上传递（@prop:rice-transitive，@prop:rice-down）。$K$和$K_0$可以互相归约（@prop:rice-k-k0）。
- 由s-m-n定理构造一个程序，可证明以下问题都不可判定：是全函数、函数相等、在$0$上停机、定义域为空、等于常函数$0$（@prop:rice-totality，@prop:rice-equivalence）。
- Rice定理：除$\emptyset$和$\mathbb{N}$之外，每个索引集都不可判定。程序文本或运行时间的性质不在此列（@def:rice-index-set，@thm:rice-rice，@fig:rice-rice）。
- 波斯特对应问题不可判定：机器的实例有匹配，当且仅当运行停机。只有单个字母时它是可判定的（@def:rice-pcp，@lem:rice-pcp-run，@thm:rice-pcp，@prop:rice-pcp-unary，@fig:rice-pcp，@fig:rice-pcp-from-tm）。
- 半群的字问题不可判定，可由机器对应的确定性Thue系统证明。某些有限展示群的字问题和铺砖问题也不可判定（@def:rice-thue-system，@thm:rice-word-semigroups，@thm:rice-word-groups，@thm:rice-tiling，@fig:rice-thue，@fig:rice-wang）。
- 丘奇定理：机器的运行对应一个一阶句子，该句子有效当且仅当机器停机，因此有效性不可判定（@prop:rice-tableau-sentence，@thm:rice-church，@fig:rice-tableau）。
- $3 \times 3$整数矩阵的死亡问题和希尔伯特第十问题都不可判定。每个单独的问题都有答案，缺少的是一致的方法（@thm:rice-mortality，@fig:rice-mortality）。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $A \le_m B$ | $A$多一归约到$B$ | @sec:rice-reductions |
| $A \le_1 B$ | $A$一一归约到$B$ | @sec:rice-reductions |
| $\mathrm{Tot}$ | 总函数的索引 | @sec:rice-programs |
| $\mathrm{Eq}$ | 同一函数的索引对 | @sec:rice-programs |
| $E$ | 空函数的索引 | @sec:rice-programs |
| $\mathrm{PCP}$ | 有匹配的对应问题实例 | @sec:rice-pcp |
| $D_{M, w}$ | 机器$M$在输入$w$上的实例 | @sec:rice-pcp |
| $T_M$ | 机器$M$的半Thue系统 | @sec:rice-word |
| $x \sim y$ | $x$ 和 $y$ 在 Thue 系统中等价 | @sec:rice-word |
| $\sigma_w$ | 描述在$w$上运行的句子 | @sec:rice-church |
