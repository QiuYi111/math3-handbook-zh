---
title: 答案与解法
---

## 自我检测

::: answer chk:metz-question
1. 是的。在$T_1$空间中，每个点都是闭集，因此在有限的$T_1$空间中，每个子集都是有限个闭点的并，所以是闭集。于是每个子集都是开集，该空间是离散的。离散度量，即当$x \ne y$时$d(x, y) = 1$，与之相容。
2. 否。可分的可度量化空间由@prop:metz-necessary可知是第二可数的。
3. 是的。由@prop:sax-products可知该子空间是正则的，并且是第一可数的，以$[q, q + 2^{-n}) \cap \mathbb{Q}$为$q$处的邻域基。这些可数邻域基在可数多个点上的并构成一个可数基，因此@thm:metz-urysohn适用。
:::

::: answer chk:metz-urysohn
1. $F$在@lem:metz-embedding中的单射性：集合$X \setminus \{ y \}$必须是开集。
2. 以原点为中心、半径为$B$的圆盘$1$和半径为$B'$的圆盘$2$构成一个良好对。函数$g(x) = \min(1, \max(0, 2 - |x|))$在$\overline{B}$上是$1$，在$B'$之外是$0$，并且在两个圆之间线性下降。
3. Sorgenfrey 直线不是第二可数的（@prop:sax-sorgenfrey）。在度量空间之外，可数稠密集并不给出可数基。
:::

::: answer chk:metz-products
1. 这些点仅在$1$坐标上不同，所以$D(x, y) = 2^{-1} = 1/2$。
2. 没有它，级数可能会发散：在$\mathbb{R}^{\mathbb{N}}$中取$x = 0$和$y_n = 4^n$。界$1$也在证明中控制了级数的尾部。
3. 是的。这是一个单点空间，只有一种度量。
:::

::: answer chk:metz-paracompact
1. 在$\mathbb{R}$中不成立：因为$0$的每个邻域都与所有这些区间相交。在$\mathbb{R} \setminus \{ 0 \}$中，这些集合是$(-1/n, 1/n) \setminus \{ 0 \}$，而$x$的半径为$|x|/2$的邻域只对满足$1/n > |x|/2$的$n$与该集合相交。所以该族在那里是局部有限的。
2. 是的，以某点为圆心、半径为$1$的圆盘仅与那些中心到该点距离小于$2$的圆盘相交，而$\mathbb{Z}^2$中这样的中心是有限个。
3. 第(b)部分需要：对两个不同的索引$\beta \ne \gamma$，其中一个索引的中心位于另一个索引的集合之外。按顺序编号后，较后索引$\gamma$的中心$c'$不在$U_\beta$中，因为$\gamma$是它的最小索引。
:::

::: answer chk:metz-nagata-smirnov
1. 它不是离散的：每个点的邻域都与无穷多个单点相交。它也不是σ-局部有限的。一个局部有限的单点族在每个紧区间$[-k, k]$中仅与有限个点相交，因此是可数的。这样的族的可数并仍然是可数的，而$\mathbb{R}$不是。
2. 所有单点集的族。每个点都有邻域$\{ x \}$，它与恰好一个单点集相交，因此该族是离散的，从而也是局部有限的。它是一个基。
3. Hausdorff 性质。两个原点是两个原点，它们没有不相交的邻域。
:::

## 练习题

::: solution exr:metz-which
1. 不可度量：在$\mathbb{R}$的余有限拓扑中，任意两个非空开集相交，因此该空间不是豪斯多夫空间。
2. 可度量化，由离散度量给出。
3. 可度量，作为$\mathbb{R}$（@ex:metz-first）的子空间。
4. 不可度量：它在$\omega_1$（@ex:metz-not-metrizable）处不是第一可数的。
5. 可度量，其度量为@ex:metz-products中的度量$D$。
:::

