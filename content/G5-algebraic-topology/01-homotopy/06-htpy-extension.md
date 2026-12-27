---
title: 同伦扩张性质
---

本节证明：图中一条边的坍缩是同伦等价。证明用到（图，边）这一对的一个性质，然后一次坍缩整棵树。

## 这个性质

::: definition def:htpy-hep (同伦扩张性质)
设$A \subseteq X$。若对每个映射$f \colon X \to Y$和每个同伦$H \colon A \times I \to Y$，只要在$A$上有$H_0 = f$，就存在同伦$F \colon X \times I \to Y$满足$F_0 = f$，且在$A \times I$上有$F = H$，则称对$(X, A)$具有**同伦扩张性质**。
:::

因此，如果部分$A$上的同伦的起点已经能延拓，那么该同伦就能延拓为整体的同伦。当$A$是闭集时，集合$X \times \{ 0 \}$和$A \times I$在$X \times I$中都是闭集，由粘贴引理，$f$和$H$拼成它们并集上的一个映射$h$。于是该性质要求把$h$延拓到$X \times I$。

::: lemma lem:htpy-hep-retraction (用收缩映射刻画该性质) {lean="none: this library has not stated it yet"}
设$A$在$X$中是闭集。则$(X, A)$具有同伦扩张性质，当且仅当$X \times \{ 0 \} \cup A \times I$是$X \times I$的收缩核。
:::

::: proof
记$R = X \times \{ 0 \} \cup A \times I$。若$\rho \colon X \times I \to R$是收缩映射，则$F = h \rho$可延拓每个映射$h \colon R \to Y$。反过来，取$Y = R$，对$f(x) = (x, 0)$和$H(a, t) = (a, t)$应用该性质。延拓$F \colon X \times I \to R$在$R$上逐点不动，因此它是收缩映射。
:::

::: theorem thm:htpy-disc-hep (圆盘及其边界) {lean="none: the proof needs an explicit retraction of the cylinder over the disc onto its base and side, and it is long"}
当$n \ge 1$时，对$(D^n, S^{n-1})$具有同伦扩张性质。从$D^n \times I$到$D^n \times \{ 0 \} \cup S^{n-1} \times I$的收缩映射$r$是从$\mathbb{R}^n \times \mathbb{R}$中的点$(0, 2)$出发的投影：
$$ r(x, t) = \begin{cases} \Bigl( \dfrac{2x}{2 - t}, 0 \Bigr) & |x| \le 1 - t/2 , \\[2ex] \Bigl( \dfrac{x}{|x|}, 2 - \dfrac{2 - t}{|x|} \Bigr) & |x| \ge 1 - t/2 . \end{cases} $$
:::

::: proof
点$r(x, t)$是从$(0, 2)$经过$(x, t)$的射线与圆柱底面或侧面的交点。@exr:htpy-disc-hep-proof要求你验证：当$|x| = 1 - t/2$时两个公式一致；$r$映到底面和侧面；并且$r$保持这些点不动。于是由@lem:htpy-hep-retraction得到该性质。
:::

当$n = 1$时，作变量替换$s = (1 + x)/2$后，定理说明$(I, \{ 0, 1 \})$具有该性质。这正是图所需的情形。

## 坍缩可缩子空间

::: theorem thm:htpy-collapse (坍缩可缩子空间) {lean="none: the proof needs the homotopy extension property of the pair, and it is long"}
设$(X, A)$具有同伦扩张性质，且$A$可缩。则商映射$q \colon X \to X/A$是同伦等价。
:::

证明分四步。

1. 把$A$的收缩延拓为$X$的同伦$F$，使它在每个时刻都把$A$映入$A$。
2. 把$F$取商，得到$X/A$的同伦$\bar{F}$。
3. 由$F_1$定义$q$的同伦逆$g$，它在$A$上是常值。
4. 由$F$验证$g q \simeq \mathrm{id}_X$，由$\bar{F}$验证$q g \simeq \mathrm{id}_{X/A}$。

::: proof
第一步：由于$A$可缩，存在从$\mathrm{id}_A$到常值映射的同伦$H \colon A \times I \to A$。把同伦扩张性质用于$f = \mathrm{id}_X$和$H$（看作映入$X$的同伦）。得到$F \colon X \times I \to X$，满足$F_0 = \mathrm{id}_X$，且在$A \times I$上有$F = H$。因此对每个$t$都有$F_t(A) \subseteq A$，于是$F_1(A)$是一个点。

第二步：对每个$t$，映射$q F_t$在$A$上是常值，因为$F_t(A) \subseteq A$。因此把@cor:htpy-quotient-homotopy用于$q \circ F$，得到$X/A$的同伦$\bar{F}$，且$\bar{F}_t q = q F_t$。于是$\bar{F}_0 = \mathrm{id}_{X/A}$。

第三步：映射$F_1$在$A$上是常值，因此由@thm:spq-quotient-universal存在映射$g \colon X/A \to X$，满足$g q = F_1$。

第四步：由$F$得$g q = F_1 \simeq F_0 = \mathrm{id}_X$。其次，$q g q = q F_1 = \bar{F}_1 q$，且$q$是满射，所以由$\bar{F}$得$q g = \bar{F}_1 \simeq \bar{F}_0 = \mathrm{id}_{X/A}$。
:::

## 图

有限图是由有限个顶点和有限多条$I$的拷贝（即它的边）构成的空间，其中每条边的两端分别粘到一个顶点上。子图是顶点与边（连同其端点）的并。树是连通图，其中没有使用每条边恰好一次的正长度闭路；$G$的极大树是包含$G$所有顶点的树。第3章详细讨论图；这里只需要三个事实。

