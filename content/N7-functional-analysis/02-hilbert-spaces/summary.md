---
title: 本章小结
---

- $\mathbb{K}^n$、$\ell^2$、$L^2(\mu)$和$H_0^1$是希尔伯特空间。在$H_0^1$、$|f(a)| \le \sqrt{a (1 - a)} \, \lVert f \rVert$（@prop:hilb-h01）。
- 一个范数来自内积，当且仅当它满足平行四边形法则（@thm:hilb-jordan-von-neumann）。当 $p \ne 2$ 时，$\ell^p$ 的范数、 $c_0$ 的范数和 $C[0, 1]$ 的范数都不满足该法则（@ex:hilb-law-fails）。
- 每个闭子空间 $M$ 都给出 $H = M \oplus M^\perp$，且 $P_M x$ 是 $M$ 中离 $x$ 最近的点（@thm:hilb-decomposition）。对每个子空间，$(M^\perp)^\perp = \overline M$（@prop:hilb-perp-perp）。在有限系统中，投影解正规方程（@alg:hilb-best）。
- 由 Riesz-Fréchet 定理，每个有界线性泛函都恰好对唯一的 $y$ 形如 $f(x) = \langle y, x \rangle$，并且 $\lVert f \rVert = \lVert y \rVert$（@thm:hilb-riesz-frechet）。在 $H_0^1$ 上，在 $a$ 处的点值以帐篷函数 $G_a$ 为表示向量（@ex:hilb-green）。
- 一个完备正交系给出 $x = \sum \langle e_i, x \rangle e_i$ 和帕塞瓦尔恒等式（@thm:hilb-parseval）。每个希尔伯特空间都有一个完备正交系（@prop:hilb-zorn），而可分的希尔伯特空间就是 $\mathbb{K}^n$ 或 $\ell^2$ 的一个副本（@thm:hilb-separable）。
- 勒让德多项式、函数 $e^{i n x}$ 和哈尔函数都构成完备系（@prop:hilb-legendre，@thm:hilb-trig-complete，@prop:hilb-haar-complete）。对 $x$ 用帕塞瓦尔恒等式，得到 $\sum 1/n^2 = \pi^2/6$（@prop:hilb-basel）。
- 由 Lax-Milgram 定理，带 $u(0) = u(1) = 0$ 的方程 $-u'' + u = f$ 在 $H_0^1$ 中恰有一个弱解（@thm:hilb-lax-milgram）。Galerkin 误差至多是 $C / \alpha$ 倍的最佳误差（@prop:hilb-galerkin）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $H_0^1$ | 在 $[0, 1]$ 上绝对连续、满足 $f' \in L^2$ 和 $f(0) = f(1) = 0$ 的函数 $f$ 构成的空间，内积由导数定义 | @sec:hilb-examples |
| $M^\perp$ | 子空间$M$的正交补，是与$M$中每一个向量都正交的向量集合 | @sec:hilb-projection |
| $P_M$ | 到闭子空间 $M$ 上的正交投影，把 $x$ 映到它在 $M$ 中的最近点 | @sec:hilb-projection |
| $P_n$ | $n$ 次勒让德多项式，满足 $P_n(1) = 1$ | @sec:hilb-orthonormal |
| $\psi_{j,k}$ | 第 $j$ 层、位置 $k$ 的哈尔函数，在 $[k 2^{-j}, (k + 1) 2^{-j})$ 的两半上分别等于 $2^{j/2}$ 和 $-2^{j/2}$ | @sec:hilb-fourier |
