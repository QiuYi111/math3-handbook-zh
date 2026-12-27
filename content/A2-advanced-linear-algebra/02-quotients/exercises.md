---
title: 练习
---

::: exercise exr:quo-cosets-r3 {level=1}
在$\mathbb{R}^3$中，设$W$为$(1, 0, -1)$的张成。

1. $(1, 2, 3) + W = (3, 2, 1) + W$？
2. $(1, 1, 1) + W = (0, 1, 0) + W$？
3. 将$(0, 1, 0) + W$描述为一个点集，并说明它是否是子空间。
:::

::: exercise exr:quo-equal-cosets {level=1}
设$W$是$V$的子空间，设$u$、$v$是$V$中的向量。

1. 证明$u + W = v + W$当且仅当$u \in v + W$。
2. 证明：若陪集$u + W$与$v + W$有公共向量，则它们相等。
3. 证明$v + W$是$V$的子空间，当且仅当$v$位于$W$中。
:::

::: exercise exr:quo-basis-r3 {level=1}
在$\mathbb{R}^3$中，设$W$为$(1, 1, 0)$和$(0, 1, 1)$的张成空间。

1. 将两个向量化为简化行阶梯形，并找出主元列。
2. 用@alg:quo-normal-form求$(1, 2, 3)$的标准形。
3. 给出$\mathbb{R}^3/W$的一个基，以及$(1, 2, 3) + W$在此基下的坐标。
:::

::: exercise exr:quo-affine {level=1}
1. 证明$x + 2y + z = 4$在$\mathbb{R}^3$中的解构成一个陪集$v + W$。给出$W$和一个$v$。
2. 设$A$为$m$×$n$矩阵，$b$为向量，且$Ax = b$有解。证明解集是$\ker A$的一个陪集，并且两个右端项$b$只有在相等时，才给出同一个陪集。
:::

::: exercise exr:quo-polynomials-mod-p {level=2}
1. 在$\mathbb{Q}[x]/(x^3 - 2)$中，把$x^4 + x^3 + 1 + (x^3 - 2)$用@prop:quo-polys-mod-p的基表示。
2. 在$\mathbb{F}_5$上设$p = x^2 + 2x + 3$。求$x^3$模$p$的余数。
3. $\mathbb{F}_5[x]/(p)$有多少个元素？
:::

::: exercise exr:quo-induced-maps {level=2}
设$T \colon V \to V$为线性映射，$W$为满足$T(W) \subseteq W$的子空间。

1. 证明$\bar{T}(v + W) = T(v) + W$是$V/W$上定义良好的线性映射。（将@thm:quo-universal应用于$q \circ T$。）
2. 设$T(x, y, z) = (x + y, y, 2z)$在$\mathbb{R}^3$上，设$W$为$e_1$的张成空间。验证$T(W) \subseteq W$，并求$\bar{T}$在基$e_2 + W$、$e_3 + W$下的矩阵。
3. 证明条件$T(W) \subseteq W$是必要的，其中$T(x, y) = (y, x)$在$\mathbb{R}^2$上，且$W$是$e_1$的张成空间。
:::

::: exercise exr:quo-hamming {level=2}
设$H$是$\mathbb{F}_2$上的3×7矩阵，其第$j$列是$j$的二进制数字，并设$C = \ker H$为汉明码。

1. 证明$H$的秩为 3，并求$\dim C$以及码字的个数。
2. 用@thm:quo-first-isomorphism说明：两个向量位于$C$的同一陪集，当且仅当$H$给它们的值相同，这个值叫伴随式。
3. 证明$C$的8个陪集中，每个都恰好包含一个至多有一个分量等于1的向量。
4. 发送一个码字，其中一个分量被翻转。说明伴随式如何找出被翻转的分量。
:::

::: exercise exr:quo-second-iso-example {level=2}
在$\mathbb{R}^4$中，设$U$为$e_1, e_2, e_3$的张成，$W$为$e_3, e_4$的张成。

1. 求 $U \cap W$ 和 $U + W$。
2. 给出$U/(U \cap W)$和$(U + W)/W$的基，并用@thm:quo-second-isomorphism给出它们之间的同构。
:::

