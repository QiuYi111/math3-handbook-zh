---
title: 移动与箭头
---

在一张描图纸上描出三角形$ABC$，把纸片在桌面上平移，不要转动。三角形的每个点都移动了，@fig:same-move显示了$A$、$B$和$C$分别移到了哪里。从$A$到$A'$、从$B$到$B'$、从$C$到$C'$的三条箭头互相平行，长度相同，方向一致。纸上的其他点也一样。所以一条箭头就能说明整个移动：知道$A$移到了哪里，就知道每个点移到了哪里。

::: figure fig:same-move {fig=s23-same-move width=0.7}
一个平面的滑动使每个点沿相同的箭头移动。从$A$、$B$和$C$到它们像点的箭头是平行的、等长的，并且指向相同的方向。
:::

你们在几何里学过这个移动：它就是[平移]{.idx}。平移把平面上的每个点都沿同一方向移动同样的距离。下面三个几何课上学过的关于平移的事实，就是我们用到的全部：

1. 对于任意两个点$A$和$B$，存在且仅存在一个平移，能将$A$移动到$B$。
2. 平移把每条线段移到一条与其平行的线段，且长度相同。
3. 接连做两次平移，仍然是一个平移。

## 有向线段与向量

箭头是带有起点和终点的线段。我们给它命名。

::: definition def:directed-segment (有向线段)
设$A$和$B$为平面内的两点。从$A$到$B$的**有向线段**是线段$AB$，并带有方向：$A$为其起点，$B$为其终点。我们将其画成从$A$指向$B$的箭头。当$A = B$时，该有向线段就是单点$A$。
:::

::: lean def:directed-segment
:::

一个有向线段有起点：它从一个点开始。它所描述的移动没有起点：它作用于整个平面。这种移动我们称之为向量。

::: definition def:vector-of-segment (有向线段的向量)
设$A$和$B$为两点。向量$\overrightarrow{AB}$是平移，将$A$移动到$B$。当这个平移将$C$移动到$D$时，从$A$到$B$和从$C$到$D$的两个有向线段表示相同的向量；则记作$\overrightarrow{AB} = \overrightarrow{CD}$。
:::

::: lean def:vector-of-segment
:::

因此，向量是平面上的一次移动。从每个点到它的像所画出的有向线段，都是这个向量的一种表示，也就是向量的一个[箭头]{.idx}。一个向量有无穷多个箭头，平面上的每个点都对应一个。我们用粗体字母表示向量：$\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$。手写时，在字母上方画一个小箭头，例如$\vec{v}$，或在字母下方画一条线。

将$A$平移到$A$时，没有任何点发生移动。这是一个零向量，记作$\mathbf{0}$，对所有点$A$和$B$都有$\overrightarrow{AA} = \overrightarrow{BB} = \mathbf{0}$。

向量$\mathbf{v}$的[长度]{.idx sub="of a vector"}是它的任意一个箭头的长度；由事实 2 可知，它的所有箭头长度都相同。我们记作$\lVert \mathbf{v} \rVert$。零向量的长度为$0$，其他向量的长度都是正数。

::: example ex:arrows-on-a-grid
@fig:arrows-grid展示了网格点上的四个有向线段。从$A$到$B$移动3步右、2步上，从$C$到$D$也是如此。将$A$移到$B$的平移操作使每个点向右移动3步、向上移动2步，因此也把$C$移到$D$，以及$\overrightarrow{AB} = \overrightarrow{CD}$。两个箭头的长度都是$\sqrt{3^2 + 2^2} = \sqrt{13}$步。

从$E$到$F$你向右移动2格，向上移动3格。这条箭头的长度也是$\sqrt{13}$，但方向不同，所以$\overrightarrow{EF} \ne \overrightarrow{AB}$：相同的长度并不足够。从$G$到$H$你向左移动3格，向下移动2格。这条箭头与$AB$平行且长度相同，但方向相反，所以$\overrightarrow{GH} \ne \overrightarrow{AB}$也成立。
:::

::: figure fig:arrows-grid {fig=s23-arrows-grid width=0.75}
$\overrightarrow{AB} = \overrightarrow{CD}$：同一次移动，画在两个不同的地方。$EF$长度相同，但方向不同；$GH$方向相反。
:::

## 什么时候两条箭头表示相同的向量

在图中，$\overrightarrow{AB} = \overrightarrow{CD}$表示$ABDC$是平行四边形。注意字母的顺序：你从$A$到$B$，再至$D$，然后经由$C$返回。这个平行四边形的对角线是$AD$和$BC$，平行四边形的对角线互相平分。这提供了一个在所有情况下都成立的判别方法，即使四个点共线（@fig:equal-arrows）。

