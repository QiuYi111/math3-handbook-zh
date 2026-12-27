---
title: 并集与乘积
---

假设开场里的两家旅馆都已住满，而且两家都要在冬天关门。一家旅馆能把两家的客人都住下吗？能：把第一家旅馆的客人安排在偶数房间，把第二家旅馆的客人安排在奇数房间。那如果是无穷多家住满的旅馆，每家对应一个自然数呢？本节说明答案仍然是肯定的，而且证明需要用到一点选择公理。

## 乘积与有限并集

::: proposition prop:card-product-countable (可数集的乘积)
如果$A$和$B$是可数的，那么$A \times B$是可数的。
:::

::: proof
由@prop:countable-iff-injection，取单射函数$f \colon A \to \mathbb{N}$和$g \colon B \to \mathbb{N}$。用$h(a, b) = \pi(f(a), g(b))$定义$h \colon A \times B \to \mathbb{N}$，其中配对函数是$\pi$（见@prop:card-pairing）。若$h(a, b) = h(a', b')$，则由$\pi$是单射得$(f(a), g(b)) = (f(a'), g(b'))$，所以$f(a) = f(a')$且$g(b) = g(b')$，因而$a = a'$且$b = b'$。所以$h$是单射，$A \times B$是可数的。
:::

::: lean prop:card-product-countable
:::

对$k$作归纳可知，可数个可数集的乘积$A_1 \times \dots \times A_k$是可数的。例如$\mathbb{Z}^3$，即坐标为整数的空间点的集合，是可数的；对每个$k$，$\mathbb{Q}^k$也是可数的。

::: proposition prop:card-union-two (两个可数集的并)
如果$A$和$B$是可数的，那么$A \cup B$是可数的。
:::

::: proof
取单射函数$f \colon A \to \mathbb{N}$和$g \colon B \to \mathbb{N}$。用下面的方式定义$h \colon A \cup B \to \mathbb{N}$：
$$ h(x) = \begin{cases} 2 f(x) & \text{if } x \in A, \\ 2 g(x) + 1 & \text{if } x \in B \setminus A. \end{cases} $$
$A \cup B$中每个元素恰好得到一个值，因为两种情况互不重叠。设$h(x) = h(y)$。若这个值是偶数，则$x, y \in A$且$2f(x) = 2f(y)$，所以$x = y$。若它是奇数，则$x, y \in B$且$2g(x) + 1 = 2g(y) + 1$，所以$x = y$。所以$h$是单射。
:::

这个证明就是两家旅馆的冬季方案。由归纳法，有限多个可数集的并是可数的。

## 可数并

::: proposition prop:card-countable-union (可数个可数集的并)
设$(A_k)_{k \in \mathbb{N}}$是可数集族。则并集$\bigcup_{k \in \mathbb{N}} A_k$是可数的。
:::

::: proof
设$U = \bigcup_{k} A_k$和$K = \{k \in \mathbb{N} \mid A_k \neq \varnothing\}$。若$K$为空，则$U$为空，也是可数的。否则，对每个$k \in K$，选取一个满射函数$g_k \colon \mathbb{N} \to A_k$；由@prop:countable-iff-injection可知这样的函数存在。由$G(k, n) = g_k(n)$定义$G \colon K \times \mathbb{N} \to U$。每个$x \in U$都属于某个$A_k$，所以$k \in K$，且对某个$n$，有$x = g_k(n)$。因此$G$是满射。集合$K \times \mathbb{N}$是$\mathbb{N} \times \mathbb{N}$的子集，所以它在@prop:card-pairing和@cor:card-subset-countable中是可数的。因此，由@cor:card-image-countable可知$U$可数。
:::

对于酒店而言：酒店$k$的客人$n$前往房间$\pi(k, n)$。每间房间最多容纳一名客人，当某些酒店的客人较少时，有些房间会空着。

