---
title: 本章小结
---

- 当一个码各码字周围半径为$t$的球填满整个空间时，它就是完美码。此时$M \, V_q(n, t) = q^n$且$d = 2t + 1$。
- $\operatorname{Ham}(r, q)$ 为 $\mathbb{F}_q^r$ 的每个比例向量类设置一列。它与 $d = 3$ 完美匹配，校验码能指出错误的位置和大小。
- 延长后保持$k$不变；对具有奇数$d$的二元码，延长后得到$d + 1$。删去$d \ge 2$中一位后保持$k$不变，且$d$最多降低 1。缩短后$k$最多降低 1，$d$保持不变或增大。
- 单纯形码是汉明码的对偶码。其所有非零码字的权值为$q^{r-1}$。
- $\mathcal{G}_{24}$是一个自对偶$[24, 12, 8]$码，且$\mathcal{G}_{12}$是一个自对偶$[12, 6, 6]_3$码。在某一位上删去后，它们分别得到完美码$\mathcal{G}_{23}$和$\mathcal{G}_{11}$。
- 在素数幂大小的字母表上，每一个完美码要么是平凡的，要么具有汉明码或戈莱码的参数。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Ham}(r, q)$ | 哈明码的冗余$r$ over $\mathbb{F}_q$ | @sec:hgol-hamming |
| $\widehat{C}$ | $C$的扩展码 | @sec:hgol-modify |
| $\mathcal{G}_{24}$, $\mathcal{G}_{23}$ | 扩展的和二进制戈莱码 | @sec:hgol-golay |
| $B$ | $\mathcal{G}_{24}$ 的带边循环矩阵 | @sec:hgol-golay |
| $\mathcal{G}_{12}$, $\mathcal{G}_{11}$ | 扩展的三元哥雷码 | @sec:hgol-ternary |
| $S$ | $\mathcal{G}_{12}$的符号矩阵 | @sec:hgol-ternary |
