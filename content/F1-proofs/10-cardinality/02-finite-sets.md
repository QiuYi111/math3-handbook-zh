---
title: 有限集
---

数一个集合的元素时，你会一个接一个地指着它们，说“一、二、三、四、五”。这样数数，就建立了一个从$\{1, 2, 3, 4, 5\}$到该集合的双射。如果朋友按另一种顺序数同一个集合，朋友也会数到“五”为止。这看起来很简单，但它其实是一个定理，本节会证明它。证明的依据是：$n + 1$个对象永远放不进$n$个位置，否则至少有两个对象会占用同一个位置。

## 有限集与无限集

::: definition def:finite-set (有限集)
如果存在$n \in \mathbb{N}$，使得$A \approx \{1, 2, \dots, n\}$，就称集合$A$是**有限的**。当$n = 0$时，集合$\{1, \dots, n\}$是空集。不是有限的集合称为**无限的**。
:::

因此，$\{a, e, i, o, u\}$是有限的，因为它与$\{1, 2, 3, 4, 5\}$等势，而空集也是有限的。要说明一个集合是无限的，必须证明它与任何一个集合$\{1, \dots, n\}$都不等势。我们将在本节末尾对$\mathbb{N}$做这件事。

## 从 n+1 个元素到 n 个元素没有单射

::: theorem thm:no-injection-succ (从 n+1 个元素到 n 个元素没有单射)
对于每个$n \in \mathbb{N}$，都不存在从$\{1, \dots, n + 1\}$到$\{1, \dots, n\}$的单射。
:::

::: proof
我们对$n$用数学归纳法（@thm:induction）。

基础情形：$n = 0$。从$\{1\}$到$\varnothing$根本不存在函数，因为元素1没有对应的值。

归纳步骤。设$n \in \mathbb{N}$，并假设不存在从$\{1, \dots, n + 1\}$到$\{1, \dots, n\}$的单射。假设$f \colon \{1, \dots, n + 2\} \to \{1, \dots, n + 1\}$是单射。我们来构造从$\{1, \dots, n + 1\}$到$\{1, \dots, n\}$的单射$g$，这与假设矛盾。分两种情况。

情况1：没有$k \leq n + 1$满足$f(k) = n + 1$。那么令$g$在$\{1, \dots, n + 1\}$上的取值等于$f$。它的取值都在$\{1, \dots, n\}$中，并且是单射，因为$f$是单射。

情况2：有某个$k \leq n + 1$满足$f(k) = n + 1$。由于$f$是单射，这个$k$是唯一的，并且$f(n + 2) \neq n + 1$。在$\{1, \dots, n + 1\}$上定义$g$：令$g(k) = f(n + 2)$，且当$i \neq k$时令$g(i) = f(i)$。于是$g$与$f$相同，只是元素$k$的取值变成了$n + 2$的取值。$g$的每个取值都是某个$f(i)$，其中$i \neq k$，而这个值不等于$n + 1$，所以$g$的值都在$\{1, \dots, n\}$中。设$g(i) = g(j)$满足$i \neq j$。如果$i$和$j$都不是$k$，那么$f(i) = f(j)$，从而$i = j$，矛盾。如果$i = k$，那么$f(n + 2) = g(k) = g(j) = f(j)$，其中$j \leq n + 1$，于是$j = n + 2$，又是矛盾。$j = k$的情形也一样。所以$g$是单射。

两种情况都得出矛盾。因此$f$不存在，命题对$n + 1$成立。
:::

::: lean thm:no-injection-succ
:::

第二种情况是证明的关键。元素$k$占了最大值$n + 1$，于是我们让$k$取最后一个元素$n + 2$的值，并去掉$n + 2$。这样最大值就空出来了，问题也缩小了一个元素。

::: corollary cor:card-no-injection (向更小集合没有单射)
如果$m > n$，那么不存在从$\{1, \dots, m\}$到$\{1, \dots, n\}$的单射。
:::

::: proof
如果$f$是这样的函数，那么$f$限制在$\{1, \dots, n + 1\}$上仍然是单射，因为$n + 1 \leq m$。这与@thm:no-injection-succ矛盾。
:::

## 元素个数

