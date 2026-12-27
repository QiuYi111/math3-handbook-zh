---
title: 向量空间与群的商
---

## 向量空间与群的商空间 {#sec:rquo-linear-link link=A2}

本节将本章与 A2、A3 中的商联系起来，本书其余部分不依赖本节。A2 第2章通过子空间构造向量空间的商空间$V/W$。A3 第3章通过正规子群构造群的商群$G/N$。本章通过理想构造环的商环$R/I$。三者是同一种构造。

每种情形中，类都是某个子群的陪集，额外的结构能传到这些类上，是因为子群满足某个性质。群的情形是正规性（@prop:hom-quotient-group），向量空间的情形是对数乘封闭（@prop:quo-well-defined），环的情形是理想的吸收性质（@prop:rquo-well-defined）。

这些定理也逐条对应。本章每条证明都把群情形的定理用于$(R, +)$，再加一行关于乘法的话；正如A2中每条证明都加一行关于数乘的话。

| A3，第3章 | A2，第2章 | 本章 |
| --- | --- | --- |
| @prop:hom-universal | @thm:quo-universal | @prop:rquo-universal |
| @thm:hom-first-isomorphism | @thm:quo-first-isomorphism | @thm:rquo-first-isomorphism |
| @thm:hom-second-isomorphism | @thm:quo-second-isomorphism | @prop:rquo-second-isomorphism |
| @thm:hom-third-isomorphism | @thm:quo-third-isomorphism | @prop:rquo-third-isomorphism |
| @thm:hom-correspondence | @thm:quo-correspondence | @thm:rquo-correspondence |

子对象有一点不同。在向量空间中，每个子空间都是核。在群中，只有正规子群是核。在环中，核是理想，而理想几乎从来不是子环：子环含有$1$，而含有$1$的理想是整个环。

## 由算子生成的环

设$T$是有限维向量空间$V$（基域为$F$）上的线性算子。映射$p \mapsto p(T)$（在$T$处求值）是从$F[x]$到$V$上算子环的环同态（即 A2 中关于算子的多项式环）。它的像是$T$的所有多项式构成的环$F[T]$。它的核是使$T$为零的多项式，即由@thm:minp-minimal-polynomial可知，核是极小多项式的倍数构成的理想$(m_T)$。因此@thm:rquo-first-isomorphism给出
$$ F[T] \cong F[x]/(m_T) . $$
由@prop:rquo-irreducible-maximal可知，环$F[T]$是域当且仅当$m_T$不可约。

::: example ex:rquo-rotation (旋转与投影)
设$J$为$\mathbb{R}^2$的四分之一转。则$J^2 = -I$，且$m_J = x^2 + 1$。所以$\mathbb{R}[J] = \{aI + bJ\} \cong \mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$，且矩阵$aI + bJ$的乘法如同复数的乘法。

设$P$是$\mathbb{R}^2$到一条直线上的投影，所以$P^2 = P$且$m_P = x^2 - x = x(x - 1)$。这不是不可约的，且$\mathbb{R}[P] \cong \mathbb{R}[x]/(x(x - 1))$有零因子：$P(P - I) = 0$，其中$P \neq 0$且$P \neq I$。第7章说明这个环是$\mathbb{R} \times \mathbb{R}$。
:::

::: check chk:rquo-linear
1. 设$T$是$\mathbb{Q}^2$上的算子，满足$T(x, y) = (y, 2x)$。求$m_T$，并判断$\mathbb{Q}[T]$是否是域。
2. 设$T$是$\mathbb{R}^3$到平面上的投影。$\mathbb{R}[T]$是整环吗？
:::
