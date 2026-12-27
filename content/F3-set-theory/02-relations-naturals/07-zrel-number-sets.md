---
title: 作为集合的数系
---

F1 第11章从$\mathbb{N}$构造$\mathbb{Z}$，再从$\mathbb{Z}$构造$\mathbb{Q}$，每次都以有序对集合的商来构造；并把$\mathbb{R}$描述为$\mathbb{Q}$的割的集合。每一步只用到直积、商、幂集和分离。第2.2节和第2.3节表明这些运算都产生集合。因此在$\mathbb{N} = \omega$之下，F1 的每个数系都是 ZF 的集合。本节逐一看这些步骤，并说出每一步用到的公理。@fig:zrel-number-tower给出路线图。

::: figure fig:zrel-number-tower {fig=f3-zrel-number-tower width=1.0}
各数系依次构造。无穷公理给出$\omega$，即$\mathbb{N}$。$\omega \times \omega$的商给出$\mathbb{Z}$，$\mathbb{Z} \times \mathbb{Z}^{*}$的商给出$\mathbb{Q}$，其中$\mathbb{Z}^{*}$是$\mathbb{Z}$去掉$0$。由分离从$\mathcal{P}(\mathbb{Q})$得到割的集合$\mathbb{R}$。每条箭头下注明该步所用的关系或公理。
:::

## 整数

在$\omega \times \omega$中，让$(a, b) \sim (c, d)$表示$a + d = b + c$。这是一个等价关系（F1，@def:int-pair），且它是一个集合：它是通过分离从$(\omega \times \omega) \times (\omega \times \omega)$中割出的。整数是这些类。
$$ \mathbb{Z} = (\omega \times \omega)/{\sim} , $$
它是$\mathcal{P}(\omega \times \omega)$的子集，如第2.2节。等价类$(a, b)$表示$a - b$。加法、乘法和序按 F1 第11.3节（@sec:integer-pairs）的公式在等价类上定义，F1 已证明它们是良定义的。每个运算都是有序对的集合，从已知集合的直积中截取得到。

::: example ex:zrel-minus-three (整数 -3 作为集合)
整数$-3$是等价类$[(0, 3)] = \{(0, 3), (1, 4), (2, 5), \dots\}$，即所有满足$a \in \omega$的对$(a, a + 3)$组成的集合。它是冯·诺伊曼自然数的库拉托夫斯基有序对组成的无穷集合。所以$-3$是“自然数集合的集合”的集合。
:::

## 有理数

设$\mathbb{Z}^{*}$为除$0$外的所有整数的集合。在$\mathbb{Z} \times \mathbb{Z}^{*}$上，$(a, b) \sim (c, d)$表示$ad = bc$。F1证明了这是一个等价关系（@def:rat-pair），且
$$ \mathbb{Q} = (\mathbb{Z} \times \mathbb{Z}^{*})/{\sim} $$
同理，它也由前面的步骤成为一个集合。F1 第11.4节中的域运算和序，同样是数对的集合。

## 实数概览

F1 第11.6节（@sec:reals-preview）介绍了从$\mathbb{Q}$构造$\mathbb{R}$的两种方法。我们采用割的方法。一个割是$\mathbb{Q}$的子集$C$，满足：

1. $C \ne \emptyset$ 和 $C \ne \mathbb{Q}$；
2. 如果$q \in C$和$r < q$，那么$r \in C$；
3. $C$没有最大元素。

切线 $\{q \in \mathbb{Q} : q < 0 \text{ or } q^2 < 2\}$ 表示 $\sqrt{2}$。每个条件是关于 $C$ 的一个公式，参数为 $\mathbb{Q}$ 及其阶数，因此分离可得
$$ \mathbb{R} = \{C \in \mathcal{P}(\mathbb{Q}) : C \text{ is a cut}\} . $$
这一步需要幂集公理，也是大小发生跳跃的一步。集合$\omega$、$\mathbb{Z}$和$\mathbb{Q}$是可数的，但根据 F1 第10章，$\mathbb{R}$不是。

$\mathbb{R}$上的顺序是包含关系：$C \le D$表示$C \subseteq D$。有上界且非空的割集$\mathcal{S}$的最小上界是其并集$\bigcup \mathcal{S}$，而并集是一个割。因此，$\mathbb{R}$的完备性来自并集公理。两个割的和是$C + D = \{q + r : q \in C, r \in D\}$，乘积在符号上需要特别注意。我们不给出$\mathbb{R}$是完备有序域的证明。这些证明涉及有理数的集合，且仅使用本文中提到的公理。

## 副本，不是子集

在学校里，$\mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R}$。但在本节的集合中，这些包含关系不成立。

::: pitfall
自然数$2$是集合$\{0, 1\}$，整数$2$是类$[(2, 0)]$，即无限多对的集合。这些集合不相同，因此$\omega \not\subseteq \mathbb{Z}$。事实是，映射$n \mapsto [(n, 0)]$是从$\omega$到$\mathbb{Z}$的单射，并保持加法、乘法和顺序（F1，@prop:int-from-pairs）。因此，$\mathbb{Z}$包含$\omega$的一个副本。同样，$\mathbb{Q}$包含$\mathbb{Z}$的一个副本，$\mathbb{R}$包含$\mathbb{Q}$的一个副本。数学中把每个集合与它的副本等同起来。这样做没有问题，因为定理只用到运算和顺序。
:::

同一个点回答了这些构造提出的问题：是否$3 \in \pi$？在本章的集合体系中，$\pi$是一个割，是整数对类的集合，且$3 = \{0, 1, 2\}$。是否$3 \in \pi$取决于如何选择对、如何选择商以及如何选择割，而分析中的任何定理都不依赖这一点。这类问题在ZF中有一个答案，但该答案在选择编码之外没有意义。

自然数则不同。任何两个皮亚诺系统都是同构的，正如戴德金所证明的（@dedekind1888）。因此，每个皮亚诺系统都只是同一个$\omega$，只是名称不同。本书其余部分以冯·诺依曼自然数作为自然数，并用$\omega$和$\mathbb{N}$表示同一个集合。

::: check chk:zrel-number-sets
1. 将整数$0$表示为自然数对的集合，并列出其中三个元素。
2. 从$\mathbb{Q}$到$\mathbb{R}$这一步使用了哪些公理？
3. 证明集合$\{q \in \mathbb{Q} : q < 1\}$是一个割。
:::
