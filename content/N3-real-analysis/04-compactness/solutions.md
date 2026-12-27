---
title: 答案与解法
---

## 自我检测

::: answer chk:cpt-covers
1. 区间$(-1, n)$与$n \ge 1$覆盖$[0, \infty)$，其中有限多个的并集为$(-1, N)$，而该并集不包含$N$。区间$(1/n, 1)$与$n \ge 2$覆盖$(0, 1)$，其中有限多个的并集为$(1/N, 1)$，而该并集不包含$1/(2N)$。
2. 集合$L$因@prop:cpt-closed-bounded而是闭集，所以$K \cap L$是$X$的闭子集，并且位于紧集$K$内。由@prop:cpt-closed-subset可知，它是紧集。
3. 否。点$1/n$趋于$0$，它不在该集合中，因此由@prop:cpt-closed-bounded，该集合不是闭的，也不是紧的。点$1$已经在该集合中，正如$1/1$。加入点$0$后，该集合是紧的。一个开覆盖中有一个成员$U$包含$0$，以及一个成员$V$包含$1$。于是对所有充分大的$U$包含$1/n$；对所有充分大的$n$，$V$包含$1 + 1/n$。有限多个其他成员覆盖剩余的点。$n$，
:::

::: answer chk:cpt-sequential
1. 序列$x_n = n$没有收敛子列，因为子列的各项两两之间的距离至少为$1$。$\mathbb{Z}$中的序列只有从某一项起取常值时才收敛。所以，$\mathbb{Z}$中的序列有收敛子列，当且仅当某个值被它取到无限多次。
2. 这些项都在单位圆上，单位圆在$\mathbb{R}^2$中既闭又有界。由@prop:cpt-rm-sequential可知，某个子列收敛于圆上的一点。极限点在圆上，因为圆是闭集（@thm:mtop-closed-sequential）。
3. 收敛子列是柯西列，所以其中两个下标很大的项之间的距离小于$\delta$。但该序列的各项两两之间的距离至少为$\delta$，这是不可能的。
:::

::: answer chk:cpt-totally-bounded
1. 在度量$d_\infty$下，球$B(s, \tfrac14)$是边长为$\tfrac12$的开的正方形。在每个坐标方向上，以$0.2$、$0.5$、$0.8$为中心、长度为$\tfrac12$的开区间覆盖$[0, 1]$。所以满足$a, b \in \{0.2, 0.5, 0.8\}$的$9$个点$(a, b)$构成一个$\tfrac14$-网。更少的点不够：满足$i, j \in \{0, 1, 2\}$的$9$个点$(i/2, j/2)$两两之间的距离至少为$\tfrac12$，所以半径为$\tfrac14$的球至多包含其中一个点。所以$N([0, 1]^2, \tfrac14) = 9$。
2. 设$A$全有界，且$\varepsilon > 0$。取$A$的一个有限$(\varepsilon/2)$-网$S$。$A$的闭包中每个点$y$都有一个点$a \in A$使得$d(y, a) < \varepsilon/2$，而$a$有一个点$s \in S$使得$d(a, s) < \varepsilon/2$。所以$d(y, s) < \varepsilon$，因此$S$是这个闭包的有限$\varepsilon$-网。
3. 映射$n \mapsto 2^{-n}$是从这个空间到由$\mathbb{R}$的幂$2^k$（$k \in \mathbb{Z}$）组成的集合上的等距映射。当$n = -k$且$k \ge 1$时，我们得到$d(n, 0) = 2^k - 1$，所以这个空间无界，也不全有界。部分$\{ n \ge 0 \}$全有界，因为它的像包含在$[0, 1]$中。
:::

