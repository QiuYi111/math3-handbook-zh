---
title: 练习
---

::: exercise exr:tych-basic-open {level=1}
在$[0, 1]^{\mathbb{N}}$中，使用积拓扑时，下列哪些集合是开集？

1. $\{ x : x_0 < \tfrac12 \text{ and } x_3 > \tfrac13 \}$.
2. $\{ x : x_n < \tfrac12 \text{ for all } n \}$.
3. $\{ x : x_n > 0 \text{ for some } n \}$.
:::

::: exercise exr:tych-no-subcover {level=1}
给出$\mathbb{R}^{\mathbb{N}}$的一个开覆盖，它没有有限子覆盖。是哪个因子导致了这种失败？
:::

::: exercise exr:tych-cantor-words {level=1}
在$\{ 0, 1 \}^{\mathbb{N}}$中，有多少个基本开集只限制坐标$a_0, a_1, a_2, a_3$而不限制其他坐标？证明每一个这样的集合也是闭集。求@thm:tych-cantor-cube中满足$a_0 = 0$、$a_1 = 1$、$a_2 = 1$和$a_3 = 0$的集合在映射$h$下的像。
:::

::: exercise exr:tych-factors-compact {level=2}
设$\prod_i X_i$为非空空间的紧致乘积。证明每个$X_i$都是紧的。你的证明在哪里用到了乘积非空？
:::

::: exercise exr:tych-cantor-set {level=2}
完成@thm:tych-cantor-cube的证明。证明$h$是连续的，并且它是到康托集$C$的双射。
:::

::: exercise exr:tych-decreasing {level=2}
证明递减序列的集合$\{ x \in [0, 1]^{\mathbb{N}} : x_n \ge x_{n + 1} \text{ for all } n \}$是紧的。注意：这里指集合，不是数列本身。
:::

::: exercise exr:tych-pointwise {level=2}
由@thm:fil-nets-filters的第1部分和@lem:tych-projection，乘积中的网收敛当且仅当每个坐标网收敛。所以$[0, 1]^{[0, 1]}$中的收敛就是函数的逐点收敛。设$f_n(x) = x^n$。求$(f_n)$在$[0, 1]^{[0, 1]}$中的极限，并证明连续函数集在那里不是闭的。
:::

::: exercise exr:tych-hausdorff-needed {level=2}
给出两个从$[0, 1]$到Sierpiński空间$\{ 0, 1 \}$的连续映射，其开集为$\varnothing$、$\{ 1 \}$和$\{ 0, 1 \}$，它们在一个稠密集上相同，但彼此不相等。@thm:tych-stone-cech的证明中哪一步需要豪斯多夫性质？
:::

::: exercise exr:tych-lean {level=2 lean=true}
在装好 Mathlib 的 Lean 中，陈述并证明紧子集乘积的Tychonoff定理：如果对每个$i$，$s_i \subseteq X_i$都是紧的，那么集合$\prod_i s_i$是紧的。然后证明紧空间的乘积是紧空间，并打印该证明用到的公理。
:::

::: lean exr:tych-lean
:::

::: exercise exr:tych-alexander-proof {level=3}
证明@thm:tych-alexander。假设$X$不是紧的。

1. 用佐恩引理找一个极大的开覆盖$\mathcal{C}$，它没有有限子覆盖。
2. 证明$\mathcal{C} \cap \mathcal{S}$不覆盖$X$。如果它覆盖了，它就会有一个有限子覆盖。
3. 取$x$不在$\mathcal{C} \cap \mathcal{S}$的任一成员中，并取$U \in \mathcal{C}$满足$x \in U$。选取$S_1, \dots, S_n \in \mathcal{S}$满足$x \in S_1 \cap \dots \cap S_n \subseteq U$。利用极大性推出矛盾。
:::

::: exercise exr:tych-beta-n-extension {level=3}
证明@thm:tych-beta-n第3部分中的映射$\bar{f}$是连续的。在给定的开集（@prop:sax-regular-nbhd）内，取一个闭邻域$W$包含$\bar{f}(\mathcal{U})$，并使用基本开集$\hat{A}$满足$A = f^{-1}(W)$。
:::

::: exercise exr:tych-linear-extension {level=3}
用紧性再证一次@thm:cho-szpilrajn：集合$P$上的每个偏序$\le$都可扩充为线性序。在$\{ 0, 1 \}^{P \times P}$中进行，并利用有限集上的每个偏序都有线性扩张这一事实。
:::

::: exercise exr:tych-not-sequential {level=3}
设$X = \{ 0, 1 \}^{\mathcal{P}(\mathbb{N})}$，函数$f_n \in X$满足：当$n \in A$时$f_n(A) = 1$，否则$f_n(A) = 0$。证明$(f_n)$没有收敛的子序列。因此$X$是紧的，但不是序列紧的。
:::

::: exercise exr:tych-bounded-sequences {level=3}
证明每个连续函数$\beta \mathbb{N} \to \mathbb{R}$都是有界的，并且它在$\mathbb{N}$上的限制是一个有界序列。证明这给出了连续函数$\beta \mathbb{N} \to \mathbb{R}$与实数有界序列之间的双射。
:::

::: exercise exr:tych-tychonoff-papers {level=4 source=tychonoff1935}
阅读 Tychonoff 1935 年的论文。找出他在何处对任意紧空间的乘积表述了该定理，并用本章的术语将其表述出来。然后说明论文研究的是哪个函数空间，以及它为什么是紧的。
:::

::: exercise exr:tych-kelley-note {level=4 source=kelley1950}
阅读Kelley的笔记。把他给集合$X_i \cup \{ \infty \}$赋予的拓扑与@thm:tych-kelley证明中所用的拓扑作比较，并验证他的证明对两种拓扑都成立。
:::

::: exercise exr:tych-cech {level=4 source=cech1937}
Čech像@thm:tych-stone-cech的证明中那样，在立方体中取闭包来构造$\beta X$。阅读他论文的第一部分。然后证明：当$X$是局部紧的豪斯多夫空间时，$X$的像在$\beta X$中是开的。
:::
