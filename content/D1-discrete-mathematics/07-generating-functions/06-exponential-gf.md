---
title: 指数生成函数
---

普通生成函数的乘积计算大小相加的物体对。第1至第5章中许多对象都定义在一组标签上，例如$[n]$：排列、错排、函数和满射。要从两个较小的对象构建一个新对象时，我们将标签集划分为两个子集，并在每个子集上放置一个对象。划分方式的数量会引入一个二项式系数，而另一种生成函数则吸收这一系数。

::: definition def:exponential-generating-function (指数生成函数)
**指数生成函数**是数列$(a_n)_{n \ge 0}$的正式幂级数
$$ \hat{A}(x) = \sum_{n \ge 0} a_n \frac{x^n}{n!} = a_0 + a_1 x + a_2 \frac{x^2}{2} + a_3 \frac{x^3}{6} + \dots . $$
:::

::: lean def:exponential-generating-function
:::

所以 $a_n$等于 $n!$乘以 $x^n$的系数。一些初等例子：序列 $1, 1, 1, \dots$的指数生成函数为
$$ E(x) = \sum_{n \ge 0} \frac{x^n}{n!} = 1 + x + \frac{x^2}{2} + \frac{x^3}{6} + \dots , $$
排列数的序列$n!$有$[n]$项，其数量为$\sum_{n \ge 0} n! \frac{x^n}{n!} = \frac{1}{1 - x}$。在N1中，级数$E(x)$是指数函数$e^x$。这里是一个有名的形式级数。

## 乘积