::: answer chk:cpt-equivalence
1. 这个证明假设$\mathbb{R}$是紧的，而这个假设不成立。对于$x_n = n$，每个$y \in \mathbb{R}$都有球$B(y, 1)$，它至多包含两项。这些球覆盖$\mathbb{R}$，而有限子覆盖只能包含有限项，所以这样的有限子覆盖不存在。
2. 这个数是$\tfrac16$。当$x \le \tfrac12$时，$[0, 1]$中的球$B(x, \tfrac16)$包含在$[0, \tfrac23)$中；当$x \ge \tfrac12$时，它包含在$(\tfrac13, 1]$中。更大的数不行，因为以$\tfrac12$为中心、半径大于$\tfrac16$的球同时包含$\tfrac13$和$\tfrac23$。
3. $\ell^2$的闭单位球是完备的，也是有界的，但由@ex:cpt-l2-ball-not-tb可知它不是紧的。带有离散度量的集合$\mathbb{N}$是另一个例子。区间$(0, 1)$全有界但不紧，因为它不完备。
:::

::: answer chk:cpt-heine-borel
1. 在$d_1$下，$\mathbb{R}^5$的闭单位球既闭又有界，所以它是紧的。圆环$1 \le d_2(x, 0) < 2$漏掉了满足$d_2(x, 0) = 2$的点，而这些点是它的极限点，所以它不是闭集，也不是紧的。这个图形是有界的，但满足$(0, y)$且$|y| \le 1$的点是它的极限点，却不在图形上，所以图形不是闭集，也不是紧的。
2. 这个集合在$\ell^2$中是闭集，因为取极限时不等式$|x_n| \le 2^{-n}$仍然成立，如同@prop:cpt-hilbert-cube的证明所示。关于全有界性，@prop:cpt-hilbert-cube的证明把$\sum_{n > N} 1/n^2$换成$\sum_{n > N} 4^{-n}$后仍然适用。由@cor:cpt-closed-totally-bounded可知，这个集合是紧的。
3. 康托尔交集定理（@thm:cmpl-cantor-intersection）需要嵌套的非空闭集，且其直径趋于 $0$。对于开立方体，交集可能是空集，如区间 $(0, 1/n)$ 所示。
:::

::: answer chk:cpt-products
1. $F_{n+1}$中的点满足$x_1 = \dots = x_{n+1} = 0$，所以它位于$F_n$中。每个$F_n$都包含$0$和$e^{(n+1)}$。交集中的所有项都满足$0$，所以交集是$\{0\}$。
2. 两个点$e^{(k)}$之间的距离是$\sqrt 2$，所以半径为$\tfrac12$的球至多包含它们中的一个，因而不存在由$G_n$中不同点组成的收敛序列。所以$G_n$自身之外没有极限点，它是闭集。每个$G_n$都位于单位球$G_{n+1} \subseteq G_n$内，并且满足$e^{(k)} \notin G_{k+1}$，因此交集为空。这不违背@cor:cpt-nested-compact，因为集合$G_n$不是紧集。
3. $0, 0, 0, \dots$ 与 $1, 1, 1, \dots$ 之间的距离是 $\sum_{n \ge 1} 2^{-n} = 1$。仅在位置 $n$ 处不同的两个序列之间的距离是 $2^{-n}$。
:::

::: answer chk:cpt-cantor-set
1. 数$\tfrac14 = 0.020202\dots_3$在$C$中。数$\tfrac{3}{10} = 0.02200220\dots_3$在$C$中，如乘以$3$的步骤$0.9, 2.7, 2.1, 0.3$所示。数$\tfrac59$在被移除的区间$(\tfrac13, \tfrac23)$中，所以不在$C$中。数$\tfrac79 = 0.20222\dots_3$在$C$中，它是$C_2$的区间$[\tfrac23, \tfrac79]$的右端点。
2. 若$x = \sum_k a_k 3^{-k}$且$a_k \in \{0, 2\}$，则$1 - x = \sum_k (2 - a_k) 3^{-k}$，因为$\sum_k 2 \cdot 3^{-k} = 1$。数字$2 - a_k$仍在$\{0, 2\}$中。所以由@prop:cpt-cantor-digits可知，$x \in C$蕴含$1 - x \in C$；反过来，把它应用于$1 - x$即可。
3. 第$C_{10}$阶段有$2^{10} = 1024$个区间，每个长度为$3^{-10}$，总长度为$(2/3)^{10} = 1024/59049 \approx 0.0173$。
:::

