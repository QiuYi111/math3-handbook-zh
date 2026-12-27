---
title: 添加箭头
---

向东走300米，再向北走400米。你最终距离起点500米，方向在东与北之间。这两段路程合起来构成一次新的位移，根据@sec:moves-and-arrows中的事实3，这次位移仍是一次平移。这就是向量的加法。

::: definition def:vector-sum (两个向量的和)
设$\mathbf{u}$和$\mathbf{v}$为向量。和$\mathbf{u} + \mathbf{v}$是“先$\mathbf{u}$，再$\mathbf{v}$”的平移：它把每个点$P$移到的点是：先用$\mathbf{u}$把$P$移过去，再用$\mathbf{v}$把这个像移过去所到达的点。
:::

::: lean def:vector-sum
:::

定义说的是移动。下一个定理说明它在箭头中是什么意思，这是你每次计算都要用的规则。

::: theorem thm:triangle-rule (三角形法则)
设$A$、$B$和$C$为点。则
$$ \overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}. $$ {#eq:triangle-rule}
:::

::: proof
向量$\overrightarrow{AB}$将$A$移动到$B$，向量$\overrightarrow{BC}$将$B$移动到$C$。因此，先$\overrightarrow{AB}$后$\overrightarrow{BC}$的和将$A$移动到$C$。这个和是一个平移，唯一能将$A$移动到$C$的平移是$\overrightarrow{AC}$。
:::

我们称@eq:triangle-rule为**三角法则**。为了记住它，读一下字母：中间的字母$B$和$B$相遇并消失。画出$\mathbf{u} + \mathbf{v}$时，先画一个长度为$\mathbf{u}$的箭头，然后从该箭头的末端画出$\mathbf{v}$。和向量从第一个箭头的起点指向第二个箭头的终点（即@fig:head-to-tail）。这通常称为“首尾相接”法。

::: figure fig:head-to-tail {fig=s23-head-to-tail width=0.95}
三角形法则分三步。(a) 向量$\mathbf{u}$和$\mathbf{v}$，画在任意位置。(b) 从$\mathbf{u}$的箭头$\overrightarrow{OA}$的末端$A$画出$\mathbf{v}$。(c) 和$\mathbf{u} + \mathbf{v}$从$O$指向$B$。
:::

::: lean thm:triangle-rule
:::

上方的框用证明助手 Lean 的语言写出了三角形法则，它来自本书的库，该库已由计算机检查过。你不需要读它就能继续往下读；如果你想试试，附录“如何阅读 Lean”会解释这些符号。

## 平行四边形法则

向量常常从同一点出发：两个力作用于一个环上，或两个移动从同一位置开始。此时，平行四边形可表示其和。

::: proposition prop:parallelogram-rule (平行四边形法则)
设$O$、$A$和$B$为不共线的点，并设$C$是这样的点，使$OACB$为平行四边形。则
$$ \overrightarrow{OA} + \overrightarrow{OB} = \overrightarrow{OC}. $$
:::

::: proof
平行四边形$OACB$的对角线是$OC$和$AB$，它们有相同的中点。对点$O$、$B$、$A$、$C$应用@prop:equal-arrows-midpoint，可知$\overrightarrow{OB} = \overrightarrow{AC}$。因此，由三角形法则，
$$ \overrightarrow{OA} + \overrightarrow{OB} = \overrightarrow{OA} + \overrightarrow{AC} = \overrightarrow{OC}. $$
:::

::: lean prop:parallelogram-rule
:::

这是**平行四边形法则**：从$O$出发的两个箭头的和，是它们张成的平行四边形从$O$出发的那条对角线（@fig:parallelogram）。图中还显示了第二个事实。沿平行四边形走另一圈，先从$O$到$B$用$\mathbf{v}$，再从$B$到$C$用$\mathbf{u}$，你也会到达$C$。所以$\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$：两次移动的顺序不会改变最终的位置。

::: figure fig:parallelogram {fig=s23-parallelogram width=0.6}
平行四边形法则。两条路径，$\mathbf{u}$然后$\mathbf{v}$，以及$\mathbf{v}$然后$\mathbf{u}$，均从$O$到$C$，因此$\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$是对角线$\overrightarrow{OC}$。
:::

::: example ex:boat-speed
在章节开头，设$\mathbf{b}$为船在静水中一小时的移动：横跨4千米；设$\mathbf{c}$为水流的移动：下游3千米。从$P$出发的两个箭头成直角，所以这个平行四边形是长为4和3的矩形。它的对角线$\mathbf{b} + \mathbf{c}$的长度是$\sqrt{4^2 + 3^2} = 5$。船沿对角线每小时移动5千米，即5千米/小时。
:::

## 加法的法则

数遵循这样的法则，例如$a + b = b + a$。向量遵循同样的法则，因此你可以像计算数一样计算向量。

::: theorem thm:addition-rules (加法的法则)
设$\mathbf{u}$、$\mathbf{v}$和$\mathbf{w}$为向量。则

(a) $\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$;

(b) $(\mathbf{u} + \mathbf{v}) + \mathbf{w} = \mathbf{u} + (\mathbf{v} + \mathbf{w})$;

(c) $\mathbf{u} + \mathbf{0} = \mathbf{u}$.
:::

::: proof
（a）从一点$O$画出$\mathbf{u}$和$\mathbf{v}$，即$\overrightarrow{OA}$和$\overrightarrow{OB}$。如果$O$、$A$和$B$不共线，作平行四边形$OACB$。像证明@prop:parallelogram-rule中那样，$\overrightarrow{AC} = \mathbf{v}$和$\overrightarrow{BC} = \mathbf{u}$，所以由三角形法则，$\mathbf{u} + \mathbf{v} = \overrightarrow{OA} + \overrightarrow{AC} = \overrightarrow{OC}$和$\mathbf{v} + \mathbf{u} = \overrightarrow{OB} + \overrightarrow{BC} = \overrightarrow{OC}$。如果$O$、$A$和$B$共线，则在直线上建立数轴，使$O$在$0$处，$A$在$a$处，$B$在$b$处。于是$\mathbf{u}$把直线上的每个点$x$移到$x + a$，$\mathbf{v}$把它移到$x + b$。无论按哪种顺序，$O$都移到$a + b$，所以两个和都是把$O$移到点$a + b$的平移。

（b）从点$P$作$\mathbf{u}$到$P_1$，再从$P_1$作$\mathbf{v}$到$P_2$，然后从$P_2$作$\mathbf{w}$到$Q$（@fig:three-arrows）。由三角形法则可知，$(\mathbf{u} + \mathbf{v}) + \mathbf{w} = \overrightarrow{PP_2} + \overrightarrow{P_2Q} = \overrightarrow{PQ}$，且$\mathbf{u} + (\mathbf{v} + \mathbf{w}) = \overrightarrow{PP_1} + \overrightarrow{P_1Q} = \overrightarrow{PQ}$。

（c）先做$\mathbf{u}$，再做“什么都不移动”的移动：这就是$\mathbf{u}$。
:::

::: lean thm:addition-rules
:::

::: figure fig:three-arrows {fig=s23-three-arrows width=0.75}
三个箭头首尾相接。(a) 先把前两个看作一组：虚线箭头是$\mathbf{u} + \mathbf{v}$。(b) 把后两个看作一组：虚线箭头是$\mathbf{v} + \mathbf{w}$。两幅图中的和都从$P$指向$Q$。
:::

由于（b），我们可以省略括号，写作$\mathbf{u} + \mathbf{v} + \mathbf{w}$。由于（a）和（b）共同作用，多个向量的和与项的顺序无关。对于一系列箭头路径，三角法则可推广：$\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} = \overrightarrow{AD}$，依此类推，适用于任意步数。

