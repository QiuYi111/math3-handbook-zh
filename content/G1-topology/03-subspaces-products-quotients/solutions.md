---
title: 答案与解法
---

## 自我检测

::: answer chk:spq-subspaces
1. 每个点$1/n$在$A$中是开的，因为它是一个小区间轨迹。$A$中包含$0$的开集，从某个$n$开始包含所有$1/n$。因此，$A$的开集是那些避开$0$的集合，以及包含$0$且包含除有限多个点$1/n$以外的所有点的集合。
2. $\varnothing$与$X$的迹是$\varnothing$和$A$，所以$A$具有密着拓扑。
3. 它不是开集：每个以$1$为中心的开区间都含有$(1, 2)$中的有理数。它是闭集，因为它是闭集$A \cap [0, 1]$的迹。
:::

::: answer chk:spq-products
1. 基本开集是形式为 $U \times V$ 与 $U, V \in \{ \varnothing, \{ 1 \}, S \}$ 的乘积。除了 $\varnothing$ 和 $S \times S$ 外，还有 $\{ (1, 1) \}$、$\{ 1 \} \times S$ 和 $S \times \{ 1 \}$。
2. $\mathbb{R} \times \mathbb{R}$的积拓扑是平面的度量拓扑，以及$|(x + y) - (x' + y')| \le |x - x'| + |y - y'|$。
3. 在盒拓扑中它是开集，形式为一个盒。在积拓扑中它不是开集：关于$0$的每个基本开集都会使某个坐标自由，因此包含一个该坐标等于$2$的点。
:::

::: answer chk:spq-quotients
1. $\{ 0 \}$和$\{ 1 \}$的原像分别是$(-\infty, 0)$和$[0, \infty)$。只有第一个是开集，因此开集为$\varnothing$、$\{ 0 \}$和$\{ 0, 1 \}$：一个西尔皮尼克空间。
2. 投影是一个连续满射，因为$Y$非空，且由@prop:spq-projection-open知其为开映射。应用@prop:spq-closed-surjection。
3. 一个区间。从$[0, 1]$到$[0, \tfrac12]$的映射$t \mapsto \max(0, t - \tfrac12)$是连续且闭合的，因为$[0, 1]$是紧致的，并且它恰好将$[0, \tfrac12]$上的点粘合在一起。
:::

::: answer chk:spq-gluing
1. 以基点$0$和$0$而言，是的。将第一份中的$t$发送到$-t$，并将第二份中的$t$发送到$t$：这是一个闭合的连续满射到$[-1, 1]$，恰好粘合了两个零点。以基点$1$和$0$而言，楔积是$[0, 2]$，也是一个区间。
2. 两个在顶点相连的线段：一个$[-1, 1]$的复制品，顶点位于中间。
3. 商映射$q$由@prop:spq-two-origins的证明可知是开映射，且$X \setminus \{ (0, 1) \}$是开集，并且是若干类的并集。因此其像，即$\{ 0_1 \}$的补集，是开集。
:::

