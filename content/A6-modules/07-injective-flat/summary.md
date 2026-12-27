---
title: 本章小结
---

- 当一个模$E$满足每个映射$A \to E$都能沿每个单射$A \to B$延拓时，称它为内射模。此时$\operatorname{Hom}_R(-, E)$是正合的，且$E$是每个包含它的模的直和项（@prop:injf-injective-forms）。
- 根据巴尔准则，只需将左理想到$R$的映射加以延拓（@thm:injf-baer）。在主理想整环上，内射等价于可除（@thm:injf-pid-divisible）。因此$\mathbb{Q}$、$\mathbb{Q}/\mathbb{Z}$以及普吕弗群$\mathbb{Z}(p^\infty)$是内射的，而$\mathbb{Z}$和$\mathbb{Z}/n$不是。
- $\mathbb{Q}/\mathbb{Z}$是群$\mathbb{Z}(p^\infty)$的直和，它的真子群是有限循环群$H_k$（@prop:injf-prufer）。在$\mathbb{Z}(p^\infty)$中除以$n$有$p^j$个解，其中$p^j$是$p$在$n$中的幂（@alg:injf-prufer）。
- 字符 $M \to \mathbb{Q}/\mathbb{Z}$ 将 $M$（@prop:injf-character）的元素分开。因此，每个模都是一个单射模 $\operatorname{Hom}_{\mathbb{Z}}(R, D)$ 的子模，而该单射模是 $D$ 个 $\mathbb{Q}/\mathbb{Z}$（@thm:injf-enough-injectives）的乘积。
- 当一个模$N$满足$- \otimes_R N$把单射映射仍映为单射时，称它为平坦模。投射模是平坦的（@prop:injf-projective-flat），而在主理想整环上，平坦等价于无挠（@thm:injf-flat-torsion-free）。因此$\mathbb{Q}$、$\mathbb{Z}_{(p)}$和$\mathbb{Z}^{\mathbb{N}}$是平坦的但不是投射的。在交换环上，$N$是平坦的当且仅当$N^+$是内射的（@prop:injf-lambek）。
- 局部化模$S^{-1}M$包含分数$m/s$，当$u(s'm - sm') = 0$对某个$u \in S$成立时，有$m/s = m'/s'$（@def:injf-localized-module）。它是$S^{-1}R \otimes_R M$（@thm:injf-localization-tensor），并且当$p$在$n$中的幂为$p^e$时，有$\mathbb{Z}_{(p)} \otimes \mathbb{Z}/n \cong \mathbb{Z}/p^e$（@eq:injf-zp-zn）。
- 局部化是正合的，所以$S^{-1}R$是平坦的（@prop:injf-localization-exact）。一个模是$0$，且一个映射是单射或满射，当且仅当在每个极大理想处成立（@thm:injf-local-global）。
- 在$\mathbb{Z}$上：自由模与投射模相同，平坦等价于无挠，内射等价于可除。@fig:injf-table标出了八个具有这些性质的群。
