---
title: 分裂
---

## 关于任意环的分裂引理

短正合序列$0 \to N \xrightarrow{f} M \xrightarrow{g} P \to 0$在$g$有右逆$s$，即满足$gs = \mathrm{id}_P$的同态时，称为分裂。A4证明了分裂引理（@thm:modh-split）：该序列分裂，当且仅当$f$有左逆，也当且仅当存在与各行映射相容的同构$N \oplus P \to M$。证明只用到和、核以及该行的正合性，从未做两个标量的乘法，所以对任意环上的左模逐字成立。最后一个条件可由短五引理直接得到。如果$s$存在，那么映射$h(n, p) = f(n) + s(p)$是从$0 \to N \to N \oplus P \to P \to 0$到给定序列的短正合序列映射，两端都是恒等映射。因此由@prop:exsq-short-five，$h$是同构。

## 不能分裂的序列

设$p$是素数。序列
$$ 0 \to \mathbb{Z}/p \xrightarrow{\ f\ } \mathbb{Z}/p^2 \xrightarrow{\ g\ } \mathbb{Z}/p \to 0, \qquad f(x) = px, \quad g(x) = x \bmod p, $$ {#eq:exsq-zp2}
是正合的：$f$是单射，$g$是满射，并且$\operatorname{im} f$和$\ker g$都是$p$的倍数。它不分裂。一个分裂$s$会把$1$送到某个元素$y$，且$py = s(p \cdot 1) = s(0) = 0$。在$\mathbb{Z}/p^2$中，满足$py = 0$的元素都是$p$的倍数，而$g$把它们送到$0$，不是$1$。另一种看法：分裂会给出$\mathbb{Z}/p^2 \cong \mathbb{Z}/p \oplus \mathbb{Z}/p$，但$\mathbb{Z}/p^2$有一个阶为$p^2$的元素，而$\mathbb{Z}/p \oplus \mathbb{Z}/p$没有。@fig:exsq-split比较了这两个阶为$4$的群。

::: figure fig:exsq-split {fig=a6-exsq-split width=0.9}
$\mathbb{Z}/2 \oplus \mathbb{Z}/2$的加法表，其中$ab$表示$(a, b)$；以及$\mathbb{Z}/4$的加法表，按$0, 2, 1, 3$的顺序。带底色的格子里，和落在前两个元素组成的子群中。画框的格子里是$x$在$1$之上的两个元素的$x + x$。左边画框的格子里是$(0, 0)$，所以序列分裂。右边画框的格子里是$2$，所以$1$上方的元素没有阶为$2$的，序列不分裂。
:::

## 在除环上每个序列都分裂

在域上，每个向量空间的短正合序列都分裂（A2，@prop:quo-split）。这个证明在除环上也成立。

::: proposition prop:exsq-division-ring-splits (除环上的序列分裂)
设$D$是一个除环。每一个左$D$-模的短正合序列$0 \to N \to M \xrightarrow{g} P \to 0$都分裂。
:::

::: proof
A2 中“每个向量空间都有基”(@thm:fld-basis-exists)的证明用到 Zorn 引理、求和以及非零标量的逆。它从未用到$ab = ba$，所以对左$D$-模也成立：$P$有基，因此$P$是自由的。以自由模结尾的短正合序列分裂(A4，@prop:modh-free-splits)，而且该证明对任意环也成立：对$P$的每个基向量$e_i$选取满足$g(m_i) = e_i$的$m_i$，并令$s(e_i) = m_i$。
:::

::: lean prop:exsq-division-ring-splits
:::

所以在除环上，每个子模都是直和因子。第 10 章表明，其所有模都具有这一性质的环恰好是半单环，例如$M_n(D)$和有限群的群代数$\mathbb{C}[G]$。在$\mathbb{Z}$上这一性质不成立，如@eq:exsq-zp2所示。

::: check chk:exsq-split
1. $0 \to \mathbb{Z}/2 \xrightarrow{f} \mathbb{Z}/6 \xrightarrow{g} \mathbb{Z}/3 \to 0$是否分裂，且$f(x) = 3x$、$g(x) = x \bmod 3$？如果分裂，给出$s$。
2. $0 \to 2\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$是否分裂？
3. 在$\mathbb{H}$上，左模$\mathbb{H}^2$具有子模$\mathbb{H} \cdot (1, i)$。求一个补模。
:::
