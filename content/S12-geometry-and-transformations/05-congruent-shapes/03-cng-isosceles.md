---
title: 等腰三角形与垂直平分线
---

等腰三角形有两条相等的边。沿对称轴把其中一条边折过去，底部的两个角会重合。SAS判定法把这个折叠变成证明。

## 底角

::: theorem thm:cng-base-angles (等腰三角形的底角)
在三角形$ABC$中，若$AB = AC$，则$B$处的角等于$C$处的角。
:::

证明将三角形与其自身以另一种顺序进行比较。@fig:cng-isosceles展示了同一个三角形两次：一次作为$ABC$，一次作为$ACB$。

::: figure fig:cng-isosceles {fig=s12-cng-isosceles width=0.55}
（a）三角形$ABC$，其中$AB = AC$。（b）同一个三角形，写成$ACB$。两种读法有两条边和它们的夹角分别相同。
:::

::: proof
比较三角形$ABC$和三角形$ACB$。它们的三个顶点相同，只是$B$和$C$的位置互换了。我们有
$$
AB = AC, \qquad AC = AB, \qquad \angle BAC = \angle CAB.
$$
所以两种读法有两条边和它们的夹角分别相同。由@thm:cng-sas得$ABC \cong ACB$。由@prop:cng-parts可知对应角相等。第一种读法中$B$处的角对应第二种读法中$C$处的角。所以$\angle B = \angle C$。
:::

这个证明很简短，但初次阅读时可能会令人惊讶。没有画出第二个三角形。证明中的关键步骤是沿着对称轴翻转，这将$B$变为$C$，并将$C$变为$B$。

逆命题也成立。这里使用的是ASA判定方法。

::: theorem thm:cng-base-angles-converse (相等的底角对应相等的边)
在三角形$ABC$中，若$\angle B = \angle C$，则边$AB$和$AC$相等。
:::

::: proof
再次比较$ABC$和$ACB$。我们有
$$
\angle B = \angle C, \qquad BC = CB, \qquad \angle C = \angle B.
$$
两个读数在一边及该边两端的两个角上一致。由@thm:cng-asa，$ABC \cong ACB$。第一个读数中的边$AB$对应第二个读数中的边$AC$，所以$AB = AC$。
:::

三条边都相等的三角形，从三个角度看都是等腰三角形。所以由@thm:cng-base-angles可知它的三个角相等。由@thm:cng-base-angles-converse可知，三个角都相等的三角形有三条相等的边。

::: pitfall pit:cng-base-angles (哪些角是底角？)
底角位于第三边（底边）的两端，而不是两条相等边的交点处。在三角形$PQR$中，若$PQ = QR$，则两条相等的边交于$Q$，所以底边是$PR$，相等的角在$P$和$R$处。先找两条相等边的交点，再看另外两个顶点。
:::

## 垂直平分线

在第三章中，我们没有证明就使用了@prop:ruc-equidistant。它说：点$P$在线段$AB$的垂直平分线上，当且仅当$PA = PB$。现在我们来证明两个方向。@fig:cng-equidistant画出了证明中的三角形。

::: figure fig:cng-equidistant {fig=s12-cng-equidistant width=0.5}
点$P$在线段$AB$的垂直平分线上，且$M$是线段$AB$的中点。三角形$PMA$与三角形$PMB$全等，所以$PA = PB$。
:::

::: theorem thm:cng-equidistant (等距点)
设线段$AB$，其中心为$M$。

1. 如果$P$位于$AB$的垂直平分线上，则$PA = PB$。
2. 如果$PA = PB$，那么$P$在线段$AB$的垂直平分线上。
:::

::: proof
第一部分。如果$P = M$，那么$PA = MA = MB = PB$。如果$P \ne M$，比较三角形$PMA$和$PMB$。它们有公共边$PM$，且$MA = MB$。$M$处的角都是直角，因为直线$PM$垂直于$AB$。由@thm:cng-sas得$PMA \cong PMB$，所以$PA = PB$。

第二部分。设$PA = PB$。如果$P = M$，那么$P$在垂直平分线上。点$P$不可能在直线$AB$上的其他位置。线段外的点离一端比离另一端近，线段上除$M$以外的点也是如此。

因此设$P$在直线$AB$外。三角形$PAB$是等腰三角形，因为$PA = PB$，所以由@thm:cng-base-angles得$\angle A = \angle B$。于是三角形$PMA$和$PMB$满足$PA = PB$、$\angle A = \angle B$和$MA = MB$。由@thm:cng-sas得$PMA \cong PMB$。所以角$PMA$和$PMB$相等。它们又是直线$AB$上相邻的两个角，合起来是$180^\circ$。因此它们都等于$90^\circ$，直线$PM$垂直于$AB$，垂足是$M$。由@prop:apl-one-perpendicular可知，过一点垂直于一条直线的直线只有一条，即垂直平分线。所以$P$在它上面。
:::

利用@thm:cng-equidistant，第三章中垂直平分线的作图现在已经证明。同样，@prop:mov-find-centre也已证明，它通过两个点及其像点求出旋转中心。

::: example ex:cng-isosceles-angle (等腰三角形中的一个角)
在三角形$ABC$中，$AB = AC$，且$\angle A = 40^\circ$。求$\angle B$。

第一步：由@thm:cng-base-angles，得$\angle B = \angle C$。

第二步：三角形的内角和为$180^\circ$，依据@thm:asum-triangle-sum。因此$2\,\angle B = 180^\circ - 40^\circ = 140^\circ$。

第3步。所以 $\angle B = 70^\circ$。
:::

::: check chk:cng-isosceles
1. 在三角形$KLM$中，$\angle L = \angle M = 55^\circ$，且$KL = 6$。$KM$有多长？
2. 点$P$满足$PA = PB = 5$，$M$是线段$AB$的中点。角$PMA$是多少？
3. 在@thm:cng-base-angles的证明中，哪一步把第一种读法变成第二种读法？
:::
