---
title: 第一推论
---

要使用性质（T），我们需要表示。每个$G$在集合$X$上的作用给出一个表示：$G$在$\ell^2(X)$上通过$(\pi(g)f)(x) = f(g^{-1}x)$作用。然后$\pi(g)\delta_x = \delta_{gx}$对于函数$\delta_x$成立，该函数在$x$处为$1$，在其他地方为$0$。一个固定的函数在每个轨道上是常数，并且在每个无限轨道上是$0$的。

::: theorem thm:kazh-generated (可由有限个元素生成的)
设$(S, \varepsilon)$是$G$的一个卡日丹对。则$S$生成$G$。所以具有性质 (T) 的群是有限生成的。
:::

::: proof
设$H$是$S$生成的子群，且$G$作用于$\ell^2(G/H)$。每个$s \in S$固定$\delta_H$，因为$sH = H$。所以$\delta_H$是$(S, \varepsilon)$-不变的，并存在一个不变函数$\neq 0$。由于$G/H$是一个轨道，它是有限的。设它有$m$个点。

假设$m \geq 2$。现在让$G$作用于$G/H$上满足和为$0$的函数空间。函数$\delta_H - \frac1m$属于这个空间，它不是$0$，并且每个$s \in S$都固定它。所以该空间包含一个非零固定函数$\neq 0$。但这样的函数是常数，其和为$0$，矛盾。因此$m = 1$且$H = G$。
:::

该证明不使用可数性。例如，群$\mathbb{Q}$、$SL(3, \mathbb{Q})$以及$\mathbb{N}$的全部置换构成的群都不具有性质 (T)。

::: proposition prop:kazh-quotient (商)
设$q \colon G \to Q$是满同态。如果$(S, \varepsilon)$是$G$的卡日丹对，那么$(q(S), \varepsilon)$是$Q$的卡日丹对。
:::

::: proof
设$\pi$是$Q$的一个酉表示。则$\pi \circ q$是$G$在相同空间上的一个表示。它具有相同的不变向量，且$\pi$的$(q(S), \varepsilon)$-不变向量也是$(S, \varepsilon)$对$\pi \circ q$的不变向量。
:::

::: corollary cor:kazh-abelian (有限阿贝尔化)
若$G$具有性质(T)，则$G / [G, G]$是有限的。特别地，不存在从$G \to \mathbb{Z}$出发的满同态。
:::

::: proof
群$\mathbb{Z}$不具有性质 (T)。由@eq:kazh-shift，它在$\ell^2(\mathbb{Z})$上的表示有几乎不变向量，但没有非零固定向量$\neq 0$。所以$\mathbb{Z}$不是$G$的商群。群$G/[G, G]$是阿贝尔群，并且可由@thm:kazh-generated有限生成。如果它是无限的，那么它就有$\mathbb{Z}$作为直因子（@thm:fab-structure），于是$\mathbb{Z}$就是$G$的商群。
:::

这排除了非平凡自由群以及亏格至少为$1$的闭定向曲面的基本群。它不排斥$SL(2, \mathbb{Z})$，其阿贝尔化有$12$个元素（@cor:bsth-sl2-free）。我们将在下一节中再次讨论这个群。

差一个因子，函数$f_n$在$\mathbb{Z}$上是边界较小的集合的指示函数。具有这类集合的群就是第七章中的顺从群。

::: theorem thm:kazh-amenable (具有性质 (T) 的顺从群)
具有性质 (T) 的顺从群是有限群。
:::

::: proof
设$(S, \varepsilon)$是可和群$G$的 Kazhdan 对。由@thm:kazh-generated，集合$S$生成$G$，对称集合$S' = S \cup S^{-1}$亦然。由@def:amen-group和@thm:amen-invariant可得$h(G, S') = 0$。因此存在有限非空集合$F \subseteq G$，使得$|\partial F| < \frac12\varepsilon^2|F|$。

让$G$通过$(\rho(g)f)(x) = f(xg)$作用在$\ell^2(G)$上，并设$f = |F|^{-1/2}\,1_F$。函数$\rho(s)1_F$是其中$Fs^{-1}$的指示函数。集合$F$和$Fs^{-1}$大小相同，因此对$s \in S'$，由@eq:amen-count可得
$$ \| \rho(s)f - f \|^2 = \frac{|Fs^{-1} \setminus F| + |F \setminus Fs^{-1}|}{|F|} = \frac{2|Fs^{-1} \setminus F|}{|F|} \leq \frac{2|\partial F|}{|F|} < \varepsilon^2 . $$
所以$f$是$(S, \varepsilon)$-不变的，且$\ell^2(G)$中存在一个函数$\neq 0$，所有$\rho(g)$都固定它。它是常值函数，所以$G$有限。
:::

不仅如此：具有性质（T）的群在可遍群中的像是有限群，因为该像可遍且具有性质（T）。两类群之间存在许多群。自由群$F_2$既不可遍，也不具有性质（T）。

::: check chk:kazh-first
1. 证明$SL(3, \mathbb{Q})$不是有限生成的。为什么这说明它不具有性质（T）？
2. 群$\mathbb{Z}/2 * \mathbb{Z}/3$的有限阿贝尔化是什么阶的？
3. 设$G$具有性质（T），并设$f \colon G \to H$是到多项式增长群的同态。关于$f(G)$，你能得出什么结论？
:::
