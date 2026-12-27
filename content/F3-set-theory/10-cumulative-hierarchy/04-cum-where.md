---
title: 哪些对象住在哪里
---

每个集合都有秩，所以每个被编码成集合的数学对象都住在某个阶段。日常数学中的对象住在较低的阶段。要找到它们，我们用到两个事实。由秩小于$n$的有限集组成的集合，其秩至多为$n$；而一个对的秩比它的两个坐标中较大的那个大2。

*对的秩。* 设$a$和$b$是满足$\rho = \max(\operatorname{rank}(a), \operatorname{rank}(b))$的集合。的@def:zrel-kuratowski-pair的库拉托夫斯基对$(a, b) = \{\{a\}, \{a, b\}\}$的秩是$\rho + 2$。由@prop:cum-rank-properties第3点，集合$\{a, b\}$的秩是$\rho + 1$，集合$\{a\}$的秩至多为$\rho + 1$，而这个对的秩是$\rho + 2$。

*自然数。* 由@prop:cum-rank-properties第4点，每个$n \in \omega$的秩是$n$。所以$V_\omega$包含每个自然数，并且$\omega \subseteq V_\omega$。集合$\omega$的秩是$\omega$，且$\omega \in V_{\omega + 1}$。

*整数。* 第2.7节把$\mathbb{Z}$构造成$\omega \times \omega$的商。一对自然数的秩是有限的。整数是差值同为$m - n$的对$(m, n)$构成的类，它是无限多对的集合，秩没有上界。所以每个整数的秩是$\omega$，而$\mathbb{Z}$的秩是$\omega + 1$。

*有理数与实数。* 一对整数的秩是$\omega + 2$，所以有理数（这类对构成的类）的秩是$\omega + 3$，而$\mathbb{Q}$的秩是$\omega + 4$。实数是一个割，即一个有理数集，所以它的秩是$\omega + 4$，而$\mathbb{R}$的秩是$\omega + 5$。于是$\mathbb{R} \in V_{\omega + 6}$，且$\mathcal{P}(\mathbb{R})$的秩是$\omega + 6$。从$\mathbb{R}$到$\mathbb{R}$的函数是实数对构成的集合，所以它的秩是$\omega + 7$。

具体数值取决于编码方式，另一种编码会得到其他较小的数值。@fig:cum-where将这些集合置于层级之中。大部分分析与代数内容位于阶段$V_{\omega + \omega}$之下。

::: figure fig:cum-where {fig=f3-cum-where width=0.75}
一些数学集合住在哪里。自然数在$V_\omega$中。集合$\omega$首次出现在$V_{\omega + 1}$，集合$\mathbb{R}$出现在$V_{\omega + 6}$，$\mathcal{P}(\mathbb{R})$出现在$V_{\omega + 7}$。它们全都位于阶段$V_{\omega + \omega}$之下。
:::

在某个阶段中，ZFC的哪些内容成立？当公式$\varphi$中的每个量词$\exists y$和$\forall y$分别解释为$\exists y \in M$和$\forall y \in M$时，公式为真，就说该公式在类$M$中*为真*，记作$\varphi^M$。如果一组公理中的每条公理都在$M$中为真，类$M$就是这组公理的一个*模型*。策梅洛1908年的公理就是不含替换公理的ZFC公理；我们像策梅洛在1930年那样，给它们加上基础公理。

::: proposition prop:cum-zermelo-model (策梅洛公理的一个模型)
设$\lambda > \omega$为极限序数。则$V_\lambda$满足ZFC的所有公理，除了替换公理。阶段$V_{\omega + \omega}$不满足替换公理。
:::

::: proof
我们逐一考察各条公理。外延公理和基础公理在每个传递集中都为真：如果$V_\lambda$中的两个成员在$V_\lambda$中拥有相同的成员，那么它们本身也有相同的成员，因为$V_\lambda$是传递的。

分离：如果$x \in V_\lambda$且$y \subseteq x$，则$\operatorname{rank}(y) \le \operatorname{rank}(x) < \lambda$，所以$y \in V_\lambda$。配对、并集和幂集：由@prop:cum-rank-properties，集合$\{x, y\}$、$\bigcup x$和$\mathcal{P}(x)$的秩分别至多为$\max(\operatorname{rank}(x), \operatorname{rank}(y)) + 1$、$\operatorname{rank}(x)$和$\operatorname{rank}(x) + 1$。因为$\lambda$是极限，每个集合的秩都小于$\lambda$。无穷：$\omega \in V_{\omega + 1} \subseteq V_\lambda$。选择：在$x \in V_\lambda$上的选择函数由$x$中元素及其成员的配对组成。所以它的秩至多为$\operatorname{rank}(x) + 2$，且在$V_\lambda$中。

对于替换，设$\lambda = \omega + \omega$。由@prop:cum-rank-properties第4点，每个序数$\omega + n$都在$V_{\omega + \omega}$中。映射$n \mapsto \omega + n$由量化范围在$V_{\omega + \omega}$内的公式定义。它的值域是$\{\omega + n : n \in \omega\}$，秩为$\omega + \omega$，所以不在$V_{\omega + \omega}$中。
:::

在ZFC中，替换公理证明了$\{\omega + n : n \in \omega\}$是一个集合，从而证明了$\omega + \omega$的存在。策梅洛公理无法证明这一点。没有替换公理时，不存在冯·诺伊曼序数$\omega + \omega$，因而也不存在阶段$V_{\omega + \omega}$。

::: check chk:cum-where
1. 对$(\omega, 3)$的秩是多少？
2. $\mathbb{R} \times \mathbb{R}$是否在$V_{\omega + 7}$中？
3. $V_{\omega + 2}$是幂集公理的模型吗？@prop:cum-zermelo-model的证明中哪一部分不成立？
:::
