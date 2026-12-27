---
title: 有理数的乘法与除法
---

在干燥的夏天，湖面每周下降$\tfrac{3}{4}$米。因此，它每周的变化是$-\tfrac{3}{4}$米。2周后，水位变化了$2 \times (-\tfrac{3}{4}) = -\tfrac{3}{2}$米。与今天相比，2周前的水位是多少？过去的时间记为负数，所以我们需要$(-2) \times (-\tfrac{3}{4})$。2周前的水位比今天高$\tfrac{3}{2}$米。因此，正如第五章的符号规则所述，$(-2) \times (-\tfrac{3}{4}) = \tfrac{3}{2}$。

::: proposition prop:rq-multiply (有理数的乘法)
对于整数$a$和$c$，以及不为0的整数$b$和$d$，
$$\frac{a}{b} \times \frac{c}{d} = \frac{a \times c}{b \times d}.$$
所以符号法则成立：同号两数相乘得正，异号两数相乘得负。
:::

::: proof
对于整数$a$和$c$，这是前几册中分数的运算法则。在第五章中，符号规则来自算术定律：交换律、结合律和分配律，以及$q + (-q) = 0$。这些定律对所有有理数都成立，所以符号规则也成立。因此$(-\tfrac{a}{b}) \times \tfrac{c}{d} = -(\tfrac{a}{b} \times \tfrac{c}{d})$和$(-\tfrac{a}{b}) \times (-\tfrac{c}{d}) = \tfrac{a}{b} \times \tfrac{c}{d}$。结合$-\tfrac{a}{b} = \tfrac{-a}{b}$，就得到分子为负数的分数公式。
:::

::: example ex:rq-multiply (乘积)
1. $(-\tfrac{2}{3}) \times (-\tfrac{9}{4}) = \tfrac{18}{12} = \tfrac{3}{2}$。两数同号，所以积为正。
2. $\tfrac{5}{6} \times (-\tfrac{3}{10}) = -\tfrac{15}{60} = -\tfrac{1}{4}$.
3. $(-1.2) \times 0.5 = -0.6$，因为 $1.2 \times 0.5 = 0.6$。
4. $(-\tfrac{1}{2}) \times (-\tfrac{1}{2}) \times (-\tfrac{1}{2}) = -\tfrac{1}{8}$：三个负因数相乘，积为负数。
:::

## 倒数

两个数互为倒数，当它们的乘积是1，例如$\tfrac{2}{3}$和$\tfrac{3}{2}$。$-2$的倒数是多少？我们需要一个数，当它与$-2$相乘时得到1。乘积为正，所以这个数必须是负数。它是$-\tfrac{1}{2}$，因为$(-2) \times (-\tfrac{1}{2}) = 1$。

::: definition def:rq-reciprocal (倒数) {lean="none: the school word for the inverse of a rational number that is not 0; Mathlib has Rat.inv and mul_inv_cancel"}
不为0的有理数$p$的倒数是满足$p \times r = 1$的数$r$。
:::

::: proposition prop:rq-reciprocal-sign (负数的倒数)
对于不为0的整数$a$和$b$，$-\tfrac{a}{b}$的倒数是$-\tfrac{b}{a}$。一个数和它的倒数总是同号。
:::

::: proof
由@prop:rq-multiply，得$(-\tfrac{a}{b}) \times (-\tfrac{b}{a}) = \tfrac{a \times b}{b \times a} = 1$。因此$-\tfrac{b}{a}$是$-\tfrac{a}{b}$的倒数。若$p \times r = 1$，则乘积为正，所以$p$与$r$同号。数0没有倒数，因为对任意$r$，都有$0 \times r = 0$。
:::

@fig:rq-reciprocal在数轴上把一些数和它们的倒数连接起来。这些弧线都不经过0。数1和$-1$的倒数是它们本身。

::: figure fig:rq-reciprocal {fig=s10-rq-reciprocal width=0.9}
每条弧线连接一个数和它的倒数：2和$\tfrac{1}{2}$，3和$\tfrac{1}{3}$，$-2$和$-\tfrac{1}{2}$，$-3$和$-\tfrac{1}{3}$。空心点1和$-1$的倒数是它们本身。
:::

::: example ex:rq-reciprocal-non (一个反例)
兰兰说$-\tfrac{2}{3}$的倒数是$\tfrac{3}{2}$。他检验：$(-\tfrac{2}{3}) \times \tfrac{3}{2} = -1$，不等于1。把分数颠倒不会改变符号。倒数是$-\tfrac{3}{2}$。
:::

## 除法

::: proposition prop:rq-divide (除法是乘以倒数。)
对于有理数$p$和$q$，其中$q$不为0，$p \div q = p \times r$，其中$r$是$q$的倒数。
:::

::: proof
在第六章中，$p \div q$是满足$c \times q = p$的唯一一个数$c$。试试$c = p \times r$。根据结合律，$(p \times r) \times q = p \times (r \times q) = p \times 1 = p$。所以$p \times r$符合要求，并且商是唯一的。
:::

第六章中关于除法的符号法则也适用于所有有理数。例如，$(-\tfrac{3}{4}) \div (-\tfrac{1}{2}) = (-\tfrac{3}{4}) \times (-2) = \tfrac{3}{2}$。

## 任意商的求法

::: example ex:rq-method-divide (两个有理数相除)
求 $(-\tfrac{5}{6}) \div \tfrac{10}{9}$。

第1步：确定符号。两数异号，所以商为负。

第2步：将除法转化为乘以$\tfrac{10}{9}$的倒数，即$\tfrac{9}{10}$。

第3步：相乘绝对值：$\tfrac{5}{6} \times \tfrac{9}{10} = \tfrac{45}{60} = \tfrac{3}{4}$。

第4步。所以$(-\tfrac{5}{6}) \div \tfrac{10}{9} = -\tfrac{3}{4}$。检验：$(-\tfrac{3}{4}) \times \tfrac{10}{9} = -\tfrac{30}{36} = -\tfrac{5}{6}$。
:::

::: pitfall pit:rq-reciprocal-opposite (倒数不是相反数)
$-2$的相反数是2，因为$(-2) + 2 = 0$。$-2$的倒数是$-\tfrac{1}{2}$，因为$(-2) \times (-\tfrac{1}{2}) = 1$。相反数改变符号，大小不变。倒数保持符号不变，把分数颠倒。
:::

::: check chk:rq-multiplying-rationals
1. 求 $(-\tfrac{4}{9}) \times \tfrac{3}{8}$ 和 $(-\tfrac{4}{9}) \times (-\tfrac{3}{8})$。
2. 求$-5$、$-\tfrac{3}{7}$和$-0.25$的倒数。
3. 求 $\tfrac{2}{3} \div (-\tfrac{4}{9})$。
4. 一名潜水员分4次等距下潜，每次下潜1.5米。把总变化写成乘积，并求出它。
:::
