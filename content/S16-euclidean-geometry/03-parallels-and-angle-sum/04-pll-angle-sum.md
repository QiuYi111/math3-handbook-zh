---
title: 三角形的角和
---

现在可以证明开头的定理了。证明就是S12第2章的证明，但现在每一步都有来自公理的理由，也能看出公理6在哪里起作用。

::: theorem thm:pll-angle-sum (三角形的角和)
一个三角形的三个角加起来等于$180^\circ$。
:::

@fig:pll-angle-sum体现了这一思路：过对面的顶点作一条与一边平行的直线。

::: figure fig:pll-angle-sum {fig=s16-pll-angle-sum width=0.57}
过$C$的直线$DE$与$AB$平行。由内错角可得，$C$处的角分别等于三角形的角$\alpha$和$\beta$，它们与$\gamma$一起构成$C$处的平角。
:::

::: proof
设$ABC$是一个三角形，在$A$、$B$、$C$处的角分别是$\alpha$、$\beta$和$\gamma$。设$DE$是过$C$且平行于$AB$的直线，$D$和$B$在直线$AC$的两侧，$E$和$A$在直线$BC$的两侧（@fig:pll-angle-sum）。

| 命题 | 原因 |
| --- | --- |
| 1. 存在一条过$C$且平行于$AB$的直线$DE$ | @cor:pll-parallel-exists |
| 2. $\angle DCA = \alpha$ | 平行线$DE$和$AB$被截线$AC$所截的内错角，@thm:pll-parallel-alternate |
| 3. $\angle ECB = \beta$ | 被截线$BC$所截的内错角，@thm:pll-parallel-alternate |
| 4. $\angle DCA + \angle ACB + \angle BCE = 180^\circ$ | $D$、$C$、$E$共线；角的加法与邻补角，@def:prf-axiom-protractor |
| 5. $\alpha + \gamma + \beta = 180^\circ$ | 2, 3 和 4 |

第4步利用$A$和$B$位于直线$DE$的同一侧，因为线段$AB$不与平行线$DE$相交。因此，射线$CA$和$CB$将平角$DCE$分成三部分。
:::

公理6仅在第2步和第3步通过@thm:pll-parallel-alternate出现。第1步无需新增公理：平行线已由@cor:pll-parallel-exists存在。

第一个推论是关于外角的S12命题。将其与@thm:pll-exterior-inequality中的不等式比较：现在我们知道了确切的大小。

::: corollary cor:pll-exterior-angle (外角定理)
三角形的一个外角等于其两个不相邻的内角之和。
:::

::: proof
设$\angle ACD$为三角形$ABC$中$C$点的外角。由@eq:pll-linear-pair知，$\angle ACD = 180^\circ - \angle ACB$。由@thm:pll-angle-sum知，$180^\circ - \angle ACB = \angle A + \angle B$。
:::

@fig:pll-exterior-angle展示了另一种证明，它不用内角和。$CE$平行于$BA$，把外角分成一个与$\alpha$相等的角（内错角）和一个与$\beta$相等的角（同位角）。

::: figure fig:pll-exterior-angle {fig=s16-pll-exterior-angle width=0.57}
直线$CE$平行于$BA$。它把外角$\angle ACD$分成$\angle ACE = \alpha$（内错角）和$\angle ECD = \beta$（同位角）。
:::

由角的和可以得到一系列结论，我们在以后的每一章中都会用到它们。

::: corollary cor:pll-angle-facts (由三角形的内角和得出的结论)
（a）直角三角形的两个锐角之和为$90^\circ$。

（b）等边三角形的每个角是$60^\circ$。

如果一个三角形的两个角等于另一个三角形的两个角，那么第三个角也相等。

（d）在有一个角$\theta$位于两相等边之间的等腰三角形中，每个底角是$90^\circ - \frac{\theta}{2}$。
:::

::: proof
(a) 若$\angle C = 90^\circ$，则$\angle A + \angle B = 180^\circ - 90^\circ = 90^\circ$。(b) 等边三角形的三条边都可以作为底边，所以它是以每条边为底的等腰三角形；由@thm:cgr-base-angles，三个角都相等，每个角是$180^\circ \div 3 = 60^\circ$。(c) 每个三角形的第三个角等于$180^\circ$减去另外两个角之和，而这两个和相等，因此第三个角相等。(d) 由@thm:cgr-base-angles，两个底角相等，所以每个底角是$\frac{1}{2}(180^\circ - \theta)$。
:::

::: example ex:pll-algebra-angles
在一个三角形中，三个角分别是$x + 10^\circ$、$2x$和$3x - 40^\circ$。由@thm:pll-angle-sum得$6x - 30^\circ = 180^\circ$，所以$x = 35^\circ$，三个角分别是$45^\circ$、$70^\circ$和$65^\circ$。验证：$45 + 70 + 65 = 180$。
:::

::: example ex:pll-exterior-use
三角形$ABC$在$C$处的外角是$130^\circ$，且$\angle A = 2\angle B$。由@cor:pll-exterior-angle，$\angle A + \angle B = 130^\circ$，所以$3\angle B = 130^\circ$。于是$\angle B = 43\tfrac{1}{3}^\circ$，$\angle A = 86\tfrac{2}{3}^\circ$，并且$\angle ACB = 180^\circ - 130^\circ = 50^\circ$。
:::

::: example ex:pll-bisector-angle
在三角形中，$ABC$，$\angle A = 70^\circ$和$\angle B = 50^\circ$。角$C$的平分线交$AB$于$D$。我们求$\angle ADC$。首先$\angle C = 180^\circ - 70^\circ - 50^\circ = 60^\circ$，因此$\angle ACD = 30^\circ$。在三角形$ADC$中，$\angle ADC = 180^\circ - 70^\circ - 30^\circ = 80^\circ$。验证一下，$\angle BDC$是三角形$ADC$的外角，所以它等于$70^\circ + 30^\circ = 100^\circ$，且确实等于$80^\circ + 100^\circ = 180^\circ$。
:::

::: pitfall pit:pll-circular (循环论证)
这是一个“角的和”的证明。“根据外角定理，$\angle ACD = \angle A + \angle B$。将$\angle ACB$加到等式两边：$180^\circ = \angle A + \angle B + \angle ACB$。”每一步都是正确的，但外角定理是在@cor:pll-exterior-angle中由角的和证明的。因此，这个证明使用了它所要证明的内容，@pit:prf-circular存在错误。只有当外角定理有其自身的证明时，这个证明才是有效的，例如@fig:pll-exterior-angle中的证明。引用定理时，请检查该定理的证明是否使用了你正在证明的陈述。
:::

::: remark rem:pll-sum-and-axiom (角的和与公理6)
角的和需要第六条公理，从某种意义上说，它就是第六条公理。仅凭前五条公理，可以证明每一个三角形的角和至多为$180^\circ$。还可以证明，如果一个三角形的角和恰好等于$180^\circ$，那么所有三角形的角和都相等，从而第六条公理成立。因此，开篇提到的高斯山中三角形恰是检验该公理的一个恰当例子。@exr:pll-saccheri和@exr:pll-legendre为这一理论迈出了第一步。
:::

::: check chk:pll-angle-sum
1. 一个三角形的两个角是$38^\circ$和$57^\circ$。求第三个角以及三个外角。
2. 一个直角三角形有一个角为$24^\circ$。求另一个锐角。
3. 证明@thm:pll-angle-sum的过程中，哪些步骤使用了公理6？
4. 一个等腰三角形能否有底角为$90^\circ$？给出两个不同的理由。
:::