## 练习题

::: solution exr:cpt-which-compact
1. 集合$[0, 1] \cup [2, 3]$是闭且有界的，因此由@thm:cpt-heine-borel可知它是紧集。集合$\mathbb{Q} \cap [0, 1]$不是闭集，集合$[0, \infty)$不是有界的。集合$\{ (-1)^n + 1/n \}$中，$n$为偶数时包含点$1 + 1/n$，$n$为奇数时包含点$-1 + 1/n$，这些点趋于$1$和$-1$。这些极限点不在集合中，因此该集合不是闭集，也不是紧集。
2. 单位圆、弧和闭三角形都是闭且有界的，因此是紧集。开圆盘不是闭集。集合$xy \ge 1$是闭集但无界，因为它包含点$(n, 1/n)$。这两个集合都不是紧集。
3. 一个包含集合$S$的紧集是闭集，因此它包含$S$的闭包。当$S$有界时，其闭包是闭且有界的，因而是包含$S$的最小紧集。这给出了$\mathbb{Q} \cap [0, 1]$的$[0, 1]$，以及对$\{ (-1)^n + 1/n \}$，添加了两个点$\pm 1$的集合。不存在包含$[0, \infty)$的紧集。
:::

::: solution exr:cpt-finite-subcover
1. 每一个$x \in [0, \tfrac12)$都在$(-1, \tfrac12)$中，每一个$x \in [\tfrac12, 1]$都在$(\tfrac13, 2)$中。所以两个集合$(-1, \tfrac12)$和$(\tfrac13, 2)$已经覆盖了$[0, 1]$。
2. 每一个$x \in [0, 1)$在大$n$时都有$x < 1 - 1/n$。这些集合随着$n$增大而扩展，因此只有有限多个集合的并集为$(-1, 1 - 1/N)$，这个并集遗漏了$[0, 1)$的要点$1 - 1/N$。
3. 以$x_j$为中心的区间包含$[x_j, x_{j+1})$，因为$x_{j+1} = x_j + r(x_j)$。所以$j < J$的区间覆盖了$[0, x_J)$，且$J$的区间包含$x_J$。由于$r(x) \ge 0.06$，每一步的增量至少为$0.06$，因此$x_j \ge 0.06j$。递推关系$x_{j+1} = 1.08 x_j + 0.06$给出$x_j = 0.75 (1.08^j - 1)$。因此$x_{10} + r(x_{10}) = x_{11} \approx 0.9987 < 1$和$x_{11} + r(x_{11}) \approx 1.1386 > 1$。最小的$J$是$11$，而$j = 0, \dots, 11$的十二个区间是@fig:cpt-opening中的彩色区间。
:::

::: solution exr:cpt-ternary-quarter
1. 乘以$3$得到$\tfrac14 \to \tfrac34$，其数字为$0$；得到$\tfrac34 \to \tfrac94$，其数字为$2$，其余部分为$\tfrac14$。因此，$\tfrac14 = 0.020202\dots_3$和$\tfrac34 = 0.202020\dots_3$。两者都只含数字$0$和$2$，所以由@prop:cpt-cantor-digits可知，两者都在$C$中。
2. $C_n$的区间长度为$3^{-n}$，其端点是$3^{-n}$的倍数，这可对$n$用归纳法证明。端点$k/3^n$具有有限的三进制表示。数$\tfrac14$的三进制表示不以零或二结尾，因此它不是$k/3^n$的形式，也不是一个端点。
:::

