---
title: 诱导的 G-集
---

本节构造了把$G$-集限制到子群时的左伴随与右伴随。它们是 Kan 扩张的第一个实例。

## 限制到子群

设$G$是一个群。一个$G$-集是带有$G$的左作用的集合（@def:act-action）。由@prop:fnt-actions，一个$G$-集就是函子$\mathsf{B}G \to \mathsf{Set}$，等变映射就是自然变换，因此$G$-集构成函子范畴$[\mathsf{B}G, \mathsf{Set}]$。我们用$\operatorname{Hom}_G(Y, Y')$表示等变映射的集合。

设$H$是$G$的一个子群。$H$在$G$中的包含是一个函子$i \colon \mathsf{B}H \to \mathsf{B}G$。与$i$的复合是一个函子。
$$ i^\ast \colon [\mathsf{B}G, \mathsf{Set}] \to [\mathsf{B}H, \mathsf{Set}] , \qquad i^\ast Y = Y \circ i . $$
它把一个$G$-集$Y$映到同一个集合，其中只有$H$的元素起作用，并且它保持等变映射不变。我们称$i^\ast Y$为$Y$在$H$上的限制，并寻找它的两个伴随。

## 诱导 G-集与余诱导 G-集

左伴随必须在最自由的意义下，由一个$H$-集$X$构造出一个$G$-集。对$G$的每个元素，取一个$X$的副本，再沿$H$的作用把这些副本粘合起来。

设$X$是一个$H$-集。在$G \times X$上，令$\sim$为由下列关系生成的等价关系。
$$ (g h, x) \sim (g, h \cdot x) \qquad \text{for } g \in G, \ h \in H, \ x \in X . $$ {#eq:kan-induced}
诱导的$G$-集$G \times_H X$是类$[g, x]$的集合，带有作用$g' \cdot [g, x] = [g' g, x]$。该作用是良定义的，因为左乘以$g'$将@eq:kan-induced的两边分别映射到$(g' g h, x)$和$(g' g, h \cdot x)$，而这两者仍然相关。

余诱导$G$-集是映射的集合
$$ \operatorname{Hom}_H(G, X) = \{ \varphi \colon G \to X : \varphi(h g) = h \cdot \varphi(g) \text{ for all } h \in H, \ g \in G \} , $$
具有作用 $(g' \cdot \varphi)(g) = \varphi(g g')$。映射 $g' \cdot \varphi$ 仍在集合中，因为 $(g' \cdot \varphi)(h g) = \varphi(h g g') = h \cdot (g' \cdot \varphi)(g)$。该规则是左作用，因为 $(g_1 \cdot (g_2 \cdot \varphi))(g) = \varphi(g g_1 g_2) = ((g_1 g_2) \cdot \varphi)(g)$。