::: proposition prop:gf-binomial-convolution (指数生成函数的乘积)
设$\hat{A}(x)$和$\hat{B}(x)$分别为$(a_n)$和$(b_n)$的指数生成函数。则$\hat{A}(x) \hat{B}(x)$是数列的指数生成函数。
$$ c_n = \sum_{k=0}^{n} \binom{n}{k} a_k b_{n-k} . $$ {#eq:gf-binomial-convolution}
:::

::: proof
由@eq:gf-convolution可知，$\hat{A}(x) \hat{B}(x)$中$x^n$的系数是
$$ \sum_{k=0}^{n} \frac{a_k}{k!} \cdot \frac{b_{n-k}}{(n-k)!} = \frac{1}{n!} \sum_{k=0}^{n} \frac{n!}{k! \, (n-k)!} a_k b_{n-k} = \frac{c_n}{n!} . $$
:::

::: lean prop:gf-binomial-convolution
:::

计数意义是乘积法则的标记形式。假设$a_k$表示在每组$k$个标签上构造一种类型$\mathcal{A}$的结构，以及在每组$b_k$个标签上构造一种类型$\mathcal{B}$的结构。在集合$[n]$上，选择一组$S$个标签用于$\mathcal{A}$部分，在$S$上放置一个$\mathcal{A}$结构，在$[n] \setminus S$上放置一个$\mathcal{B}$结构。若$\lvert S \rvert = k$成立，则有$\binom{n}{k}$种$S$的选择，因此有$a_k$种选择用于$S$，以及$b_{n-k}$种选择用于其余部分。这样在$[n]$上构造这样的结构对共有$c_n$种，其指数生成函数为$\hat{A}(x)\hat{B}(x)$。

由归纳法可知，$j$个指数生成函数的乘积等于将$[n]$划分为$j$个标号集合$S_1, \dots, S_j$（其中某些集合可能为空）并为$S_i$赋予$i$种结构的方法数。

::: proposition prop:gf-exp-add (该级数$E$将和转化为积)
对所有数 $a$ 和 $b$，都有 $E(ax) E(bx) = E((a + b) x)$。特别地，$E(x) E(-x) = 1$，且对每个整数 $j \ge 0$，都有 $E(x)^j = E(jx) = \sum_{n \ge 0} j^n \frac{x^n}{n!}$。
:::

::: proof
级数$E(ax)$是$a^n$的指数生成函数。由@prop:gf-binomial-convolution可知，乘积$E(ax)E(bx)$是$\sum_k \binom{n}{k} a^k b^{n-k} = (a + b)^n$的指数生成函数，根据二项式定理（@prop:bin-expansion）。对于$a = 1$和$b = -1$，这得到$E(0 \cdot x) = 1$，对$j$进行归纳可得$E(x)^j = E(jx)$。
:::

::: lean prop:gf-exp-add
:::

对于整数$j$，最后一个公式也有一个计数证明。从$[n]$到$[j]$的函数将$[n]$划分为$j$个标号的集合$f^{-1}(1), \dots, f^{-1}(j)$，每个集合上有一个结构，因此$E(x)^j$计算了这些函数的数量，共有$j^n$个，由@thm:count-functions得出。

## 再次讨论错排

$[n]$的一个排列$\sigma$将$[n]$分成两个集合：其不动点构成的集合$S$，以及其余部分；在其上$\sigma$是一个错排（@def:derangement）。反之，一个集合$S$和$[n] \setminus S$上的一个错排给出$[n]$的一个排列，其不动点集为$S$。@fig:gf-egf-derangements展示了$[7]$的一个排列的这种划分。

::: figure fig:gf-egf-derangements {fig=d1-egf-derangements width=0.85}
一个排列将$[7]$表示为从上行指向下行的箭头。其不动点是2和5，用灰色箭头表示。在其余五个数1、3、4、6和7上，该排列是一个错排。
:::

在一个集合$S$上，存在一个“所有点固定”的结构，其指数生成函数为$E(x)$。设$\hat{D}(x) = \sum D_n x^n/n!$。由@prop:gf-binomial-convolution，
$$ n! = \sum_{k=0}^{n} \binom{n}{k} D_{n-k} \qquad \text{and} \qquad \frac{1}{1 - x} = E(x) \, \hat{D}(x) . $$
乘以$E(-x)$，即$E(x)$的逆元乘以@prop:gf-exp-add：
$$ \hat{D}(x) = \frac{E(-x)}{1 - x} . $$ {#eq:gf-derangement-egf}
根据第二节的表格，除以$1 - x$可得部分和。因此，$x^n$的系数是$\sum_{k=0}^n \frac{(-1)^k}{k!}$，且为$D_n = n! \sum_{k=0}^{n} (-1)^k/k!$。这即是@thm:derangement-count，第五章通过容斥原理证明了这一点。该方程也给出了一个递推关系：$(1 - x)\hat{D}(x) = E(-x)$表示$\frac{D_n}{n!} - \frac{D_{n-1}}{(n-1)!} = \frac{(-1)^n}{n!}$对于$n \ge 1$，即为$D_n = n D_{n-1} + (-1)^n$。

## 满射与集合划分

从$[n]$到$[k]$的满射将$[n]$划分为标记为$f^{-1}(1), \dots, f^{-1}(k)$的$k$个非空集合。在$m$个标签的集合上，若$m \ge 1$则存在一种结构“一个非空集合”，若$m = 0$则不存在。其指数生成函数为$E(x) - 1$。

::: proposition prop:gf-surjection-egf (满射的级数)
对于每一个$k \ge 0$，
$$ \sum_{n \ge 0} \operatorname{Sur}(n, k) \, \frac{x^n}{n!} = \bigl( E(x) - 1 \bigr)^k . $$
:::

::: proof
由$k$指数生成函数的计数意义可知，$(E(x) - 1)^k$中$x^n/n!$的系数是将$[n]$划分为$k$个有标签的非空集合$S_1, \dots, S_k$的方法数。这些划分对应于$f$到$[k]$的满射，依据$S_i = f^{-1}(i)$（@def:surjection-count）。
:::

::: lean prop:gf-surjection-egf
:::

用二项式定理展开幂，并使用$E(x)^{k-j} = E((k-j)x)$：
$$ \bigl( E(x) - 1 \bigr)^k = \sum_{j=0}^{k} \binom{k}{j} (-1)^j E(x)^{k-j} = \sum_{n \ge 0} \Bigl( \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n \Bigr) \frac{x^n}{n!} . $$
将系数与@prop:gf-surjection-egf比较：这是第五章的公式@eq:ie-surjections，再次出现且无需包含与排除。

如果我们忘记各块的标签$1, \dots, k$，那么到$[k]$的满射就变成把$[n]$划分为$k$个非空块的分拆。每个分拆都对应$k!$个满射，因此第二类斯特林数为$S(n, k) = \operatorname{Sur}(n, k)/k!$（@prop:ie-stirling-formula）。第8章研究这些数（@def:stirling-second）。它们在$n$上的指数生成函数为
$$ \sum_{n \ge 0} S(n, k) \, \frac{x^n}{n!} = \frac{\bigl( E(x) - 1 \bigr)^k}{k!} . $$ {#eq:gf-stirling-egf}
当$k = 2$时，这个式子等于$\frac12 (E(2x) - 2E(x) + 1)$，所以对$n \ge 1$，有$S(n, 2) = \frac12 (2^n - 2) = 2^{n-1} - 1$。级数$(E(x) - 1)^k$中没有$x^k$次以下的项，所以只有满足$k \le n$的项才对$x^n$的系数有贡献。因此，对所有$k \ge 0$求@eq:gf-stirling-egf之和是一个形式幂级数（正如第5节中的无穷乘积），它统计的是把$[n]$划分为非空块的所有分拆。@exr:gf-bell-egf对此进行了研究。

## 用哪一种

两种生成函数对应相同的数列，选择取决于哪种乘积更符合计数方式。当对象仅通过大小连接，且无须分配标签时，使用普通生成函数：铺砖、由片段构成的词、硬币的组合、整数的划分以及无标签节点的树。当对象存在于带标签的点上，且标签的划分是构造的一部分时，使用指数生成函数：排列、函数、满射和集合划分。数列$n!$展示了这种差异。它的普通生成函数$\sum n! \, x^n$没有简洁形式，但其指数生成函数为$\frac{1}{1 - x}$。

::: check chk:gf-egf
1. 写出序列$2^n$和序列$(-1)^n$的指数生成函数。
2. 用@eq:gf-derangement-egf计算$D_4$。
3. 用@eq:gf-stirling-egf求$S(4, 2)$。
:::
