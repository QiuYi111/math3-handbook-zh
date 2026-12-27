---
title: 答案与解法
---

## 自我检测

::: answer chk:tmap-continuity
1. 只有常值函数。如果$f(a) \ne f(b)$，存在关于$f(b)$的一个开区间，该区间避开$f(a)$，其原像为$\{ b \}$，这不是一个开集。
2. 余有限拓扑的闭集是有限集和$\mathbb{R}$。一个单射映射对每个有限集都有有限原像，且$\mathbb{R}$的原像是$\mathbb{R}$。因此它满足@thm:tmap-equivalent-forms中的（2），是连续的。
3. 若 $f$ 在 $x$ 处连续，且 $V$ 是 $f(x)$ 的邻域，那么 $f^{-1}(V)$ 包含 $x$ 的一个邻域 $U$，所以它也是邻域。反过来，取 $U = f^{-1}(V)$；于是 $f(U) \subseteq V$。
:::

::: answer chk:tmap-building
1. 集合$(-\infty, 0]$和$[0, \infty)$是闭集，映射$x$和$x^2$在这些集合上连续，且在$0$处一致。应用@thm:tmap-pasting。
2. $(a, \infty)$集合在通常拓扑下是开集，因此恒等映射是连续的。$x \mapsto -x$在$(0, \infty)$下的原像为$(-\infty, 0)$，它在$R$中不是开集。
3. 取$A = [0, 1)$和$B = \mathbb{R} \setminus A$，在$0$上定义映射，在$A$上定义映射，在$1$上定义映射，在$B$上定义映射。这两个集合既不是开集也不是闭集，拼接后的映射在$0$和$1$处发生跳跃。
:::

::: answer chk:tmap-homeomorphisms
1. 映射$t \mapsto t/(1 - t)$，其反映射$s \mapsto s/(1 + s)$。
2. 不对。这个映射是连续双射，但它的反函数不连续：$\{ 0 \}$在离散拓扑下是开集，在通常拓扑下不是开集。
3. 由于$f$是连续的，故由@exr:tmap-closure-image得$f(\overline{A}) \subseteq \overline{f(A)}$。将此结果应用于$f^{-1}$和$f(A)$，得到$f^{-1}(\overline{f(A)}) \subseteq \overline{A}$，因此$\overline{f(A)} \subseteq f(\overline{A})$。
:::

::: answer chk:tmap-open-closed
1. 指数映射是从$\mathbb{R}$到开集$(0, \infty)$的同胚，因此它把开集映为$(0, \infty)$中的开集，而这些开集在$\mathbb{R}$中也是开集。闭集$\mathbb{R}$的像是$(0, \infty)$，它并非闭集。
2. 每个离散空间的子集都是开集也是闭集。
3. 如果$f$和$g$是开集，且$U$是开集，则$f(U)$是开集，$g(f(U))$也是开集。
:::

::: answer chk:tmap-initial-final
1. 集合$f^{-1}(V)$，其中$V$是$\mathbb{R}$中的开集。它们已经构成一个拓扑，因为原像保持并集和交集。
2. $\{ 0 \}$、$\{ 1 \}$的原像分别是$(-\infty, 0)$和$[0, \infty)$；只有第一个是开集。因此开集就是$\varnothing$、$\{ 0 \}$和$\{ 0, 1 \}$，这是西尔皮尼空间的一个副本。
3. 空族的初始拓扑是密着拓扑（又称平凡拓扑），因为空子基生成$\{ \varnothing, X \}$。空族的最终拓扑是离散拓扑，因为每个集合都满足空条件。
:::

::: answer chk:tmap-sequences
1. 一个序列收敛于$x$，当且仅当从某一点开始它等于$x$，因为$\{ x \}$是$x$的一个邻域。这样的序列趋于一个从某一点开始等于$f(x)$的序列，该序列在每个空间中收敛于$f(x)$。
2. 由@prop:tsp-cocountable-sequences可知，$\mathbb{R}_c$的收敛序列从某一点起等于其极限，第一部分成立。
:::

## 练习题

::: solution exr:tmap-finite-maps
1. $f^{-1}(\{ a \}) = \{ b \}$不是开集，所以$f$不连续。对于$g$，$\{ a \}$和$\{ a, b \}$的原像分别是$\{ a, b \}$和$X$，因此$g$连续。对于$h$，两个原像都是$\{ a \}$，所以$h$连续。
2. 同胚把最小的非空开集$\{ a \}$映到自身，也把含两个点的开集$\{ a, b \}$映到自身。所以它固定$a$，再固定$b$，再固定$c$。
:::

::: solution exr:tmap-intervals
1. 这个映射是双射，它及其反函数$s \mapsto (s - a)/(b - a)$都是多项式，因此它们是连续的。
2. 反函数是$s \mapsto s/(1 + s)$，且两个映射都是分母不为零的多项式商。
:::

