---
title: 本章小结
---

- 每一个排列都可以表示为不相交循环的乘积，且这种分解在因子顺序上是唯一的（@thm:alt-cycle-decomposition）。这些循环是$\langle \sigma \rangle$的轨道，其阶是循环长度的最小公倍数。
- 共轭重新标记：$\sigma (a_1\ \dots\ a_k) \sigma^{-1} = (\sigma(a_1)\ \dots\ \sigma(a_k))$。两个排列在$S_n$中是共轭的，当且仅当它们具有相同的循环类型（@thm:alt-conjugacy），且一个类包含$n!/\prod_k k^{m_k} m_k!$个元素（@prop:alt-class-size）。
- 对换生成$S_n$，相邻对换（@prop:alt-transpositions-generate）也生成它。符号映射是同态，对换是奇排列，一个$k$-轮换的符号为$(-1)^{k-1}$（@prop:alt-sign-hom）。
- 交错群$A_n$是符号映射的核，其阶为$n!/2$（@def:alt-alternating-group）。它由3-循环生成（@prop:alt-three-cycles-generate）。
- $S_n$中的一个类在$A_n$中分裂成两个$A_n$类，当且仅当中心化子包含在$A_n$中，即当循环长度都是奇数且互不相同时（@prop:alt-class-split）。$A_4$的类大小为$1, 3, 4, 4$，$A_5$的类大小为$1, 15, 20, 12, 12$。
- 在十五子棋（15-puzzle）中，空白格从起点回到起点所产生的排列是偶排列（@prop:alt-fifteen-puzzle），并且每一个偶排列都可以到达。在魔方中，角块排列与棱块排列具有相同的符号（@prop:alt-rubik-parity），该群有$43\,252\,003\,274\,489\,856\,000$个元素。
- $A_5$是单群，由其类大小可知（@thm:alt-a5-simple）；正二十面体的旋转群也是单群。$A_n$对$n \geq 5$是单群，因为有换位子能产生一个3-循环（@thm:alt-an-simple）；$S_n$的正规子群是$\{e\}$、$A_n$和$S_n$（@cor:alt-normal-sn）。
- 对稳定化子链取商，$|G|$等于各基本轨道大小的乘积（@prop:alt-chain-order），并可用筛法（@alg:alt-sift）检验元素是否属于该群。Schreier 引理给出稳定化子的生成元（@lem:alt-schreier），Schreier–Sims 算法则从生成元构造该链（@alg:alt-schreier-sims）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $A_n$ | 兰兰对$n$个点的偶排列的交错群 | @sec:alt-sign |
