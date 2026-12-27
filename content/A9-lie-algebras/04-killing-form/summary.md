---
title: 本章小结
---

- 设$V$是$L$的模，它给出迹形式$\beta_V(x, y) = \operatorname{tr}(x_Vy_V)$；伴随模给出基灵形式$\kappa$（@def:kill-trace-form，@def:kill-killing-form）。迹形式是对称的、不变的形式（@prop:kill-invariant）。所以一个理想的正交空间也是理想（@prop:kill-perp-ideal），而$\kappa_I$是$\kappa_L$在理想$I$上的限制（@prop:kill-ideal-restriction）。
- $\kappa$ 是 $2n\operatorname{tr}(xy)$ 对 $\mathfrak{sl}_n$，$(n - 2)\operatorname{tr}(xy)$ 对 $\mathfrak{so}_n$ 和 $(2n + 2)\operatorname{tr}(xy)$ 对 $\mathfrak{sp}_{2n}$（@prop:kill-sl-n，@prop:kill-classical）。
- 在特征$0$下，$L$可解当且仅当$\kappa([L, L], L) = 0$（@cor:kill-solvable-killing，@prop:kill-solvable-converse）。该证明使用了迹引理（@lem:kill-trace-lemma）和恩格尔定理。
- 在特征$0$下，$L \neq 0$是半单当且仅当$\kappa$是非退化的（@thm:kill-cartan-semisimple）。
- 半单代数是其简单理想之直和（@thm:kill-simple-ideals）。其理想是这些理想之和，且$L = [L, L]$（@cor:kill-ideals）。
- 每一个半单代数的导出都是内导出（@thm:kill-derivations-inner）。
- 在$\mathbb{R}$上，$\kappa$的符号是一个不变量（@prop:kill-iso）。它将$\mathfrak{sl}_2(\mathbb{R})$与$\mathfrak{so}_3$区分开来（@cor:kill-real-forms）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\beta_V$ | 李代数模$V$的迹形式，即$\operatorname{tr}(x_V y_V)$ | @sec:kill-trace-forms |
| $\kappa$ | 李代数的基灵形式，即$\operatorname{tr}(\operatorname{ad} x \operatorname{ad} y)$ | @sec:kill-trace-forms |
| $U^{\perp}$ | 李代数的子空间$U$关于对称不变形式的正交空间 | @sec:kill-trace-forms |
| $\operatorname{rad} \kappa$ | 基灵形式的根，即与整个李代数都正交的元素 | @sec:kill-trace-forms |
