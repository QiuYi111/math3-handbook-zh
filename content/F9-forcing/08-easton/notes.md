---
title: 补充阅读
---

## 历史

1905年，Julius König 证明了由自然数对应的一个非零基数构成的递增序列 $\kappa_0 < \kappa_1 < \kappa_2 < \dots$ 的和小于它们的积 [@konig1905]。这一一般不等式如今以他的名字命名，相干性定律由此得出。以后继数为底数的幂的递推公式见于Felix Hausdorff于1904年发表的一篇论文 [@hausdorff1904]。

在科恩的工作之后，Robert Solovay 研究了哪些基数$2^{\aleph_0}$可以@solovay1965。他同时还确定了有限多个幂$2^{\aleph_n}$的值@kanamori2008。William Easton 随后一次处理了所有正则基数。他1964年在普林斯顿的博士论文于1970年发表@easton1970。带特殊支撑的乘积以及第8.4节的引理都来自这项工作。

Easton 定理留下了奇异基数的问题。Jack Silver 在1974年温哥华会议的论文集中发表了他的定理 [@silver1975]。James Baumgartner 和 Karel Prikry 找到了我们所使用的初等证明，发表于1976年 [@baumgartnerprikry1976]。Menachem Magidor 从大基数出发，在1977年的两篇论文中证明了 SCH 可以在$\aleph_\omega$处失效，并且$\aleph_\omega$可以是 GCH 首次失效的基数 [@magidor1977; @magidor1977a]。Saharon Shelah 发展了可能共尾性理论，他1994年的专著中给出了界$\aleph_{\omega_4}$ [@shelah1994]。

## 它在哪里用到

第9.5节和第9.6节用一串偏序集作力迫，其中每个偏序集都可以依赖于前面的滤子。第8.3节中的坏序就是这种形式的两步序列。第10.8节讨论 SCH 失效所背后的大基数。第10章在讲可测基数时再次用到平稳集和 Fodor 引理。

## 其他书籍

[@kunen2011, 第V章] 给出对基数集合的 Easton 定理，以及引理和乘积。[@jech2003, 第15章] 给出对类的定理。同一本书第5章在 SCH 下计算幂，第8章有 Silver 定理。

Mathlib 中有 König 不等式 `Cardinal.sum_lt_prod` 和共尾性定律 `Cardinal.lt_cof_ord_power` [@mathlib2026]。它没有力迫，所以没有 Easton 定理。
