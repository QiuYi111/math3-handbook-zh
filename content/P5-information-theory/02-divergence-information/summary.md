---
title: 本章小结
---

- 散度 $D(p \,\Vert\, q)$是当 $p$为真时信念 $q$的成本（@def:mutu-divergence）。它永不为负，且仅在 $p = q$时为 $0$（@thm:mutu-nonnegative）。
- 对数求和不等式（@lem:mutu-log-sum）给出凸性（@thm:mutu-jointly-convex）和数据处理（@thm:mutu-divergence-processing）。
- $I(X; Y)$是联合分布律相对于边缘分布律乘积的散度，并且$I(X; Y) = H(X) - H(X \mid Y)$（@prop:mutu-forms）。它有链式法则（@thm:mutu-chain-rule），而且一个条件可以把它升高或降低（@pit:mutu-condition）。
- 如果 $X \to Y \to Z$，则 $I(X; Z) \le I(X; Y)$（@thm:mutu-data-processing）。
- 经过二元对称噪声后，信息至多只剩下$(1 - 2p)^2$的部分，对于一位是@thm:mutu-contraction，对于独立的多位是@thm:mutu-contraction-many。
- Pinsker 不等式是 $D(p \,\Vert\, q) \ge \frac2{\ln 2} d_{TV}(p, q)^2$（@thm:mutu-pinsker）。
- 在$n$样本和$p$下的固定误差条件下，$q$下的最小误差的指数为$D(p \,\Vert\, q)$（@thm:mutu-stein）。
- 在给定均值时，最大熵定律的形式为$2^{\sum \lambda_j f_j}/Z$（@thm:mutu-max-entropy）。在闭凸集内存在唯一的最近定律，且满足@eq:mutu-pythagoras。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $D(p \,\Vert\, q)$ | $p$相对于$q$的散度，取值范围为$[0, \infty]$ | @sec:mutu-divergence |
| $d(a \,\Vert\, b)$ | 两个硬币之间的散度，两枚硬币的概率分别为$a$和$b$ | @sec:mutu-divergence |
| $I(X; Y)$, $I(X; Y \mid Z)$ | 互信息，以及在条件$Z$下的平均互信息 | @sec:mutu-information |
| $I(p, W)$ | 信道$W$的输入与输出之间的互信息 | @sec:mutu-convexity |
| $X \to Y \to Z$ | 一个马尔可夫三元组 | @sec:mutu-data-processing |
| $\eta$ | 噪声$p$对应的数$(1 - 2p)^2$ | @sec:mutu-contraction |
| $\beta_n(\varepsilon)$ | 在$q$下的最小误差，条件是$p$下的误差不超过$\varepsilon$ | @sec:mutu-testing |
| $\ell(x^n)$ | $p^n(x^n)/q^n(x^n)$的对数 | @sec:mutu-testing |
| $p^*$ | 最大熵定律，或最接近$q$的定律 | @sec:mutu-max-entropy |
