---
title: 真态射
---

## 对任意基都是闭的

双曲线$xy = 1$是平面的闭子集。它在$y$轴上的投影是不含原点的直线，而这不是闭的（@fig:vlc-not-closed）。当$y$趋于$0$时，双曲线上的点$(1/y, y)$沿$x$方向趋向无穷远。$x$-直线在无穷远处没有能截住它的点。

::: figure fig:vlc-not-closed {fig=g13-vlc-not-closed width=0.95}
双曲线$xy = 1$及其到$y$轴的投影。左图：在$\mathbb{A}^1 \times \mathbb{A}^1$中，投影漏掉了点$0$。右图：用射影直线代替水平直线，双曲线的闭包在$y = 0$上方多了一个点$\infty$。投影是整个轴。图中两侧都画出了点$\infty$，它是同一个点。
:::

态射$\mathbb{A}^1_k \to \operatorname{Spec} k$本身是闭映射，因为它的目标只有一个点。缺陷只有在从$\operatorname{Spec} k$基变换到$y$-直线之后才显现。所以定义必须涉及所有基变换。

::: definition def:vlc-proper (真态射)
设$f : X \to S$是方案间的态射。

1. $f$是*闭的*，如果对$X$中的每个闭子集$Z$，$f(Z)$在$S$中都是闭的。它是一个**普遍闭态射**，如果对每个态射$S' \to S$，其基变更$X \times_S S' \to S'$都是闭的。
2. $f$是**恰当态射**，如果它是分离的、有限型的且普遍闭的。那么我们称$X$在$S$上是恰当的。
:::

::: lean def:vlc-proper
:::

在拓扑学中，若连续映射下紧集的原像都是紧集，则称该映射为真映射（@def:tcpt-proper）。映入局部紧豪斯多夫空间的真映射是闭映射（@prop:tcpt-proper-closed），并且在基变换后仍然如此。方案的定义保留了这一结论，并把它作为条件。在G7中，完全簇的定义要求投影$X \times Y \to Y$是闭的。@def:mrat-complete处理准射影簇，@sec:vspc-complete处理所有簇。这就是情形$S = \operatorname{Spec} k$，其中基变换是变到簇上。在@exr:vlc-g7中，你要证明：一个簇是完全的，当且仅当它的方案在$k$上是真的。

::: proposition prop:vlc-finite-proper (有限态射与仿射直线)
1. 有限态射是恰当的。特别地，闭浸入是恰当的。
2. 对$n \ge 1$和非空方案$S$，态射$\mathbb{A}^n_S \to S$不是真的。
:::

::: proof
1. 有限态射是仿射的，因此是分离的且为有限型。由@prop:mph-finite-local，每个基变换都是有限的；由@prop:mph-finite-closed，有限态射是闭的。
2. 设$s \in S$且$k = \kappa(s)$。若$\mathbb{A}^n_S \to S$是真的，则它沿$\operatorname{Spec} k[y] \to \operatorname{Spec} k \to S$的基变换是闭的。这就是投影$\operatorname{Spec} k[x_1, \dots, x_n, y] \to \operatorname{Spec} k[y]$。$V(x_1y - 1)$的像是$D(y)$，它不是闭的。
:::

::: lean prop:vlc-finite-proper
:::

有限态射的纤维是有限的，而$\mathbb{P}^1_k \to \operatorname{Spec} k$有无限纤维。我们将在@sec:vlc-valuative-proper中看到它是真的。另一方面，源与目标都是仿射的真态射是有限的[@stacksproject2026, Tag 01WN]。你在@exr:vlc-proper-affine中在域上证明了这一点。所以在域上，正维的有限型仿射方案总缺少无穷远处的点。

::: proposition prop:vlc-proper-rules (真态射的规则)
1. 真态射对目标是局部的。真态射的基变换与复合都是真的。
2. 设$X$关于$S$是恰当的，且$Y$关于$S$是分离的。则每一个$S$-态射$u : X \to Y$都是恰当的。
:::

::: proof
1. 第1部分对分离态射和有限型态射成立（@prop:vlc-separated-rules，@prop:mph-finite-type-permanence）。对$S$的一个开覆盖，$S$的子集是闭的，当且仅当它与覆盖中每个成员的交在该成员中是闭的。所以“普遍闭”对目标是局部的。基变换的基变换是第一个态射的基变换。闭映射的复合是闭的。$g \circ f$的基变换是$f$和$g$的基变换的复合。
2. 由@prop:vlc-graph，态射$u$是一个闭浸入，后接$X \to S$的一个基变换。两者都是真的。
:::

::: lean prop:vlc-proper-rules
:::

::: proposition prop:vlc-image (真概形的像) {lean="none: the proof is long and is left to a later pass"}
设$X$在$S$上是恰当的，设$Y$在$S$上是分离的，且$u : X \to Y$是$S$-态射。则$u(X)$在$Y$中是闭的。若$Y$在$S$上是有限型的，则$u(X)$关于其约化结构在$S$上是恰当的。
:::

