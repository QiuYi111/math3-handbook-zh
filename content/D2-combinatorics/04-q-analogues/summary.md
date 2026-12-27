---
title: 本章小结
---

- 一个$q$-类比是出现在$q$中的表达式，它在$q = 1$处给出经典数值。$q$-整数是$[n]_q = 1 + q + \dots + q^{n-1}$，而$q$-阶乘$[n]_q! = [1]_q [2]_q \cdots [n]_q$是$S_n$的倒置多项式。
- 高斯二项式系数$\binom{n}{k}_q = [n]_q!/([k]_q! \, [n - k]_q!)$按逆序数统计$W(n, k)$中的词。所以它是一个各项系数为非负整数的多项式。
- 它满足两个$q$-帕斯卡规则$\binom{n}{k}_q = \binom{n-1}{k-1}_q + q^k \binom{n-1}{k}_q = \binom{n-1}{k}_q + q^{n-k} \binom{n-1}{k-1}_q$，其系数对称且单峰。
- 一个词是方框中的一条路径，其逆序数就是路径上方的格子数。因此$\binom{n}{k}_q$按大小对方框$(n - k) \times k$中的分拆计数，它的极限是$1/(q)_k$。
- $q$-范德蒙恒等式把一个词分成两段，跨越两段的逆序数给出$q$的幂。
- 在域$\mathbb{F}_p$上，可逆$n \times n$矩阵的个数是$p^{\binom{n}{2}} (p - 1)^n [n]_p!$，$\mathbb{F}_p^n$中维度为$k$的子空间的个数是$\binom{n}{k}_p$。
- 具有固定主元的简化阶梯形有$p^{|\lambda|}$个，其中$\lambda$是主元的划分（partition）。这把子空间分成许多单元，方框中的每个划分对应一个单元。
- $q$-二项式定理：$\prod_{i<n} (1 + q^i x) = \sum_k q^{\binom{k}{2}} \binom{n}{k}_q x^k$。它取极限得到欧拉的两个乘积，它们按部分个数统计分拆。
- $\mathbb{F}_p^n$的子空间的最大链有$[n]_p!$条，这等于$[n]$的排列数$n!$。$q$-多重二项式系数统计具有给定步长的链。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $[n]_q$ | $q$-整数 $1 + q + \dots + q^{n - 1}$ | @sec:qan-integers |
| $[n]_q!$ | $q$-阶乘 $[1]_q [2]_q \cdots [n]_q$ | @sec:qan-integers |
| $\binom{n}{k}_q$ | 高斯二项系数 | @sec:qan-gaussian-binomial |
| $\binom{n}{k_1, \dots, k_r}_q$ | $q$-多重二项式系数 | @sec:qan-chains |
