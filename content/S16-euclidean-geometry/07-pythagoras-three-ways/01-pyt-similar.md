---
title: 相似三角形的证明
---

本章中，$ABC$是直角在$C$的三角形。它的两条直角边是$a = BC$和$b = CA$，斜边是$c = AB$。每条边用小写字母表示，对应该边所对的顶点。

::: theorem thm:pyt-similar (毕达哥拉斯)
在直角在$C$的三角形$ABC$中，
$$ a^2 + b^2 = c^2 . $$ {#eq:pyt-main}
:::

第一个证明是从直角顶点作高。它将三角形分成两个较小的三角形，这两个小三角形都与整个三角形相似。在使用这个方法之前，我们必须知道高的垂足位于何处。

::: lemma lem:pyt-foot-between (垂足落在斜边上)
设$H$是点$C$到直线$AB$的垂线的垂足。则$H$位于$A$和$B$之间，所以$AH + HB = AB$。
:::

::: proof
$A$和$B$处的角是锐角，因为它们相加等于$90^\circ$（@cor:pll-angle-facts）。先看$H \ne A$：如果$H = A$，则三角形$ABC$在$A$和$C$处都是直角，这两个角相加已经是$180^\circ$。同理$H \ne B$。现在假设$A$位于$H$和$B$之间。那么$\angle CAH$和$\angle CAB$互为邻补角，所以$\angle CAH = 180^\circ - \angle CAB$是钝角。但三角形$CAH$在$H$处有一个直角，它的内角和会超过$180^\circ$。所以$A$不在$H$和$B$之间，同理$B$也不在$H$和$A$之间。因此$H$在$A$和$B$之间（@cor:prf-one-between）。
:::

在@fig:pyt-similar(a)中，记高为$h = CH$，斜边的两段为$p = BH$和$q = AH$。由@lem:pyt-foot-between得$p + q = c$。

::: figure fig:pyt-similar {fig=s16-pyt-similar width=0.95}
(a) 高$CH$把直角三角形$ABC$分成三角形$ACH$和$CBH$。斜边的两段是$q = AH$和$p = BH$。(b) 三角形$ACH$和$CBH$，分开画出。同色的记号表示相等的角：每个小三角形都有$ABC$的两个锐角。
:::

::: proof (由@thm:pyt-similar)
三角形$ACH$和$ABC$在$H$和$C$处是直角，并且共用$A$处的角。由 AA 判定（@thm:smr-aa），它们相似，对应关系为$A \to A$、$H \to C$、$C \to B$。对应边成同一比（@def:smr-similar），所以
$$ \frac{AH}{AC} = \frac{AC}{AB}, \quad\text{that is,}\quad b^2 = q \cdot c . $$
同理，三角形$BCH$和$BAC$在$H$和$C$处是直角，并且共用$B$处的角。它们相似，对应关系为$B \to B$、$H \to C$、$C \to A$，所以$BH / BC = BC / BA$，即$a^2 = p \cdot c$。把两个等式相加，并使用$p + q = c$：
$$ a^2 + b^2 = p \cdot c + q \cdot c = (p + q) \cdot c = c \cdot c = c^2 . $$
:::

这就是@ex:smr-altitude所准备好的证明。它之所以简短，是因为第 6 章做了困难的部分：AA 判定依赖于截线定理。这个证明不只是给出定理，还给出两个等式$a^2 = pc$和$b^2 = qc$，并由两个小三角形推出第三个等式。

::: theorem thm:pyt-altitude (斜边上的高)
设$CH$为直角三角形$ABC$向斜边所作的高，其中$h = CH$、$p = BH$和$q = AH$。则
$$ h^2 = p \cdot q, \qquad a^2 = p \cdot c, \qquad b^2 = q \cdot c . $$
:::

::: proof
最后两个等式在@thm:pyt-similar的证明中。对于第一个等式，比较两个小三角形$AHC$和$CHB$。它们都在$H$处是直角。在直角三角形$AHC$中，$\angle ACH = 90^\circ - \angle A$（@cor:pll-angle-facts）。在直角三角形$ABC$中，$\angle B = 90^\circ - \angle A$也成立。所以$\angle ACH = \angle CBH$，由 AA 判定，两个三角形相似，对应关系为$A \to C$、$H \to H$、$C \to B$。于是$AH / CH = CH / BH$，即$h^2 = q \cdot p$。
:::

等式$h^2 = pq$说明$h$是$p$和$q$的比例中项。同理，$a$是$p$和$c$的比例中项，$b$是$q$和$c$的比例中项。欧几里得在《几何原本》第 VI 卷中用第一个事实作两条已知长度$p$和$q$的比例中项 [@heath1908]。把它们首尾相接放在一条直线上，在$H$处的垂线上找点$C$，使它对$AB$所张的角是直角。第 8 章说明$C$在以$AB$为直径的圆上。

::: example ex:pyt-numbers (由其中两条边求其余各边)
一个直角三角形的两条直角边分别为$a = 15$厘米和$b = 20$厘米。由@thm:pyt-similar，$c^2 = 225 + 400 = 625$，所以$c = 25$。由@thm:pyt-altitude，$p = a^2 / c = 225 / 25 = 9$，$q = b^2 / c = 400 / 25 = 16$。于是$h^2 = pq = 144$，所以$h = 12$。用面积检验：两直角边乘积的一半是$\tfrac12 \cdot 15 \cdot 20 = 150$，斜边与高的乘积的一半是$\tfrac12 \cdot 25 \cdot 12 = 150$。一般地，$ab = ch$，因为两者都等于三角形面积的两倍。
:::

::: example ex:pyt-leg (求一条未知的直角边)
一个直角三角形的斜边是 13 厘米，一条直角边是 5 厘米。另一条直角边$x$满足$5^2 + x^2 = 13^2$，所以$x^2 = 169 - 25 = 144$，$x = 12$厘米。长度为正，所以取正根。
:::

::: pitfall pit:pyt-which-side (把边用错了的平方)
等式的方程为$a^2 + b^2 = c^2$，它成立的条件是$c$为斜边，即直角所对的边。如果有学生把@ex:pyt-leg理解成“两条边是 5 和 13，所以第三条边是$\sqrt{5^2 + 13^2} = \sqrt{194}$”，那就是把 13 当成了一条直角边。使用这个定理之前，先找出直角，并指出它所对的边。斜边是最长的边（@cor:iso-longest-side），所以求出的直角边总比斜边短。
:::

::: remark rem:pyt-parallel (平行公理在哪里起作用)
勾股定理的每个证明都需要平行公理（@def:pll-axiom-parallel）。上面的证明通过 AA 判定用到它，而 AA 判定需要内角和；也通过截线定理用到它。没有这个公理，定理就不成立。在球面上，把大圆当作直线，取北极和赤道上的两个点，两点之间沿赤道的距离是赤道的四分之一。它们构成的三角形有三个直角和三条相等的边，所以$a^2 + b^2 = 2c^2$，而不是$c^2$。第 3 章已经说明，公理 1 到 5 不能证明内角和，也不能证明勾股定理。
:::

::: check chk:pyt-similar
1. 一个直角三角形的两条直角边分别是 6 厘米和 8 厘米。求斜边、斜边上的高，以及斜边被高分成的两段。
2. 在一个直角三角形中，斜边上的高把它分成 1 厘米和 4 厘米两段。求这条高。
3. 为什么从直角向斜边作高，垂足不可能落在斜边之外？
:::
