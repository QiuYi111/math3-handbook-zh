---
title: 答案与解法
---

## 自我检测

::: answer chk:capm-opening
1. 两张卡片的和是$(1, 2, 2, 1)$对3取模。第三张卡片是它的相反数，$(2, 1, 1, 2)$。
2. 有$\binom{3^n}{2}$组点，每条直线包含其中3个点。所以有$\frac{3^n (3^n - 1)}{6}$条直线。对于$n = 4$来说是$\frac{81 \cdot 80}{6} = 1080$。
3. 中间的正方形有$x_1 = x_2 = 0$，其大点是四个顶点。第三个点具有相同的$x_1$和$x_2$，因此位于同一个正方形中。对于同一边上的两个顶点，它是该边的中点；对于相对的两个顶点，它是中心点0。
:::

::: answer chk:capm-nullstellensatz
1. 最高次数是3，且$x^2 y$和$x y^2$都具有这个次数。因此，尺寸$\lvert S_1 \rvert \ge 3$和$\lvert S_2 \rvert \ge 2$足够，尺寸$\lvert S_1 \rvert \ge 2$和$\lvert S_2 \rvert \ge 3$也足够。
2. 权重$w_S(a)$需要每个差值$a - b \ne 0$的逆元。证明还使用了次数至多为$t$的非零多项式最多有$t$个零点这一性质。在像$\mathbb{Z}_6$这样的环中，这两点都可能不成立。
3. 那么第一个乘积的总次数为$n$，其含$x_1 \cdots x_n$的项可能抵消第二个乘积中的对应项。对于超平面$x_i = 1$，两个乘积相等且为$f = 0$。
:::

::: answer chk:capm-regular-subgraph
1. 有 7 个顶点和 $14 + 1 = 15$ 条边。因此我们有 7 个关于 15 个变量的二次方程，以及 $2 \cdot 7 = 14 < 15$。
2. 一个解可能有$x_e = 1$和$x_{e'} = 2$。然后$x_e + x_{e'} = 0$，尽管选择了两条边。正方形将每条选择的边计为1。
3. 存在一个非空的边集，其中每个顶点的度数为 0、3 或 6。
:::

::: answer chk:capm-slice-rank
1. 它是1。该函数不为0，它是以$u(x) \, g(y, z)$为切片，由$u = 1$和$g = 1$构成的。
2. 零向量的支持是空集。不可能存在一个非零坐标。向量 $(1, -1, 0)$ 有两个，$(1, 1, -2)$ 有三个。因此，支持分别是 $\emptyset$，所有两两组合以及整个集合。最后一个向量有 $3 > 2 = \dim V$ 个非零坐标。因此，该引理给出的下界是可以被超越的。
3. 对于$y \ne z$，所有项$\lambda(x) \, T(x, y, z)$均为0，因此$M$是对角矩阵。这就是第二个事实。第一个事实给出$M(y, y) = \lambda(y) \, T(y, y, y) \ne 0$在$\lambda$的支撑集上的值，因此秩较大。
:::

::: answer chk:capm-cap-sets
1. 我们有 $\lfloor \frac 83 \rfloor = 2$。所以 $M(4) = 1 + 4 + 10 = 15$ 和 $3M(4) = 45$。
2. 仅在第一个不等式中，当$T$位于$A \times A \times A$的对角线之外时为0。如果$A$包含一条线$x, y, z$，则$T(x, y, z) = 1$中的点不同，且@lem:capm-diagonal不成立。
3. 它给出$3 \cdot 2.7552^{10}$，约为$75\,600$。这比$3^{10} = 59\,049$还要大，因此无法说明问题。数字$3M(10) = 15\,579$几乎小五倍。
:::

::: answer chk:capm-sunflowers
1. 对于$\{1\}, \{2\}, \{3\}$每个点属于一个集合，因此$T = 1 \cdot 1 \cdot 1 = 1$。这是一个具有空核的太阳花。对于三组配对，每个点恰好属于两个集合，因此$T = 0$，它们不是太阳花。
2. 因子$n + 1$，因为只有一个集合族$\mathcal{F}_a$。
3. 在$\mathbb{F}_3$中，$2 - s$对于$s = 0, 1, 2, 3$的值为$2, 1, 0, 2$。只有$s = 2$给出0，所以$\mathbb{F}_3$成立。在$\mathbb{F}_2$中，也$s = 0$给出0，因此一个位于所有三个集合之外的点使得$T = 0$，且证明失败。
:::

