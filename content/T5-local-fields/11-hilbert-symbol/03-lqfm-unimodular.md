---
title: 有限域与单位形式
---

我们回到最简单的域，在$\mathbb{R}$和$\mathbb{C}$中已经了解它们。设$k$是有$q$个元素的有限域，且$q$是奇数。平方元素在$k^\times$中构成指数为$2$的子群。所以$k^\times/k^{\times 2}$中有两个类。

::: proposition prop:lqfm-finite (有限域上的二次型) {lean="none: Mathlib has no classification of quadratic forms over a finite field"}
设$k$是有奇数个元素$q$的有限域。

1. 每个秩至少为$2$的非退化二次型都是全指的。
2. 每一个秩至少为$3$的非退化形式都是各向同性的。
3. 非退化形式$Q$若秩为$n \geq 1$，则它等价于$\langle 1, \dots, 1, d \rangle$，其中$d = d(Q)$。两个形式等价，当且仅当它们的秩相同且判别式相同。
:::

::: proof
1. 只需考察$\langle a, b \rangle$。设$c \in k^\times$。表达式$ax^2$和$c - by^2$各有$\frac{q + 1}2$个取值。这些取值共有$q + 1 > q$个，因此存在$x$和$y$满足$ax^2 = c - by^2$。

2. 设$Q = \langle a, b, c, \dots \rangle$。由第1部分，$\langle a, b \rangle$表示$-c$。因此，根据@cor:lqfm-represents，$\langle a, b, c \rangle$是各向同性的。

3. 若$n \geq 2$，则$Q$表示$1$；且由@eq:lqfm-split，有$Q \cong \langle 1 \rangle \perp Q'$，其中$d(Q') = d(Q)$成立。我们继续对$Q'$这样做，直到秩变为$1$。剩下的部分是$\langle d \rangle$。等价的形式具有相同的秩和相同的判别式。
:::

因此，对每个秩$n \geq 1$，都有两个类。

## 单位形式