::: solution exr:metz-intervals
1. 局部有限。邻域 $(x - 1/2, x + 1/2)$ 仅在 $[n, n + 1]$ 当且仅当 $x - 3/2 < n < x + 1/2$，而这种情况最多适用于两个整数 $n$。
2. 不局部有限。每个点$x$位于$(-n, n)$中，对所有$n > |x|$成立。
3. 在$\mathbb{R}$中不是局部有限的，因为$0$的每个邻域都包含无穷多个点$1/n$。在$\mathbb{R} \setminus \{ 0 \}$中是：$x$的半径为$|x|/2$的邻域仅当$1/n > |x|/2$时包含$1/n$。
:::

::: solution exr:metz-cantor-metric
若$x$和$y$在坐标$0, \dots, k + 1$处一致，则$D(x, y) \le \sum_{n \ge k + 2} 2^{-n} = 2^{-k-1} \le 2^{-k}$。若它们在某个坐标$n \le k$处不一致，则$D(x, y) \ge 2^{-n} \ge 2^{-k}$。因此$D(x, y) < 2^{-k}$迫使在$0, \dots, k$处达成一致。那么球$B_D(x, 2^{-k})$包含那些与$x$在$0, \dots, k + 1$处一致的点的基本开集，且它位于那些与$x$在$0, \dots, k$处一致的点的基本开集内。
:::

::: solution exr:metz-compact
设$X$为紧致豪斯多夫空间。若$X$是第二可数的，则由@thm:sax-compact-normal知它是正规的，因而是正则的，而@thm:metz-urysohn表明它是可度量化的。若$X$是可度量化的，则它是紧致度量空间，因此由@prop:cpt-separable知它是可分的，由@prop:metz-necessary知它是第二可数的。
:::

::: solution exr:metz-manifold
设流形$X$是豪斯多夫且第二可数的，因此由@thm:metz-urysohn可知，只需证明它是正则的。豪斯多夫空间是$T_1$空间。设$W$为开集且$x \in W$。取一个坐标图$h \colon U \to h(U)$，其中$x \in U$。集合$h(U \cap W)$在$\mathbb{R}^n$中是开集，因此它以$h(x)$为中心包含一个闭球$\overline{B}$。集合$K = h^{-1}(\overline{B})$是紧致的，因此由@thm:tcpt-compact-closed知它$X$中是闭集。对于开球$B$，集合$V = h^{-1}(B)$在$U$中是开集，因此在$X$中也是开集。于是$x \in V \subseteq \overline{V} \subseteq K \subseteq W$，并且由@prop:sax-regular-nbhd知$X$是正则的。
:::

::: solution exr:metz-two-origins
设$q$为商映射，并设$L_i = q(\mathbb{R} \times \{ i \})$。对于开集$O \subseteq \mathbb{R}$，$q(O \times \{ i \})$的原像是$(O \times \{ i \}) \cup ((O \setminus \{ 0 \}) \times \{ 1 - i \})$，它是开集。因此$q$将$O \times \{ i \}$映为开集。于是$L_i$是开集，且$q$限制在$\mathbb{R} \times \{ i \}$上是到$L_i$的连续开双射，因而是同胚。所以该空间是局部可度量的，两个副本中有理区间的像构成一个可数基。两个原点$q(0, 0)$和$q(0, 1)$没有不相交的邻域：它们的邻域分别包含集合$q((-\varepsilon, \varepsilon) \times \{ 0 \})$和$q((-\varepsilon', \varepsilon') \times \{ 1 \})$，而两者在$\delta > 0$足够小时都包含$q(\delta, 0)$。因此该空间不是豪斯多夫的，也不是可度量的。它是$T_1$空间且第二可数，但不是正则的；这正是@thm:metz-urysohn所要求的条件失效之处。
:::

::: solution exr:metz-sup-metric
每一项$\min(d_n, 1)/(n + 1)$都是对称的，并满足三角不等式，它们的上确界也如此，且该上确界至多为$1$。若$D'(x, y) = 0$，则对所有$n$有$x_n = y_n$。因此$D'$是度量。

