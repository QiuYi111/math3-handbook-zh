---
title: 补充阅读
---

## 历史

克鲁尔1938年的论文讨论局部环的维数理论@krull1938，正则局部环的概念也源于他。扎里斯基1947年的论文讨论抽象代数簇的简单点概念@zariski1947。在非完美域上，正则点可能无法通过导数检验@exr:rlr-zariski。1959年，Auslander 和 Buchsbaum 证明了每个正则局部环都是唯一分解整环@auslanderbuchsbaum1959。Nagata 1962年的书专门讨论局部环@nagata1962。有奇点的代数簇能否替换为一个在奇点外与之相同的正则代数簇？Hironaka 在1964年证明了可以，且适用于特征为$0$的任意域@hironaka1964。

## 后续内容

第12章将环的维数与平坦映射的纤维的维数作比较。A16证明了@sec:rlr-regular-rings中陈述的两个定理。在那里，诺特局部环是正则的，当且仅当每个有限生成模都有有限自由分解。G7把代数簇的切空间定义为$\mathfrak{m}/\mathfrak{m}^2$的对偶，并称一个点是光滑的，如果@thm:rlr-jacobian的矩阵在该点的秩为$n - d$。它用@thm:rlr-domain证明光滑点只位于一个连通分支上。维数为$1$的正则局部环就是光滑曲线的局部环和整数环的局部环。

在 Mathlib [@mathlib2026] 中，余切空间是 `IsLocalRing.CotangentSpace`，这是 `Ideal.Cotangent` 的一个特例。@prop:rlr-dim-edim 的第一部分是 `IsLocalRing.spanFinrank_maximalIdeal_eq_finrank_cotangentSpace`，第二部分是 `ringKrullDim_le_spanFinrank_maximalIdeal`。正则局部环就是 `IsRegularLocalRing`。该库将维数与 $\mathfrak{m}$ 的最小生成元个数进行比较，如 `isRegularLocalRing_iff` 所示，`IsRegularLocalRing.iff_finrank_cotangentSpace` 给出了我们的定义。@def:rlr-regular-local 之后的测试是 `IsRegularLocalRing.of_spanFinrank_maximalIdeal_le`。嵌入维数为 $0$ 和至多 $1$ 的情形，分别对应 `IsLocalRing.finrank_cotangentSpace_eq_zero_iff` 和 `IsLocalRing.finrank_cotangentSpace_le_one_iff`。正则环就是 `IsRegularRing`，这里按所有素理想来定义。一个作为环是正则的局部环，根据 `IsRegularLocalRing.of_isRegularRing_of_isLocalRing`，就是一个正则局部环。其逆命题是塞尔定理。@prop:rlr-polynomial 等于 `Polynomial.isRegularRing_of_isRegularRing`，而 `MvPolynomial.isRegularRing_of_isRegularRing` 是有限多个变量的情形。该库还提供了一个实例，使得每个 Dedekind 域都是正则环。其 `Ideal.subset_union_prime` 允许族中的两个理想不是素理想，因此 @lem:rlr-avoid 可直接由它推出。我们检查的版本中，正则局部环分布在两个文件里，涉及定义和多项式环。@thm:rlr-domain、@thm:rlr-graded、@prop:rlr-quotient 和 @thm:rlr-jacobian 不在这些陈述之中。

## 其他书籍

《@atiyahmacdonald1969》的最后一章讲维数理论，通过分次环来研究正则局部环。《@matsumura1986》用同调方法证明了塞尔定理和 Auslander 与 Buchsbaum 的定理。《@eisenbud1995》中有许多来自几何的例子。