::: solution exr:cpt-union
1. 设$K_1, \dots, K_n$是紧集，设$\mathcal{U}$是其并集的一个开覆盖。它覆盖了每一个$K_j$，因此有限多个成员覆盖了$K_j$。这些有限多个成员共同覆盖了并集。
2. 设$K$为交集，$K_0$是这个族中的一个成员。由@prop:cpt-closed-bounded可知，每个成员都是闭集，因此$K$是$X$中的闭集，且位于$K_0$内，由@prop:cpt-closed-subset可知它是紧集。
3. 当$n \in \mathbb{N}$时，集合$[n, n + 1]$是紧集，它们的并集$[0, \infty)$无界。集合$\{1/n\}$是紧集，它们的并集不是闭集。
4. 集合$K \cap F$在$X$中是闭集，并位于$K$内，因此由@prop:cpt-closed-subset可知它是紧集。
:::

::: solution exr:cpt-separable
1. 设 $X$ 是紧致的。对每个 $n$，由 @prop:cpt-net-inside 选取一个由 $X$ 中点构成的有限 $(1/n)$-网 $S_n$，属于 $X$。集合 $S_n$ 的并集 $S$ 是可数的。每个球 $B(x, r)$ 都包含 $S_n$ 的一个点（对 $1/n < r$ 成立），因此 $S$ 是稠密的。
2. 有理数构成$\mathbb{R}$的一个可数稠密集。整数两两之间的距离至少为$1$，因此半径为$\tfrac12$的球中至多包含一个整数，且这样的球的任意有限族都不能覆盖$\mathbb{R}$。
3. 对于每一个集合$E \subseteq \mathbb{N}$，令$\chi_E$为这样的序列：在$E$中的位置取$1$，其余位置取$0$。它位于$\ell^\infty$的单位球中。当$E \ne F$时，有某个位置属于其中一个集合而不属于另一个，因此$d_\infty(\chi_E, \chi_F) = 1$。这样的集合$E$有不可数多个。半径为$\tfrac12$的球至多包含一个$\chi_E$，因此这样的球的任意有限族都不能覆盖单位球。
:::

::: solution exr:cpt-cantor-uncountable
1. 映射$\varphi$是從$\{0, 1\}^{\mathbb{N}}$到$C$的双射，依据@prop:cpt-cantor-digits。由@thm:cantor-diagonal可知，集合$\{0, 1\}^{\mathbb{N}}$是不可数的，所以$C$是不可数的。
2. 第$C_n$阶段有$2^{n+1}$个端点，而可数多个有限集的并是可数的。从不可数集$C$中去掉可数子集后，仍留下不可数多个点在$C$之外。一个例子是$\tfrac14$，由@exr:cpt-ternary-quarter知其为真。
:::

::: solution exr:cpt-l1-ball
1. 单位向量位于$B$和$d_1(e^{(m)}, e^{(n)}) = 2$中，对应于$m \ne n$。没有任何子列是柯西列，因此$B$不是序列紧致的，由@thm:cpt-sequential-equivalence可知它也不是紧致的。
2. 对于$x \in \ell^1$，各项趋于$0$，所以$\max_k |x_k|$存在。若它小于$\tfrac12$，则球$B(x, \tfrac12 - \max_k |x_k|)$位于$U_0$内，因为$|y_k - x_k| \le d_1(y, x)$。因此$U_0$是开集。集合$U_n$是开集，因为对单项$n$有同样的界。点$x$在$B$中而不在$U_0$中，则对某个$k$有$|x_k| \ge \tfrac12 > \tfrac13$，所以它位于$U_k$中。有限子族含于某个$U_0, U_1, \dots, U_n$中，其中$n$为某个自然数；而$e^{(n+1)}$不在这些集合中的任何一个里。
3. 设$K$为该集合。它是闭集，因为$\ell^1$中的极限也是逐项取极限，而极限保持不等式$|x_n| \le 2^{-n}$。空间$\ell^1$是完备的（@exr:cmpl-l1-complete），因此由@cor:cpt-closed-totally-bounded可知，只需证明$K$是完全有界的。给定$\varepsilon > 0$，选取$N$，使$2^{-N} < \varepsilon/2$。对$x \in K$，尾项$\sum_{n > N} |x_n|$至多为$\sum_{n > N} 2^{-n} = 2^{-N}$。将$K$中各点截断到前$N$项，得到一个有界集，它是$\mathbb{R}^N$的子集，并带有度量$d_1$。它的一个有限$(\varepsilon/2)$-网是$K$的一个有限$\varepsilon$-网，如@prop:cpt-hilbert-cube的证明中所示。
:::