## 相反向量与差向量

从$A$走到$B$再返回，你实际上没有移动。返回这一动作有个名称。

::: definition def:opposite-vector (相反向量)
设$\mathbf{v} = \overrightarrow{AB}$是一个向量。向量$\mathbf{v}$的**相反向量**是$-\mathbf{v} = \overrightarrow{BA}$。对于两个向量$\mathbf{u}$和$\mathbf{v}$，它们的[差]{.idx sub="of two vectors"}是$\mathbf{u} - \mathbf{v} = \mathbf{u} + (-\mathbf{v})$。
:::

::: lean def:opposite-vector
:::

相反向量不依赖于你选哪个箭头。如果$\overrightarrow{AB} = \overrightarrow{CD}$，那么由@prop:equal-arrows-midpoint，$AD$和$BC$有相同的中点；同一个命题对点$B$、$A$、$D$、$C$也成立，由此得出$\overrightarrow{BA} = \overrightarrow{DC}$。由三角形法则，$\mathbf{v} + (-\mathbf{v}) = \overrightarrow{AB} + \overrightarrow{BA} = \overrightarrow{AA} = \mathbf{0}$。

当两个向量从同一点出发时，它们的差也有其自身的图示。

::: proposition prop:difference-from-one-point (同一起点的两个箭头之差)
设$O$、$A$和$B$为点。则
$$ \overrightarrow{OA} - \overrightarrow{OB} = \overrightarrow{BA}. $$ {#eq:difference}
:::

::: proof
由三角形法则及加法法则，$\overrightarrow{BA} = \overrightarrow{BO} + \overrightarrow{OA} = \overrightarrow{OA} + \overrightarrow{BO} = \overrightarrow{OA} + (-\overrightarrow{OB}) = \overrightarrow{OA} - \overrightarrow{OB}$。
:::

::: lean prop:difference-from-one-point
:::

所以$\mathbf{u} - \mathbf{v}$从$\mathbf{v}$的末端延伸到$\mathbf{u}$的末端，当两者均从$O$（@fig:difference）开始。读作：$\mathbf{u} - \mathbf{v}$是你在完成$\mathbf{v}$之后仍需进行的步骤，以到达$\mathbf{u}$的末端，因为$\mathbf{v} + (\mathbf{u} - \mathbf{v}) = \mathbf{u}$。

::: figure fig:difference {fig=s23-difference width=0.5}
当从$O$画出$\mathbf{u}$和$\mathbf{v}$时，差$\mathbf{u} - \mathbf{v}$从$\mathbf{v}$的终点$B$指向$\mathbf{u}$的终点$A$。
:::

::: example ex:closed-path
设$A$、$B$、$C$和$D$为任意四点。则
$$ \overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} + \overrightarrow{DA} = \overrightarrow{AA} = \mathbf{0}. $$
一条路径若回到起点，则其向量和为零向量。这里给出第二个计算过程，逐步进行。为简化$\overrightarrow{AB} - \overrightarrow{CB} + \overrightarrow{CD}$，首先将$-\overrightarrow{CB}$替换为$\overrightarrow{BC}$。然后，该和为$\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} = \overrightarrow{AD}$。
:::