::: answer chk:capm-constructions
1. $c(7) \ge c(1) \, c(6) \ge 2 \cdot 112 = 224$。其他乘积最多给出$9 \cdot 20 = 180$。对于维数 10，最好的乘积是$c(4) \, c(6) \ge 20 \cdot 112 = 2240$。乘积$c(5)^2 \ge 45^2 = 2025$更小。
2. 它们是由$\mathcal{B}$中三元组$456$、$356$、$246$、$235$、$234$、$145$、$136$、$134$、$126$、$125$构成的集合的补集。
3. 在情况$i = j < k$中，第三个词在位置$i$处有一个属于$A_1$的字母，因此条件1用于处理$A_1$。在情况$i < j = k$中，第一个词在位置$j$处有一个属于$A_2$的字母，因此条件用于处理$A_2$。对于下标的每一种顺序，我们都需要其中的一种情况。
:::

::: answer chk:capm-limits
1. 两个和$x_1 + y_1 + z_1$与$x_2 + y_2 + z_2$均为0。六个和$x_1 + y_1 + z_2$、$x_1 + y_2 + z_1$、$x_2 + y_1 + z_1$、$x_1 + y_2 + z_2$、$x_2 + y_1 + z_2$、$x_2 + y_2 + z_1$均不为0。对于$n = 1$，三元组$(0, 0, 0)$和$(1, 1, 1)$是一个例子。六个混合和为1或2。
2. 多项式$T$在$\mathbb{F}_3^n$上的$r$个切片之和，对每个大小为$N$的三色无和集都给出$N \le r$。由@rem:capm-sharp可知，当$n$很大时，存在这样的集合，其三元组个数超过$2.7^n$。因此对每种分组方式都有$r > 2.7^n$。
3. 它给出$c(n)^{1/n} \le 3 \cdot \big( \frac Cn \big)^{1/n}$。对于$n \to \infty$，第二个因子趋于1。因此我们只得到极限3。
:::

::: answer chk:capm-computing
1. 过两个起点的直线上的第三个点是$(2, 0)$、$(0, 2)$和$(2, 2)$。因此$(1, 1)$、$(1, 2)$和$(2, 1)$可以自由选取。这三个点的第一坐标分别是$1, 1, 2$，所以它们不共线。但$(1, 1) + (1, 2) + (1, 0) = 0$、$(1, 1) + (2, 1) + (0, 1) = 0$、$(1, 2) + (2, 1) + (0, 0) = 0$。因此它们中任意两点互相排斥，每一点都给出一个含4个点的帽。
2. 平面的仿射群有$9 \cdot 48 = 432$个元素。它把$(0, e_1, e_2)$恰好一次地送到每个不在同一条直线上的有序三点组。每个这样的三点组都包含在3个含4个点的帽中。由此得到$3 \cdot 432$个（帽，其中的有序三点组）对。每个帽包含$4 \cdot 3 \cdot 2 = 24$个有序三点组，因此共有$\frac{3 \cdot 432}{24} = 54$个帽。
3. 不会。这些类的点数分别是$4, 4, 1$或$4, 3, 2$或$3, 3, 3$，对应的点对数分别是$12$、$10$或$9$。我们需要在$13$个类中共有$4 \binom 92 = 144$个点对。类点数取$9, 0, 4$时给出$108 + 36 = 144$，所以没有矛盾。
:::

## 练习题

::: solution exr:capm-third-card
1. 和是 $(2, 2, 2, 1)$，其相反数是 $(1, 1, 1, 2)$。在坐标中我们读出 $0, 2, 1$，然后是 $1, 1, 1$，接着是 $2, 0, 1$ 和 $1, 0, 2$。每一个都是全相等或全不相同。
2. 其余80张卡片中的每一张都恰好与给定卡片在同一条直线上，而每条直线上还有另外两张卡片。所以共有40条直线。
3. 在每个坐标中，值$0, 1, 2$各出现在27张卡片上。所以全部81个点的和为0。这26条直线的和也为0。因此最后三张卡片的和为0，而它们互不相同，所以它们构成一条直线。
:::

::: solution exr:capm-bowl
设集合中有三个点，它们的和为0，且它们的第一个坐标是$a_1, a_2, a_3$，第二个坐标是$b_1, b_2, b_3$。$\mathbb{F}_3$中三个和为0的元素要么全相等，要么互不相同。在第一种情况下，它们的平方和是$3a^2 = 0$。在第二种情况下，平方和是$0 + 1 + 1 = 2$。第三个坐标的和为
$$ (a_1^2 + a_2^2 + a_3^2) + (b_1^2 + b_2^2 + b_3^2) = 0 . $$
每个括号的值是 0 或 2。和$0 + 2 = 2$与$2 + 2 = 1$都不为 0，所以两个括号都为 0。于是$a_i$都相等，$b_i$也都相等，这三个点相同。由@eq:capm-all-equal可知，这个集合是帽。
:::

::: solution exr:capm-m-three
0次：$1$。1次：$x_1, x_2, x_3$。2次：$x_1^2, x_2^2, x_3^2, x_1 x_2, x_1 x_3, x_2 x_3$。次数的上界是$\frac{2 \cdot 3}{3} = 2$，因此为$M(3) = 1 + 3 + 6 = 10$。

