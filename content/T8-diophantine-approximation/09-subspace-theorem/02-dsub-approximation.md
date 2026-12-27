---
title: 用一个分母的有理数进行逼近
---

子空间定理回答了@sec:dgeo-systems中关于代数数的两个问题。狄利克雷定理（@thm:dgeo-dirichlet）对每个点都给出一定程度的逼近。对代数数来说，不存在好得多的逼近。全节中，$\alpha = (\alpha_1, \dots, \alpha_n)$是一个坐标为实代数数的点，$\lVert t\rVert$是$t$到最近整数的距离。

## 一个分母

::: corollary cor:dsub-simultaneous (同时逼近) {lean="none: rests on the subspace theorem, which is not in Mathlib"}
设$1, \alpha_1, \dots, \alpha_n$在$\mathbb{Q}$上线性无关，且设$\delta > 0$。则仅有有限个整数$q \geq 1$满足
$$ q^{1+\delta}\,\lVert q\alpha_1\rVert\cdots\lVert q\alpha_n\rVert < 1 . $$ {#eq:dsub-simultaneous}
:::

::: proof
设$p_i$为最接近$q\alpha_i$的整数，并设$x = (q, p_1, \dots, p_n) \in \mathbb{Z}^{n+1}$。取$n + 1$个线性型$L_0(x) = x_0$和$L_i(x) = \alpha_ix_0 - x_i$（$1 \leq i \leq n$）。它们的矩阵是三角矩阵，对角元为$1, -1, \dots, -1$，因此它们线性无关。取$A = 1 + \max_i\lvert\alpha_i\rvert$，则$\lvert p_i\rvert \leq q\lvert\alpha_i\rvert + \frac12$，所以$\lvert x\rvert \leq Aq$，且
$$ \lvert L_0(x)\cdots L_n(x)\rvert = q\,\lVert q\alpha_1\rVert\cdots\lVert q\alpha_n\rVert < q^{-\delta} \leq A^\delta\lvert x\rvert^{-\delta} . $$
当$\lvert x\rvert > A^2$时，右边小于$\lvert x\rvert^{-\delta/2}$。由@thm:dsub-subspace（取$\frac\delta2$），所有这些点$x$都落在有限多个真子空间中。

设$a_0x_0 + a_1x_1 + \dots + a_nx_n = 0$为其中之一，其整数$a_i$并非全为$0$。则$a_0q + \sum a_ip_i = 0$，所以
$$ q\,(a_0 + a_1\alpha_1 + \dots + a_n\alpha_n) = \sum_{i=1}^na_i(q\alpha_i - p_i) . $$
左边的因子不为$0$，因为$1, \alpha_1, \dots, \alpha_n$线性无关。右边的绝对值至多为$\frac12\sum\lvert a_i\rvert$。因此$q$在每个子空间中有界，而每个$q$对应一个点$x$。
:::

该推论依赖于有$n + 1$个变量的@thm:dsub-subspace。因此它对$n \leq 2$已获证明：当$n = 1$时就是罗特定理，当$n = 2$时它依赖于@thm:dsub-three。当$n \geq 3$时它依赖于已陈述的部分。施密特于1970年证明了它（@schmidt1970），比一般定理早两年。

用@def:dgeo-exponents的记号，该推论说$\lambda(\alpha) = \frac1n$：如果所有$\lVert q\alpha_i\rVert$都小于$q^{-1/n-\delta}$，则$q\prod\lVert q\alpha_i\rVert < q^{-n\delta}$，即@eq:dsub-simultaneous，其中$n\delta$对应$\delta$。狄利克雷定理表明，不允许取$\delta = 0$：由@cor:dgeo-infinitely-many，有无穷多个$q$满足$\lVert q\alpha_i\rVert < q^{-1/n}$，从而$q\prod\lVert q\alpha_i\rVert < 1$。

::: example ex:dsub-two-roots (数$\sqrt2$和$\sqrt3$)
设$\alpha = (\sqrt2, \sqrt3)$和$\delta = \frac12$。一个程序找出$20$个整数$q \leq 2\cdot10^6$，满足$q^{3/2}\lVert q\sqrt2\rVert\lVert q\sqrt3\rVert < 1$：
$$ 1, 2, 3, 4, 5, 7, 11, 12, 15, 19, 29, 41, 56, 70, 82, 239, 362, 780, 985, 10864 . $$
推论说明这个列表是有限的，但没有给出最大$q$的界。截至2026年12月25日，我们不知道$10864$是否是最后一个。
:::

## 一个线性形式

第二个问题要求线性型$q \cdot \alpha = q_1\alpha_1 + \dots + q_n\alpha_n$在整数点$q$处取小值。

::: corollary cor:dsub-linear-form (线性型的小值) {lean="none: rests on the subspace theorem, which is not in Mathlib"}
设$1, \alpha_1, \dots, \alpha_n$在$\mathbb{Q}$上线性无关，且设$\delta > 0$。则只有有限个$q \in \mathbb{Z}^n$、$q \neq 0$满足
$$ \lvert q\rvert^{n+\delta}\,\lVert q \cdot \alpha\rVert < 1 . $$ {#eq:dsub-linear-form}
:::

::: proof
我们对$n$进行归纳；当$n = 1$时，这就是罗特定理。设$p$为最接近$q \cdot \alpha$的整数，并设$x = (p, q_1, \dots, q_n)$。线性型$x_1, \dots, x_n$和$\alpha_1x_1 + \dots + \alpha_nx_n - x_0$线性无关，$\lvert x\rvert \leq A\lvert q\rvert$，其中$A = 1 + n\max\lvert\alpha_i\rvert$，且它们的乘积至多为$\lvert q\rvert^n\lVert q \cdot \alpha\rVert < A^\delta\lvert x\rvert^{-\delta}$。如同@cor:dsub-simultaneous的证明中那样，这些$x$落在有限多个真子空间$a_0x_0 + \dots + a_nx_n = 0$中。

在其中一个子空间里，重新编号，使得$a_0 = 0$时$a_n \neq 0$。设$q' = (q_1, \dots, q_{n-1})$。若$a_0 = 0$，令$\beta_i = a_n\alpha_i - a_i\alpha_n$；则$a_n(q \cdot \alpha) = q' \cdot \beta$。若$a_0 \neq 0$，令$\gamma_i = a_0\alpha_i + a_i$，$\beta_i = \gamma_i/\gamma_n$；则$q \cdot \gamma = a_0(q \cdot \alpha - p)$，所以$q_n$就是最接近$-q' \cdot \beta$的整数。两种情形下$1, \beta_1, \dots, \beta_{n-1}$都线性无关，因为它们之间的一个关系也是$1, \alpha_1, \dots, \alpha_n$之间的一个关系。此外，当$\lvert q\rvert$很大时$q' \neq 0$，$q'$确定$q$，且$\lVert q' \cdot \beta\rVert < C\lvert q'\rvert^{-n-\delta}$，其中$C$是常数。所以当$\lvert q'\rvert > C$时$\lvert q'\rvert^{n-1+\delta}\lVert q' \cdot \beta\rVert < 1$，由归纳法可知，只有有限多个$q'$出现。
:::

与@cor:dsub-simultaneous一样，它对$n \leq 2$已获证明。它说$\omega(\alpha) = n$。对$\alpha = (\sqrt2, \sqrt3)$，它对除有限多个$q$以外的所有$\lVert q_1\sqrt2 + q_2\sqrt3\rVert > \lvert q\rvert^{-2-\delta}$都给出不等式成立。由辛钦转移定理（@thm:dgeo-khinchin-transference），$\omega(\alpha) = n$当且仅当$\lambda(\alpha) = \frac1n$。@exr:dsub-two-forms对$n = 2$比较了这两个推论。

::: check chk:dsub-approximation
1. 在@cor:dsub-simultaneous的证明中，为何每一个$q$仅对应一个点$x$？
2. @cor:dsub-linear-form的哪一个假设对$\alpha = (\sqrt2, \sqrt8)$不成立，出了什么问题？
3. 对于$n = 1$，两个推论分别说明了什么？
:::