::: pitfall pit:sum-of-lengths (长度不能相加)
$\mathbf{u} + \mathbf{v}$的长度一般不等于各长度的和。在@ex:boat-speed中，两个长度是4和3，和的长度是5，而不是7。三角形法则的三个箭头组成一个三角形，而三角形的一边短于另外两边之和。所以$\lVert \mathbf{u} + \mathbf{v} \rVert \le \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$，等号只在$\mathbf{u}$和$\mathbf{v}$方向相同时成立（或其中一个是$\mathbf{0}$）。
:::

::: pitfall pit:difference-direction (差的方向)
利用$\mathbf{u} = \overrightarrow{OA}$和$\mathbf{v} = \overrightarrow{OB}$，差值$\mathbf{u} - \mathbf{v}$从$B$指向$A$，指向第一个向量的末端。一个常见的错误是画成从$A$到$B$；这条箭头是$\mathbf{v} - \mathbf{u}$。用@eq:difference检验：字母$O$相互抵消，留下$\overrightarrow{BA}$。
:::

::: check chk:adding-arrows
1. 化简 $\overrightarrow{PQ} + \overrightarrow{QR} + \overrightarrow{RP}$。
2. 化简 $\overrightarrow{OB} - \overrightarrow{OA}$。
3. 两个大小分别为 6 N 和 8 N 的力，成直角拉一个圆环。它们的合力有多大？
4. 两个长度分别为 2 和 5 的向量，其和的长度可以是 2 吗？
:::