::: solution exr:cpt-discrete
1. 由@ex:cpt-first-examples可知，有限空间是紧的。在离散度量中，每个单点集$\{x\} = B(x, \tfrac12)$都是开集。这些集合覆盖$X$，而一个子覆盖必须保留其中每一个。因此，仅当$X$有限时，才存在有限子覆盖。
2. 对每个$x \in K$，选取$r_x > 0$，使$B(x, r_x) \cap K = \{x\}$成立。这些球覆盖$K$，而一个有限子覆盖只包含$K$中有限多个点。由于它们覆盖$K$，集合$K$是有限的。
3. 若无限紧致度量空间中的每个点都是孤立点，则根据第二部分，该空间将是有限的。
:::

::: solution exr:cpt-compact-lean
第一句是 Mathlib 的一个引理。第二句利用了紧集的两部分，第三句利用了$\mathbb{R}$是一个固有空间，其中闭有界集是紧集：

```lean
example : IsCompact (Set.Icc (0 : ℝ) 1) :=
  isCompact_Icc

example {X : Type*} [MetricSpace X] {K : Set X} (hK : IsCompact K) :
    IsClosed K ∧ Bornology.IsBounded K :=
  ⟨hK.isClosed, hK.isBounded⟩

example {K : Set ℝ} (hc : IsClosed K) (hb : Bornology.IsBounded K) :
    IsCompact K :=
  Metric.isCompact_of_isClosed_isBounded hc hb
```
:::

::: solution exr:cpt-lebesgue-fails
1. 设$\delta > 0$，并设$x \in (0, 1]$满足$x < \delta$。空间$(0, 1]$中的球$B(x, \delta)$包含$(0, x]$。对每个$n$，它都包含$(1/n, 2)$之外的点$\min(x, 1/n)$，因此该球不属于覆盖中的任何成员。
2. 一个有界区间包含$A$的有限多个点，因此$A$没有极限点且是闭集。围绕$n$和$n + 1/n$取半径为$1/(3n)$的区间。每个区间包含$A$的一个点，所以在空间$A$中这些集合是单点集。给定$\delta > 0$，选取$n > 1/\delta$。空间$A$中的球$B(n, \delta)$包含$n$和$n + 1/n$，因此它不属于该覆盖的任何成员。
3. 设$\mathcal{U}$是$X$的一个开覆盖，其勒贝格数为$\delta$。存在$X$的一个有限$\delta$-网$\{ s_1, \dots, s_m \}$，且每个球$B(s_j, \delta)$都包含在某个成员$U_j$中。集合$U_1, \dots, U_m$覆盖$X$。这就是@thm:cpt-sequential-equivalence中由 (2) 推出 (1) 的那一步。
:::

