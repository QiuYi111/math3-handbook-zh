---
title: 超滤子与紧致性
---

在 F3 中，集合$X$上的超滤子$\mathcal{U}$是这样的滤子：对每个$A \subseteq X$（@def:club-ultrafilter），它包含$A$或$X \setminus A$。它等同于极大滤子；并且，对于它包含的每一个并集，它都包含该并集的一部分，$A \cup B \in \mathcal{U}$从而给出$A \in \mathcal{U}$或$B \in \mathcal{U}$（@prop:club-ultrafilter-char）。由归纳法可知，若$X = A_1 \cup \dots \cup A_k$，则$\mathcal{U}$包含某个$A_i$。借助选择公理和佐恩引理，每个滤子都包含在一个超滤子中（@thm:club-ultrafilter-exists）。点$a$处的主超滤子，就是由满足$a$的集合组成的集合族。它收敛于$a$，因为$a$的每个邻域都满足$a$。@fig:fil-ultrafilter展示了超滤子所作的选择。

::: figure fig:fil-ultrafilter {fig=g1-fil-ultrafilter width=1.0}
一个在正方形上的超滤子$\mathcal{U}$在每次将正方形分成两部分时，取其中一边。（a）它取左半部分。（b）它取圆盘的外部。（c）它取下半部分。（d）它所选取的三个集合交于一个$\mathcal{U}$，该集合非空。
:::

## 超滤子收敛于它的各个聚点

::: lemma lem:fil-ultra-cluster (超滤子的聚点)
超滤子收敛于它的每个聚点。
:::

::: proof
设$x$是$\mathcal{U}$的一个聚点，设$N$是$x$的一个邻域。若$N \notin \mathcal{U}$，则$X \setminus N \in \mathcal{U}$，且$N$不与该邻域相交。这是错误的，所以$N \in \mathcal{U}$，且$\mathcal{U} \to x$。
:::

::: lean lem:fil-ultra-cluster
:::

::: proposition prop:fil-image-ultrafilter (超滤子的图像)
设$f \colon X \to Y$是一个映射，$\mathcal{U}$是$X$上的一个超滤子。则$f(\mathcal{U})$是$Y$上的一个超滤子。
:::

::: lean prop:fil-image-ultrafilter
:::

证明见@exr:fil-image-ultra。第九章在把乘积空间投影到各个因子上时，会用到这个事实。

与超滤子相对应的网有一个名称。

::: definition def:fil-universal-net (普遍网)
$X$中的网称为**普遍网**，如果对每个$A \subseteq X$，它最终在$A$中，或最终在$X \setminus A$中。
:::

::: lean def:fil-universal-net
:::

一个网是普遍网，当且仅当它的尾滤子是超滤子，因为尾滤子由该网最终所在的集合组成。从某个指标起恒定的网是普遍网。普遍序列从某个指标起恒定（@exr:fil-universal-sequence），所以普遍网需要更大的指标集。由@lem:fil-ultra-cluster和@thm:fil-nets-filters第1部分可知，普遍网收敛于它的每个聚点。J. L. Kelley 于1950年证明了每个网都有普遍子网[@kelley1950conv]；@exr:fil-universal-subnet给出了证明，其中取一个包含尾滤子的超滤子。

## 紧致性

紧致性要求每一个开覆盖都有一个有限子覆盖。用滤子来表达时，它变成一个关于极限的陈述。

::: theorem thm:fil-compact-ultrafilters (用滤子刻画紧致性)
对空间$X$，以下陈述等价。

1. $X$是紧集。
2. $X$上的每个滤子都有聚点。
3. $X$上的每个超滤子都收敛。
:::

::: proof
(1) 推出 (2)。设$\mathcal{F}$是$X$上的滤子。满足$A \in \mathcal{F}$的闭集$\overline{A}$具有有限交性质，因为$\overline{A_1} \cap \dots \cap \overline{A_k}$包含$\mathcal{F}$的成员$A_1 \cap \dots \cap A_k$，所以非空。由@thm:tcpt-fip知，存在点$x$属于每个$\overline{A}$，它是$\mathcal{F}$的聚点。

(2) 推出 (3)。超滤子有聚点，由@lem:fil-ultra-cluster知它收敛于该聚点。

(3) 推出 (1)。这就是@exr:fil-compact-proof。它从具有有限交性质的闭集族出发，把该族生成的滤子扩张为超滤子。
:::

::: lean thm:fil-compact-ultrafilters
:::

从（3）到（1）的步骤使用了超滤子的存在性，因而需要选择公理。从（1）到（3）的步骤不需要选择公理。