::: figure fig:equal-arrows {fig=s23-equal-arrows width=0.85}
等箭头检验。（a）当$\overrightarrow{AB} = \overrightarrow{CD}$时，平行四边形$ABDC$的两条对角线$AD$和$BC$交于同一中点$M$。（b）在一条直线上同样成立：$AD$和$BC$有相同的中点$M$。
:::

::: proposition prop:equal-arrows-midpoint (相等的箭头与中点)
设点$A$、$B$、$C$和$D$。则$\overrightarrow{AB} = \overrightarrow{CD}$当且仅当线段$AD$和$BC$有相同的中点。
:::

::: proof
设$t$是将$A$平移到$B$的平移变换。我们考虑两种情况。

首先假设四个点不共线。如果$t$移动$C$到$D$，那么$AB$和$CD$是同一平移的箭头，因此它们平行、长度相等且方向相同。如果$C$在直线$AB$上，那么$D$也会在该直线上，因为$t$将直线$AB$沿自身平移。事实并非如此，所以$ABDC$是一个四边形，其对边$AB$和$DC$平行且相等。这样的四边形是平行四边形，其对角线$AD$和$BC$互相平分，因此有相同的中点。反之，假设$AD$和$BC$有相同的中点$M$。那么$A \ne D$、$B \ne C$以及直线$AD$和$BC$互不相同：否则四个点将共线于过$M$的同一直线。一个对角线互相平分的四边形是平行四边形，因此$ABDC$是平行四边形，$CD$与$AB$平行、长度相等且方向相同。平移$t$将$C$移动到该距离和方向上的点，即$D$。

其次，假设四个点共线。在该直线上画一条数轴，设$A$、$B$、$C$和$D$对应的数分别为$a$、$b$、$c$和$d$。平移$t$将直线上的每个点$x$移动到$x + (b - a)$。因此，$t$将$C$移动到$D$当且仅当$d = c + b - a$，即当$a + d = b + c$。两边除以2：这说明$\tfrac{a + d}{2} = \tfrac{b + c}{2}$，所以$AD$和$BC$的中点是同一个点。
:::

::: lean prop:equal-arrows-midpoint
:::

你可以把平行四边形转过来：$ABDC$是平行四边形，当且仅当$ACDB$是它是平行四边形。用向量说，$\overrightarrow{AB} = \overrightarrow{CD}$当且仅当$\overrightarrow{AC} = \overrightarrow{BD}$。命题也证明了这一点，因为两种说法都表示$AD$和$BC$有相同的中点。

下一个事实说明，你可以从任意一点画出一个向量，其终点是固定的。

::: proposition prop:arrow-from-any-point (每一点画一条箭头)
设$\mathbf{v}$为一个向量，设$P$为一个点。则存在唯一的点$Q$满足$\overrightarrow{PQ} = \mathbf{v}$。
:::

::: proof
向量$\mathbf{v}$是一个平移。设$Q$是$P$在此平移下的像。向量$\overrightarrow{PQ}$是将$P$移到$Q$的平移，由事实1可知这样的平移唯一，因此$\overrightarrow{PQ} = \mathbf{v}$。若也满足$\overrightarrow{PR} = \mathbf{v}$，则$\mathbf{v}$将$P$移到$R$；一个平移只能将$P$移到一个点，因此$R = Q$。
:::

::: lean prop:arrow-from-any-point
:::

我们说$\mathbf{v}$把$P$移到$Q$，或者说从$P$画出$\mathbf{v}$。

::: pitfall pit:vector-has-no-place (一个向量没有位置)
一个点有位置，但没有方向。一个向量有方向和长度，却没有位置。问题“向量$\mathbf{v}$在哪儿？”没有答案；问题“$\mathbf{v}$把点$P$移到哪儿？”有且只有一个答案。在@fig:arrows-grid中，从$A$到$B$和从$C$到$D$的两个箭头是两个不同的有向线段，但它们是同一个向量。如果你把$\overrightarrow{AB}$看作“放在$A$处的箭头”，你就不会注意到它也放在$C$处。
:::

::: check chk:moves-and-arrows
1. 在@fig:arrows-grid中，$\overrightarrow{BA} = \overrightarrow{GH}$吗？
2. $ABCD$是一个平行四边形，顶点按此顺序排列。下列哪些是正确的：$\overrightarrow{AB} = \overrightarrow{DC}$、$\overrightarrow{AB} = \overrightarrow{CD}$、$\overrightarrow{AD} = \overrightarrow{BC}$？
3. 线段$PS$和$QR$有相同的中点。哪个向量等于$\overrightarrow{PQ}$？
:::