::: solution exr:cpt-tb-cauchy-subsequence
1. 设$A$是完全有界的，$(x_n)$是$A$中的一个序列。@thm:cpt-sequential-equivalence中 (3) 推出 (2) 的证明只用了半径为$1/k$的球的有限覆盖，并给出一个柯西子列。反之，设$A$不是完全有界的。由@prop:cpt-net-inside可知，存在某个$\varepsilon > 0$，它没有由$A$中的点构成的有限$\varepsilon$-网。贪心地选取@sec:cpt-totally-bounded，可得到一个两两距离至少为$\varepsilon$的序列，它没有柯西子列。
2. 设$X$是完全有界的，$\widehat{X}$是它的完备化。$X$的一个有限$\varepsilon$-网是$\widehat{X}$的一个有限$2\varepsilon$-网，因为$X$在$\widehat{X}$中稠密，如@chk:cpt-totally-bounded中所示。因此$\widehat{X}$是完备且完全有界的，由@thm:cpt-sequential-equivalence可知它是紧的。反之，设$\widehat{X}$是紧的，并设$\varepsilon > 0$。$\widehat{X}$的一个有限$(\varepsilon/2)$-网给出$X$的一个由半径为$\varepsilon/2$的球构成的有限覆盖。在每个与$X$相交的球中选取一个点，该点属于$X$。这些点构成$X$的一个有限$\varepsilon$-网。
3. 集合$\mathbb{Q} \cap [0, 1]$位于完全有界集$[0, 1]$中，因此由第2部分的最后一步可知，它本身也是完全有界的。它的完备化是它在完备空间$\mathbb{R}$中的闭包$[0, 1]$。
:::

::: solution exr:cpt-hilbert-diagonal
1. 由$d_2$的收敛性可知每一项都收敛，因为$|x^{(k)}_n - x_n| \le d_2(x^{(k)}, x)$。反之，设每一项都收敛，且$\varepsilon > 0$。选取$N$，满足$\sum_{n > N} 1/n^2 < \varepsilon^2/2$。当$n > N$时，$x^{(k)}_n$和$x_n$都在$[0, 1/n]$中，所以$d_2(x^{(k)}, x)^2$的后段小于$\varepsilon^2/2$。当$k$很大时，前$N$项之和小于$\varepsilon^2/2$。所以当$k$很大时，$d_2(x^{(k)}, x) < \varepsilon$成立。
2. 由@thm:cpt-countable-product可知，紧区间$[0, 1/n]$的乘积在度量@eq:cpt-product-metric下是紧的。因此，$H$中每个序列都有子列，逐项收敛于$H$中的某点。由第1部分可知，它按$d_2$收敛。所以$H$在$d_2$下是序列紧的，并由@thm:cpt-sequential-equivalence可知它是紧的。
3. 单位向量$e^{(k)}$位于闭单位球内，当$k \to \infty$时，每一项$e^{(k)}_n$趋于$0$。但$d_2(e^{(k)}, 0) = 1$，所以它们按$d_2$不收敛于$0$，也不可能有其他极限。
:::

::: solution exr:cpt-l2-tails
1. 空间$\ell^2$是完备的，因此由@cor:cpt-closed-totally-bounded可知，只需证明$K$完全有界。设$\varepsilon > 0$，并选取满足尾部条件（其中$\varepsilon/2$）的$N$。点集$K$的截断$P(x) = (x_1, \dots, x_N, 0, \dots)$构成$\mathbb{R}^N$中的有界集合。它有有限的$(\varepsilon/2)$-网，而这正是$K$的一个$\varepsilon$-网，如同在@prop:cpt-hilbert-cube的证明中那样。
2. 设$K$为紧集，$\varepsilon > 0$。它完全有界，因此有有限个$(\varepsilon/2)$-网$s^{(1)}, \dots, s^{(m)}$。对每个$j$，选取$N$使得$\sum_{n > N} (s^{(j)}_n)^2 < \varepsilon^2/4$。对于$x \in K$，取$j$使得$d_2(x, s^{(j)}) < \varepsilon/2$。这些尾部满足$\ell^2$的三角不等式，因此$(\sum_{n > N} x_n^2)^{1/2} < \varepsilon/2 + \varepsilon/2 = \varepsilon$。
3. 这个集合是闭集，如同在@prop:cpt-hilbert-cube的证明中那样。如果$\sum c_n^2$收敛，则该集合有界，且其尾部的和至多为$\sum_{n > N} c_n^2$，因此由第1部分可知它是紧集。如果$\sum c_n^2$发散，则截断$(c_1, \dots, c_N, 0, \dots)$位于该集合中，且长度无界。所以该集合无界，也不紧。
:::