映射$\alpha_i \mapsto 2 - \alpha_i$将次数$k$变为$6 - k$。所以次数至少为 4 的单项式也有 10 个，次数为 3 的单项式有$27 - 20 = 7$个。它们是$x_1 x_2 x_3$以及满足$i \ne j$的六个单项式$x_i^2 x_j$。
:::

::: solution exr:capm-product-rank
$T$是$u(x) \, g(y, z)$沿$g(y, z) = v(y) \, w(z)$的切片。因此它的切片秩至多为1，并且恰好当$T = 0$时切片秩为 0，也就是当$u, v, w$中有一个是零函数时。

设$A = B = C = \{0, 1\}$，并设$T(x, y, z)$在$y = z$时为1，否则为0。这是一个切片。如果它是$u(x) \, v(y) \, w(z)$，那么由$T(0, 0, 0) = T(0, 1, 1) = 1$可得$u(0), v(0), w(1) \ne 0$，所以$T(0, 0, 1) \ne 0$。但$T(0, 0, 1) = 0$。
:::

::: solution exr:capm-all-functions
1. 考虑多项式$e_a(x) = \prod_{i=1}^{n} \big( 1 - (x_i - a_i)^{p-1} \big)$。若对某个$i$有$x_i \ne a_i$，则此因子为$1 - 1 = 0$。在$a$处，所有因子都是 1。每个变量的指数至多为$p - 1$。
2. 函数$g$由$\sum_a g(a) \, e_a(x)$给出，所以至少有一个多项式。指数至多为$p - 1$的多项式有$p^{p^n}$个，因为有$p^n$个单项式。函数的个数也是$p^{p^n}$。从有限集到同样大小的集合上的满射是双射。所以每个函数恰好对应一个多项式。
3. 若$g$只在$a$处不为 0，则它的多项式是$g(a) \, e_a(x)$。项$-x_i^{p-1}$的乘积给出单项式$\pm g(a) \, x_1^{p-1} \cdots x_n^{p-1}$。所以总次数是$n(p-1)$，这是可能的最大次数。这是@thm:capm-chevalley的证明中的第二个乘积。
:::

::: solution exr:capm-cauchy-davenport
1. 设$g \in \mathbb{F}_p$。集合$A$和$\{g - b : b \in B\}$一共含有超过$p$个元素。所以它们有一个公共元素$a = g - b$，从而$g = a + b$。因此$\lvert A + B \rvert = p$。
2. 设$\lvert A \rvert = s + 1$，且$\lvert B \rvert = t + 1$，所以$s + t = \lvert A \rvert + \lvert B \rvert - 2 \le p - 2$。假设$\lvert A + B \rvert \le s + t$。我们选取一个集合$C \subseteq \mathbb{F}_p$，使得$A + B \subseteq C$且$\lvert C \rvert = s + t$。设$f(x, y) = \prod_{c \in C} (x + y - c)$。它的总次数是$s + t$。$x^s y^t$的系数来自$(x + y)^{s+t}$中的那一项，其值为$\binom{s+t}{s}$。这个数整除$(s + t)!$，并且由于$s + t < p$，它不被$p$整除。由@thm:capm-nullstellensatz可知存在$a \in A$和$b \in B$，使得$f(a, b) \ne 0$。但由$a + b \in C$得到$f(a, b) = 0$，矛盾。所以$\lvert A + B \rvert \ge s + t + 1$。

两个区间$\{0, \dots, s\}$和$\{0, \dots, t\}$满足$s + t < p$，其和为$\{0, \dots, s + t\}$。因此该界无法改进。
:::

::: solution exr:capm-double-cover
我们从列表中删去一个超平面。除 0 以外的每个顶点仍至少被覆盖一次，而 0 未被覆盖。由@thm:capm-cube-cover可知，其余$m - 1$个超平面至少有$n$个。该定理允许超平面重复，因为它的证明只用到乘积。所以$m \ge n + 1$。

对于$m = n + 1$，取$x_i = 1$作为$i = 1, \dots, n$和$x_1 + \dots + x_n = 1$。含有两个或更多 1 的顶点位于前$n$个超平面中的两个或更多个里。只有一个 1 的顶点位于其中一个里，并且位于最后一个超平面里。原点不在其中任何一个里。对于$n = 1$，列表是超平面$x_1 = 1$出现两次。

若除 0 以外的每个顶点都必须被覆盖三次，那么同样的论证只能得到$m \ge n + 2$。A. Clifton 和 H. Huang 证明了$n \ge 2$时的正确数值是$n + 3$[@cliftonhuang2020]。
:::

