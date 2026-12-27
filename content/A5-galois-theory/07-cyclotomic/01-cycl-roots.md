---
title: 一个域中的单位根
---

S23 曾把$\mathbb{C}$中的$n$次单位根画成正$n$边形的顶点。本节讨论任意域中的单位根。单位根的个数取决于特征，而它们构成的群总是循环群。

## 单位根构成的群

设 $F$ 是一个域，$n \geq 1$。在 $F$ 中，$n$次单位根是指满足 $a^n = 1$ 的元素 $a$。两个这样的元素的乘积和逆元仍然是 $n$次单位根，因此它们构成 $F^\times$ 的一个子群。

::: proposition prop:cycl-roots-cyclic (单位根构成一个循环群。)
设$F$为一个域，$n \geq 1$。$F$中的$n$次单位根构成一个循环群，阶整除$n$。

1. 若$F$的特征不整除$n$，且$x^n - 1$在$F$上分裂，则该群恰好有$n$个元素。
2. 若$F$的特征为$p$，且$n = p^k m$，其中$p \nmid m$，则$n$次单位根与$m$次单位根相同。
:::

::: proof
$x^n - 1$在$F$中的根至多有$n$个，因此它们构成$F^\times$的一个有限子群。由@prop:fab-field-cyclic可知它是循环群。设它的阶为$m$，$g$为生成元。则$g$的阶为$m$，且$g^n = 1$，所以$m \mid n$。

1. $x^n - 1$的导数是$nx^{n-1}$，且$n \neq 0$在$F$中成立。它唯一可能的根是0，而0不是$x^n - 1$的根。由@thm:sepn-multiple-root可知，$x^n - 1$没有重根。它在$F$上分裂，因此在$F$中有$n$个不同的根。
2. 由弗罗贝尼乌斯映射，$x^n - 1 = (x^m - 1)^{p^k}$在$F[x]$中成立。因此$a^n = 1$成立当且仅当$a^m = 1$成立。
:::

::: lean prop:cycl-roots-cyclic
:::

在$\mathbb{C}$中，该群由$\zeta_n = e^{2\pi i/n}$生成，它的元素是$\zeta_n^k$的幂，其中$0 \leq k < n$。在$\mathbb{F}_{13}$中，十二次单位根就是全部十二个非零元素，它们由2生成。在$\mathbb{F}_{13}$中，四次单位根是$1, 5, 12, 8$，即5的幂。在$\mathbb{R}$中，单位根只有$1$和$-1$，因为当$n \geq 3$时，$x^n - 1$在$\mathbb{R}$上分裂不了。

## 单位根的本原根

$n$次单位根$\zeta$在$F^\times$中的阶恰好为$n$时，称为本原$n$次单位根。这时$1, \zeta, \dots, \zeta^{n-1}$互不相同，并且它们就是$F$中全部的$n$次单位根。

假设特征不整除$n$，且$x^n - 1$在$F$上分裂。$n$次单位根构成的群是阶为$n$的循环群。由@cor:cos-generators知它有$\varphi(n)$个生成元，因此$F$恰好有$\varphi(n)$个本原$n$次单位根。若$\zeta$是其中之一，则其余的是$\zeta^a$，其中$\gcd(a, n) = 1$。

::: pitfall pit:cycl-char-p (特征p下没有本原p次单位根)
在特征$p$下，多项式$x^p - 1$等于$(x - 1)^p$，所以1是它唯一的根。特征为$p$的域没有本原$p$次单位根。计数公式$\varphi(n)$需要$p \nmid n$成立。
:::

每个$n$次单位根$a$都有某个阶$d$，并且$d$整除$n$。这时$a$是本原$d$次单位根。于是$n$次单位根分成若干类，$n$的每个因数$d$对应一类。在$\mathbb{C}$中，当$n = 12$时，这些类分别有$\varphi(1), \varphi(2), \varphi(3), \varphi(4), \varphi(6), \varphi(12) = 1, 1, 2, 2, 2, 4$个元素。它们的和是12，正如@prop:cos-phi-sum所说。

## 分圆域

::: definition def:cycl-cyclotomic-field (分圆域)
设 $n \geq 1$，且 $\zeta_n = e^{2\pi i/n}$。阶为 $n$ 的**分圆域**是 $\mathbb{Q}(\zeta_n) \subset \mathbb{C}$。
:::

::: lean def:cycl-cyclotomic-field
:::

这个名字意为“圆周分割”，因为根$\zeta_n^k$把单位圆分成$n$段相等的弧。每个$x^n - 1$的根都是$\zeta_n$的幂，所以$\mathbb{Q}(\zeta_n)$是$x^n - 1$在$\mathbb{Q}$上的分裂域。多项式$x^n - 1$是可分离的，所以由@thm:ftgt-galois-equiv知，$\mathbb{Q}(\zeta_n)$在$\mathbb{Q}$上是伽罗瓦扩张。任何本原$n$次单位根$\zeta$都生成同一个域，因为$\zeta_n$是$\zeta$的幂。

::: example ex:cycl-small-fields (最初的几个分圆域)
1. $\mathbb{Q}(\zeta_1) = \mathbb{Q}(\zeta_2) = \mathbb{Q}$，因为$\zeta_1 = 1$和$\zeta_2 = -1$。
2. $\zeta_3 = (-1 + \sqrt{-3})/2$，所以 $\mathbb{Q}(\zeta_3) = \mathbb{Q}(\sqrt{-3})$。
3. $\zeta_4 = i$，所以 $\mathbb{Q}(\zeta_4) = \mathbb{Q}(i)$。
4. $\zeta_6 = -\zeta_3^2$且$\zeta_3 = \zeta_6^2$，所以$\mathbb{Q}(\zeta_6) = \mathbb{Q}(\zeta_3)$。一般地，当$n$是奇数时，$-\zeta_n$是本原$2n$次单位根，所以$\mathbb{Q}(\zeta_{2n}) = \mathbb{Q}(\zeta_n)$。
5. 所以$\zeta_8 = (1 + i)/\sqrt 2$和$\zeta_8 + \zeta_8^{-1} = \sqrt 2$，以及$\zeta_8^2 = i$。$\mathbb{Q}(\zeta_8) = \mathbb{Q}(i, \sqrt 2)$。
:::

例中的次数分别是 1、2、2、2 和 4，每种情况下次数都等于 $\varphi(n)$。@sec:cycl-irreducible证明了，对每个$n$，都有$[\mathbb{Q}(\zeta_n) : \mathbb{Q}] = \varphi(n)$。

::: check chk:cycl-roots
1. 列出$\mathbb{C}$中的八次本原单位根，以及$\mathbb{F}_{13}$中的四次本原单位根。
2. 当$n = 8$、$n = 12$和$n = 17$时，$\mathbb{F}_{17}$中分别含有多少个$n$次单位根？
3. 证明 $\mathbb{Q}(\zeta_{10}) = \mathbb{Q}(\zeta_5)$。
:::
