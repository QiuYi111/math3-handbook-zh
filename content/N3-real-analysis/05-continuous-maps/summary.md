---
title: 本章小结
---

- 在度量空间之间，映射 $f \colon X \to Y$ 在 $x$ 处连续，当且仅当对于每个 $\varepsilon > 0$，存在某个 $\delta > 0$，使得每当 $d(x', x) < \delta$（@def:mcont-continuous）成立时，就有 $d(f(x'), f(x)) < \varepsilon$。这等价于 $f$ 将收敛于 $x$ 的每个序列映为收敛于 $f(x)$（@prop:mcont-sequential）的序列，且连续映射的复合仍是连续的（@prop:mcont-composition）。点到点的距离、坐标以及在某点的取值函数 $C[a, b]$ 与 $d_\infty$ 的评价都是连续的。但 $d_1$（@ex:mcont-evaluation）的评价不连续。
- 一个映射连续当且仅当每个开集的原像都是开集，当且仅当每个闭集的原像都是闭集（@thm:mcont-open-preimage）。因此，连续函数的等值线是闭集，连续性仅依赖于开集（@cor:mcont-equivalent-metrics）。
- 同胚是一种连续双射，且其逆映射也是连续的（@def:mcont-homeomorphism）。区间$(-1, 1)$与$\mathbb{R}$同胚（@ex:mcont-line-homeomorphism），从$[0, 2\pi)$到圆的映射$t \mapsto (\cos t, \sin t)$是一个连续双射，但其逆映射不连续（@ex:mcont-circle-bijection）。同胚保持收敛性、开集、闭集和稠密集、孤立点、可分性以及紧致性（@prop:mcont-topological），但不一定保持完备性或有界性。
- 一个连续映射将紧集映为紧集（@thm:mcont-compact-image）。因此，非空紧空间上的连续实值函数必有最大值和最小值（@thm:mcont-extreme-value），且非空紧集对每个点都有最近点（@cor:mcont-nearest-point）。从紧空间到度量空间的连续双射是同胚（@thm:mcont-compact-bijection）。
- 当一个映射对每个$\varepsilon$（@def:mcont-uniformly-continuous）都仅需一个$\delta$来覆盖所有点时，该映射是均匀连续的；每个紧空间上的连续映射都具有这一性质（@thm:mcont-heine-cantor）。利普希茨映射（@def:mcont-lipschitz）和霍尔德连续映射（@def:mcont-holder）都是均匀连续的，且$x^\alpha$在$[0, \infty)$上以指数$\alpha$为霍尔德连续（@ex:mcont-powers）。
- 模连续性 $\omega_f(\delta)$ 是 $f$ 在长度至多为 $\delta$ 的区间内的最大变化（@def:mcont-modulus）。当且仅当 $\omega_f(\delta) \to 0$ 时，该映射是均匀连续的；当且仅当 $\omega_f(\delta) \le C\delta^\alpha$（@prop:mcont-modulus）时，它是霍尔德连续的。对于 $\sqrt{x}$ 在 $[0, 1]$ 上，其模为 $\sqrt{\delta}$（@ex:mcont-sqrt-modulus）。滑动窗口 @alg:mcont-modulus 可以在线性时间内计算采样数据的模。
- 对于不相交的非空闭集 $A$ 和 $B$，函数 $d(x, A)/(d(x, A) + d(x, B))$ 是连续的，在 $A$ 上恰好等于 $0$，在 $B$ 上恰好等于 $1$（@prop:mcont-urysohn）。因此，每一个闭集都是某个连续函数的零点集，且不相交的闭集位于不相交的开集中（@cor:mcont-closed-sets）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\omega_f(\delta)$ | $f$的连续性模，即$d(f(x), f(y))$在$d(x, y) \le \delta$上的上确界 | @sec:mcont-uniform |
