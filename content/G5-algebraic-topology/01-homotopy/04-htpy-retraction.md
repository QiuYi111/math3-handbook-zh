---
title: 收缩与变形收缩
---

在@sec:htpy-equivalence的每个例子中，一个空间收缩到一个子空间上，而该子空间中的点不动。本节给这种情形命名，并把它用于穿孔环面、梳子空间和 θ 图。

## 收缩

::: definition def:htpy-retraction (到子空间的收缩)
设$A \subseteq X$。**到子空间$A$的收缩**是一个映射$r \colon X \to A$，满足对一切$a \in A$有$r(a) = a$。当存在这样的映射时，称$A$是$X$的收缩核。
:::

有了包含映射$i \colon A \to X$，该条件就是$r i = \mathrm{id}_A$。$X$中的每个点都是$X$的收缩核，这由常值映射给出。球面$S^{n-1}$是$\mathbb{R}^n \setminus \{ 0 \}$的收缩核，收缩由$x \mapsto x / |x|$给出。每个闭区间$[a, b]$都是$\mathbb{R}$的收缩核，收缩映射把$x < a$映到$a$，把$x > b$映到$b$。区间$[0, 1)$不是$\mathbb{R}$的收缩核，这由下一个命题得出。

::: proposition prop:htpy-retract-closed (收缩核是闭集)
豪斯多夫空间的收缩核是闭集。
:::

证明是：@exr:htpy-retract-closed；拉回$A$是点集$x$，满足$r(x) = x$。一个更难的问题是$S^1$是否是圆盘$D^2$的拉回。第二章表明它不是，因此$S^1$的恒等映射不能延拓到$D^2$，且它不是收缩同伦的（@prop:htpy-nullhomotopic-extends）。

::: definition def:htpy-deformation-retraction (变形收缩)
设$A \subseteq X$。从$X$到$A$的**变形收缩**是一个同伦$H \colon X \times I \to X$，满足$H_0 = \mathrm{id}_X$、$H_1(X) \subseteq A$，且对所有$a \in A$和所有$t$有$H(a, t) = a$。当存在这样的同伦时，称$A$是$X$的变形收缩核。
:::

$A$中的点在整个同伦过程中保持不动，不只是在终点时如此。有些书把这种变形收缩叫做强变形收缩，并用这个较短的名称指代只在$t = 1$处固定$A$的同伦。

::: lemma lem:htpy-deformation-equivalence (变形收缩具有相同的同伦类型)
如果$H$是$X$到$A$的变形收缩，那么$r = H_1$是到$A$上的收缩，并且包含映射$i \colon A \to X$是同伦等价，其同伦逆为$r$。
:::

::: proof
$H_1$把$X$映到$A$中，并固定$A$的每一点，因此它是收缩，且$r i = \mathrm{id}_A$。同伦$H$从$\mathrm{id}_X$走到$i r$。
:::

@prop:htpy-punctured-space与@ex:htpy-mobius的证明构造了变形收缩：把$\mathbb{R}^n \setminus \{ 0 \}$收缩到$S^{n-1}$，并把莫比乌斯带收缩到中心圆。对于@sec:htpy-equivalence中的梳状空间$P$，令$H((x, y), t) = (x, (1 - 2t) y)$在$t \le \tfrac12$时成立，它把每根齿向下压到底座；并令$H((x, y), t) = ((2 - 2t) x, 0)$在$t \ge \tfrac12$时成立，它把底座移到$(0, 0)$。两个公式的取值都在$P$中，在$t = \tfrac12$处一致，并固定$(0, 0)$。因此由粘贴引理，$H$是$P$到$(0, 0)$的变形收缩，且$P$是可缩的。

## 带孔环面

::: example ex:htpy-punctured-torus (环面与克莱因瓶各去掉一点)
取$Q = [-1, 1]^2$这个正方形，并标上字$a b a^{-1} b^{-1}$；再移除环面上由中心$0$得到的点$p$。令$\| x \| = \max(|x_1|, |x_2|)$，使得$Q$的边界是集合$\| x \| = 1$。同伦
$$ J(x, t) = (1 - t) x + t \frac{x}{\| x \|} $$
把$Q \setminus \{ 0 \}$的每一点沿其射线推到边界上，并对所有$t$固定边界上的每一点（@fig:htpy-punctured-torus）。这个字只粘合边界点，所以$J$与粘合相容。

要应用@cor:htpy-quotient-homotopy，我们需要一个到$T^2 \setminus \{ p \}$的商映射。设$q \colon Q \to T^2$为该商映射。集合$U = Q \setminus \{ 0 \} = q^{-1}(T^2 \setminus \{ p \})$在$Q$中是开的，并且是若干集合$q^{-1}(y)$的并。因此$q$限制到$U$上是到$q(U)$的商映射：若$V \subseteq q(U)$且$q^{-1}(V)$在$U$中是开的，则$q^{-1}(V)$在$Q$中是开的，所以$V$是开的。于是$J$给出$T^2 \setminus \{ p \}$到边界$\partial Q$的像上的变形收缩。

