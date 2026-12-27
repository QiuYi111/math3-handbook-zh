---
title: 一般多项式
---

像卡尔丹公式这样的公式把多项式的系数当作字母。它对所有三次方程都成立，因为对系数为不定元的三次方程也成立。本节把这个三次方程以及它在每个次数下的类比都构造成一个域扩张，并计算它的伽罗瓦群。

## 根作为不定元

设$K$为一个域，设$t_1, \dots, t_n$为不定元。用$F = K(t_1, \dots, t_n)$表示这些不定元的有理函数域。回顾@def:splf-symmetric的初等对称多项式：
$$ e_1 = \sum_i t_i , \quad e_2 = \sum_{i < j} t_it_j , \quad \dots , \quad e_n = t_1t_2 \cdots t_n . $$
设$E = K(e_1, \dots, e_n)$，是$F$的一个子域。多项式
$$ f = (x - t_1)(x - t_2) \cdots (x - t_n) = x^n - e_1x^{n-1} + e_2x^{n-2} - \dots + (-1)^ne_n $$
其系数在$E$中，其根$t_1, \dots, t_n$在$F$中。@fig:quin-general展示了$n = 3$时的这两个域。

::: figure fig:quin-general {fig=a5-quin-general width=0.9}
一般三次方程。左图：域$F = K(t_1, t_2, t_3)$在$E = K(e_1, e_2, e_3)$上的扩张，次数为$3! = 6$。右图：$S_3$的六个元素通过置换三角形的顶点$t_1, t_2, t_3$来作用于$F$。每个元素都固定$e_1 = t_1 + t_2 + t_3$、$e_2 = t_1t_2 + t_1t_3 + t_2t_3$和$e_3 = t_1t_2t_3$。
:::

每个$\pi \in S_n$置换这些不定元，从而给出$K[t_1, \dots, t_n]$在$K$上的一个环自同构。由$\pi(p/q) = \pi(p)/\pi(q)$可将其延拓到分数域。因此，$S_n$通过$K$上的自同构作用于$F$，且其中每个自同构都固定每个$e_i$。$\pi \neq 1$的自同构会移动某个$t_i$，因此该作用是忠实的。

::: theorem thm:quin-general-group (一般多项式的群) {lean="none: Mathlib does not compute the Galois group of the general polynomial over the field of symmetric functions, and the computation is left to a later pass"}
设$K$为一个域，$F = K(t_1, \dots, t_n)$和$E = K(e_1, \dots, e_n)$。则：

1. $F$是$f = \prod_i (x - t_i)$在$E$上的分裂域；
2. $E$是固定域$F^{S_n}$，且$[F : E] = n!$，$\operatorname{Gal}(F/E) = S_n$，通过所有置换作用于根$t_1, \dots, t_n$；
3. $e_i$在$K$上代数无关：若$q \in K[y_1, \dots, y_n]$且$q(e_1, \dots, e_n) = 0$，则$q = 0$。
:::

::: proof
1. $f$的根是$t_1, \dots, t_n$，它们经由$K$在$F$上生成，因此在$E$上也生成。所以$F$是$f$在$E$上的分裂域，并由@prop:splf-degree-bound得到$[F : E] \leq n!$。第2部分表明等号成立。

2. 群$S_n$忠实地作用于$F$，因此它是$F$的一个有限自同构群。设$F^{S_n}$为它的固定域。由阿廷定理（@thm:ftgt-artin），$[F : F^{S_n}] = n!$和$\operatorname{Gal}(F/F^{S_n}) = S_n$。每个$e_i$都被$S_n$固定，所以$E \subseteq F^{S_n}$。由塔律，
$$ n! \geq [F : E] = [F : F^{S_n}]\,[F^{S_n} : E] = n!\,[F^{S_n} : E] . $$
所以 $[F^{S_n} : E] = 1$，也就是 $E = F^{S_n}$，和 $[F : E] = n!$。然后 $\operatorname{Gal}(F/E) = S_n$。

3. 这是@thm:splf-symmetric-fundamental中的唯一性。多项式$0 \in K[t_1, \dots, t_n]$是对称的，它等于$0(e_1, \dots, e_n)$和$q(e_1, \dots, e_n)$，所以$q = 0$。
:::

第二部分包含一个关于有理函数的命题。在$t_1, \dots, t_n$中，在每一种置换下都保持不变的有理函数，是$e_1, \dots, e_n$中的有理函数。对称多项式基本定理对多项式给出了同样的结论，第三部分就源于这个定理。

## 一般多项式

第三部分指出，$f$的系数表现得像独立的字母。所以，以字母为系数的多项式具有相同的伽罗瓦群。

::: definition def:quin-general-polynomial (一般多项式)
设 $K$ 是一个域，$s_1, \dots, s_n$ 是不可约元。次数为 $n$ 的 $K$ 上的**一般多项式**是
$$ g = x^n - s_1x^{n-1} + s_2x^{n-2} - \dots + (-1)^ns_n $$
它是$K(s_1, \dots, s_n)[x]$中的多项式。
:::

::: lean def:quin-general-polynomial
:::

由@thm:quin-general-group的第3部分可知，满足$s_i \mapsto e_i$的环同态$K[s_1, \dots, s_n] \to K[e_1, \dots, e_n]$是满射，且核为0。它是同构，因此可以扩充为域的同构$K(s_1, \dots, s_n) \to E$，把$g$映到$f$。根据分裂域的唯一性（@thm:splf-uniqueness），一般多项式$g$在$K(s_1, \dots, s_n)$上的伽罗瓦群是$S_n$。它的根是$n$个新元素$t_1, \dots, t_n$，它们的每个排列都是自同构。

对于$n = 2$这是二次公式。域$E(\sqrt{\Delta})$与$\Delta = (t_1 - t_2)^2 = e_1^2 - 4e_2$是整个$F$，因为$t_1 = (e_1 + \sqrt\Delta)/2$。对于$n = 3$群$S_3$是可解的，具有链$S_3 \supset A_3 \supset 1$，且@thm:kumm-cubic遵循这条链。

::: pitfall pit:quin-specialize (特殊化后，群可以变小)
把字母$s_i$换成数，群可能会变小。一般二次多项式的群是$S_2$，但$x^2 - 3x + 2 = (x - 1)(x - 2)$在$\mathbb{Q}$上的群是平凡群。关于一般多项式的定理讲的是用字母$s_i$表示的公式，而不是每个系数为数的多项式。
:::

::: check chk:quin-general
1. 对于$n = 3$，将$t_1^2 + t_2^2 + t_3^2$表示为关于$e_1, e_2, e_3$的多项式。
2. 哪个$S_3$的子群固定了$\delta = (t_1 - t_2)(t_1 - t_3)(t_2 - t_3)$？$E(\delta)$对$E$的次数是多少？
3. 为何@thm:quin-general-group的证明需要阿廷定理而非伽罗瓦理论的基本定理？
:::
