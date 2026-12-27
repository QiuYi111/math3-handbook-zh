---
title: 墙纸群及其点群
---

@fig:wpg-opening中的图案沿着两个独立方向重复。它的群是离散的，其平移向量构成一个正方格。由@prop:wpg-point-group-acts可知，其点群中的每个矩阵都把该格映到自身。本节利用这一事实来找出所有可能的点群。

::: definition def:wpg-wallpaper-group (墙纸群)
**墙纸群**是$E(2)$的一个离散子群$G$，它的平移子群含有两个线性无关的平移向量。
:::

::: lean def:wpg-wallpaper-group
:::

设$G$是一个墙纸群。$O$在$T$作用下的轨道是集合$\Lambda$，所以每个圆盘中只含有$\Lambda$的有限多个向量。由@lem:wpg-discrete-translations可知，$\Lambda$是一个平面格，即$G$的格。@ex:wpg-chessboard中棋盘格的群是墙纸群。饰带群不是墙纸群，因为它的平移向量都在同一条直线上。@thm:ipl-leonardo的有限群也不是墙纸群。

::: theorem thm:wpg-ten-point-groups (十种点群) {lean="none: the proof is long and is left to a later pass"}
设$G$是一个墙纸群，格为$\Lambda$。

1. 点群$G_0$是有限群。它是循环群$C_n$，或是阶为$2n$的二面体群$D_n$，其中$n \in \{1, 2, 3, 4, 6\}$。
2. 如果$G_0$具有阶为$3$或$6$的旋转，那么$\Lambda$是六角的。如果$G_0$具有阶为$4$的旋转，那么$\Lambda$是方的。如果$G_0$含有反射，那么$\Lambda$不是斜的。
:::

::: proof
由@prop:wpg-point-group-acts，$G_0 \subseteq H(\Lambda)$；由@thm:wpg-five-lattices，$H(\Lambda)$是$C_2$、$D_2$、$D_4$和$D_6$之一。所以$G_0$是$O(2)$的有限子群。它的元素是固定$O$的等距变换，因此由@thm:ipl-leonardo可知，它是循环群，由某个阶为$n$的旋转生成，或是含$n$个旋转的二面体群。$G_0$中的旋转保持$\Lambda$不变，所以由@thm:wpg-crystallographic可知，$n$是$1$、$2$、$3$、$4$或$6$。这证明了（1）。对于（2），看@thm:wpg-five-lattices的表。只有$D_6$有阶为$3$和$6$的旋转，只有$D_4$有阶为$4$的旋转，而$C_2$没有反射。
:::

十个群$C_1$、$C_2$、$C_3$、$C_4$、$C_6$、$D_1$、$D_2$、$D_3$、$D_4$和$D_6$是平面的[crystallographic point groups]{.idx}。@fig:wpg-point-groups把其中每一个都画成了一个玫瑰图案的对称群。这十个群都会出现。对于适当类型的格$\Lambda$，由$T = \{\tau_{\mathbf{v}} : \mathbf{v} \in \Lambda\}$和$G_0$生成的群的 point group 为$G_0$。但不同的墙纸群可以有相同的 point group。@sec:wpg-seventeen中的群 pm 和 pg 的 point group 都为$D_1$，且格都是矩形格。

::: figure fig:wpg-point-groups {fig=g2-wpg-point-groups width=1}
十个点群，每个都是同一面小旗的复制品组成的玫瑰图案的对称群。第一行是循环群$C_1$、$C_2$、$C_3$、$C_4$和$C_6$。第二行是二面体群$D_1$、$D_2$、$D_3$、$D_4$和$D_6$。
:::

这样由$T$和$G_0$构成的群是最简单的群。对于这些群，每个$G_0$矩阵的元素都固定一个点。

::: definition def:wpg-symmorphic (对称群)
墙纸群$G$是**对称的**，如果存在一点$P$，使得$G_0$中的每个$A$，都对应$G$中一个以$A$为线性部分、并且固定$P$的元素。
:::

::: lean def:wpg-symmorphic
:::

::: proposition prop:wpg-symmorphic-split (对称群分解)
设$G$是对称的，点$P$如定义中所述，并设$G_P$是$P$的稳定子。那么$p$把$G_P$同构地映到$G_0$上，而$G$是半直积$T \rtimes G_P$。
:::

::: proof
固定$P$且线性部分为$I$的等距变换是恒等变换，所以$p$在$G_P$上是单射。由定义，它映到$G_0$上。设$g \in G$，并设$h \in G_P$有相同的线性部分。那么$p(gh^{-1}) = I$，所以$gh^{-1} \in T$且$g \in T G_P$。另外$T \cap G_P = \{1\}$，因为平移若有不动点就是恒等变换；又由@prop:wpg-exact-sequence，$T$是正规子群。所以由@def:sdp-semidirect，$G = T \rtimes G_P$。
:::

::: lean prop:wpg-symmorphic-split
:::

::: example ex:wpg-symmorphic (对称与非对称)
棋盘格的群是对称的。正方形的中心$P$被该正方形的八个对称保持不动，每个矩阵$D_4$对应一个。现在设$G$由$\tau_{(1, 0)}$、$\tau_{(0, 1)}$以及滑动反射$g(x, y) = (-x, y + 1/2)$生成。它的点群是$D_1 = \{I, S_{\pi/2}\}$，格是$\mathbb{Z}^2$，因为$g^2 = \tau_{(0, 1)}$。每个矩阵为$S_{\pi/2}$的元素都形如$(x, y) \mapsto (-x + m, y + n + 1/2)$，其中$m$和$n$是整数。它把每个点竖直移动$n + 1/2 \ne 0$，所以没有不动点。因此$G$不是对称的。
:::

这个例子中的群是pg。在@sec:wpg-seventeen中我们发现，十七个墙纸群中恰好有四个不是对称的：pg、pmg、pgg 和 p4g。

::: pitfall pit:wpg-symmorphic-mirror
有镜面的群未必是对称的。@fig:wpg-opening中的群 p4g 有镜面和四分之一转，但没有镜面经过四分之一转的中心。所以没有一个点同时被某个矩阵为$R_{\pi/2}$的元素固定，又被某个具有反射矩阵的元素固定。要证明一个群是对称的，要找到一个点，能同时对$G_0$中所有矩阵都适用。
:::

::: check chk:wpg-wallpaper
1. 一个墙纸群的点群能否有$10$个元素？
2. 一个墙纸群的点群是 $C_4$。它的晶格类型是什么？
3. 设$G$由$\tau_{(1, 0)}$、$\tau_{(0, 1)}$和半周旋转$x \mapsto -x$生成。$G$是等晶型群吗？
:::