::: proof
由@prop:vlc-proper-rules可知$u$是恰当的，所以$u(X)$是闭的。设$Z = u(X)$带有其约化结构，并设$Y$在$S$上是有限型的。则$Z \to Y \to S$是分离的且是有限型的。设$S' \to S$为一个态射，并设$C$为$Z' = Z \times_S S'$的闭子集。$Z$在$u$下的原像是$X$，所以$X' = X \times_S S' \to Y \times_S S'$的像落在闭集$Z'$中。它满射到$Z'$上：$Z'$的一个点$z'$位于某个$z \in Z$和某个$s' \in S'$之上，且$z = u(x)$。把@prop:fpr-points应用于$X' = X \times_Y (Y \times_S S')$，存在$X'$的一个点，它位于$x$和$z'$之上。所以$C$及其在$X'$中的原像在$S'$中具有相同的像。由于$X$在$S$上是恰当的，这是一个闭集。
:::

所以，一个在$k$上的恰当方案，在包含它的每个分离方案中都是闭的。在一个连通分离的$k$-方案中，开子方案在$k$上恰当，仅当它为空或为整个方案。试与连通豪斯多夫空间中的紧子集相比较。

## 在正规方案上的函数

在紧连通黎曼面上，每一个全纯函数都是常数。原因在于$|f|$存在最大值。对于概形而言，射影直线上的点$\infty$取而代之了最大值。

::: proposition prop:vlc-constants (正则函数是常数) {lean="none: the proof is long and is left to a later pass"}
设$k$是一个域，设$X$是一个非空方案，它在$k$上恰当、几何连通且几何约化。则$k \to \Gamma(X, \mathcal{O}_X)$是同构。
:::

::: proof
*代数闭域$k$的情形。* 这里$X$是连通且约化的。设$f \in \Gamma(X, \mathcal{O}_X)$。它给出一个$k$-态射$X \to \mathbb{A}^1_k \subset \mathbb{P}^1_k$。由@prop:vlc-image可知，它的像$C$是闭的，因为$\mathbb{P}^1_k$在$k$上是分离的。它不含$\infty$。因此它不是整条直线，而是一些闭点组成的有限集。由于$X$是连通且非空的，$C$是$\mathbb{A}^1_k$中的一个闭点$c$。它的剩余域是$k$，所以$c \in k$。函数$f - c$在$X$的每一点处取值$0$。在每个仿射开集上它都是幂零的，而$X$是约化的，所以$f = c$。

*函数与域扩张。* 设$k$为任意域，$K$为$k$的代数闭包，$X_K = X \times_k \operatorname{Spec} K$。方案$X$分离且准紧。因此它有由仿射开集$U_i$组成的有限覆盖，这些开集的交也是仿射的，且序列@eq:vlc-sections正合。这是$k$上的向量空间序列，$K \otimes_k {-}$保持其正合性。张量积与有限积可交换。因此，对于由$(U_i)_K$组成的$X_K$的覆盖，结果就是序列@eq:vlc-sections，以及
$$ K \otimes_k \Gamma(X, \mathcal{O}_X) = \Gamma(X_K, \mathcal{O}_{X_K}) . $$ {#eq:vlc-functions-base-change}

*一般情形。* 方案$X_K$在$K$上恰当、连通且约化。由第一部分，@eq:vlc-functions-base-change的右边等于$K$。因此$\Gamma(X, \mathcal{O}_X)$在$k$上的维数为$1$。它包含$k$的像，而该像不等于$0$。所以它等于$k$。
:::

::: example ex:vlc-constants-fail (每个假设都是必需的。)
1. $\operatorname{Spec}\mathbb{C}$在$\mathbb{R}$上恰当、连通且约化。它并不几何连通，其函数为$\mathbb{C}$。
2. $\operatorname{Spec} k[\varepsilon]/(\varepsilon^2)$是恰当且几何连通的。它不是约化的，且$\varepsilon$不在$k$中。
3. $\mathbb{A}^1_k$是几何连通且几何约化的。它不恰当，其函数为$k[x]$。
:::

::: check chk:vlc-proper
1. $\operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$是否恰当？$\operatorname{Spec}\mathbb{Z}[1/2] \to \operatorname{Spec}\mathbb{Z}$是否恰当？
2. 这条有两个原点的直线通过$t$映射到$\mathbb{A}^1_k$。证明这个态射是普遍闭的且为有限型的。@def:vlc-proper中哪个条件不成立？
3. 设$X$在$k$上恰当且连通，并含有多于一个点。证明$X$不是仿射的。
4. 在@prop:vlc-constants的证明中，我们在哪里用到了$X$在$k$上是有限型的？
:::
