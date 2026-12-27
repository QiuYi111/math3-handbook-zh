---
title: 模的局部化
---

A6 在任意交换环上的局部化模。对于一个$A$-模$M$，模$S^{-1}M$具有类$m/s$，当$m/s = m'/s'$成立时，其中$u(s'm - sm') = 0$对某个$u \in S$成立（A6，@def:injf-localized-module）。它是一个$S^{-1}A$环上的模。A6 证明了本章将反复使用的三个事实。

1. $S^{-1}A \otimes_A M \cong S^{-1}M$，由$(a/s) \otimes m \mapsto am/s$（A6，@thm:injf-localization-tensor）得。因此$S^{-1}M$是$M$沿$\iota$的基变换（A6，@def:tnsm-extension-of-scalars）。
2. 局部化保持精确序列的精确性（A6，@prop:injf-localization-exact）。
3. 所以$S^{-1}A$是平$A$-模。

事实1有一个环的版本。设$\varphi : A \to B$是环同态，且$T = \varphi(S)$。则$S^{-1}B$是$B$作为$A$-模的局部化，构成环$T^{-1}B$。同构$S^{-1}A \otimes_A B \to T^{-1}B$$(a/s) \otimes b \mapsto \varphi(a)b/\varphi(s)$保持乘积，因此是环同构。对$B = A/I$而言，它给出
$$ S^{-1}(A/I) \cong S^{-1}A / S^{-1}I , \qquad (A/I)_{\mathfrak{p}} \cong A_{\mathfrak{p}} / IA_{\mathfrak{p}} . $$ {#eq:lclz-quotient}
局部化并取商可以按任意顺序进行。

对于 $\mathbb{Z} \to \mathbb{Z}[i]$ 和 $S = \mathbb{Z} \setminus (5)$，环 $\mathbb{Z}_{(5)} \otimes_{\mathbb{Z}} \mathbb{Z}[i]$ 是 $\mathbb{Z}[i]$ 中所有与 $5$ 互素的整数的倒数构成的。根据 @thm:lclz-prime-correspondence，其素元是满足 $\mathbb{Z}$ 在 $(0)$ 或 $(5)$ 中的 $\mathbb{Z}[i]$ 的素元。一个非零素元包含其每个非零元素 $\alpha$ 的范数 $\alpha\bar\alpha \neq 0$，因此只有 $(0)$ 覆盖 $(0)$。在 $(5)$ 上覆盖的是 $(2 + i)$ 和 $(2 - i)$，根据 @sec:prsp-opening。因此该环有两个极大理想，不是局部环。@sec:lclz-fibres 会再次出现这样的环。

精确性使许多构造变为与局部化相容的构造。

::: proposition prop:lclz-operations (局部化与子模的运算)
设$N$和$P$是$M$的子模，$I$是$A$的理想。则在$S^{-1}M$和$S^{-1}A$中，

1. $S^{-1}(N + P) = S^{-1}N + S^{-1}P$;
2. $S^{-1}(N \cap P) = S^{-1}N \cap S^{-1}P$;
3. $S^{-1}(M/N) \cong S^{-1}M / S^{-1}N$;
4. $S^{-1}\operatorname{rad}(I) = \operatorname{rad}(S^{-1}I)$.
:::

::: proof
由正合性可知，$S^{-1}N \to S^{-1}M$是单射的，因此$S^{-1}N$是$S^{-1}M$的子模。因为$(n + p)/s = n/s + p/s$，所以第一部分成立；并且和$n/s + p/t$等于$(tn + sp)/st$。对于第三部分，对正合序列$0 \to N \to M \to M/N \to 0$作局部化。对于第二部分，序列$0 \to N \cap P \to M \to M/N \oplus M/P$是正合的。由事实1，局部化保持其正合性，并与有限直和可交换。结合第三部分可知，$S^{-1}(N \cap P)$是$S^{-1}M \to S^{-1}M/S^{-1}N \oplus S^{-1}M/S^{-1}P$的核，即$S^{-1}N \cap S^{-1}P$。第四部分是@exr:lclz-radical。
:::

::: lean prop:lclz-operations
:::

例如，由第4部分结合$I = 0$得$\operatorname{nil}(S^{-1}A) = S^{-1}\operatorname{nil}(A)$。局部化不与无限交交换。在$\mathbb{Z}$中，对一切素数$p$，理想$(p)$的交为$0$；但在$\mathbb{Q} = S^{-1}\mathbb{Z}$中，取$S = \mathbb{Z} \setminus \{0\}$时，每个$S^{-1}(p)$都是$\mathbb{Q}$。

::: example ex:lclz-axes (两个坐标轴的局部环)
设$A = k[x, y]/(xy)$，这是两条坐标轴构成的环。在$\mathfrak{p} = (x, y - 1)$处，即$y$轴上远离原点的一点，$y \notin \mathfrak{p}$是$A_{\mathfrak{p}}$的单位。因此在那里$x = xy/y = 0$，并由@eq:lclz-quotient
$$ A_{\mathfrak{p}} \cong k[x, y]_{(x, y - 1)}/(x) \cong k[y]_{(y - 1)} , $$
这是直线在点$1$处的局部环。它是整环。在原点$\mathfrak{m} = (x, y)$处，$x$和$y$都保持非零，因为$A$中每个使$x$为零的非零元素都属于$(y) \subseteq \mathfrak{m}$。由于$xy = 0$，环$A_{\mathfrak{m}}$不是整环。局部化表明，两条分支只在原点相交。
:::

有限性条件也传递到局部化。如果$m_1, \dots, m_n$生成$M$，那么$m_1/1, \dots, m_n/1$生成$S^{-1}M$，因为$m/s = (1/s)(m/1)$。

::: proposition prop:lclz-noetherian (诺特环的局部化)
如果$A$是诺特环，则$S^{-1}A$也是诺特环。
:::

::: proof
设$J$是$S^{-1}A$的理想。$\iota^{-1}(J)$是$A$的理想，其生成元为$a_1, \dots, a_n$。由@lem:lclz-ideals，$J = S^{-1}(\iota^{-1}(J))$，所以$a_1/1, \dots, a_n/1$生成$J$。
:::

::: lean prop:lclz-noetherian
:::

所以$k[x, y]_{(x, y)}$、$\mathbb{Z}_{(p)}$，以及诺特环$A$的每个$A_f$都是诺特环。逆命题不成立：@exr:lclz-product-fields给出一个不是诺特环的环，尽管它在每个素理想处的局部化都是域。

::: check chk:lclz-modules
1. 求 $(\mathbb{Z}/12)_{(2)}$作为 $\mathbb{Z}$-模，以及 $\mathbb{Q} \otimes_{\mathbb{Z}} \mathbb{Z}/12$。
2. 由@eq:lclz-quotient求$(k[x]/(x^2 - x))_{(x)}$。
3. 令$N = (4)$和$P = (6)$是$M = \mathbb{Z}$中的理想。在素理想$(2)$处检验@prop:lclz-operations的第2部分。
:::