::: theorem thm:kan-induced (诱导与余诱导的 G-集) {lean="none: Mathlib has induced and coinduced linear representations but not induced and coinduced G-sets, and building the quotient set with its action, the coinduced set and the two natural bijections is long"}
设$H$是群$G$的一个子群。对每个$H$-集$X$和每个$G$-集$Y$，都有双射
$$ \operatorname{Hom}_G(G \times_H X, Y) \cong \operatorname{Hom}_H(X, i^\ast Y) , \qquad \operatorname{Hom}_H(i^\ast Y, X) \cong \operatorname{Hom}_G(Y, \operatorname{Hom}_H(G, X)) , $$ {#eq:kan-frobenius}
这些双射对$X$和$Y$是自然的。因此$G \times_H -$是$i^\ast$的左伴随，$\operatorname{Hom}_H(G, -)$是$i^\ast$的右伴随。
:::

::: proof
第一个双射把等变映射$f \colon G \times_H X \to Y$映到映射$u(x) = f([e, x])$。映射$u$是$H$-等变的，因为$f([e, h \cdot x]) = f([h, x]) = h \cdot f([e, x])$。逆双射把$u$映到映射$f([g, x]) = g \cdot u(x)$。这个映射是良定义的，因为$g h \cdot u(x) = g \cdot u(h \cdot x)$，并且是$G$-等变的。

第二个双射把$H$-等变映射$u \colon Y \to X$映到映射$f$，其中$f(y)(g) = u(g \cdot y)$。这里$f(y)(h g) = h \cdot f(y)(g)$，所以$f(y)$属于$\operatorname{Hom}_H(G, X)$。又有$f(g' \cdot y)(g) = u(g g' \cdot y) = (g' \cdot f(y))(g)$，所以$f$是等变的。逆双射把$f$映到映射$y \mapsto f(y)(e)$。两个双射都通过复合作用于映射，因此它们对$X$和$Y$都是自然的。
:::

@thm:kan-induced中的伴随关系是弗罗贝尼乌斯互反律的一种形式。对线性表示，从$H$到$G$的诱导是限制的左伴随，由此得到特征标的互反律。

## 计数

::: proposition prop:kan-counts (诱导 G-集与余诱导 G-集的大小) {lean="none: the sets it counts are the induced and coinduced G-sets of the theorem before it, which have no Lean form yet"}
设$G$是有限群，$H$是指数为$[G : H]$的子群（@def:cos-index），$X$是有限$H$-集。则
$$ |G \times_H X| = [G : H] \, |X| , \qquad |\operatorname{Hom}_H(G, X)| = |X|^{[G : H]} . $$ {#eq:kan-counts}
:::

::: proof
我们证明第二个计数，第一个计数由@exr:kan-induced-orbits得到。设$n = [G : H]$，并从每个右陪集$H g_j$中选出一个元素$g_j$。映射$\varphi$属于$\operatorname{Hom}_H(G, X)$，它由$n$个值$\varphi(g_j)$唯一决定，因为$\varphi(h g_j) = h \cdot \varphi(g_j)$。反过来，任取$n$个值$x_j$，都能由$\varphi(h g_j) = h \cdot x_j$得到一个这样的映射，因为$G$的每个元素都可写成某个唯一数对$(h, j)$对应的$h g_j$。
:::

@fig:kan-induced给出了$S_3$中的一个例子，其中$X$是$H$通过$s^k \mapsto s^k \cdot 0$作用于自身。因此$G \times_H X$是$G$通过$[g, h] \mapsto g h$作用于自身。

三个实例展示了该构造的多样性。

1. *一点。* 对于$H$-集$X = \{\ast\}$，类$[g, \ast]$是陪集$g H$，所以$G \times_H \{\ast\}$是左陪集的$G$-集$G / H$。
2. *平凡子群。* 对于$H = \{e\}$，关系@eq:kan-induced就是相等，所以$G \times_{\{e\}} X = G \times X$，其中$G$作用于第一个因子。这是集合$X$上的自由$G$-集。
3. *整个群。* 对于$H = G$，映射$[g, x] \mapsto g \cdot x$是同构$G \times_G X \cong X$，并且$i^\ast = 1$的两个伴随都是恒等映射。

@sec:kan-definition定义了与任意函子复合的左右伴随，@sec:kan-pointwise又把@eq:kan-induced看作余极限。

::: check chk:kan-induced
1. 设$G = \mathbb{Z}/4$，$H = \{0, 2\}$，且$2$以交换的方式作用于$X = \{0, 1\}$。$G \times_H X$有多少个元素？有多少个轨道？
2. 设$X$和$X'$为$H$-集。证明$G \times_H (X \sqcup X')$与$(G \times_H X) \sqcup (G \times_H X')$作为$G$-集是同构的。
3. 对于$H = \{e\}$，证明$\operatorname{Hom}_H(G, X)$是所有映射$G \to X$构成的集合，并在$|G| = 3$和$|X| = 2$时求出它的大小。
:::