设$r > 0$，选取$N$使$1/(N + 1) < r$。若对$n < N$有$d_n(x_n, y_n) < r/2$，则含$n < N$的项小于$r/2$，含$n \ge N$的项至多为$1/(N + 1)$。因此$D'(x, y) \le \max(r/2, 1/(N + 1)) < r$，且球$B_{D'}(x, r)$包含$x$的一个基本开邻域。反之，设$x \in \prod_n U_n$且$U_n = X_n$在有限集$F$之外成立。选取$0 < \varepsilon_n < 1$使对$n \in F$有$B_{d_n}(x_n, \varepsilon_n) \subseteq U_n$，并令$r$为诸数$\varepsilon_n / (n + 1)$中的最小值。若$D'(x, y) < r$，则对$n \in F$有$\min(d_n(x_n, y_n), 1) < \varepsilon_n < 1$，所以$y_n \in U_n$。两种拓扑相等，其证明与@thm:metz-countable-product的证明相同。
:::

::: solution exr:metz-closed-paracompact
设$A$是仿紧空间$X$中的闭集，设$(O_i \cap A)_i$是用$A$中的开集组成的$A$的覆盖，其中每个$O_i$都在$X$中开。集合族$O_i$与$X \setminus A$合起来是$X$的一个开覆盖。设$\mathcal{V}$是一个局部有限开加细。一个与$A$相交的集合$V \in \mathcal{V}$不在$X \setminus A$内，因此它落在某个$O_i$中，并且$V \cap A \subseteq O_i \cap A$。满足$A$与$V \in \mathcal{V}$相交的集合族$V \cap A$在$A$中开，并且覆盖$A$。在$X$中与$\mathcal{V}$中的有限多个集合相交的邻域，给出$A$中与$V \cap A$中的有限多个集合相交的邻域。所以这个加细是局部有限的。
:::

::: solution exr:metz-lean
每个定理都是 Mathlib 中的实例或具名定理。Stone 定理对每个度量空间成立，Dieudonné 定理对每个仿紧豪斯多夫空间成立，因此类型类搜索能找到它们。

```lean
theorem metz_urysohn (X : Type*) [TopologicalSpace X] [T3Space X]
    [SecondCountableTopology X] : TopologicalSpace.MetrizableSpace X :=
  TopologicalSpace.metrizableSpace_of_t3_secondCountable X

theorem metz_stone (X : Type*) [MetricSpace X] : ParacompactSpace X :=
  inferInstance

theorem metz_dieudonne (X : Type*) [TopologicalSpace X] [ParacompactSpace X]
    [T2Space X] : NormalSpace X :=
  inferInstance

#print axioms metz_urysohn
#print axioms metz_stone
#print axioms metz_dieudonne
```

最后三行打印：

```text
'metz_urysohn' depends on axioms: [propext, Classical.choice, Quot.sound]
'metz_stone' depends on axioms: [propext, Classical.choice, Quot.sound]
'metz_dieudonne' depends on axioms: [propext, Classical.choice, Quot.sound]
```

证明使用了`Classical.choice`。鲁丁证明石氏定理时采用了索引集的良序，因此使用了选择公理。
:::

