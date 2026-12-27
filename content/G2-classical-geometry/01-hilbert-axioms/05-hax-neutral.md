---
title: 中性几何
---

**中性几何**研究的是在每个希尔伯特平面中都成立的定理。它不用任何关于平行线的公理，所以它的定理在欧几里得平面中成立，在第10、11章的双曲平面中也成立。从@sec:hax-incidence到@sec:hax-congruence的所有内容都是中性几何。本节要讨论的是：中性几何离欧几里得的角和$180^\circ$还有多远。

## 度量

要把三角形的角相加，就需要数。希尔伯特平面有一条性质，使我们能用数来度量线段。

::: definition def:hax-archimedes (阿基米德公理)
**阿基米德公理**指出：对于任意两条线段$AB$和$CD$，都存在一个具有下述性质的自然数$n$。在从$A$出发、经过$B$的射线上，依次截取$n$条与$CD$全等的线段；最后一个端点落在$B$之外。
:::

::: lean def:hax-archimedes
:::

对于角，我们固定用度来度量。希尔伯特平面上的角度量给每个角指定一个位于$(0, 180)$中的实数，使得：

- 全等的角有相同的度量；
- 如果$D$在$\angle BAC$的内部，那么$\angle BAC$的度量等于$\angle BAD$与$\angle DAC$的度量之和；
- 补角的度数之和为$180$，因此直角的度数为$90$；
- 对于$(0, 180)$中的每个数$x$，以及每条射线和该射线所在直线的每一侧，都存在该侧上以该射线为一边的某个角，其度量为$x$。

我们用角的名称表示角的度量。平面$\mathbb{R}^2$有角度量（@sec:hax-cartesian）。@exr:hax-non-archimedean展示了一个阿基米德公理不成立、并且没有角度量的希尔伯特平面。在本节余下部分，我们都在有角度量的希尔伯特平面中讨论。三角形的角和是它的三个角的度量之和。由@prop:hax-two-angles可知，三角形任意两个角之和小于$180$。

## 萨奇里-勒让德定理

::: lemma lem:hax-legendre-halving (把一个三角形的角平分) {lean="none: the proof is long and is left to a later pass"}
对于每个三角形$ABC$，都有一个与它的角和相同、且有一个角至多是$A$处的角的一半的三角形。
:::

::: proof
设$M$为$BC$的中点，设$E$为一点，使得$M$在$A$与$E$之间，且满足$ME \cong AM$。角$\angle AMB$和$\angle EMC$是对顶角，所以由SAS可得$AMB \cong EMC$。因此$\angle BAM \cong \angle CEM$，且$\angle ABM \cong \angle ECM$。

现在比较三角形$AEC$的角和三角形$ABC$的角。它在$A$处的角是$\angle CAM$，在$E$处的角与$\angle BAM$全等；这两个角加起来等于三角形$ABC$的角$A$。它在$C$处的角是$\angle ACM + \angle MCE$，因为$M$在$\angle ACE$的内部，而这个角就是$C + B$。所以$AEC$和$ABC$的角和相同。角$A$的两部分$\angle CAM$和$\angle BAM$中，至少有一部分至多是它的一半。
:::

::: theorem thm:hax-saccheri-legendre (萨奇里-勒让德定理) {lean="none: the statement uses a degree measure, which this library has not defined yet"}
在具有角度量的希尔伯特平面中，每个三角形的角和至多为$180$。
:::

::: proof
假设有一个三角形，其角和为$180 + \varepsilon$，其中$\varepsilon > 0$，并且在$A$处有一个角$\alpha$。应用@lem:hax-legendre-halving$n$次。结果得到一个角和为$180 + \varepsilon$、且有一个角至多为$\alpha / 2^n$的三角形。选$n$足够大，使得$\alpha / 2^n < \varepsilon$。那么这个三角形的另外两个角之和大于$180$，这与@prop:hax-two-angles矛盾。
:::

这个定理没有说明角和小于$180$的三角形。在第11章的圆盘中，每个三角形都有这样的角和；而在第7章的球面上（球面不是希尔伯特平面），每个三角形的角和都大于$180$。

## 萨奇里四边形

::: definition def:hax-saccheri (萨奇里四边形)
一个**萨奇里四边形**$ABCD$由四个点构成，其中$\angle DAB$和$\angle ABC$是直角，$AD \cong BC$，且$C$和$D$位于直线$AB$的同侧。线段$AB$是它的底边，线段$CD$是它的顶边，点$C$和$D$处的角是它的顶角。
:::

::: lean def:hax-saccheri
:::

吉罗拉莫·萨奇里于1733年研究了这些图形 [@saccheri1733]。顶角全等（@exr:hax-summit-angles）。萨奇里提出了三种假设：顶角是直角、钝角或锐角。@fig:hax-saccheri展示了这三种情形。在中性几何中，钝角情形不可能（@exr:hax-summit-obtuse），而另外两种情形分别导出欧几里得平面和双曲平面。

::: figure fig:hax-saccheri {fig=g2-hax-saccheri width=1}
萨奇里四边形。(a) 在平面中，它是矩形：顶角是直角。(b) 在第11章的圆盘中，各边是圆弧，顶角是锐角。(c) 在球面上，底边在赤道上，两腰在经线上，顶角是钝角。
:::

## 平行公理的等价命题

