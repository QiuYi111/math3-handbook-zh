---
title: 加法特征
---

一个关于$C$的求和可以检验条件$v \in C^{\perp}$。对于$q = 2$，取数字$(-1)^{u \cdot v}$并带有$u \in C$：它们成对抵消，除非所有数都是1。对于更大的$q$，我们用其他单位根代替$-1$。

设$q = p^m$，其中$p$为素数，且设$\omega = e^{2\pi i/p}$。从现在起，$p$是特征，且不会发生交叉概率。

::: definition def:macw-character (加法特征)
一个有限域的**加法特征**$\mathbb{F}_q$是從$\mathbb{F}_q$到非零复数的映射$\chi$，对所有$a, b \in \mathbb{F}_q$满足$\chi(a + b) = \chi(a) \chi(b)$。如果对所有$a$有$\chi(a) = 1$，则称为平凡的。
:::

::: lean def:macw-character
:::

由$\chi(0) = \chi(0)^2$得$\chi(0) = 1$。设$\operatorname{Tr}$为从$\mathbb{F}_q$到$\mathbb{F}_p$的迹。对于$a, x \in \mathbb{F}_q$，定义$\chi_a(x) = \omega^{\operatorname{Tr}(ax)}$。指数是$\mathbb{F}_p$中的元素，这合理是因为$\omega^p = 1$。

::: proposition prop:macw-characters-all (所有加法特征)
映射$\chi_a$（其中$a \in \mathbb{F}_q$）是$\mathbb{F}_q$的$q$个不同的加法特征，没有其他的。只有$\chi_0$是平凡的。
:::

::: proof
迹是可加的，因此每个$\chi_a$都是一个加性特征。现在设$\chi$为任意一个加性特征。在$\mathbb{F}_q$中，$p$个$x$的和为0，所以$\chi(x)^p = \chi(0) = 1$。因此$\chi(x) = \omega^{\lambda(x)}$中恰好有一个$\lambda(x) \in \mathbb{F}_p$。$\chi$的规则给出$\lambda(x + y) = \lambda(x) + \lambda(y)$。所以$\lambda$是$\mathbb{F}_p$-线性的，因为一个元素属于$\mathbb{F}_p$的倍数就是重复求和。由@thm:ffc-trace-functionals可知，存在唯一的$a$，使得对所有$x$都有$\lambda(x) = \operatorname{Tr}(ax)$，即满足$\chi = \chi_a$。平凡特征满足$\lambda = 0$且$a = 0$。
:::

::: lean prop:macw-characters-all
:::

对于$q = p$，迹是单位元，且$\chi_a(x) = \omega^{ax}$。这些是离散傅里叶变换（@def:cip-dft）的向量，仅在指数的符号和一个因子上有所不同。@fig:macw-characters展示了$q = 5$的情况。对于$q = 2$，存在一个非平凡特征，即$\chi_1(x) = (-1)^x$。对于$\mathbb{F}_4 = \{0, 1, \beta, \beta + 1\}$，当$\beta^2 = \beta + 1$时，迹为$x + x^2$，且$\chi_1$的取值为$1, 1, -1, -1$。

::: figure fig:macw-characters {fig=d5-macw-characters width=1}
$\mathbb{F}_5$的五个加法特征。每个圆是复平面上的单位圆，标签$x$位于点$\chi_a(x)$。对于$a \ne 0$，这些点是正五边形的顶点，因此它们的和为0。
:::

::: proposition prop:macw-character-sum (字符的和)
设$\chi$是$\mathbb{F}_q$的一个加法特征。则$\sum_{x \in \mathbb{F}_q} \chi(x)$在$\chi$为平凡时等于$q$，否则等于0。
:::

::: proof
设$S$为和。若$\chi$是平凡的，则$S = q$。否则存在某个$b$满足$\chi(b) \ne 1$。则$\chi(b) S = \sum_x \chi(b + x) = S$，因为$b + x$遍历$\mathbb{F}_q$且满足$x$。所以$S = 0$。
:::

::: lean prop:macw-character-sum
:::

::: proposition prop:macw-code-sum (码的求和)
设$C$是长度为$n$、定义在$\mathbb{F}_q$上的线性码，设$v \in \mathbb{F}_q^n$，且设$\chi$是$\mathbb{F}_q$上的一个非平凡加法特征。则
$$ \sum_{u \in C} \chi(u \cdot v) = \begin{cases} |C| & \text{if } v \in C^{\perp} , \\ 0 & \text{if } v \notin C^{\perp} . \end{cases} $$ {#eq:macw-code-sum}
:::

::: proof
若$v \in C^{\perp}$，则每一项均为$\chi(0) = 1$。若$v \notin C^{\perp}$，从$C$到$\mathbb{F}_q$的线性映射$u \mapsto u \cdot v$不为零，因此是满射。它等概率地取每个值，共$|C|/q$次。所以总和是$|C|/q$倍的@prop:macw-character-sum中的和，而该和为0。
:::

::: lean prop:macw-code-sum
:::

证明利用了$C$的线性性质。对于集合$C = \{00, 01, 10\}$和$v = 11$，其和为$1 - 1 - 1 = -1$。

## 有限群的特征标 {#sec:macw-link-a8 link=A8}

定义和@prop:macw-character-sum适用于$(\mathbb{F}_q, +)$的任何有限交换群。A8研究所有有限群。群特征是表示的迹，对于交换群而言，它是如我们定义中所示的若干映射的和。

::: check chk:macw-characters
1. 设 $\chi = \chi_2$对于 $q = 5$。计算 $\chi(4)$作为 $\omega$的幂。哪一个 $x$具有 $\chi(x) = \omega$？
2. $\mathbb{F}_8$有多少个加法特征，它们取哪些值？
3. 设$C$为长度为3的二进制重复码。@prop:macw-code-sum中$v = 110$与$v = 100$的和分别是多少？
:::
