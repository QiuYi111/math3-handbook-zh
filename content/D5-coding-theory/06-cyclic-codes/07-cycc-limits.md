---
title: 循环码的对称性
---

第 2 章定义了二元码的自同构群（@def:lcod-automorphism）。对于$q > 2$的情况，本节只使用位置的置换，不使用标量。

## 乘数

对于$u$，且$\gcd(u, n) = 1$，设$\mu_u$是把位置$i$上的字母移到位置$ui$的置换。

::: proposition prop:cycc-multiplier (乘数) {lean="none: rests on thm:cycc-zeros"}
设 $\gcd(n, q) = 1$，设 $C$ 是长度为 $n$、在域 $\mathbb{F}_q$ 上的循环码，其定义集为 $T$。

1. 对于$\gcd(u, n) = 1$，$\mu_u$把$C$映射到定义集为$u^{-1} T$的循环码。
2. 置换$\mu_q$把$C$映射到自身。
3. 平移和$\mu_q$生成一个由$n m$个置换组成的群，这些置换把$C$映射到自身，其中$m$是$q$模$n$的阶。
:::

::: proof
1. 设 $c' = \mu_u(c)$。如同 @eq:cycc-multiplier，$C'_j = C_{uj}$对每一个 $j$成立。因此 $C'_j = 0$对所有 $j \in u^{-1} T$成立当且仅当 $C_j = 0$对所有 $j \in T$成立。现在使用 @thm:cycc-zeros的第2部分。
2. 集合$T$是循环余类的并集，因此$q^{-1} T = T$。
3. $i \mapsto q^a i + b$这些映射在$\mathbb{Z}/n\mathbb{Z}$上对复合封闭，平移和$\mu_q$生成它们。映射由它在 0 处的值$b$决定，从而确定$q^a$模$n$。所以共有$n m$个这样的映射。
:::

用多项式表示，$\mu_q$是映射$c(x) \mapsto c(x^q)$。当$\mathcal{G}_{23}$按循环顺序排列时，得到$23 \cdot 11 = 253$个自同构。在二次剩余码中，只要$\mu_u$满足$u \in Q$，它就是自同构，因为$u^{-1} Q = Q$。

## Gleason 与 Prange 的定理

扩展二次剩余码有更多对称性。用$\infty$表示增加的位置。它存放其他字母的和，所以扩展码中的每个码字都有偶数权值。现在位置是$\mathbb{Z}/p\mathbb{Z} \cup \{\infty\}$。

::: proposition prop:cycc-gleason-prange (格莱森与普朗奇) {lean="none: the action of the projective special linear group on the extended quadratic residue codes is not in Mathlib; the proof is long"}
设$C$是长度为质数$p$的二元二次剩余码，且$a, b, c, d \in \mathbb{Z}/p\mathbb{Z}$满足$ad - bc = 1$。那么位置的置换$i \mapsto (a i + b)/(c i + d)$是扩展码$\widehat{C}$的自同构。这里$\infty$映射到$a/c$，满足$ci + d = 0$的位置$i$映射到$\infty$；当$c = 0$时，位置$\infty$不动。
:::

我们不证明这个定理。证明见 [@macwilliams1977, 第 16 章]。当$c = 0$时，这些映射是$i \mapsto a^2 i + ab$，它们来自平移，以及$\mu_u$和$u = a^2 \in Q$的组合。新的映射是$i \mapsto -1/i$。对于 6.6 节表中的十二个码，`TestResidue`把它作用在一组基上，并验证了这个结果。

::: corollary cor:cycc-odd-distance (最小距离是奇数) {lean="none: rests on prop:cycc-gleason-prange"}
二元二次剩余码的最小距离是奇数。所以对最小距离$d$，@thm:cycc-square-root成立。
:::

::: proof
设$w$是$\widehat{C}$中非零码字的最小权值。它是偶数。@prop:cycc-gleason-prange中的映射能把任一位置移到任一其他位置。其中一个映射把该码字的一个非零字母移到位置$\infty$。删去这个字母，就得到$C$中权值为$w - 1$的一个码字。$C$中没有权值更小的非零码字，因为扩展至多增加 1。所以最小距离是$w - 1$。
:::

当$p = 23$时，@prop:cycc-gleason-prange中的映射组成一个群，有$23 (23^2 - 1)/2 = 6072$个元素。$\mathcal{G}_{24}$的自同构群是马蒂厄群$M_{24}$，有$244823040$个元素 [@macwilliams1977]。

## 尚未解决的问题和下一步

长二次剩余码的码率接近$1/2$，但平方根界只给出约$1/\sqrt{p}$的$d/p$，而它趋于 0。是否存在长度趋于无穷的循环码，使码率和相对距离$d/n$始终保持在一个正数之上？截至 2026 年 12 月，这是一个开放问题。Martínez-Pérez 和 Willems [@martinezperez2006] 研究了这个问题。

本章没有讨论有重根的循环码，即$\gcd(n, q) > 1$的情形。6.2 节和 6.3 节的结果对它们也成立，但计数$2^s$除外，而且可能没有幂等元（@exr:cycc-repeated）。本章也没有讨论由连续零得到的界和译码，这些内容在第 7 章和第 8 章。

## 模质数的平方 {#sec:cycc-link-t1 link=T1}

T1 研究赋予这些码名字的二次剩余。T1 中，Euler 判别准则和二次互反律对所有的质数$q$和$p$判定$q$是否为模$p$的平方。当$q = 3$时，答案是$p \equiv \pm 1 \pmod{12}$，而$p = 11$是第一个例子。

::: check chk:cycc-limits
1. 设$C$为长度为15的二元循环码。@prop:cycc-multiplier给出多少个自同构？
2. 对于长度为7的二元循环码，若给定$T = \{1, 2, 4\}$，求该码的$\mu_3(C)$。
3. 当$p = 47$时，扩展码的最小权值为 12。哪个说法给出了二次剩余码的最小距离为 11？
:::
