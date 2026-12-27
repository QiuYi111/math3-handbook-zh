---
title: 离散等距变换群
---

取一个地板，由边长为$1$的正方形瓷砖铺成，黑白相间，像棋盘一样。把地板映到自身且保持颜色的所有等距变换构成一个群。平移$(1, 0)$不在其中，因为它把每块黑瓷砖移到白瓷砖上。平移$(1, 1)$在其中，绕一块瓷砖中心旋转四分之一周也在其中。这个群很大，但不算太大：地板上的任一点映到每个圆盘内都只有有限多个点。本节给这类群的各个组成部分命名。

由@thm:ipl-affine，我们把每个等距变换写成$g(x) = Ax + b$，其中$A$在$O(2)$中。矩阵$A$是$g$的线性部分。对两个等距变换，有规则
$$g g'(x) = A(A'x + b') + b = AA'x + (Ab' + b)$$
显示$gg'$的线性部分是$AA'$。

::: definition def:wpg-discrete (离散的等距变换群)
$E(2)$的子群$G$称为**离散等距变换群**，如果对每个点$P$和每个圆盘$D$，满足$g \in G$的点$g(P)$中，只有有限多个落在$D$内。
:::

::: lean def:wpg-discrete
:::

有限群@thm:ipl-leonardo是离散的。棋盘群是离散的。设$X$是一块瓷砖，$P$在它上面。群中的每个$g$都把$X$映到一块瓷砖上，而与圆盘$D$相交的瓷砖只有有限多块。把$X$映到同一块给定瓷砖上的等距变换至多有八个：先取正方形的一个对称，再取两块瓷砖间的一个映射。所以只有有限多个点$g(P)$落在$D$内。反例是关于$O$的所有旋转构成的群。$(1, 0)$的像填满整个单位圆。另一个反例是由$\tau_{(1, 0)}$和$\tau_{(\sqrt{2}, 0)}$生成的群：当$m, n$取遍$\mathbb{Z}$时，数$m + n\sqrt{2}$可以任意接近$0$。所以以$O$为中心、半径为$1$的圆盘里有无穷多个$O$的像。

::: definition def:wpg-translation-subgroup (平移子群)
设$G$是$E(2)$的子群。$G$的**平移子群**是$G$中所有平移构成的集合$T$。这些平移的向量构成集合$\Lambda = \{\mathbf{v} : \tau_{\mathbf{v}} \in G\}$。
:::

::: lean def:wpg-translation-subgroup
:::

由于$\tau_{\mathbf{v}} \tau_{\mathbf{w}} = \tau_{\mathbf{v} + \mathbf{w}}$，映射$\mathbf{v} \mapsto \tau_{\mathbf{v}}$是加法群$\Lambda$到$T$的同构。对于棋盘，$\Lambda$是$\mathbb{Z}^2$中$(m, n)$且$m + n$为偶数的元素构成的集合。

::: definition def:wpg-point-group (点群)
设$G$是$E(2)$的一个子群。$G$的**点群**是集合$G_0$，它由$G$中各元素的线性部分构成。
:::

::: lean def:wpg-point-group
:::

::: proposition prop:wpg-exact-sequence (点群是商群)
设$G$是$E(2)$的一个子群。映射$p \colon G \to O(2)$将每个元素映射到其线性部分是一个同态。它的像为$G_0$，它的核为$T$。因此$T$是$G$的正规子群，$G_0$是$O(2)$的子群，且$G/T \cong G_0$。
:::

::: proof
上面的规则$p(gg') = AA' = p(g)p(g')$说明$p$是一个同态。由定义，它的像是$G_0$。一个等距变换$x \mapsto Ax + b$的线性部分为$I$，当且仅当它是平移，所以核是$T$。同态的核是正规子群，像是子群，再用第一同构定理（@thm:hom-first-isomorphism），就得到$G/T \cong G_0$。
:::

::: lean prop:wpg-exact-sequence
:::

所以$G$是陪集$gT$的并，每个矩阵$A$∈$G_0$对应一个陪集。每个陪集由所有形如$x \mapsto Ax + b + \mathbf{v}$的变换组成，其中$\mathbf{v}$∈$\Lambda$，而$b$固定不变。如果$G_0$是有限群，那么$G$由$T$和每个矩阵$G_0$各取一个元素生成。

::: proposition prop:wpg-point-group-acts (点群保持平移。)
设$G$是$E(2)$的子群。若$A \in G_0$且$\mathbf{v} \in \Lambda$，则$A\mathbf{v} \in \Lambda$。所以$G_0$的每个矩阵都把$\Lambda$映到$\Lambda$上。
:::

::: proof
设$g$在$G$中的线性部分为$A$。由@prop:ipl-conjugation，$g \tau_{\mathbf{v}} g^{-1} = \tau_{A\mathbf{v}}$属于$G$。所以$A\mathbf{v} \in \Lambda$。于是$A \Lambda \subseteq \Lambda$和$A^{-1}\Lambda \subseteq \Lambda$，因为$A^{-1}$也在$G_0$中，所以$A\Lambda = \Lambda$。
:::

::: lean prop:wpg-point-group-acts
:::

现在用@def:wpg-discrete的条件。在$T$下，$O$的像是$\Lambda$的点，所以对离散的$G$，每个圆盘只包含有限多个$\Lambda$中的向量。

::: lemma lem:wpg-discrete-translations (向量的离散群) {lean="none: the proof is long and is left to a later pass"}
设$\Lambda$是$\mathbb{R}^2$的子群，且每个圆盘只包含$\Lambda$的有限多个点。则以下情况恰好有一种成立：

1. $\Lambda = \{0\}$;
2. $\Lambda = \mathbb{Z}\mathbf{u}$，其中向量$\mathbf{u} \ne 0$；
3. $\Lambda = \mathbb{Z}\mathbf{u} + \mathbb{Z}\mathbf{v}$，其中两个线性无关的向量为$\mathbf{u}$和$\mathbf{v}$。
:::

::: proof
设$\Lambda \ne \{0\}$。以$O$为中心、包含$\Lambda$中一个非零向量的圆盘，只包含有限多个非零向量，所以$\Lambda$中有长度最短的非零向量$\mathbf{u}$。

首先假设$\Lambda$在直线$\mathbb{R}\mathbf{u}$上。设$\mathbf{w} = t\mathbf{u}$在$\Lambda$中，将$t = k + r$以$k$在$\mathbb{Z}$和$0 \le r < 1$的形式写出。则$r\mathbf{u} = \mathbf{w} - k\mathbf{u}$在$\Lambda$中，且比$\mathbf{u}$短，所以$r = 0$。这得到情况2。

否则，在不属于$\mathbb{R}\mathbf{u}$的$\Lambda$的向量中，取一个长度最小的向量$\mathbf{v}$。则$\lVert \mathbf{u} \rVert \le \lVert \mathbf{v} \rVert$。设$\mathbf{w}$在$\Lambda$中，且将$\mathbf{w} = s\mathbf{u} + t\mathbf{v}$表示为。设$m$和$n$分别为最接近$s$和$t$的整数，使得$a = s - m$和$b = t - n$满足$|a|, |b| \le 1/2$。向量$\mathbf{w}' = a\mathbf{u} + b\mathbf{v} = \mathbf{w} - m\mathbf{u} - n\mathbf{v}$在$\Lambda$中。若$b \ne 0$，则$\mathbf{w}'$不在$\mathbb{R}\mathbf{u}$上，且
$$\lVert \mathbf{w}' \rVert \le |a| \lVert \mathbf{u} \rVert + |b| \lVert \mathbf{v} \rVert \le \lVert \mathbf{v} \rVert.$$
两步中的相等都需要$|a| = |b| = 1/2$和$a\mathbf{u}$，$b\mathbf{v}$在一个方向上成立，但对于独立的$\mathbf{u}$和$\mathbf{v}$这并不成立。因此$\mathbf{w}'$比$\mathbf{v}$短，与$\mathbf{v}$的选择矛盾。故得$b = 0$，进而$\lVert \mathbf{w}' \rVert \le \lVert \mathbf{u} \rVert / 2$推出$a = 0$。所以$\mathbf{w} = m\mathbf{u} + n\mathbf{v}$，属于情况3。三种情况彼此互斥，因为它们分别覆盖了维数为$0$、$1$和$2$的子空间。
:::

这个引理将离散群分为三类。具有$\Lambda = \{0\}$的群包含@thm:ipl-leonardo的有限群；事实上它们都是有限群，但这一点我们并不需要。具有$\Lambda = \mathbb{Z}\mathbf{u}$的群是边界的对称群，见@sec:wpg-frieze。具有两个独立平移的群是墙纸的对称群，从@sec:wpg-lattices开始。

::: example ex:wpg-chessboard (棋盘)
我们求得棋盘上的$\Lambda$和$G_0$，当$m + n$为偶数时，瓷砖$[m, m + 1] \times [n, n + 1]$为黑色。由$(a, b)$进行的平移仅在$a$和$b$为整数时将瓷砖映射到瓷砖上，并且当$a + b$为偶数时能保持颜色不变。因此$\Lambda = \mathbb{Z}(1, 1) + \mathbb{Z}(1, -1)$。以瓷砖中心$(1/2, 1/2)$为中心的四分之一旋转以及关于直线$x = 1/2$的反射都能保持地板和颜色不变。它们的线性部分$R_{\pi/2}$和$S_{\pi/2}$生成了正方形的二面体群$D_4$。由于$G_0$的矩阵会将$\Lambda$的最短向量$(\pm 1, \pm 1)$映射到自身，因此不可能有其他矩阵出现。所以$G_0 = D_4$。
:::

::: pitfall pit:wpg-point-group-not-subgroup
点群是一组矩阵，一般而言它不是$G$的子群。@fig:wpg-friezes的第二边界存在平移反射，因此其点群包含一个反射矩阵。但没有反射能将图案映射到自身。点群记录镜面方向和滑移轴方向，而不记录它们的具体位置。
:::

::: check chk:wpg-discrete
1. 所有平移 $\tau_{(t, 0)}$（其中 $t$ 为实数）组成的群是离散群吗？
2. 群$G$包含$g(x) = -x + (1, 0)$和$\tau_{(2, 0)}$。求$g \tau_{(2, 0)} g^{-1}$。
3. 对于棋盘，绕角落$(0, 0)$的半转属于$G$吗？平移$\tau_{(2, 0)}$属于吗？
:::
