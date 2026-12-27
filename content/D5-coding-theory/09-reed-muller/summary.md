---
title: 本章小结
---

- 每个函数$\mathbb{F}_2^m \to \mathbb{F}_2$都是对每个变量次数至多为1的多项式。$\operatorname{RM}(r, m)$由总次数至多为$r$的多项式组成。
- 这是一个$[2^m, \sum_{i \le r} \binom{m}{i}, 2^{m-r}]$码。它的对偶码是$\operatorname{RM}(m - r - 1, m)$。
- 由所有$(u, u + v)$组成的码距离为$\min(2d_1, d_2)$，它由两个长度减半的码构造出$\operatorname{RM}(r, m)$。
- 定义在$\mathbb{F}_q$上的总次数为$d$的非零多项式，在$\mathbb{F}_q^m$中至多有$d q^{m-1}$个零点。
- 对于$r < m$，Reed 算法通过多数投票求出每个系数，并纠正$2^{m-r-1} - 1$个错误。
- Walsh-Hadamard 变换给出到$\operatorname{RM}(1, m)$中所有字的距离。快速形式需要$m 2^m$次加法和减法。
- 在哈达玛码中，两个字母共同提供消息的一位比特，其概率至少为$1 - 2\delta$。
- Reed-Muller 码不是渐近好的，但它们能达到二元擦除信道的容量。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $x_S$, $a_S$ | 变量$x_i$的乘积，其中$i \in S$，及其系数 | @sec:rmc-opening |
| $\operatorname{RM}(r, m)$ | 阶为$r$、长度为$2^m$的 Reed-Muller 码 | @sec:rmc-definition |
| $(u, u + v)$ | 两半分别为$u$和$u + v$的字 | @sec:rmc-plotkin |
| $e_i$ | 第$i$位为1、其余为0的点 | @sec:rmc-definition |
| $Q_S(b)$ | 经过$b$的子立方体，其中$S$中的坐标自由 | @sec:rmc-majority |
| $H_m$ | 阶为$2^m$的 Sylvester 矩阵 | @sec:rmc-hadamard |
| $a \cdot x$ | $\mathbb{F}_2$中的点积$a_1 x_1 + \dots + a_m x_m$ | @sec:rmc-hadamard |
| $\widehat{F}$ | $F$的 Walsh-Hadamard 变换 | @sec:rmc-hadamard |
