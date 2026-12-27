---
title: 答案与解法
---

## 自我检测

::: answer chk:mint-opening
1. 这些曲线是闭合的，因此如果仅有交叉点，则交叉次数为偶数。要么有人计数错误，要么有一个交点是曲线相切的点，或者三角形的一个顶点从一侧接触圆。
2. 三角形$T_i$和点$\mathbf{o}$位于平面上，边界之和为$P$。在环面中，最后一个三角形无法闭合：沿纬线走一圈后，点$\mathbf{o}$会移动到另一个提升位置。
3. 每穿过一条$x$增大的方向，就多绕一圈，所以它绕了三圈。这个数模$2$得$1$，所以它无法从经线上移开。
:::

::: answer chk:mint-number
1. $3 \cdot 2 - 5 \cdot 1 = 1$，所以这个数是$1$，且直环相交一次。
2. 集合$Z$是闭集，且$f$只在$\mathbf{u} = \mathbf{p}$处与它相交，那里切线方向不同。所以$I_2(f, Z) = 1$，由@thm:mint-boundary可知，$f$不能延拓到圆盘上。流形$S^1 \times \mathbb{R}$不紧致，但这无关紧要。
3. $L$的边界从$\partial H$中读出。如果$\partial H$仅在$g_0$和$g_1$附近，计数会得到其他地图上的点的数量，而该命题是关于$g_0$和$g_1$的。
:::

::: answer chk:mint-degree
1. 在赤道上取$y$，并有$\varphi = 0$。在其两个前像附近，$f$是光滑的，且导数可逆。因此$\deg_2 f \equiv 2 \equiv 0$。该映射在两极处不光滑，但我们可以计入$f$本身，因为它在前像附近是光滑的。
2. 不是。可缩空间是道路连通的：收缩把每个点都移到一个点。
3. $M \cdot \{p\} = 1$仍然成立。但$\{p\} \times N$只是一个点，没有正维数。$M \times \{q\} = M$的包含映射是球面的恒等映射，它不同伦于常值映射。
:::

::: answer chk:mint-self
1. 不是。有一个曲线在圆盘内和稍外的部分，紧贴着圆但不与它相交，例如稍大一点的圆。所以$C \cdot C = 0$，而$C$是双侧的。
2. 不是。如果它们横截，由@prop:mint-bezout可知公共点个数是奇数，因为$3 \cdot 3 = 9$。
3. 取$t \mapsto [t, 1]$，其中$0 \leq t \leq 4\pi$。它绕两圈后闭合，且不与核心相交，因为$v = 1 \neq 0$。沿曲线的$\partial/\partial v$绕两圈后符号不变，所以该曲线是双侧的。如果它在$E_1$中围住一个圆盘，它就同伦于常值回路。但它到核心的投影是$z \mapsto z^2$，它在$\pi_1(S^1) = \mathbb{Z}$中的类是$2$。所以它不同伦于常值映射。
:::

::: answer chk:mint-separation
1. 映射$z \mapsto z^2$模$2$的度是$0$，所以$W_2 = 0$在$\mathbf{0}$处成立。但$\mathbf{0}$位于有界分支中。所以$W_2 = 0$并不说明一个点在外部。
2. 不是。由@prop:mint-sphere，环回路与环面的交点数是$0$。
3. “至少两个”的步骤。存在一个穿过$L$一次的环路，但$\mathbb{R}P^2$不是单连通的，因此该环路不一定同伦于常值映射。“至多两个”的步骤成立。
:::

::: answer chk:mint-borsuk-ulam
1. 第一个不存在，由@thm:mint-odd-map可知。第二个存在：赤道的包含。
2. 我们假设地球表面在拓扑意义上是一个球面，并考虑其对径点映射，且温度和气压是位置的连续函数。那么该结论就是@cor:mint-common-zero的第3部分在情形$n = 2$下的应用。
3. 若$\varphi$在零点处的导数为$0$，$\varphi$在该点未必改变符号。例如，$\varphi$可以从$1$下降，碰到$0$，再上升，然后穿过$0$到达$-1$。这样就得到两个零点。
:::

::: answer chk:mint-computing
1. 网格不闭合，因此@prop:mint-mesh不适用。不过，射线射出的方向接近$(1, 0, 0)$。它没有穿过敞开的顶面，所以答案与闭合立方体相同。如果敞开的面是$x$增大的那一侧的侧面，那么从每个内部点射出的射线都会穿过这个面，此时“外部”这个答案就是错的。
2. 没有。每条边属于原先两倍数量的三角形，因此该列表构成一个闭合网格。每条射线与偶数个三角形相交。
3. $\mathbf{n} = (0 \cdot 1 - 0 \cdot 0, \ 0 \cdot 2 - 1 \cdot 1, \ 0) = (0, -1, 0)$，所以符号与$-\varepsilon$相同，即$-1$。
:::

