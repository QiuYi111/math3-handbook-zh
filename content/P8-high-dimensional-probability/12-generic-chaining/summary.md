---
title: 本章小结
---

- $\gamma_2(T, d)$是在$t$上对$\sum_n 2^{n/2} d(t, T_n)$取下确界的上确界；下确界取遍满足$\lvert T_0 \rvert = 1$和$\lvert T_n \rvert \le 2^{2^n}$的递增集合（@def:gnc-gamma）。
- 增量是亚高斯的中心化过程满足$\mathbb{E} \sup_t X_t \le 3.5 K \gamma_2(T, d)$（@thm:gnc-upper）。除一个概率至多为$2e^{-u^2}$的例外事件外，所有差值都不超过$9K(\gamma_2(T, d) + u \Delta(T))$（@cor:gnc-tail）。
- $\gamma_2(T, d)$至多为熵积分（@prop:gnc-dudley）的$9$倍。$e_k/\sqrt{1 + \log k}$这一情形中它虽然有界，但积分无界（@ex:gnc-first-points）。
- 在半径为$a/r$的球中，若$N$个集合的中心两两距离至少为$a$，则它们使对其中一个集合取下确界所得的上确界增加$ca\sqrt{\log N}$（@prop:gnc-growth）。由这一增长条件，贪心切割给出可容许的划分序列（@thm:gnc-partition）。
- 对中心化高斯过程，$\mathbb{E} \sup_t X_t$与$\gamma_2(T, d)$相等到泛常数倍（@thm:gnc-majorizing）。
- 设中心化过程的增量的$\psi_2$范数至多为某高斯过程增量的$L^2$范数的$K$倍。则其均值上确界至多为该高斯过程的均值上确界的$CK$倍（@thm:gnc-comparison）。
- 对于独立同方差行且满足$\lVert \langle A_i, x \rangle \rVert_{\psi_2} \le K \lvert x \rvert$的情况，$\sup_{x \in T} \big\lvert \lvert Ax \rvert - \sqrt m \lvert x \rvert \big\rvert$的均值至多为$CK^2 \, \mathbb{E} \sup_{x \in T} \lvert \langle g, x \rangle \rvert$（@thm:gnc-deviation）。样本协方差与有效秩的界限可由此推得（@thm:gnc-effective-rank）。
- 椭球体以三个半轴的平方和的平方根作为$\gamma_2$的量级（@prop:gnc-ellipsoid）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $T_n$ | 可行序列中的水平$n$的集合 | @sec:gnc-gamma |
| $\gamma_2(T, d)$ | $\gamma_2$函数 | @sec:gnc-gamma |
| $\Delta(A)$ | 集合 $A$ 的直径 | @sec:gnc-gamma |
| $A_n(t)$ | 分割的组成部分 $\mathcal{A}_n$ 中承载着 $t$ | @sec:gnc-gamma |
| $F(H)$ | 平均上确界 over $H$，或具有增长条件的函数泛函 | @sec:gnc-growth |
| $w(T)$, $r(T)$ | 高斯宽度和$T$中的最大长度 | @sec:gnc-comparison |
| $R_x$ | 偏差 $\lvert Ax \rvert - \sqrt m \lvert x \rvert$ | @sec:gnc-deviation |
| $r(\Sigma)$ | 有效秩，$\operatorname{tr} \Sigma / \lVert \Sigma \rVert$ | @sec:gnc-deviation |
| $b(T)$ | 伯努利过程在 $T$ 上的均值上确界 | @sec:gnc-measures |
