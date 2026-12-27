---
title: 两个端点
---

有两个端点的群包含一个指数有限的$\mathbb{Z}$。为证明这一点，我们把凯莱图的一半推入它自身（@fig:gend-two）。

::: figure fig:gend-two {fig=g17-gend-two width=0.95}
一个在两个方向上都很长的凯莱图。集合$A$是有限集$K$右侧的部分。元素$g$把$K$移到$A$中，所以$gA$是$A$的真子集。部分$F = A \setminus gA$是有限的，它的平移$g^nF$铺满整个群。
:::

::: theorem thm:gend-two (具有两个端点的群)
设$G$是有限生成群。下列条件等价。

1. $G$有两个端点。
2. $G$有一个指数有限的无限循环子群。
3. $G$有一个有限正规子群$N$，使得$G/N$同构于$\mathbb{Z}$或同构于$\mathbb{Z}/2 * \mathbb{Z}/2$。
:::

::: proof
*从2到1。*由@prop:qiso-first可知，群$G$与有两个端点的$\mathbb{Z}$拟等距。用@thm:gend-invariant。

*从3到1。*群$G$与$G/N$拟等距。如果$c$和$c'$生成$\mathbb{Z}/2 * \mathbb{Z}/2$的两个因子，那么每个元素都是$(cc')^n$或$(cc')^nc$，其中$n \in \mathbb{Z}$。所以$\langle cc' \rangle$是指数为$2$的无限循环群，并且$G/N$在两种情况下都具有性质2。

*为1做准备。*设$X$是$G$的凯莱图，它有两个端点$\varepsilon^+$和$\varepsilon^-$。对集合$A \subseteq G$，记$A^* = G \setminus A$；如果$A$和$B$只在有限多个元素上不同，记$A \sim B$。我们考虑这样的集合$A$：在$A$和$A^*$之间只有有限多条边。对这种集合和端点$\varepsilon$，取一个包含这些边的所有端点的有限集$K$。则$\varepsilon(K)$位于$A$或$A^*$中，我们就说$\varepsilon$位于$A$或$A^*$中。取更大的$K$，结论不变。假设$A$和$B$是两个这样的集合，它们包含相同的端点。取一个对两者都适用的有限集$K$，并令$\varepsilon^+(K) \neq \varepsilon^-(K)$。则$X \setminus K$有两个无穷连通分支和有限多个有限连通分支，并且无穷连通分支与$A$和$B$的对称差不相交。所以$A \sim B$。

现在取一个有限连通集$K$，满足$1 \in K$和$\varepsilon^+(K) \neq \varepsilon^-(K)$，并令$A = \varepsilon^+(K)$。从$A$出发的每条边都终止于$K$，所以这样的边只有有限条。满足$h$和$h\varepsilon^+ = \varepsilon^+$的元素构成一个子群$H$，其指数为$1$或$2$。对$h \in H$，集合$hA$和$A$包含同一个端点$\varepsilon^+$，所以$hA \sim A$。

从1到2。我们首先找到一个$g \in H$，带有$gA \subsetneq A$。集合$A \cap H$是无限的。这一点对$H = G$显然成立。否则选择$x \in G \setminus H$。无穷多个$y \in A$与$K$的距离大于$|x|$，位于$H$，或位于$yx^{-1}$。由于$d(y, yx^{-1}) = |x|$，从$y$到$yx^{-1}$的最短路径避开$K$，因此$yx^{-1} \in A$。所以由@lem:gend-translates可知，存在一个$g \in A \cap H$，带有$gK \subseteq A$。那么$gA$就是$X \setminus gK$中属于$g\varepsilon^+ = \varepsilon^+$的连通分支。集合$K \cup \varepsilon^-(K)$是连通的，且与$gK$不相交，因此它位于属于$\varepsilon^-$的连通分支中。所以$gA$与$K$不相交。集合$gA \cup gK$是连通的，与$K$不相交且包含$gK \subseteq A$。因此它位于$A$中，且$gA \subsetneq A$。

集合$F = A \setminus gA$是有限且非空的。我们有$\cdots \subsetneq g^2A \subsetneq gA \subsetneq A \subsetneq g^{-1}A \subsetneq \cdots$，所以$g$的阶是无限的。我们断言$\bigcap_{n \geq 0} g^nA$是空集。设$x$属于所有$g^nA$且满足$n \geq 0$，并设$y \in A^*$。从$x$到$y$的一条路径对每个$n \geq 0$都包含一条离开$g^nA$的边。因此，路径中存在一条边$e$在$g^nA$处离开，对无穷多个$n$成立，并且随后$g^{-n}e$离开$A$。这样的边只有有限多条，故$g^{-n}e = g^{-m}e$对无穷多个$n$以及某个固定的$m$成立。但保持某条边的元素会交换其两个端点，而$G$在顶点上作用自由。因此，最多有两个元素保持$e$，矛盾。同样地，从所有$g^{-n}A$之外的一点到$A$中一点的路径表明$\bigcup_{n \geq 0} g^{-n}A = G$。因此，对每个$x \in G$，存在最大的$n \in \mathbb{Z}$使得$x \in g^nA$成立，然后$x \in g^nF$成立。所以
$$ G = \bigcup_{n \in \mathbb{Z}} g^nF . $$ {#eq:gend-tiles}
$G$是$\langle g \rangle f$与$f \in F$的陪集的并集，且$\langle g \rangle$具有有限指数。

从1到3。对于集合$P \sim Q$，设$[P : Q] = |P \setminus Q| - |Q \setminus P|$。如果$P \sim Q \sim R$，那么
$$ [P : Q] + [Q : R] = [P : R] , \qquad [Q : P] = -[P : Q] , \qquad [P^* : Q^*] = -[P : Q] , $$ {#eq:gend-index}
如你通过观察每个点的贡献所见。同样，对于$h \in G$有$[hP : hQ] = [P : Q]$。对于$h \in H$，令$\varphi(h) = [A : hA]$。则$\varphi(hh') = [A : hA] + [hA : hh'A] = \varphi(h) + \varphi(h')$，所以$\varphi \colon H \to \mathbb{Z}$是同态，且$\varphi(g) = |F| > 0$。令$N$为其核。则$H/N \cong \mathbb{Z}$。不存在满足$n \neq 0$的幂$g^n$属于$N$，所以$N$的不同元素位于$\langle g \rangle$的不同陪集之中。陪集只有有限多个，所以$N$是有限群。$H$中有限阶的元素属于$N$，因为$\mathbb{Z}$除了$0$之外没有有限阶元素。所以$N$是$H$中所有有限阶元素的集合。子群$H$在$G$中是正规的，所以$N$在$G$中是正规的。对于$G = H$，我们已经完成。

设$G \neq H$和$x \in G \setminus H$。则$x$交换了两个端点，所以$xA \sim A^*$。设$h \in H$、$P = xA$和$k = xhx^{-1} \in H$。我们有$kP = xhA$，所以$[P : kP] = \varphi(h)$。由@eq:gend-index和$P \sim A^*$得
$$ [P : kP] = [P : A^*] + [A^* : kA^*] + [kA^* : kP] = [A^* : kA^*] = -\varphi(k) . $$
所以 $\varphi(xhx^{-1}) = -\varphi(h)$。设 $\bar x$是 $x$在 $G/N$中的像，且设 $t$生成 $H/N \cong \mathbb{Z}$。则 $\bar x t \bar x^{-1} = t^{-1}$。元素 $\bar x^2$属于 $H/N$，因此它是 $t^m$的幂。它与 $\bar x$可交换，所以 $t^m = \bar x t^m \bar x^{-1} = t^{-m}$且 $m = 0$。因此 $\bar x^2 = 1$，且 $(t\bar x)^2 = t (\bar x t \bar x^{-1}) \bar x^2 = 1$。存在从 $\mathbb{Z}/2 * \mathbb{Z}/2$到 $G/N$的同态，满足 $c \mapsto t\bar x$和 $c' \mapsto \bar x$。它将 $(cc')^n$映射到 $t^n$，并将 $(cc')^nc$映射到 $t^{n+1} \bar x$。这些元素互不相同，且均为 $G/N$阶，因此这是一个同构。
:::

证明展示了如何区分这两种情况：$G/N \cong \mathbb{Z}$，当且仅当$G$固定两个端点。

::: example ex:gend-two (有三个端点的群)
对于$\mathbb{Z} \times \mathbb{Z}/2$，子群$N$的商群是$\mathbb{Z}/2$。由两个反射$x \mapsto -x$和$x \mapsto 1 - x$生成的无限二面体群$D_\infty$同构于@exr:qiso-dihedral。它同构于$\mathbb{Z}/2 * \mathbb{Z}/2$，且此时$N$是平凡的。它有两个端点，但不同构于$\mathbb{Z}$，并且每个反射都交换这两个端点。在$\langle a, t \mid a^3 = 1, tat^{-1} = a^{-1} \rangle$中，子群$N = \langle a \rangle$的商群是$\mathbb{Z}$。该群不同构于$\mathbb{Z} \times \mathbb{Z}/3$，因为$a$和$t$不交换。
:::

::: check chk:gend-two
1. 设$G = \mathbb{Z} \times \mathbb{Z}/2$，其中$A = \{ (n, i) : n \geq 1 \}$。计算$\varphi(h)$，取$h = (5, 1)$。
2. 对于$G = D_\infty$，哪个子群是$H$？它上面的$\varphi$是什么？
3. 有两个端点的群能包含$\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$吗？能包含$\mathbb{Z}^2$吗？
:::
