---
title: 网
---

序列是定义在$\mathbb{N}$上的函数，其极限只取决于$\mathbb{N}$的序：索引较大的项必须靠近极限。网保留了这一思想，并允许索引集为任意集合，其中任意两个索引总有某个共同的后继索引。

::: definition def:fil-directed-set (有向集)
一个**有向集**是非空集合$D$，配备一个关系$\le$，该关系是自反且传递的，并且任意两个$d, e \in D$都有上界：某个$f \in D$满足$d \le f$和$e \le f$。
:::

::: lean def:fil-directed-set
:::

这种关系不必是反对称的，两个索引也不必可比。这些都是有向集。

- $\mathbb{N}$带上它的序，以及每个全序集，如$[0, \omega_1)$。
- 点$x$的邻域族$\mathcal{N}(x)$，当$M \subseteq N$时记作$N \le M$。集合$N \cap M$是$N$和$M$的上界。这是@fig:fil-opening中的序。
- 一个集合$I$的所有有限子集，按包含关系排序。并集是一个上界。
- $[a, b]$的带标记划分：点$a = t_0 < t_1 < \dots < t_k = b$，每个区间内有一个标记$s_i \in [t_{i-1}, t_i]$。划分$Q$在划分$P$之后，如果$P$中的每个点都是$Q$中的点。两个划分以它们点的并集为上界，标记任取。两个点相同而标记不同的划分互相在对方之后，所以这个序不是反对称的。
- 两个有向集的乘积$D \times E$，在$(d, e) \le (d', e')$成立时，当且仅当$d \le d'$和$e \le e'$。

@fig:fil-directed画了其中三个。

::: figure fig:fil-directed {fig=g1-fil-directed width=1.0}
三个有向集。(a) 自然数，是一条链。(b) $\{ 1, 2, 3 \}$的子集按包含关系排序；集合$\{ 1 \}$和$\{ 2 \}$不可比，$\{ 1, 2 \}$是它们二者的上界。(c) $[0, 1]$的三个划分；上面两个不可比，最下面的一个包含两者的所有划分点，在每一个之后。
:::

::: definition def:fil-net (网)
空间$X$中的**网**是从有向集$D$出发的函数$x \colon D \to X$。对$x(d)$记作$x_d$，整个网记作$(x_d)_{d \in D}$。当存在某个$d_0 \in D$，使得对所有$d \ge d_0$都有$x_d \in A$时，称这个网*最终*在集合$A$中。当对每个$d_0$都存在某个$d \ge d_0$，使得$x_d \in A$时，称它*经常*在$A$中。
:::

::: lean def:fil-net
:::

一个最终属于$A$且最终属于$B$的网，最终属于$A \cap B$：如果$d_1$对$A$成立，且$d_2$对$B$成立，那么$d_1$和$d_2$的上界同时对两者成立。这一步使用了有向集的上界，下面的证明会反复使用它。

::: definition def:fil-net-limit (网的极限)
一个网$(x_d)_{d \in D}$在$X$中收敛于$x \in X$，记作$x_d \to x$，当且仅当它最终处于$x$的每一个邻域内。则$x$是该网的极限。
:::

::: lean def:fil-net-limit
:::

对于$D = \mathbb{N}$这是序列的收敛（@def:tsp-convergence）。族$(\alpha)_{\alpha < \omega_1}$，带有$x_\alpha = \alpha$，是$[0, \omega_1]$中以$[0, \omega_1)$为索引的网。它收敛于$\omega_1$：$\omega_1$的一个邻域包含一个区间$(\gamma, \omega_1]$，且对每一个$\alpha \ge \gamma + 1$，$x_\alpha$都在其中。

有两个网来自分析。设$f \colon [a, b] \to \mathbb{R}$为连续函数。带标记划分的黎曼和$\sum_i f(s_i)(t_i - t_{i-1})$是一个以带标记划分作索引的网，它收敛于$\int_a^b f$（@exr:fil-riemann）。设$(a_i)_{i \in I}$为实数。部分和$\sum_{i \in K} a_i$是一个以有限集合$K \subseteq I$作索引的网。对于$I = \mathbb{N}$，该网收敛当且仅当级数$\sum a_n$绝对收敛。这些极限促使E. H. Moore和H. L. Smith于1922年提出网的概念[@moore1922]。

