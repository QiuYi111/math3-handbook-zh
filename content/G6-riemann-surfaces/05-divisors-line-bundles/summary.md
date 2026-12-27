---
title: 本章小结
---

- 除子是若干点的有限和，其系数为整数，其度数是这些系数的和。在紧致曲面上，非零函数的除子的度数为$0$，且它决定了该函数（至一个常数因子）（@def:divl-divisor，@def:divl-degree，@def:divl-principal，@thm:divl-principal-degree）。
- 两个除子若相差一个函数的除子，则称它们线性等价。典范除子构成一类，其度为$2g - 2$（@def:divl-linear-equivalence，@def:divl-canonical）。
- 在$\mathbb{P}^1$上，一个除子是主除子当且仅当它的次数为$0$。在$\mathbb{C}/\Lambda$上，其点的总和必须为$0$，且$\operatorname{Cl}^0(\mathbb{C}/\Lambda)$与$\mathbb{C}/\Lambda$（@prop:divl-sphere-classes，@prop:divl-torus-classes）同构。
- $L(D)$是具有$f$的函数空间，满足$\operatorname{div} f + D \geq 0$。其维数$l(D)$仅取决于$D$的类别，对$\deg D < 0$为$0$，对$\deg D \geq 0$最多为$\deg D + 1$（@def:divl-space，@thm:divl-dimension-bound）。
- 对于$\deg D = d > 0$，$l(D)$在球面上是$d + 1$，在环面上是$d$。在$y^2 = h(x)$上，具有$\deg h = 2g + 1$的$x^i y^j$与$j \leq 1$和$2i + (2g + 1) j \leq n$构成$L(n \infty)$（@prop:divl-sphere-spaces，@prop:divl-torus-spaces，@prop:divl-hyperelliptic-basis，@alg:divl-basis，@alg:divl-divisor）的一组基。
- 线丛$O(D)$以局部方程之比$f_i/f_j$为转移函数。它的全纯截面是$L(D)$，并且$O(D) \cong O(E)$当且仅当$D \sim E$（@def:divl-line-bundle，@def:divl-bundle-of-divisor，@thm:divl-bundle-divisor）。
- 每一个紧致曲面上的全纯线丛都有一个非零的亚纯截面，因此它一定是某个$O(D)$。这一点未加证明（@thm:divl-meromorphic-section）。
- $K_X$的节是微分。在$\mathbb{P}^1$中，平凡丛是$O(-1)$，典范丛是$O(-2)$（@prop:divl-canonical-bundle，@ex:divl-tautological，@ex:divl-canonical-sphere）。
- 一个具有非零全纯截面的线丛的度为$\frac{i}{2 \pi} \int_X \bar{\partial} \partial \log h$，对于每一个赫尔米特度量$h$。费比-史都利度量给出$\deg O(1) = 1$（@def:divl-bundle-degree，@thm:divl-degree-curvature，@prop:divl-fubini-study）。
- $L(D)$的基与$l(D) = n + 1 \geq 1$构成一个全纯映射$\varphi_D$到$\mathbb{P}^n$。若$|D|$是基点自由的，则超平面逆像对应于$|D|$中的除子。在环面中，$|3 [0]|$给出了一种作为光滑三次曲线（@def:divl-linear-system，@thm:divl-linear-system-map，@prop:divl-torus-cubic）的嵌入。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Div}(X)$ | $X$上的除子群 | @sec:divl-divisors |
| $\deg(D)$ | 除子$D$的次数，也写作$\deg D$；$\deg L$是线丛$L$的次数 | @sec:divl-divisors |
| $D \ge E$ | 除式$D - E$没有负系数 | @sec:divl-divisors |
| $\operatorname{div} f$ | 函数、微分或线丛截面的除子 | @sec:divl-divisors |
| $D \sim E$ | $D$ 和 $E$ 线性等价 | @sec:divl-divisors |
| $\operatorname{Cl}(X)$ | 除子类群；$\operatorname{Cl}^0(X)$是次数为$0$的部分 | @sec:divl-divisors |
| $K$ | 一个典范除子 | @sec:divl-divisors |
| $S(D)$|$\mathbb{C}/\Lambda$上除子的点之和|@sec:divl-divisors |
| $L(D)$, $l(D)$ | 函数$f$的空间，具有$\operatorname{div} f + D \geq 0$，及其维数 | @sec:divl-spaces |
| $O(D)$ | $D$的线丛；在$\mathbb{P}^1$上，$O(n) = O(n \infty)$ | @sec:divl-bundles |
| $K_X$ | $X$的典范包 | @sec:divl-bundles |
| $\Theta$ | 一个赫尔米特度量的曲率 $\bar{\partial} \partial \log h_i$ | @sec:divl-degree |
| $\lvert D \rvert$ | $D$的完整线性系 | @sec:divl-linear-systems |
| $\varphi_D$ | 由$L(D)$的基给出的射到射影空间的映射 | @sec:divl-linear-systems |
