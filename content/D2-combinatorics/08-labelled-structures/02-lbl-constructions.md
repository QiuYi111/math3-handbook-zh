---
title: 标号构造
---

第七章的乘积把两个对象并排放置。对有标号的对象，这会得到一个有两个标签1、两个标签2等等的对象，它不是$[n]$中的对象。有标号积则把标签分配出去，D1已经给出了它在级数上的运算。本节定义有标号积，并用它构造序列、集合和循环。

## 标号积

::: definition def:lbl-labelled-product (有标号积) {lean="none: this library has only the counting sequence of the labelled product, not the class of the pairs"}
设$\mathcal{A}$和$\mathcal{B}$为标记类，设$\alpha \in \mathcal{A}_k$和$\beta \in \mathcal{B}_m$。$\alpha$与$\beta$的标记积是有序对$(\iota_S(\alpha), \iota_T(\beta))$，其中$S$和$T$将$[k + m]$划分为两个集合，分别具有$\lvert S \rvert = k$和$\lvert T \rvert = m$。**标记积**$\mathcal{A} \star \mathcal{B}$是$\mathcal{A}$与$\mathcal{B}$中所有对象的标记积构成的类，其大小为$k + m$。
:::

$\alpha$和$\beta$的有标号积是$[k + m]$上的对象，所以$\mathcal{A} \star \mathcal{B}$是有标号类。@fig:lbl-relabel展示了大小为3的循环置换与大小为2的边的乘积之一。

::: figure fig:lbl-relabel {fig=d2-lbl-relabel width=0.9}
一个有标号积。左边是$[3]$上的一个循环和$[2]$上的一条边，各用一种颜色表示。标签$\{2, 4, 5\}$分给循环，$\{1, 3\}$分给边，每一部分内的顺序保持不变。右边是这个乘积，即$[5]$上的一个对象。选择循环标签集的其他9种方式给出另外9个乘积。
:::

