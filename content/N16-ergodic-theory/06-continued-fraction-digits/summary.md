---
title: 本章小结
---

- $x = [0; a_1, a_2, \dots]$的数字是$a_n = \lfloor 1 / G^{n-1}x \rfloor$。
- 具有给定前$n$位数字的数构成一个区间，其长度为$\frac{1}{q_n (q_n + q_{n-1})}$，且$G^n$把它映射到$(0, 1)$上，并且失真度有界。
- $G$保持高斯测度，其密度为$\frac{1}{(1 + x) \log 2}$。它是遍历的，也是混合的。
- 对几乎每个$x$：数字$k$的频率为$c_k$，数字的几何平均趋于$K_0 = 2.6854\dots$，算术平均趋于$\infty$，且$\frac1n \log q_n \to \frac{\pi^2}{12 \log 2}$。平均而言，一位小数固定$0.9703$位数字。
- 对随机$x$，$G^n x$的分布以最多$\theta^n \log 2$的误差趋于$\mu$，其中$\theta = 0.7592$。
- 当$\sum \frac{1}{b_n}$发散或收敛时，$a_n \ge b_n$对几乎每个$x$成立无穷多次，或对几乎任何$x$都不成立。
- 若$\sum \psi(q) = \infty$且$q \psi(q)$不增加，则$\lvert x - \frac pq \rvert < \frac{\psi(q)}{q}$对几乎每个$x$有无穷多个解；若级数收敛，则只有有限多个解。
- 二次无理数和$e$是例外。数字有界的数称为坏逼近数，它们构成一个零集。

## 记号

| 记号 | 含义 | 章节 |
| --- | --- | --- |
| $G$ | 连分数的高斯映射 | @sec:gkm-opening |
| $a_n$ | $x$的连分数的第$n$位数字 | @sec:gkm-opening |
| $X$ | $(0, 1)$中的无理数集合 | @sec:gkm-opening |
| $p_n/q_n$ | $x$的第$n$个渐进分数，分子为$p_n$，分母为$q_n$ | @sec:gkm-convergents |
| $I(w)$，$I_n(x)$ | 前几位数字为$w$的数构成的区间，以及秩为$n$、包含$x$的区间 | @sec:gkm-convergents |
| $\psi_w$ | $G^n$在词$w$上的逆分支 | @sec:gkm-convergents |
| $\mu$ | 高斯测度 | @sec:gkm-gauss-measure |
| $\widehat{T}$ | 当$T = G$时，高斯映射在正方形上的自然扩张$\widehat{G}$，带测度$\widehat\mu$ | @sec:gkm-gauss-measure |
| $c_k$ | 首位数字为$k$的点的集合的高斯测度 | @sec:gkm-statistics |
| $K_0$ | 欣钦常数 | @sec:gkm-statistics |
| $d_n$ | 当$d_n(x)$时，连分数的$n$位小数能固定的小数$x$的个数 | @sec:gkm-statistics |
| $P$ | 关于$\mu$的密度的转移算子 | @sec:gkm-kuzmin |
| $\theta$ | $2 \zeta(3) - \zeta(2) = 0.7592$ | @sec:gkm-kuzmin |
