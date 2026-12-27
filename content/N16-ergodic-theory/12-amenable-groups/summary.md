---
title: 本章小结
---

- 一个Følner序列由一系列有限集合构成，其中每一步仅改变一小部分。可数群恰好存在这样的序列当且仅当它具有不变平均，当且仅当它满足Reiter条件。
- 子群、商群、扩张和递增并集保持这一性质。所有可数阿贝尔群都是 amenable 群，而包含两个字母自由群的群则不是。
- 一个可数群是 amenable 群，当且仅当它在任意非空紧度量空间上由同胚给出的每个作用都有不变的概率测度。
- 每个Følner序列上的平均值在$L^2$处收敛到不变函数的投影。
- 逐点收敛对$\mathbb{Z}^d$中的立方体及所有$f \in L^1$成立。它在某些区间序列上不成立，而在所有温顺序列上成立。
- Ledrappier 的$\mathbb{Z}^2$作用是混合的，但不是阶为$3$的混合。

| 群 | 是 amenable 群吗？ | 原因 |
| --- | --- | --- |
| 网格 $\mathbb{Z}^d$ | 是 | 立方体，份额为 $\frac2n$ |
| 点灯群 | 是 | @eq:flr-lamp-folner，但不是球 |
| 自由群，$\mathrm{SL}_2(\mathbb{Z})$ | 否 | 悖论分解 |

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Gamma$ | 可数群 | @sec:flr-actions |
| $T_g$ | $g$在作用下的映射 | @sec:flr-actions |
| $\mathcal{I}_\Gamma$ | 不变集合的σ代数 | @sec:flr-actions |
| $V_g f$ | $f \circ T_g$ | @sec:flr-actions |
| $A_F f$ | $f \circ T_g$在$g \in F$上的平均值 | @sec:flr-actions |
| $A \triangle B$ | 属于$A$与$B$中恰好一个的点 | @sec:flr-opening |
| $B_n$ | 至多由$n$个生成元构成的乘积 | @sec:flr-opening |
| $F_n$ | Følner 序列中的集合 | @sec:flr-means |
| $Q_n$ | 立方体$[0, n)^d$ | @sec:flr-means |
| $m$ | 不变平均值 | @sec:flr-means |
| $L_s\varphi$ | 函数 $g \mapsto \varphi(sg)$ | @sec:flr-means |
| $\varphi_S$, $p_S$ | $S$中各位之和，以及它们在$\mathbb{F}_2(a)$中的值之和 | @sec:flr-beyond |
