---
title: 答案与解法
---

## 自我检测

::: answer chk:tcon-connected
1. 第一个是离散空间，且$\{ 0 \}$既开又闭，因此它不连通。第二个是改了名的西尔皮尼空间，它是连通的：它唯一非空的真开集$\{ 0 \}$不是闭集。
2. 集合$f(X)$连通，依据是@thm:tcon-image，而$\mathbb{R}$的连通子集就是区间。
3. 每个圆都连通，作为$[0, 1]$的连续像，且两个圆有一个公共点。应用@thm:tcon-union。
:::

::: answer chk:tcon-products
1. 两个因子都连通，所以乘积连通，依据是@thm:tcon-products。
2. 不是，只要$X$非空。集合$X \times \{ a \}$和$X \times \{ b \}$构成一个分离。
3. 乘积拓扑的基本开集只限制有限多个坐标。一个序列只要在这些坐标上与给定点相同，在其后的坐标上为$0$，就属于这个基本开集。在盒拓扑中，盒$\prod_n (1, 2)$里没有这样的序列。
:::

::: answer chk:tcon-components
1. 连通分支是$[0, 1]$、$(2, 3)$和$\{ 4 \}$，即集合中最大的区间。
2. 集合$\{ 1, 2 \}$是既开又闭的，作为子空间，它的开集为$\varnothing$、$\{ 1 \}$、$\{ 1, 2 \}$，因此它是连通的。其连通分支为$\{ 1, 2 \}$和$\{ 3 \}$。
3. 设$h \colon X \to Y$是一个同胚，$C$是$X$的一个连通分支。则$h(C)$是连通的，因此它属于某个连通分支$D$。集合$h^{-1}(D)$是连通的且包含$C$，所以它是$C$，且$h(C) = D$。
:::

::: answer chk:tcon-paths
1. 映射$t \mapsto (\cos 2\pi t, \sin 2\pi t)$是从$[0, 1]$到$S^1$的连续满射，因此$S^1$是路径连通的，依据@thm:tcon-paths。
2. 坐标轴的并集是路径连通的，路径可经过原点。开半直线的并集不连通：每条半直线都是某个开半平面的迹，所以两条半射线构成一个分离。
3. 离散空间中的路径是常值路径，因为它的像是连通的，而离散空间的连通分支都是单点。
:::

::: answer chk:tcon-local
1. 不能。每个包含$0$的开集都包含形如$1/n$的点，而子空间中既包含$0$又包含某些$1/n$的集合不连通，因为$\{ 1/n \}$在其中既开又闭。
2. $\mathbb{Q}$的连通子集至多有一个点，因为两个有理数之间有一个无理数$c$，而$c$两侧的集合把它们分开。非空开集$\mathbb{Q}$是无穷集，所以它不连通。
3. 空间$X$在自身中是开集，所以它的连通分支就是路径分支，依据是@thm:tcon-open-path-connected。只有一个连通分支，所以也只有一个路径分支。
:::

::: answer chk:tcon-invariants
1. 去掉$0$后，$[0, 1)$仍然连通。去掉$(0, 1)$中任意一点会得到两个连通分支。同胚会把$0$映到一个点，去掉这个点后只剩一个连通分支。
2. 字母 L 是一个折线段，有割点。字母 O 是一个圆，没有割点。
3. $\mathbb{R}$的每个点都是割点，而$0$不是$[0, 1]$的割点。
:::

## 练习题

::: solution exr:tcon-plane-sets
1. 路径连通。横坐标$x$为有理数的点位于过它的竖直线上，纵坐标$y$为有理数的点位于过它的水平线上。这些直线都在集合中，而且每条横坐标$x$为有理数的竖直线都与每条纵坐标$y$为有理数的水平线相交。
2. 不连通：垂直线$x = \sqrt{2}$将其分开。
3. 不连通：两个开圆盘互不相交，都是非空开集。
4. 路径连通：从任一圆盘中的点到$(1, 0)$的线段（端点除外）都在该圆盘内。
:::

::: solution exr:tcon-q-cantor
1. 由@chk:tcon-local可知，$\mathbb{Q}$的连通子集都是单点集。对于准分支，集合$\mathbb{Q} \cap (-\infty, c)$（其中$c$是无理数）是既开又闭的，因此任意两个有理数分别位于不同的既开又闭集合中。
2. 康托尔集中的两点$x < y$位于其构造某一步中不同的区间里。这些区间中有一个区间，康托尔集在该区间内的点构成一个既开又闭的集合。
:::

