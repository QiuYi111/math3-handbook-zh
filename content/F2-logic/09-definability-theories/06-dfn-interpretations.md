---
title: 解释
---

F1 用自然数的数对构造整数，又用整数的数对构造有理数。每一步都只用了较小系统的运算来定义较大的系统。本节把这样的构造看作一组公式，并说明这些公式如何把关于较大系统的句子带回较小系统。

## 定义

对于结构$\mathfrak{A}$和$d \geq 1$，用$\bar{x}$表示变量元组$(x_1, \dots, x_d)$，用$\bar{a}$表示$A$中元素的元组。为使定义简短，设要构建的结构的语言$\mathcal{L}'$只含关系符号。元数为$k$的函数符号$f$通过它的图像来处理，即元数为$k + 1$的关系$f(y_1, \dots, y_k) = y$。

::: definition def:dfn-interpretation (解释)
设$\mathfrak{A}$是$\mathcal{L}$-结构，$\mathfrak{B}$是$\mathcal{L}'$-结构。$\mathfrak{B}$在$\mathfrak{A}$中的**解释**由一个数$d \geq 1$和$\mathcal{L}$中不含参数的公式组成：

1. 一个公式$\delta(\bar{x})$，定义了一个集合$D \subseteq A^d$，即*定义域*；
2. 一个公式$\varepsilon(\bar{x}, \bar{y})$，在$D$上定义了一个等价关系$E$；
3. 对$\mathcal{L}'$的每个元数为$k$的关系符号$R$，有一个公式$\varphi_R(\bar{x}_1, \dots, \bar{x}_k)$，它在$D$上的真值只依赖于$E$的类；

再加上一个从$D / E$到$B$的双射$h$，使得对所有$\bar{a}_i \in D$，$\mathfrak{A} \models \varphi_R[\bar{a}_1, \dots, \bar{a}_k]$当且仅当$\mathfrak{B} \models R[h[\bar{a}_1], \dots, h[\bar{a}_k]]$。这里$[\bar{a}]$是$\bar{a}$的类。于是称$\mathfrak{B}$在$\mathfrak{A}$中*可解释*。
:::

这些公式在$\mathfrak{A}$中构建了$\mathfrak{B}$的一个副本：论域是商$D / E$，关系由$\varphi_R$定义。映射$h$说明这个副本与$\mathfrak{B}$同构。

::: example ex:dfn-z-in-n (自然数中的整数)
设$\mathfrak{A} = (\mathbb{N}, +, \cdot)$和$\mathfrak{B} = (\mathbb{Z}, +, \cdot, <)$。取$d = 2$，使得一对$(a, b)$代表$a - b$，如@def:int-pair所示。设$\delta(x_1, x_2)$为$x_1 = x_1$，所以$D = \mathbb{N}^2$，并设
$$
\varepsilon(x_1, x_2, y_1, y_2) = (x_1 + y_2 = x_2 + y_1) .
$$
加法的图由$x_1 + y_1 + z_2 = x_2 + y_2 + z_1$定义，它表示$(x_1 - x_2) + (y_1 - y_2) = z_1 - z_2$。乘法的图由
$$
x_1 y_1 + x_2 y_2 + z_2 = x_1 y_2 + x_2 y_1 + z_1 ,
$$
序由$(x_1 - x_2)(y_1 - y_2) = (x_1 y_1 + x_2 y_2) - (x_1 y_2 + x_2 y_1)$中的公式$\exists w \, (\neg (w = w + w) \wedge x_1 + y_2 + w = x_2 + y_1)$定义，它表示$x_1 - x_2 < y_1 - y_2$。映射$h[(a, b)] = a - b$是从$D / E$到$\mathbb{Z}$的双射，其余部分已由 F1 验证。@fig:dfn-interpretation展示了这些类。
:::

::: figure fig:dfn-interpretation {fig=f2-dfn-interpretation width=0.9}
$(\mathbb{N}, +, \cdot)$中的整数。定义域是自然数对$(a, b)$的集合，公式$\varepsilon$（这里是$x_1 + y_2 = x_2 + y_1$）把这些数对按对角线分组。每条对角线是一个类，映射$h$把它送到该对角线末端所写的数$a - b$。
:::

::: example ex:dfn-q-in-z (整数中的有理数)
设 $\mathfrak{A} = (\mathbb{Z}, +, \cdot)$ 和 $\mathfrak{B} = (\mathbb{Q}, +, \cdot)$。取 $d = 2$，定义域为 $\neg (x_2 = 0)$，其中 $0$ 由 $x + x = x$ 定义，等价关系为 $x_1 y_2 = x_2 y_1$，如 @def:rat-pair 所示。加法的图像由 $(x_1 y_2 + x_2 y_1) z_2 = x_2 y_2 z_1$ 定义，乘法的图像由 $x_1 y_1 z_2 = x_2 y_2 z_1$ 定义。每个公式都消去了分数方程的分母。
:::

