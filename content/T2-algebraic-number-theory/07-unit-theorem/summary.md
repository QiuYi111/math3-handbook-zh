---
title: 本章小结
---

- 映射$\operatorname{Log}_K$将$\alpha$送至其绝对值的对数，在复嵌入（@def:unth-log）处带有因子$2$。单位映射到超平面$H$，其中坐标之和为$0$。
- 单位上的核是 $\mu_K$，像 $\Lambda_K$ 是离散的（@prop:unth-discrete）。对数有界意味着共轭有界。
- 闵可夫斯基关于细长盒子的定理给出无穷多个范数有界的整数。其中两个生成同一个理想，它们的商是一个单位，在一个嵌入下很大，在其他嵌入下很小（@lem:unth-one-large）。
- 所以单位是 $\mu_K \times \mathbb{Z}^r$，其中 $r = r_1 + r_2 - 1$（@thm:unth-dirichlet）。每个单位都能唯一地写成 $\zeta\varepsilon_1^{k_1}\cdots\varepsilon_r^{k_r}$（@cor:unth-fundamental）。
- 调节子是去掉一列后基本单位对数的行列式（@def:unth-regulator）。两个这样的行列式之比是一个指数（@eq:unth-index）。
- 在具有$d_K < 0$的立方域中，每一个单位$u > 1$满足$\lvert d_K\rvert < 4u^3 + 24$（@lem:unth-artin）。这证明了小单位是基本的，并且使搜索变得完整（@alg:unth-cubic）。
- 在CM域中，单位根和实子域的单位在单位群中的指数为$1$或$2$（@prop:unth-cm）。
- $S$-单位的秩为 $r + \lvert S\rvert$，因为类群有限（@thm:unth-s-units）。方程 $x + y = 1$ 在 $\mathbb{Q}$ 中，当 $S = \{2\}$ 时有 $3$ 个解，当 $S = \{2, 3\}$ 时有 $21$ 个解（@prop:unth-two-three），而且总是有限个（@thm:unth-s-unit-equation，已陈述）。
- $\operatorname{N}(\alpha) = m$ 的解是有限多个类 $\alpha E_1$，对应范数为 $1$ 的单位（@prop:unth-norm-equation）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Log}_K$ | $K^{\times}$的对数嵌入 | @sec:unth-log |
| $H$ | 坐标和为 $0$ 的向量的超平面 | @sec:unth-log |
| $\Lambda_K$ | 单位格点 $\operatorname{Log}_K(\mathcal{O}_K^{\times})$ | @sec:unth-log |
| $R_K$ | $K$的调节器 | @sec:unth-regulator |
| $A_K$ | 三次单位的下界 | @sec:unth-finding |
| $K^+$ | CM域的实子域 | @sec:unth-cm |
| $\mathcal{O}_{K,S}^{\times}$ | $S$-单位群 | @sec:unth-s-units |
| $E_1$ | 范数为 $1$ 的单位 | @sec:unth-norm-equations |
