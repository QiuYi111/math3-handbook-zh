---
title: 通用覆叠群
---

映射$\rho \colon SU(2) \to SO(3)$是覆叠映射且是同态，$SU(2)$是单连通的。我们证明每个连通李群$G$都有这样的覆叠。G5的universal cover是一个空间；在这里它成为一个群。

## 作为覆叠的同态

::: lemma lem:lcor-covering-hom (微分是双射的同态) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
设$G$和$H$为连通李群，设$F \colon G \to H$为李群同态，且$dF_e \colon \mathfrak{g} \to \mathfrak{h}$是双射。

1. $F$是满射的，且$\ker F$是$G$中心的一个离散子群。
2. $F$是覆叠映射。
3. 若$H$是单连通的，则$F$是同构。
:::

::: proof
1\. $F$的秩在每一点都相同（@prop:gliea-constant-rank），所以$F$是局部微分同胚。它的像是连通群$H$的开子群，所以它就是$H$本身（@prop:gliea-components）。设$N = \ker F$。由于$F$在$e$附近是单射，$e$的某个邻域与$N$只交于$e$，所以$N$是离散的。由@prop:gliea-components又知，连通群的离散正规子群是中心子群。

2\. 设$W$是$e$的开邻域，使得$F$是从$W$到开集上的微分同胚，并且$w^{-1}w' \in N$仅在$w = w'$时以$w, w' \in W$成立。令$y = F(x)$。若$F(z) \in yF(W)$，则对某个$w \in W$有$F(z) = F(xw)$，从而$z = xwn$且$n \in N$。由于$n$是中心的，
$$ F^{-1}(yF(W)) = \bigcup_{n \in N} nxW . $$
这些开集互不相交：若$nxw = n'xw'$，则$w^{-1}w' = n(n')^{-1} \in N$，所以$w = w'$且$n = n'$。并且$F$把其中每一个都微分同胚地映到$yF(W)$上。因此$yF(W)$被均匀覆叠。

3\. 设$n \in N$，设$\gamma$是$G$中从$e$到$n$的一条路径。则$F \circ \gamma$是基点为$e$的环。因为$H$是单连通的，所以它同伦于固定端点的常值环。因此它的提升$\gamma$与常值路径在$e$处的提升有相同的终点（@cor:covr-path-homotopy）。所以$n = e$。因此$F$是双射、满射且为局部微分同胚，从而它是同构。
:::

## 作为群的覆叠

设$G$是一个连通李群。作为流形，它是道路连通的、局部道路连通的且半局部单连通的。因此由@thm:covr-universal可知，它有通用覆叠$p \colon \widetilde G \to G$：一个覆叠映射，其中$\widetilde G$是单连通的。

::: theorem thm:lcor-universal-cover-group (通用覆叠群) {lean="none: Mathlib has no universal cover of a space"}
设$G$是一个连通李群，$p \colon \widetilde G \to G$是它的通用覆叠，$\tilde e$是$\widetilde G$中满足$p(\tilde e) = e$的一点。

1. 在这个拓扑空间$\widetilde G$上，以$\tilde e$为单位元、使$p$成为同态且为局部微分同胚的李群结构恰好只有一个。因此$dp_{\tilde e}$是李代数的同构。
2. $p$的核是$\widetilde G$中心的一个离散子群。
3. 对$G$中以$e$为基点的环$\gamma$，设$\tilde\gamma$是从$\tilde e$出发的提升。则$[\gamma] \mapsto \tilde\gamma(1)$是从$\pi_1(G, e)$到$\ker p$的同构。
4. 若$p' \colon G' \to G$是李群同态，$G'$单连通，且$dp'$是双射，则存在唯一一个同构$f \colon \widetilde G \to G'$满足$p' \circ f = p$。
:::

我们把带有这种结构的$\widetilde G$称为$G$的**通用覆叠群**。证明的思路是提升$G$的乘法与求逆运算。群运算律成立，是因为提升在一点处的值唯一确定该提升。

