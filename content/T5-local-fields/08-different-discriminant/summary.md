---
title: 本章小结
---

- 差$\mathfrak{D}_{L/K}$是$\mathcal{O}_L$在迹形式下的对偶的逆。它是$\Pi^d\mathcal{O}_L$，其中$d = d(L/K)$，判别式$\mathfrak{d}_{L/K}$由$\pi^{fd}$生成（@def:ldif-different，@prop:ldif-rules）。
- 在域塔$K \subseteq L \subseteq M$中，指数满足$d(M/K) = d(M/L) + e(M/L)\,d(L/K)$（@prop:ldif-rules）。
- 若$\mathcal{O}_L = \mathcal{O}_K[x]$，则$x$的最小多项式在$x$处的导数生成差（@prop:ldif-derivative）。该扩张无分歧，当且仅当$d(L/K) = 0$（@thm:ldif-unramified）。
- 对于伽罗瓦扩张，若剩余扩张可分，则$d(L/K)$等于$\lvert G_i \rvert - 1$对所有$i \geq 0$的和。这是希尔伯特公式（@thm:ldif-hilbert）。在上编号下，它变为一个积分（@cor:ldif-upper）。
- 驯扩张的指数为$e - 1$。野扩张的指数介于$e$和$e - 1 + v_L(e)$之间（@thm:ldif-exponent）。艾森斯坦多项式的系数可直接给出它（@prop:ldif-eisenstein）。
- 数域扩张的差在每个素数处的指数等于其局部扩张的指数。因此$\lvert d_E \rvert$是$E$的所有位的乘积（@thm:ldif-local-global）。
- 对于奇素数$p$，$\mathbb{Q}(\sqrt[p]m)$的判别式只取决于$m$中的素数和$m$模$p^2$的值（@thm:ldif-pure）。
- 存在有限多个次数为$n$且在给定有限素数集合外无分歧的数域（@thm:ldif-finite）。对于$\{2, 3\}$，有$7$个二次域和$9$个三次域（@ex:ldif-two-three）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{O}_L^\vee$ | $\mathcal{O}_L$在迹形式下的对偶 | @sec:ldif-different |
| $\mathfrak{D}_{L/K}$ | 扩张$L/K$的差 | @sec:ldif-different |
| $\mathfrak{d}_{L/K}$ | 域扩张的判别式 $L/K$，$\mathcal{O}_K$的一个理想 | @sec:ldif-different |
| $d(L/K)$ | 不同的指数 | @sec:ldif-different |
| $s_p$ | $p$在$d_E$中的指数 | @sec:ldif-local-global |

## 主要例子

| 扩张 | $e$ | $f$ | $d(L/K)$ |
| --- | --- | --- | --- |
| 域$\mathbb{Q}_2(\sqrt5)$在$\mathbb{Q}_2$上 | $1$ | $2$ | $0$ |
| 域$\mathbb{Q}_2(\sqrt3)$在$\mathbb{Q}_2$上 | $2$ | $1$ | $2$ |
| 域$\mathbb{Q}_2(\sqrt2)$在$\mathbb{Q}_2$上 | $2$ | $1$ | $3$ |
| 域$\mathbb{Q}_p(\zeta_p)$在$\mathbb{Q}_p$上 | $p - 1$ | $1$ | $p - 2$ |
| 域$\mathbb{Q}_2(\zeta_8)$在$\mathbb{Q}_2$上 | $4$ | $1$ | $8$ |
| 域$\mathbb{Q}_3(\zeta_9)$在$\mathbb{Q}_3$上 | $6$ | $1$ | $9$ |
| 域$\mathbb{Q}_3(\sqrt[3]2)$在$\mathbb{Q}_3$上 | $3$ | $1$ | $3$ |
| 域$\mathbb{Q}_3(\sqrt[3]3)$在$\mathbb{Q}_3$上 | $3$ | $1$ | $5$ |
