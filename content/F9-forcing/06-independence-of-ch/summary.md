---
title: 本章小结
---

- 偏序集$\operatorname{Fn}(\kappa \times \omega, 2)$添加了$\kappa$个不同的新实数（@lem:cnch-rows）。要反驳连续统假设，我们还必须知道$\omega_2^M$仍然是第二个不可数基数。
- 每个不可数的有限集族，都有一个不可数的子族，其中各集合有同一个根，其余部分两两不交（@lem:cnch-delta-system）。
- 所以如果$J$是可数的，则对每个集合$I$，$\operatorname{Fn}(I, J)$都具有可数链条件（@prop:cnch-ccc）。
- 如果$\mathbb{P}$在$M$中满足可数链条件，那么$M[G]$中任意一个定义在旧集合之间的函数，在每个点处都只有可数多个可能取值（@lem:cnch-approximation）。所以$M[G]$具有与$M$相同的基数和共尾性（@thm:cnch-ccc-cardinals）。
- 用$\omega_2^M$做扩张后，CH不成立（@thm:cnch-not-ch）。如果ZF一致，那么ZFC既不能证明CH，也不能证明$\neg$CH（@thm:cnch-independence）。
- 如果在$M$中$\kappa^{\aleph_0} = \kappa$，那么$\kappa$行恰好给出$2^{\aleph_0} = \kappa$，这可由“好名字”计数得到（@thm:cnch-continuum）。值$\aleph_\omega$是不可能的。
- 可数条件不添加新的实数，而且它们把所有实数列成一个长度为$\omega_1$的列表。所以对每个$M$，都可以力迫CH成立（@thm:cnch-force-ch）。
- 一个实数在$M$上是科恩实数，当且仅当它不落在任何闭的、无处稠密的集合中，而该集合的编码在$M$中（@thm:cnch-cohen-real）。它使旧实数之集成零测集（@prop:cnch-ground-null），而且不给出支配所有旧实数的函数（@prop:cnch-no-dominating）。
- 偏序集的自同构作用于名称（@lem:cnch-symmetry）。遗传对称的名称给出ZF的一个模型$N$（@thm:cnch-symmetric-zf）。在$N$中，新实数之集是无穷的，却没有列表，所以选择公理不成立（@thm:cnch-no-choice）。
- 一个程序能在有限集族中找出Δ-系统（@alg:cnch-delta）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $g_\alpha$ | 一般表的第$\alpha$行，是一个新的实数 | @sec:cnch-opening |
| $\omega_\alpha^M$ | $M$ 中记作 $\omega_\alpha$ 的序数 | @sec:cnch-opening |
| $G_x$ | $x \in 2^\omega$ 的所有有限部分的滤子 | @sec:cnch-cohen-reals |
| $M[x]$ | $M[G_x]$，对$M$上科恩实数$x$作扩张 | @sec:cnch-cohen-reals |
| $[T]$ | 树 $T$ 的各个分支组成的闭集 | @sec:cnch-cohen-reals |
| $N_s$ | 以 $s$ 开头的那些 $x \in 2^\omega$ 组成的集合 | @sec:cnch-cohen-reals |
| $\pi \tau$ | 名称 $\tau$ 在自同构 $\pi$ 作用下的像 | @sec:cnch-symmetric |
| $a_n$，$A$ | 作为数集的行 $n$，以及全部行的集合 | @sec:cnch-symmetric |
| $\operatorname{fix}(E)$ | 固定 $E$ 中每个元素的置换 | @sec:cnch-symmetric |
| $\mathrm{HS}$ | $M$ 中遗传对称的名称类 | @sec:cnch-symmetric |
| $N$ | 对称子模型 $\{\tau_G : \tau \in \mathrm{HS}\}$ | @sec:cnch-symmetric |
| $p \Vdash_N \varphi$ | 条件 $p$ 迫使 $\varphi$ 在 $N$ 中成立 | @sec:cnch-symmetric |
