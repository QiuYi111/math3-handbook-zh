---
title: 本章小结
---

- 一个理想包含在有限个素理想的并集中，则它包含于其中某个素理想中（@prop:kpit-avoidance）。素理想不能被任意理想所替代（@exr:kpit-avoidance-fails）。
- 理想的高度，是包含它的素理想中最小的那个高度，也是覆盖它的极小素理想的高度（@def:kpit-ideal-height）。对每个真理想，有$\operatorname{ht}(I) + \dim A/I \le \dim A$（@prop:kpit-height-dim），且在仿射整环中取等号。
- 在诺特环中，包含主理想的极小素理想的高度至多为$1$（@thm:kpit-principal）。证明先化归到局部环，再利用$A/(x)$的有限长度，并说明某个较小素理想的符号幂最终不再变化。在诺特整环中，包含非零非常元的极小素理想的高度为$1$（@prop:kpit-principal-prime）。
- 在诺特环中，包含一个由$n$个元素生成的理想的极小素理想，其高度至多为$n$（@thm:kpit-height）。因此诺特局部环满足$\dim A \le \dim_k \mathfrak{m}/\mathfrak{m}^2$，且诺特环的每个素理想都有有限高度（@cor:kpit-local-finite）。
- 反之，诺特环中高度为$n$的素理想，是某些$n$个元素的极小素理想；这些元素可用素理想避免原理（@thm:kpit-converse）逐个选出。维数为$d$的诺特局部环有$d$个元素，它们生成的理想的根是极大理想。
- 诺特整环是唯一分解整环，当且仅当每个高度为$1$的素理想都是主理想（@prop:kpit-ufd）。对诺特环，有$\dim A[x] = \dim A + 1$（@thm:kpit-polynomial）。
- 扭三次曲线的理想是素理想，高度为$2$，需要三个生成元（@prop:kpit-twisted-cubic）。在代数闭域上，两个方程即可将其取根后切出（@sec:kpit-examples）。Nagata环是诺特环，维数无限（@exr:kpit-nagata）。
- 对于诺特局部环的局部同态，有$\dim B \le \dim A + \dim B/\mathfrak{m}B$（@prop:kpit-fibre-dimension）。不等式可以是严格的（@ex:kpit-blow-up）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{ht}(I)$ | 理想的高度 $I$，包含它的素理想中的最小高度 | @sec:kpit-avoidance |
