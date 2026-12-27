---
title: 纤维及其秩
---

## 纤维与支撑

::: definition def:qcoh-fibre (纤维与秩) {lean="none: the definition is left to a later pass, with the results that use it"}
设$\mathcal{F}$是方案$X$上的一个$\mathcal{O}_X$-模，且$x \in X$。模层$\mathcal{F}$在$x$处的**纤维**是向量空间
$$ \mathcal{F} \otimes \kappa(x) = \mathcal{F}_x \otimes_{\mathcal{O}_{X, x}} \kappa(x) = \mathcal{F}_x/\mathfrak{m}_x\mathcal{F}_x $$ {#eq:qcoh-fibre}
是剩余域$\kappa(x)$上的向量空间。它的维数是$\mathcal{F}$在$x$处的*秩*，记作$\operatorname{rk}_x\mathcal{F}$。
:::

由@eq:qcoh-pullback-stalk知，这个纤维是沿态射$\operatorname{Spec}\kappa(x) \to X$拉回$\mathcal{F}$得到的。当$\mathcal{F} = \widetilde{M}$时，它就是$M \otimes_A \kappa(x)$。截面$s$在$x$附近有纤维中的取值$s(x)$。当$\mathcal{F} = \mathcal{O}_X$时，这就是函数的值。

::: definition def:qcoh-support (层的支持集)
模层$\mathcal{F}$的**支撑集**是满足$\mathcal{F}_x \ne 0$的点$x$构成的集合$\operatorname{Supp}\mathcal{F}$。
:::

::: lean def:qcoh-support
:::

当$\widetilde{M}$时，这就是模$M$的支撑（@def:lclz-support）。

## 纤维的生成元

::: proposition prop:qcoh-nakayama (生成元可以传播开来) {lean="none: the statement uses the fibre and the rank of a sheaf of modules, which this library has not stated yet"}
设$\mathcal{F}$是方案$X$上的有限型准相干层，设$x \in X$，且设$s_1, \dots, s_n$是$\mathcal{F}$在$x$的某个开邻域上的截面。如果取值$s_1(x), \dots, s_n(x)$生成纤维$\mathcal{F} \otimes \kappa(x)$，那么$s_1, \dots, s_n$在$x$的某个开邻域$V$上生成$\mathcal{F}|_V$。
:::

::: proof
我们可以取$X = \operatorname{Spec} A$、$\mathcal{F} = \widetilde{M}$，其中$M$有限生成（@prop:qcoh-finite-type），并且$s_i \in M$。设$\mathfrak{p}$是$x$对应的素理想。由@prop:lclz-generators可知，$s_i$生成$M_{\mathfrak{p}}$。于是有限生成模$Q = M/(As_1 + \dots + As_n)$满足$Q_{\mathfrak{p}} = 0$。它的支撑是闭集（@thm:lclz-support），所以对某个$f \notin \mathfrak{p}$，有$Q_f = 0$。于是$s_i$在$V = D(f)$上生成$\mathcal{F}$。
:::

特别地，如果这种层$\mathcal{F}$在$x$处的纤维是$0$，那么$\mathcal{F} = 0$在$x$附近成立。

::: theorem thm:qcoh-semicontinuous (秩在闭集上上升) {lean="none: the statement uses the fibre and the rank of a sheaf of modules, which this library has not stated yet"}
设$\mathcal{F}$是方案$X$上的有限型准相干层。

1. 对每一个$n$，集合$\{x \in X : \operatorname{rk}_x\mathcal{F} \ge n\}$是闭集。换句话说，秩是上半连续的。
2. $\mathcal{F}$的支撑集是包含$\operatorname{rk}_x\mathcal{F} \ge 1$的集合，且它是闭集。
:::

::: proof
1. 设$\operatorname{rk}_x\mathcal{F} = r < n$。在$x$附近选取截面，使其取值构成纤维的一组基。由@prop:qcoh-nakayama可知，这$r$个截面在$x$的一个开邻域$V$上生成$\mathcal{F}$。所以对所有$y \in V$，有$\operatorname{rk}_y\mathcal{F} \le r < n$。满足$\operatorname{rk}_x\mathcal{F} < n$的集合是开集。
2. 茎$\mathcal{F}_x$是有限生成的。由中山引理，它等于$0$当且仅当纤维是$0$。现在取$n = 1$，用第1部分。
:::

::: example ex:qcoh-not-finite-type (非有限型)
对不是有限型的准相干层，这三个陈述都不成立。在$\operatorname{Spec}\mathbb{Z}$上，$\widetilde{\mathbb{Q}}$的纤维在每个素理想$p$处是$0$，而在一般点处是$\mathbb{Q}$。因此，空族生成$(2)$处的纤维，但该层在$(2)$附近不是$0$。秩至少为$1$的集合不是闭集。$\bigoplus_p \mathbb{Z}/p$的支撑是所有闭点的集合。它是无限的，且缺少一般点，因此不是闭集。
:::

支撑是闭集。它是闭子方案吗？*湮灭子*$\operatorname{Ann}(\mathcal{F})$是由满足$a\mathcal{F}|_U = 0$的函数$a \in \mathcal{O}_X(U)$组成的层理想。对于有限生成的$A$-模$M$和$f \in A$，我们有$\operatorname{Ann}(M_f) = \operatorname{Ann}(M)_f$：如果$a$在$M_f$中消去所有生成元，那么对某个$n$，$f^n a$在$M$中消去它们。因此，对于有限型的准相干$\mathcal{F}$，$\operatorname{Ann}(\mathcal{F})$是准相干的。由@thm:lclz-support可知，它的闭子方案的点集是$\operatorname{Supp}\mathcal{F}$。一般地，它比这个集合上的约化结构更大（@prop:fpr-reduced）。对于$\mathbb{Z}/12$，湮灭子是$(12)$，给出的是$\operatorname{Spec}\mathbb{Z}/12$。$\{(2), (3)\}$上的约化结构则是$\operatorname{Spec}\mathbb{Z}/6$。

## 常秩

秩为$r$的局部自由层在每一点处的秩都是$r$。反过来何时成立？

::: theorem thm:qcoh-constant-rank (常秩) {lean="none: the statement uses the fibre and the rank of a sheaf of modules, which this library has not stated yet"}
设$X$为约化方案，$\mathcal{F}$是$X$上的有限型准相干层，且对所有$x \in X$有$\operatorname{rk}_x\mathcal{F} = r$。那么$\mathcal{F}$是秩为$r$的局部自由层。
:::

::: proof
设$x \in X$。在$x$附近选取截面$s_1, \dots, s_r$，使其取值构成$x$处纤维的一组基。由@prop:qcoh-nakayama可知，它们在$x$的一个仿射开邻域$V = \operatorname{Spec} A$上生成$\mathcal{F}$。这里用到$\mathcal{F}$是有限型的。于是取$M = \Gamma(V, \mathcal{F})$，映射$u : A^r \to M$，$(a_i) \mapsto \sum a_i s_i$，是满射。

设$a = (a_1, \dots, a_r)$在$u$的核中，并设$\mathfrak{q}$是$A$的任意素理想。映射$\kappa(\mathfrak{q})^r \to M \otimes \kappa(\mathfrak{q})$是满射，且两个空间的维数都是$r$，所以它是双射。$a_i$在$\mathfrak{q}$处的取值向量在这个核中。所以对所有$i$，有$a_i \in \mathfrak{q}$。因此每个$a_i$都属于$A$的所有素理想，故为幂零元（@cor:prsp-radical-primes）。该方案是约化的，所以$a_i = 0$。于是$u$是同构，且$\mathcal{F}|_V \cong \mathcal{O}_V^r$。
:::

该证明既不要求诺特环，也不要求有限表示。@fig:qcoh-constant-rank展示了一个常秩族和一个有秩跃变的族。

::: figure fig:qcoh-constant-rank {fig=g13-qcoh-constant-rank width=0.95}
两条直线上的两个族。左图：每一点的纤维都是一条直线，且该族局部自由。右图：除一点外，每一点的纤维都是一条直线。在那一点，纤维是一个平面，且该族不是局部自由的。
:::

::: example ex:qcoh-constant-rank (每个假设都是必要的)
1. *约化。* 设$X = \operatorname{Spec} k[\varepsilon]$，$\mathcal{F}$是$M = k[\varepsilon]/(\varepsilon) = k$对应的层。该方案只有一个点，该点处的秩是$1$。但$M$不是自由模，因为$\varepsilon M = 0$。
2. *有限型。* 设$A$是离散赋值环，剩余域为$k$，分式域为$K$，且设$M = K \oplus k$。在一般点处，纤维是$K$。在闭点处，纤维是$(K \otimes_A k) \oplus k = k$，因为一致化元在$K$上的作用是个双射。所以秩处处都是$1$。但$M$不是自由模，因为$k \subset M$被一致化元消去。
:::

::: corollary cor:qcoh-generic-free (在某个开集上自由) {lean="none: the statement uses the fibre and the rank of a sheaf of modules, which this library has not stated yet"}
设$X$是一个积分方案，其一般点为$\eta$，$\mathcal{F}$是有限型的准相干层。在每一点处，秩至少为$r = \operatorname{rk}_\eta\mathcal{F}$。秩为$r$的点构成一个非空开集$U$，而$U$是$\mathcal{F}$局部自由的最大的开集。
:::

::: proof
秩至少为$r$的集合是闭集且包含$\eta$，因此它是$X$。所以$U$是秩小于$r + 1$的集合，它是开集且包含$\eta$。在$U$上我们使用@thm:qcoh-constant-rank。在$\mathcal{F}$局部自由的开集上，秩是局部常数，且每个非空开集都包含$\eta$。因此该处的秩是$r$。
:::

这是开篇问题的图示。理想$(x, y)$在一般点处的秩为$1$，因此它恰好在不含原点的平面上是秩为$1$的局部自由模。

::: check chk:qcoh-fibres
1. 求$\mathbb{Z}/4 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}$在$\operatorname{Spec}\mathbb{Z}$的所有点处的层的秩，以及@cor:qcoh-generic-free的集合。
2. 设$C$为节点$\operatorname{Spec} k[x, y]/(xy)$，$\mathcal{F}$为$k[x, y]/(x)$的层。求所有点处的秩。为何这不构成对@thm:qcoh-constant-rank的反例？
3. 设$\mathcal{F}$是连通约化方案上的准相干有限型层，且秩局部常数。$\mathcal{F}$是否是秩为一的局部自由层？
4. 给出一个有限型层，使其零化子定义的闭子方案不是约化的，且其支集是平面上的一个点。
:::
