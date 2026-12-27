---
title: 内错角相等等价于两直线平行
---

平面上的两条直线没有公共点时称为平行。这是S7中“平行”的含义，也是我们的定义。由@thm:prf-lines-meet-once可知，两条不同的直线或者交于一点，或者没有公共点。所以两条不平行的不同直线恰好交于一点。

我们怎么知道两条直线永不相交？我们无法把它们一直延伸下去看。我们需要一种只在一处就能检验的方法，而这种检验要用到第三条直线。

::: definition def:pll-transversal-angles (截线形成的角)
设$\ell$和$m$为两条直线，第三条直线$t$与$\ell$交于$P$，与$m$交于$Q$，且$P \ne Q$。直线$t$是$\ell$和$m$的一条截线。它在$P$处形成四个角，在$Q$处也形成四个角。

- 两个角，一个在$P$处，一个在$Q$处，如果都位于$\ell$和$m$之间，且在$t$的两侧，就叫内错角。
- 两个角，一个在$P$处，一个在$Q$处，如果它们在$t$的同一侧，就叫同位角。具体地说，$P$处的角与$\ell$的相对位置，和$Q$处的角与$m$的相对位置相同。
- 两个角，一个在$P$处，一个在$Q$处，如果都位于$\ell$和$m$之间，且在$t$的同一侧，就叫同旁内角。
:::

这些名称来自S12第一章，那里用Z形和F形帮助观察。@fig:pll-angle-names展示了一对内错角和一对同位角。定义并不要求$\ell$和$m$平行：在图中它们并不平行。

::: figure fig:pll-angle-names {fig=s16-pll-angle-names width=0.91}
一条截线$t$与两条直线$\ell$和$m$相交，这两条直线在这里不平行。(a) 一对内错角，位于$\ell$与$m$之间，且在$t$的两侧。(b) 一对同位角，在$P$处和$Q$处处于相同的位置。
:::

八个角成对地构成对顶角和邻补角。所以，如果一对内错角相等，其他所有角对也就随之确定。

::: lemma lem:pll-angle-pairs (一对相等，其他几对也相等)
设$t$为$\ell$与$m$的截线。下列陈述等价：每一个都可推出其余。

(a) 有一对内错角相等。

另一对内错角相等。

(c) 每一对对应角都相等。

每一对同旁内角之和为$180^\circ$。
:::

::: proof
记(a)中的两个内错角为$P$处的$\alpha$和$Q$处的$\alpha'$。在$P$处的另一个内错角与$\alpha$构成邻补角，所以由@def:prf-axiom-protractor可知它等于$180^\circ - \alpha$；在$Q$处的另一个内错角等于$180^\circ - \alpha'$。它们相等当且仅当$\alpha = \alpha'$。所以(a)与(b)等价。在$Q$处与$\alpha$对应的角，与$\alpha'$是对顶角，所以由@thm:prf-vertical-angles可知它等于$\alpha'$。因此，这对对应角相等当且仅当$\alpha = \alpha'$。其他各对对应角也用邻补角和对顶角同样处理。最后，在$P$处位于$\alpha'$一侧的同旁内角等于$180^\circ - \alpha$，在$Q$处的另一个等于$\alpha'$。它们的和等于$180^\circ$当且仅当$\alpha = \alpha'$。
:::

现在进行测试。它使用外角不等式，所以只需公理1到公理5。

::: theorem thm:pll-alternate-parallel (内错角相等，两直线平行)
如果一条截线与两条直线相交，形成一对相等的内错角，那么这两条直线平行。
:::

::: proof
我们用反证法。设$t$与$\ell$交于$P$，与$m$交于$Q$，且内错角相等。假设$\ell$与$m$不平行，则它们交于一点$R$，该点在$t$的一侧。@fig:pll-alternate-proof画出三角形$PQR$。设$S$是$m$上、$t$另一侧的一点，使得$Q$在$R$与$S$之间。

角$\angle SQP$是三角形$PQR$在$Q$处的外角，$\angle QPR$是它的一个不相邻内角。这两个角是直线$t$的一对内错角，所以按假设它们相等；或者另一对相等，此时由@lem:pll-angle-pairs知它们也相等。但由@thm:pll-exterior-inequality，$\angle SQP > \angle QPR$。这是矛盾。所以$\ell$和$m$平行。
:::

::: figure fig:pll-alternate-proof {fig=s16-pll-alternate-proof width=0.57}
如果直线$\ell$和$m$交于$R$，那么$Q$处的内错角将是三角形$PQR$的外角，$P$处的内错角将是不相邻内角。它们不可能相等。
:::

