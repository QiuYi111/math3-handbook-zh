---
title: 本章小结
---

- 熵$H(X) = \sum p(x) \log(1/p(x))$是平均惊讶程度，单位为比特。它仅取决于概率（@def:entr-entropy）。
- 吉布斯不等式：$\sum p \log(1/p) \le \sum p \log(1/q)$，其中$q \ge 0$的总和至多为 1；当左侧有限时，等号仅在$q = p$时成立（@lem:entr-gibbs）。
- 在有限字母表上，$0 \le H(X) \le \log |\mathcal{X}|$。这些界对确定的分布和均匀分布成立（@thm:entr-bounds）。在可数无限字母表上，$H$可以是$\infty$。
- 链式法则：$H(X, Y) = H(X) + H(Y \mid X)$，对$n$个变量也成立，并且在有附加条件时也成立（@thm:entr-chain-rule）。
- $H(X \mid Y) \le H(X)$，等号成立当且仅当变量相互独立（@thm:entr-conditioning）。即使只有一个$Y$的值，也能增加熵。
- $H(X_1, \ldots, X_n) \le \sum H(X_i)$（@cor:entr-subadditivity），以及 $H(f(X)) \le H(X)$（@prop:entr-functions）。
- 名字、连续性、更多选择以及分组法则将公式确定到一个因子 $c > 0$（@thm:entr-uniqueness）。
- 混合分布的熵至少是各熵的平均值（@thm:entr-concave），至多再多$h(\lambda)$（@prop:entr-mixing）。
- 若$H(p)$有限，则产生服从$p$的字母所需公平抛掷次数的最小平均值落在$[H(p), H(p) + 2)$中（@thm:entr-coins）。

## （不改）

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{X}$ | 一个字母表，一个非空有限字母集合 | @sec:entr-variables |
| $p(x)$, $p(y \mid x)$ | $X$的定律，以及在$X = x$条件下$Y$的条件定律 | @sec:entr-variables |
| $x^n$, $x_i^j$ | $x_1 \ldots x_n$这个词，从第$i$位到第$j$位的部分 | @sec:entr-variables |
| $H(X)$, $H(p)$ | 变量或规律的熵，单位为比特 | @sec:entr-entropy |
| $h(p)$ | 一个数$p$在$[0, 1]$中的二进制熵函数 | @sec:entr-entropy |
| $H(X, Y)$ | 联合熵 | @sec:entr-chain-rule |
| $H(Y \mid X)$ | $Y$在$X$给定条件下的条件熵 | @sec:entr-chain-rule |
