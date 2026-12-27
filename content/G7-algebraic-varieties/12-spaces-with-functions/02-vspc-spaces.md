---
title: 有函数的空间
---

## 定义

在准射影簇上，正则性是局部性质。一个正则函数的限制仍是正则的，小开集上的正则函数若在交集上一致，则可以拼接，且$1/f$在$f$没有零点的地方是正则的。我们现在将这三个事实作为定义。

::: definition def:vspc-space (函数空间)
一个**带函数的空间**是拓扑空间$X$，并附带对每个开集$U \subseteq X$的一组函数$U \to k$$\mathcal{O}_X(U)$。每个$\mathcal{O}_X(U)$都是一个$k$-代数，具有函数的和与积，包含常数，并满足三个条件。

1. *限制条件*：若$f \in \mathcal{O}_X(U)$和$V \subseteq U$为开集，则$f|_V \in \mathcal{O}_X(V)$。
2. 局部部分。若$U = \bigcup_i U_i$在开集$U_i$上成立，且$f : U \to k$是满足$f|_{U_i} \in \mathcal{O}_X(U_i)$对所有$i$的函数，则$f \in \mathcal{O}_X(U)$。
3. *可逆元。*若$f \in \mathcal{O}_X(U)$，则$D(f) = \{ p \in U : f(p) \ne 0 \}$是开集，且$1/f \in \mathcal{O}_X(D(f))$。

$\mathcal{O}_X(U)$的元素是$U$上的*正则函数*。
:::

::: lean def:vspc-space
:::

*带函数空间之间的态射*$\varphi : X \to Y$是一个连续映射，并且对所有开集$V \subseteq Y$和所有$f \in \mathcal{O}_Y(V)$，满足$f \circ \varphi \in \mathcal{O}_X(\varphi^{-1}(V))$。和以前一样，我们记作$\varphi^*f = f \circ \varphi$。恒等映射和态射的复合都是态射。同构是双射的态射，且其逆也是态射。由条件2，如果映射在$X$的一个开覆盖的各个集合上的限制都是态射，那么这个映射就是态射。

@fig:vspc-restriction展示了前两个条件。

::: figure fig:vspc-restriction {fig=g7-vspc-restriction width=0.8}
在不含$a$的直线上、不含$b$的直线上以及两个开集的并集上的正则函数。$f$在$U_i$上的限制是$f_i$。反之，$f_1$与$f_2$在$U_1 \cap U_2$上一致，因此它们是同一个函数$f$的组成部分。
:::

我们需要两种类型的例子。

- *准射影簇。* 设$X$为准射影簇，其正则函数为（@def:mrat-regular）。条件1和条件2成立，因为定义涉及点的邻域。若$f = G/H$在某个开集上成立，则$1/f = H/G$其中$G \ne 0$，且由@lem:mrat-continuous可得条件3。
- *子集。* 设$X$为一个具有函数的空间，$Z \subseteq X$为其任意子集，配备子空间拓扑。设$\mathcal{O}_Z(W)$为在$W$上、在$W$的每一点附近可表示为$X$上开集上的正则函数限制的函数集合。则$Z$是一个具有函数的空间。映射$T \to Z$是态射，当且仅当它是到$X$的态射，因为$Z$上的函数是局部限制。对于开集$Z$，有$\mathcal{O}_Z(W) = \mathcal{O}_X(W)$。这是我们对每一个开集和闭集所使用的结构。

::: proposition prop:vspc-same-morphisms (旧的态射) {lean="none: the Lean files define spaces with functions, but Mathlib has no structure of one on a quasi-projective variety to compare the two kinds of morphisms"}
设$X$和$Y$为准射影簇，$\varphi : X \to Y$为一个映射。下列条件等价。

1. $\varphi$是@def:mrat-morphism意义下的簇态射。
2. $\varphi$是具有函数$X$和$Y$的空间之间的态射。
3. 每一个$p \in X$都有一个开邻域$U$，使得$\varphi$将其映射到一个仿射开子集$V \subseteq Y$，而$\varphi : U \to V \subseteq \mathbb{A}^m$的坐标是$U$上的正则函数。
:::