## 闭包、连续性与极限

第一个定理为每个空间弥补了@thm:sax-sequence-lemma。

::: theorem thm:fil-closure-nets (用网刻画闭包)
设$A \subseteq X$。点$x$属于$\overline{A}$，当且仅当$A$中的某个网收敛于$x$。
:::

::: proof
设$x \in \overline{A}$。每个$N \in \mathcal{N}(x)$都包含一个关于$x$的开集，由@prop:tsp-closure-limit-points可知该开集与$A$相交。对每个$N$选取一点$x_N \in N \cap A$。这给出一个以$\mathcal{N}(x)$为索引的网。若$N_0$是$x$的邻域，且$N \ge N_0$，则$x_N \in N \subseteq N_0$。所以$x_N \to x$。

反之，设 $x_d \to x$，其中每个 $x_d \in A$。关于 $x$ 的每个开集都包含某个 $x_d$，因此与 $A$ 相交，且 $x \in \overline{A}$。
:::

::: lean thm:fil-closure-nets
:::

证明要从每个邻域中选取一个点，因此用到了选择公理。在$[0, \omega_1]$中，无需选择，上方的网$(\alpha)_{\alpha < \omega_1}$也能达到$\omega_1$；而在$\mathbb{R}_c$中，由@exr:fil-cocountable-net可在$[0, 1]$中给出一个网，它收敛到$2$。

::: theorem thm:fil-continuity-nets (网的连续性)
一个映射$f \colon X \to Y$在$x$处连续，当且仅当$f(x_d) \to f(x)$对于每个网$(x_d)$满足$x_d \to x$。因此，$f$连续当且仅当它保持所有网的极限。
:::

::: proof
设$f$在$x$处连续，设$x_d \to x$，并设$V$是$f(x)$的邻域。则$x$有一个邻域$U$满足$f(U) \subseteq V$。该网最终落在$U$中，因此$f(x_d)$最终落在$V$中。

设$f$在$x$处不连续。则存在$f(x)$的一个邻域$V$，使得对每个$N \in \mathcal{N}(x)$都有$f(N) \not\subseteq V$。选取$x_N \in N$满足$f(x_N) \notin V$。由@thm:fil-closure-nets可得$x_N \to x$，而$f(x_N)$始终不在$V$中。最后的结论由@thm:tmap-equivalent-forms得出，因为$f$在每一点连续，所以它是连续的。
:::

::: lean thm:fil-continuity-nets
:::

::: theorem thm:fil-hausdorff-nets (用网刻画 Hausdorff 性质)
一个空间$X$是Hausdorff空间，当且仅当$X$中的每一个网至多有一个极限。
:::

::: proof
@exr:fil-unique-limit证明在Hausdorff空间中，一个网至多有一个极限。反之，设$x \ne y$是由不能被两个不相交的开集分开的点组成的点对。则对任意$N \in \mathcal{N}(x)$和$M \in \mathcal{N}(y)$，$N \cap M$非空，因为$N$和$M$分别是关于$x$和$y$的开集。以有向集$\mathcal{N}(x) \times \mathcal{N}(y)$为索引构造一个网，并选取$z_{(N, M)} \in N \cap M$。对$x$的任意邻域$N_0$，每个索引$(N, M) \ge (N_0, X)$都有$z_{(N, M)} \in N \subseteq N_0$。因此$z \to x$，同理有$z \to y$，于是该网有两个极限。
:::

::: lean thm:fil-hausdorff-nets
:::

数列无法检验豪斯多夫性质。在$\mathbb{R}_c$中，一个数列至多只有一个极限，因为它从某一点开始是常数。但两个非空开集在$\mathbb{R}_c$中补集都是可数的，因此它们相交，而$\mathbb{R}_c$不是豪斯多夫空间。

## 子网与聚点

一个序列有子序列。一个网有子网，其索引可以来自一个新的定向集。

