---
title: 本章小结
---

- 勒施茨数 $L(f) = \sum_k (-1)^k \operatorname{tr} f_*$ 是有理同调上 $f_*$ 的迹的交错和。它是整数，并且是伦型不变量，$L(\mathrm{id}) = \chi$，而 $S^n$ 上的映射满足 $L(f) = 1 + (-1)^n \deg f$（@def:lef-number，@prop:lef-homotopy-invariance，@eq:lef-sphere）。
- 由霍普夫迹公式，胞腔链映射的迹与同调上的迹给出相同的交错和。因此 $L(f)$ 可以从胞腔计算（@thm:lef-hopf-trace，@alg:lef-number）。
- $g$ 到 $f$ 的一个单纯逼近满足：对每个顶点 $v$，$f(\operatorname{St} v) \subseteq \operatorname{St} g(v)$。它与 $f$ 同伦且与它接近，并且在对定义域做足够多次重心细分后存在（@def:lef-simplicial-approximation，@lem:lef-approximation-close，@thm:lef-simplicial-approximation）。
- 若 $X$ 是有限单纯复形的收缩核，且 $L(f) \neq 0$，则 $f$ 有不动点。可缩空间以及空间 $\mathbb{R}P^{2n}$ 和 $\mathbb{C}P^{2n}$ 都具有不动点性质，并且 $S^n$ 上满足 $\deg f \neq (-1)^{n+1}$ 的映射有不动点（@thm:lef-lefschetz，@prop:lef-brouwer，@prop:lef-even-projective，@prop:lef-sphere-degree）。
- 环面$T^n$上的线性映射$f_A$的 Lefschetz 数是$L(f_A) = \det(I - A)$；当$0$不成立时，它恰有$|\det(I - A)|$个不动点。猫映射有一个不动点，而$f_{A^2}$有五个（@thm:lef-torus，@prop:lef-cat-map，@alg:lef-torus）。
- 若一个空间具有 $\chi \neq 0$，则该空间上与恒等映射同伦的映射有不动点，且该空间上的每个流动都有驻点。有限群的自由作用在 $g \neq 1$ 时满足 $L(g) = 0$，所以只有阶至多为 $2$ 的群能自由作用于 $S^{2n}$（@thm:lef-euler，@cor:lef-flow，@prop:lef-free-action）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $L(f)$ | 映射 $f \colon X \to X$ 的勒施茨数 | @sec:lef-number |
| $\operatorname{St}$ | 顶点 $v$ 的开星 $\operatorname{St} v$ | @sec:lef-simplicial-approximation |
| $N(f)$ | $f$ 的尼尔森数 | @sec:lef-tori |