::: solution exr:tcon-sorgenfrey
集合$[a, b)$是一个基本开集，其补集$(-\infty, a) \cup [b, \infty)$是若干基本集的并。对于$x < y$，集合$[x, y)$是既开又闭的，并包含$x$而不包含$y$，因此没有连通集同时包含两者。直线不具有局部连通性，因为关于$x$的一个开集包含某个$[x, y)$，而该集合不连通。
:::

::: solution exr:tcon-union-proof
设$B_n = A_1 \cup \dots \cup A_n$。若$B_n$连通，则$B_n$与$A_{n + 1}$都连通，并且相交，因此由第1部分可知$B_{n+1}$连通。所有集合$B_n$都包含$A_1$。若$A_1$为空，则整个并集也为空。否则它们有公共点，由第1部分可知$\bigcup_n B_n$连通。
:::

::: solution exr:tcon-cofinite
1. 两个非空开集的补集都是有限的，因此它们相交，因为$X$是无限的。所以$X$没有分离性。无限子集上的子空间拓扑仍然是余有限拓扑。
2. 集合$\mathbb{N}$配备余有限拓扑时是可数且连通的，谢尔宾斯基空间也是如此。
:::

::: solution exr:tcon-path-relation
反射性和对称性如同文中所述。让$\alpha$连接$x$到$y$，且$\beta$连接$y$到$z$。让$\gamma(t) = \alpha(2t)$对应$t \le \tfrac12$，且$\gamma(t) = \beta(2t - 1)$对应$t \ge \tfrac12$。两个公式在$t = \tfrac12$处相等，此时两者都给出$y$。它们在闭集$[0, \tfrac12]$和$[\tfrac12, 1]$上连续，因此由@thm:tmap-pasting可知$\gamma$是连续的，并且连接$x$到$z$。
:::

::: solution exr:tcon-interval-square
1. 点$\tfrac12$是$[0, 1]$的割点。正方形去掉一个点是路径连通的：其中任意两点可用一条线段相连；若这条线段经过被去掉的点，则可用经过第三点的两条线段相连。
2. 圆上的两个点把圆分成两条开弧，每条开弧都是一个开半平面与圆的交。在θ曲线上，从两条弧上各去掉一个内点。剩下部分包含第三条弧及其两个端点，并且剩下的每一块都与一个顶点相连。因此不存在圆上的一对点，去掉后圆仍连通；而θ曲线上存在这样一对点。
3. 圆去掉两个点后不连通。球面去掉两个点后是路径连通的：从其中一个点做球极投影，即可看出它与去掉一个点的平面同胚。
:::

::: solution exr:tcon-sine-local
1. 设$N$为曲线中到$(0, 0)$的距离小于$\tfrac12$的点组成的集合，设$V \subseteq N$是开集，且包含$(0, 0) \in V$。则$V$含有图上的一个点$(x_0, \sin(1/x_0))$。取$c \in (0, x_0)$，使$\sin(1/c) = 1$。直线$x = c$与曲线只有一个交点$(c, 1)$，它不在$N$中。因此，$V$在这条直线两侧的部分构成$V$的一个分离。
2. 由@thm:tcon-open-path-connected取$U = X$，每一分支都是开集。再由@prop:tcon-components-partition，它也是闭集。
:::

::: solution exr:tcon-lean
Mathlib 提供了这两个事实，即`IsConnected.image`和`isConnected_univ_pi`：

```lean
example {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] (s : Set X)
    (hs : IsConnected s) (f : X → Y) (hf : Continuous f) : IsConnected (f '' s) :=
  hs.image f hf.continuousOn

example {ι : Type*} {X : ι → Type*} [∀ i, TopologicalSpace (X i)] (s : ∀ i, Set (X i))
    (hs : ∀ i, IsConnected (s i)) : IsConnected (Set.univ.pi s) :=
  isConnected_univ_pi.mpr hs
```
:::