::: solution exr:cpt-box-dimension
1. 长度为$s$的区间包含在长度为$t > s$的区间内，因此$N(t) \le N(s)$。当$3^{-n-1} \le s \le 3^{-n}$时，由@eq:cpt-cantor-boxes得
$$ 2^{n-1} \le N(3^{-n}) \le N(s) \le N(3^{-n-1}) \le 2^{n+1} . $$
又有$n \log 3 \le \log(1/s) \le (n + 1) \log 3$。所以
$$ \frac{(n - 1) \log 2}{(n + 1) \log 3} \le \frac{\log N(s)}{\log(1/s)} \le \frac{(n + 1) \log 2}{n \log 3} , $$
当$n \to \infty$时，这两个界都趋于$\log 2 / \log 3$。
2. 每个$D_n$都是有限个闭区间的并，因此$D$是闭集；它位于$[0, 1]$中，所以是紧集。映射$\sigma \mapsto \sum_k 3 \sigma_k 4^{-k}$是从$\{0, 1\}^{\mathbb{N}}$到$D$的单射，所以$D$不可数。第$D_n$阶段有$2^n$个长度为$4^{-n}$的区间，它们之间的间隙长度至少为$2 \cdot 4^{-n}$。@eq:cpt-cantor-boxes的论证给出$2^{n-1} \le N(4^{-n}) \le 2^n$。如同第1部分，比值趋于$\log 2 / \log 4 = \tfrac12$。
:::

::: solution exr:cpt-cantor-sum
1. 写成$z = \sum_k d_k 3^{-k}$，其中$d_k \in \{0, 1, 2\}$。选取$a_k, b_k \in \{0, 2\}$，使得$d_k = (a_k + b_k)/2$：$0$对应$(0, 0)$，$1$对应$(0, 2)$，$2$对应$(2, 2)$。令$x = \sum_k a_k 3^{-k}$和$y = \sum_k b_k 3^{-k}$。于是由@prop:cpt-cantor-digits得$x, y \in C$，且$(x + y)/2 = z$。
2. 由第1部分可知，每个满足$z \in [0, 1]$的数$2z$都是和$x + y$，因此$[0, 2] \subseteq C + C$。由于$C \subseteq [0, 1]$，也有$C + C \subseteq [0, 2]$。
3. 对于$x, y \in C$，有$x - y = x + (1 - y) - 1$，且由@chk:cpt-cantor-set得$1 - y \in C$。所以$C - C = (C + C) - 1 = [-1, 1]$。
:::

::: solution exr:cpt-borel-countable
1. 每个$J_k$都是开集，所以$K_n$是闭集$[a, b]$与一个闭补集的交。它非空，因为$J_1, \dots, J_n$不能覆盖$[a, b]$。随着$n$增大，这些集合逐渐缩小，因为被去掉的区间越来越多。
2. 集合$K_n$非空且以$a$为下界，因此有下确界$m_n$。该下确界是$K_n$中一列点的极限，而$K_n$是闭集，所以$m_n \in K_n$。由于$K_{n+1} \subseteq K_n$，得到$m_{n+1} \ge m_n$。该数列以$b$为界，因此由$\mathbb{R}$的完备性，它收敛于某个$m$。当$k \ge n$时，有$m_k \in K_k \subseteq K_n$，而$K_n$是闭集，所以$m \in K_n$。
3. 点$m$在$[a, b]$内，所以它在某个$J_k$内。但$m \in K_k$不包含$J_k$中的任何点。这矛盾证明了定理。
4. 设$\mathcal{U}$是$[a, b]$的一个开覆盖。设$\mathcal{J}$是位于$\mathcal{U}$的某个成员中的、端点为有理数的开区间族。每个$x \in [a, b]$都位于某个成员$U$中，也位于某个球$B(x, r) \subseteq U$中，因而位于$\mathcal{J}$中的某个区间内。族$\mathcal{J}$是可数的，因此由博雷尔定理可知，其中有限多个区间覆盖了$[a, b]$。这些区间各自位于$\mathcal{U}$的某个成员中，而这有限多个成员覆盖了$[a, b]$。
:::

