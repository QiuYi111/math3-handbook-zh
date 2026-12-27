---
title: 判别式与特征
---

**二次域**就是次数为$2$的数域$K$。它恰为某个无平方因子的整数$m \neq 0, 1$对应的$\mathbb{Q}(\sqrt m)$。当$m > 0$时，它叫**实二次域**；当$m < 0$时，它叫**虚二次域**。在本节，一个整数就足以确定这个域，而$p$的一个函数就说明了素数如何分裂。

## 判别式命名了数域

由@ex:nfld-quadratic可知，$\mathbb{Q}(\sqrt m)$的整数具有以$1, \omega$为基，对$m \equiv 2, 3 \pmod 4$的范数为$\omega = \sqrt m$，对$m \equiv 1 \pmod 4$的范数为$\omega = (1 + \sqrt m)/2$。因此判别式是
$$ d = \begin{cases} 4m & \text{if } m \equiv 2, 3 \pmod 4, \\ m & \text{if } m \equiv 1 \pmod 4. \end{cases} $$ {#eq:qfld-disc}

::: definition def:qfld-fundamental (基本判别式)
**基本判别式**是二次域的判别式。因此它是一个整数$d \neq 1$，分为两类：要么$d \equiv 1 \pmod 4$无平方因子，要么$d = 4m$且$m$无平方因子、$m \equiv 2, 3 \pmod 4$。
:::

::: lean def:qfld-fundamental
:::

在两种情况下都有$K = \mathbb{Q}(\sqrt d)$，因此$d$决定$K$。我们还有
$$ \mathcal{O}_K = \Bigl\{ \frac{x + y\sqrt d}{2} : x, y \in \mathbb{Z},\ x - dy \text{ even} \Bigr\} , \qquad \operatorname{N}\Bigl(\frac{x + y\sqrt d}{2}\Bigr) = \frac{x^2 - dy^2}{4} . $$ {#eq:qfld-integers}
离$0$最近的基本判别式是下方的$-3, -4, -7, -8, -11$和上方的$5, 8, 12, 13, 17$。数$-12$和$-16$不在列表中。它们是较小环$\mathbb{Z}[\sqrt{-3}]$和$\mathbb{Z}[2i]$的判别式。

基本判别式可以分解。对于每个奇素数$q$，*素判别式*是$-4$、$8$、$-8$和$q^* = (-1)^{(q-1)/2}q$，使得$q^* \equiv 1 \pmod 4$。

::: lemma lem:qfld-prime-discriminants (素数判别式) {lean="none: Mathlib has no factorization of a fundamental discriminant into prime discriminants"}
设$t$为整除基本判别式$d$的素数个数。则$d = d_1 \cdots d_t$，其中素判别式$d_i$两两互素，且该分解除顺序外唯一。
:::

::: proof
奇素数$q \mid d$对应的因子必须是$q^*$。设$e$为这些$q^*$的乘积，则$e \equiv 1 \pmod 4$。若$d$为奇数，则$d = \pm e$，且两者模$4$都等于$1$，所以$d = e$。若$d = 4m$且$m \equiv 3 \pmod 4$，则$m = \pm e$，所以$m = -e$且$d = -4e$。若$d = 4m$且$m$为偶数，则$m = \pm 2e$且$d = \pm 8e$。因此，对于素数$2$，恰好有一个因子符合。
:::

例如 $-20 = (-4) \cdot 5$、$-56 = (-7) \cdot 8$、$-84 = (-4)(-3)(-7)$ 和 $40 = 5 \cdot 8$。

## 这个字符

由@prop:ramk-quadratic可知，当$p \mid d$时，素数$p$在$K$中分歧；否则它分裂或惰性。我们说$p$*分裂*，是指$p\mathcal{O}_K = \mathfrak{p}\mathfrak{p}'$且$\mathfrak{p} \neq \mathfrak{p}'$。

::: definition def:qfld-character (二次域的特征)
判别式为$d$的二次域的**特征**，是定义在正整数上的函数$\chi_d$，满足$\chi_d(1) = 1$和$\chi_d(nn') = \chi_d(n)\chi_d(n')$，且对素数$p$取值为
$$ \chi_d(p) = \begin{cases} 1 & \text{if } p \text{ splits in } K, \\ -1 & \text{if } p \text{ is inert}, \\ 0 & \text{if } p \text{ is ramified}. \end{cases} $$
它也称为$d$的**克罗内克符号**。
:::

::: lean def:qfld-character
:::

这个定义逐个考察素数。互反律把它变成一张表。对于素判别式，我们用雅可比符号定义正整数$n$上的函数$\nu$：
$$ \nu_{q^*}(n) = \left(\frac{n}{q}\right), \qquad \nu_{-4}(n) = \left(\frac{-1}{n}\right), \quad \nu_8(n) = \left(\frac{2}{n}\right), \quad \nu_{-8}(n) = \left(\frac{-2}{n}\right) , $$ {#eq:qfld-prime-characters}
其中后三个对奇数$n$定义，对偶数$n$取$0$。它们都是乘性的。由@prop:rcp-jacobi-rules可知，$\nu_{q^*}(n)$只取决于$n$模$q$。值$\nu_{-4}(n)$在$n \equiv 1$时为$1$，在$n \equiv 3 \pmod 4$时为$-1$。函数$\nu_8$在模$8$的类$1, 7$上取$1$，$\nu_{-8}$在类$1, 3$上取$1$。在其余奇类上，它们取$-1$。

::: theorem thm:qfld-character (该字符是周期性的) {lean="none: the theorem is stated through prime discriminants, which Mathlib does not have"}
设$d = d_1 \cdots d_t$为基本判别式，其素判别式为 d_1, ..., d_t。则对所有$n \geq 1$，
$$ \chi_d(n) = \nu_{d_1}(n) \cdots \nu_{d_t}(n) . $$ {#eq:qfld-character-product}
所以$\chi_d(n)$只取决于$n$模$\lvert d \rvert$，并且当且仅当$\gcd(n, d) > 1$时它为$0$。对于正整数$n$和$n'$，若$n + n' \equiv 0 \pmod{\lvert d \rvert}$，则当$d > 0$时$\chi_d(n') = \chi_d(n)$，当$d < 0$时$\chi_d(n') = -\chi_d(n)$。
:::

::: proof
@eq:qfld-character-product两边都是乘性函数，在$n = 1$处为$1$。因此只需考虑一个素数$n = p$。若$p \mid d$，则两边均为$0$。

设$p \nmid d$为奇数。则$p$分裂当且仅当$d$是模$p$的平方。所以$\chi_d(p)$就是勒让德符号$\left(\frac dp\right) = \prod_i \left(\frac{d_i}{p}\right)$。对于$d_i = -4, 8, -8$，因子是$\left(\frac{-1}{p}\right)$、$\left(\frac{2}{p}\right)$或$\left(\frac{-2}{p}\right)$，因为$4$是平方。对于$d_i = q^*$，我们用@thm:rcp-jacobi-reciprocity和$\left(\frac{-1}{p}\right) = (-1)^{(p-1)/2}$：
$$ \left(\frac{q^*}{p}\right) = \left(\frac{-1}{p}\right)^{(q-1)/2}\left(\frac qp\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}\left(\frac qp\right) = \left(\frac pq\right) . $$
每种情况下的因数都是 $\nu_{d_i}(p)$。

设$p = 2$，且$d$为奇数。则$2$在$d \equiv 1 \pmod 8$时分裂，在$d \equiv 5 \pmod 8$时为惰性。第一种情形$\lvert d \rvert \equiv \pm 1 \pmod 8$，第二种情形$\lvert d \rvert \equiv \pm 3 \pmod 8$。所以$\chi_d(2)$是雅可比符号$\left(\frac{2}{\lvert d \rvert}\right) = \prod_{q \mid d}\left(\frac 2q\right) = \prod_i \nu_{d_i}(2)$。这证明了@eq:qfld-character-product。

函数$\nu_{d_i}(n)$只取决于$n$模$\lvert d_i \rvert$，并且当且仅当$\gcd(n, d_i) > 1$时它为$0$，所以第二个结论成立。对于最后一个结论，设$n + n'$是$\lvert d \rvert$的倍数。则$\nu_{q^*}(n') = \left(\frac{-1}{q}\right)\nu_{q^*}(n)$，其符号等于$q^*$的符号。由模$4$和$8$的表格可知，当$\nu_{-4}$和$\nu_{-8}$时符号为$-1$，当$\nu_8$时符号为$1$。所以它总是$d_i$的符号，这些符号的乘积是$d$的符号。
:::

从现在开始，我们用 $\chi_{d_i}$ 表示 $\nu_{d_i}$。这与 @def:qfld-character 一致，因为对于 $t = 1$，定理指出 $\chi_{d_1} = \nu_{d_1}$。所以 $\chi_d = \chi_{d_1} \cdots \chi_{d_t}$。

::: example ex:qfld-chi-23 (域 $\mathbb{Q}(\sqrt{-23})$)
这里$\chi_{-23}(n) = \left(\frac{n}{23}\right)$。该值在模$23$的平方类$1, 2, 3, 4, 6, 8, 9, 12, 13, 16, 18$上为$1$。所以$2$、$3$和$13$分裂，$5$和$7$惰性，$23$分歧。素数$47 \equiv 1$分裂，素数$1009 = 43 \cdot 23 + 20$惰性。在@fig:qfld-character中，点$n$和$23 - n$符号相反，因为$d < 0$。
:::

::: figure fig:qfld-character {fig=t2-qfld-character width=0.62}
$\chi_{-23}$在模$23$的剩余类上的取值，从顶部的$0$开始顺时针排列。实心点取值为$1$，空心点取值为$-1$，位于$0$处的叉号取值为$0$。虚线连接$n$和$23 - n$，对应$n = 1, 2, 3$。
:::

::: pitfall pit:qfld-kronecker (质数 2)
对于奇素数$p$，可以通过问“$d$是否是模$p$的平方？”来判断分裂。对于$p = 2$，这个问题没有用，因为每个整数都是模$2$的平方。素数$2$在$d$模$8$等于$1$时分裂。对于$d = -23 \equiv 1 \pmod 8$它分裂，对于$d = -19 \equiv 5 \pmod 8$它是惰性的。
:::

::: check chk:qfld-character
1. $-24$、$-28$、$-36$、$21$、$45$ 和 $60$ 中哪些是基本判别式？对应的数域是什么？
2. 将$-24$、$60$和$-104$表示为素判别式的乘积。
3. $2$、$3$和$11$如何分裂于$\mathbb{Q}(\sqrt{10})$？对于哪些模$40$的剩余类，素数会在其中分裂？
:::