::: solution exr:tcon-products-proof
1. 每个投影都是连续且满射的，因为$X$非空。应用@thm:tcon-image。
2. 把$y \in \prod_{i \in F} X_i$映射到点$x$：当$x_i = y_i$时在第$i \in F$个坐标取相应值，否则取$x_i = a_i$。这个映射的每个坐标都是投影或常值映射，因此由@thm:spq-product-universal可知它连续。其逆映射是投影到$F$中坐标的投影的限制，因此也连续。
3. 选$x$与$x_i \ne a_i$对无穷多个$i$成立。则$x \notin D$，但$x \in \overline{D} = X$。
:::

::: solution exr:tcon-quasi-proof
准分支是正文中所给关系的等价类，因此它们构成$X$的一个划分。每个准分支都是闭集的交，所以是闭集。对于第2部分，设$W$是既开又闭的集合，且$x \in W$。则$W \cap C(x)$在连通集$C(x)$中既开又闭，并且包含$x$，所以它就是$C(x)$。因此，对每个这样的$W$，都有$C(x) \subseteq W$，从而$C(x) \subseteq Q(x)$。
:::

::: solution exr:tcon-local-quotient
1. 设$x \in q^{-1}(C)$，设$K$是$x$在$q^{-1}(W)$中的分支。则$q(K)$连通，包含于$W$且包含$q(x) \in C$，所以$q(K) \subseteq C$且$K \subseteq q^{-1}(C)$。
2. 由第1部分以及@thm:tcon-open-path-connected对$X$的应用，集合$q^{-1}(C)$是若干开集的并。因此$C$是开集，因为$q$是商映射；再由同一定理，$Y$是局部连通的。
:::

::: solution exr:tcon-cofinite-paths
在余有限拓扑中，单点集是闭集，所以集合$\gamma^{-1}(n)$是闭集。这些集合互不相交，只有可数多个，并且覆盖$[0, 1]$；其中有两个非空，分别是$\gamma(0)$和$\gamma(1)$对应的集合。@exr:mcon-sierpinski表明这不可能。
:::

::: solution exr:tcon-compact-quasi
设 $x \in Q$，并称 $x \in A$。紧集 $X \setminus (U \cup V)$ 的每个点 $y$ 都在 $Q$ 之外，因此关于 $x$ 的一个既开又闭的集合 $W_y$ 不包含 $y$。集合 $W_y$ 的补集覆盖 $X \setminus (U \cup V)$，因此其中有限个就覆盖了它。设 $W$ 为这有限多个集合 $W_y$ 的交。那么 $W$ 既开又闭，有 $x$，且 $W \subseteq U \cup V$。集合 $W \cap U$ 是开的，并且它是 $W \setminus V$，所以它是闭的。有 $x$，因此 $Q \subseteq W \cap U$。但 $B \subseteq Q$ 位于 $V$ 中，它不包含 $U$。所以 $Q$ 是连通的。由 @prop:tcon-quasi 可得 $C(x)$，并且它是关于 $x$ 的连通集合，因此 $Q = C(x)$。
:::

::: solution exr:tcon-sura-bura
1. 与连通集$C$相交的既开又闭的集合必包含它，所以包含$C$中一点$x$的既开又闭的集合，就是包含$C$的那些既开又闭的集合。它们的交是$Q(x) = C(x) = C$。
2. 如同@exr:tcon-compact-quasi，用$U$代替$U \cup V$：紧集$X \setminus U$被有限多个包含$C$的既开又闭集合的补集所覆盖，这些补集的补集（即这些既开又闭集合）的交是$W$。
3. 各连通分支都是单点集。对于开集$U$中的$x$，第2部分给出既开又闭集合$W$，满足$x \in W \subseteq U$。
:::

::: solution exr:tcon-lennes
1. 若$A = P \cup Q$，其中$P, Q$分离且非空，则$P = A \setminus \overline{Q}$与$Q = A \setminus \overline{P}$都是$A$中的开集，并且构成一个分离。反之，设$(P, Q)$是$A$的一个分离。则在$A$中，$P$是闭集，所以$P = A \cap \overline{P}$，且$Q \cap \overline{P} = \varnothing$。同样$P \cap \overline{Q} = \varnothing$。
2. 不相交的闭集都是自身的闭包。$(0, 1)$的闭包$[0, 1]$不含$(1, 2)$，$(1, 2)$的闭包$[1, 2]$不含$(0, 1)$。点$(1, 2)$的闭包包含$1 \in (0, 1]$。
:::
