---
title: 提升一个因式分解
---

多项式的一个根$a$对应一个因式$x - a$。所以关于因式的引理也包含了关于根的引理。我们来试一个模$5$没有根的多项式。

::: example ex:lhen-quartic (模 5 的幂下的四次多项式)
设$f(x) = x^4 + 1$是$\mathbb{Z}_5$上的多项式。模$5$的平方有$0, 1, 4$和$f(x) \equiv (x^2 + 2)(x^2 + 3)$。这两个因式互素。我们寻找模$25$的因式分解，并设
$$ g = x^2 + 2 + 5s , \qquad h = x^2 + 3 + 5t . $$
于是$gh \equiv x^4 + 5(1 + s + t)x^2 + 6 + 5(3s + 2t) \pmod{25}$。它恰好等于$x^4 + 1$，当且仅当$s + t \equiv -1$且$3s + 2t \equiv -1 \pmod 5$。解为$s = 1$，$t = 3$，所以
$$ x^4 + 1 \equiv (x^2 + 7)(x^2 + 18) \pmod{25} . $$
这两个条件是线性的，且方程组的行列式模$0$不为$5$。这正是因式必须互素的原因。下一步使用同一个方程组，只是右边不同。如此无限进行，得到$x^4 + 1 = (x^2 + i)(x^2 - i)$，其中含$-1$的平方根
$$ i = 2 + 1 \cdot 5 + 2 \cdot 5^2 + 1 \cdot 5^3 + 3 \cdot 5^4 + \cdots \in \mathbb{Z}_5 . $$ {#eq:lhen-i}
@fig:lhen-lift中的表格显示了每一步后的数字。
:::

::: figure fig:lhen-lift {fig=t5-lhen-lift width=0.9}
$x^4 + 1$在$\mathbb{Z}_5$上的两个因式的常数项，以及每一步后它们以$5$为底的各位数字。每做一步，每个因式就多确定一位数字，之前确定的数字不变。
:::

若$K$的取值群是稠密的，就没有一致化元，也没有下一位数字。下面的证明用第一个误差的一个系数代替$\pi$。这个想法使离散取值群不再必要。

::: theorem thm:lhen-factorization (因式分解的亨塞尔引理) {lean="none: Mathlib has Hensel's lemma for roots, but not for factorizations"}
设$K$是完备的，且$f \in \mathcal{O}[x]$满足$\bar f \neq 0$。设在$k[x]$中有$\bar f = g_1h_1$，其中$g_1, h_1$是互素的多项式。则存在$g, h \in \mathcal{O}[x]$，使得
$$ f = gh , \qquad \bar g = g_1 , \qquad \bar h = h_1 , \qquad \deg g = \deg g_1 . $$ {#eq:lhen-factorization}
若$g_1$是首一的，则满足$g$为首一的那一对是唯一的。
:::

这是**因式分解的亨塞尔引理**。$h$的次数是$\deg f - \deg g$，它可能大于$\deg h_1$。我们不能要求两个因式都保持次数，因为$\bar f$的次数可能小于$f$。

::: proof
*计划。* 从任意提升$g_0, h_0$开始，把$c$取为两个误差中绝对值最大的系数。然后把因式模$c^2, c^3, \dots$逐步改进。每一步解一个模$c$的线性方程。唯一性见下方的@cor:lhen-unique-factors。

*开始。* 设$m = \deg g_1$，$d = \deg f$。把$g_1$的首项系数移到$h_1$上，并假设$g_1$是首一的。最后再把它的提升移回去。于是$\deg h_1 = \deg \bar f - m \leq d - m$。选取$g_0, h_0 \in \mathcal{O}[x]$，使其约化分别为$g_1$和$h_1$，其中$g_0$是次数为$m$的首一多项式，且$\deg h_0 \leq d - m$。由于$g_1$和$h_1$互素，存在$a, b \in \mathcal{O}[x]$使得$\bar ag_1 + \bar bh_1 = 1$。下列多项式的系数
$$ f - g_0h_0 \qquad \text{and} \qquad ag_0 + bh_0 - 1 $$ {#eq:lhen-errors}
落在$\mathfrak{m}$中。设$c$是其中绝对值最大的一个。若$c = 0$，则$f = g_0h_0$，问题得证。否则$0 < \lvert c \rvert < 1$。对多项式来说，模$c^n$同余，就是指差的所有系数都属于$c^n\mathcal{O}$。因此$f \equiv g_0h_0$，且$ag_0 + bh_0 \equiv 1 \pmod c$。

*一步。* 设$n \geq 1$，并设$g, h$满足$f \equiv gh \pmod{c^n}$、$g \equiv g_0$和$h \equiv h_0 \pmod c$，其中$g$是次数为$m$的首一多项式，且$\deg h \leq d - m$。我们寻找$u, w \in \mathcal{O}[x]$，满足$\deg u < m$和$\deg w \leq d - m$，使得$g + c^nu$和$h + c^nw$模$c^{n + 1}$正确。写$f - gh = c^nr$，其中$r \in \mathcal{O}[x]$，$\deg r \leq d$。我们有
$$ f - (g + c^nu)(h + c^nw) = c^n(r - gw - hu) - c^{2n}uw , $$
所以只要 $g_0w + h_0u \equiv r \pmod c$ 即可。

把$1 \equiv ag_0 + bh_0$乘以$r$，并把$br$除以首一多项式$g_0$。这样得到$br = sg_0 + u$，其中$\deg u < m$，并且
$$ r \equiv arg_0 + brh_0 = (ar + sh_0)g_0 + uh_0 \pmod c . $$ {#eq:lhen-step}
设$w$为多项式$ar + sh_0$去掉系数属于$c\mathcal{O}$的项后得到的多项式。则$g_0w + h_0u \equiv r \pmod c$成立。多项式$r - h_0u$的次数至多为$d$。由于$g_0$是首一多项式，$g_0w$与$w$具有相同的最高次项系数，而该系数不属于$c\mathcal{O}$。因此$\deg w \leq d - m$成立。

*极限。* 从$g_0, h_0$开始，对$n = 1, 2, \dots$重复上述步骤。第$n$步之后的因式与这一步之前的因式相差$c^n$的倍数。次数有界，$\lvert c \rvert^n \to 0$，且$K$是完备的，所以系数收敛。环$\mathcal{O}$在$K$中是闭的。极限$g, h \in \mathcal{O}[x]$对所有$n$都满足$f \equiv gh \pmod{c^n}$，所以$f = gh$。它们的约化是$g_1, h_1$，且$g$是次数为$m$的首一多项式。
:::

对于离散的取值群，我们也可以取$c = \pi$。对于稠密的取值群，不存在最大的$\lvert c \rvert < 1$，但两个多项式只有有限个系数，这就够了。

## 互素因式

定理中的因式在$K$上不只是互素，还生成$\mathcal{O}[x]$的单位理想。为此我们需要结式。若$g$是环$A$上次数为$m$的首一多项式，则$A[x]/(g)$是以$1, x, \dots, x^{m - 1}$为基的自由$A$-模。我们定义
$$ \operatorname{Res}(g, h) = \det\bigl( A[x]/(g) \to A[x]/(g) , \; r \mapsto hr \bigr) . $$ {#eq:lhen-resultant}
当$A = K$且$g = \prod(x - \alpha_i)$定义在代数闭包上时，这个行列式等于$\prod h(\alpha_i)$，因为$h(\alpha_i)$是该映射的特征值（计重数）。所以它与@def:splf-resultant一致。当$m = 0$时，行列式为$1$。

::: lemma lem:lhen-coprime (互素的约化) {lean="none: Mathlib has the resultant, but not its link with coprime reductions over a local ring"}
设$A$是一个交换局部环，其极大理想为$\mathfrak{m}$，剩余域为$k$。设$g, h \in A[x]$，其中$g$是首一多项式。其约化形式$\bar g, \bar h$在$k[x]$中互素，当且仅当$\operatorname{Res}(g, h)$是$A$中的单位。此时存在$a, b \in A[x]$，使得$ag + bh = 1$成立。
:::

::: proof
$\operatorname{Res}(g, h)$的约化是$\operatorname{Res}(\bar g, \bar h)$。它不为$0$恰好等价于：乘以$\bar h$在$k[x]/(\bar g)$上是双射，即$\bar h$模$\bar g$是单位。$A$中的元素是单位，当且仅当它的约化不为$0$。若行列式是单位，则乘以$h$在$A[x]/(g)$上是双射，因此在该环中存在某个$b$，使得$bh = 1$。
:::

::: corollary cor:lhen-unique-factors (只有一个提升) {lean="none: the proof needs the lemma on coprime reductions, which this library has not stated yet"}
设$A$是交换局部环，设$A[x]$中有$f = gh = g'h'$，其中$g, g'$是首一的。若$\bar g = \bar g'$且$\bar h = \bar h'$，并且$\bar g, \bar h$互素，则$g = g'$且$h = h'$。
:::

::: proof
多项式$\bar g$和$\bar h'$互素。由@lem:lhen-coprime可知存在$a, b$，满足$ag + bh' = 1$。因此$g' = ag g' + bh'g' = g(ag' + bh)$成立。首一多项式$g$和$g'$次数相同，所以$g = g'$。于是$g(h - h') = 0$，其中$g$为首一多项式，且$h = h'$。
:::

这完成了@thm:lhen-factorization的证明。该推论不需要完备性，对环$\mathcal{O}/\pi^n$也成立。因此，@fig:lhen-lift中的各位数字是被确定的：$x^4 + 1$模$5^n$在给定约化下分解为首一因子，且只有这一种方式。

::: example ex:lhen-cubic-first (三次情形的第一步)
在$\mathbb{Z}_2$上，多项式$P(x)$由@eq:lhen-cubic给出，其约化为$x^2 \cdot (x + 1)$，且因子互素。因此有$P(x) = Q(x)(x - \xi)$，其中$\xi \equiv 1 \pmod 2$，且$Q(x) \equiv x^2$为首一多项式。将@eq:lhen-cubic-split和@cor:lhen-unique-factors应用于$\mathbb{Z}/8$，得到
$$ Q(x) \equiv x(x + 2) , \qquad \xi \equiv 1 \pmod 8 . $$ {#eq:lhen-cubic-q}
进一步得到$Q(x) \equiv x^2 + 170x + 56$和$\xi \equiv 169 \pmod{256}$。该定理没有说明$Q(x)$的因子，因为$x^2$不是非常数互素多项式的乘积。$Q(x)$的两个根需要@sec:lhen-several。
:::

::: pitfall pit:lhen-degree (另一个因子可能变大)
设$f(x) = 5x^2 + x + 1$在$\mathbb{Z}_5$上。其约化为$x + 1$，次数为$1$。取$g_1 = x + 1$和$h_1 = 1$，定理给出$f = gh$，其中$g$是次数为$1$的首一多项式。因子$h$约化为$1$，但次数为$1$，首项系数为$5$。因此$f(x)$在$\mathbb{Z}_5$中有一个根，另一个根的绝对值为$5$。若要求$\deg h = \deg h_1$，则不存在这样的因式分解。
:::

::: check chk:lhen-factorization
1. 继续@ex:lhen-quartic：求$x^4 + 1$模$125$的因式分解。
2. @thm:lhen-factorization对$f(x) = x^2 - 6$在$\mathbb{Z}_5$上的因式分解是什么？对$x^2 - 5$呢？
3. 如果$g_1$是常数，该定理说明什么？
:::