::: solution exr:metz-partition
1. 对每个$x$，选取$i$使$x \in U_i$。由@thm:metz-paracompact-normal知该空间是正则的，因此存在开集$W_x \ni x$满足$\overline{W_x} \subseteq U_i$。设$\mathcal{W}$是覆盖$(W_x)$的一个局部有限开精化。对每个$W \in \mathcal{W}$，选取下标$i(W)$使$\overline{W} \subseteq U_{i(W)}$，并令$V_i$为满足$i(W) = i$的集合$W$的并。集合$V_i$是开集，并覆盖$X$。一个与$\mathcal{W}$中有限多个集合相交的邻域，只与$V_i$中有限多个集合相交，因此$(V_i)$是局部有限的。由@lem:metz-closure-union知，$\overline{V_i}$是满足$i(W) = i$的集合$\overline{W}$的并，所以$\overline{V_i} \subseteq U_i$。
2. 第一步得到$(V_i)$，满足$\overline{V_i} \subseteq U_i$。将其应用于$(V_i)$，得到一个局部有限开覆盖$(W_i)$，满足$\overline{W_i} \subseteq V_i$。由@thm:ury-urysohn知存在连续函数$\psi_i \colon X \to [0, 1]$，在$\overline{W_i}$上$\psi_i = 1$，在$V_i$外$\psi_i = 0$。于是$\operatorname{supp} \psi_i \subseteq \overline{V_i} \subseteq U_i$，且由@lem:metz-closure-union知这些支撑集构成局部有限族。在每个点附近，$\psi = \sum_i \psi_i$是有限个连续函数之和，因此$\psi$连续，且由集合$W_i$覆盖$X$知$\psi \ge 1$。函数$\varphi_i = \psi_i / \psi$构成一个以$(U_i)$为支配函数的单位分解。
:::

::: solution exr:metz-sigma-compact
设$X = C_1 \cup C_2 \cup \dots$，其中每个$C_n$都是紧的。每个点$x$都有一个开集$W_x$，它包含于某个紧集内，且$W_x$的闭包是紧的。事实上，紧集在豪斯多夫空间中是闭的，而紧集的闭子集是紧的。令$K_1 = C_1$。给定$K_n$，有限多个集合$W_x$覆盖紧集$K_n \cup C_{n + 1}$，令$K_{n + 1}$为它们闭包的并。则$K_n$位于$K_{n + 1}$的内部，且$C_{n + 1} \subseteq K_{n + 1}$，因此集合$K_n$覆盖$X$。

令$K_0 = K_{-1} = \emptyset$。设$\mathcal{U}$是开覆盖。对$n \ge 1$，集合$A_n = K_n \setminus \operatorname{int} K_{n - 1}$是紧的，且位于开集$O_n = \operatorname{int} K_{n + 1} \setminus K_{n - 2}$中。用有限多个满足$U \in \mathcal{U}$的集合$U \cap O_n$覆盖$A_n$。对每个$n$，这些集合构成$\mathcal{U}$的开精化，并覆盖$X$：每个点都位于$A_n$中，其中$n$是使$x \in K_n$成立的最小者。每个$x$都位于某个$\operatorname{int} K_m$中，而当$n - 2 \ge m$时，这个开集不与$O_n$相交。因此它只与为$n \le m + 1$选取的集合相交，这些集合只有有限多个。
:::

::: solution exr:metz-long-line
集合$L_\alpha$是位于$(\alpha + 1, 0)$下方的开射线，因此在$L$中是开的，其子空间拓扑就是序拓扑。它有最小元$(0, 0)$，没有最大元，并且是稠密的：在$(\beta, s)$上方有$(\beta, (1 + s)/2)$；在$(\beta, s) < (\gamma, t)$之间，若$\beta = \gamma$则取$s$与$t$的中点，若$\beta < \gamma$则取$(\beta, (1 + s)/2)$。满足$(\beta, q)$且$\beta \le \alpha$为有理数、满足$q$的点$D$构成的集合是可数的：因为$\alpha + 1$是可数的，同样地，任意两点之间都有$D$中的点。上确界存在：对非空且有上界的集合$A$，令$\gamma$为$A$中点的第一坐标的上确界。若$A$中没有点的第一坐标为$\gamma$，则上确界为$(\gamma, 0)$。若有，则为$(\gamma, s)$，其中$s$是这些点第二坐标的上确界；当该上确界为$1$时则为$(\gamma + 1, 0)$；此时$A$的上界使$\gamma + 1 \le \alpha$成立。

