---
title: 乘积公式
---

对于$a, b \in \mathbb{Q}^\times$，在每个位置$v$处都有一个符号$(a, b)_v$。@fig:lhmk-product的表中列出了八对的符号。每一行中，符号$-1$的个数是$0$、$2$或$4$。

::: figure fig:lhmk-product {fig=t5-lhmk-product width=0.9}
符号$(a, b)_v$表示八对。填满的方框其值是$-1$。对这些对来说，其他位置的值都不是$-1$。每一行中填满的方框个数是偶数。
:::

::: theorem thm:lhmk-product-formula (乘积公式) {lean="none: the proof needs the formulas for the Hilbert symbol together with quadratic reciprocity, which this library has not stated yet"}
设$a, b \in \mathbb{Q}^\times$。那么除有限多个位置外，对所有位置$v$都有$(a, b)_v = 1$，且
$$ \prod_v (a, b)_v = 1 . $$ {#eq:lhmk-product-formula}
该乘积取遍所有素数和$v = \infty$。
:::

这就是**希尔伯特符号的乘积公式**。希尔伯特把它看作互反律的最好形式。@prop:padl-product的乘积公式$\prod_v \lvert x \rvert_v = 1$具有同样的形状。两者都表明，$\mathbb{Q}$的各局部并不相互独立。

::: proof
*有限性。* 若$p$是奇数，且不整除$a$和$b$的分子与分母，那么这两个数都是$\mathbb{Z}_p$的单位，并且由@eq:lqfm-odd可得$(a, b)_p = 1$。

*约化。* 在每个位置，符号对$a$和$b$都是乘性的（@thm:lqfm-symbol；在$\mathbb{R}$上，这一点从正负号可以明显看出）。所以@eq:lhmk-product-formula的两边都是乘性的，只需从$\mathbb{Q}^\times$的生成元集合$-1, 2, 3, 5, 7, \dots$中选取$a$和$b$。由@eq:lqfm-rules可知$(p, p)_v = (p, -1)_v$。因此除非$a = b = -1$，可以取$a \neq b$。在以下各情形中，我们列出符号可能取$-1$的位置。我们用到@thm:lqfm-formulas，其中$e(u) = \frac{u - 1}2$和$o(u) = \frac{u^2 - 1}8$。设$p$和$\ell$是不同的奇素数。

1. $(-1, -1)_v$在$v = \infty$处和$v = 2$处为$-1$，因为$e(-1)$是奇数。在其他所有位置，它为$1$。
2. 在每个位置都有$(-1, 2)_v = 1$，因为$z^2 = -x^2 + 2y^2$有零点$(1, 1, 1)$。
3. $(-1, p)_p = \left(\frac{-1}p\right)$和$(-1, p)_2 = (-1)^{e(p)} = (-1)^{(p - 1)/2}$。由@thm:qres-supplements的第一补充律，这两个符号相等。其他所有符号都是$1$。
4. $(2, p)_p = \left(\frac2p\right)$和$(2, p)_2 = (-1)^{o(p)} = (-1)^{(p^2 - 1)/8}$。由第二补充律，它们相等。
5. $(p, \ell)_p = \left(\frac\ell p\right)$、$(p, \ell)_\ell = \left(\frac p\ell\right)$和$(p, \ell)_2 = (-1)^{e(p)e(\ell)}$。其乘积是$1$乘以@thm:rcp-reciprocity。

在每种情形下，所有位置的乘积都是$1$。
:::

我们可以逆向理解这个证明。如果我们从别的来源已经知道@eq:lhmk-product-formula，那么情况 3 和情况 4 就是两条补充律，情况 5 就是互反律。因此乘积公式包含了高斯的三条定律，并且无需讨论模$4$或模$8$的情况。@fig:lhmk-reciprocity用两对素数说明了这一点。在类域论的证明中正是这样做的：T6 证明了每个数域的乘积公式，互反律随之得出。

::: figure fig:lhmk-reciprocity {fig=t5-lhmk-reciprocity width=0.95}
两个素数$p$和$\ell$的符号。位置$p$和$\ell$显示两个勒让德符号，位置$2$显示这两个素数是否都同余于$3$模$4$。左边是$3$和$7$，右边是$5$和$7$。填满的方框个数是偶数。
:::

::: example ex:lhmk-product (两个乘积)
1. 这一对$(6, 35)$。在$2$处：$6 = 2 \cdot 3$和$35 \equiv 3 \pmod 8$。所以$e(3)e(35) + o(35) = 1 + 1$是偶数，符号为$1$。在$3$处符号是$\left(\frac{35}3\right) = \left(\frac23\right) = -1$。在$5$处符号是$\left(\frac65\right) = 1$，在$7$处符号是$\left(\frac67\right) = \left(\frac{-1}7\right) = -1$。乘积是$1$。
2. 这一对$(-1, -21)$。在$\infty$、$2$、$3$和$7$处的四个符号都是$-1$。所以$x^2 + z^2 = -21y^2$在这四个位置都没有零点。
:::

::: corollary cor:lhmk-one-place (一个可以省去检查的位置) {lean="none: the proof needs the product formula for the Hilbert symbol, which this library has not stated yet"}
设$Q$是$\mathbb{Q}$上秩为$3$的形式。使$Q$在$\mathbb{Q}_v$中没有零点的位置$v$的个数有限且为偶数。若除了可能的一个位置外，$Q$在所有位置$v$的$\mathbb{Q}_v$中都有零点，那么它在这个位置也有零点。
:::

::: proof
由@thm:form-orthogonal-basis，我们可以取$Q = \langle a, b, c \rangle$。由@eq:lqfm-ternary可知，$Q$在$\mathbb{Q}_v$中没有零点，当且仅当$(-ac, -bc)_v = -1$。根据这个定理，这类位置的个数有限且为偶数。不超过$1$的偶数是$0$。
:::

所以在@sec:lhmk-opening中，位置$2$可以省去检查。我们也可以省去检查其他位置。对于$\langle 5, 7, -13 \rangle$，最简单的做法是检查$\infty$、$2$、$5$和$7$，而对$13$不作说明。

::: pitfall pit:lhmk-real-place (不要忘记实位置)
只对素数取乘积时，结果并不总是$1$。对于$(-1, -1)$，唯一取符号$-1$的素数是$2$。如果你数出二次曲线的坏素数个数为奇数，那么要么是算错了，要么这条二次曲线没有实点。另一个陷阱是素数$2$。它的符号不是勒让德符号，而且即使$a$和$b$都是奇数，它也可能为$-1$，例如在$(3, 7)_2$中。
:::

::: check chk:lhmk-product-formula
1. 计算$(10, 21)$的所有符号，并验证乘积公式。
2. 利用配对$(5, 103)$求$\left(\frac{5}{103}\right)$。
3. 一个圆锥曲线在$\mathbb{R}$和$\mathbb{Q}_p$处有定点，对所有$p \neq 2, 3$成立。关于位置$2$和$3$，你能说些什么？
:::