::: definition def:fil-subnet (子网)
设$(x_d)_{d \in D}$是一个网。一个网$(y_e)_{e \in E}$称为它的**子网**，当存在映射$\varphi \colon E \to D$满足以下性质，使得$y_e = x_{\varphi(e)}$成立时：对每个$d_0 \in D$，存在$e_0 \in E$，使得对所有$e \ge e_0$都有$\varphi(e) \ge d_0$。
:::

::: lean def:fil-subnet
:::

映射$\varphi$不必是单射或递增的。它只需将$E$的索引移到$D$的远处。子序列是一种子网，此时$E = \mathbb{N}$且$\varphi(k) = n_k$。序列的子网不一定是子序列，如@fig:fil-subnet所示。收敛于$x$的网的子网也收敛于$x$。若该网对$d \ge d_0$最终落在$N$中，则其子网对$e \ge e_0$最终落在$N$中。

::: figure fig:fil-subnet {fig=g1-fil-subnet width=1.0}
(a) 序列$x_n = (-1)^n (1 + 1/n)$没有极限。(b) 子网$y_t = x_{2 \lfloor t \rfloor}$，以实数$t \ge 1$及其通常顺序为索引集。映射$\varphi(t) = 2 \lfloor t \rfloor$对$t \ge n$满足$\varphi(t) \ge n$。该子网收敛到$1$，即虚线，且它不是子序列，因为其索引集不是$\mathbb{N}$。
:::

::: definition def:fil-cluster-point (网的聚点)
若一个网在$x$的每个邻域中都频繁出现，则称点$x$是该网的**聚点**。
:::

::: lean def:fil-cluster-point
:::

极限是一个聚点。序列@fig:fil-subnet有两个聚点$1$和$-1$，没有极限。

::: theorem thm:fil-cluster-subnet (聚点与子网)
一个点$x$是网$(x_d)_{d \in D}$的聚点，当且仅当该网存在一个子网收敛于$x$。
:::

::: proof
设$x$为聚点。设$E$是由满足$d \in D$、$N \in \mathcal{N}(x)$和$x_d \in N$的数对$(d, N)$组成的集合。当$d \le d'$且$N' \subseteq N$时，定义$(d, N) \le (d', N')$。集合$E$是有向集。设$(d_1, N_1)$和$(d_2, N_2)$属于$E$，设$d_3$是$d_1$和$d_2$的上界，并设$N = N_1 \cap N_2$。该网在$N$中频繁出现，因此存在某个$d \ge d_3$使得$x_d \in N$成立，且$(d, N)$是$E$中的上界。

设$\varphi(d, N) = d$。对$d_0 \in D$，数对$(d_0, X)$属于$E$，且每个$(d, N) \ge (d_0, X)$都有$\varphi(d, N) \ge d_0$。因此$y_{(d, N)} = x_d$是一个子网。设$N_0 \in \mathcal{N}(x)$。存在某个$d$满足$x_d \in N_0$，且每个$(d', N') \ge (d, N_0)$都有$x_{d'} \in N' \subseteq N_0$。因此该子网收敛于$x$。

反过来，设子网$(x_{\varphi(e)})_{e \in E}$收敛到$x$。设$N \in \mathcal{N}(x)$和$d_0 \in D$。存在某个$e_1$，对$e \ge e_1$有$\varphi(e) \ge d_0$；并存在某个$e_2$，对$e \ge e_2$有$x_{\varphi(e)} \in N$。取$e_1$和$e_2$的一个上界$e$，可得索引$d = \varphi(e) \ge d_0$满足$x_d \in N$。
:::

::: lean thm:fil-cluster-subnet
:::

对于序列来说，该定理不成立。序列@exr:tcpt-not-sequential有一个聚点，因为它位于紧致空间中（@thm:fil-compact-nets），但它没有收敛的子列。证明中构建的网的索引集是$E$，它可能远大于$\mathbb{N}$。

::: check chk:fil-nets
1. 令$0$为实数。包含它的所有开区间按反包含关系排序，是否构成有向集？是否为全序集？
2. 设$x_n = n$在$\mathbb{R}$中，其中$n \ge 1$。$y_t = x_{\lfloor t \rfloor}$对实数$t \ge 1$而言是子网吗？它收敛吗？
3. 在@thm:fil-cluster-subnet的证明中，对每个$d_0$，为什么$(d_0, X)$属于$E$？
:::
