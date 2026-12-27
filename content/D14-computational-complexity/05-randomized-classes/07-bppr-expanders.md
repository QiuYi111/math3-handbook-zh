---
title: 扩张图
---

间隙$1 - \frac{\lambda(G)}{d}$可能非常小，例如在长环中。哪些图的间隙大呢？完全图在每个顶点上都有一个环，它的$A(u, v) = 1$处处成立，除第一个外所有特征值都是$0$。但它的度是$n$。我们两个都想要：间隙不趋于$0$，且度不增长。

::: definition def:bppr-expander (扩张图) {lean="none: Mathlib has regular graphs, but not this notion"}
设$G$是$d$-正则图。数$\lambda(G) / d$称为它的**谱扩张**。取一列$d$-正则图，它们有同一个$d$，且顶点数没有上界。如果存在一个$\sigma < 1$，使得对序列中的每个$G$都有$\lambda(G) / d \leq \sigma$，那么它就是一族**扩张图**。
:::

谱扩张*小*是好事。由@lem:bppr-converge，这种图中的随机游走在经过$O(\log n)$步后就接近均匀分布，而不是像环那样需要$n^2$步。没有连通图能比这个阶更好：度为$d$时，$t$步的游走至多到达$(d + 1)^t$个顶点。

## 数边

设$S$和$T$是顶点集合，不必不相交。令
$$ e(S, T) = \sum_{u \in S} \sum_{v \in T} A(u, v) . $$
这计算的是从$S$到$T$的边数。两端都在$S \cap T$中且不是环的边算两次，每个方向各算一次。如果从$S$发出的$d |S|$条边端均匀地落在所有顶点上，那么$e(S, T)$就会等于$\frac{d |S| |T|}{n}$。在$\lambda$小的图中，这对所有集合几乎都成立。

::: lemma lem:bppr-mixing (扩张混合引理) {lean="none: the mixing lemma is not in Mathlib"}
设$G$是$d$-正则图，有$n$个顶点，且$\lambda = \lambda(G)$。对任意顶点集$S$和$T$，
$$ \Bigl| e(S, T) - \frac{d \, |S| \, |T|}{n} \Bigr| \leq \lambda \sqrt{ |S| \, |T| \Bigl( 1 - \frac{|S|}{n} \Bigr) \Bigl( 1 - \frac{|T|}{n} \Bigr) } \leq \lambda \sqrt{|S| \, |T|} . $$
:::

这就是**扩张混合引理**。思路：把每个集合的向量分成其均值部分和与常数向量正交的部分。

::: proof
设$\mathbf{1}_S$在$S$的顶点上取$1$，其他位置取$0$，并记$\mathbf{1}_S = \frac{|S|}{n} \mathbf{1} + f$和$\mathbf{1}_T = \frac{|T|}{n} \mathbf{1} + g$。那么$f$和$g$都与$\mathbf{1}$正交，并且
$$ \|f\|^2 = |S| - \frac{|S|^2}{n} = |S| \Bigl( 1 - \frac{|S|}{n} \Bigr) , \qquad \|g\|^2 = |T| \Bigl( 1 - \frac{|T|}{n} \Bigr) . $$
由于$A \mathbf{1} = d \mathbf{1}$，向量$A \mathbf{1}$和$g$互相垂直，向量$A f$和$\mathbf{1}$也互相垂直。因此
$$ e(S, T) = \langle A \mathbf{1}_S, \mathbf{1}_T \rangle = \frac{|S| \, |T|}{n^2} \, d n + \langle A f, g \rangle . $$
在特征向量基下，$f$沿$\mathbf{1}$方向没有分量，所以$\|A f\| \leq \lambda \|f\|$。由柯西-施瓦茨不等式，$|\langle A f, g \rangle| \leq \lambda \|f\| \|g\|$。这就是第一个不等式，第二个是显然的。
:::

::: example ex:bppr-mixing (二十五个顶点)
下一节给出一个$8$-正则图，它的顶点是模$5$的$25$个数对$(x, y)$，其中$\lambda = 5.325\ldots$（@fig:bppr-mixing）。设$S$是$x = 0$的五个顶点。该引理说$e(S, S)$与$\frac{8 \cdot 5 \cdot 5}{25} = 8$相差至多$5.325 \cdot 5 \cdot \frac{20}{25} = 21.30$。计数给出$e(S, S) = 24$，差值为$16$。对于满足$x = 2$的五个顶点$T$，计数是$e(S, T) = 4$。

现在设$S$是满足$x, y \in \{0, 1, 2\}$的九个顶点组成的块。均值是$\frac{8 \cdot 81}{25} = 25.92$，计数是$e(S, S) = 48$，该引理允许的差值是$5.325 \cdot 9 \cdot \frac{16}{25} = 30.67$。
:::

::: figure fig:bppr-mixing {fig=d14-bppr-mixing width=0.95}
@sec:bppr-gabber-galil在模$5$的$25$个数对上的图。左图：九个顶点块内的边。右图：从该块到其他顶点的边。两幅图分别显示$e(S, S) = 48$和$e(S, \overline{S}) = 24$。粗线表示两条平行边。环是一个小圆圈，旁边标着环的个数。
:::

## 大边界

::: corollary cor:bppr-edge-expansion (边扩张) {lean="none: rests on the eigenvalues of a graph with parallel edges"}
设$G$为$d$-正则图，有$n$个顶点。对每个顶点集$S$，有$e(S, \overline{S}) \geq (d - \lambda) \, \frac{|S| (n - |S|)}{n}$。若$0 < |S| \leq \frac n2$，则$e(S, \overline{S}) \geq \frac{d - \lambda}{2} |S|$。
:::