集合$D \setminus \{ (0, 0) \}$是没有端点的可数稠密序，$\mathbb{Q} \cap (0, 1)$也是。由@thm:dfn-cantor知两者之间存在序同构，并且我们通过$(0, 0) \mapsto 0$将其延拓为$\varphi \colon D \to \mathbb{Q} \cap [0, 1)$。令$\Phi(p) = \sup \{ \varphi(d) : d \in D, d \le p \}$。由于$D$和$\mathbb{Q}$的稠密性以及两边的上确界都存在，$\Phi$是从$L_\alpha$到$[0, 1)$的序同构。序同构把开区间映为开区间，因此是序拓扑之间的同胚。$L$中的每个点$(\beta, s)$都位于$L_\beta$中，因此$L$是局部可度量的。
:::

::: solution exr:metz-urysohn-paper
乌里松假设空间是正则的，并且具有可数基。他取那些基础集合对，其中第一个集合的闭包包含在第二个集合中。对于每一对，他取其引理中的函数，该函数在第一个集合上为$1$，在另一个集合之外为$0$。这些被称为良好的@thm:metz-urysohn对。可数个函数构成了一个映射到希尔伯特立方体的坐标，点与闭集的分离使其成为一个嵌入。正则性已足够，因为第2节证明的第一步。第二可数空间是列紧空间，而正则的列紧空间是正则的（@thm:sax-lindelof-normal）。蒂科诺夫于1926年作出了这一说明。
:::

::: solution exr:metz-rudin-paper
固定$n$，并令$\beta \ne \gamma$。对@thm:metz-stone的证明的第 (b) 部分表明，$V_{\beta, n}$的每个点到$V_{\gamma, n}$的每个点的距离都大于$2^{-n}$。球$B(x, 2^{-n-1})$中的任意两点之间的距离小于$2^{-n}$，所以这个球至多与一个集合$V_{\alpha, n}$相交。因此族$\{ V_{\alpha, n} \}_\alpha$是离散的。对每个$m \ge 1$，把该构造用于由半径为$1/m$的球组成的覆盖。它给出一个加细，这个加细是离散族$\{ V^{(m)}_{\alpha, n} \}_\alpha$的并，其中$n \ge 1$。对@prop:metz-metric-basis的证明只用到这一点：对$m$的加细覆盖了$X$，并且其中的集合都包含在半径为$1/m$的球内。因此集合族$V^{(m)}_{\alpha, n}$构成一个基，而它是按$m$和$n$编号的可数多个离散族的并。
:::

::: solution exr:metz-bing-paper
设$(F_s)_{s \in S}$是度量空间中的一个离散闭集族。离散族是局部有限的，因此对每个$s$，集合$F_t$与$t \ne s$的并集$G_s$由@lem:metz-closure-union闭合。也$F_s \cap G_s = \emptyset$，因为若某点$F_s$属于某个$F_t$，则该点将没有仅与一个集合相交的邻域。对于$x \in F_s$，令$r(x) = d(x, G_s)/3 > 0$，或当$G_s$为空时为$r(x) = 1$，并令$U_s$为球$B(x, r(x))$与$x \in F_s$的并集。假设$y \in U_s \cap U_t$与$s \ne t$。则$y \in B(x, r(x))$对某个$x \in F_s$成立，且$y \in B(x', r(x'))$对某个$x' \in F_t$成立；令$r(x) \ge r(x')$。则$d(x, x') < 2 r(x)$。但$x' \in G_s$，故$d(x, x') \ge 3 r(x)$，这与事实矛盾。所以集合$U_s$互不相交。

对于正常性，设$F$和$G$是互不相交的闭集。族$\{ F, G \}$是离散的：位于$F \cup G$外的点有邻域$X \setminus (F \cup G)$，$F$中的点有$X \setminus G$，$G$中的点有$X \setminus F$。因此，存在关于$F$和关于$G$的不相交开集。
:::
