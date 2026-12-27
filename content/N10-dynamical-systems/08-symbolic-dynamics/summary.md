---
title: 本章小结
---

- 序列空间$\Sigma_N$是由符号$0, \ldots, N - 1$组成的序列的集合，距离为$d(s, t) = \sum \delta(s_i, t_i) 2^{-i}$（@def:symb-sequence-space，@eq:symb-metric）。两个序列的前面一段相等得越长，它们就越接近。圆柱集$[w]$既是开集又是闭集，并构成一组基（@def:symb-cylinder，@prop:symb-cylinders，@fig:symb-cylinders）。$\Sigma_N$是紧致的、完全不连通的，且没有孤立点；$\Sigma_2$与康托尔集同胚（@prop:symb-cantor）。
- 移位$\sigma$删除第一个符号（@def:symb-shift，@fig:symb-shift）。它是连续的，到一$N$，有$N^n$个满足$\sigma^n(s) = s$的点，其周期点稠密，且两个不同的轨道彼此分离（@thm:symb-shift）。列出所有词的序列有一条稠密轨道（@prop:symb-dense-orbit）。双边移位是同胚，具有相同的性质（@prop:symb-two-sided）。
- 一个子移位是被移位映射到自身的闭集，而有限型子移位禁止有限多个词。每个都是矩阵 $A$ 的 $0$s 和 $1$s 的图中行走的集合 $\Sigma_A$（@def:symb-sft, @eq:symb-sigma-a）。黄金均值移位禁止 $11$（@ex:symb-golden-mean, @fig:symb-graphs）。具有 $\sigma^n(s) = s$ 的点的个数是 $\operatorname{tr} A^n$，长度为 $n$ 的词的个数是矩阵 $A^{n-1}$（@thm:symb-trace, @eq:symb-trace, @alg:symb-count）中所有元素的和。
- 对于不可约矩阵，词数按$\lambda^n$增长，其中$\lambda$是佩龙根（@thm:symb-growth，@eq:symb-growth，@fig:symb-growth）；对黄金均值移位，$\lambda = \varphi$。$\Sigma_A$的移位是拓扑传递的，当且仅当$A$不可约；是拓扑混合的，当且仅当$A$是本原的（@def:symb-transitive，@thm:symb-transitive）。
- 当$\mu > 4$时，$[0, 1]$中在$\mu x(1 - x)$下轨道始终留在$[0, 1]$内的点构成康托尔集$\Lambda$。符号序列给出从$\Lambda$上的映射到$\Sigma_2$上移位的共轭（@def:symb-itinerary，@lem:symb-intervals，@thm:symb-logistic，@fig:symb-logistic-cantor）。$\mu > 2 + \sqrt5$的证明用到扩张估计@eq:symb-expansion和嵌套区间@eq:symb-length。符号序列以及具有给定符号序列的点由@alg:symb-itinerary计算。
- 马尔可夫分割把区间切成若干块，使映射把每一块映到若干块的并集（@def:symb-markov-partition）。若映射是扩张的，则编码是从某个有限型子移位到该映射的半共轭，除分割点的轨道外是一一对应的（@prop:symb-markov-semiconjugacy）。二倍映射和帐篷映射都有这样的分割（@fig:symb-markov，@eq:symb-tent-matrix）；环面上的猫映射有由两个矩形组成的分割（@fig:symb-cat-markov）。
- Artin-Mazur zeta函数把周期点的个数$N_n$汇总成一个幂级数，并按周期轨道写成乘积（@def:symb-zeta，@eq:symb-zeta，@eq:symb-euler）。对于有限型子移位，它是$1/\det(I - tA)$（@thm:symb-zeta，@eq:symb-zeta-det，@fig:symb-zeta）；对于黄金均值移位，它是$1/(1 - t - t^2)$。
