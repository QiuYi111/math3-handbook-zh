---
title: 本章小结
---

- 集合的所有两两交集都相同，就称它们构成一个太阳花。数$f_r(w)$是不含具有$r$个花瓣的太阳花的$w$-均匀族的最大规模（@def:sunf-extremal-number）。它至多为$w! \, (r-1)^w$（@thm:kkc-erdos-rado），至少为$(r-1)^w$，并且等于$f_3(2) = 6$（@ex:sunf-pairs）。
- 均匀族的乘积中不会出现新的太阳花，因此 $f_r(w_1 + w_2) \ge f_r(w_1) \, f_r(w_2)$（@prop:sunf-product）。如果一个族中的任意两个成员都有交集，则 $r - 1$ 个不相交的该族副本中也不会出现新的太阳花（@prop:sunf-copies）。
- 一个有超过$\kappa^w$个成员的族，其链接是$\frac 1\kappa$-分散的（@lem:sunf-spread-link）。
- 超过$(32 r (\lfloor \log_2 w \rfloor + 1))^w$个不同的$w$-集一定含有一个有$r$个花瓣的太阳花，对所有$w \ge 1$和$r \ge 2$（@thm:sunf-log-bound）。当$r = 3$时，这一结果恰好当$w \ge 1431$时优于 Erdős 和 Rado 的界（@prop:sunf-crossing）。
- delta系统方法用向日葵的核来代替有许多花瓣的向日葵。对$n \ge n_0(k, t)$，$[n]$中$k$-集的$t$-交族至多有$\binom{n-t}{k-t}$个成员，且只有星形达到这个数（@thm:sunf-t-intersecting）。
- 如果对所有$w$都有界$C^w$，那么对$[n]$的子集族就有界$4 \cdot 2^{(1-c)n}$（@prop:sunf-cube）。在没有猜想的情况下，指数是$n - \frac{n}{192 r (\lfloor \log_2 n \rfloor + 1)}$（@cor:sunf-cube-log）。
- 熵最多等于值的个数的对数，满足链式法则，并且随着信息量增加，其平均值不会增大（@prop:sunf-entropy-rules）。因此，点的频率限制了族的大小（@prop:sunf-entropy-count）。
- 对于$0 \le x \le 1$我们有$h(x^2) \ge \varphi x \, h(x)$（@lem:sunf-entropy-inequality），两个变量的情形如下（@lem:sunf-two-variables）。
- 在每一整除格有限的并集闭族中，若它含有非空成员，则总有一个点属于至少$\frac{3 - \sqrt 5}{2} = 0.38196\ldots$的成员（@thm:sunf-gilmer）。Frankl 的猜想断言$\frac 12$，该猜想尚未解决（@rem:sunf-frankl）。
- 一个简短的贪心程序能在每个大小超过 Erdős–Rado 界的族中找到一朵太阳花（@alg:sunf-find，@prop:sunf-find）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f_r(w)$ | 不含具有$r$个花瓣的太阳花的$w$-集族的最大规模 | @sec:sunf-opening |
| $\mathcal{F} * \mathcal{G}$ | 乘积：所有形如$A \cup B$的并集，其中$A \in \mathcal{F}$且$B \in \mathcal{G}$ | @sec:sunf-lower |
| $\mathcal{F}_S$ | 集合$\mathcal{F}$在$S$中的链接 | @sec:sunf-spread |
| $\kappa$ | 界$\kappa^w$的底；链接是$\frac 1\kappa$-分散的 | @sec:sunf-spread |
| $a_r(w)$ | Erdős 与 Rado 所得界限的 $w$-次根 | @sec:sunf-history |
| $b_r(w)$ | 带有对数的界的$w$次方根 | @sec:sunf-history |
| $n_0(k, t)$ | 从该数起，星形就是最大的底集大小 | @sec:sunf-delta-systems |
| $H(X)$ | 随机变量$X$的熵，以2为底 | @sec:sunf-entropy |
| $H(X \mid Y)$ | 给定$Y$时$X$的条件熵 | @sec:sunf-entropy |
| $h(x)$ | 两个取值变量的熵，及其概率$x$和$1 - x$ | @sec:sunf-entropy |
| $\varphi$ | 黄金比例 $\frac{1 + \sqrt 5}{2}$ | @sec:sunf-union-closed |
| $\lambda$ | 数字 $\frac 1\varphi = \varphi - 1$ | @sec:sunf-union-closed |
| $\psi$ | 数字 $\frac{3 - \sqrt 5}{2} = 2 - \varphi$ | @sec:sunf-union-closed |