设$K$是一个局部域，其剩余域$k$中的元素个数为奇数$q$。那么$2$是$\mathcal{O}_K$中的单位元。秩为$n$的*单位型*是指这样的二次型：
$$ Q(x) = \sum_{i, j} s_{ij}x_ix_j , \qquad s_{ij} = s_{ji} \in \mathcal{O}_K , \qquad \det(s_{ij}) \in U_K . $$ {#eq:lqfm-unit-form}
有些书把这种形式称为*单模的*。我们说两个单位型$Q$和$Q'$在$\mathcal{O}_K$上等价，如果$Q'(x) = Q(Px)$，其中矩阵$P$的元素属于$\mathcal{O}_K$，且行列式为单位元。那么$\det(s_{ij}') = \det(P)^2\det(s_{ij})$。因此，行列式在$U_K/U_K^2$中的类是一个不变量。我们仍称其为$d(Q)$。如果把系数对$\pi$取模，就得到$k$上的非退化形式$\bar Q$。

::: proposition prop:lqfm-unimodular (单位形式) {lean="none: the proof needs Hensel's lemma for forms over the ring of integers, which this library has not stated yet"}
设$K$是一个局部域，其剩余域的元素个数为奇数，设$Q$是秩为$n \geq 1$的单位型。

1. $Q$在$\mathcal{O}_K$上等价于$\langle 1, \dots, 1, d \rangle$，其中$d$是类$d(Q)$中的单位元。两个单位型在$\mathcal{O}_K$上等价，当且仅当它们的秩相同且判别式相同。每个秩都有两个类。
2. 若$n \geq 2$，则对每个$c \in U_K$，存在一个$x \in \mathcal{O}_K^n$使得$Q(x) = c$。
3. 若$n \geq 3$，则$Q$是各向同性的。若$n = 2$，则$Q$是各向同性的，当且仅当$-d(Q)$是单位的平方。
4. $Q$在$K$上是各向同性的，当且仅当$\bar Q$在$k$上是各向同性的。
:::

::: proof
*第1步：对角形式。* 我们要找$\mathcal{O}_K^n$的一个基向量$v$，使$Q(v) \in U_K$成立。若某个$s_{ii}$是单位元，取基向量$v = e_i$。若都不是，由于行列式是单位元，某对$s_{ij}$（满足$i \neq j$）是单位元。于是$Q(e_i + e_j) = s_{ii} + 2s_{ij} + s_{jj}$是单位元，因为$2$是单位元。向量$v = e_i + e_j$可以替换基中的$e_i$。

设$v, w_2, \dots, w_n$为新的基。将$w_i$替换为$w_i - \frac{B(w_i, v)}{Q(v)}v$。系数属于$\mathcal{O}_K$，因此这仍是$\mathcal{O}_K^n$的一个基，且最后$n - 1$个向量与$v$正交。所以$Q$在$\mathcal{O}_K$上等价于$\langle a_1 \rangle \perp Q'$，且具有$a_1 = Q(v)$，而$Q'$是单位型。由归纳法可知，$Q$等价于$\langle a_1, \dots, a_n \rangle$，且具有单位$a_i$。

*第2步：取值。* 设$n \geq 2$且$c \in U_K$。由@prop:lqfm-finite，存在$x, y \in \mathcal{O}_K$满足$a_1x^2 + a_2y^2 \equiv c \pmod \pi$。因为$c$是单位元，所以$2a_1x$和$2a_2y$中有一个是单位元。我们固定另一个变量，由@prop:lhen-newton改变这个变量，得到$a_1x^2 + a_2y^2 = c$在$\mathcal{O}_K$中的一个解。这就是第2部分。

*第3步：标准形式。* 设$n \geq 2$。由第2步，存在一个$v = (x, y, 0, \dots, 0)$，满足$Q(v) = 1$，且$x$或$y$是单位元。因此$v$属于$\mathcal{O}_K^n$的一个基。与第1步相同，我们得到$\langle 1 \rangle \perp Q'$，其中$Q'$是秩为$n - 1$的单位型。由归纳法，这给出$\langle 1, \dots, 1, d \rangle$，其中$d$在模$U_K^2$下确定。根据亨泽尔引理，单位元是平方数，当且仅当它在$k$中的类是平方数。所以$U_K/U_K^2$有两个元素，第1部分得证。

*第4步：零元素。* 若$n \geq 3$，则$\langle a_1, a_2 \rangle$在第2步中取值为$-a_3$，从而得到一个零元素。对于$n = 2$使用@prop:lqfm-isotropic。若单位$-d$是$K$中某个元素的平方，则该元素是一个单位。这证明了第3部分。

对于$n = 1$（此时不存在非零零向量）和$n \geq 3$（此时两边都存在非零零点），第4部分都显然成立。对于$n = 2$，两边都表示$-d$在$k$中的类是平方类。
:::

$K$上的对角形式，其对角项为$\pi^mu$，其中$u$是单位元，而$\pi^m$中的平方因子可以去掉。所以$K$上的每个形式都由两个单位型组成。

::: corollary cor:lqfm-two-parts (两个单位形式决定) {lean="none: the proof needs the unit forms, which this library has not stated yet"}
设$K$是一个局部域，其剩余域中的元素个数为奇数。$K$上的每个非退化形式都等价于$Q_0 \perp \pi Q_1$，其中$Q_0$和$Q_1$是对角单位型。它是各向同性的，当且仅当$\bar Q_0$或$\bar Q_1$在$k$上是各向同性的。因此，每个秩至少为$5$的形式都是各向同性的。
:::

::: proof
把对角形式中赋值（valuation）为偶数的项归入$Q_0$，其余项归入$\pi Q_1$。若$\bar Q_0$或$\bar Q_1$是各向同性的，则由@prop:lqfm-unimodular的第4部分，$Q_0$或$Q_1$也是各向同性的，它们的和也是各向同性的。

现在设$\bar Q_0$和$\bar Q_1$都是各向异性的，并假设$Q_0(x) + \pi Q_1(y) = 0$有一个本原向量$(x, y)$。对$\pi$取模，得到$\bar Q_0(\bar x) = 0$，所以$\pi$整除$x$。于是$\pi^2$整除$Q_0(x)$，因此$\pi$整除$Q_1(y)$，$\pi$也整除$y$。矛盾。

如果秩至少为$5$，那么$Q_0$或$Q_1$的秩至少为$3$，而@prop:lqfm-finite给出一个零点。
:::

::: example ex:lqfm-three-squares (三个平方)
对于每个奇素数$p$，形式$x^2 + y^2 + z^2$在$\mathbb{Z}_p$上都是单位型。因此它在$\mathbb{Q}_p$中有零点。

- $p = 3$：我们有 $1 + 1 + 1 \equiv 0 \pmod 3$。数 $-2 \equiv 1$ 在 $\mathbb{Z}_3$ 中是一个平方，且零是 $(1, 1, \sqrt{-2})$。
- $p = 5$：零是 $(1, \sqrt{-1}, 0)$，有 $\sqrt{-1} \equiv 2$。
- $p = 7$：有$1 + 4 + 9 = 14 \equiv 0$，且$-5 \equiv 9 \pmod 7$是平方。零元是$(1, 2, \sqrt{-5})$。

对于$p = 2$，由@sec:lqfm-opening中关于模$4$剩余类的论证，不存在零点。
:::

::: example ex:lqfm-two-parts (一行检验)
$Q = \langle 2, 5, 14, 21 \rangle$是否在$\mathbb{Q}_7$上是各向同性的？这里给出$Q_0 = \langle 2, 5 \rangle$和$Q_1 = \langle 2, 3 \rangle$。模$7$的平方是$1, 2, 4$。我们有$-d(Q_0) = -10 \equiv 4$，这是一个平方。因此$Q_0$有零点，$Q$也有一个零点。

对于$Q' = \langle 1, 1, 7, 7 \rangle$，两部分都有$-d = -1 \equiv 6$，且这并非模$7$的平方。因此$Q'$是各向异性的。
:::

::: pitfall pit:lqfm-two (素数$2$是不同的)
在$\mathbb{Z}_2$上，本节几乎每一步都不成立。形式$x^2 + y^2 + z^2$的秩为$3$，判别式为$1$，且在$\mathbb{Q}_2$中没有零点。形式$2xy$的矩阵行为$(0, 1)$和$(1, 0)$，行列式为$-1$，但它的所有取值都是偶数。因此在$\mathbb{Z}_2$上，它不等价于对角项为单位元的形式。而且一个单位元是平方数，仅当它在模$8$下等于$1$，所以它在$\mathbb{F}_2$中的类说明不了什么。
:::

::: check chk:lqfm-unimodular
1. $\langle 1, 2 \rangle$是否在$\mathbb{F}_3$、$\mathbb{F}_5$、$\mathbb{F}_7$和$\mathbb{F}_{11}$上是各向同性的？
2. 形式$\langle 1, 1, 5 \rangle$、$\langle 1, 2, 5 \rangle$和$\langle 1, 2, 5, 5 \rangle$中，哪些在$\mathbb{Q}_5$上是各向同性的？
3. 求所有能被$\langle 1, 1 \rangle$表示的$c \in \mathbb{Q}_7^\times$。
:::
