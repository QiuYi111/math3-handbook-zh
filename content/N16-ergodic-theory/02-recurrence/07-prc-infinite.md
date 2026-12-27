---
title: 无限测度
---

本节中$\mu$是σ-有限测度（@def:salg-measure），可能带有$\mu(X) = \infty$，且$T \colon X \to X$对每个$A \in \mathcal{B}$可测，并满足$\mu(T^{-1}A) = \mu(A)$。现在，相同测度的无穷多个不相交集合可以容纳于该空间中。

::: definition def:prc-wandering (游移集与保守映射)
**游移集**是满足下面的$W \in \mathcal{B}$的集合：其中$W, T^{-1}W, T^{-2}W, \dots$两两不相交。如果每个游移集都是零测集，就称映射$T$为**保守映射**。
:::

若$\mu(X) = 1$，则每个保持$\mu$的映射都是保守的。若$T$是保守的，@thm:prc-poincare的证明可以原样适用，因为其中的集合$B$是游移集。

::: theorem thm:prc-hopf (霍普夫)
设$T$保持σ-有限测度$\mu$。则$X$是两个集合$C$与$D$的不交并，其中$D$是可数个游移集的并，$C$不含正测度的游移集。它们在零测集意义下唯一，且：

1. $T^{-1}C = C$和$T^{-1}D = D$几乎处处成立。
2. 对于每一个$A \in \mathcal{B}$，几乎每一个$A \cap C$点都无限次地返回到$A$。
3. 若$T$可逆，则存在一个游移集$W$，使得$D$在零测集意义下是集合$T^n W$（$n \in \mathbb{Z}$）的不交并。
:::

这是$T$的**霍普夫分解**，分为保守部分$C$和耗散部分$D$。只有第 3 部分需要逆映射，@exr:prc-conservative给出了它的证明。其余部分则利用一个有限的测度，取所有游移集的并中最大的那一个。

::: proof
*集合 $D$。*设$X$是有限测度集合$X_1, X_2, \dots$的不交并。那么$\nu(E) = \sum_j 2^{-j} \frac{\mu(E \cap X_j)}{1 + \mu(X_j)}$是有限测度，其零测集与$\mu$的零测集相同。设$s$是$\nu(E)$在所有“游荡集合的可数并”$E$上的上确界，并选取这样的并$D_i$，使$\nu(D_i) \to s$。那么$D = \bigcup_i D_i$是这样的并，且$\nu(D) = s$。如果$C = X \setminus D$包含一个正测度的游荡集合$W$，就会有$\nu(D \cup W) > s$。

*唯一性。* 设$C', D'$是另一个这样的对。游移集的子集仍是游移集，因此$C \cap D'$是$C$的可数个游移子集的并，是零测集。$C' \cap D$也是零测集。

*第 1 部分。* 若$W$是游移集，则$T^{-1}W$也是游移集。因此$T^{-1}D \subseteq D$在零测集意义下成立。下面只需证明$D \cap T^{-1}C$是零测集。设$A \subseteq C$的测度有限，再设$F = D \cap T^{-1}A$。在零测集意义下，点$x \in T^{-n}F$满足$T^j x \in D$对$0 \le j \le n$成立，且$T^{n+1}x \in A \subseteq C$。因此，用@eq:prc-entry-sets的记号，$x \in E_{n+1}$成立，且$\mu(F) = \mu(T^{-n}F) \le \mu(E_{n+1})$。由$A$对整个集合$\mu(E_{n+1}) = \mu(A \cap \{ r_A > n + 1 \})$应用@eq:prc-entry-sum，而它趋于$\mu( A \cap \{ r_A = \infty \} )$。最后的集合是$C$的游移子集，所以$\mu(F) = 0$。由于$C$是这类集合$A$的可数并，结论成立。

*第二部分.* 设 $A' = A \cap C$ 和 $B = A' \setminus \bigcup_{n \ge 1} T^{-n}A'$。这是 $C$ 的一个游荡子集，因此 $\mu(B) = 0$。属于 $A'$ 且仅有限次返回 $A'$ 的点位于 $\bigcup_{n \ge 0} T^{-n}B$，这是一个零测集。
:::

对于$x \mapsto x + 1$，我们可以取$W = [0, 1)$，以及$C = \emptyset$（@fig:prc-hopf）。但保持无限测度的映射也可以是保守的。

::: example ex:prc-boole (布尔映射)
设$Tx = x - \frac1x$（$x \ne 0$），且$T0 = 0$。方程$x - \frac1x = y$的两个解就是方程$x^2 - yx - 1 = 0$的两个根。一个为负，一个为正，两者都随$y$增大，且它们的和为$y$。因此，除去点$0$外，$[a, b]$的原像是两个区间，总长度为$b - a$。故$T$保持勒贝格测度$m$，先对区间成立，再对所有博雷尔集成立（@prop:salg-sigma-finite-uniqueness）。

设 $A = [-1, 1]$。若 $x > 1$，则 $0 < Tx < x$。轨道不可能始终位于 $1$ 上方，因为其极限 $L \ge 1$ 将满足 $L = L - \frac1L$。因此它进入 $A$。由对称性，$x < -1$ 情况同样成立，所以*每一个*轨道无限次访问 $A$。现在设 $W$ 为游荡的。对每个 $N$
$$ \int_W \sum_{n=0}^{N} 1_A(T^n x) \, dm = \sum_{n=0}^N m(W \cap T^{-n}A) = \sum_{n=0}^N m( T^{-(N-n)}W \cap T^{-N}A ) \le m(T^{-N}A) = 2 , $$
因为集合$T^{-(N-n)}W$互不相交。当$N \to \infty$时，左边的和在每一点都趋于$\infty$。所以$m(W) = 0$，且$T$是保守的。
:::

::: figure fig:prc-hopf {fig=n16-prc-hopf width=0.95}
两条保持长度的直线映射。（a）$x \mapsto x + 1$：集合$W = [0, 1)$是游移集，轨道会离开它。（b）布尔映射：一条轨道的$55$步中，有十次访问$[-1, 1]$。
:::

::: pitfall pit:prc-infinite (不带平均时间返回)
在保守系统中，平均返回时间可以是无穷的。对于布尔映射和$A = [-1, 1]$，@thm:prc-kac的证明成立，因为由@eq:prc-entry-sum可得$\mu(E_n) \to 0$。它给出$\int_A r_A \, dm = m(\mathbb{R}) = \infty$。
:::

::: check chk:prc-infinite
1. 求映射 $T(x, y) = (x + y, y)$ 的 $\mathbb{R}^2$ 在勒贝格测度下的 $C$ 和 $D$。
2. 一个不与任何前像相交的集合$T^{-1}W, T^{-2}W, \dots$是否总是游移的？
:::
