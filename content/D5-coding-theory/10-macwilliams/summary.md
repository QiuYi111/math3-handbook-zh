---
title: 本章小结
---

- 权重枚举式$W_C(x, y) = \sum_i A_i x^{n-i} y^i$记录每个权值的码字个数。二元线性码漏检错误的概率为$W_C(1 - p, p) - (1 - p)^n$。
- 对线性码求和$\chi(u \cdot v)$：若$v \in C^{\perp}$，和为$|C|$；否则为0。
- 麦克威廉斯恒等式：$W_{C^{\perp}}(x, y) = |C|^{-1} W_C(x + (q - 1)y, x - y)$。写成系数形式就是$A'_k = |C|^{-1} \sum_i A_i K_k(i)$，其中用到克劳特丘克多项式。
- MDS 码的权值只取决于$n$、$k$和$q$。任何线性码的前$r$个幂矩只取决于$|C|$和$A'_1, \dots, A'_r$。
- 若二元自对偶码的各个权值都能被4整除，则$8 \mid n$且$d \le 4\lfloor n/24 \rfloor + 4$。
- 线性规划界：若$\beta = 1 + \sum_{k \ge 1} \beta_k K_k$，其中对$d \le i \le n$有$\beta_k \ge 0$和$\beta(i) \le 0$，则$A_q(n, d) \le \beta(0)$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $A_i$, $A'_i$ | $C$和$C^{\perp}$中权为$i$的词数 | @sec:macw-opening |
| $W_C(x, y)$ | $C$的权重枚举式 | @sec:macw-opening |
| $P_{\mathrm{ud}}(C, p)$ | 未检测到错误的概率 | @sec:macw-opening |
| $\chi_a$ | $x \mapsto \omega^{\operatorname{Tr}(ax)}$：$\mathbb{F}_q$ 的加法特征 | @sec:macw-characters |
| $K_k(X)$ | 度为$k$的克劳特丘克多项式 | @sec:macw-krawtchouk |
| $L_t$ | 和式$K_0 + \dots + K_t$ | @sec:macw-krawtchouk |
| $\varphi$, $\xi$ | 格利森定理中的两个多项式 | @sec:macw-gleason |
