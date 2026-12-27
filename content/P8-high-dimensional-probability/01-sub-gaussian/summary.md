---
title: 本章小结
---

- 子高斯范数$\lVert X \rVert_{\psi_2}$是满足$\mathbb{E}\exp(X^2/s^2) \le 2$（@def:sgv-psi2）的最小$s$。它等价于尾部界$2e^{-t^2/K^2}$、矩条件$\lVert X \rVert_{L^p} \le K\sqrt{p}$，并且在均值为 0 时还等价于$\mathbb{E}[e^{\lambda X}] \le e^{K^2\lambda^2}$（@thm:sgv-equivalence）。
- 对于标准高斯变量，它为$\sqrt{8/3}$；若$|X| \le M$，则它至多为$M/\sqrt{\log 2}$。中心化至多付出 2 倍的代价（@prop:sgv-norm）。
- 对于均值为 0 的独立项，范数平方之和不超过各范数平方和的$\frac{16}{3}$倍（@prop:sgv-sum）。和的尾部至多为$2\exp(-t^2/(4\sum_i K_i^2))$（@thm:sgv-hoeffding），并且和的所有$L^p$范数都与$|a|$同阶（@thm:sgv-khinchin）。
- 亚指数范数对应尾部$e^{-t/K}$（@def:sgv-psi1），也对应亚高斯变量的平方和乘积（@lem:sgv-product）。此时界$e^{K^2\lambda^2}$仅对$|\lambda| \le \frac{1}{K}$成立（@prop:sgv-psi1）。
- 伯恩斯坦不等式有两个区间：$e^{-t^2/(4V)}$在$t = 2V/M$以内成立，$e^{-t/(2M)}$在超出时成立（@thm:sgv-bernstein）。对于有界项，它使用方差（@thm:sgv-bernstein-bounded）。
- Bennett 不等式（@thm:sgv-bennett）对泊松分布给出了正确的指数（@prop:sgv-poisson）。若平均度远大于$\log n$，则$G(n, p)$的度数几乎相等（@prop:sgv-degrees）。
- 最大值的期望不超过$N$，在无独立性条件下为$\sigma\sqrt{2\log N}$（@prop:sgv-maximum），在Orlicz范数下不超过$K\,\psi^{-1}(N)$（@prop:sgv-orlicz-maximum）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lVert X \rVert_{\psi_2}$ | $X$的子高斯范数 | @sec:sgv-psi2 |
| $C$, $c$ | 一个大常数和一个小常数 | @sec:sgv-psi2 |
| $\varepsilon$ | 有下标，独立的随机符号 | @sec:sgv-examples |
| $g$ | 一个标准高斯变量 | @sec:sgv-examples |
| $\lVert X \rVert_{\psi_1}$ | $X$的亚指数范数 | @sec:sgv-psi1 |
| $G(n, p)$ | 具有边概率 $p$ 的 $n$ 个顶点的随机图 | @sec:sgv-bennett |
| $\lVert X \rVert_\psi$ | $X$ 的函数 $\psi$ 的 Orlicz 范数 | @sec:sgv-maxima |