::: answer chk:spq-groups
1. $\mathbb{Z} \setminus \{ 0 \}$在加法下的原像为集合$\{ (m, -m) \}$的补集。每个非空的基本开集$(\mathbb{Z} \setminus F) \times (\mathbb{Z} \setminus F')$，其中$F$和$F'$均为有限，包含点$(m, -m)$。因此，原像不包含任何非空开集，不是开集。
2. 从$\mathbb{R}$到$[0, \infty)$的映射$x \mapsto |x|$在轨道$\{ x, -x \}$上连续且为常值，并且不粘合其他部分。它将开区间映射为在$[0, \infty)$中开的区间，因此是开映射且为商映射。应用@thm:spq-quotient-universal。
3. $U A$是集合$U a$的并集，且$x \mapsto x a$是同胚（@exr:spq-translations）。
:::

## 练习题

::: solution exr:spq-subspace-examples
1. $\{ n \} = \mathbb{Z} \cap (n - \tfrac12, n + \tfrac12)$在$\mathbb{Z}$中是开放的，因此每个子集都是开放的。
2. $\{ 2 \} = A \cap (\tfrac32, \tfrac52)$和$[0, 1] = A \cap (-1, \tfrac32)$是开放集，且彼此在$A$中互为补集。集合$\{ 1 \}$在$A$中不是开放集：关于$1$的每一个开区间都包含$[0, 1)$中的点。
:::

::: solution exr:spq-open-subspace
若 $B$ 在 $X$ 中是开集，则 $B = B \cap A$ 在 $A$ 中是开集。若 $B = U \cap A$，其中 $U$ 在 $X$ 中是开集，则 $B$ 是 $X$ 的两个开集之交。对于 $\mathbb{R}$ 中的 $A = [0, 1]$，集合 $B = A$ 在 $A$ 中是开集，而在 $\mathbb{R}$ 中不是开集。
:::

::: solution exr:spq-three-factors
1. 集合$U \times V \times W$在$U$、$V$、$W$中开，在$X$、$Y$、$Z$中开。
2. 这个映射是双射。它将每个基本集$U \times V \times W$映射到基本集$(U \times V) \times W$的$(X \times Y) \times Z$上，且集合$(U \times V) \times W$在那里构成一组基。因此，该映射及其逆映射都将开集映射为开集。
:::

::: solution exr:spq-edge-words
1. 环面和克莱因瓶有$V = 1$和$E = 2$，所以$V - E + F = 0$。射影平面有$V = 2$和$E = 2$，所以$1$。莫比乌斯带有$V = 2$和$E = 3$，并有两条自由边，所以$0$。
2. 角点分为三类，所以 $V - E + F = 3 - 2 + 1 = 2$。封住拉链 $a a^{-1}$ 可以得到一个底面为 $b b^{-1}$ 的圆锥；再封住那个拉链就得到一个球体。
:::

::: solution exr:spq-product-closure
关于$x$的基本开集构成在$x$处的一个基，且每个关于$x$的开集都包含一个这样的基本集合；这说明了第一个结论。设$x \in \prod_i \overline{A_i}$，设$\prod_i U_i$是关于$x$的一个基本集合。每个$U_i$都是关于$x_i \in \overline{A_i}$的开集，因此它与$A_i$相交于一点$a_i$，而$(a_i)$位于$\prod_i U_i \cap \prod_i A_i$中。所以$x$在闭包内。若$x \notin \prod_i \overline{A_i}$，则存在某个$x_j \notin \overline{A_j}$，以及一个关于$x_j$的开集$U_j$，它不包含$A_j$。于是$p_j^{-1}(U_j)$是关于$x$的开集且不包含$\prod_i A_i$。
:::

::: solution exr:spq-subspace-of-subspace
$B$在$A$中的开集是$(U \cap A) \cap B$，其中$U$在$X$中是开集。由于$B \subseteq A$，这些就是$U \cap B$，即$B$在$X$中的开集。
:::

::: solution exr:spq-hausdorff-product
1. 如果$U$和$V$在$X$中将$a$与$b$分开，那么$U \cap A$和$V \cap A$在$A$中也将它们分开。
2. 若$x \ne y$在$\prod_i X_i$中，则$x_j \ne y_j$对某个$j$成立。关于$x_j$和$y_j$的不相交开$U$和$V$给出关于$x$和$y$的不相交开集$p_j^{-1}(U)$和$p_j^{-1}(V)$。
3. 点$(x, y)$带$x \ne y$位于对角线闭包之外，当且仅当某个关于它的基本集$U \times V$不包含对角线，即$U \cap V = \varnothing$。
:::

::: solution exr:spq-r-mod-q
设$V$是$\mathbb{R}/\mathbb{Q}$中的非空开集。则$q^{-1}(V)$是开集、非空且为若干陪集的并集，因此包含一个区间及其所有有理数平移。每个实数$y$都属于这样的平移，因为$y - x \in \mathbb{Q}$对某个$x$在该区间成立，由于$\mathbb{Q}$是稠密的。所以$q^{-1}(V) = \mathbb{R}$与$V$就是整个空间。
:::

::: solution exr:spq-cone-suspension
1. 映射$(p, t) \mapsto (1 - t) p$从$S^1 \times [0, 1]$到$D^2$是连续且闭合的，因为其定义域是紧致的。它将整个圆$S^1 \times \{ 1 \}$映射到$0$，在其余部分是单射的，因为$p$和$1 - t$是非零点的方向和长度。应用@thm:spq-quotient-universal。
2. 使用$(p, t) \mapsto (\sqrt{1 - t^2}\, p, t)$从$S^1 \times [-1, 1]$到$S^2$。它将上圆和下圆分别映射到两个极点，并在其他地方是单射的。
:::

::: solution exr:spq-translations
1. 映射$x \mapsto x g$是连续的，其连续逆映射$x \mapsto x g^{-1}$。逆映射是连续的，并且是自身的逆。
2. 映射$m(x, y) = x y^{-1}$是连续的，且$m(H \times H) \subseteq H$。由@prop:spq-product-closure和@exr:tmap-closure-image可知，$m(\overline{H} \times \overline{H}) = m(\overline{H \times H}) \subseteq \overline{H}$。所以$\overline{H}$是一个子群。
:::

::: solution exr:spq-lean
Mathlib 给出乘积的普遍性质为 `continuous_pi_iff`，以及商映射的连续性为 `continuous_quot_mk`：

```lean
example {Z : Type*} [TopologicalSpace Z] {ι : Type*} {X : ι → Type*}
    [∀ i, TopologicalSpace (X i)] (f : Z → ∀ i, X i) :
    Continuous f ↔ ∀ i, Continuous fun z => f z i :=
  continuous_pi_iff

example {X : Type*} [TopologicalSpace X] (r : X → X → Prop) :
    Continuous (Quot.mk r : X → Quot r) :=
  continuous_quot_mk
```
:::

::: solution exr:spq-quotient-universal
每个$y \in Y$都等于某个$x$的$f(x)$，因为$f$是满射；并且$h(y) = g(x)$不依赖于$x$的选取，因为$g$在$f^{-1}(y)$上为常值。这是唯一满足$h \circ f = g$的映射。对$Z$中的开集$W$，$f^{-1}(h^{-1}(W)) = g^{-1}(W)$是开集，所以$h^{-1}(W)$是开集，因为$f$是商映射。在最后一部分中，对$g$和$f$应用第一部分，得到一个连续映射$k \colon Z \to Y$，满足$k \circ g = f$。于是$k \circ h \circ f = f$和$h \circ k \circ g = g$；又因为$f$和$g$是满射，所以$k \circ h$和$h \circ k$都是恒等映射。
:::

::: solution exr:spq-box-fails
1. 一个关于点$y$的基本开集，限制了有限多个坐标$n_1, \dots, n_m$到开区间。如果每个坐标序列收敛，则第$k$个点在这些区间内对$k$足够大的情形成立，因此位于该基本开集中。反之亦然，因为投影是连续的。这里$x_k$的每个坐标都是$1/k \to 0$。
2. 盒子 $\prod_n (-1/n, 1/n)$ 内不含 $x_k$，因为点 $x_k$ 的坐标 $n = k$ 是 $1/k$。若 $x_k \to y$ 在盒拓扑中成立，则也在较粗的积拓扑中成立，因此由第1部分得 $y = 0$。所以没有极限。
:::

::: solution exr:spq-projective-plane
设$P(x) = x x^{T}$，为投影到过$x$的直线的矩阵，针对$x \in S^2$。它连续，且$P(x) = P(y)$当且仅当$y = \pm x$。因此$P$是从紧致空间$S^2$到其像$M$的闭合连续满射，在$3 \times 3$矩阵空间中，且恰好粘合了轨道：$\mathbb{R}P^2 \cong M$。接下来考虑$s(u, v) = (u, v, \sqrt{1 - u^2 - v^2})$，从$D^2$映射到上半闭半圆$S^2$。每个轨道$\{ x, -x \}$与该上半部分恰有一个交点，或在赤道上两个对径点。所以$P \circ s$是从$D^2$到$M$的闭合连续满射，恰好粘合边界圆上的配对$x \sim -x$，且$D^2/{\sim} \cong M$。将边界圆划分为四段弧：对径弧被粘合，一个带有文字$a b a b$的正方形以相同方式粘合其边。
:::

::: solution exr:spq-closed-subgroup
1. 映射$(x, y) \mapsto x^{-1} y$是连续的，$R$是闭集$H$的原像。
2. $q$是开放的，由@prop:spq-orbit-open可知，基本开集$U \times V$在$q \times q$下的像为$q(U) \times q(V)$，这是开放的。
3. 设 $q(x) \ne q(y)$。则 $(x, y) \notin R$，且由于 $R$是闭集，存在关于 $(x, y)$的某个 $U \times V$不包含 $R$。因此 $q(U) \times q(V)$不包含 $G/H$的对角线，即 $q(U)$与 $q(V)$不相交。
:::

::: solution exr:spq-two-origins
1. 由@prop:spq-two-origins、$q(\mathbb{R} \times \{ 1 \})$和$q(\mathbb{R} \times \{ 2 \})$是$\mathbb{R}$的开副本，覆盖$L$。两个副本中具有有理端点的区间的像构成可数基，因为$q$是开集。
2. 每个$0_1$的邻域都与每个$0_2$的邻域相交，由@prop:spq-two-origins可知。
3. 两个映射都是$q$与两个副本的连续嵌入复合而成。如果两个连续映射$f$和$g$映入豪斯多夫空间并在某点$x$处不同，那么关于$f(x)$和$g(x)$的不相交开集可给出关于$x$的一个开集，在此开集上$f \ne g$成立。因此，它们相等的点集是闭集；若该集合稠密，则它们处处相等。
:::

::: solution exr:spq-tychonoff
1. 这是@exr:spq-box-fails的第一部分，坐标由$S$索引。
2. 这些映射$f_k(x) = x^k$都是连续的，并且逐点收敛到一个映射：该映射在$[0, 1)$上取值$0$，在$1$处取值为$1$，并且不连续。
3. 盒子$\prod_n [0, 1/n)$在盒拓扑中不是开集，因为$f_k(k) = 1/k$，所以它不包含任何$f_k$；与@exr:spq-box-fails中一样，唯一的候选极限是$0$。因此盒拓扑不能描述逐点收敛，而第1部分表明积拓扑可以做到。这就是为什么逐点收敛也称为积拓扑中的收敛。
:::
