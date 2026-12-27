---
title: 子代数与连通子群
---

一个李群$G$的李子群（@def:gsub-lie-subgroup）是指一个子群$H$，它带有自己的拓扑和光滑结构，使得$H$是李群，且包含映射$H \to G$是浸入。它的李代数是$\mathfrak{g}$的一个子代数。环面上的稠密直线说明了为什么$H$必须有自己的拓扑。本节从代数出发走向群。

设$\mathfrak{h}$是$\mathfrak{g}$的一个维数为$k \ge 1$的子代数。在每个$x \in G$处让
$$ \mathcal{D}^{\mathfrak{h}}_x = \{ (v^L)_x : v \in \mathfrak{h} \} \subseteq T_xG , $$ {#eq:lcor-distribution}
其中$v^L$是左不变向量场，在$e$处取值为$v$。这是一个秩为$k$的光滑分布，因为$\mathfrak{h}$的一组基所对应的向量场$v^L$构成一个标架。该分布是对合的：由@thm:lgp-lie-algebra可知$[v^L, w^L] = [v, w]^L$成立，且$\mathcal{D}^{\mathfrak{h}}$中的每个向量场都是标架向量场以光滑函数为系数的线性组合。李代数为$\mathfrak{h}$的子群$H$是$\mathcal{D}^{\mathfrak{h}}$的一个积分流形（@def:frb-integral-manifold）。事实上，由$x \in H$作左平移会把$H$映到自身，并把$T_eH = \mathfrak{h}$映到$T_xH$。

## 映射到一个积分流形

积分流形可以反复回到某一点附近，像稠密直线那样（@fig:lcor-leaf）。所以，一个映到$G$的光滑映射即使取值在$H$中，按$H$的拓扑仍可能跳跃。下一个引理说明这种情况不会发生。

::: figure fig:lcor-leaf {fig=g12-lcor-leaf width=1.0}
(a) 一个坐标图，其中积分流形是水平的。集合$S \cap U$由位于不同高度的可数多块组成。取值在$S$中的连续曲线会停留在其中一块里，因为它的高度只取可数多个值。(b) 8字形是一条浸入直线，但不是某个分布的积分流形：交叉点处的两个分支有不同的切线。虚线路径在平面中是光滑的。在这条直线上，它从右端出去，有一刻位于$0$，又从左端回来。
:::

::: lemma lem:lcor-leaf (映射到一个积分流形) {lean="none: Mathlib has no integral manifolds of a distribution"}
设$M$为流形，$\mathcal{D}$是$M$上的对合分布，$S$是$\mathcal{D}$的一个积分流形。设$f \colon P \to M$是从流形$P$出发的光滑映射，且满足$f(P) \subseteq S$。则$f$作为从$P$到$S$的映射是光滑的。
:::

::: proof
设$n = \dim M$，设$k$为$\mathcal{D}$的秩。设$p \in P$。由@thm:frb-frobenius可知，在$f(p)$处存在一个坐标图$(U, (x^1, \dots, x^n))$，其中$\mathcal{D}$由$\partial/\partial x^1, \dots, \partial/\partial x^k$张成。切片是$U$中$x^{k+1}, \dots, x^n$取定值的点的集合。@fig:lcor-leaf展示了这两个步骤。

*第一步：$S \cap U$位于可数多个切片中。* 在$S \cap U$上，其中在$S$中是开集，函数$x^{k+1}, \dots, x^n$的微分消失，因为$T_qS = \mathcal{D}_q$。因此，这些函数在$S \cap U$的每个连通分支上都是常数。这些连通分支在$S$中是开集且互不相交。流形$S$具有可数基，因此至多有可数个连通分支。故$(x^{k+1}, \dots, x^n)$在$S \cap U$上至多取可数多个值。

*第二步：$f$停留在同一个切片中。* 设$W$是$p$的一个连通邻域，且满足$f(W) \subseteq U$。当$j > k$时，函数$x^j \circ f$在$W$上连续，并且至多取可数多个值。它的像是一个区间，所以只是一个点。因此$f(W)$落在某个切片$\Sigma$中。

*第三步：$S$与$\Sigma$一致。* 集合$S \cap \Sigma$是$S \cap U$的若干连通分支的并，因此在$S$中是开集。包含映射$S \cap \Sigma \to \Sigma$是光滑的、单射，且在每个$q$处的微分都是$\mathcal{D}_q$上的恒等映射。因此，它是$S \cap \Sigma$（赋予$S$的结构）到$\Sigma$的一个开子集的微分同胚。映射$f \colon W \to \Sigma$是光滑的，因为它的坐标分量$x^1 \circ f, \dots, x^k \circ f$都是光滑的。所以$f \colon W \to S$是光滑的。
:::

该引理对一般的浸入子流形不成立。@fig:lcor-leaf(b) 给出了一个例子。

## 一个子代数的子群

::: theorem thm:lcor-subgroup (子代数与连通李子群) {lean="none: the proof needs the Frobenius theorem on integral manifolds, which Mathlib does not have"}
设$G$为一个李群，其李代数为$\mathfrak{g}$，设$\mathfrak{h} \subseteq \mathfrak{g}$为一个子代数，设$H$为$G$中由$\exp \mathfrak{h}$生成的子群。

1. $H$具有一个拓扑和光滑结构，使其成为$G$的一个连通李子群，其李代数为$\mathfrak{h}$。
2. 每个以$\mathfrak{h}$为李代数的$G$的连通李子群都是$H$，且具有相同的拓扑和光滑结构。
3. $\mathfrak{h} = \{ X \in \mathfrak{g} : \exp tX \in H \text{ for all } t \in \mathbb{R} \}$.

所以$\mathfrak{h} \mapsto H$是从$\mathfrak{g}$的子代数到$G$的连通李子群的双射。
:::

计划是把$\exp$在一小块$\mathfrak{h}$上当作坐标图使用，再用左平移移动这个坐标图。第二章的乘积$X * Y$给出过渡映射。它是一系列括号，因此不会超出$\mathfrak{h}$。

::: proof
*第一步：小球。* 在$\mathfrak{g}$上取一个范数，令$B_r$为以$0$为中心、半径为$r$的开球。由@thm:gexp-bch-integral及逆函数定理，存在$r > 0$，使得$\exp$是从$B_r$到$G$的一个开子集的微分同胚，且$X * Y$在$B_r \times B_r$上有定义、光滑，并满足$\exp(X * Y) = \exp X \exp Y$。对$X, Y \in \mathfrak{h}$，元素$X * Y$是$X$与$Y$的括号构成的收敛级数@eq:gexp-dynkin的和。每一项都在$\mathfrak{h}$中，且子空间$\mathfrak{h}$是闭的，所以$X * Y \in \mathfrak{h}$。对$0 < s \le r$，令$V_s = \mathfrak{h} \cap B_s$。

*第二步：坐标图。* 对$a \in H$和$0 < s \le r$，映射$X \mapsto a \exp X$是从$V_s$到$H$的子集$a \exp V_s$的单射。我们取这些映射的逆作为坐标图，并验证@thm:smf-chart-lemma的条件。设$a \exp X_0 = b \exp Y_0$满足$X_0 \in V_s$和$Y_0 \in V_{s'}$。则$b^{-1}a = \exp Y_0 \exp(-X_0)$，并且对$X_0$附近的$X \in \mathfrak{h}$，
$$ a \exp X = b \exp Y_0 \exp(-X_0) \exp X = b \exp\big( Y_0 * ((-X_0) * X) \big) . $$ {#eq:lcor-transition}
这里$(-X_0) * X$接近$0$，因为当$X = X_0$时，它等于$0$。所以$Y = Y_0 * ((-X_0) * X)$有定义，属于$\mathfrak{h}$，光滑地依赖于$X$，并且在$X_0$处等于$Y_0$。因此在$X_0$附近，点$a \exp X$落在$b \exp V_{s'}$中，过渡映射是$X \mapsto Y$。这样就得到了引理的条件1、2和3。

为验证条件5，设$H$中的$x \ne y$。由于$G$是Hausdorff空间且$\exp$连续，存在$s$，使得$x \exp V_s$与$y \exp V_s$不相交。

*第三步：可数多个坐标图就够了。* 设$Q$是$V_r$的可数稠密子集，设$E$是由$\exp Q$生成的子群。它是可数的。我们证明：对每个$h \in H$和每个$\varepsilon > 0$，都存在$d \in E$和$X \in V_\varepsilon$，使得$h = d \exp X$。于是集合$d \exp V_r$（$d \in E$）覆盖$H$，这就是条件4。元素$h$是$m$个元素$\exp Z_i$的乘积，其中$Z_i \in V_r$，因为对每个整数$j \ge 1$都有$\exp Z = (\exp(Z/j))^j$。对$m$用归纳法。当$m = 0$时，取$d = e$和$X = 0$。令$h = h' \exp Z$，其中$h' = d' \exp X'$满足$d' \in E$，且$X'$可以任意小。当$q \in Q$时，有
$$ h = d' \exp q \cdot \exp(-q) \exp X' \exp Z = d' \exp q \, \exp\big( (-q) * (X' * Z) \big) . $$
当$X' \to 0$和$q \to Z$时，最后的表达式趋于$(-Z) * Z = 0$。因此，适当选取$X'$和$q$后，它属于$V_\varepsilon$，且$d' \exp q \in E$。

所以$H$是一个维度为$\dim \mathfrak{h}$的流形。

*第四步：$H$是连通李子群。* 在坐标图中，包含映射$H \to G$在$V_s$上是$X \mapsto a \exp X$。它是浸入，在$e$处的微分是$\mathfrak{h} \subseteq \mathfrak{g}$。对$Z \in \mathfrak{h}$，由@thm:gliea-ad得$\operatorname{Ad}(\exp Z) = e^{\operatorname{ad} Z}$，而该映射把$\mathfrak{h}$映到自身。所以对每个$b \in H$，有$\operatorname{Ad}(b)\mathfrak{h} = \mathfrak{h}$。当$X, Y \in \mathfrak{h}$很小时，这给出
$$ a \exp X \cdot b \exp Y = ab \exp\big( (\operatorname{Ad}(b^{-1})X) * Y \big) , \qquad (a \exp X)^{-1} = a^{-1} \exp(-\operatorname{Ad}(a)X) . $$
所以，在$H$上，乘积在每个点对$(a, b)$附近是光滑的，逆映射在每个$a$附近也是光滑的。对$Z \in \mathfrak{h}$，曲线$t \mapsto \exp tZ$在$H$中是连续的：在$t_0$附近它是$\exp(t_0Z)\exp((t - t_0)Z)$，这在某个坐标图中是一条直线。因此$t \mapsto \exp tZ_1 \cdots \exp tZ_m$是$H$中从$e$到$\exp Z_1 \cdots \exp Z_m$的一条路径，所以$H$是连通的。

*第5步：第二部分。* 设$H'$是一个连通李子群，其李代数为$\mathfrak{h}$。包含映射$H' \to G$是一个同态，其微分为$\mathfrak{h} \subseteq \mathfrak{g}$，因此$H'$的指数映射是$\exp$在$\mathfrak{h}$上的限制（@thm:lgp-homomorphism）。它的像生成$H'$，因为$H'$是连通的（@lem:lgp-generated）。所以$H' = H$作为群同构。在$0$附近，映射$\exp$是$e$处两种结构的坐标图。因此恒等映射$H \to H'$及其逆映射在$e$附近是光滑的。由于它们是同态，所以它们处处光滑。

*第6步：第3部分。* 若$X \in \mathfrak{h}$，则对一切$t$都有$\exp tX \in H$。反之，设对一切$t$都有$\exp tX \in H$。若$\mathfrak{h} = 0$，则$H = \{e\}$且$X = 0$。若$\mathfrak{h} \ne 0$，则$H$是$\mathcal{D}^{\mathfrak{h}}$的一个积分子流形。由@lem:lcor-leaf可知，曲线$t \mapsto \exp tX$作为映入$H$的映射是光滑的。因此它在$0$处的速度，即$X$，位于$T_eH = \mathfrak{h}$中。

根据第1部分，映射$\mathfrak{h} \mapsto H$被定义；根据第2部分，它是满射；根据第3部分，它是单射。
:::

证明不需要$\mathcal{D}^{\mathfrak{h}}$的叶子，但却找出了它们。各余类$xH$是连通的积分子流形，并且它们铺满$G$。设$S$是另一个连通的积分子流形，且$q \in S \cap xH$。由@lem:lcor-leaf证明的第3步可知，在$q$附近，$S$和$xH$都是同一切片的开子集。因此对每个$x$，$S \cap xH$在$S$中是开集。这些集合互不相交，而$S$是连通的，所以$S$位于同一个余类中。因此$H$是经过$e$的叶子。

::: example ex:lcor-subgroups (三个子群)
1\. 在环面$\mathbb{R}^2/\mathbb{Z}^2$中，维数为$1$的子代数就是$\mathbb{R}^2$中的直线。直线$\mathbb{R}(1, a)$给出子群$\{(t, at)\}$。当$a$为有理数时，它是圆；当$a$为无理数时，它是稠密的，并且以自身的拓扑同胚于$\mathbb{R}$。

2\. 在$SO(3)$中，$\mathfrak{so}(3)$的元素是$\mathbb{R}^3$中的向量，带有叉积运算（@prop:lgp-so3-cross）。平面不是子代数：张成该平面的两个向量的叉积垂直于该平面。因此$SO(3)$没有维数为$2$的李子群。它的连通李子群是$\{I\}$、绕一个轴的旋转以及$SO(3)$。

3\. 在$\mathfrak{su}(2) \oplus \mathfrak{su}(2)$中，各对$(X, X)$构成一个子代数。它对应的群是$SU(2) \times SU(2)$中的$\{(q, q)\}$。
:::

::: pitfall pit:lcor-closed (子群不必是封闭的)
该定理对每个子代数给出一个子群，但它可能是稠密的。对$\mathfrak{h}$作为李代数作任何检验，都无法判断$H$是否闭。因为$\mathbb{R}^2$中的直线作为李代数都是同构的。若$H$不闭，则$H$的开集不是那些形如$H \cap O$、其中$O$是$G$的开集的集合。
:::

::: check chk:lcor-subgroups
1. $GL(n, \mathbb{R})$的哪个连通李子群对应于子代数$\mathfrak{sl}(n, \mathbb{R})$？
2. 设$\mathfrak{h}_1 \subseteq \mathfrak{h}_2$是$\mathfrak{g}$的子代数。比较群$H_1$和$H_2$。
3. @thm:lcor-subgroup的证明在哪里用到$\mathfrak{h}$对括号运算封闭？
:::
