---
title: 链接：亏格与光滑曲面
---

G3用光滑工具按亏格对$\mathbb{R}^3$中的紧致曲面进行分类。本节将该定理与@thm:cw-classification比较。本卷其余部分不依赖该定理。

## 亏格、柄与词 {#sec:cw-link-genus link=G3}

在G3的意义下，$\mathbb{R}^3$中的紧致连通曲面$S$是@sec:cw-surfaces意义下的闭曲面。作为$\mathbb{R}^3$的子空间，它是豪斯多夫的，且第二可数；它的坐标图使它局部欧几里得。G3用光滑曲线三角形（@def:ggb-triangulation）对它进行三角剖分，而@thm:ggb-triangulations-exist表明这样的三角剖分存在。这是@thm:cw-rado的光滑形式。

G3意义下的三角剖分是@def:cw-polygon-word意义下的词族。给每条边赋一个字母和一个方向，然后沿每个三角形的边界读出它的三条边。每条边恰好属于两个三角形，因此每个字母出现两次。设$W$为该词族。这些三角形是带有三条边的闭圆盘，它们粘合起来形成连续双射$X_W \to S$。从紧致空间到豪斯多夫空间的连续双射是同胚，所以$X_W \cong S$。@def:ggb-triangulation的条件2使该三角剖分是严格的，如@fig:cw-triangulation前一段所述。

G3研究带有高斯映射$\mathbf{N}$的可定向曲面。让每个三角形沿其正向边界定向。G3表明，两个共边的三角形沿该边方向相反。因此，$W$的每个字母一次以指数$+1$出现，一次以指数$-1$出现，且$W$可定向。$\mathbb{R}^3$中的紧致曲面总是可定向的[@samelson1969]。由@cor:cw-distinct-surfaces可知，$S$同胚于$S^2$或某个$M_g$。曲面$N_h$不会出现在$\mathbb{R}^3$中。由于这个原因，@fig:cw-surface-list的图（e）把克莱因瓶画成一条穿过自身的管状曲面。

这两卷书用同一个数度量曲面。G3对光滑三角剖分定义了$\chi(S) = V - E + F$（@def:ggb-euler-characteristic），而@thm:ggb-chi-invariant表明它不依赖于三角剖分，也不依赖于微分同胚。由于$X_W \cong S$，G3中的数就是$\chi(W)$，@cor:cw-distinct-surfaces称之为$\chi(S)$。G3指出，$\chi(S)$在仅仅连续的同胚下也不变，并把证明留给本卷。@cor:cw-distinct-surfaces给出了这个证明。它不需要同调：对于可定向的$S$，$\pi_1(S)$的阿贝尔化的秩为$2 - \chi(S)$。

G3 用柄定义亏格（@def:ggb-genus）。曲面$S$的亏格为$g$，如果它含有$g$个互不相交的柄，去掉这些柄后剩下一个有$2g$个洞的球面。@prop:ggb-genus-chi表明这样的$S$满足$\chi(S) = 2 - 2g$。所以 G3 的亏格是$M_g$在@sec:cw-classification中的亏格$g$，而$\mathbb{R}^3$中亏格为$g$的曲面同胚于$M_g$。G3 还证明了每加一个柄在$\chi$中花费$2$，使用一个由六个三角形组成的管。用文字说就是@prop:cw-sum-words：块$c d c^{-1} d^{-1}$增加两个字母而不增加顶点类，所以$\chi$减少$2$。

@thm:ggb-classification证明的比本卷多。它给出的是微分同胚，比同胚更强。由@cor:cw-distinct-surfaces可知，$\mathbb{R}^3$中亏格相同的两个曲面同胚。要把这个同胚做成光滑的，需要曲面光滑结构的理论，而两卷书都没有讲这个理论。反过来，@thm:cw-classification涵盖所有闭曲面，包括不光滑的曲面和不在$\mathbb{R}^3$中的曲面。

@fig:ggb-seven-vertex中的七顶点环面就是@fig:cw-triangulation的三角剖分。两者都使用三角形$\{ i, i + 1, i + 3 \}$和$\{ i, i + 2, i + 3 \}$，模$7$。G3把它们画在三角格的一个带状区域上，@fig:cw-triangulation把它们画在正方形$a b a^{-1} b^{-1}$上。由@exr:ggb-rado1925可知，它的顶点数$7$是环面的严格三角剖分中最少的。
