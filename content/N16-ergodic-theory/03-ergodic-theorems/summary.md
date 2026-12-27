---
title: 本章小结
---

- 对于希尔伯特空间上的压缩映射$U$，$A_N f$趋于$f$在满足$Uf = f$的向量上的投影，且这一收敛关于起始时间一致。
- 和$S_N f$在$L^2$中有界，当且仅当$f = h \circ T - h$，其中$h \in L^2$。
- 对$\varepsilon > 0$，满足$\mu(A \cap T^{-n}A) > \mu(A)^2 - \varepsilon$的$n$之间的间隔有界。
- $f$在某些平均值为正的集合上的积分不为负数。所以 $\mu \{ \sup_N \lvert A_N f \rvert > \lambda \} \le \lVert f \rVert_1 / \lambda$。
- 对$f \in L^1$，平均值几乎处处收敛，且在$L^1$中收敛到$\mathbb{E}[f \mid \mathcal{I}]$。在遍历系统中，它就是$\int f \, d\mu$。
- 几乎每一个数在每一种进制下都是正常的。大数定律的一个特例就是这一点。
- 若$g_{m+n} \le g_m + g_n \circ T^m$和$g_1^+$可积，则$\frac{g_n}{n}$几乎处处收敛。因此随机矩阵的乘积具有上李雅普诺夫指数。
- 不存在对所有$f$都成立的速率，只有$f = 0$比$\frac1N$快。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $S_N f$, $A_N f$ | $f$在轨道的$N$个点上的和与平均值 | @sec:bkh-opening |
| $\mathcal{I}$ | 不变集的σ代数 | @sec:bkh-opening |
| $H^U$ | 满足$Uf = f$的向量构成的空间 | @sec:bkh-mean |
| $\lVert t \rVert_{\mathbb{Z}}$ | $t$ 到最近整数的距离 | @sec:bkh-khinchin |
| $T_b$ | 映射$x \mapsto bx \bmod 1$ | @sec:bkh-ergodic |
| $M^{(n)}(x)$ | 沿轨道$n$个矩阵的乘积 | @sec:bkh-kingman |
| $\log^+ t$ | $\max(\log t, 0)$ | @sec:bkh-kingman |
| $\lambda$ | 上李雅普诺夫指数 | @sec:bkh-kingman |