## 练习题

::: solution exr:mint-great-circles
1. 圆所在的平面$E_1 \neq E_2$相交于一条过$\mathbf{0}$的直线，这条直线与$S^2$相交于两个对径点$\pm\mathbf{u}$。$C_i$在$\mathbf{u}$处的切线是$E_i \cap \mathbf{u}^\perp$。这两条直线不同，因为$E_i$由$\mathbf{u}$和这条直线张成。因此，两圆横截，且$C_1 \cdot C_2 = 0$。一个大圆可以通过旋转与另一个大圆同伦，所以$C_1 \cdot C_1 = C_1 \cdot C_2 = 0$也成立。
2. 点$\mathbf{u}$和点$-\mathbf{u}$是$\mathbb{R}P^2$中的同一个点。因此两条直线相交一次，数目为$1$。@prop:mint-sphere只谈$S^2$。在$\mathbb{R}P^2$中，它的证明不成立，因为$\mathbb{R}P^2$去掉一个点后是莫比乌斯带，不可缩。
:::

::: solution exr:mint-circle-plane
设$E$为平面，$F$为圆所在的平面。若$F = E$，则圆上各点都是公共点。若$F$与$E$平行且不重合，则没有公共点。否则，$F \cap E$是$F$内的一条直线，圆与它相交于$0$、$1$或$2$个点。圆在一个公共点处与$E$横截，当且仅当圆在该点处的切线不在$E$内。这条切线在$F$内，所以这等于说它不重合于直线$F \cap E$。因此，圆与平面横截，当且仅当它们有$0$或$2$个公共点。这与例子一致：横截时相交点数为偶数。只有一个公共点时，圆与平面相切，稍作移动就得到$0$或$2$个点。
:::

::: solution exr:mint-torus-self
1. @prop:mint-torus-loops的公式给出$2 \cdot 1 - 1 \cdot 2 = 0$。设$f(t) = t(2, 1)$，并将它平移$(0, \frac14)$。若两条曲线有公共点，就得到$r(2, 1) + (0, \frac14) \in \mathbb{Z}^2$，其中$r$是某个实数。那么$2r = k$是整数，$r + \frac14 = \frac{2k + 1}{4}$也是整数。但$2k + 1$是奇数。因此，平移后的曲线不与$f$相交。
2. 由同一公式可知，该数模$2$等于$2d - c$。因此，它恰好是$1$当且仅当$c$为奇数。
3. 属于类$(a, b)$的闭路与$(1, 0)$的数为$-b \equiv b$，与$(0, 1)$的数为$a$。如果这两个数都模$2$等于$0$，那么$a$和$b$都是偶数。此时，对任意$c$和$d$，$ad - bc$都是偶数。因此，满足$a$和$b$均为偶数的闭路正好就是这些闭路。
:::

::: solution exr:mint-two-colours
*规则.* 若$W_2(f, \mathbf{y}) = 1$，就把点$\mathbf{y}$染成红色；若为$0$，就染成蓝色。由@prop:mint-winding可知，每个区域上的颜色不变。