::: exercise exr:quo-universal-unique {level=3}
设$W$是$V$的子空间。设$Q$是一个空间，带有一个在$W$上为零的线性映射$p \colon V \to Q$。假设每个在$W$上为零的线性映射$T$都恰好是一个在$Q$上的线性$S$的$S \circ p$。证明恰好存在一个同构$\varphi \colon V/W \to Q$满足$\varphi \circ q = p$。因此，泛性质在相差同构的意义下确定了$V/W$。
:::

::: exercise exr:quo-alternating-proof {level=3}
设$0 \to V_1 \xrightarrow{f_1} V_2 \xrightarrow{f_2} \cdots \xrightarrow{f_{n-1}} V_n \to 0$正合，且所有$V_i$都是有限维的。证明$\sum_{i=1}^n (-1)^i \dim V_i = 0$。（把序列拆成短正合序列$0 \to \ker f_i \to V_i \to \operatorname{im} f_i \to 0$。）
:::

::: exercise exr:quo-continuous-mod-zero {level=3}
设$V$为在$[0, 1]$上的连续实值函数空间。

1. 设$W_1$是满足$f(0) = f(1) = 0$的$f$的集合。求$\operatorname{codim} W_1$。
2. 设$W_2$为在$[0, \tfrac12]$上恒为零的$f$的集合。证明$V/W_2$与在$[0, \tfrac12]$上的连续函数空间同构，因此是无限维的。
:::

::: exercise exr:quo-sequences-mod-finite {level=3}
设$V = F^{\mathbb{N}}$是$F$上的所有序列构成的空间，设$W$是只有有限个非零项的序列构成的子空间。对每个素数$\ell$，设$a_\ell$是在$\ell$的倍数处取$1$、其余处取$0$的序列。证明陪集$a_\ell + W$在$V/W$中线性无关，因此$V/W$是无限维的。
:::

::: exercise exr:quo-correspondence-count {level=3}
设$U$是$\mathbb{F}_q^n$中维数为$k$的子空间。用@thm:quo-correspondence证明：包含$U$的维数为$m$的子空间个数，等于$\mathbb{F}_q^{n-k}$中维数为$m - k$的子空间个数。求$q = 2$、$n = 4$、$k = 1$、$m = 2$时的个数，其中@prop:fld-count-subspaces。
:::

::: exercise exr:quo-cardinal-dimension {level=4 source=roman2008}
设$W$是任意向量空间$V$的子空间。

1. 证明$\dim V = \dim W + \dim V/W$作为基数成立。
2. 由此推出：无限维空间中余维有限的子空间与该空间维数相同。
3. 给出$\mathbb{R}[x]$的一个子空间$W$，使得$\dim W = \dim V/W$。
:::

::: exercise exr:quo-modules {level=4 source=noether1927}
一个关于交换环的模$R$满足向量空间的规则，标量来自$R$，这些标量可能没有逆元。一个例子是阿贝尔群，带有$R = \mathbb{Z}$。仔细阅读本章中关于模的证明。证明陪集、商结构@thm:quo-universal以及三个同构定理仍然成立。但@thm:quo-dimension和@prop:quo-split不成立，以模$\mathbb{Z}$及其子模$2\mathbb{Z}$为例。
:::

::: exercise exr:quo-normal-form-compute {level=2 compute=true}
在$\mathbb{F}_5^4$中，令$W$为$(1, 2, 3, 4)$和$(0, 1, 1, 1)$的张成空间。用`examples/A2/quotient`或自己写程序，把$\mathbb{F}_5^4$的625个向量按标准形排序。数一数陪集个数及每个陪集的大小，并验证计数与@thm:quo-dimension一致。
:::

::: exercise exr:quo-lean-first-iso {level=2 lean=true}
在 Lean 中使用 Mathlib，`f.quotKerEquivRange`是线性映射`f`的@thm:quo-first-isomorphism的同构，`Submodule.finrank_quotient_add_finrank`是公式@eq:quo-dimension。利用它们，对域`K`及其上的空间`V`、`W`，陈述并证明以下结论。

1. `V ⧸ LinearMap.ker f`同构于`LinearMap.range f`。
2. 这个同构将`v`的类映射到`f v`。
3. 若`V`是有限维的，且`U`是子空间，则`finrank K (V ⧸ U) + finrank K U = finrank K V`。
:::

::: lean exr:quo-lean-first-iso
:::
