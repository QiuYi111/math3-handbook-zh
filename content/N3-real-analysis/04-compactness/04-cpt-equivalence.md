---
title: 紧致性的三种形式是同一个
---

现在，度量空间中的集合$K$有三个性质：紧致、序列紧致，以及完备且完全有界。本节证明这三个性质等价。还有一个工具把覆盖和序列联系起来：一个数，用来衡量开覆盖留下了多少余地。

::: definition def:cpt-lebesgue-number (勒贝格数)
设$\mathcal{U}$是度量空间中集合$K$的一个开覆盖。数$\delta > 0$是$\mathcal{U}$的**勒贝格数**，当且仅当对每个$x \in K$，球$B(x, \delta)$都包含于$\mathcal{U}$的某一个成员之中。
:::

::: lean def:cpt-lebesgue-number
:::

每个更小的正数仍是勒贝格数。一个覆盖不一定有勒贝格数。用区间$(1/n, 2)$覆盖$(0, 1]$的覆盖就没有：以点$x < \delta$为中心的球$B(x, \delta)$包含靠近$0$的点，但它不落在任何一个$U_n$内。

::: theorem thm:cpt-lebesgue-number (勒贝格数引理)
设$K$是度量空间$X$中的序列紧集。则$K$的每个开覆盖都有勒贝格数。
:::

::: proof
设$\mathcal{U}$是$K$的开覆盖，且没有勒贝格数。则对每个$n$，数$1/n$不能成为勒贝格数，所以存在一点$x_n \in K$，其球$B(x_n, 1/n)$不落在$\mathcal{U}$的任何成员内。子列$(x_{n_k})$收敛于点$x \in K$。选取$\mathcal{U}$中的一个成员$U$，使$x \in U$成立，再选取$r > 0$，使$B(x, r) \subseteq U$成立。

取$k$，使$d(x_{n_k}, x) < r/2$且$1/n_k < r/2$。对$y \in B(x_{n_k}, 1/n_k)$，由三角不等式得$d(y, x) < 1/n_k + r/2 < r$。所以$B(x_{n_k}, 1/n_k) \subseteq B(x, r) \subseteq U$，这与$x_{n_k}$的选取矛盾。
:::

::: lean thm:cpt-lebesgue-number
:::

@fig:cpt-lebesgue-number展示了一个矩形覆盖的勒贝格数。画图的程序对$K$中细网格上的每个点$x$计算数值$\max_i (r_i - |x - c_i|)$，其中$U_i$是以$c_i$为中心、半径为$r_i$的圆盘。以该半径、以$x$为中心的球落在最好的圆盘内。这些数值在$K$上的最小值就是最大的勒贝格数，约为$0.14$。

::: figure fig:cpt-lebesgue-number {fig=n3-cpt-lebesgue-number width=0.75}
一个矩形 $K$ 被四个开圆盘 $U_1, \dots, U_4$ 覆盖。这个覆盖的最大的勒贝格数 $\delta$ 是在所有 $K$ 中，包含某点的最佳圆盘的深度的最小值。小圆是关于该深度最小点 $x$ 的球 $B(x, \delta)$。它位于 $U_2$ 内部，以彩色绘制，并与边界相切。
:::

## 主要定理

::: theorem thm:cpt-sequential-equivalence (紧致性的三种形式)
对于度量空间$X$的一个子集$K$，下列条件等价。

1. $K$是紧的。
2. $K$是序列紧的。
3. $K$在子空间度量下完备，并且完全有界。
:::

::: proof
*(1) 蕴含 (2)。* 设$(x_n)$是$K$中的序列，并假设没有子列收敛到$K$中的点。由@lem:cpt-cluster，每个$y \in K$都有一个球$B(y, r_y)$，它只包含有限多个$x_n$对应的$n$。这些球构成$K$的开覆盖。由这些球$B(y_1, r_1), \dots, B(y_m, r_m)$构成的有限子覆盖总共只包含有限多个$x_n$对应的$n$。但每个$x_n$都属于$K$，因而落在这些球中的一个里，而指标$n$有无穷多个。矛盾。

*(2) 蕴含 (3)。* 由@prop:cpt-sequential-complete，$K$完备。假设$K$不完全有界。由@prop:cpt-net-inside，对某个$\varepsilon > 0$，$K$中没有有限点集是$K$的$\varepsilon$-网。于是@sec:cpt-totally-bounded末尾的贪心选取给出$K$中的一个序列，其任意两项之间的距离至少为$\varepsilon$。它没有子列是柯西列，所以没有子列收敛。这与 (2) 矛盾。