::: example ex:dfn-c-in-r (复数属于实数)
设 $\mathfrak{A} = (\mathbb{R}, +, \cdot)$ 和 $\mathfrak{B} = (\mathbb{C}, +, \cdot)$。取 $d = 2$，定义域为 $\mathbb{R}^2$，等价关系为 $x_1 = y_1 \wedge x_2 = y_2$，使得每一类中恰有一个元素。加法的图像由 $z_1 = x_1 + y_1 \wedge z_2 = x_2 + y_2$ 定义，乘法的图像由
$$
z_1 + x_2 y_2 = x_1 y_1 \wedge z_2 = x_1 y_2 + x_2 y_1 ,
$$
由$(x_1 + i x_2)(y_1 + i y_2) = (x_1 y_1 - x_2 y_2) + i (x_1 y_2 + x_2 y_1)$，映射$h(a, b) = a + i b$是从这个副本到$\mathbb{C}$的同构。
:::

## 翻译句子

一个解释把关于$\mathfrak{B}$的每个公式变成关于$\mathfrak{A}$的公式。设$\psi(y_1, \dots, y_k)$是仅含关系符号的$\mathcal{L}'$的公式。它的*翻译*$\psi^*(\bar{x}_1, \dots, \bar{x}_k)$把每个变量$y_i$替换成由$d$个$\bar{x}_i$变量组成的元组，并递归定义如下：

- $(y_i = y_j)^*$是$\varepsilon(\bar{x}_i, \bar{x}_j)$，且$R(y_{i_1}, \dots, y_{i_r})^*$是$\varphi_R(\bar{x}_{i_1}, \dots, \bar{x}_{i_r})$；
- $\bot^* = \bot$，且翻译与连接词相容；
- $(\exists y \, \psi)^*$是$\exists \bar{x} \, (\delta(\bar{x}) \wedge \psi^*)$，而$(\forall y \, \psi)^*$是$\forall \bar{x} \, (\delta(\bar{x}) \to \psi^*)$，其中$\exists \bar{x}$代表$\exists x_1 \cdots \exists x_d$。

::: proposition prop:dfn-interpretation-transfer (解释传递句子)
给定$\mathfrak{B}$在$\mathfrak{A}$中的解释。对于$\mathcal{L}'$中每个公式$\psi(y_1, \dots, y_k)$以及所有$\bar{a}_1, \dots, \bar{a}_k \in D$，
$$
\mathfrak{B} \models \psi[h[\bar{a}_1], \dots, h[\bar{a}_k]] \quad \text{if and only if} \quad \mathfrak{A} \models \psi^*[\bar{a}_1, \dots, \bar{a}_k] .
$$
特别地，对$\mathcal{L}'$中的每个句子$\sigma$，$\mathfrak{B} \models \sigma$当且仅当$\mathfrak{A} \models \sigma^*$。
:::

::: proof
对$\psi$作归纳。对于$y_i = y_j$，类$[\bar{a}_i]$与类$[\bar{a}_j]$相等，当且仅当$\varepsilon$成立，且$h$是单射。对于$R$，它就是在@def:dfn-interpretation中对$\varphi_R$的条件。联结词部分直接可得。对于$\exists y \, \psi$：左边成立，当存在某个$b \in B$满足$\psi$。由于$h$是满射，存在某个$\bar{a} \in D$使$b = h[\bar{a}]$成立，由归纳法，这就是右边。$\forall$的情形相同。
:::

$\sigma \mapsto \sigma^*$的翻译是由一个程序从解释中的有限多个公式计算得出的。因此，一个能判定$\operatorname{Th}(\mathfrak{A})$的程序，也能判定$\operatorname{Th}(\mathfrak{B})$：先翻译$\sigma$，然后判定$\sigma^*$。反过来：如果$\operatorname{Th}(\mathfrak{B})$不可判定，那么$\operatorname{Th}(\mathfrak{A})$也不可判定。F5对此作了精确表述，我们以这种形式使用它。

A. Tarski 证明了$\operatorname{Th}(\mathbb{R}, +, \cdot, 0, 1)$是可判定的[@tarski1951]。由@ex:dfn-c-in-r可知，$\operatorname{Th}(\mathbb{C}, +, \cdot)$也是可判定的。另一方面，第11章证明了$\operatorname{Th}(\mathbb{N}, +, \cdot)$是不可判定的。自然数可以在$(\mathbb{Z}, +, \cdot)$中用$d = 1$来解释：由拉格朗日定理，自然数是四个整数平方之和，所以定义域$\exists u \, \exists v \, \exists w \, \exists t \, (x = u u + v v + w w + t t)$是$\mathbb{N}$。因此$\operatorname{Th}(\mathbb{Z}, +, \cdot)$也是不可判定的。

::: check chk:dfn-interpretations
1. 在@ex:dfn-z-in-n中，哪些数对代表整数$-2$？
2. 为何$\mathbb{C}$在$\mathbb{R}$中的解释无需除相等之外的其他等价关系？
3. 用@ex:dfn-z-in-n中的公式写出关于$(\mathbb{Z}, <)$的句子$\forall y \, \exists z \, (y < z)$的翻译。
:::
