---
title: 概形
---

## 定义

带无穷远点的$\mathbb{Z}$上的直线不是某个环的$\operatorname{Spec}$，但它的每个点都有一个这样的邻域。这就是概形的条件。它类似于流形的条件，只是把$\mathbb{R}^n$的开集换成了仿射概形。

::: definition def:schm-scheme (方案)
**概形**是一个局部环空间$X$，其中每个点都有一个开邻域$U$，使得$(U, \mathcal{O}_X|_U)$是仿射概形。*概形态射*就是局部环空间的态射。

开集$U \subseteq X$是*仿射*的，如果$(U, \mathcal{O}_X|_U)$是仿射概形。$X$的*仿射开覆盖*是由仿射开集组成的覆盖。
:::

::: lean def:schm-scheme
:::

所以概形态射是连续映射，并且函数的拉回把零点送到零点（@prop:lrs-vanish）。对于概形$X$和环$A$，@thm:aff-adjunction给出了所有态射$X \to \operatorname{Spec} A$：它们就是环同态$A \to \Gamma(X, \mathcal{O}_X)$。

若$U$是仿射开集，其环为$A = \mathcal{O}_X(U)$，则通过@cor:aff-canonical-map的自然同构，将$U$与$\operatorname{Spec} A$等同。对于$f \in A$，开集$U_f = D(f)$是仿射的，其环为$A_f$（@prop:aff-basic-affine）。我们称这些集合为$U$的*基本开集*。@fig:schm-pieces展示了一条具有三个仿射部分的曲线。

::: figure fig:schm-pieces {fig=g13-schm-pieces width=0.95}
一条曲线$X$由三个仿射开集及其对应的三个谱构成。环$A_1$、$A_2$和$A_3$分别是各部分上的函数环。在$X$上的全局函数是一组三元组，其元素在重叠区域上一致。
:::

::: example ex:schm-first (一些方案和两个不是空间的空間)
1. 仿射概形是概形，空空间$\operatorname{Spec} 0$也是概形。
2. 任意一族仿射方案的不相交并是一个方案（@ex:lrs-disjoint-union）。
3. $\mathbb{P}^1_{\mathbb{Z}}$是一个方案，因为每个点都位于两条仿射直线之一。
4. 只有一个点的空间以及环 $\mathbb{Z}_{(3)}$ 构成一个局部环空间，但它不是概形。该点的唯一邻域是整个空间，且 $\operatorname{Spec}\mathbb{Z}_{(3)}$ 有两个点。
5. 直线$\mathbb{R}$及其连续函数构成一个局部环空间，但不是方案。仿射方案是准紧的（@prop:prsp-quasi-compact），而$\mathbb{R}$的任意非空开集都不是准紧的。
:::

## 方案的开集

::: proposition prop:schm-basis (仿射开集构成拓扑的一个基。)
设$X$为一个方案。

1. 仿射开集是$X$拓扑的一个基。
2. 对于每一个开集 $U \subseteq X$，开子空间 $(U, \mathcal{O}_X|_U)$是一个概形。
3. 设$U$和$V$为仿射开集，且$x \in U \cap V$。存在一个开集$W$，满足$x \in W \subseteq U \cap V$，它是$U$的一个基本开集，也是$V$的一个基本开集。
:::

::: proof
1. 设$W$是开集且$x \in W$。点$x$有一个仿射开邻域$U$。$U$的基本开集是$U$拓扑的一个基，所以其中有一个包含$x$且位于$W \cap U$内。它是仿射的。
2. 根据第1部分，$U$中的每个点都在$U$内有一个仿射开邻域。
3. 选择$f \in \mathcal{O}_X(U)$与$x \in U_f \subseteq U \cap V$，然后选择$g \in \mathcal{O}_X(V)$与$x \in V_g \subseteq U_f$。放置$W = V_g$。$g$在$U_f$上的限制是$\mathcal{O}_X(U)_f$中的一个元素，因此它与$h \in \mathcal{O}_X(U)$是$h/f^n$。集合$W$由$U_f$上$g$不满足$0$的点构成。在$U_f$上，函数$f$是一个单位，因此这些是$U_f$上$h$不满足$0$的点。故$W = U_f \cap U_h = U_{fh}$。
:::

::: lean prop:schm-basis
:::

方案$(U, \mathcal{O}_X|_U)$是$X$的一个**开子方案**。一个像位于$U$中的映射$Y \to X$，等同于一个映射$Y \to U$，正如我们在@sec:lrs-open中所见。

::: example ex:schm-punctured (一个非仿射的开子方案)
设$k$为一个域，设$U$为不含原点的平面$\operatorname{Spec} k[x, y]$。由@prop:schm-basis知，它是一个概形，具有由$D(x)$和$D(y)$构成的仿射开覆盖。由@prop:aff-punctured知，它不是仿射的，且$\Gamma(U, \mathcal{O}_U) = k[x, y]$。因此，一个概形可以是两个仿射开集的并集，且仍不是仿射的。
:::

两个仿射开集的交集是开集，因此是一个方案，但不一定仿射。@ex:schm-two-origins说明了这一点。该命题的第3部分在此处有帮助：小的基本开集属于两个仿射部分。

::: pitfall pit:schm-points-map (一个态射不仅仅是其在点上的映射。)
设$A$是一个环，其中$p = 0$对素数$p$成立。则$\varphi(a) = a^p$是环同态$A \to A$，且对每个素理想$\mathfrak{p}$有$\varphi^{-1}(\mathfrak{p}) = \mathfrak{p}$。因此，$\operatorname{Spec} A \to \operatorname{Spec} A$在$\varphi$上的映射是点上的恒等映射。对于$A = \mathbb{F}_p[t]$而言，它不是恒等映射，因为它将函数$t$映射回$t^p$。要证明两个映射相等，还需比较它们对应的函数。
:::

::: check chk:schm-schemes
1. 开子集$\operatorname{Spec}\mathbb{Z} \setminus \{(2), (3)\}$是仿射的吗？它的环是什么？
2. 设$X$是一个恰有一个点的概形。证明$X$是仿射的。哪些环会出现？
3. 描述从方案$X$到$\operatorname{Spec}\mathbb{Z}[t]$以及到$\operatorname{Spec}\mathbb{Z}[t, t^{-1}]$的态射。
4. 设$U$是$X$的一个仿射开集，且设$f \in \Gamma(X, \mathcal{O}_X)$。为何$U \cap X_f$是仿射的？
:::
