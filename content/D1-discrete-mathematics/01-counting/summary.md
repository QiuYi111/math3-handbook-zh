---
title: 本章小结
---

- 一个有限集合$A$的大小为$n$，当且仅当存在从$[n] = \{1, \dots, n\}$到$A$（@def:finite-count）的双射。双射保持大小（@prop:cnt-same-size），这是本章所有计数的基础。
- 和法则：不相交有限集合的并集的大小，等于这些集合各自大小之和（@thm:sum-rule）。补集法则用来数一个集合所遗漏的部分。重复计算和遗漏情况是两种常见的错误。
- 乘法原理：$\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$，其一般形式是一系列$k$个选择，其中第$i$个选择总是有$n_i$种选项，共得到$n_1 n_2 \cdots n_k$种结果（@thm:product-rule）。
- 字母表$A$上长度为$k$的词，是集合$A^k$（@def:word）中的一个元素。字母表有$n$个字母时，长度为$k$的词共有$n^k$个；从$A$到$B$的函数共有$\lvert B \rvert^{\lvert A \rvert}$个（@thm:count-functions）。
- 一个含$n$个元素的集合有$2^n$个子集（@thm:count-subsets），这由子集与二进制词之间的双射得出。程序用二进制从 0 数到$2^n - 1$，就能列出这些子集（@alg:enumerate-subsets）。
- 双射证明用两个集合之间的双射来说明它们的大小相等。翻转元素 1，就能说明$[n]$中偶数子集和奇数子集一样多（@prop:cnt-even-odd）。
- 双重计数：按行、按列分别数同一组配对，两个和相等（@thm:double-counting）。一定要说出两边数的是哪个集合。
- 握手次数：度数之和是握手次数的两倍（@prop:handshake-count），所以度数为奇数的点数是偶数。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $[n]$ | 第一个 $n$ 个正整数构成的集合 $\{1, 2, \dots, n\}$ | @sec:what-counting-means |
| $\lvert A \rvert$ | 有限集合的元素个数 $A$ | @sec:what-counting-means |
| $A^{k}$ | 长度为$k$的字母表$A$上的词的集合 | @sec:functions-subsets-words |
| $B^{A}$ | 从$A$到$B$的函数集合 | @sec:functions-subsets-words |
| $\chi_{S}$ | 子集$S$的示性函数，于$S$处取值为1，于$S$处取值为0 | @sec:functions-subsets-words |
| $\mathcal{P}(A)$ | $A$的幂集，即其所有子集组成的集合 | @sec:functions-subsets-words |
| $\lfloor x \rfloor$ | $x$的整数部分，不超过$x$的最大整数 | @sec:double-counting |
| $\deg(p)$ | 包含$p$的握手次数 | @sec:handshake-count |