::: theorem thm:lbl-product (标号积)
设$\mathcal{A}$和$\mathcal{B}$为标记类。则$\mathcal{A} \star \mathcal{B}$的指数生成函数为$A(x) B(x)$。其计数序列是
$$ c_n = \sum_{k=0}^{n} \binom{n}{k} a_k b_{n-k} . $$ {#eq:lbl-product}
:::

::: proof
有标号积决定了$S$，即它第一部分的标签集；也决定了$\alpha$和$\beta$，即它两部分的约化。因此不同的三元组$(\alpha, \beta, S)$得到不同的乘积。对于$\lvert \alpha \rvert = k$和$\lvert \beta \rvert = n - k$，$S$有$\binom{n}{k}$种选法，从而得到@eq:lbl-product。由@prop:gf-binomial-convolution可知，序列$c_n$的指数生成函数是$A(x) B(x)$。
:::

::: lean thm:lbl-product
:::

这个乘积在同构意义下满足结合律。$k$个对象的乘积把标签按固定顺序分配到$k$个集合中，$k$个类的乘积的级数是$A_1(x) \cdots A_k(x)$。与$\mathcal{U}$（即 urn 类）作乘积，会增加一组不带结构的标签。例如，一个排列是某个标签集上的错排，再加上一些不动点的 urn，所以$\mathcal{P} \cong \mathcal{D} \star \mathcal{U}$。这就是D1对错排所用的方程$1/(1 - x) = D(x) \exp x$。

## 序列

设$\mathcal{A}$为有标号类，且$a_0 = 0$。类$\operatorname{SEQ}_k(\mathcal{A})$是$k$个因子的乘积$\mathcal{A} \star \dots \star \mathcal{A}$，$\operatorname{SEQ}(\mathcal{A})$是这些类对所有$k \ge 0$的和。由@thm:lbl-product可知，它的级数是$\sum_k A(x)^k = 1/(1 - A(x))$，与无标号序列的情形相同。条件$a_0 = 0$保证每一种大小下和都是有限的，如同@thm:smb-sequence中一样。

用一行记法写出的排列是原子的序列。确实，$\operatorname{SEQ}_n(\mathcal{Z})$对每一种把标签$1, \dots, n$放到排成一行的$n$个原子上的方式各有一个对象，而$1/(1 - x)$是$\mathcal{P}$的级数。非空 urn$\mathcal{U}_{\ge 1}$的级数是$\exp x - 1$，$\operatorname{SEQ}(\mathcal{U}_{\ge 1})$是有序集合划分的类，即把$[n]$划分成若干块，并给定这些块的顺序。它的级数是
$$ \frac{1}{1 - (\exp x - 1)} = \frac{1}{2 - \exp x} , $$ {#eq:lbl-fubini}
具有计数$1, 1, 3, 13, 75, 541$的$n \le 5$。它们是[Fubini数]{.idx}，即对$k$上D1的满射计数$\operatorname{Sur}(n, k)$的和。

## 集合与循环

$\operatorname{SEQ}_k(\mathcal{A})$中的对象有第一部分、第二部分，以此类推。许多结构的部分没有顺序，比如排列的循环或集合划分的块。

::: definition def:lbl-set-construction (有标号集合与循环) {lean="none: this library has only the counting sequences of the set and cycle constructions, not the classes of objects"}
设$\mathcal{A}$为一个带标签的类，包含$a_0 = 0$，且设$k \ge 0$。$\operatorname{SEQ}_k(\mathcal{A})$类中的对象$(\gamma_1, \dots, \gamma_k)$具有部分$\gamma_1, \dots, \gamma_k$。

1. 这个类$\operatorname{SET}_k(\mathcal{A})$的集合是$\{\gamma_1, \dots, \gamma_k\}$，即这些对象各部分的所有集合。**集合构造** $\operatorname{SET}(\mathcal{A})$是将这些类对$k \ge 0$求和。
2. 对于$k \ge 1$，类$\operatorname{CYC}_k(\mathcal{A})$的元素是由$\operatorname{SEQ}_k(\mathcal{A})$中的对象在旋转下得到的，因此$(\gamma_1, \dots, \gamma_k)$和$(\gamma_{j+1}, \dots, \gamma_k, \gamma_1, \dots, \gamma_j)$给出的是同一个环。**标号循环构造** $\operatorname{CYC}(\mathcal{A})$是将这些类对$k \ge 1$求和。
:::

有标号对象的各个部分的标签集互不相交，而且每个部分都非空，因为$a_0 = 0$。所以这$k$个部分是互不相同的对象。下个定理就依据这个事实；它对无标号对象不成立，因为两个部分可能相同。

::: theorem thm:lbl-set-cycle (集合与循环）需要`exp`和`log`中的幂级数在`subst`下的内容（Mathlib 中没有`log`)"}
设$\mathcal{A}$为有标号类，且$a_0 = 0$。那么
$$ \operatorname{SET}_k(\mathcal{A})(x) = \frac{A(x)^k}{k!} , \qquad \operatorname{CYC}_k(\mathcal{A})(x) = \frac{A(x)^k}{k} , $$
于是
$$ \operatorname{SET}(\mathcal{A})(x) = \exp A(x) , \qquad \operatorname{CYC}(\mathcal{A})(x) = \log \frac{1}{1 - A(x)} . $$ {#eq:lbl-set-cycle}
:::

::: proof
设$\{\gamma_1, \dots, \gamma_k\}$是$\operatorname{SET}_k(\mathcal{A})$中的一个对象。它的部分是$k$个互不相同的对象，所以恰好有$k!$个由$\operatorname{SEQ}_k(\mathcal{A})$组成的序列给出它，每个序列对应部分的一种排列顺序。所有这些序列大小相同。所以$\operatorname{SET}_k(\mathcal{A})$中每种大小的对象数都是$\operatorname{SEQ}_k(\mathcal{A})$的$1/k!$倍，它的级数是$A(x)^k/k!$。

对于循环，取$j$满足$0 < j < k$，把部分$\gamma_1$移到别的位置的旋转会得到另一个序列。新序列的第一位是另一个部分，所以它是不同的序列。因此每个循环恰好对应$k$个序列，$\operatorname{CYC}_k(\mathcal{A})$的级数是$A(x)^k/k$。对$k$求和，得到把@eq:smb-exp-log中的$A$换成$A(x)$后的级数。
:::

@fig:lbl-dictionary将有标号的构造与第七章无标号的构造并列对照。在两列中，和与序列的运算相同。第七章中的多重集和循环需要$B(x^k)$来处理重复的对象。在有标号一列中，没有对象重复，只留下$k = 1$的那一项。

::: figure fig:lbl-dictionary {fig=d2-lbl-dictionary width=1.0}
两张对照表并列。每行是一种构造，无标号一列给出普通生成函数上的运算，有标号一列给出指数生成函数上的运算。有标号列的运算是无标号列中$k = 1$的那些项，两列中都用同一种颜色标出。
:::

## 最初的一些例子

对照表给出了从原子出发的@sec:lbl-classes这类对象的级数。

1. 大小为$n$的 urn 是$n$个原子的集合，所以$\mathcal{U} = \operatorname{SET}(\mathcal{Z})$，且$U(x) = \exp x$。
2. 循环排列就是原子的循环，所以$\mathcal{K} = \operatorname{CYC}(\mathcal{Z})$，且$K(x) = \log \frac{1}{1 - x}$。
3. 由循环分解及其唯一性（@thm:cycle-decomposition-unique），一个排列是它的循环组成的集合。所以$\mathcal{P} \cong \operatorname{SET}(\operatorname{CYC}(\mathcal{Z}))$，由@lem:smb-exp-log得$\exp \log \frac{1}{1 - x} = \frac{1}{1 - x}$。
4. 集合划分是非空 urn（即它的块）组成的集合。所以$\mathcal{S} = \operatorname{SET}(\mathcal{U}_{\ge 1})$，且
$$ \sum_{n \ge 0} B_n \frac{x^n}{n!} = \exp \bigl( \exp x - 1 \bigr) . $$ {#eq:lbl-bell-egf}

级数@eq:lbl-bell-egf就是D1的@exr:gf-bell-egf中逐项求出的那个和，现在一行就写完了。由@lem:smb-exp-log的第2部分，它的导数是$\exp x \exp(\exp x - 1)$，其系数给出D1中的递推关系$B_{n+1} = \sum_k \binom{n}{k} B_k$。

::: check chk:lbl-constructions
1. $\mathcal{Z} \star \mathcal{K}$有多少个大小为5的对象？它们是什么？
2. 用@eq:lbl-fubini计算$[4]$的有序集合划分的个数，并用$\sum_k \operatorname{Sur}(4, k)$验证。
3. 用一个构造法描述恰好包含两个循环的排列，并求出它们的个数为$n = 4$。
:::