*正方形是紧的。* 陈述3给出了$[0, 1]^2$是紧集的证明。设$\mathcal{U}$是正方形上的超滤子。把正方形分成四个边长为$\tfrac12$的小正方形，每个小正方形含左边和下边，不含右边和上边，但在$[0, 1]^2$的外边界上例外。这四部分互不相交，且覆盖整个正方形，所以恰有一个属于$\mathcal{U}$。用同样的方法把属于超滤子的小正方形再分成四个，如此继续。被选小正方形的闭包是嵌套的闭集，边长为$2^{-k}$，所以交于一点$x$。若$\sqrt{2} \cdot 2^{-k} < r$，则球$B(x, r)$包含每次选出的小正方形，所以它属于$\mathcal{U}$，并且$\mathcal{U} \to x$。@fig:fil-compact展示了四个步骤。

::: figure fig:fil-compact {fig=g1-fil-compact width=0.6}
$[0, 1]^2$上的超滤子$\mathcal{U}$每一步从四个小正方形中选一个。边长为$\tfrac12$、$\tfrac14$、$\tfrac18$、$\tfrac1{16}$的被选正方形用较深颜色画出。它们收拢到一点$x$，$\mathcal{U}$收敛于$x$。
:::

证明用了两个事实：正方形可以分成有限多小块；嵌套的闭正方形有公共点。这两个事实正是N3中“完备且完全有界的度量空间是紧致的”这一定理的两部分。第九章用超滤子证明紧空间的乘积仍是紧的，而@exr:fil-product-convergence给出了第一步。

::: theorem thm:fil-compact-nets (用网刻画紧致性)
空间$X$是紧致的，当且仅当$X$中的每个网都有收敛子网。
:::

::: proof
设$X$是紧集，$(x_d)$是$X$中的网。由@thm:fil-compact-ultrafilters可知，它的尾滤子有聚点$x$。由@thm:fil-nets-filters第1部分可知，$x$是该网的聚点，@thm:fil-cluster-subnet给出了收敛于$x$的子网。

反过来，设每个网都有收敛子网，$\mathcal{F}$是$X$上的滤子。以$\mathcal{F}$结尾的网有收敛子网，所以由@thm:fil-cluster-subnet可知它有聚点$x$。由@thm:fil-nets-filters第1、2部分可知，$x$是$\mathcal{F}$的聚点。所以每个滤子都有聚点，由@thm:fil-compact-ultrafilters可知$X$是紧集。
:::

::: lean thm:fil-compact-nets
:::

与@prop:tcpt-omega-one比较：空间$[0, \omega_1)$是序列紧的，但不是紧的。其中每个序列都有收敛子列，但网$(\alpha)_{\alpha < \omega_1}$在$[0, \omega_1)$中没有聚点。对每个$\beta < \omega_1$，$\beta$的邻域$[0, \beta + 1)$都不包含满足$\alpha > \beta$的$x_\alpha$。因此该网没有收敛子网。

## 布尔代数的超滤子 {#sec:fil-link-f2 link=F2}

$X$的子集构成布尔代数$\mathcal{P}(X)$，运算为并、交与补。$X$上的滤子是该代数中的滤子，$X$上的超滤子是其中的超滤子。F2证明了斯通定理：每个布尔代数$B$都同构于其超滤子集合上的一个集代数。斯通表示把$b$送到$b$所在的超滤子组成的集合。这些集合构成超滤子集上某个拓扑的基。在此拓扑下，超滤子集是紧致豪斯多夫空间，即$B$的斯通空间。在其中，集合$\{ \mathcal{U} : b \in \mathcal{U} \}$既开又闭。当$B = \mathcal{P}(\mathbb{N})$时，斯通空间就是$\mathbb{N}$上超滤子的空间$\beta \mathbb{N}$，第九章将它构造为$\mathbb{N}$的紧化。

::: check chk:fil-ultrafilters
1. 设$\mathcal{U}$是$\mathbb{N}$上的非主超滤子，把$\mathbb{N}$看作$\mathbb{R}$的子空间。$\mathcal{U}$在$\mathbb{R}$中收敛吗？@thm:fil-compact-ultrafilters中哪条陈述对$\mathbb{R}$不成立？
2. 在离散拓扑的空间中，哪些超滤子收敛？
3. 在证明$[0, 1]^2$是紧集时，为何当$\sqrt{2} \cdot 2^{-k} < r$时，$B(x, r)$包含所选的边长为$2^{-k}$的正方形？
:::