::: remark rem:card-countable-choice (选择公理用在哪里)
证明为每个$k$选取一个满射$g_k$。这要做无穷多次选择，而没有任何规则告诉我们选哪个满射。每个集合$A_k$都有很多种列表，题设中没有任何条件能选定其中一种。可以做出这样一列选择的原则，叫做可数选择公理。它是第五章中介绍的选择公理的一种弱形式。1963年，所罗门·费弗曼和阿兹里尔·莱维证明：不用任何选择公理，集合论通常的公理无法证明这一命题。他们甚至无法排除$\mathbb{R}$是可数个可数集的并。实际应用中，这些集合通常自带列表，这时就不需要选择。例如$\mathbb{Q} = \bigcup_{b \geq 1} \{\frac ab \mid a \in \mathbb{Z}\}$，且每一部分的列表$a \mapsto \frac{z(a)}{b}$都由公式给出。数学家和 Lean 的 Mathlib 都接受选择公理，本书也接受。证明用到它时，我们会说明。
:::

## 有限列表

::: proposition prop:card-finite-sequences (由自然数组成的有限列表)
设$L$是所有由自然数组成的有限列表$(a_1, \dots, a_k)$的集合，长度$k \geq 0$任意。则$L$是可数无穷的。
:::

::: proof
设$p_1 = 2$、$p_2 = 3$、$p_3 = 5, \dots$是按递增顺序排列的质数。把列表$(a_1, \dots, a_k)$映到
$$ c(a_1, \dots, a_k) = p_1^{a_1 + 1} \, p_2^{a_2 + 1} \cdots p_k^{a_k + 1} , $$
并把空列表映到$c() = 1$。假设两个列表的值$N$相同。由算术基本定理（@thm:fundamental-theorem-arithmetic），$N$的质因数分解只有一种。列表的长度就是能整除$N$的质数的个数。这些质数是$p_1, \dots, p_k$，因为每个指数$a_i + 1$都至少为 1。条目$a_i$比$p_i$的指数小 1。所以这两个列表相等，$c$是单射。因此$L$可数。它也是无穷的，因为长度为 1 的列表$(n)$已经构成$\mathbb{N}$的一个副本。
:::

例如$c(2, 0, 1) = 2^3 \cdot 3^1 \cdot 5^2 = 600$，数$90 = 2 \cdot 3^2 \cdot 5$就是$c(0, 1, 0)$。数$10 = 2 \cdot 5$不是$c$的值，因为 3 不整除它。这是允许的：$c$是单射，不是满射。指数取$a_i + 1$，而不是$a_i$，这样即使条目是零，它对应的质数仍会留在分解中。列表$(1)$和$(1, 0)$得到不同的数，分别是$4$和$12$。

这个命题有很多推论。每个有限文本都是由字母组成的有限列表，而任何有限字母表中的字母都可以编号。所以，任何有限字母表中的所有有限文本组成的集合都是可数的。这包括人们能写出的所有书、所有证明和所有计算机程序。

::: example ex:card-polynomials (整系数多项式)
整系数多项式$c_0 + c_1 x + \dots + c_k x^k$由其系数列表$(c_0, \dots, c_k)$给出。利用@ex:card-integers中的双射$z \colon \mathbb{N} \to \mathbb{Z}$，这些列表对应自然数列表。所以整系数多项式的集合$\mathbb{Z}[x]$是可数的。@exr:card-algebraic-countable利用这一点来证明：这类多项式的根组成的集合是可数的。
:::

::: pitfall pit:card-infinite-product
本节的乘积中，因数只有有限个。由自然数组成的所有无限序列的集合，即无限乘积$\mathbb{N} \times \mathbb{N} \times \cdots$，是不可数的。由 0 和 1 组成的所有无限序列的集合也不可数。下一节会证明这一点。有限列表可数；无限序列不可数。
:::

::: pitfall pit:card-union-uncountable-index
@prop:card-countable-union讲的是以$\mathbb{N}$为索引的集合族。由不可数多个单元素集组成的并，可能不可数：$\mathbb{R} = \bigcup_{x \in \mathbb{R}} \{x\}$。
:::

::: check chk:card-unions
1. 在有无穷家酒店的冬季计划中，计算第 3 家酒店第 2 位客人的房间。
2. 找出满足$c(a_1, \dots, a_k) = 2^2 \cdot 3^4 \cdot 5 = 1620$的列表$(a_1, \dots, a_k)$。
3. 为什么平面上坐标为有理数的点组成的集合是可数的？
:::