::: solution exr:cpt-cantor-image
1. 集合$L$是紧集，因此完全有界。由@prop:cpt-net-inside可知，它有有限个$(\varepsilon/2)$-网$s_1, \dots, s_r$，这些点都属于$L$。集合$L_i = \{ y \in L : d(y, s_i) \le \varepsilon/2 \}$是闭集、非空，直径至多为$\varepsilon$，并且覆盖$L$。选取$m$，使得$2^m \ge r$，并重复$L_r$，得到$2^m$个集合。
2. 分阶段进行。设在长度不超过$n_j$的词上已构造出集合$K_w$。对每个长度为$n_j$的词$w$，第1部分取$\varepsilon = 2^{-j}$，把$K_w$分成$2^{m}$块，并取一个对所有词都适用的$m$。用满足$u$且长度为$m$的词$wu$给$K_w$的各块编号。对于较短的词$u$，令$K_{wu}$为编号以$wu$开头的各块的并。这些集合是闭的、非空的，且$K_{wu} = K_{wu0} \cup K_{wu1}$。令$n_{j+1} = n_j + m$。长度至少为$n_{j+1}$的词对应的集合，其直径至多为$2^{-j}$。
3. 集合$K_{\sigma_1 \dots \sigma_n}$是嵌套的、非空且闭的，其直径趋于$0$。紧空间$K$是完备的，所以由@thm:cmpl-cantor-intersection可知，它们恰有一个公共点$g(\sigma)$。设$y \in K$。由于$K_w = K_{w0} \cup K_{w1}$，可以逐个选取$\sigma$的字母，对每个$n$都使$y \in K_{\sigma_1 \dots \sigma_n}$，于是$g(\sigma) = y$。如果$\sigma$与$\tau$的前$n$个字母相同，那么$g(\sigma)$与$g(\tau)$位于同一个集合$K_w$中（其中$|w| = n$），且$d(g(\sigma), g(\tau)) \le \sup_{|w| = n} \operatorname{diam} K_w$。
4. 映射$f$是满射，因为$g$是满射，且$\varphi$是到$C$的双射。设$x_k \to x$在$C$中。由@eq:cpt-cantor-map后的注记可知，对每个$n$，从某个$k$开始，$x_k$与$x$的前$n$位数字相同。由第3部分可知，当$k$时，$d(f(x_k), f(x)) \le \sup_{|w| = n} \operatorname{diam} K_w$成立，且这个界随$n$增大趋于$0$。所以$f(x_k) \to f(x)$。
:::

::: solution exr:cpt-box-count
1. 把每个左端点写成$a / 3^m$，其中$a$为整数，并把边长为$3^{-n}$的方块的编号算作$a$除以$3^{m-n}$的整数商。整数除法可避免方块边界处的浮点舍入误差。该商是$a / 3^m$的前$n$个三进制数字，这些数字是$0$或$2$。因此各计数为$1, 2, 4, \dots, 1024$，对应$n = 0, \dots, 10$。
2. $n = 4, \dots, 20$时的计数依次为$10$、$16$、$28$、$42$、$70$、$102$、$154$、$240$、$362$、$570$、$887$、$1334$、$2145$、$3258$、$4952$、$7686$、$11281$。最小二乘拟合的斜率是$0.6295$，而$\log 2 / \log 3 \approx 0.6309$。
3. 边长为$2^{-2k}$的方块确定四进制的前$k$位数字。边长为$2^{-2k-1}$的方块还确定下一位的二进制首位数字，从而区分$0$和$3$。因此计数为$2^{\lceil n/2 \rceil}$，即$4, 8, 8, 16, 16, \dots, 1024, 1024$。在$n = 4, \dots, 20$上的斜率是$0.5$，因为每个奇数$n$处多出的半个关于区间中点对称。
:::
