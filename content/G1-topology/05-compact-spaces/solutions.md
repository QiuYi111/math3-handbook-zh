---
title: 答案与解法
---

## 自我检测

::: answer chk:tcpt-covers
1. 两者都是紧致的。塞尔皮尼克空间是有限的。在余有限拓扑中，每个子集都是紧致的，如文中所示。
2. 集合$(n - 1/2, n + 1/2)$与$n \in \mathbb{Z}$是开集，并且覆盖$\mathbb{Z}$，每个集合包含一个整数。它们的任意有限部分无法覆盖$\mathbb{Z}$。
3. 每个族的有限部分，其最大索引为$F_n$的交集$n$，且$F_n$非空。因此该族具有有限交集性质，而@thm:tcpt-fip给出了一个公共点。
:::

::: answer chk:tcpt-hausdorff
1. 空间$\mathbb{Q}$是度量空间，因此是豪斯多夫空间。塞尔皮恩斯基空间不是：关于$0$的唯一开集是整个空间。在$\mathbb{R}$上的可数补拓扑中，两个非空开集的补集都是可数的，因此它们相交，该空间不是豪斯多夫空间。
2. 映射$t \mapsto q(t, 1)$在$[-1, 1]$上连续，所以$K$是紧集（由@thm:tcpt-image可知）。每个包含$0_2$的邻域，在小的$t \ne 0$时都满足$q(t, 2) = q(t, 1)$，因而与$K$相交。但$0_2 \notin K$。
3. 地图 $t \mapsto (\cos 2\pi t, \sin 2\pi t)$。空间 $[0, 1)$不紧致，反向映射在 $(1, 0)$处不连续。
:::

::: answer chk:tcpt-products
1. 圆$S^1$在$\mathbb{R}^2$中是闭合且有界的，因此是紧致的，$[0, 1]$也是如此。应用@thm:tcpt-finite-product。
2. 集合$[0, 1] \times \mathbb{R}$不是紧集，因为它没有界。第二个集合是闭集，并且位于方形$[-1, 1]^2$内，因此它是紧集。
3. 设$C \subseteq X \times Y$为闭集，且设$y \notin \pi(C)$，其中$\pi$是投影到$Y$的映射。则开集$(X \times Y) \setminus C$包含$X \times \{ y \}$。将管形引理中因子的角色互换，可得一个开集$W \ni y$，满足$X \times W$与$C$不相交。因此$W$避开$\pi(C)$，而$\pi(C)$为闭集。
:::

::: answer chk:tcpt-variants
1. 设$F$在可紧空间$X$中是闭集，设$U_1, U_2, \dots$是$X$中的开集，且覆盖$F$。加入$X \setminus F$，并取$X$的一个有限子覆盖。
2. 在离散拓扑下，否：集合$\mathbb{N}$没有极限点。在余有限拓扑下，是：每个点都是每个无限集的极限点，因为关于它的开集仅遗漏有限多个点。
3. 每个关于$\omega_1$的开集都包含一个区间$(\alpha, \omega_1]$，其中包含可数序数，因此$\omega_1$是一个极限点。一个由可数序数构成的序列$(\alpha_n)$具有可数上确界$\gamma$，如@prop:tcpt-omega-one的证明所示。然后$(\gamma, \omega_1]$是关于$\omega_1$的一个开集，且不包含任何项。
:::

::: answer chk:tcpt-local
1. 是的，点$x \in [0, 1)$具有子空间内的开集$[0, (x + 1)/2)$，且位于紧集$[0, (x + 1)/2]$之中，点$2$是孤立的。
2. 它同胚于$[0, 1]$，带有$\infty \mapsto 1$，根据@thm:tcpt-one-point的第3部分。@exr:tcpt-interval-circle要求详细说明。
3. 两个数$m$和$n$具有开集$\{ m \}$和$\{ n \}$。一个数$n$和点$\infty$具有开集$\{ n \}$和$\mathbb{N}^* \setminus \{ n \}$；第二个是开集，因为$\{ n \}$是闭集且紧致。
:::

::: answer chk:tcpt-proper
1. 第一个是正确的：紧集$K \subseteq [0, R]$的原像是半径为$\sqrt{R}$的圆盘中的一个闭子集。第二个不成立：$\{ 0 \}$的原像是一条直线。
2. 如果$f \colon X \to Y$和$g \colon Y \to Z$是紧映射，且$K \subseteq Z$是紧集，则$(g \circ f)^{-1}(K) = f^{-1}(g^{-1}(K))$，且$g^{-1}(K)$是紧集。
3. 紧集$K$在$h$下的原像，就是$K$在连续映射$h^{-1}$下的像，因此由@thm:tcpt-image可知它紧。
:::

## 练习题

