---
title: 本章小结
---

- 独立变量的函数有 $\operatorname{Var} Z \le \sum \mathbb{E} \operatorname{Var}^{(i)} Z$（@thm:lsi-efron-stein）。在高斯空间中，这变为 $\operatorname{Var} f(g) \le \mathbb{E} \lvert \nabla f(g) \rvert^2$（@thm:lsi-poincare）。
- 熵 $\operatorname{Ent}(Y) = \mathbb{E}[Y \log Y] - \mathbb{E}Y \log \mathbb{E}Y$有一个对偶公式（@thm:lsi-entropy-dual），它也至多等于各坐标上的和（@thm:lsi-tensorization）。
- 相对熵控制总变差，$d_{TV}(\nu, \mu)^2 \le \frac12 D(\nu \Vert \mu)$（@thm:lsi-pinsker）。
- $\operatorname{Ent}(f(g)^2) \le 2 \, \mathbb{E}\lvert \nabla f(g) \rvert^2$（@thm:lsi-gauss），立方体上的形式为（@thm:lsi-cube）。
- 在高斯空间中，对于一个$L$-Lipschitz 函数$f$，其尾部至多为$e^{-t^2/(2L^2)}$（@thm:lsi-herbst）。当差值不超过$c_i$时，该上界为$e^{-2t^2/\sum c_i^2}$（@thm:lsi-bounded-differences）。
- 均值为$m$的自界函数，其尾部界与均值为$m$的泊松变量的尾部界相同（@thm:lsi-self-bounding）。
- 对所有 $\nu$ 成立的上界 $W_1(\nu, \mu)^2 \le 2v D(\nu \Vert \mu)$ 给出 $1$-Lipschitz 函数的尾部界 $e^{-t^2/(2v)}$（@prop:lsi-transport-concentration）。该结论对乘积和加权汉明距离也成立（@thm:lsi-marton）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{E}^{(i)}$, $\operatorname{Var}^{(i)}$, $\operatorname{Ent}^{(i)}$ | 坐标 $X_i$ 上的均值、方差和熵 | @sec:lsi-opening |
| $\varepsilon^{(i)}$ | 将 $\varepsilon$ 的第 $i$ 个符号翻转 | @sec:lsi-poincare |
| $\operatorname{Ent}(Y)$, $\operatorname{Ent}_\mu(h)$ | 熵函数 | @sec:lsi-entropy |
| $D(\nu \Vert \mu)$ | $\nu$相对于$\mu$的克劳德-莱布勒散度，或称相对熵 | @sec:lsi-relative |
| $h(u)$ | $(1 + u)\log(1 + u) - u$，其中$u \ge -1$ | @sec:lsi-self-bounding |
| $W_1$, $W_2$ | 距离及其平方的最小成本 | @sec:lsi-transport |
