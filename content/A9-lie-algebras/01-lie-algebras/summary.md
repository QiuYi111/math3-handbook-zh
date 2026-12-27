---
title: 本章小结
---

- 李代数配有一个双线性括号，满足$[x, x] = 0$和雅可比恒等式（@def:lalg-lie-algebra）；这些性质可以用一组基来检验（@prop:lalg-jacobi-basis）。结合代数给出李代数（@prop:lalg-associative），并且$2$维的情形有两种（@prop:lalg-dim-two）。
- 经典代数$\mathfrak{gl}_n$、$\mathfrak{sl}_n$、$\mathfrak{so}_n$和$\mathfrak{sp}_{2n}$的维数分别为$n^2$、$n^2 - 1$、$n(n - 1)/2$和$n(2n + 1)$（@prop:lalg-classical-dimensions）。实的$\mathfrak{so}_3$就是$\mathbb{R}^3$，带有叉积（@prop:lalg-so3-cross）。
- $[\mathfrak{gl}_n, \mathfrak{gl}_n] = \mathfrak{sl}_n$且$Z(\mathfrak{gl}_n) = kI$（@prop:lalg-derived-gl）。在特征不为$2$时，$\mathfrak{sl}_2$是单的（@thm:lalg-sl2-simple）。
- 同构定理成立（@thm:lalg-isomorphism）。在$\mathbb{C}$上，$\mathfrak{so}_3 \cong \mathfrak{sl}_2$和$\mathfrak{so}_4 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2$（@prop:lalg-so4）。
- 导数构成一个李代数（@prop:lalg-der-subalgebra）。$\operatorname{ad}$是一个表示（@prop:lalg-adjoint），模有对偶和张量积（@prop:lalg-new-modules）。
- 经典代数是矩阵群的切向量（@prop:lalg-det-exp），群交换子在$t^3$阶以内等于$I + t^2 [X, Y]$（@prop:lalg-group-commutator）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $[x, y]$ | 李代数中的括号 | @sec:lalg-definition |
| $c_{ij}^{k}$ | 基底的结构常数 | @sec:lalg-definition |
| $\mathfrak{gl}(V)$, $\mathfrak{gl}_n$ | 一般线性李代数 | @sec:lalg-classical |
| $\mathfrak{sl}_n$ | 迹的矩阵 $0$ | @sec:lalg-classical |
| $\mathfrak{so}(V, \beta)$, $\mathfrak{so}_n$ | 正交李代数 | @sec:lalg-classical |
| $\mathfrak{sp}(V, \beta)$, $\mathfrak{sp}_{2n}$ | 辛李代数 | @sec:lalg-classical |
| $\mathfrak{b}_n$, $\mathfrak{n}_n$ | 上三角矩阵与严格上三角矩阵 | @sec:lalg-classical |
| $e$, $h$, $f$ | $\mathfrak{sl}_2$的标准基，包含$[h, e] = 2e$, $[h, f] = -2f$和$[e, f] = h$ | @sec:lalg-classical |
| $\hat{\mathbf{v}}$ | $\mathfrak{so}_3$相对于$\hat{\mathbf{v}} \mathbf{w} = \mathbf{v} \times \mathbf{w}$的矩阵 | @sec:lalg-classical |
| $L/I$ | 商李代数 | @sec:lalg-ideals |
| $Z(L)$ | $L$的中心 | @sec:lalg-ideals |
| $\operatorname{Der} L$ | $L$的导子 | @sec:lalg-derivations |
| $\operatorname{ad} x$ | 映射 $y \mapsto [x, y]$ | @sec:lalg-derivations |