::: solution exr:capm-permutation
1. 设$S = \{b_1, \dots, b_k\}$。假设对某点$s \in S^k$有$f(s) \ne 0$。则对$i \ne j$有$s_i \ne s_j$，所以对某个排列$\sigma$有$s_i = b_{\sigma(i)}$。另外，对$i \ne j$有$a_i + s_i \ne a_j + s_j$，所以这些和互不相同。因此我们需要一个$S^k$中的点，满足$f \ne 0$。
2. 共有$\binom k2$对$i < j$，所以$f$的总次数至多为$k(k-1)$。达到这个次数的项来自不含$a_i$和$a_j$的部分。因此它们是下式的各项：
$$ \prod_{i < j} (x_i - x_j)^2 = \Big( \sum_{\pi} \operatorname{sgn}(\pi) \, x_1^{\pi(1)} \cdots x_k^{\pi(k)} \Big)^2 . $$
对所有的$i$，由满足$\pi'(i) = k - 1 - \pi(i)$的配对$\pi, \pi'$得到$x_1^{k-1} \cdots x_k^{k-1}$。对每个$\pi$，都有一个这样的$\pi'$。它是先取$\pi$，再接着取将$\{0, \dots, k-1\}$的顺序反转的映射。这个映射有$\binom k2$个逆序，所以$\operatorname{sgn}(\pi') = (-1)^{\binom k2} \operatorname{sgn}(\pi)$。系数是$(-1)^{\binom k2} \, k!$，且它不被$p$整除，因为$k < p$。

所以 $\deg f = k(k-1)$，每个指数是 $t_i = k - 1$，且 $\lvert S \rvert = k > t_i$。由 @thm:capm-nullstellensatz可知该点存在。
:::

::: solution exr:capm-line-counts
1. $A$的$\binom s2$对点中，每一对都落在一条直线上，且它的第三点不在$A$中。所以有$\binom s2$条直线恰好含两个点。每个点都落在$\frac{3^n - 1}{2}$条直线上，所以$A$的点数在各条直线上的总和是$s \cdot \frac{3^n - 1}{2}$。恰含两个点的直线贡献$2 \binom s2 = s(s-1)$。所以有$s \cdot \frac{3^n - 1}{2} - s(s-1)$条直线恰好含一个点。其余直线一个点也不含。总共有$\frac{3^n(3^n - 1)}{6}$条直线。
2. 在四维空间中，有1080条直线，每个点有40条直线通过。

| 帽 | 两个点 | 一个点 | 没有点 |
| --- | --- | --- | --- |
| 乘积，$s = 16$ | 120 | $640 - 240 = 400$ | 560 |
| 20 个点 | 190 | $800 - 380 = 420$ | 470 |

