---
title: 本章小结
---

- 对于两个集合，$\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$（@prop:ie-two-sets），三个集合则需要三重交集（@prop:ie-three-sets）。交集必须仔细计算：4 和 6 的公倍数是 12 的倍数。
- 容斥原理计算不具有 $n$ 性质的元素数量为 $\sum_J (-1)^{\lvert J \rvert} \lvert A_J \rvert$（@thm:inclusion-exclusion）。证明中对每个元素进行计数：具有 $m \ge 1$ 性质的元素增加 $(1 - 1)^m = 0$。当 $\lvert A_J \rvert$ 仅依赖于 $\lvert J \rvert$ 时，总和包含 $n + 1$ 项（@cor:ie-symmetric）。
- $[n]$的错排，即没有不动点的排列（@def:derangement），数量为$D_n = n! \sum_{k=0}^{n} (-1)^k / k!$（@thm:derangement-count），以及$D_n = n D_{n-1} + (-1)^n$。恰好有$\binom{n}{k} D_{n-k}$个排列具有$k$个不动点。在N1的链接中，$D_n / n!$趋近于$1/e$。
- 从一个$n$元集到一个$k$元集的满射共有$\operatorname{Sur}(n, k) = \sum_j (-1)^j \binom{k}{j} (k-j)^n$个（@def:surjection-count,@thm:surjection-count），且$\operatorname{Sur}(n, k) = k! \, S(n, k)$，其中$S(n, k)$表示划分为$k$个非空块的划分数（@prop:ie-stirling-formula）。
- 欧拉函数$\varphi(n)$计算与$m \in [n]$互素的$\gcd(m, n) = 1$（@def:euler-phi），并求出$\varphi(n) = n \prod_{p \mid n} (1 - 1/p)$在$n$的所有质数上的值（@thm:totient-formula）。一个筛法同时计算所有$m \le n$的$\varphi(m)$（@alg:totient-sieve）。
- 若交错和在$(-1)^t S_t$项后终止，则它是偶数$t$的上界和奇数$t$的下界（@thm:bonferroni）。情况$t = 1$是并界。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $D_n$ | $[n]$个元素的错排数 | @sec:derangements |
| $\operatorname{Sur}(n, k)$ | 从一个$n$元集到一个$k$元集的满射个数 | @sec:surjections |
