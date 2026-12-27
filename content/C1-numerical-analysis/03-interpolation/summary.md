---
title: 本章小结
---

- 对于互不相同的节点，$\mathcal{P}_n$中恰有一个插值多项式；范德蒙德行列式为$\prod_{i < j} (x_j - x_i)$（@def:itp-vandermonde，@prop:itp-vandermonde-det），但单项式基的条件数很差（@fig:itp-vandermonde）。
- 重心公式用$O(n)$次运算，由权重$w_j = 1/\ell'(x_j)$（@def:itp-node-polynomial，@prop:itp-barycentric）求出插值多项式。等距节点权重为$(-1)^{j} \binom{n}{j}$，切比雪夫节点权重为$(-1)^{j} \delta_j$（@prop:itp-weights-equispaced，@prop:itp-weights-chebyshev）。
- 差分是对称的，并满足一个递推关系（@prop:itp-divided-symmetric）；它们给出牛顿形式（@prop:itp-newton），以及$f[x_0, \dots, x_n] = f^{(n)}(\xi)/n!$（@thm:itp-divided-mean）。
- 误差为$f^{(n + 1)}(\xi) \ell(x)/(n + 1)!$（@thm:itp-error）。对等距节点，$\lvert \ell \rvert$在两端比在中间大约大$2^{n}$倍。
- 插值结果与最佳逼近之间的差距在因子 $1 + \Lambda_n$ 内（@thm:itp-lebesgue）。$\Lambda_n$ 对等间距点而言增长速度类似于 $2^{n}$，这解释了Runge现象，而对于切比雪夫点则类似于 $\log n$（@prop:itp-chebyshev-log）。
- 由函数值和斜率作埃尔米特插值，在$\mathcal{P}_{2n + 1}$中有唯一解，误差为$f^{(2n + 2)}(\xi) \ell(x)^2/(2n + 2)!$（@thm:itp-hermite）。
- 自然三次样条来自一个对角占优的三对角方程组（@prop:itp-spline-system），在插值函数中使$\int s''^2$最小（@thm:itp-holladay）；固定端点样条的误差为$\frac{5}{384} h^4 \lVert f^{(4)} \rVert_\infty$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\ell(x)$ | 插值点的节点多项式 $(x - x_0)(x - x_1) \cdots (x - x_n)$ | @sec:itp-barycentric |
| $f[x_0, \dots, x_k]$ | 函数$f$在节点$x_0, \dots, x_k$处的差商 | @sec:itp-newton |
| $\Lambda_n$ | $n + 1$个插值点的勒贝格常数 | @sec:itp-runge |