::: solution exr:tcpt-which
1. 紧致的，因为有限空间只有有限多个开集。
2. 不紧致：它在$\mathbb{R}^2$中不是闭集，而豪斯多夫空间中的紧子集是闭集。
3. 紧致：它在$\mathbb{R}^3$中是闭合且有界的。
4. 不紧致。如果这个集合是可数的，则该拓扑是离散的。如果它是不可数的，取互异的点$a_1, a_2, \dots$，令$U_n$为从所有$a_m$中删去满足$m \ne n$的点后剩下的集合。这些集合是开集，并覆盖整个空间，且$a_n$仅在$U_n$中。
5. 不紧致，如@sec:tcpt-covers所示。
6. 紧致。在索根弗雷直线中，点$0$的任一开集包含区间$[0, \varepsilon)$，因此它含有除有限多个点$1/n$之外的全部点；再用有限多个开集覆盖剩下的点。
7. 紧致的，因为每个余有限空间的子集都是紧致的。
:::

::: solution exr:tcpt-no-subcover
对于$\mathbb{R}$，区间$(-n, n)$。对于开圆盘，以$0$为中心、半径为$1 - 1/n$的圆盘。对于$\mathbb{Q} \cap [0, 1]$，点集$q$满足$|q - 1/\sqrt{2}| > 1/n$：它们的并集是整个集合，因为$1/\sqrt{2}$是无理数，且每个有限并集都遗漏了接近$1/\sqrt{2}$的有理数。对于$[0, \omega_1)$，集合$[0, \alpha)$满足$\alpha < \omega_1$。
:::

::: solution exr:tcpt-interval-circle
空间$(0, 1)$是局部紧致的豪斯多夫空间。映射$t \mapsto (\cos 2\pi t, \sin 2\pi t)$是从$(0, 1)$到$S^1 \setminus \{ (1, 0) \}$的同胚：它是连续双射，且其逆映射连续，因为该逆映射由取值在$(0, 1)$中的辐角函数给出。圆是紧致的豪斯多夫空间，因此由@thm:tcpt-one-point的第3部分得$(0, 1)^* \cong S^1$。同样，$[0, 1)$上的恒等映射是到$[0, 1] \setminus \{ 1 \}$的同胚，因此$[0, 1)^* \cong [0, 1]$。
:::

::: solution exr:tcpt-tube-proof
集合$V_y$覆盖$Y$，因此其中有限多个$V_{y_1}, \dots, V_{y_k}$覆盖$Y$。设$W = U_{y_1} \cap \dots \cap U_{y_k}$为关于$x$的一个开集。设$(a, b) \in W \times Y$。则对某个$i$有$b \in V_{y_i}$，且$a \in U_{y_i}$，所以$(a, b) \in U_{y_i} \times V_{y_i} \subseteq N$。因此$W \times Y \subseteq N$。
:::

::: solution exr:tcpt-two-compact
对于每一个$y \in L$，@thm:tcpt-compact-closed给出不相交的开集$U_y \supseteq K$和$V_y \ni y$。有限个集合$V_{y_1}, \dots, V_{y_k}$覆盖$L$。令$V$为其并集，$U = U_{y_1} \cap \dots \cap U_{y_k}$。
:::

::: solution exr:tcpt-intersection
1. 两个集合都是闭集，因此它们的交集 $C$ 是闭集。它是紧集 $K$ 的一个闭子集，所以根据 @thm:tcpt-closed-subset 在子空间 $K$ 中的应用，它是紧的。
2. 设$K_i = q([-1, 1] \times \{ i \})$，其中$i = 1, 2$。两者都是$[-1, 1]$的连续像，因此都是紧集。它们的交集是$q(([-1, 0) \cup (0, 1]) \times \{ 1 \})$，它与$[-1, 0) \cup (0, 1]$同胚，因此不是紧集。
:::

::: solution exr:tcpt-order-max
假设$f(X)$没有最大元素。那么对每个$x \in X$，都存在$y \in f(X)$使$f(x) < y$，因此开集$f^{-1}((-\infty, y))$（其中$y \in f(X)$）覆盖$X$。由$y_1, \dots, y_n$可知，其中有限多个覆盖$X$。设$y_j$是其中最大的一个。则对每个$x$都有$f(x) < y_j$，但对满足$f(x) = y_j$的点$x$而言，这并不成立。
:::

::: solution exr:tcpt-product-factors
投影 $X \times Y \to X$是连续且满射的，因此 $X$由 @thm:tcpt-image可知是紧集。闭映射性质是 @chk:tcpt-products，第3部分，因子顺序互换。双曲线 $\{ (x, y) : x y = 1 \}$是闭集，其到第一因子的投影是 $\mathbb{R} \setminus \{ 0 \}$，该投影不是闭集。
:::

::: solution exr:tcpt-lean
```lean
example {X : Type*} [TopologicalSpace X] [CompactSpace X] (s : Set X) (hs : IsClosed s) :
    IsCompact s :=
  hs.isCompact

example {X : Type*} [TopologicalSpace X] [T2Space X] (s : Set X) (hs : IsCompact s) :
    IsClosed s :=
  hs.isClosed
```
:::