::: lemma lem:htpy-graph-hep (图与子图) {lean="none: this library has no graphs as spaces yet"}
设$G$为有限图，$T$是包含$G$所有顶点的子图。则$(G, T)$具有同伦扩张性质。
:::

::: proof
我们逐条边地构造$\rho$：从$G \times I$到$R = G \times \{ 0 \} \cup T \times I$。对$T$中边$e$的$e \times I$，以及顶点$v$的$v \times I$，令$\rho$为恒等映射。对不属于$T$的边$e$的$e \times I$，令$\rho$取$n = 1$时@thm:htpy-disc-hep的收缩映射，把$e$看作$D^1$，把它的端点看作$S^0$。它的端点是顶点，所以落在$T$中，于是$\rho$把$e \times I$映入$R$。两块只在形如$v \times I$的集合上相交，而在这些集合上两者都是恒等映射。$G \times I$是由各块的不交并模掉@lem:htpy-quotient-product所得的商空间，所以由@thm:spq-quotient-universal可知$\rho$连续。于是@lem:htpy-hep-retraction适用。
:::

::: lemma lem:htpy-tree (树是可收缩的) {lean="none: this library has no graphs as spaces yet"}
有限树是可缩的。
:::

::: proof
对边数归纳。没有边的树只有一个顶点，因为它是连通的。设$T$有边。在$T$中取一条经过不同边的道路$v_0, v_1, \dots, v_k$，使$k$尽可能大。则$v_k$只属于一条边：若$v_k$处还有别的边，道路就能更长，或者会得到一条经过不同边的正长度闭路。设$e$是从$u = v_{k-1}$到$v_k$的边，且$e(0) = u$，并设$T'$是从$T$中去掉$v_k$和$e$的内部所得。同伦$H(e(s), t) = e((1 - t) s)$在$T'$上不动$H$，它是从$T$到$T'$的形变收缩。因此$T \simeq T'$，而$T'$是少一条边的树。
:::

该证明还表明，一个有$V$个顶点的树有$V - 1$条边，因为每一步都移除一个顶点和一条边。一个连通的有限图具有一个最大树：从一个顶点开始，只要还有未加入的顶点，就不断将一条边从树延伸到新顶点。连通性使得这一过程能到达每个顶点。

::: proposition prop:htpy-graph-wedge (图是一个圆的楔和。) {lean="none: this library has no graphs as spaces yet"}
设$G$是一个连通的有限图，有$V$个顶点和$E$条边。则$G$同伦等价于$E - V + 1$个圆的楔和。
:::

::: proof
设$T$是$G$的一棵极大树。由@lem:htpy-graph-hep、@lem:htpy-tree和@thm:htpy-collapse可知，$G \simeq G/T$。这棵树有$V - 1$条边，因此有$E - V + 1$条边不在$T$中。在$G/T$中，所有顶点都重合为一点，所以$G/T$是$E - V + 1$个$I$的副本，它们的端点都粘合到这一点。每个副本都变成一个圆（@prop:spq-circle），这些圆只在这一点相交。
:::

在theta图中，边$c$是一个包含所有顶点的子图，它是可收缩的。商图$\Theta / c$是8字形，因此@lem:htpy-graph-hep和@thm:htpy-collapse证明了@prop:htpy-theta。这也可以由$V = 2$和$E = 3$推出。字母B的顶点位于其竖笔的顶部、中部和底部，它有$V = 3$和$E = 4$；字母A有$V = 5$和$E = 5$，与@ex:htpy-letters一致。四面体的边构成一个图，它有$V = 4$和$E = 6$，所以它同伦等价于三个圆的楔和。

## CW对（陈述）

图是第五章CW复形的第一个例子，CW复形由各维度的盘沿其边界球面粘合而成。第五章证明：CW复形$X$与其子复形$A$构成对$(X, A)$，具有同伦扩张性质；证明是逐个@thm:htpy-disc-hep胞腔进行的，如同@lem:htpy-graph-hep。还有两个事实能说明这个性质的作用，我们不加证明地陈述。哈切尔在[@hatcher2002]中证明了这两点。

::: proposition prop:htpy-hep-retract (当包含映射是同伦等价时) {lean="none: the proof is long and is left to a later pass"}
设$(X, A)$具有同伦扩张性质，且包含映射$A \to X$是同伦等价。则$A$是$X$的变形收缩核。
:::

我们也不证明：对每个映射$f \colon X \to Y$，映射柱体的底面$X \times \{ 0 \}$是$X$在$M_f$中的一条闭合副本。配对$(M_f, X)$具有同伦扩张性质，这一点我们也无需证明[@hatcher2002，第0章]。若$f$是同伦等价，则映射$j$从$X$到$M_f$也是同伦等价，因为$f = r j$与$r$构成@thm:htpy-mapping-cylinder的同伦等价。因此，@prop:htpy-hep-retract使$X$成为$M_f$的一个变形收缩，而$Y$也是如此。这给出了@prop:htpy-common-retract的逆命题。

::: proposition prop:htpy-retract-converse (由变形收缩决定的同伦类型) {lean="none: the proof needs the mapping cylinder, which Mathlib does not have"}
两个空间$X$和$Y$具有相同的同伦类型，当且仅当存在一个空间$Z$，它把这两个空间都作为变形收缩核包含在内。
:::

::: check chk:htpy-extension
1. 对$n = 1$，在$(x, t) = (0, 1)$、$(\tfrac12, 1)$和$(1, \tfrac12)$处计算@thm:htpy-disc-hep的$r(x, t)$。
2. @prop:htpy-graph-wedge为$5$个顶点的完全图给出多少个圆？为$n$个顶点的圈图呢？
3. 设$A$是$S^1$的一个闭弧，且不是$S^1$的全部。空间$S^1/A$是什么？@thm:htpy-collapse对商映射说了什么？
:::
