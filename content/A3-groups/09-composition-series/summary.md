---
title: 本章小结
---

- $G$的次正规列是链$G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\}$，其中每个$G_{i+1}$在$G_i$中正规（@def:jh-subnormal-series）。它的因子是商群$G_i/G_{i+1}$（@def:jh-factors）。对有限群$|G|$，它的阶是各因子阶的乘积。
- 合成列是因子全为单群的次正规列，这些因子就是合成因子（@def:jh-composition-series）。$N$是$G$的正规子群，其余商群$G/N$为单群，当且仅当它是极大正规子群（@lem:jh-maximal-simple）。每个有限群都有合成列（@prop:jh-existence），@alg:jh-maximal-normal可以找出它。
- 若两个列有相同的因子（相差次序和同构），则称它们等价（@def:jh-equivalent-series）。Jordan–Hölder定理指出，有限群的任意两个合成列都等价（@thm:jh-jordan-holder）。对$\mathbb{Z}/n$，它给出素数的唯一分解（@cor:jh-fta）。
- Zassenhaus引理比较四个子群（@lem:jh-zassenhaus）。用它可知，一个群的任意两个次正规列都有等价的加细（@thm:jh-schreier）。所以，每个有合成列的群都满足Jordan–Hölder定理（@cor:jh-any-group），而$\mathbb{Z}$没有合成列（@prop:jh-z-no-series）。
- $G$的合成因子是正规子群$N$的合成因子与$G/N$的合成因子（@prop:jh-normal-factors）。$G \times H$的合成因子是$G$和$H$的合成因子（@cor:jh-product-factors）。阶为$p^n$的群有$n$个合成因子$\mathbb{Z}/p$（@prop:jh-p-group-series）。对$n \geq 5$，群$S_n$的因子是$\mathbb{Z}/2$和$A_n$。
- 不同的群可以有相同的合成因子。有限单群是所有有限群的基本组成块，分类列出了它们。
