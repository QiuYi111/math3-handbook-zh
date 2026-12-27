---
title: 仿紧空间
---

度量空间不必有可数基，因此乌雷松定理漏掉了许多度量空间。要继续下去，我们需要一种比紧致性更弱的有限性形式。紧致性要求开覆盖有有限子覆盖。仿紧性只要求每个点只看到更细覆盖中的有限多个集合。

## 局部有限族

::: definition def:metz-locally-finite (局部有限族)
空间$X$的子集族$(A_i)_{i \in I}$称为**局部有限**的，如果$X$中的每个点都有一个邻域，该邻域只与有限多个$i$的$A_i$相交。
:::

::: lean def:metz-locally-finite
:::

有限族是局部有限的。在$\mathbb{R}$中，满足$n \in \mathbb{Z}$的区间$[n, n + 2]$构成局部有限族：$x$的邻域$(x - 1, x + 1)$至多与其中四个相交。满足$n \ge 1$的区间$[1/(n+1), 1/n]$在$(0, 1]$中构成局部有限族，但在$[0, 1]$中不是，因为$0$的每个邻域都与其中无限多个相交（@fig:metz-locally-finite）。

::: figure fig:metz-locally-finite {fig=g1-metz-locally-finite width=1.0}
（a）$\mathbb{R}$中的区间$[n, n + 2]$构成局部有限族：$x$的邻域只与其中几个相交。（b）区间$[1/(n+1), 1/n]$在$[0, 1]$中不是局部有限的：$0$的每个邻域都与其中无限多个相交。
:::

有限多个闭集的并是闭集。局部有限性对无限族给出同样的结论，这是它的主要用途。

::: lemma lem:metz-closure-union (局部有限族的闭包)
设$(A_i)_{i \in I}$是局部有限的。那么$(\overline{A_i})_{i \in I}$是局部有限的，并且
$$ \overline{\bigcup_i A_i} = \bigcup_i \overline{A_i} . $$
特别地，局部有限闭集族的并是闭集。
:::

::: proof
不含$A_i$的开集也不含$\overline{A_i}$。每个点都有一个开邻域，只与有限多个集合$A_i$相交，因此也只与有限多个集合$\overline{A_i}$相交。包含关系$\supseteq$成立，因为每个$\overline{A_i}$都落在闭集$\overline{\bigcup_i A_i}$中。设$x \notin \bigcup_i \overline{A_i}$。取开集$W \ni x$，它只与有限多个$A_{i_1}, \dots, A_{i_k}$相交。于是$W \setminus (\overline{A_{i_1}} \cup \dots \cup \overline{A_{i_k}})$是含$x$的开集，且不与任何$A_i$相交。所以$x \notin \overline{\bigcup_i A_i}$。
:::

::: lean lem:metz-closure-union
:::

在$[0, 1]$中，点$1/n$构成一个非局部有限的闭集族，其并不是闭集。所以该定理需要这个条件。

## 细化与仿紧性

::: definition def:metz-refinement (细化)
设$\mathcal{U}$和$\mathcal{V}$是$X$的覆盖。如果$\mathcal{V}$中的每个集合都包含于$\mathcal{U}$中的某个集合，则称$\mathcal{V}$是$\mathcal{U}$的*细化*。若其集合都是开集，则称为开细化。
:::

::: lean def:metz-refinement
:::

::: definition def:metz-paracompact (仿紧空间)
如果空间$X$的每个开覆盖都有局部有限的开细化，则称$X$是**仿紧**的。
:::

::: lean def:metz-paracompact
:::

有些书（包括恩格尔金的书）把豪斯多夫性质写进定义。我们像Mathlib一样不写进去，只在需要它的定理中加上。子覆盖是一种细化，所以紧空间是仿紧的。离散空间是仿紧的：由各点构成的覆盖细化每个覆盖，并且是局部有限的。