::: proof
*第1步：乘积。* 空间$\widetilde G \times \widetilde G$和$\widetilde G \times \widetilde G \times \widetilde G$是单连通的（@prop:fgrp-product）且局部道路连通。由@cor:covr-simply-connected-lift可知，连续映射$(x, y) \mapsto p(x)p(y)$有唯一的提升$\tilde m \colon \widetilde G \times \widetilde G \to \widetilde G$，满足$\tilde m(\tilde e, \tilde e) = \tilde e$。因此$p(\tilde m(x, y)) = p(x)p(y)$。同样地，$x \mapsto p(x)^{-1}$有提升$\tilde\iota$，满足$\tilde\iota(\tilde e) = \tilde e$。

*第2步：群运算律。* 映射$(x, y, z) \mapsto \tilde m(\tilde m(x, y), z)$和$(x, y, z) \mapsto \tilde m(x, \tilde m(y, z))$是同一映射$(x, y, z) \mapsto p(x)p(y)p(z)$的提升，且它们在$(\tilde e, \tilde e, \tilde e)$处相等。连通空间上两个在一点处相等的提升相等（@prop:covr-unique-lift）。因此$\tilde m$满足结合律。映射$x \mapsto \tilde m(x, \tilde e)$、$x \mapsto \tilde m(\tilde e, x)$和$x \mapsto x$都是映射$p$的提升且都固定$\tilde e$，所以它们相等。映射$x \mapsto \tilde m(x, \tilde\iota(x))$和$x \mapsto \tilde m(\tilde\iota(x), x)$是常值映射$e$（在$\tilde e$处取值为$\tilde e$）的提升，所以它们也是常值映射。因此$\widetilde G$是一个乘积和求逆都连续的群，且$p$是同态。

*第3步：光滑结构。* 作为豪斯多夫空间的覆叠，$\widetilde G$是豪斯多夫的。每个点都有一个开邻域，$p$将它同胚地映到$G$某个坐标图的定义域上。这些映射再与$G$的坐标图复合，就成为$\widetilde G$的坐标图。它们的转移映射就是$G$的转移映射，因此是光滑的。

我们需要一个可数基。设$K$是$\tilde e$的一个紧邻域，满足$K = K^{-1}$。$K^j$中由$j$个$K$中元素构成的乘积所组成的集合之并是一个开子群，所以它也是闭的；又因为$\widetilde G$是连通的，所以它就是$\widetilde G$。每个$K^j$都是紧的，所以有限个坐标图的定义域就能覆盖它。因此可数多个坐标图定义域覆盖$\widetilde G$，并且每个定义域都有一个可数基。

具有这种结构，$p$是一个局部微分同胚。在每个点附近，$\tilde m$是$(x, y) \mapsto p(x)p(y)$后接$p$的局部反函数。因此$\tilde m$是光滑的，同样地，$\tilde\iota$也是光滑的。

*第4步：唯一性。* 在任一符合第1部分的结构中，乘法和逆运算都是在$\tilde e$处取值为$\tilde e$的提升，因此它们是$\tilde m$和$\tilde\iota$。图表是固定的，因为$p$是局部微分同胚。这证明了第1部分。第2部分是@lem:lcor-covering-hom。

*第5步：第3部分。* 这个映射是良定义的，因为同伦的环有提升，且提升的终点相同（@cor:covr-path-homotopy）。它是满射：对$x \in \ker p$，取一条从$\tilde e$到$x$的路径并投影。它是单射：若$\tilde\gamma(1) = \tilde e$，则$\tilde\gamma$是单连通空间中的环，因此可以收缩，而$p$把同伦映到$G$上。现在设$\gamma$和$\delta$是两个环，且$a = \tilde\gamma(1) \in \ker p$。先沿$\gamma$再沿$\delta$的路径，其提升是$\tilde\gamma$后接$a\tilde\delta$，因为$p(a\tilde\delta(t)) = \delta(t)$。它的终点是$a\tilde\delta(1) = \tilde\gamma(1)\tilde\delta(1)$。所以这个映射是同态。