::: corollary cor:card-well-defined (有限集的元素个数是确定的。)
如果$A \approx \{1, \dots, m\}$且$A \approx \{1, \dots, n\}$，那么$m = n$。
:::

::: proof
由@prop:card-equinumerous-equivalence可知，$\{1, \dots, m\} \approx \{1, \dots, n\}$。假设$m \neq n$，不妨设$m > n$。那么从$\{1, \dots, m\}$到$\{1, \dots, n\}$的双射是单射，这与@cor:card-no-injection矛盾。$m < n$的情形也一样，只需考虑逆双射。
:::

::: definition def:cardinality-finite (有限集合的元素个数)
设$A$是有限集。满足$A \approx \{1, \dots, n\}$的唯一$n \in \mathbb{N}$，叫做$A$的元素个数，也就是它的**基数**。记作$\lvert A \rvert = n$。
:::

这就是第四章的$\lvert A \rvert$，现在有了定义。数一个集合，就是建立从$\{1, \dots, n\}$到它的双射；@cor:card-well-defined说明，对同一个集合怎么数，得到的$n$都一样。由@prop:card-equinumerous-equivalence可知，两个有限集等势，当且仅当它们元素个数相同。

这个定理还有通俗的说法。把10封信放进9个信箱，至少有一个信箱里会有两封信。@fig:pigeonhole画出了最小而又有趣的情形。

::: corollary cor:card-pigeonhole (抽屉原理)
设$A$和$B$是有限集，且$\lvert A \rvert > \lvert B \rvert$。那么每个函数$f \colon A \to B$都有两个不同的元素$a \neq a'$，满足$f(a) = f(a')$。
:::

::: proof
设$m = \lvert A \rvert$，$n = \lvert B \rvert$，并取双射$u \colon \{1, \dots, m\} \to A$和$v \colon B \to \{1, \dots, n\}$。如果$f$是单射，那么由@prop:comp-injective可知，$v \circ f \circ u$是从$\{1, \dots, m\}$到$\{1, \dots, n\}$的单射函数，且$m > n$。这与@cor:card-no-injection矛盾。
:::

这就是**抽屉原理**。它是“较大的集合不能单射到较小的集合”在有限集上的说法，有很多用途，结果常出人意料。

::: figure fig:pigeonhole {fig=f1-pigeonhole width=0.55}
一个从五个元素集合到四个元素集合的函数。两条箭头始终指向同一个元素；这里是从 2 和 5 出发的箭头，已用颜色标出。
:::

::: example ex:card-pigeonhole-socks (袜子与生日)
1. 抽屉里有黑、白、灰三种颜色的袜子。在黑暗中摸出4只袜子，其中两只颜色相同：因为“袜子对应颜色”这个函数，是从4只袜子到3种颜色的映射。
2. 在367个人中，至少有两个人同一天生日，因为一年最多有366天。
3. 任意6个整数中，总有两个整数之差能被5整除。函数“整数除以5的余数”，把6个整数映到5个余数$0, 1, 2, 3, 4$。余数同为$r$的两个整数可写成$5q + r$和$5q' + r$，它们的差是$5(q - q')$。
:::

::: example ex:card-pigeonhole-points (正方形内的五个点)
在边长为2的正方形中放5个点，那么其中两个点的距离不超过$\sqrt{2}$。把正方形切成4个边长为1的小正方形。5个点放进4个小正方形：根据抽屉原理，有两个点落在同一个小正方形里；而边长为1的正方形内任意两点的距离，不超过它的对角线长$\sqrt{2}$。（落在切割线上的点属于两个小正方形，把它算进其中一个即可。）
:::

## 有限集的子集

::: proposition prop:card-subset-finite (有限集的子集)
设$A$为有限集，$S \subseteq A$。则$S$是有限集且$\lvert S \rvert \leq \lvert A \rvert$。若$\lvert S \rvert = \lvert A \rvert$，则$S = A$。
:::

::: proof
先设$A = \{1, \dots, n\}$。我们对$n$用数学归纳法。当$n = 0$时，唯一的子集是$S = \varnothing = A$，它有0个元素。

