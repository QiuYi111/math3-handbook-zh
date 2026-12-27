---
title: 几乎每个点都会返回
---

设$(X, \mathcal{B}, \mu, T)$为系统（@def:mps-system），即$A \in \mathcal{B}$时$\mu(X) = 1$，且$\mu(T^{-1}A) = \mu(A)$。若$T^n x \in A$，则称点$x \in A$在时刻$n \ge 1$返回$A$。

## 庞加莱定理

设$B$为$A$中永不返回$A$的点组成的集合。一个轨道不可能在两个不同时刻都位于$B$中。因此集合$B, T^{-1}B, T^{-2}B, \dots$两两不相交，如图@fig:prc-poincare所示，并且它们的测度都等于$B$的测度。

::: figure fig:prc-poincare {fig=n16-prc-poincare width=0.9}
该证明排除了这样的点：这些点$B \subseteq A$永不返回$A$。$B$的原像两两不相交且测度相同。它们可能与$A$相交，但不与$B$相交。
:::

::: theorem thm:prc-poincare (庞加莱回归定理)
设$(X, \mathcal{B}, \mu, T)$为一个系统，且设$A \in \mathcal{B}$。几乎每个$A$中的点都无限次返回$A$：存在一个零测集$Z$，使得对每个$x \in A \setminus Z$，都有无穷多个$n \ge 1$满足$T^n x \in A$。
:::

::: proof
集合$B = A \setminus \bigcup_{n \ge 1} T^{-n}A$可测，它由$A$中永不返回的点组成。设$0 \le m < n$，并假设$x \in T^{-m}B \cap T^{-n}B$。则$y = T^m x$属于$B$，而$T^{n-m} y = T^n x$属于$B \subseteq A$。所以$y$返回$A$，这是不可能的。因此，所有满足$n \ge 0$的$T^{-n}B$两两不相交。每个的测度都是$\mu(B)$，所以对每个$N$都有$N \mu(B) \le 1$，从而$\mu(B) = 0$。

现在让$x \in A$仅有限次出现。设$n \ge 0$为满足$T^n x \in A$的最后一次出现。则$T^n x \in B$。因此$x$属于$Z = \bigcup_{n \ge 0} T^{-n}B$，这是一个零测集。
:::

$T$不必可逆，系统不必是遍历的，空间也不必是标准的。对于保持面积的平面区域映射，N10 有第一种形式（@thm:apm-recurrence）。

这个零测集不能省略。在倍增映射$x \mapsto 2x \bmod 1$下，集合$A = [\frac14, \frac34]$中的点$\frac12$映到$0$并停在那里，因此它永不返回。

## 回复点

每个集合$A$都有自己的零测集$Z$。为了使所有小球合用一个零测集，我们使用可数基。

::: corollary cor:prc-recurrent-points (几乎每个点都是回复的)
设$X$为紧度量空间，$\mu$为其博雷尔集上的概率测度，$T \colon X \to X$为保持$\mu$的博雷尔映射。对几乎每个$x$，存在时刻$n_1 < n_2 < \cdots$满足$T^{n_i} x \to x$。
:::

::: proof
这个空间可分（@prop:cpt-separable），因此它有由可数个开集组成的基（$U_1, U_2, \dots$）（@thm:sax-second-countable）。由@thm:prc-poincare可知，存在一个零测集$Z_j$，使得$U_j \setminus Z_j$中每个点都无限次返回$U_j$。设$x$在零测集$\bigcup_j Z_j$之外。对每个$i \ge 1$，选取一个$U_j$，它包含$x$，且位于以$x$为中心、半径为$\frac1i$的球内。有无穷多个$n$满足$T^n x \in U_j$，因此我们可以选取$n_i > n_{i-1}$，使得$d(T^{n_i} x, x) < \frac1i$。
:::

该证明对每个可分度量空间都成立，且无需$T$连续。N10 证明了紧空间上的连续映射有回复点（@thm:erg-birkhoff-recurrence）。@thm:prc-poincare回答了@sec:prc-opening的问题。

::: pitfall pit:prc-poincare (该定理没有说明的内容)
$A$的点在不同时间返回，因此可能不存在某个$n$，使得$A$中的大部分点都回到$A$。该定理还需要有限测度：对于直线上的$x \mapsto x + 1$，没有点会返回到$[0, 1)$。@sec:prc-infinite处理了这种情况。
:::

## 盒子里的气体

设$x$描述密闭盒子中气体所有分子的位置和速度。在给定能量的状态下，运动定律保持一个有限测度。因此，几乎每种一开始所有分子都在盒子左半边的气体，都会再次出现在左半边。1896年，策梅洛以此反对玻尔兹曼的热学理论；该理论认为气体会趋向平衡态@zermelo1896。玻尔兹曼的回答是时间的长度@boltzmann1896。下一节将把这个回答讲得更精确。

::: check chk:prc-poincare
1. 在证明中，哪里用到了$\mu(X)$是有限的？
2. 设$T$为恒等映射。定理说明了什么？集合$B$是什么？
3. 给出一个点$[0, \frac12)$，它在二倍映射作用下的轨道永远不会回到$[0, \frac12)$，或证明这样的点不存在。
:::
