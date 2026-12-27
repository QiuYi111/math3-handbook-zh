---
title: 本章小结
---

- 汉明距离$d(x, y)$计算两个长度为$n$的词在哪些位置不同。它是$A^n$上的一个度量，即二进制词在立方体$Q_n$中的距离。在域上，$d(x, y) = \operatorname{wt}(x - y)$。
- 半径为$r$的汉明球在$A^n$中，包含$\lvert A \rvert = q$，共有$V_q(n, r) = \sum_{i \le r} \binom{n}{i} (q - 1)^i$个词。
- 最小距离为$d$的码能检测$d - 1$个错误，通过最近码字解码能纠正$\lfloor (d - 1)/2 \rfloor$个错误，并且在$2t + e \le d - 1$时能同时纠正$t$个错误和$e$个擦除。
- 在具有$0 < p < 1/2$的二元对称信道中，最大似然解码即为最近码字解码。长度为$n$的词中的错误个数服从二项分布，其期望为$pn$。
- 对于$0 \le r \le (1 - 1/q) n$，汉明球的体积介于$q^{h_q(r/n) n}/(n + 1)$和$q^{h_q(r/n) n}$之间。
- 香农定理：对每个速率$R < 1 - h(p)$，都存在速率至少为$R$的二进制码，使得每个码字在二元对称信道上的失败概率都小于任意给定的$\varepsilon > 0$。当速率高于$1 - h(p)$时，失败概率不会趋近于0。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $A^n$ | 字母表$A$上长度为$n$的词 | @sec:chan-opening |
| $d(x, y)$ | 两个词的汉明距离 | @sec:chan-distance |
| $\operatorname{wt}(x)$ | 向量的汉明重量 | @sec:chan-distance |
| $B(x, r)$ | 以$x$为球心、半径为$r$的汉明球 | @sec:chan-distance |
| $V_q(n, r)$ | 汉明球中的词数 | @sec:chan-distance |
| $(n, M, d)_q$ | $q$元字母表上长度为$n$、有$M$个码字、最小距离为$d$的码 | @sec:chan-codes |
| $d(C)$ | 一个码的最小距离 | @sec:chan-codes |
| $R$ | 一个码的速率$(\log_q M)/n$ | @sec:chan-codes |
| $\delta$ | 一个码的相对距离 $d/n$ | @sec:chan-codes |
| $p$ | 信道的交叉概率或擦除概率 | @sec:chan-channel |
| $\mathbb{P}(y \mid x)$ | 发送$x$时信道输出$y$的概率 | @sec:chan-channel |
| $h(x)$ | 二进制熵函数 | @sec:chan-entropy |
| $h_q(x)$ | $q$元熵函数 | @sec:chan-entropy |