::: solution exr:tmap-identity
从$(\mathbb{R}, \mathcal{T})$到$(\mathbb{R}, \mathcal{T}')$的恒等映射是连续的，当且仅当$\mathcal{T}' \subseteq \mathcal{T}$。有限补拓扑是另外三种拓扑的子拓扑，而每种拓扑都包含于离散拓扑中。通常拓扑与可数补拓扑互不包含。集合$(0, 1)$在第一种拓扑中是开集，在第二种拓扑中不是；无理数集在第二种拓扑中是开集，在第一种拓扑中不是。除了四种拓扑到自身的四个恒等映射外，连续映射还有从可数补拓扑、通常拓扑和离散拓扑到有限补拓扑的映射，以及从离散拓扑到可数补拓扑和通常拓扑的映射。
:::

::: solution exr:tmap-sierpinski
$S$的开集是$\varnothing$、$\{ 1 \}$和$S$，它们的原像分别是$\varnothing$、$f^{-1}(1)$和$X$。所以$f$连续，当且仅当$f^{-1}(1)$是开集。映射$X \to S$由它取值为$1$的点集唯一确定，所以映射$U \mapsto \chi_U$是从开集到连续映射的双射。
:::

::: solution exr:tmap-pasting-proof
1. 对于$F$在$Y$中，$h^{-1}(F) = \bigcup_{j=1}^{k} f_j^{-1}(F)$，其中$f_j$是定义在$A_j$上的映射。如同@thm:tmap-pasting的证明一样，每一个$f_j^{-1}(F)$都在$X$中是闭集，且有限个闭集的并仍是闭集。
2. 对于$Y$中的开集$V$，$h^{-1}(V) = \bigcup_i f_i^{-1}(V)$。集合$f_i^{-1}(V)$在$U_i$中是开集，所以它是$X$的某个开集$O$与$O \cap U_i$的交，从而在$X$中是开集。任意多个开集的并仍是开集。
:::

::: solution exr:tmap-graph-closed
1. 设$(x, y)$不在图上，因此$y \ne f(x)$。选取不相交的开集$V \ni y$和$W \ni f(x)$。则$f^{-1}(W) \times V$是开集，满足$(x, y)$，且避开图：若$(x', f(x'))$在其内，则$f(x')$将在$W \cap V$中。所以图的补集是开集。
2. 图的集合是$\{ (0, 0), (1, 1) \}$。每个包含$(1, 0)$的基本开集$U \times V$都满足$1 \in U$和$0 \in V$，所以$V = S$，且它包含$(1, 1)$。因此图的补集不是开集。
:::

::: solution exr:tmap-closure-image
设$f$连续且$x \in \overline{A}$。每一个开集$V \ni f(x)$都有一个开的原像，满足$x$，因此它与$A$相交，且$V$与$f(A)$相交。所以$f(x) \in \overline{f(A)}$。接下来，设第二种形式成立，且设$A = f^{-1}(B)$。则$f(\overline{A}) \subseteq \overline{f(A)} \subseteq \overline{B}$，所以$\overline{A} \subseteq f^{-1}(\overline{B})$。最后，设第三种形式成立，且设$B$为闭集。则$\overline{f^{-1}(B)} \subseteq f^{-1}(B)$，所以$f^{-1}(B)$是闭集，且$f$由@thm:tmap-equivalent-forms连续。
:::

::: solution exr:tmap-open-closed-examples
1. 不是开集，因为$\mathbb{R}$的像为$[0, \infty)$。是闭集：设$F$为闭集，$x_n^2 \to y$，且$x_n \in F$。序列$(x_n)$有界，所以它的一个子列收敛于某点$x$，该点属于$F$，于是$y = x^2 \in f(F)$。
2. 开集：因为长度小于 $2\pi$ 的开区间映射到一个开弧，而每个开集都是这样区间的并集。不闭：集合 $\{ 2\pi n + 1/n : n \ge 1 \}$ 是闭集，因为它没有极限点，而它的像有极限点 $(1, 0)$，该点不在集合中。
3. 它是开集，因为 $(a, b) \times (c, d)$ 满射到 $(a + c, b + d)$ 上。它不是闭集：$\{ (x, 1/x - x) : x > 0 \}$ 是闭集，它是定义在 $(0, \infty)$ 上的连续映射的图像，当 $x \to 0$ 时其值趋于 $\infty$，而它的像是 $(0, \infty)$。
:::

::: solution exr:tmap-subbasis-order
1. 我们有$\{ \max(f, g) > a \} = \{ f > a \} \cup \{ g > a \}$和$\{ \max(f, g) < b \} = \{ f < b \} \cap \{ g < b \}$，两者都是开集。（对于最小值，把并集和交集互换即可。）
2. 若$s = \sup_i f_i$，则$\{ s > a \} = \bigcup_i \{ f_i > a \}$，且这是开集。映射$f_n(x) = \min(1, \max(0, nx))$连续，它们的最小上界在$x \le 0$处取$0$，在$x > 0$处取$1$，而此函数不连续。
:::

::: solution exr:tmap-lean
Mathlib 证明了闭集形式为 `continuous_iff_isClosed`，给出闭集的原像为 `IsClosed.preimage`，并给出复合形式为 `Continuous.comp`：

```lean
example {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] (f : X → Y) :
    Continuous f ↔ ∀ s : Set Y, IsClosed s → IsClosed (f ⁻¹' s) :=
  continuous_iff_isClosed

example {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] {f : X → Y}
    (hf : Continuous f) {s : Set Y} (hs : IsClosed s) : IsClosed (f ⁻¹' s) :=
  hs.preimage hf

example {X Y Z : Type*} [TopologicalSpace X] [TopologicalSpace Y] [TopologicalSpace Z]
    {f : X → Y} {g : Y → Z} (hf : Continuous f) (hg : Continuous g) : Continuous (g ∘ f) :=
  hg.comp hf
```
:::

::: solution exr:tmap-initial-proof
1. 若$g$连续，则复合函数$f_i \circ g$也连续。反之，集合$f_i^{-1}(V)$构成$X$的一个子基，且$g^{-1}(f_i^{-1}(V)) = (f_i \circ g)^{-1}(V)$是开集。由@prop:tmap-subbasis-test可知，$g$连续。
2. 设$\mathcal{T}$为初始拓扑。恒等映射$(X, \mathcal{T}') \to (X, \mathcal{T}')$是连续的，因此每个$f_i$在$\mathcal{T}'$上连续，且$\mathcal{T} \subseteq \mathcal{T}'$。恒等映射$g \colon (X, \mathcal{T}) \to (X, \mathcal{T}')$具有$f_i \circ g = f_i$，其在$\mathcal{T}$上连续，所以$g$是连续的，且$\mathcal{T}' \subseteq \mathcal{T}$。
:::

::: solution exr:tmap-cofinite
1. 若$f$连续，则每个纤维$f^{-1}(y)$是闭集，所以它要么有限，要么等于$\mathbb{R}$，在第二种情形下$f$为常值。反之，常值映射连续；若每个纤维都有限，则有限集的原像是有限多个有限集的并。非常值多项式在每个纤维中至多有其次数个根。
2. 设$f(a) \ne f(b)$，取不相交的开区间$V \ni f(a)$和$W \ni f(b)$。则$f^{-1}(V)$和$f^{-1}(W)$在$\mathbb{R}_f$中是开且非空的，因此它们的补集是有限的，并且它们有交集。交集中的一点其像在$V \cap W = \varnothing$中，这是不可能的。
:::

::: solution exr:tmap-interval-not-homeomorphic
1. 设$h \colon [0, 1) \to (0, 1)$是同胚。它限制为从$(0, 1)$到$(0, 1) \setminus \{ h(0) \}$的同胚。第一个集合连通，第二个不是区间，因此不连通。
2. 移除$[0, 1]$的任一端点都会留下一个区间，因此$[0, 1]$中存在两个点，其移除后仍保持连通性。在$[0, 1)$中，只有$0$具有这一性质。同胚保持这类点的数量。
3. 从$\mathbb{R}$中去掉一个点后，剩下的集合是不连通的。从$\mathbb{R}^2$中去掉一个点后，任意两点之间仍可通过两条线段相连，因此该集合是连通的（@thm:mcon-path-connected）。
:::

::: solution exr:tmap-embedding-criterion
1. 若 $f$ 是开集，且 $U$ 在 $X$ 中是开集，那么 $f(U)$ 在 $Y$ 中是开集，所以 $f(U) = f(U) \cap f(X)$ 在 $f(X)$ 中是开集。因此双射 $X \to f(X)$ 是开映射，再由 @prop:tmap-open-bijection 知它是同胚。闭集的情形相同。
2. $X \to f(X)$的逆映射是$r$在$f(X)$上的限制，它是连续的。$\mathbb{R}$作为$\mathbb{R}^2$的轴嵌入，即$r(x, y) = x$，不是开映射，因为轴不是开集。
:::

::: solution exr:tmap-frechet
1. 集合$X$是闭集；$\varnothing$也是闭集，因为它不含任何序列。闭集的交是闭集。设$A$和$B$为闭集，并设$A \cup B$中的序列收敛于$x$。不妨设有无穷多个项属于$A$，它们构成一个子列，极限为$x$，所以$x \in A$。因此有限个闭集的并是闭集，它们的补集构成一个拓扑。
2. 设$F$是目标空间中的闭集，$f^{-1}(F)$中的一个序列以$x$为极限。这些项的像是序列，其各项位于$F$中，以$f(x)$为极限，所以$f(x) \in F$。因此$f^{-1}(F)$是闭集。
3. 一个收敛序列从某一点开始等于其极限，因此每个集合都包含其收敛序列的极限，且每个集合都是闭集。所以第一部分的拓扑是离散的，它与给出极限的可数补拓扑不同。
:::