证明是 @exr:vspc-same-morphisms。特别地，准射影簇由其正则函数在同构意义下确定。

## 映射到仿射簇

本节中的仿射簇$Y$是某个$\mathbb{A}^n$的闭子集，并配备其正则函数。下一个命题将@prop:mrat-to-affine推广到所有带函数的空间。条件3正是由此而来。

::: proposition prop:vspc-to-affine (映射到仿射簇) {lean="none: the Lean files define spaces with functions, but Mathlib has no morphisms of them to affine varieties as sets of points, so this bijection has no statement there"}
设$X$为一个具有函数的空间，$Y \subseteq \mathbb{A}^n$为一个仿射簇。

1. 映射$\varphi = (\varphi_1, \dots, \varphi_n) : X \to Y$是态射，当且仅当$\varphi_1, \dots, \varphi_n \in \mathcal{O}_X(X)$。
2. 映射$\varphi \mapsto \varphi^*$是从态射$X \to Y$到$k$-代数同态$k[Y] \to \mathcal{O}_X(X)$的双射。
:::

::: proof
1. $\varphi_i$是坐标$y_i$的拉回。因此，如果$\varphi$是态射，它们就是正则的。反过来，设所有$\varphi_i$都是正则的。对于$g \in k[Y]$，函数$g \circ \varphi$是$\varphi_i$中的多项式，因此属于$\mathcal{O}_X(X)$。集合$\varphi^{-1}(D(g)) = D(g \circ \varphi)$由条件 3 是开集。集合$D(g)$构成$Y$的拓扑的一组基，因此$\varphi$是连续的。现在设$f \in \mathcal{O}_Y(V)$。根据@thm:mrat-affine-regular，$V$被集合$D(h)$覆盖，且在这些集合上，对于某个$g \in k[Y]$，有$f = g/h^m$上的$h \in k[Y]$。在$\varphi^{-1}(D(h)) = D(h \circ \varphi)$上，函数$f \circ \varphi$是$g \circ \varphi$与$1/(h \circ \varphi)$的幂的乘积。由条件 3，它在那里是正则的；由条件 2，它在$\varphi^{-1}(V)$上是正则的。
2. $\varphi$的坐标是$\varphi^*(y_i)$，所以$\varphi$由$\varphi^*$确定。设$\alpha : k[Y] \to \mathcal{O}_X(X)$是同态，并令$\varphi = (\alpha(y_1), \dots, \alpha(y_n))$。对$n$个变元的多项式$g$，得到$g \circ \varphi = \alpha(g|_Y)$。若$g$在$Y$上为零，则$g \circ \varphi = 0$。因此$\varphi$把$X$映入$Y$。由第1部分可知它是态射，并且$\varphi^* = \alpha$。
:::

::: pitfall pit:vspc-inverses (第三个条件是必需的)
设$X$为带 Zariski 拓扑的直线，并约定在每个非空开集上都只把多项式称为正则函数。条件1和条件2成立，因为在非空开集上一致的两个多项式相等。$k[t]$的恒等映射是同态$k[\mathbb{A}^1] \to \mathcal{O}_X(X)$。但恒等映射$X \to \mathbb{A}^1$不是态射，因为$1/t$在$D(t)$上不是$X$上的正则函数。条件3排除了这个$X$。
:::

::: check chk:vspc-spaces
1. 设$X$为一个带有离散拓扑的集合，且每个函数都是正则的。这三个条件成立吗？在两个这样的空间之间，哪些映射是态射？
2. 设$X$为带有函数的空间。证明$X$上的正则函数与态射$X \to \mathbb{A}^1$相同。
3. 在圆$S = V(x^2 + y^2 - 1) \subseteq \mathbb{A}^2$中，设$Z$为三个点的集合。$Z$上的正则函数是什么？
:::
