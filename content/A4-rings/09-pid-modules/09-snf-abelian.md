---
title: 再次讨论阿贝尔群
---

取 $R = \mathbb{Z}$。在 $\mathbb{Z}$ 上的模就是阿贝尔群（@prop:modh-abelian-z），所以本章的结论特化为 A3 的结论。

::: corollary cor:snf-abelian-groups (有限生成阿贝尔群)
1. $\mathbb{Z}^n$的一个子群的秩至多为$n$（@thm:fab-subgroup-free）。
2. 一个有限生成阿贝尔群同构于 $\mathbb{Z}^s \oplus \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_t$，其中 $1 < d_1 \mid d_2 \mid \dots \mid d_t$ 为整数；$s$ 和 $d_i$ 由该群决定（@thm:fab-structure 和 @thm:fab-uniqueness）。
3. 它也同构于 $\mathbb{Z}^s$ 加上若干素数幂阶循环群的直和，这些阶数由该群决定，重复的阶数也计入。
:::

::: proof
这些是关于 $R = \mathbb{Z}$ 的 @thm:snf-submodule-free、@thm:snf-structure、@thm:snf-uniqueness 和 @thm:snf-elementary。$\mathbb{Z}$ 的单位是 $\pm 1$，所以我们可以取每个 $d_i$ 为正，此时它是唯一的。
:::

A3 中与此处的证明使用相同的算法。A3 用带余除法约化 $\mathbb{Z}$ 上的矩阵，每一步中元素的大小 $|a|$ 都会下降。此处用 Bézout 步骤代替除法，元素的长 $\ell(a)$ 会下降。因此，本章的证明对每个主理想整环都成立，对像 $\mathbb{Z}[(1 + \sqrt{-19})/2]$ 这样没有带余除法的环也成立。对 $R = F[x]$，本章给出 A2 的标准形，这是第十章的主题。

结构定理也用于计数。在 $\mathbb{Z}^2$ 中指数为 $n$ 的子群 $N$ 是一个格，商群 $\mathbb{Z}^2 / N$ 是阶为 $n$ 的群。由 @cor:snf-cyclic-test 可知，商群是循环群当且仅当 $d_1 = 1$，即 $N$ 的一个基的矩阵的各元素的最大公约数为 $1$。

::: proposition prop:snf-sublattice-count (平面中的有限指数子群)
对每个 $n \geq 1$，在 $\mathbb{Z}^2$ 中指数为 $n$ 的子群是由 $(a, b)$ 和 $(0, d)$ 张成的、满足 $ad = n$ 和 $0 \leq b < d$ 的子群，且每个只出现一次。因此共有 $\sigma(n) = \sum_{d \mid n} d$ 个这样的子群。该子群的商群是循环群当且仅当 $\gcd(a, b, d) = 1$。
:::

::: proof
设 $N$ 的指数为 $n$。则 $n \mathbb{Z}^2 \subseteq N$，因为 $n$ 消去了商群。$N$ 中形如 $(0, y)$ 的向量构成一个子群 $0 \oplus d\mathbb{Z}$，其中 $d \geq 1$，因为 $(0, n)$ 成立。$N$ 中向量的第一坐标构成一个子群 $a\mathbb{Z}$，其中 $a \geq 1$。取 $(a, b) \in N$。我们可以加上 $(0, d)$ 的倍数，所以恰有一个这样的向量满足 $0 \leq b < d$。

设 $(x, y) \in N$。则对某个整数 $k$ 有 $x = ka$，且 $(x, y) - k(a, b) = (0, y - kb)$ 属于 $N$，所以它是 $(0, d)$ 的倍数。因此 $(a, b)$ 和 $(0, d)$ 张成 $N$。矩阵 $\begin{pmatrix} a & b \\ 0 & d \end{pmatrix}$ 的行列式是 $ad$，所以由 @prop:fab-index-det 可知指数是 $ad$，且 $ad = n$。$a$、$d$ 和 $b$ 由 $N$ 决定，所以不同的三元组给出不同的子群。对于 $n$ 的每个因数 $d$，$b$ 有 $d$ 种选择，从而给出 $\sigma(n)$ 个子群。

商群是循环群当且仅当 $d_1 = 1$。由 @prop:snf-minors 可知，$d_1$ 是元素 $a$、$b$、$0$ 和 $d$ 的最大公约数。
:::

@fig:snf-sublattice-count 显示了 $n \leq 40$ 时的计数。对于没有平方因子的 $n$，每个商群都是循环群，正如 @cor:snf-cyclic-test 所预言的：阶为 $n$ 且有 $\mathbb{Z}/d_1 \oplus \mathbb{Z}/d_2$ 和 $d_1 \mid d_2$ 的群满足 $d_1^2 \mid n$。@exr:snf-sublattice-count 表明商群为循环群的子群数是 $n \prod_{p \mid n} (1 + 1/p)$。

::: figure fig:snf-sublattice-count {fig=a4-snf-sublattice-count width=0.95}
$\mathbb{Z}^2$ 中指数为 $n$ 的子群个数 $\sigma(n)$ 随 $n = 1, \dots, 40$ 的变化。每个条形的下部统计商群为循环群的子群。上部只在 $n$ 含平方因子时才存在，统计商为 $\mathbb{Z}/d_1 \oplus \mathbb{Z}/d_2$ 且 $d_1 > 1$ 的子群。对于 $n = 36$，两部分分别是 $72$ 和 $19$。
:::

::: example ex:snf-index-four (索引为4的子群)
$4$ 的因数给出 $1 + 2 + 4 = 7$ 个子群。$a = 4$，$d = 1$：由 $(4, 0), (0, 1)$ 张成的子群。$a = 2$，$d = 2$：$(2, 0), (0, 2)$ 和 $(2, 1), (0, 2)$。$a = 1$，$d = 4$：对 $b = 0, 1, 2, 3$ 的 $(1, b), (0, 4)$。只有 $2\mathbb{Z}^2$，由 $(2, 0)$ 和 $(0, 2)$ 张成，满足 $\gcd(a, b, d) = 2$。它的商群是 $\mathbb{Z}/2 \oplus \mathbb{Z}/2$。其余六个商群是 $\mathbb{Z}/4$。
:::

::: check chk:snf-abelian
1. 阶为 $72$ 的阿贝尔群在同构意义下有多少个？
2. $\mathbb{Z}^2$ 有多少个指数为 $6$ 的子群？这些子群的商群都是循环群吗？
3. 由 $(2, 2)$ 和 $(0, 4)$ 张成的子群是 @prop:snf-sublattice-count 中的子群吗？它的商群是什么？
:::
