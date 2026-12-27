---
title: 本章小结
---

- 缩放只对同时满足 $p < n$ 且 $\frac1q = \frac1p - \frac1n$ 的 $\mathbb{R}^n$ 给出 $\lVert u \rVert_{L^q} \le C \lVert \nabla u \rVert_{L^p}$（@prop:esm-scaling）。这个数 $q$ 是 Sobolev 指数 $p^* = \frac{np}{n-p}$。在空间 $2^* = 6$ 中。
- 影子很小的物体体积也小：$|E|^{n-1} \le \prod_i |E_i|$（@lem:esm-loomis-whitney）。
- 对于 $1 \le p < n$，$L^p$ 中的梯度控制 $u$ 在 $L^{p^*}(\mathbb{R}^n)$ 中的大小（@thm:esm-sobolev）。情形 $p = 1$ 使用沿直线的积分，情形 $p > 1$ 则把前者用于 $|u|$ 的幂。
- 一个函数减去它在凸集上的平均值后，至多是 $|\nabla u|$（@lem:esm-riesz-potential）的 Riesz 势的常数倍。对于 $p > n$，这给出指数为 $1 - \frac np$（@thm:esm-morrey）的 Hölder 连续性。
- 在 Lipschitz 区域上，$k - \frac np$ 的大小决定了不同的结论：当它小于 $0$ 时，对满足 $\frac1q \ge \frac1p - \frac kn$ 的 · 得到 $L^q$；当它等于 $0$ 时，对每个有限的 $q$；当它大于 $0$ 时，得到空间 $C^{m,\gamma}(\bar U)$（@thm:esm-embedding）。
- 到 $L^q(U)$ 的嵌入在 $q < p^*$ 时是紧的（@thm:esm-rellich-kondrachov）。集中、平移到无穷远和振荡是失去紧性的方式（@ex:esm-lost）。
- 在连通的 Lipschitz 区域上 $\lVert u - u_U \rVert_{L^p} \le C \lVert \nabla u \rVert_{L^p}$（@thm:esm-poincare-wirtinger）。在球上，常数是 $C r$（@cor:esm-sobolev-poincare）。狭窄的走廊会使它变大（@ex:esm-dumbbell）。在一个大集合上等于 $0$ 的函数不需要平均值（@prop:esm-zero-set）。
- 对于$p = n$，函数$\exp(c |u|^{n/(n-1)})$是可积的（@thm:esm-trudinger）。
- $n = 3$与$p = 2$的最佳常数是$0.42726$，对应的极值函数为$(1 + |x|^2)^{-1/2}$（@ex:esm-extremal）。对于$p = 1$，Sobolev不等式是一个等周不等式（@prop:esm-isoperimetric）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $p^*$ | Sobolev 指数 $np/(n - p)$ 为 $p < n$ | @sec:esm-opening |
| $K_{n,p}$ | 本章Sobolev不等式中的常数 | @sec:esm-sobolev |
| $I_1 f$ | 一阶 Riesz 势作用于 $f$ | @sec:esm-morrey |
| $[u]_\gamma$ | $u$ 的 Hölder 半范数，指数为 $\gamma$ | @sec:esm-morrey |
| $C^{m,\gamma}(\bar U)$ | 具有 $m$ 阶导数的函数，其中 $m$ 阶导数 Hölder 连续 | @sec:esm-morrey |
| $u_E$ | $u$在集合$E$上的平均值 | @sec:esm-morrey |
| $S_n$ | $p = 2$ 时 Sobolev 不等式中的最佳常数 | @sec:esm-best-constant |
