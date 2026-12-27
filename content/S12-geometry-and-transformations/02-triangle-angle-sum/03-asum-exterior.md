---
title: 外角
---

画一个三角形$ABC$，把边$BC$延长到$C$之外。这样，在$C$处就出现了一个新的角，它在三角形外面。本节根据$A$和$B$处的两个角，求出这个外角的大小，然后解开星形的谜题。

## 三角形的外角

::: definition def:asum-exterior (外角)
设$ABC$为一个三角形，点$D$位于直线$BC$上，在$C$之外。由边$CA$和延长线$CD$组成的角$\angle ACD$，是三角形在$C$处的**外角**。$A$和$B$处的两个角，是它的两个内角，它们都不与这个外角相邻。
:::

在$C$处的外角与三角形在$C$处的内角，并排摆在直线$BD$上。因此，它们互为补角。每个顶点处都有两个外角，一条边一侧一个，因为两条边都可以延长。这两个外角是对顶角，所以根据@thm:apl-vertically-opposite，它们相等。

::: theorem thm:asum-exterior (外角定理)
三角形的一个外角等于它不相邻的两个内角的和。
:::

::: proof
设三角形的角为$a$、$b$和$c$，设$d$为$C$处的外角，如图@fig:asum-exterior(a)所示。角$c$和角$d$构成一个平角，因此$c + d = 180^\circ$。由@thm:asum-triangle-sum得$a + b + c = 180^\circ$。所以$c + d = a + b + c$，且$d = a + b$。
:::

::: figure fig:asum-exterior {fig=s12-asum-exterior width=0.9}
（a）$C$处的外角$d$等于$a + b$。（b）欧几里得的证明：直线$CE$平行于$BA$。角$a$作为内错角，在$C$处再次出现；角$b$作为同位角出现。
:::

欧几里得在《几何原本》第一卷命题32中同时证明了这个定理和三角形内角和定理[@joyce1996c]。他在外角内部画出平行于$BA$的直线$CE$，如@fig:asum-exterior（b）所示。截线$AC$作为内错角，给出$\angle ACE = a$。截线$BD$作为同位角，给出$\angle ECD = b$。所以立刻得到$d = a + b$，进而得到$a + b + c = d + c = 180^\circ$。

::: corollary cor:asum-exterior-larger (外角更大)
三角形的一个外角，大于与它不相邻的每一个内角。
:::

::: proof
外角是$a + b$。角$a$和角$b$都大于$0^\circ$，所以$a + b$大于$a$，也大于$b$。
:::

::: example ex:asum-exterior-eq (有外角的方程)
（a）$C$处的外角是$130^\circ$，不相邻的两个内角是$x$和$x + 20^\circ$。由@thm:asum-exterior，得$x + (x + 20) = 130$。所以$2x = 110$，$x = 55$。这两个角是$55^\circ$和$75^\circ$。三角形在$C$处的角是$180^\circ - 130^\circ = 50^\circ$。检验：$55 + 75 + 50 = 180$。

(b) 等腰三角形在两腰之间的顶角，它的外角是$110^\circ$。两个底角相等，加起来是$110^\circ$，因此每个底角是$55^\circ$。
:::

::: pitfall pit:asum-wrong-pair (错误的内角)
$C$处的外角，等于$A$处和$B$处两角之和，而不是$C$处的角与另一个角之和。$C$处的角与外角相邻，是它的补角。相加之前，把手指放在外角上，再把离它远的两个角相加。
:::

## 星星的谜题

现在我们回到@fig:asum-opening中的星形。

::: proposition prop:asum-star (星形的尖端)
一笔画出一个五角星，让五条线段中每一条都和另外两条相交。那么五个尖角之和等于$180^\circ$。
:::

::: proof
按顺序把五个尖角命名为$A$、$B$、$C$、$D$和$E$，如@fig:asum-star所示。笔从$A$走到$C$，到$E$，到$B$，到$D$，再回到$A$。设五个尖角为$a$、$b$、$c$、$d$和$e$。线段$EB$与线段$AD$相交于$X$，与线段$AC$相交于$Y$。

看三角形$DXB$。它在$D$和$B$处的角，就是尖角$d$和$b$。角$\angle AXY$夹在边$DX$的延长线$XA$和边$XB$之间。所以它是这个三角形的外角，由@thm:asum-exterior得$\angle AXY = b + d$。

同样地，$\angle AYX$是三角形$CYE$的外角，与它相对的尖角是$c$和$e$。所以$\angle AYX = c + e$。

现在三角形$AXY$的角分别是$a$、$b + d$和$c + e$。由@thm:asum-triangle-sum，得$a + b + c + d + e = 180^\circ$。
:::

::: figure fig:asum-star {fig=s12-asum-star width=0.55}
在阴影三角形$AXY$中，角$x$是三角形$DXB$的外角，所以$x = b + d$。角$y$是三角形$CYE$的外角，所以$y = c + e$。
:::

所以，本画不出尖角之和为$200^\circ$的星形。小金的测量结果是$180^\circ$，现在我们知道原因了。测量值如果是$181^\circ$，就有一度的误差。

::: check chk:asum-exterior
1. 一个外角所对的两个内角是$48^\circ$和$67^\circ$。求这个外角，再求三角形的第三个角。
2. 一个三角形的外角是$90^\circ$。它是哪种三角形？
3. 一个三角形的外角能否是$20^\circ$，如果它所对的一个内角是$35^\circ$？哪一个结论告诉你？
4. 五角星的四个尖角是$40^\circ$、$32^\circ$、$28^\circ$和$45^\circ$。求第五个尖角。
:::