假设该命题对$\{1, \dots, n\}$成立，设$S \subseteq \{1, \dots, n + 1\}$。若$n + 1 \notin S$，则$S \subseteq \{1, \dots, n\}$。由假设可知，$S$是有限的，且$\lvert S \rvert \leq n < n + 1$。若$n + 1 \in S$，令$S' = S \setminus \{n + 1\}$，它是$\{1, \dots, n\}$的一个子集。由假设可知，$S'$是有限的，且$k = \lvert S' \rvert \leq n$。取一个双射$b \colon \{1, \dots, k\} \to S'$，并令$b(k + 1) = n + 1$来延拓它。延拓后的函数是从$\{1, \dots, k + 1\}$到$S$的双射，因此$\lvert S \rvert = k + 1 \leq n + 1$。若$\lvert S \rvert = n + 1$，则第一种情况不可能，而第二种情况下$k = n$，所以由假设得$S' = \{1, \dots, n\}$，且$S = \{1, \dots, n + 1\}$。

现在设$A$是任意有限集，且$\lvert A \rvert = n$，并设$u \colon A \to \{1, \dots, n\}$是一个双射。那么$u$给出从$S$到$\{1, \dots, n\}$的子集$u(S)$的双射。由第一部分可知，$u(S)$是有限的，至多有$n$个元素，所以$S$也是有限的。若$\lvert S \rvert = n$，则$u(S) = \{1, \dots, n\}$，又因为$u$是双射，所以$S = A$。
:::

::: proposition prop:card-finite-proper-subset (有限集比它的真子集大。)
有限集不与它自身的任何真子集等势。
:::

::: proof
设$A$是有限的，且$S \subsetneq A$。由@prop:card-subset-finite可知，$S$是有限的，且$\lvert S \rvert \leq \lvert A \rvert$，如果等号成立就会得到$S = A$。所以$\lvert S \rvert < \lvert A \rvert$，且由@cor:card-well-defined得$S \not\approx A$。
:::

::: proposition prop:card-nat-infinite (自然数构成一个无限集合。)
集合$\mathbb{N}$是无限的。更一般地，如果存在一个单射函数$f \colon \mathbb{N} \to A$，那么集合$A$就是无限的。
:::

::: proof
函数$n \mapsto n + 1$是从$\mathbb{N}$到它的真子集$\mathbb{N} \setminus \{0\}$的双射，如@ex:card-hilbert-hotel所示。如果$\mathbb{N}$是有限的，这就与@prop:card-finite-proper-subset矛盾。对于第二个结论，$f$是从$\mathbb{N}$到$A$的子集$f(\mathbb{N})$的双射。如果$A$是有限的，那么由@prop:card-subset-finite可知$f(\mathbb{N})$是有限的，$\mathbb{N}$也是有限的。
:::

所以$\mathbb{Z}$、$\mathbb{Q}$和$\mathbb{R}$都是无限的，因为它们都包含$\mathbb{N}$。1888年，理查德·戴德金把@prop:card-finite-proper-subset反过来，用它作为定义：一个集合与它的一个真子集等势时，它就是无限的。这两个定义是一致的，但要证明我们意义下的每个无限集都包含$\mathbb{N}$的一个副本，需要用到选择公理的某种形式（@exr:card-infinite-countable-subset）。

::: pitfall pit:card-pigeonhole-direction
鸽巢原理指出，某个笼子中会有两只鸽子。它没有说明是哪个笼子，也没有说每个笼子都有一只鸽子。当有5只鸽子和4个笼子时，可能有三个笼子是空的。
:::

::: pitfall pit:card-finite-counting
“一个一个地数元素”并不能证明一个集合是有限的，因为总有数完的时候。一个集合是有限的，是指它与某个$\{1, \dots, n\}$之间存在双射。例如，由@thm:infinitely-many-primes可知，素数集合不存在这样的双射，尽管你可以数出它的一百万个元素。
:::

::: check chk:card-finite
1. 证明@thm:no-injection-succ的过程中，哪一步利用了$f$是单射的性质来推出$f(n + 2) \neq n + 1$？
2. 用鸽巢原理说明：任意13个人中，有两个人出生在同一个月。
3. 为什么集合$\{n^2 \mid n \in \mathbb{N}\}$是无限的？
:::
