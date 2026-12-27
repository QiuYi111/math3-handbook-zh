---
title: 可数公理
---

在度量空间中，一点$x$周围以$B(x, 1/n)$为半径的球构成一个可数个邻域族，且$x$的每个邻域都包含其中一个。许多关于度量空间的证明都使用这个邻域族，N3 关于序列和连续性的讨论也是如此。拓扑空间未必有这样的邻域族，第2章已经表明，这时序列不足以检验连续性（@ex:tmap-cocountable）。

::: definition def:sax-first-countable (第一可数空间)
点$x$的一个邻域族$\mathcal{B}_x$称为在$x$处的邻域基，当且仅当$x$的每个邻域都包含$\mathcal{B}_x$中的某个集合。如果$X$的每个点都有可数的邻域基，就称空间$X$是**第一可数空间**。
:::

::: lean def:sax-first-countable
:::

::: definition def:sax-second-countable (第二可数空间)
如果一个空间的拓扑有可数基（@def:tsp-basis），就称它是**第二可数空间**。
:::

::: lean def:sax-second-countable
:::

度量空间是第一可数的，其邻域基可取球$B(x, 1/n)$。空间$\mathbb{R}^n$是第二可数的：以有理点为中心、有理数为半径的球构成一个可数基。第二可数空间的子空间也是第二可数的，因为可数基的迹$B \cap A$构成子空间$A$的基（@def:spq-subspace）。

N3 把一个有可数稠密子集的度量空间称为可分的（@def:mtop-separable）。在每一个拓扑空间中，同样的说法也讲得通：当$\overline{D} = X$时，集合$D \subseteq X$是稠密的；如果$X$有可数稠密子集，它就是可分空间。最后这个可数性性质比紧性弱。

::: definition def:sax-lindelof (林德勒夫空间)
一个空间$X$是** Lindelöf 空间**，当且仅当$X$的每一个开覆盖都有可数子覆盖。
:::

::: lean def:sax-lindelof
:::

紧空间是林德勒夫空间，可数空间也是如此。但具有离散拓扑的不可数集不是：由集合$\{ x \}$构成的开覆盖没有可数子覆盖。

第一个公理恢复了序列的使用。我们把$A$的闭包（@def:tsp-closure）记为$\overline{A}$。

::: theorem thm:sax-sequence-lemma (第一可数空间中的序列)
设$X$是第一可数空间。

1. 设$A \subseteq X$。点$x$属于$\overline{A}$，当且仅当存在由$A$中的点构成的序列收敛到$x$。
2. 映射$f \colon X \to Y$连续，当且仅当对$X$的每个收敛序列$x_n \to x$，都有$f(x_n) \to f(x)$。
:::

::: proof
1. 若$a_n \to x$且$a_n \in A$，则$x$的每个邻域都包含某个$a_n$，所以$x \in \overline{A}$。这一半在任何空间中成立。反之，设$x \in \overline{A}$，并令$B_1, B_2, \dots$是$x$处的一个邻域基。令$V_n = B_1 \cap \dots \cap B_n$。集合$V_n$是$x$的邻域，它们随$n$增大而缩小，且$x$的每个邻域都包含某个$V_N$。每个$V_n$都与$A$相交，所以可选取$a_n \in V_n \cap A$。$x$的某个邻域包含某个$V_N$，因此对所有$n \ge N$，它都包含$a_n$。所以$a_n \to x$。
2. 连续映射由@prop:tmap-sequential保持极限。反之，假设$f$保持极限，并设$F \subseteq Y$是闭集。令$x \in \overline{f^{-1}(F)}$。由第一部分，存在$x_n \in f^{-1}(F)$满足$x_n \to x$。于是$f(x_n) \to f(x)$，而由第一部分的前半部分，$f(x) \in \overline{F} = F$。所以$x \in f^{-1}(F)$，从而$f^{-1}(F)$是闭集。由@thm:tmap-equivalent-forms，$f$连续。
:::

::: lean thm:sax-sequence-lemma
:::

@ex:tmap-cocountable中的余可数直线不是第一可数的，因为第2部分对它不成立。第1部分也不成立：$0$属于$\mathbb{R} \setminus \{ 0 \}$的闭包，而由@prop:tsp-cocountable-sequences，没有非零点的序列收敛到$0$。

::: theorem thm:sax-second-countable (第二可数空间)
1. 第二可数空间是第一可数的、可分的，也是林德勒夫空间。
2. 对于度量空间$X$，这三种性质等价：$X$是第二可数的，当且仅当$X$是可分的，也当且仅当$X$是林德勒夫空间。
:::

::: proof
第一部分见@exr:sax-second-countable-proof。对于第二部分，可分度量空间由@exr:mtop-countable-base可知是第二可数的，而第一部分给出了其他蕴含关系。还需证明：林德勒夫度量空间是可分的。对每个$n \ge 1$，以$x \in X$为半径的球$B(x, 1/n)$覆盖$X$，所以其中可数多个球就覆盖了$X$。令$D_n$为这些球的球心构成的集合，令$D$为所有集合$D_n$的并。则$D$是可数的。设$y \in X$和$\varepsilon > 0$，取$n$满足$1/n < \varepsilon$。存在某个球$B(c, 1/n)$，其中$c \in D_n$，且该球包含$y$，所以$d(c, y) < \varepsilon$。因此$D$是稠密的。
:::

::: lean thm:sax-second-countable
:::

@ex:tsp-sorgenfrey中的索根弗雷直线$\mathbb{R}_{\ell}$以区间$[a, b)$为基。它表明去掉度量条件后，第二部分不成立。

::: proposition prop:sax-sorgenfrey (索根弗雷直线)
索根弗雷直线是第一可数的、可分的，也是林德勒夫空间。但它不是第二可数的。
:::

::: proof
区间$[x, x + 1/n)$构成$x$处的一个可数邻域基。每个满足$a < b$的区间$[a, b)$都含有有理数，所以$\mathbb{Q}$是稠密的。

设$\mathcal{B}$是一个基。对每个$x$，集合$[x, x + 1)$是开集且包含$x$，所以存在$B_x \in \mathcal{B}$使$x \in B_x \subseteq [x, x + 1)$。于是$x$是$B_x$的最小元素，所以不同的点$x$对应不同的集合$B_x$。因此$\mathcal{B}$不可数。

设$\mathcal{U}$为开覆盖。对每个$x$，选取$U_x \in \mathcal{U}$和$b_x > x$，使$[x, b_x) \subseteq U_x$。令$W$为开区间$(x, b_x)$的并。它是$\mathbb{R}$带有通常拓扑的子空间，所以是第二可数的，由@thm:sax-second-countable的第一部分，可数多个区间$(x_k, b_{x_k})$覆盖$W$。令$C = \mathbb{R} \setminus W$。对$C$中的$x < x'$，有$b_x \le x'$，因为$x' \notin (x, b_x)$。所以满足$x \in C$的区间$(x, b_x)$互不相交。每个区间都含有有理数，因此$C$是可数的。集合$U_{x_k}$覆盖$W$，而满足$x \in C$的集合$U_x$覆盖$C$。它们共同构成可数子覆盖。
:::

所以索根弗雷直线不可度量化：由@thm:sax-second-countable的第2部分，可分度量空间是第二可数的。

::: check chk:sax-countability
1. 证明第一可数空间的子空间是第一可数的。
2. 这些空间中哪些是林德勒夫空间：$\mathbb{R}$、索根弗雷直线、具有离散拓扑的不可数集？
3. 在索根弗雷直线中，序列$1/n$是否收敛于$0$？序列$-1/n$呢？
:::