如果两个三角形的三对对应角都全等，这两个三角形就相似。四个角都是直角的四边形叫矩形。下一个定理要用到中性几何中的一个事实，这里我们不证明：如果一个三角形的角和为$180$，那么每个三角形的角和都为$180$[@hartshorne2000，第7章]。

::: theorem thm:hax-parallel-equivalents (平行公设的等价命题) {lean="none: the statement uses a degree measure, which this library has not defined yet"}
在带有度量的希尔伯特平面中，这些命题是等价的。

1. 平行公设成立。
2. 每个三角形的角和为$180$。
3. 有一个矩形。
4. 有两个相似但不全等的三角形。
:::

::: proof
由(1)推出(2)。设$ABC$为一个三角形。根据@prop:hax-alternate-angles，过$C$、并在$AC$的背离$B$的一侧与$AC$成与$\angle CAB$全等的角的直线$m$平行于直线$AB$。过$C$、在$BC$的背离$A$的一侧与$BC$成与$\angle CBA$全等的角的直线也是如此。根据普莱费尔公理，这些直线是同一条直线$m$。在$C$处，$m$、线段$CA$、线段$CB$和$m$之间的三个角又恰好构成一个平角。它们分别与三角形的角$A$、$C$和$B$全等，因此角度和为$180$。

(2) 推出 (1)。设$\ell$为一条直线，$P$为不在其上的一个点，$Q$为从$P$向$\ell$所作垂线的垂足。由@prop:hax-alternate-angles，过$P$且垂直于$PQ$的直线$m$与$\ell$平行。设$n$为过$P$的另一条直线。若$n$就是直线$PQ$，则它与$\ell$相交。否则，$n$与从$P$经$Q$出发的射线在直线$PQ$的一侧成角$\theta < 90$。设$R_1$为$\ell$上位于该侧且满足$Q R_1 \cong Q P$的点。对$k \ge 1$，设$R_{k+1}$为$\ell$上满足「$R_k$在$Q$与$R_{k+1}$之间」且$R_k R_{k+1} \cong R_k P$的点。我们证明$\angle Q P R_k = 90 - 90/2^k$。对$k = 1$，三角形$P Q R_1$是以$Q$为直角的等腰三角形，所以由(2)，它的另两个角都是$45$。若结论对$k$成立，则由(2)，三角形$P Q R_k$在$R_k$处有角$90/2^k$。所以等腰三角形$P R_k R_{k+1}$在$R_k$处有角$180 - 90/2^k$，由(2)和@thm:hax-isosceles，它的另两个角各为$90/2^{k+1}$。因此$\angle Q P R_{k+1} = 90 - 90/2^k + 90/2^{k+1} = 90 - 90/2^{k+1}$。选取$k$，使$90 - 90/2^k > \theta$成立。则$n$的射线位于$\angle Q P R_k$内部，由@thm:hax-crossbar，它与线段$Q R_k$相交。所以，过$P$且不同于$m$的每条直线都与$\ell$相交。

(2) 和 (3) 由 @exr:hax-rectangle等价。

(1) 推出 (4)。设$ABC$为一个三角形，$M$为$AB$的中点。设$k$为过$M$且平行于$BC$的直线。由三角形$ABC$的帕施公理，$k$与$AC$交于点$N$。同第一步一样，由 Playfair 公理，三角形$AMN$在$M$和$N$处的角分别与$ABC$在$B$和$C$处的角全等。所以这两个三角形相似。它们不全等，因为$AM$是$AB$的一部分，而 C1 不允许$AM \cong AB$。

(4)蕴含(2)。设$ABC$与$DEF$相似但不全等。若$AB \cong DE$，则由角边角（ASA）知它们全等；所以没有一对对应边全等。在从$A$出发经过$B$的射线上取$B'$，使$AB' \cong DE$；在从$A$出发经过$C$的射线上取$C'$，使$AC' \cong DF$。由边角边（SAS），$AB'C' \cong DEF$，所以三角形$AB'C'$有与$ABC$相同的角。假设$B'$在$A$与$B$之间；另一种情形只需交换这两个三角形，同理。若$C$在$A$与$C'$之间，则线段$B'C'$与$BC$交于一点$X$，三角形$B B' X$在$B'$处的角为$180 - B$，在$B$处的角为$B$，这与@prop:hax-two-angles矛盾。所以$C'$在$A$与$C$之间。四边形$B'BCC'$的四个角是$180 - B$、$B$、$C$和$180 - C$，它们的和是$360$。一条对角线把它分成两个三角形，由@thm:hax-saccheri-legendre，每个三角形的内角和至多为$180$。所以两者的内角和都是$180$，从而每个三角形都是如此。
:::

所以在具有角度度量的中立几何中，平行公设是关于一个三角形的陈述。萨奇里和勒让德[@legendre1794]都希望从其他公理中证明它，他们在过程中各自证明了中立几何中的若干真命题。

::: check chk:hax-neutral
1. 一个三角形在$A$和$B$处的角分别为$40$和$75$。在带角度度量的希尔伯特平面中，关于$C$处的角，你能说什么？
2. 在@lem:hax-legendre-halving中，从一个角分别为$60$、$60$、$60$的三角形出发。三角形$AEC$在$\mathbb{R}^2$中的角度是多少？
3. 为什么@thm:hax-saccheri-legendre的证明需要角度的度量取实数值？
:::