::: example ex:metz-real-line (实数直线是仿紧的)
设$\mathcal{U}$是$\mathbb{R}$的开覆盖。对每个$n \in \mathbb{Z}$，$\mathcal{U}$中的有限多个集合覆盖紧集$[n, n + 1]$。将这些集合分别与$(n - 1, n + 2)$相交。对一切$n$得到的这些集合构成$\mathcal{U}$的开细化。点$x$有邻域$(x - 1, x + 1)$，它至多与$(n - 1, n + 2)$在五个$n$值处相交，所以该细化是局部有限的。@fig:metz-refinement展示了一个更简单的情形。
:::

::: figure fig:metz-refinement {fig=g1-metz-refinement width=0.9}
(a) 由区间$\mathbb{R}$组成的$(-n, n)$的开覆盖不是局部有限的：每个点都落在除有限多个之外的所有这些区间中。(b) 满足$(n - 1, n + 1)$的区间$n \in \mathbb{Z}$构成一个局部有限的加细。
:::

## 仿紧 Hausdorff 空间是正规的

::: theorem thm:metz-paracompact-normal (戴乌多夫定理)
仿紧豪斯多夫空间是正规的。
:::

::: proof
先证$X$是正则的。设$C$是闭集，且$x \notin C$。对每个$y \in C$，豪斯多夫性质给出分别包含$x$和$y$的两个不相交开集；把含$y$的那个记作$U_y$。于是$x \notin \overline{U_y}$。集合$U_y$和$X \setminus C$构成$X$的开覆盖。设$\mathcal{V}$是局部有限的开细化，设$\mathcal{V}_C$是其中与$C$相交的那些集合组成的族。集合$V \in \mathcal{V}_C$不属于$X \setminus C$，所以它属于某个$U_y$，且$x \notin \overline{V}$。集合$W = \bigcup \mathcal{V}_C$是开集，且包含$C$。由@lem:metz-closure-union，$\overline{W}$是满足$V \in \mathcal{V}_C$的那些集合$\overline{V}$的并，所以$x \notin \overline{W}$。从而$W$和$X \setminus \overline{W}$是分别含$C$和$x$的不相交开集。豪斯多夫空间是$T_1$空间，所以$X$是正则的。

为证正规性，把闭集$D$换成与$C$不相交的闭集$x$，重复上述论证。对每个$y \in C$，@prop:sax-regular-nbhd给出开集$U_y \ni y$，使$\overline{U_y} \cap D = \emptyset$。同样的步骤给出开集$W \supseteq C$，使$\overline{W} \cap D = \emptyset$。
:::

::: lean thm:metz-paracompact-normal
:::

第7章为正规空间的有限开覆盖构造了单位分解。仿紧性使所有开覆盖都有单位分解。$(\varphi_i)_{i \in I}$是一族连续函数$X \to [0, 1]$，当支集$\operatorname{supp} \varphi_i$构成局部有限族，且对每个$x$有$\sum_i \varphi_i(x) = 1$时，称其为单位分解。在每个点附近和式中只有有限多项不为零，所以和是连续函数。若对每个$i$都有$\operatorname{supp} \varphi_i \subseteq U_i$，则称该族由开覆盖$(U_i)_{i \in I}$控制。

::: theorem thm:metz-partition (仿紧空间上的单位分解)
设$X$是仿紧豪斯多夫空间，$(U_i)_{i \in I}$是开覆盖。则存在由$(U_i)$控制的单位分解$(\varphi_i)_{i \in I}$。
:::

::: lean thm:metz-partition
:::

证明沿用@thm:ury-partition的证明，只是用局部有限覆盖的收缩引理代替有限覆盖的引理；@exr:metz-partition要求这样做。在这种形式下，单位分解可以把流形上的局部对象（例如切空间上的度量或方程的局部解）拼接成整体对象。

## 度量空间是仿紧的

::: theorem thm:metz-stone (斯通定理)
每个可度量化空间都是仿紧的。
:::

A. H. Stone于1948年证明了这一点。下面的简短证明是M. E. Rudin于1969年给出的。

::: proof
固定一个相容度量$d$和开覆盖$\mathcal{U}$。由良序定理（@thm:cho-well-ordering），我们可以用某个序数$\kappa$以下的序数把覆盖编号为$(U_\alpha)_{\alpha < \kappa}$。对$n \ge 1$和$\alpha < \kappa$，称点$c$是$\alpha$的秩为$n$的中心，当且仅当