(3) 推出 (2)。设 $(x_n)$ 是 $K$ 中的一个序列。有限多个半径为 $1$ 的球覆盖了 $K$，因此其中有一个球 $B_1$，它包含 $x_n$ 对于无限多个索引组成的集合 $N_1$ 中的所有 $n$。有限多个半径为 $\tfrac12$ 的球覆盖了 $K$，所以其中有一个球 $B_2$，它包含 $x_n$ 对于无限多个索引组成的集合 $N_2 \subseteq N_1$ 中的所有 $n$。继续这个过程，我们得到半径为 $1/k$ 的球 $B_k$ 和无限集合 $N_1 \supseteq N_2 \supseteq \cdots$，满足 $x_n \in B_k$ 对于 $n \in N_k$ 成立。选取 $n_1 < n_2 < \cdots$ 满足 $n_k \in N_k$。对于 $j, k \ge m$，$n_j$ 和 $n_k$ 都在 $N_m$ 中，因此 $x_{n_j}$ 和 $x_{n_k}$ 分别在 $B_m$ 和 $d(x_{n_j}, x_{n_k}) < 2/m$ 中。于是 $(x_{n_k})$ 是 $K$ 中的一个柯西序列，并且由于 $K$ 是完备的，它在 $K$ 中收敛。

*(2) 推出 (1)。* 设$\mathcal{U}$是$K$的一个开覆盖。由@thm:cpt-lebesgue-number，它有勒贝格数$\delta$。由已证部分和@prop:cpt-net-inside，$K$有一个有限的$\delta$-网$\{ s_1, \dots, s_m \}$，其点都在$K$中。每个球$B(s_j, \delta)$都落在$\mathcal{U}$的某个成员$U_j$内。因为这些球覆盖$K$，所以$U_1, \dots, U_m$也覆盖它。
:::

::: lean thm:cpt-sequential-equivalence
:::

(3) 蕴含 (2) 的证明是 N1 中二分法的一种新形式。那里把一个区间一分为二，保留含有无穷多项的那一半。这里保留一个半径为$1/k$、含有无穷多项的球。$K$的完备性代替了$\mathbb{R}$的完备性。

在完备空间$X$中，由@thm:cmpl-closed-subspace，子集完备当且仅当它是闭集。这给出一种常常最容易检验的定理形式。

::: corollary cor:cpt-closed-totally-bounded (完备空间的紧集)
在完备度量空间中，一个集合是紧的，当且仅当它是闭的且完全有界。
:::

::: lean cor:cpt-closed-totally-bounded
:::

所以在完备空间中，紧性与闭有界集的差别只在于有界和完全有界之间。在$\mathbb{R}^m$和$\ell^2$中，用到了这一点（见@sec:cpt-heine-borel）。

## 推论

这个等价关系让我们可以在覆盖和序列之间自由转换。下面是三个推论。每个推论用其中一种形式都很容易证明，用其他形式则较难。

::: proposition prop:cpt-separable (紧空间是可分的)
每个紧致度量空间$K$都是可分的。
:::

::: proof
由定理可知，$K$是紧致的。对每个$n \ge 1$，选取$K$中一个有限的$(1/n)$-网$S_n$，由@prop:cpt-net-inside。集合$D = \bigcup_n S_n$是可数的。每个球$B(x, r)$属于$K$都包含$S_n$中的一个点，对所有$1/n < r$成立，因此$D$在$K$中稠密。
:::

::: lean prop:cpt-separable
:::

所以不可分的空间，例如由@thm:mtop-linf-not-separable可知的$\ell^\infty$，不是紧的。第二个推论是一种没有提及直径的康托尔交集定理，在@sec:cpt-products中证明。

第三个推论涉及距离。非空紧集$K$的两个点，可以取到距离$\operatorname{diam} K$。选取$x_n, y_n \in K$，使$d(x_n, y_n) \to \operatorname{diam} K$，由于$K$有界，这是有限的。取一个子列，使$x_n \to x$成立，再取一个子列，使$y_n \to y$成立。由三角不等式，$|d(x_n, y_n) - d(x, y)| \le d(x_n, x) + d(y_n, y)$，所以$d(x, y) = \operatorname{diam} K$。同样，对非空紧集$K$和点$p$，$K$中有一点离$p$最近。第五章从紧集上连续函数的一个定理推出这两个结论。

::: check chk:cpt-equivalence
1. 对$\mathbb{R}$中的序列$x_n = n$，证明 (1) 蕴含 (2) 的哪一步失效？找出证明构造的开覆盖。
2. 求覆盖$[0, 1]$的区间$[0, \tfrac23)$和$(\tfrac13, 1]$的勒贝格数，这两个区间在$[0, 1]$中是开的。
3. 举一个完备且有界但不紧的度量空间，再举一个完全有界但不紧的度量空间。
:::