3. 设 $A$ 和 $B$ 是完备的，且设 $(u, v) \notin A \times B$。若 $u \notin A$，则存在不同的点 $a, a' \in A$，满足 $a + a' + u = 0$，因为 $A \cup \{u\}$ 不是帽。若 $v \notin B$，同理存在 $b, b' \in B$，满足 $b + b' + v = 0$。若两者都成立，则 $(u, v)$ 与 $(a, b)$、$(a', b')$ 共线。若 $u \in A$ 且 $v \notin B$，则它与 $(u, b)$、$(u, b')$ 共线。$u \notin A$、$v \in B$ 的情形相同。所以无法向 $A \times B$ 添加任何点。

集合 $\{0, 1\} \subseteq \mathbb{F}_3$ 是一个完备帽，因为 $\mathbb{F}_3$ 是一条直线。所以所有幂 $\{0, 1\}^n$ 都是完备的。对于 $n \ge 3$，一个三维空间中9点的帽与 $\{0, 1\}^{n-3}$ 的乘积有 $9 \cdot 2^{n-3} > 2^n$ 个点。
:::

::: solution exr:capm-matrix-rank
1. 设 $M$ 的秩为 $r$，设 $g_1, \dots, g_r$ 是它各行（作为 $B$ 上的函数）所张成空间的基。每一行都是它们的组合，所以 $M(x, y) = \sum_i u_i(x) \, g_i(y)$，系数为 $u_i(x)$。反之，设 $M(x, y) = \sum_{i=1}^{r} u_i(x) \, g_i(y)$。则每一行都在 $g_1, \dots, g_r$ 的张成空间中，所以秩至多为 $r$。
2. 若 $M \ne 0$，它为 1；若 $M = 0$，它为 0。事实上，$T(x, y, z) = 1 \cdot M(x, y)$ 是第三种形式的一个切片，它在 $z$ 处取常值函数 1。$M$ 的秩无关紧要。
:::

::: solution exr:capm-diagonal-k
与 @eq:capm-trivial-slices 类似，切秩至多为 $\lvert A \rvert$。为证下界，我们对 $k$ 归纳，对所有有限集 $A$ 成立。当 $k = 2$ 时，该函数是一个对角线无 0 的对角矩阵，其秩为 $\lvert A \rvert$。

设 $k \ge 3$，设 $T$ 是 $r$ 个切片之和。其中有 $a$ 个形如 $u_i(x_1) \, f_i(x_2, \dots, x_k)$。其余 $r - a$ 个各分离出一个变量 $x_2, \dots, x_k$。由 @lem:capm-support，存在 $\lambda \in F^A$，使得对这 $a$ 个函数 $u_i$ 有 $\sum_x \lambda(x) \, u_i(x) = 0$，且支撑集 $S$ 至少有 $\lvert A \rvert - a$ 个元素。设
$$ T'(x_2, \dots, x_k) = \sum_{x_1 \in A} \lambda(x_1) \, T(x_1, x_2, \dots, x_k) . $$
前 $a$ 个切片的和为 0。在其余每个切片中，例如 $v(x_2) \, g(x_1, x_3, \dots, x_k)$，对 $x_1$ 求和得到 $v(x_2)$ 乘以一个关于 $x_3, \dots, x_k$ 的函数。这是关于 $k - 1$ 个变量的切片。所以 $T'$ 在 $A^{k-1}$ 上和在 $S^{k-1}$ 上的切秩都至多为 $r - a$。在 $S^{k-1}$ 上，函数 $T'$ 恰好只在点 $(y, \dots, y)$ 处不为 0，其值为 $\lambda(y) \, T(y, \dots, y)$。由对集合 $S$ 的归纳假设，其切秩为 $\lvert S \rvert$。因此 $\lvert A \rvert - a \le \lvert S \rvert \le r - a$，从而 $r \ge \lvert A \rvert$。
:::

::: solution exr:capm-field-five
1. 设 $T(x, y, z) = \prod_{i=1}^{n} \big( 1 - (x_i - 2y_i + z_i)^4 \big)$ 定义在 $\mathbb{F}_5$ 上。若 $x - 2y + z = 0$，它为 1，否则为 0。对于 $x = y = z$，等式成立。现在设 $x, y, z \in A$ 是一个解。这三个点不全不同。若 $x = z$，则 $2x = 2y$，所以 $x = y$。若 $x = y$，则 $z = 2y - x = x$。若 $y = z$，则 $x = 2y - z = y$。所以三者都相等，且 $T$ 在 $A \times A \times A$ 上恰在对角线上非零。由 @lem:capm-diagonal，其切秩为 $\lvert A \rvert$。总次数为 $4n$，所有指数至多为 4。所以由 @lem:capm-low-degree 取 $d = 4$ 和 $D = 4n$，得到 $\lvert A \rvert \le 3 M_5(n)$。
2. 对于 $n = 4$，和至多为 $\lfloor \frac{16}{3} \rfloor = 5$。满足 $k$ 的 $\alpha \in \{0, 1, 2, \dots\}^4$ 的个数是 $\binom{k+3}{3}$。对于 $k = 0, \dots, 5$，这分别是 $1, 4, 10, 20, 35, 56$。对于 $k = 5$，去掉四个有一个指数为 5 的向量。所以 $M_5(4) = 1 + 4 + 10 + 20 + 35 + 52 = 122$，且 $\lvert A \rvert \le 366$。这小于 $5^4 = 625$。
:::

::: solution exr:capm-optimum
1. $\log \varphi(u) = \log(1 + u + u^2) - \frac 23 \log u$的导数是
$$ \frac{1 + 2u}{1 + u + u^2} - \frac{2}{3u} = \frac{3u + 6u^2 - 2 - 2u - 2u^2}{3u(1 + u + u^2)} = \frac{4u^2 + u - 2}{3u(1 + u + u^2)} . $$
分子在 $u > 0$ 上递增。当 $u = 0$ 时它为 $-2$，当 $u = 1$ 时它为 $3$。所以在两者之间恰有一个零点 $u_0$。函数 $\varphi$ 在 $u_0$ 之前递减，之后递增。根为 $u_0 = \frac{\sqrt{33} - 1}{8} = 0.5930\ldots$

2. 由 $u_0^2 = \frac{2 - u_0}{4}$ 得 $1 + u_0 + u_0^2 = \frac 34 (2 + u_0)$，所以
$$ \varphi(u_0)^3 = \frac{(1 + u_0 + u_0^2)^3}{u_0^2} = \frac{27}{64} \cdot \frac{(2 + u_0)^3}{u_0^2} . $$
又 $u_0^3 = \frac{2u_0 - u_0^2}{4} = \frac{9u_0 - 2}{16}$。因此
$$ (2 + u_0)^3 = 8 + 12 u_0 + 6 u_0^2 + u_0^3 = \frac{174 + 177 u_0}{16} . $$
设 $w = \frac{1}{u_0}$。$u_0$ 的方程变为 $2w^2 = w + 4$，所以 $w = \frac{1 + \sqrt{33}}{4}$。于是
$$ \frac{(2 + u_0)^3}{u_0^2} = \frac{174 w^2 + 177 w}{16} = \frac{87(w + 4) + 177 w}{16} = \frac{66 w + 87}{4} = \frac{207 + 33 \sqrt{33}}{8} . $$
所以 $\varphi(u_0)^3 = \frac{27}{512} \big( 207 + 33 \sqrt{33} \big)$。取立方根即得结论，其值为 $2.75510\ldots$
:::

::: solution exr:capm-other-equations
1. 取所有满足 $x_1 = 1$ 的点，共 $p^{n-1}$ 个。若取其中三个，其和的第一个坐标为 3，而它模 $p$ 不为 0，因为 $p \ge 5$。证明在对角线上失效：当 $x = y = z \ne 0$ 时，和 $3x$ 不为 0，所以函数 $T$ 在该处为 0。事实上，对这个集合 $A$，$T$ 在整个 $A \times A \times A$ 上都为 0，其切秩为 0。
2. 设 $x, y, z \in A$ 满足 $ax + by + cz = 0$。其中两点相等。若 $x = y$，则 $0 = (a + b)x + cz = c(z - x)$，所以 $z = x$。其余两种情形相同。反之，当 $x = y = z$ 时是解，因为 $a + b + c = 0$。所以
$$ T(x, y, z) = \prod_{i=1}^{n} \big( 1 - (a x_i + b y_i + c z_i)^{p-1} \big) $$
它恰在 $A \times A \times A$ 的对角线上非零。其总次数为 $(p-1)n$，各指数至多为 $p - 1$。由 @lem:capm-diagonal 和 @lem:capm-low-degree 得 $\lvert A \rvert \le 3N$，其中 $N$ 是满足 $\lvert \alpha \rvert \le \frac{(p-1)n}{3}$ 的 $\alpha \in \{0, \dots, p-1\}^n$ 的个数。与 @eq:capm-chernoff 类似，对于 $0 < u \le 1$，
$$ N \le \psi(u)^n \qquad \text{with} \qquad \psi(u) = u^{-(p-1)/3} (1 + u + \dots + u^{p-1}) . $$
我们有 $\psi(1) = p$。函数 $\log \psi$ 在 $u = 1$ 处的导数为 $-\frac{p-1}{3} + \frac{1 + 2 + \dots + (p-1)}{p} = \frac{p-1}{6} > 0$。所以在 1 附近有 $\psi(u) < p$，对某个 $u < 1$ 成立。我们固定这样的 $u$，它只依赖于 $p$，并取 $\theta_p = \psi(u)$。（当 $p = 2$ 时不存在这样的 $a, b, c$，因为 $1 + 1 + 1 \ne 0$。）
:::

::: solution exr:capm-more-values
1. 我们把值 $0, 1, 2$ 看作 $\mathbb{F}_3$ 中的元素。三个元素全相等或全不同，当且仅当它们的和为 0。所以三个不同向量构成太阳花，当且仅当它们共线。因此 $\mathcal{F}$ 是帽集，而 @thm:capm-ellenberg-gijswijt 给出上界。
2. 在每个坐标 $i$ 中，均匀独立地从 $D$ 个值中选取由三个值组成的集合 $R_i$。一个固定向量落入 $R_1 \times \dots \times R_n$ 的概率为 $\big( \frac 3D \big)^n$。因此这个乘积中 $\mathcal{F}$ 的元素个数的平均值为 $\lvert \mathcal{F} \rvert \big( \frac 3D \big)^n$，所以存在一种选择使个数至少这么多。我们把每个坐标中的三个值改记为 $0, 1, 2$。这保持了“全相等”和“全不同”，所以乘积中的元素构成一个无太阳花（对应 $D = 3$）的族。由第1部分，它是帽集，且由 @cor:capm-limit 它至多有 $2.7552^n$ 个元素。所以 $\lvert \mathcal{F} \rvert \big( \frac 3D \big)^n \le 2.7552^n$。
3. 对于 $D = 4$，得到 $\frac 43 \cdot 2.7552 = 3.6736$，所以 $\lvert \mathcal{F} \rvert \le 3.6736^n$。平凡界是 $D^n$，两者之比对每个 $D$ 均为 $\big( \frac{2.7552}{3} \big)^n < 0.9185^n$。
:::

::: solution exr:capm-olson
1. 对 $p$ 取模，由 $(1 + t)^p \equiv 1 + t^p$ 反复取 $p$ 次幂得 $(1 + t)^q \equiv 1 + t^q$。写 $s - 1 = q\ell + b$，其中 $0 \le b < q$。则模 $p$ 有 $(1 + t)^{s-1} \equiv (1 + t^q)^{\ell} (1 + t)^b$。含 $t^q$、$t^{2q}, \dots$ 的项对 $t^{q-1}$ 没有贡献。所以 $\binom{s-1}{q-1} \equiv \binom{b}{q-1}$。当 $b = q - 1$ 时为 1，当 $b < q - 1$ 时为 0。而 $b = q - 1$ 表示 $q$ 整除 $s$。

2. 对于 $x \in \{0, 1\}^m$，其乘积 $\prod_j \big( 1 + x_j((1 + t)^{a_j} - 1) \big)$ 等于 $(1 + t)^s$ 与 $s = \sum_j a_j x_j$。设 $E_k(x)$ 为乘积中 $t^k$ 的系数。每个括号 $(1 + t)^{a_j} - 1$ 都能被 $t$ 整除，因此在 $t^k$ 的每一项中至多出现 $k$ 个变量。所以 $E_k$ 是一个总次数不超过 $k$，且在 $E_k(x) = \binom sk$ 上不超过 $\{0, 1\}^m$ 的多项式。
$$ P(x) = \sum_{k=0}^{q-1} (-1)^{q-1-k} E_k(x) \in \mathbb{F}_p[x_1, \dots, x_m] . $$
它的总次数至多为 $q - 1$。这个和是幂级数 $(1 + t)^s \cdot (1 + t)^{-1}$ 中 $t^{q-1}$ 的系数。对于 $s \ge 1$，它就是 $\binom{s-1}{q-1}$，而第1部分给出了所需的 1 和 0。满足 $s = 0$ 的点只有 $x = 0$ 一个，因为所有 $a_j \ge 1$。在该点处值为 $(-1)^{q-1}$。当 $q$ 为奇数时，它为 1。当 $q$ 为偶数时，有 $p = 2$，从而 $-1 = 1$。

3. 写 $g_j = (a_{1j}, \dots, a_{rj})$，其中整数 $a_{ij} \ge 1$ 作为代表元。对每个 $i$，设 $P_i$ 是第2部分中关于 $q_i$ 和数 $a_{i1}, \dots, a_{im}$ 的多项式。则 $P = P_1 \cdots P_r$ 的总次数至多为 $\sum_i (q_i - 1) < m$。在 $\{0, 1\}^m$ 上，若在 $G$ 中 $\sum_j x_j g_j = 0$，它为 1，否则为 0。假设 $g_1, \dots, g_m$ 的任一非空部分之和都不为 0。则 $P$ 在原点为 1，在 $\{0, 1\}^m$ 的其他点都为 0。所以多项式
$$ f(x) = P(x) - \prod_{j=1}^{m} (1 - x_j) $$
在 $\{0, 1\}^m$ 上处处为 0。但它的总次数为 $m$，且 $x_1 \cdots x_m$ 的系数为 $-(-1)^m \ne 0$。由 @thm:capm-nullstellensatz 取 $t_j = 1$ 和 $S_j = \{0, 1\}$，这不可能。

4. 设图有 $n$ 个顶点和 $m$ 条边。平均度为 $\frac{2m}{n} > 2q - 2$，所以 $m > n(q-1)$。设 $G = \mathbb{Z}_q^n$，其每个坐标对应一个顶点。对于从 $v$ 到 $v'$ 的边 $e$，设 $g_e$ 在 $v$ 和 $v'$ 处为 1，其余为 0。由第3部分，存在非空边集 $H$ 使 $\sum_{e \in H} g_e = 0$。所以 $H$ 中每个顶点的度都能被 $q$ 整除。它至多为 $2q - 1$，所以是 0 或 $q$。$H$ 的边以及其端点构成一个 $q$-正则子图。
:::

::: solution exr:capm-dimension-four
1. 超平面类$a \cdot x = 0, 1, 2$对应一对向量$a, -a \ne 0$。因此共有$\frac{81 - 1}{2} = 40$个类。如果$a \cdot (x - y) = 0$，两点$x \ne y$就在同一类的一个超平面内。这个方程有$27 - 1 = 26$个解$a \ne 0$，所以这种情况出现在13个类中。帽集中的三点$x, y, z$不在一条直线上，所以$y - x$和$z - x$线性无关。两个方程$a \cdot (y - x) = a \cdot (z - x) = 0$有$9 - 1 = 8$个解$a \ne 0$，所以三点共超平面出现在4个类中。总和是$13 \cdot 210 = 2730$和$4 \cdot 1330 = 5320$。

2. 超平面是$\mathbb{F}_3^3$的一个副本，因此它至多包含$A$的$c(3) = 9$个点（@prop:capm-small-caps）。表中列出了和为21、每个都不超过9的三个数。

| 点 | $P$ | $T$ | $3T - 16P$ |
| --- | --- | --- | --- |
| $9, 9, 3$ | 75 | 169 | $-693$ |
| $9, 8, 4$ | 70 | 144 | $-688$ |
| $9, 7, 5$ | 67 | 129 | $-685$ |
| $9, 6, 6$ | 66 | 124 | $-684$ |
| $8, 8, 5$ | 66 | 122 | $-690$ |
| $8, 7, 6$ | 64 | 111 | $-691$ |
| $7, 7, 7$ | 63 | 105 | $-693$ |

3. 由第1部分可知，$3T - 16P$在所有40个类上的总和是$3 \cdot 5320 - 16 \cdot 2730 = -27720 = 40 \cdot (-693)$。没有哪个类的值低于$-693$。所以每个类的值都恰好是这个值，并且它的数是$9, 9, 3$或$7, 7, 7$。设第一类有$h$个。则$P$的总和为
$$ 75h + 63(40 - h) = 2520 + 12h = 2730 . $$
所以$12h = 210$，但210不能被12整除，矛盾。点数超过21的帽集一定包含一个有21个点的帽集，所以$c(4) \le 20$。
:::

::: solution exr:capm-compute-m
@sec:capm-computing程序给出$(1 + t + t^2)^n$的系数，$M(n)$是那些次数不超过$\lfloor \frac{2n}{3} \rfloor$的系数之和。

1. $M(100) = 8845969200673059603962232596619425062261020$是一个43位数。它的根是$2.68823\ldots$，如表所示。
2. 对于$n = 4, 7, 10, \dots, 100$，也就是恰好对于形式为$3k + 1$的$n \ge 4$。对$n = 3k$和$n = 3k + 1$，次数上界$\lfloor \frac{2n}{3} \rfloor$都是$2k$。平均次数$n$增加1，但上界不增加。所以允许的次数比平均低得更多，于是根下降。另外两步中上界增加1。
3. 它是$n = 45$，其中$3M(n)$是$3^n$的$1.15$%。对$46 \le n \le 100$，程序找到的份额低于1%。对$n > 100$，份额的上界$3 \cdot \big( \frac{2.7552}{3} \big)^n$低于$0.001$。
:::

::: solution exr:capm-lean
平面的一个子集，就是对每个点选定一个真值，共9个真值。第一个定理用`decide +kernel`检查全部$2^9 = 512$种选法：含有5个点的选法包含12条直线之一。第二个定理把$s$的大小写成9个点上的和，并从答案中读出直线。最后一个定理回到`ZMod 3`，按定义它就是`Fin 3`。

```lean
/-- The check of the 512 subsets of the plane, with one variable for each of the 9 points. -/
theorem five_check : ∀ a b c d e f g h i : Bool,
    (a.toNat + b.toNat + c.toNat) + (d.toNat + e.toNat + f.toNat) +
      (g.toNat + h.toNat + i.toNat) = 5 →
    (a && b && c) || (d && e && f) || (g && h && i) ||
    (a && d && g) || (b && e && h) || (c && f && i) ||
    (a && e && i) || (b && f && g) || (c && d && h) ||
    (a && f && h) || (b && d && i) || (c && e && g) := by
  decide +kernel

/-- Five points contain a line. Here the coordinates have the type `Fin 3`. -/
theorem five_points_fin (s : Finset (Fin 3 × Fin 3)) (h : s.card = 5) :
    ∃ x ∈ s, ∃ y ∈ s, ∃ z ∈ s,
      x ≠ y ∧ y ≠ z ∧ x ≠ z ∧ x + y + z = 0 := by
  have hs : ∑ p, (decide (p ∈ s)).toNat = 5 := by
    have e (p : Fin 3 × Fin 3) : (decide (p ∈ s)).toNat = if p ∈ s then 1 else 0 := by
      by_cases hp : p ∈ s <;> simp [hp]
    simp [e, h]
  simp only [Fintype.sum_prod_type, Fin.sum_univ_three] at hs
  have ht := five_check _ _ _ _ _ _ _ _ _ hs
  simp only [Bool.or_eq_true, Bool.and_eq_true, decide_eq_true_eq] at ht
  rcases ht with (((((((((((k | k) | k) | k) | k) | k) | k) | k) | k) | k) | k) | k) <;>
    exact ⟨_, k.1.1, _, k.1.2, _, k.2, by decide⟩

/-- Five points of the plane over the field with 3 elements contain a line. -/
theorem five_points (s : Finset (ZMod 3 × ZMod 3)) (h : s.card = 5) :
    ∃ x ∈ s, ∃ y ∈ s, ∃ z ∈ s,
      x ≠ y ∧ y ≠ z ∧ x ≠ z ∧ x + y + z = 0 :=
  five_points_fin s h
```
:::