::: proof
取混合引理中的$T = \overline{S}$。均值是$\frac{d |S| (n - |S|)}{n}$。平方根是$\sqrt{|S| (n - |S|) \cdot \frac{n - |S|}{n} \cdot \frac{|S|}{n}} = \frac{|S| (n - |S|)}{n}$。
:::

所以对于 D3 的边扩张$h(G)$，有$h(G) \geq \frac{d - \lambda}{2}$。这是切格不等式（@thm:gmx-cheeger）的一半，现在对带环和平行边的图也成立。

::: remark rem:bppr-bipartite (二部扩张图)
编码使用两边的图，其中左边每个小集合在右边都有很多邻点（@def:expc-expander）。扩张图可以给出这样的图：取$V$的两个副本，对每条边$uv$，把左边的$u$与右边的$v$连接起来。对于集合$S$，令$N(S)$为其邻点集合，并令$\sigma = \lambda / d$。从$S$到$T = V \setminus N(S)$没有边。由$e(S, T) = 0$，混合引理平方后给出
$$ |S| \, |T| \leq \sigma^2 (n - |S|)(n - |T|) , \qquad \text{hence} \qquad |N(S)| \geq \frac{|S|}{\sigma^2 + (1 - \sigma^2) \frac{|S|}{n}} . $$
所以小集合以接近$\sigma^{-2}$的倍数增长。D5 的码需要超过$\frac d2$的倍数。这个界给不出它，因为对于大图，$\sigma^{-2}$至多约为$\frac{d^2}{4(d - 1)}$（@exr:bppr-lower-bound）。
:::

## 每个大小

下一节的显式图有$n^2$个顶点。在第11章中，我们需要每个顶点数都有一个图。把顶点粘合在一起就能得到。

::: corollary cor:bppr-expander-every-size (每种大小的扩张图) {lean="none: rests on the eigenvalues of a graph with parallel edges"}
对每个$n \geq 1$，设$G_n$是$d$-正则图，有$n^2$个顶点且$\lambda(G_n) \leq \lambda_0$，其中$\lambda_0 < d$。那么对每个$N \geq 1$，存在$4d$-正则图$H_N$，有$N$个顶点且$\lambda(H_N) \leq 3d + \lambda_0$。由$G_{\lceil \sqrt N \, \rceil}$的边列表可以在关于$N$的多项式时间内计算出$H_N$的边列表。
:::

::: proof
*图。* 设$n = \lceil \sqrt N \, \rceil$。则$n^2 \geq N$。此外$n^2 \leq 4N$，因为$n < \sqrt N + 1 \leq 2 \sqrt N$。把$G_n$的顶点从$0$到$n^2 - 1$编号，若两个顶点的编号模$N$相等，就把它们粘合。这得到$N$个类，第$i$类有$s_i$个顶点，且$1 \leq s_i \leq 4$。保留所有边：两个类之间的边成为$H_N$的边。不在同一个类内且不是环的边，其两个端点在该类中，它变成两条环。环仍是一条环。所以第$i$类得到度$d s_i$。最后给它添加$d (4 - s_i)$条环。于是$H_N$是$4d$-正则图。

*形式。* 设$B$是$H_N$的邻接矩阵，$A$是$G_n$的邻接矩阵。对于类上的向量$f$，设$F$是$G_n$的顶点上的向量，对第$i$类中的每个$v$，有$F_v = f_i$。由构造，
$$ \langle B f, f \rangle = \langle A F, F \rangle + \sum_i d (4 - s_i) f_i^2 , \qquad \|F\|^2 = \sum_i s_i f_i^2 . $$

*上界。* 设$f$与$\mathbf{1}$正交，且$\|f\| = 1$。写成$F = c \mathbf{1} + F'$，其中$F'$与$\mathbf{1}$正交。那么$\langle A F, F \rangle \leq d \|c \mathbf{1}\|^2 + \lambda_0 \|F'\|^2 = d \|F\|^2 - (d - \lambda_0) \|F'\|^2$。所以
$$ \langle B f, f \rangle \leq 4d - (d - \lambda_0) \|F'\|^2 . $$
从每一类中选一个顶点。这些$N$个顶点上的$(F_v - c)^2$之和是$\sum_i (f_i - c)^2 = 1 + N c^2 \geq 1$，因为$\sum_i f_i = 0$。所以$\|F'\|^2 \geq 1$，并且$\langle B f, f \rangle \leq 3d + \lambda_0$。

*下界。* 我们有$\langle A F, F \rangle \geq d \|c \mathbf{1}\|^2 - \lambda_0 \|F'\|^2 \geq - \lambda_0 \|F\|^2 \geq - 4 \lambda_0$。所以$\langle B f, f \rangle \geq - 4 \lambda_0 > - (3d + \lambda_0)$。

$B$除第一个外的每个特征值都是这种形式的$\langle B f, f \rangle$值。
:::

更多的环几乎无害。如果我们在一个$d$-正则图的每个顶点上添加$\ell$环，那么每个特征值会增加$\ell$。度数变为$d + \ell$，且$\lambda$最多为$\lambda + \ell$。因此，差值$d - \lambda$不会减小。

::: check chk:bppr-expanders
1. 如果$T$是所有顶点的集合，混合引理说什么？
2. 环构成的族是扩张图族吗？
3. 在@cor:bppr-expander-every-size中令$N = 5$。$n$和数$s_i$分别是什么？
:::