1. $\alpha$是使$c \in U_\alpha$成立的最小指标，
2. $c$不在任何满足$j < n$的$V_{\beta, j}$中，且
3. $B(c, 3 \cdot 2^{-n}) \subseteq U_\alpha$,

并令$V_{\alpha, n}$为这些中心对应的球$B(c, 2^{-n})$的并。这就对$n$归纳定义了$V_{\alpha, n}$。每个$V_{\alpha, n}$都是开集，且由条件3，$V_{\alpha, n} \subseteq U_\alpha$。

集合$V_{\alpha, n}$覆盖$X$。设$x \in X$，设$\alpha$是使$x \in U_\alpha$成立的最小指标，并取$n$使$B(x, 3 \cdot 2^{-n}) \subseteq U_\alpha$。要么$x$属于某个满足$j < n$的$V_{\beta, j}$，要么$x$是$\alpha$的秩为$n$的中心，于是$x \in V_{\alpha, n}$。

该族是局部有限的。设$x \in X$。取$\alpha$和$n$使$x \in V_{\alpha, n}$，并取$j \ge 1$使$B(x, 2^{-j}) \subseteq V_{\alpha, n}$。令$\varepsilon = 2^{-n-j}$。下面证明$B(x, \varepsilon)$至多与$n + j - 1$个集合相交。

（a）设$i \ge n + j$。由条件2，秩为$i$的中心$c$不在$V_{\alpha, n}$中，因为$n < i$。所以$d(x, c) \ge 2^{-j}$。如果$B(c, 2^{-i})$与$B(x, \varepsilon)$相交，则$d(x, c) < 2^{-i} + \varepsilon \le 2 \varepsilon \le 2^{-j}$，这是不对的。所以$B(x, \varepsilon)$不与任何$V_{\beta, i}$相交。

（b）设$i < n + j$，并设$\beta < \gamma$（@fig:metz-rudin）。设$c$和$c'$分别是$\beta$和$\gamma$的秩为$i$的中心。由条件1，$c' \notin U_\beta$；由条件3，$B(c, 3 \cdot 2^{-i}) \subseteq U_\beta$。所以$d(c, c') \ge 3 \cdot 2^{-i}$，于是$B(c, 2^{-i})$中每个点到$B(c', 2^{-i})$中每个点的距离都大于$2^{-i}$。进而$V_{\beta, i}$中每个点到$V_{\gamma, i}$中每个点的距离都大于$2^{-i}$。$B(x, \varepsilon)$中两点间的距离小于$2 \varepsilon \le 2^{-i}$。所以$B(x, \varepsilon)$至多与一个$\beta$的$V_{\beta, i}$相交。

由（a）和（b），$B(x, \varepsilon)$对从$1$到$n + j - 1$的每个$i$至多与一个集合相交，且不与别的相交。
:::

::: lean thm:metz-stone
:::

::: figure fig:metz-rudin {fig=g1-metz-rudin width=0.85}
Rudin证明的（b）部分。秩为$\beta$的中心$c$的大球$B(c, 3 \cdot 2^{-i})$包含在$U_\beta$内，而后一指标$\gamma$的中心$c'$位于$U_\beta$之外。所以以$c$和$c'$为中心、半径为$2^{-i}$的小球相距大于$2^{-i}$。
:::

该证明不仅说明了局部有限性。对固定的 $n$，集合 $V_{\alpha, n}$ 彼此之间的距离大于 $2^{-n}$。第5节利用了这一点。

::: check chk:metz-paracompact
1. 所有区间 $(-1/n, 1/n)$ 构成的族在 $\mathbb{R}$ 中是否局部有限？在 $\mathbb{R} \setminus \{ 0 \}$ 中呢？
2. 以 $\mathbb{Z}^2$ 中各点为圆心、半径为 $1$ 的开圆盘覆盖 $\mathbb{R}^2$。这个覆盖是否局部有限？
3. 在鲁丁的证明中，为何需要覆盖的顺序？
:::
