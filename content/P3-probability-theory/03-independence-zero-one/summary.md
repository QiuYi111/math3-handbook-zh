---
title: 本章小结
---

- 若乘积法则对从有限多个σ-代数中各取一个事件成立，则这些σ-代数$\mathcal{F}_i$独立（@def:indep-sigma-algebras）。若随机变量的σ-代数独立，则这些随机变量独立。
- 只需检验乘积法则在生成σ-代数的π-系统上成立（@thm:indep-pi-system）。不相交的独立σ-代数组生成独立的σ-代数（@thm:indep-grouping），因此独立序列中不相交块上的函数是相互独立的。
- 独立变量的联合分布是其各自分布的乘积（@prop:indep-product-law），乘积的期望等于期望的乘积（@prop:indep-mean-product）。存在具有给定分布的独立序列，柯尔莫哥洛夫扩展定理通过一致的有限部分分布构建出整个序列。
- 两两独立比独立弱。从$k$个公平比特，其模$2$的和得到$2^k - 1$个两两独立的公平比特（@prop:indep-xor）。两两独立变量的方差相加（@prop:indep-variance-pairwise），因此切比雪夫不等式和弱大数定律仍然成立。这类比特需要更少的随机比特，从而实现了算法的去随机化。
- 博雷尔-坎泰利第二引理对两两独立的事件成立，更一般地，当$\operatorname{Var}(N_n) / m_n^2 \to 0$时成立（@thm:indep-borel-cantelli-pairwise）。从$n$开始的连续$c \log_2 n$次正面出现无穷多次当$c < 1$，只出现有限次当$c > 1$；而在$n$次公平抛掷中，最长连串满足$L_n / \log_2 n \to 1$（@prop:indep-longest-run）。
- 尾σ代数包含那些不依赖于任何有限个变量的事件（@def:indep-tail）。柯尔莫哥洛夫0-1律说明，独立序列的尾事件的概率为$0$或$1$，因为它与自身独立（@thm:indep-kolmogorov-01）。尾变量几乎必然为常数；对于独立同分布的系数，只要$0$不是几乎必然成立，级数$\sum_n X_n z^n$的收敛半径就为$1$或$0$，取决于$\mathbb{E}[\log^+ \lvert X_1 \rvert]$是否为有限值。
- 可交换事件在序列的有限置换下不变（@def:indep-exchangeable）。对于独立同分布的变量，由Hewitt-Savage 0-1律，其概率为$0$或$1$（@thm:indep-hewitt-savage）。因此随机游走以概率$0$或$1$无穷多次返回$0$，且$\limsup_n S_n$是常数。
- 0-1律把“概率是多少？”变成“是$0$还是$1$？”。对于随机级数、渗流和正规数，还需要第二个论证来决定是哪一种。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\sigma(X_i : i \in I)$ | 由变量 $X_i$ 生成的 σ-代数 | @sec:indep-generators |
| $Y_S$ | $S$中比特的奇偶性，即$\sum_{i \in S} B_i \bmod 2$ | @sec:indep-pairwise |
| $L_n$ | 抛掷$n$次时连续出现正面的最大长度 | @sec:indep-borel-cantelli |
| $\mathcal{T}$ | 一个序列的尾σ代数 | @sec:indep-tail |
| $\log^+ x$ | 正部 $\max(\log x, 0)$ | @sec:indep-tail |