集合$\partial Q$在$Q$中是闭的，并且是若干集合$q^{-1}(y)$的并，因此同样的闭集论证表明，$q$限制到$\partial Q$上是到$q(\partial Q)$的商映射。把$\partial Q$到$S^1 \vee S^1$的映射取成使两条边$a$各绕第一个圆一周，两条边$b$各绕第二个圆一周。它与$q$粘合相同的点，因为这个字把四个角粘成一点。所以它给出连续双射$q(\partial Q) \to S^1 \vee S^1$（@thm:spq-quotient-universal），从紧空间到豪斯多夫空间，由@thm:tcpt-homeomorphism知其为同胚。所以$T^2 \setminus \{ p \} \simeq S^1 \vee S^1$。克莱因瓶的正方形，其字为$a b a b^{-1}$，也把它的四个角粘成一点。因此同样的证明表明，克莱因瓶去掉一点后，其同伦类型与$S^1 \vee S^1$相同。
:::

::: figure fig:htpy-punctured-torus {fig=g5-htpy-punctured-torus width=0.9}
(a) 环面的正方形，去掉其中心。为了画图，孔被放大了。箭头把每一点沿其射线推到边界上。(b) 边界上的字为$a b a^{-1} b^{-1}$。四个角都粘成一点，所以两条边$a$和两条边$b$组成两个圆，它们有一个公共点，即八字形$S^1 \vee S^1$。
:::

所以，环面去掉一点与克莱因瓶去掉一点具有相同的同伦类型，尽管这两个曲面不同。对于射影平面，字为$abab$的四个角分成两类，边界的像是一个圆（@exr:htpy-projective-minus-point）。

## 再谈梳状空间

可缩空间到其中某些点有变形收缩，但未必到其所有点都有。

::: proposition prop:htpy-comb-no-retraction (梳状空间与点 (0, 1)) {lean="none: this library has not stated it yet"}
梳状空间$P$没有到点$(0, 1)$的变形收缩。
:::

::: proof
假设$H$为一，且设$c = (0, 1)$。令$U$为$P$中第二坐标大于$\tfrac12$（@fig:htpy-comb）的点的集合。它在$P$中是开集，并包含$c$。由于对所有$t$都有$H(c, t) = c$，开集$H^{-1}(U)$中的$P \times I$包含$\{ c \} \times I$。区间$I$是紧集，因此由管状引理（@thm:tcpt-tube）可知，存在$P$的一个开集$W$，满足$c \in W$且$H(W \times I) \subseteq U$。集合$W$中存在某点$x_n = (1/n, 1)$对应某个$n$，因为$x_n \to c$。于是$t \mapsto H(x_n, t)$是$U$中从$x_n$到$H_1(x_n) = c$的一条路径。

但集合$S = \{ 1/n \} \times (\tfrac12, 1]$，即经过$x_n$的齿顶，在$U$中既开又闭。它在$U$中是闭的，因为它是$U$中第一坐标等于$1/n$的点集。它在$U$中是开的，因为它是$U$中第一坐标严格介于$1/(n + 1)$和$1/(n - 1)$之间的点集，其中$1/0$表示$2$。集合$S$包含$x_n$但不包含$c$。所以$U$中没有路径连接$x_n$与$c$，因为路径的像是连通的。
:::

::: figure fig:htpy-comb {fig=g5-htpy-comb width=0.75}
梳状空间，齿位于$x = 0$和$x = 1/n$，其中$n = 1, \dots, 12$。阴影带是开集$U$，由满足$y > 1/2$的点组成。每个位于$x = 1/n$处的齿顶在$U$中既开又闭。点$x_n = (1/n, 1)$趋近于$(0, 1)$，但保持$(0, 1)$不动的同伦必须把它们在$U$中移到$(0, 1)$，而$U$中没有这样的路径。
:::

所以梳状空间是可缩的，并有到$(0, 0)$的变形收缩，但没有到$(0, 1)$的变形收缩。在$(0, 1)$附近，这个空间不是局部道路连通的，这就是原因。对于第二部分中的胞腔复形，这不会发生：@sec:htpy-extension指出它们具有同伦扩张性质，于是可缩复形到它的每个顶点都有变形收缩（@prop:htpy-hep-retract）。

## theta 图

theta 图$\Theta$有两个顶点$p$和$q$，以及三条从$p$到$q$的边$a$、$b$、$c$。作为空间，它是三份$I$的商空间，其中三个点$0$被送到$p$，三个点$1$被送到$q$。

::: proposition prop:htpy-theta (theta 图与八字形) {lean="none: this library has no graphs as spaces yet"}
theta 图和八字形具有相同的同伦类型。
:::

把边$c$压成一点的映射$\varphi \colon \Theta \to S^1 \vee S^1$是同伦等价。@sec:htpy-extension证明了这一点，并由对$(\Theta, c)$的性质得到@prop:htpy-theta。

::: check chk:htpy-retraction
1. 集合$\{ 0, 1 \}$是$[0, 1]$的收缩吗？是$\mathbb{R} \setminus \{ \tfrac12 \}$的收缩吗？
2. 写出柱面$S^1 \times I$到圆$S^1 \times \{ 0 \}$的变形收缩。
3. 写出字母$T = [-1, 1] \times \{ 1 \} \cup \{ 0 \} \times [0, 1]$到其竖杆$\{ 0 \} \times [0, 1]$的变形收缩。
:::