::: solution exr:tcpt-omega-one-closed
1. 设$B$是所有满足有限多个$\mathcal{U}$覆盖$[\beta, \omega_1]$的序数$\beta \le \omega_1$的集合。一个$\mathcal{U}$满足$\omega_1$，且包含一个区间$(\alpha, \omega_1]$，所以$\alpha + 1 \in B$。设$\beta$是$B$的最小元素，并假设$\beta > 0$。一个集合$U \in \mathcal{U}$满足$\beta$。若$\beta$是极限序数，则$U$包含一个区间$(\alpha, \beta]$，其具有$\alpha < \beta$，于是$\alpha + 1 < \beta$位于$B$中。若$\beta = \alpha + 1$，则一个$\mathcal{U}$的集合满足$\alpha$，且$\alpha \in B$。两种情形都与$\beta$的选择矛盾，故$\beta = 0$。
2. 空间$[0, \omega_1]$紧，其序拓扑是 Hausdorff 的，而$[0, \omega_1)$是去掉点$\omega_1$后的子空间。@thm:tcpt-one-point的第3部分适用，因为$[0, \omega_1)$局部紧。每个点$\alpha$都落在开集$[0, \alpha + 1)$中；把$\omega_1$换成$\alpha$后由第1部分可知，该开集包含在紧集$[0, \alpha]$中。
3. 一个序列在$[0, \omega_1]$中要么取值$\omega_1$无限多次，然后具有一个常数子列，要么它有一个子列位于$[0, \omega_1)$中，该子列由@prop:tcpt-omega-one可知存在收敛子列。
:::

::: solution exr:tcpt-q-star
由@thm:tcpt-one-point的第1部分可知，$\mathbb{Q}^*$是紧致的。设$U$为关于$0$的开集，$\mathbb{Q}^* \setminus K$为关于$\infty$的开集，且$K$是紧集。由@sec:tcpt-local中的论证，$\mathbb{Q}$的紧子集在$\mathbb{Q}$中没有内点。所以$U \not\subseteq K$，且这两个开集相交。第2部分的证明不成立，因为$0$没有紧邻域。
:::

::: solution exr:tcpt-closed-fibres
集合$X \setminus U_y$是闭集，所以$f(X \setminus U_y)$是闭集，而$V_y$是开集。它满足$y$，因为$f^{-1}(y) \subseteq U_y$。也满足$f^{-1}(V_y) \subseteq U_y$。有限多个集合$V_{y_1}, \dots, V_{y_k}$覆盖了$K$。那么$f^{-1}(K)$位于$U_{y_1} \cup \dots \cup U_{y_k}$中，这是一个$\mathcal{U}$类集合的有限并。
:::

::: solution exr:tcpt-compact-nbhds
取$U$开，$K$紧，且$x \in U \subseteq K$。集合$K$是紧Hausdorff空间，点$x$与集合$K \setminus (U \cap W)$互不相交。第二个集合在$K$中闭，故为紧集。由@thm:tcpt-compact-closed在$K$中，存在$A \ni x$与$B \supseteq K \setminus (U \cap W)$，它们在$K$中开。令$V = A \cap U \cap W$，它在$X$中开。其闭包位于$K$，因为$K$闭，且它避开$B$，因为$K \setminus B$在$K$中闭且满足$A$。所以$\overline{V} \subseteq K \setminus B \subseteq U \cap W \subseteq W$，而$\overline{V}$作为$K$的闭子集是紧的。
:::

::: solution exr:tcpt-not-sequential
令$S = \{ n_2, n_4, n_6, \dots \}$。则对偶数$k$有$x_{n_k}(S) = 1$，对奇数$k$有$x_{n_k}(S) = 0$，因为指标$n_k$互不相同。到坐标$S$的投影是连续的，所以若$x_{n_k} \to x$，则在离散空间$\{ 0, 1 \}$中$x_{n_k}(S) \to x(S)$。但这个序列无限多次取到两个值，因此不收敛。
:::

::: solution exr:tcpt-bicompact
本论文对“双紧”的定义是：每个开覆盖都有一个有限子覆盖。由@thm:tcpt-variants可知，双紧空间是极限点紧的。反过来，设$X$是具有可数基$\mathcal{B}$且极限点紧的豪斯多夫空间，并设$\mathcal{U}$是一个开覆盖。对每个属于$\mathcal{U}$中某个集合的$B \in \mathcal{B}$，选取这样一个集合。这些选出的集合构成可数子覆盖，因为每个点$x \in U \in \mathcal{U}$都有一个基本集$B$满足$x \in B \subseteq U$。由@thm:tcpt-variants的第3部分，$X$是可数紧的，因此这个可数覆盖有有限子覆盖。
:::

::: solution exr:tcpt-alexandroff
空间$X$是度量空间$X^*$的子空间，因此是可度量化的。每个$x \in X$都满足$d(x, \infty) > 0$，所以它属于某个$K_n$。集合$K_n$在$X^*$中是闭集，因为$d(\cdot, \infty)$连续，所以它是紧集。不可数离散空间是局部紧致且可度量化的。它的单点紧化是紧集，并且有不可数多个孤立点，因此不可分；但紧致度量空间是可分的（@prop:cpt-separable）。所以它不可度量化。
:::