*证明.* 设$\mathbf{p}$为弧上一点，且不是交叉点。在$\mathbf{p}$附近，$f$的像是那一小段光滑弧$\alpha$。这是因为$f$在$\mathbf{p}$处只有一个原像$x_0$，并且$f' \neq \mathbf{0}$，而圆周其余部分的像是紧集，不包含$\mathbf{p}$。取以$\mathbf{p}$为中心的小圆盘$D$，使$\alpha$把它分成两部分。在其中一部分取一点$\mathbf{y}$，使得从$\mathbf{y}$到$\mathbf{p}$的线段在$\mathbf{p}$处穿过$\alpha$，且不沿切线方向。对所有接近$\mathbf{p} - \mathbf{y}$方向的$\mathbf{v}$，从$\mathbf{y}$出发的射线与$\alpha \cap D$恰好横截相交一次。由@prop:mint-winding的第2部分，可以选取$\mathbf{v}$，使得射线$R$与$f$横截。设$\mathbf{y}'$为$R \cap D$上位于$\alpha$另一侧的一点。从$\mathbf{y}'$出发、方向为$\mathbf{v}$的射线$R'$是$R$的一部分，因此与$f$横截，而且交叉数恰好少一次。所以$W_2(f, \mathbf{y}') \neq W_2(f, \mathbf{y})$。$\mathbf{y}$和$\mathbf{y}'$这两个区域，就是弧在$\mathbf{p}$处两侧的两个区域。
:::

::: solution exr:mint-lean-parity
1. 在假设下，顶点的度为$1$当且仅当它的度为奇数，而 Mathlib 已知奇数度的顶点个数是偶数。这是@prop:pou-one-manifolds的离散形式：度数为$1$和$2$的图由路径和圈组成。
2. 没有左端点是右端点：若$a_i = b_j$，则该点同时属于两个区间，所以$i = j$，与$a_i < b_i$矛盾。同样，各$a_i$互不相同，各$b_i$也互不相同。因此共有$n + n$个端点。

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Combinatorics.SimpleGraph.DegreeSum
import Mathlib.Order.Interval.Set.Basic

example {V : Type*} [Fintype V] (G : SimpleGraph V) [DecidableRel G.Adj]
    (h : ∀ v, G.degree v = 1 ∨ G.degree v = 2) :
    Even (Finset.univ.filter fun v => G.degree v = 1).card := by
  classical
  have key : (Finset.univ.filter fun v => G.degree v = 1)
      = Finset.univ.filter fun v => Odd (G.degree v) := by
    ext v
    rcases h v with hv | hv <;> simp [hv]
  rw [key]
  exact G.even_card_odd_degree_vertices

example {n : ℕ} (a b : Fin n → ℝ) (hab : ∀ i, a i < b i)
    (hd : Pairwise fun i j => Disjoint (Set.Icc (a i) (b i)) (Set.Icc (a j) (b j))) :
    Even (Finset.univ.image a ∪ Finset.univ.image b).card := by
  have ha i : a i ∈ Set.Icc (a i) (b i) := ⟨le_refl _, (hab i).le⟩
  have hb i : b i ∈ Set.Icc (a i) (b i) := ⟨(hab i).le, le_refl _⟩
  have eq_of {i j : Fin n} {x : ℝ} (hi : x ∈ Set.Icc (a i) (b i))
      (hj : x ∈ Set.Icc (a j) (b j)) : i = j := by
    by_contra hne
    exact Set.disjoint_left.mp (hd hne) hi hj
  have inja : Function.Injective a := fun i j h => eq_of (ha i) (h ▸ ha j)
  have injb : Function.Injective b := fun i j h => eq_of (hb i) (h ▸ hb j)
  have hdis : Disjoint (Finset.univ.image a) (Finset.univ.image b) := by
    rw [Finset.disjoint_left]
    intro x hxa hxb
    obtain ⟨i, -, rfl⟩ := Finset.mem_image.mp hxa
    obtain ⟨j, -, hj⟩ := Finset.mem_image.mp hxb
    have hij : j = i := eq_of (hb j) (hj ▸ ha i)
    subst hij
    exact absurd hj (hab j).ne'
  rw [Finset.card_union_of_disjoint hdis, Finset.card_image_of_injective _ inja,
    Finset.card_image_of_injective _ injb]
  exact ⟨_, rfl⟩
```
:::

::: solution exr:mint-homotopy-point
1. 根据 @lem:pou-stack，对于 $g_0$ 以及对于 $g_1$，存在 $y$ 的一个开邻域 $V$，使得每个 $z \in V$ 都是这两个映射的正则值，与 $\# g_i^{-1}(z) = \# g_i^{-1}(y)$。根据 @cor:trnv-smooth-homotopy，存在从 $g_0$ 到 $g_1$ 的光滑同伦 $G \colon X \times [0, 1] \to N$。根据 Sard 定理，存在一个 $z \in V$，它是 $G$ 的正则值。它也是 $\partial G$ 的正则值，它由 $g_0$ 和 $g_1$ 组成。根据 @thm:trnv-preimage-boundary，$G^{-1}(z)$ 是一个维数为 $1$ 的紧流形，其边界点为 $g_0^{-1}(z)$ 和 $g_1^{-1}(z)$ 的点。因此 $\# g_0^{-1}(y) + \# g_1^{-1}(y) = \# g_0^{-1}(z) + \# g_1^{-1}(z)$ 是偶数。
2. 设$G(\theta, t) = (4t - 2)\sin\theta$。则$g_0 = -2\sin\theta$和$g_1 = 2\sin\theta$有单零点$0$和$\pi$。但$G^{-1}(0)$是圆周$t = \frac12$与两条线段$\theta = 0$和$\theta = \pi$的并。在$(0, \frac12)$附近，它是十字形，不是流形：去掉中心后，中心的小连通邻域有四个连通分支，而不是两个。
:::

::: solution exr:mint-core-complement
1. 在$E_1$中有关系$[t, v] = [t + 2\pi, -v]$。因此，每个不在核心上的点都可以写成$[t, v]$的形式，其中$v > 0$；若$v < 0$，就改用另一个名称。集合$\mathbb{R} \times (0, \infty)$连通，它在连续映射$(t, v) \mapsto [t, v]$下的像是整个补集。
2. 由@prop:mint-one-sided，$C$有开邻域$U$，微分同胚于$E_1$，其中$C$是核心。所以由第1部分，$U \setminus C$连通。设$D$是$N \setminus C$的一个连通分支。$D$的闭包与$C$相交，否则$D$在$N$中既开又闭。所以$D$与开集$U$相交，从而$U \setminus C$。由于$U \setminus C$连通，故$U \setminus C \subset D$。这对每个连通分支都成立，且不同分支不相交。所以只有一个连通分支。
:::

::: solution exr:mint-mobius-sphere
1. 设$\gamma$是$C$的参数化，周期为$2\pi$，并在$S^3$上取一个度量。沿$C$有三个丛：切丛$TC$，$C$在$S$中的法丛$\nu$，以及$S$在$S^3$中的法丛的限制$\lambda$。它们的和是$TS^3$的限制。取$S^3$的一个定向。设$\mathbf{n}(t)$和$\mathbf{m}(t)$分别是$\nu$和$\lambda$沿$\gamma(t)$的连续单位向量。基$\gamma'(t), \mathbf{n}(t), \mathbf{m}(t)$保持其定向。转一圈后，$\gamma'$回到自身，而$\mathbf{n}$变为$-\mathbf{n}$，因为$C$是单侧的。所以$\mathbf{m}(t + 2\pi) = -\mathbf{m}(t)$。

由@lem:trnv-compact-tube可知，存在$c > 0$以及一个微分同胚$e$，将$S$的法向量中长度小于$c$的部分映射到$S$的一个邻域上。该闭合曲线
$$ \beta(t) = e \left( \tfrac{c}{2} \cos (t/2) \, \mathbf{m}(t) \right) $$
这是良定义的，因为绕一圈后两个因子都变号。它只在$\cos(t/2) = 0$时与$S$相交，所以每个周期相交一次，在$t = \pi$处。在那里它与$S$横截，因为$\cos (t/2)$的导数是$-\frac12$。所以$I_2(\beta, S) = 1$。这与@prop:mint-sphere矛盾。

2. 设
$$ F(t, \varphi) = \left( e^{it}, \ \cos\varphi \, \mathbf{e}_3 + \sin\varphi \, (\cos (t/2)\,\mathbf{e}_1 + \sin (t/2)\,\mathbf{e}_2) \right) \in S^1 \times S^2 . $$
那么$F(t, \varphi + 2\pi) = F(t, \varphi)$，且$F(t + 2\pi, -\varphi) = F(t, \varphi)$。设$F(t, \varphi) = F(t', \varphi')$。则$t' = t + 2\pi k$，而第二分量给出$\cos\varphi' = \cos\varphi$和$(-1)^k \sin\varphi' = \sin\varphi$。所以$(t', \varphi')$由$(t, \varphi)$经过这两步得到。令$x = \varphi/2\pi$，$y = t/2\pi$，这两步就是@ex:covr-klein的映射$a$和$b$。所以$F$给出克莱因瓶的一个单射。它是浸入：对$\varphi$的导数是切于$S^2$的单位向量，对$t$的导数在$S^1$方向上有分量。克莱因瓶是紧的，所以$F$是嵌入。这与@thm:mint-separation不矛盾，因为$S^1 \times S^2$不是单连通的。
:::

::: solution exr:mint-loops
1. 由@prop:mint-symmetry可知，可以交换$f$与$g$。于是假设$f$同伦于一个常值映射。经由同伦，设$g$是光滑的。$g$的像在$N$中测度为零。因此$f$也同伦于一个常值映射，其值$q$不在$g(S^1)$中：沿一个小连通邻域内的路径移动这个常值。于是$f$与$g$的像互不相交，$f \times g$不与对角线相交，且$I_2(f, g) = 0$。
2. 设$q(z) = z^2$，并假设$f$同伦于$h \circ q$。设$\Phi \colon S^1 \times S^1 \to N \times N$是光滑的，与$\Delta$横截相交，且同伦于$h \times g$。映射$Q(z, w) = (z^2, w)$是$S^1 \times S^1$上的局部微分同胚，其中每个点有两个原像。因此$\Phi \circ Q$与$\Delta$横截相交，并且在$\Delta$处有$2 \cdot \# \Phi^{-1}(\Delta)$个点。它同伦于$(h \times g) \circ Q = (h \circ q) \times g$，因而也同伦于$f \times g$。于是$I_2(f, g) = 0$，与假设矛盾。
:::

::: solution exr:mint-no-antipode
假设对某个$t \in [0, 1]$有$(1 - t)f(\mathbf{x}) + t\mathbf{x} = \mathbf{0}$成立。则$(1 - t)f(\mathbf{x}) = -t\mathbf{x}$，比较长度可得$1 - t = t$。所以$f(\mathbf{x}) = -\mathbf{x}$，这是被排除的。因此
$$ H(\mathbf{x}, t) = \frac{(1 - t)f(\mathbf{x}) + t\mathbf{x}}{|(1 - t)f(\mathbf{x}) + t\mathbf{x}|} $$
是从$f$到恒等映射的同伦，且$\deg_2 f = \deg_2 \operatorname{id} = 1$。

逆命题不成立。对$n = 1$，映射$f(z) = z^3$的度为$1$，且$f(i) = -i$。
:::

::: solution exr:mint-antipodal
对径映射$\alpha$是微分同胚。因此每个点都是正则值，且恰有一个原像，所以$\deg_2 \alpha = 1$。由@lem:mint-constant知，常值映射的度为$0$，所以$\alpha$不同伦于常值映射。

设$\deg_2 f = 0$。若对所有$\mathbf{x}$都有$f(\mathbf{x}) \neq -\mathbf{x}$，则由@exr:mint-no-antipode得$\deg_2 f = 1$，矛盾。若对所有$\mathbf{x}$都有$f(\mathbf{x}) \neq \mathbf{x}$，则对每个$\mathbf{x}$都有$\alpha \circ f$的$\alpha(f(\mathbf{x})) \neq -\mathbf{x}$成立。因此$\alpha \circ f$同伦于恒等映射，而$f = \alpha \circ \alpha \circ f$同伦于$\alpha$。于是$\deg_2 f = 1$，再次矛盾。
:::

::: solution exr:mint-square-root
设$q(z) = z^m$。我们先证明$\deg_2 (q \circ s) = \deg_2 q \cdot \deg_2 s$。经由同伦，设$s$是光滑的，并设$y$是$q \circ s$的一个正则值。映射$q$是局部微分同胚，$q^{-1}(y)$由$m$个点$w_1, \dots, w_m$组成。由链式法则，每个$w_j$都是$s$的正则值。因此，$q \circ s$在$y$上方的点的个数为$\sum_j \# s^{-1}(w_j) \equiv m \deg_2 s$。

若$q \circ s = \operatorname{id}$，则$1 = \deg_2 \operatorname{id} \equiv m \deg_2 s$。对偶数的$m$，这是不可能的。对$m = 3$，我们只得到$\deg_2 s = 1$，这并不矛盾。模$2$的度无法排除单位圆上的立方根。整数度可以排除它，因为$1 = 3 \deg s$没有整数解。
:::

::: solution exr:mint-ray-torus
1. 程序`examples/G9/intersection`给出下列数值，其中随机点和坐标单位的选取为$2^{-16}$。

| 网格 | 三角形 | $\delta$ | 各网格在内部的点 | 与$T$距离在$\delta$以内 | 不同的答案 | 这些答案的最大距离 |
| --- | --- | --- | --- | --- | --- | --- |
| $12 \times 6$ | 144 | 0.3770 | 3113 | 5536 | 852 | 0.2134 |
| $24 \times 12$ | 576 | 0.0943 | 3743 | 1552 | 208 | 0.0556 |
| $48 \times 24$ | 2304 | 0.0236 | 3933 | 364 | 63 | 0.0125 |

所有不同的答案都对应靠近$T$的点。若网格的两个数都加倍，$\delta$就除以$4$，最大距离也缩小约相同的倍数。

2. 设$f(u, v) = ((2 + \cos v)\cos u, (2 + \cos v)\sin u, \sin v)$为按角给出的参数化，设$f_M$为在$(u, v)$平面中每个三角形上都仿射、且在顶点处与$f$一致的映射。矩形的边长为$h = 2\pi/n$和$l = 2\pi/k$。我们断言
$$ |f_M - f| \leq \delta = \tfrac18 (3h^2 + 2hl + l^2) . $$
二阶导数满足$|f_{uu}| \leq 3$、$|f_{uv}| \leq 1$和$|f_{vv}| \leq 1$。设$\mathbf{q} = \sum \lambda_i \mathbf{q}_i$是顶点为$\mathbf{q}_i$和$\lambda_i \geq 0$的三角形内一点，$\sum \lambda_i = 1$。设$\mathbf{q}_i - \mathbf{q} = (\xi_i, \eta_i)$。在$\mathbf{q}$处用泰勒公式可得$f(\mathbf{q}_i)$，误差至多为$\frac12 (3\xi_i^2 + 2|\xi_i\eta_i| + \eta_i^2)$。在按权重$\lambda_i$求和的式子中，线性项相互抵消。$\mathbf{q}_i$的第一坐标在距离$h$处有两种取值，所以对某个$\lambda$有$\sum \lambda_i \xi_i^2 = \lambda(1 - \lambda)h^2 \leq h^2/4$。同理$\sum \lambda_i\eta_i^2 \leq l^2/4$，而柯西-施瓦茨不等式给出$\sum \lambda_i|\xi_i\eta_i| \leq hl/4$。这就证明了结论。程序将角点舍入到$2^{-16}$的精度，使$\delta$的误差增加不到$2^{-16}$。

设$\mathbf{y}$到$T$的距离大于$\delta$。那么从$f(u, v)$到$f_M(u, v)$的任何线段都不包含$\mathbf{y}$。所以$f$和$f_M$在$\mathbb{R}^3 \setminus \{\mathbf{y}\}$中同伦，并且$W_2(f, \mathbf{y}) = W_2(f_M, \mathbf{y})$。由@prop:mint-mesh，第二个数是射线检验的答案。第一个数在$T$内部为$1$，在外部为$0$。因为外部是补集的无界分支。从满足$\sqrt{x^2 + y^2} = 2$的内部点出发，$z = 0$的竖直射线与$T$相交恰好一次，并且是横截的，而且内部是连通的。因此，在$\mathbf{y}$处两个答案一致。
:::

::: solution exr:mint-diagonal-euler
*作为零点个数的数*。$\Delta$在$M \times M$中的法丛同构于$TM$：从$T_pM \oplus T_pM$到$T_pM$的映射$(u, w) \mapsto w - u$的核为$T_{(p,p)}\Delta$。由@lem:mint-sections，对$M$上每个连续向量场$s$，$\Delta \cdot \Delta$都是数$I_2(s, B_0)$。

*一维情形*。$M$的每个连通分支都是一个圆，并且有一个无零点的向量场。所以$\Delta \cdot \Delta = 0$，且$\chi(M) = 0$。

*孤立零点*。设$\dim M = 2$，设$s$是只有有限个零点的连续向量场。在零点$p$附近的一张坐标图中，该向量场是闭盘$D$上的连续映射$s \colon D \to \mathbb{R}^2$，且唯一的零点为$p$。设$D' \subset D$是围绕$p$的一个更小的闭盘，设$m > 0$为$|s|$在$D'$内部以外的最小值。存在光滑映射$g \colon D \to \mathbb{R}^2$，满足$|g - s| < m$，并以$\mathbf{0}$为正则值：先逼近$s$，再减去一个小的正则值。设$\rho$是连续函数，在$D'$上取$1$，在$\partial D$附近取$0$。在$D$中用$s + \rho(g - s)$替换$s$。它在$D'$之外没有零点，因为那里$|g - s| < m \leq |s|$。在$D'$内，它为$g$，且只有非退化零点。由@prop:mint-winding的第3部分，这些零点的个数模2同余于$W_2(g|_{\partial D'}, \mathbf{0}) = W_2(s|_{\partial D'}, \mathbf{0})$。这是$s/|s|$在$\partial D'$上的度，也是在每个围绕$p$的小圆上的度。因此$\Delta \cdot \Delta$是$s$所有零点的这些度之和。

*向量场*。由@thm:pou-triangulation可知，$M$有光滑三角剖分，有$V$个顶点、$E$条边和$F$个三角形。设$\sigma = b_0^2 + b_1^2 + b_2^2$和$\dot b_i = b_i(b_i - \sigma)$。$\dot b_i$之和为$\sigma - \sigma = 0$，所以这是一个三角形上的向量场。在边$b_2 = 0$上有$\dot b_2 = 0$，所以该场与这条边相切，并且只依赖于$b_0$和$b_1$。因此，两个三角形上的场在公共边上一致，从而给出$M$上的连续向量场$s$。在零点处，所有不等于$0$的$b_i$都等于$\sigma$。所以零点是顶点、边的中点和三角形的中心。

*中心*。在$b_i = \frac13$处，$\dot b_i$的导数为$\delta b_i (b_i - \sigma) + b_i(\delta b_i - 2 \sum_j b_j \delta b_j) = \frac13 \delta b_i$，因为$\sum_j \delta b_j = 0$。该导数可逆，所以度为$1$。

*顶点*。在$b_0 = 1$附近，不计高阶项有$\dot b_1 = -b_1 + \dots$和$\dot b_2 = -b_2 + \dots$。在$M$中顶点$\mathbf{0}$附近的一张坐标图中，顶点处的每个三角形都是一张平面三角形在微分单射的映射下的像。因此在每个三角形中$s(\mathbf{x}) = -\mathbf{x} + o(|\mathbf{x}|)$。在小圆上，$s$绝不与$\mathbf{x}$的正倍数相等。所以$s/|s|$同伦于对径映射，度为$1$。

*中点*。设$b_2 = 0$和$b_0 = b_1 = \frac12$。当$d = b_0 - b_1$时，线性部分为$\dot d = \frac12 d$和$\dot b_2 = -\frac12 b_2$。取$M$的一张坐标图，使该边为$x$轴，中点为原点$\mathbf{0}$。在上半平面中，线性部分有特征向量$\mathbf{e}_1$，特征值为$\frac12$，还有开上半平面中的特征向量$\mathbf{u}$，特征值为$-\frac12$。因此这个线性映射$L$把开上半平面映到开下半平面。下半平面的每个方向恰好来自上半平面的一个方向。同理，下半平面映到上半平面。这两个线性映射在$x$轴上一致。所以在小圆上，$L$的方向除$x$轴上的值外，每个值恰好取一次，且在那里是正则的。度为$1$。在小圆上，高阶项不改变它，因为$|L(\mathbf{x})| \geq c|\mathbf{x}|$，其中某个$c > 0$。

所以$\Delta \cdot \Delta \equiv V + E + F \equiv V - E + F = \chi(M) \pmod 2$。该证明没有用到定向，并且适用于有多个连通分支的曲面。
:::

::: solution exr:mint-projective-boundary
设$n$是偶数，并假设$W$是一个$\partial W = \mathbb{R}P^n$的紧流形。它的维数是$n + 1$。设$D$是$W$的两个副本$W_1$和$W_2$之并，沿边界通过恒等映射粘合。

$D$是一个闭流形。设$\varphi$是$W$在边界点附近的一个坐标图，其值域位于半空间$x_1 \geq 0$中。在$W_1$上使用$\varphi$，然后在$W_2$上使用$\varphi$跟随$x_1 \mapsto -x_1$。这两个映射在边界上一致，并且它们共同构成一个到$\mathbb{R}^{n+1}$的某个开子集上的同胚。因此，$D$是一个紧致的无边界的拓扑流形。

*$D$的欧拉示性数。* 边界在$W$中有一个领口，即同胚于$\partial W \times [0, 1)$的一个开邻域。要得到它，利用单位分解在$W$上构造一个沿$\partial W$指向内部的向量场。从紧集$\partial W$的各点出发，沿其移动一小段时间。于是$W_1$、$W_2$和$W_1 \cap W_2 = \partial W$都是开集的形变收缩核，如@thm:exc-mayer-vietoris的第2部分所述。群$H_k(W; \mathbb{Z}/2)$是有限群，因为把$D$收缩到$W_1$是一个收缩映射，所以它们是有限群$H_k(D; \mathbb{Z}/2)$的直和项。Mayer-Vietoris 正合序列中各维数的交错和为$0$，因此
$$ \chi(D) = 2\chi(W) - \chi(\mathbb{R}P^n) . $$
现在$D$是一个奇数维$n + 1$的闭流形，由@prop:pdual-odd-euler得$\chi(D) = 0$。因此$\chi(\mathbb{R}P^n)$是偶数。但$\mathbb{R}P^n$在每个维度$0, \dots, n$（@prop:cell-rpn）上都有一个胞，所以对偶数$n$有$\chi(\mathbb{R}P^n) = 1$。这矛盾。

$n = 1$ 和 $n = 3$。$\mathbb{R}P^1$是一个圆，是$D^2$的边界。$\mathbb{R}P^3$也是一个边界。它与群$SO(3)$微分同胚，且是$S^2$的单位切向量集合：列向量为$\mathbf{a}, \mathbf{b}, \mathbf{c}$的旋转对应于点$\mathbf{a}$处的向量$\mathbf{b}$。因此，它是所有长度不超过$1$的$S^2$的切向量构成的紧致流形的边界。
:::

::: solution exr:mint-odd-polynomial
1. 设$q(x) = a_d x^d + \dots + a_0$，其中$d$为奇数且$a_d \neq 0$。令$p(x, z) = z^d q(x/z) = a_d x^d + a_{d-1}x^{d-1}z + \dots + a_0 z^d$，这是关于两个变量的次数为$d$的齐次多项式。假设$q$无实根。则$p$在$\mathbb{R}P^1$中无零点：当$z \neq 0$时，有$p(x, z) = z^d q(x/z) \neq 0$；当$x \neq 0$时，有$p(x, 0) = a_d x^d \neq 0$。因此只需检查@prop:mint-bezout的条件是否成立，因为无需检查公共零点。该命题指出，零点个数$0$与$d$模 2 同余，但$d$为奇数。

2. 设$p_i(x_1, \dots, x_n, z) = z^{d_i} q_i(x_1/z, \dots, x_n/z)$，其中$z = 0$时，这就是$q_i$的最高次齐次部分。由假设，这些部分除$\mathbf{0}$外没有公共零点，所以$p_1, \dots, p_n$在$\mathbb{R}P^n$中、在$z = 0$时没有公共零点。若$q_1, \dots, q_n$在$\mathbb{R}^n$中没有公共零点，则$p_1, \dots, p_n$在$\mathbb{R}P^n$中也没有公共零点。由@prop:mint-bezout可知$0 \equiv d_1 \cdots d_n$，但这个乘积是奇数。

3. 对于$n = 2$，取$q_1 = x$和$q_2 = x + 1$。次数是$1$，且它们没有公共零点。最高次齐次部分都是$x$，有公共零点$(0, 1)$。这两条直线平行，它们在无穷远处相交。
:::

::: solution exr:mint-lusternik
1. 我们证明$S^n$情形的结论，其中$n \geq 1$：若$S^n = F_1 \cup \dots \cup F_{n+1}$（各集合均为闭集），则某个$F_i$包含一对对跖点。若$F_i = \emptyset$，令$d_i = 1$；否则令$d_i(\mathbf{x})$为$\mathbf{x}$到$F_i$的距离。函数$d_i$连续，且$d_i(\mathbf{x}) = 0$当且仅当$\mathbf{x} \in F_i$，因为$F_i$是闭集。$n$个函数$d_i(\mathbf{x}) - d_i(-\mathbf{x})$（$i = 1, \dots, n$）都是奇函数。由@cor:mint-common-zero，存在$\mathbf{x}$，使得对所有$i \leq n$，$d_i(\mathbf{x}) = d_i(-\mathbf{x})$成立。若其中某个数为$0$，则$\mathbf{x}$和$-\mathbf{x}$都在$F_i$中。若这些数都不是$0$，则$\mathbf{x}$和$-\mathbf{x}$都不在$F_1 \cup \dots \cup F_n$中，所以二者都在$F_{n+1}$中。当$n = 2$时，这就是三个集合情形的结论。

2. 取一个中心为$\mathbf{0}$的正四面体，从$\mathbf{0}$把它的四个闭面投影到$S^2$上。投影是闭集，并覆盖$S^2$。每个面位于平面$\mathbf{a} \cdot \mathbf{x} = c$中，且$c > 0$，所以它的投影位于开半球$\mathbf{a} \cdot \mathbf{x} > 0$内，该开半球不含任何一对对跖点。
:::

::: solution exr:mint-necklace
*切开珠子。* 设项链有 $N$ 颗珠子。珠子 $k$ 是区间 $[k - 1, k]$，并且 $C_i \subset [0, N]$ 是颜色为 $i$ 的珠子的并，长度为 $a_i$，一个偶数。对于 $\mathbf{x} = (x_0, \dots, x_m) \in S^m$，将 $[0, N]$ 从左到右划分成长度分别为 $N x_0^2, \dots, N x_m^2$ 的区间 $I_0, \dots, I_m$。若 $x_j > 0$，则第一个小偷得到 $I_j$，若 $x_j < 0$，则第二个小偷得到。设
$$ f_i(\mathbf{x}) = \sum_{j = 0}^{m} \operatorname{sign}(x_j) \, |I_j \cap C_i| , \qquad i = 1, \dots, m , $$
其中$|\cdot|$表示长度，且$\operatorname{sign}(0) = 0$。$I_j$的端点连续地依赖于$\mathbf{x}$，所以$|I_j \cap C_i|$连续。若$x_j \to 0$，则它趋于$0$，所以$f_i$也连续。点$-\mathbf{x}$给出相同的区间，只是物主互换，所以$f_i$是奇函数。由@cor:mint-common-zero，存在$\mathbf{x}$使得$f_1 = \dots = f_m = 0$。于是两个小偷对每种颜色都得到长度$a_i/2$，且至多切$m$刀。

*在珠子之间切割。* 考虑所有最多进行$m$次切割的公平分割，其中一次切割是指所有权发生变化的点。选择一个内部珠子中切割次数最少的分割方案。假设这个最小切割数不是$0$，并设$t$是位于颜色为$i$的珠子内部的一次切割。第一个窃贼拥有该颜色的整数长度$a_i/2$。颜色为$i$的珠子中没有内部切割的部分给出一个整数。如果$t$是颜色为$i$的珠子中唯一的内部切割，那么该珠子将产生一个非整数长度。因此，存在另一个切割点$t'$，位于颜色为$i$的珠子内部，可能与前述珠子相同。

将$t$以速度$1$向右移动，同时沿使第一个小偷分得的颜色$i$长度保持不变的方向，将$t'$以速度$1$移动。只要两个切口都在各自珠子内部，其他颜色就不变。当其中一个切口到达珠子端点，或与另一个切口相遇时停止。第一种情形下，珠子内部的切口变少了。第二种情形下，两切口之间的区间消失，其两侧区间属于同一个人，所以两刀消失，珠子内部的切口又变少了。分割仍然公平。这与选择矛盾。所以所有切口都在珠子之间。
:::