*第6步：第4部分。* 由@lem:lcor-covering-hom可知，映射$p'$是覆盖映射，因此$p$恰好有一个提升$f \colon \widetilde G \to G'$，满足$p' \circ f = p$和$f(\tilde e) = e'$，其中$e'$是$G'$的单位元。映射$(x, y) \mapsto f(xy)$和$(x, y) \mapsto f(x)f(y)$是同一映射的提升，且在$(\tilde e, \tilde e)$处相等，因此$f$是同态。在$\tilde e$附近，它等于$p$后接$p'$的局部逆。所以它是光滑的，且$df$是双射，于是由@lem:lcor-covering-hom的第3部分可知$f$是同构。
:::

@fig:lcor-cover给出了第一个例子：圆群及其万有覆叠群$\mathbb{R}$。

::: figure fig:lcor-cover {fig=g12-lcor-cover width=1.0}
(a) 圆$p(t) = e^{it}$的万有覆叠，其中$\mathbb{R}$画成圆上方的一条螺旋线。位于$1$上方的点是核$2\pi\mathbb{Z}$。(b) 直线上的同一个核。绕圆$k$圈的环，其提升是从$0$到$2\pi k$的路径。经过环$\gamma$（$k = 2$）和环$\delta$（$k = -1$）之后，提升位于$4\pi - 2\pi = 2\pi$。
:::

::: proposition prop:lcor-pi1-abelian (李群的基本群) {lean="none: Mathlib has the fundamental group of a space, but not the result that it is abelian for a topological group"}
设$G$是连通李群。则$\pi_1(G, e)$是阿贝尔群。对在$e$处的两个环$\gamma$和$\delta$，环$t \mapsto \gamma(t)\delta(t)$属于同伦类$[\gamma][\delta]$。
:::

::: proof
由@thm:lcor-universal-cover-group可知，群$\pi_1(G, e)$同构于$\widetilde G$的中心的一个子群。$t \mapsto \gamma(t)\delta(t)$从$\tilde e$出发的提升是$t \mapsto \tilde\gamma(t)\tilde\delta(t)$，因为$p$是同态。它的终点是$\tilde\gamma(1)\tilde\delta(1)$，即$[\gamma][\delta]$的像。
:::

所以，亏格为$2$的曲面或八字形图形，其基本群不是阿贝尔群，不能是李群。该命题还给出计算方法：要把两个类相乘，就把对应的环相乘。

::: example ex:lcor-un-cover ($U(n)$的万有覆叠群)
设$n \ge 1$，设$p \colon SU(n) \times \mathbb{R} \to U(n)$、$p(A, t) = e^{it}A$。这是同态，因为标量与矩阵可交换。它的微分$(X, s) \mapsto X + isI$是双射，因为$Y \in \mathfrak{u}(n)$是$\big(Y - \frac1n(\operatorname{tr} Y)I\big) + \frac1n(\operatorname{tr} Y)I$，且$\operatorname{tr} Y \in i\mathbb{R}$。群$SU(n)$是单连通的（@thm:gsub-pi1-classical），所以$SU(n) \times \mathbb{R}$是单连通的。由@thm:lcor-universal-cover-group可知，它是$U(n)$的万有覆叠群。

核由满足$\det(e^{-it}I) = e^{-int} = 1$的对$(e^{-it}I, t)$组成，即满足$k \in \mathbb{Z}$的$t = 2\pi k/n$。所以
$$ \ker p = \{ (e^{-2\pi ik/n}I, 2\pi k/n) : k \in \mathbb{Z} \} \cong \mathbb{Z} , $$
且$\pi_1(U(n)) \cong \mathbb{Z}$，如@thm:gsub-pi1-classical所示。对$n \ge 2$，生成元不在因子$\mathbb{R}$中。
:::

::: check chk:lcor-universal-cover
1. 求环面$\mathbb{R}^n/\mathbb{Z}^n$的万有覆叠群及其核。
2. 群$O(3)$不连通。@thm:lcor-universal-cover-group的哪个假设不成立？证明在哪里用到了它？
3. 去掉两个点的空间$\mathbb{R}^2$能成为李群吗？
:::