由@lem:pll-angle-pairs，该判定有三种形式。

::: corollary cor:pll-corresponding-parallel (平行线的三种判定)
如果一条截线形成一对相等的同位角，或一对相等的内错角，或和为$180^\circ$的一对同旁内角，那么两条直线平行。特别地，垂直于同一条直线的两条不同直线平行。
:::

对于最后一句话，取两条直线都垂直于的那条直线作为截线：同位角都是$90^\circ$。

## 从一点作垂线

@ex:pll-no-two-perpendiculars表明，过直线$\ell$外一点$P$，至多有一条垂直于$\ell$的直线。现在证明这样的直线存在。

::: theorem thm:pll-perpendicular-exists (过一点作一条直线的垂线)
设$\ell$为一条直线，$P$为$\ell$外的一点。过$P$有且只有一条直线与$\ell$垂直。
:::

::: proof
唯一性由@ex:pll-no-two-perpendiculars可知。为证明存在性，在$\ell$上取两点$A$和$B$（@def:prf-axiom-incidence）。@fig:pll-perpendicular展示了作图过程。由@def:prf-axiom-protractor，从$A$出发有一条射线，位于$\ell$的与$P$相反的一侧，它与射线$AB$所成的角为$\angle PAB$。由@def:prf-axiom-ruler，这条射线上有一点$Q$，满足$AQ = AP$。

点$P$和点$Q$位于$\ell$的两侧，所以由@def:prf-axiom-plane，线段$PQ$与$\ell$交于点$F$。若$F = A$，则$\angle PAB$与$\angle QAB$相等，且构成邻补角，所以每个都是$90^\circ$，直线$PA$垂直于$\ell$。若$F \ne A$，则三角形$PAF$和$QAF$有$AP = AQ$、公共边$AF$以及$\angle PAF = \angle QAF$。（若$F$在射线$AB$上，这两个角是作图得到的两个相等角。若$F$在反向射线上，它们就是这两个角的补角，也相等。）由SAS，@def:cgr-axiom-sas，$\triangle PAF \cong \triangle QAF$，所以$\angle PFA = \angle QFA$。这两个角构成邻补角，所以每个都是$90^\circ$。直线$PF$垂直于$\ell$。
:::

::: figure fig:pll-perpendicular {fig=s16-pll-perpendicular width=0.49}
从$P$向$\ell$作垂线。点$Q$在$\ell$的另一侧，满足$AQ = AP$和$\angle QAB = \angle PAB$。线段$PQ$与$\ell$交于$F$，成直角。
:::

点$F$是过点$P$向$\ell$所作垂线的垂足。第四章证明，$PF$是从$P$到$\ell$上各点的线段中最短的。

这两个定理给出了过每一点的平行线。

::: corollary cor:pll-parallel-exists (平行线存在)
设$\ell$为一条直线，$P$为$\ell$外的一点。过$P$至少有一条直线与$\ell$平行。
:::

::: proof
由@thm:pll-perpendicular-exists，设$PF$为从$P$到$\ell$的垂线。由@thm:prf-perpendicular-unique，设$m$为过$P$且垂直于直线$PF$的直线。直线$\ell$和$m$都垂直于$PF$，而且它们不同，因为$P$在$m$上，而不在$\ell$上。由@cor:pll-corresponding-parallel，它们平行。
:::

::: example ex:pll-test-parallel
一条截线与直线$\ell$和$m$相交。它与$\ell$的交点处有一个角是$64^\circ$，与$m$的交点处、同侧的同旁内角是$116^\circ$。由于$64^\circ + 116^\circ = 180^\circ$，由@cor:pll-corresponding-parallel知两直线平行。如果第二个角是$115^\circ$，该判定就说明不了什么，事实上两直线会相交。@sec:pll-postulate证明了这一点。
:::

::: pitfall pit:pll-converse-direction (判定只能单向使用)
@thm:pll-alternate-parallel说：内错角相等，所以两直线平行。它的逆命题说：两直线平行，所以内错角相等。逆命题也成立，但它是另一个命题，公理1到5无法证明它。当证明中使用“两直线平行，所以内错角相等”时，必须引用下一节的@thm:pll-parallel-alternate，它用的是公理6。
:::

::: check chk:pll-alternate
1. 两条直线与一条截线形成的同位角为$81^\circ$和$81^\circ$。这两条直线平行吗？你用哪个结论？
2. 为什么@thm:pll-alternate-parallel的证明需要$t$另一侧的一点$S$？
3. 在@thm:pll-perpendicular-exists的证明中，为什么线段$PQ$与直线$\ell$会相交？
:::
