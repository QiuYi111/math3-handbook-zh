---
title: 横截性定理
---

对于映射$f \colon M \to \mathbb{R}^K$，平移$f + \mathbf{s}$构成一个横截族。在流形$N$中，我们沿$\mathbb{R}^K$平移，并把结果推回$N$。**横截同伦定理**使$f$处处横截。**横截延拓定理**保持$f$在其良好的地方不变。

## 这个族

设$N \subseteq \mathbb{R}^K$是闭子集，并带有@lem:trnv-retraction的收缩映射$\rho \colon U \to N$。设$f \colon X \to N$是光滑的，且$\delta \colon X \to (0, \infty)$是连续的。取@eq:trnv-eta的光滑逼近$\eta > 0$：若$|u - f(x)| \leq \eta(x)$，则$u \in U$且$|\rho(u) - f(x)| < \delta(x)$。设$B$为$\mathbb{R}^K$的开单位球，并
$$ F \colon X \times B \to N , \qquad F(x, \mathbf{s}) = \rho\bigl( f(x) + \eta(x) \mathbf{s} \bigr) . $$ {#eq:trnv-family}
那么$F(x, \mathbf{0}) = f(x)$。对固定的$x$，映射$\mathbf{s} \mapsto F(x, \mathbf{s})$是淹没，因为它是相似变换后接$\rho$。所以$F$和$\partial F$都是淹没，并且它们与$N$的每个子流形都横截。

::: theorem thm:trnv-homotopy (横截同伦定理) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$f \colon X \to N$是光滑的，且$Z_1, Z_2, \dots$是$N$的有限个或可数多个子流形。设$\delta \colon X \to (0, \infty)$是连续的。存在光滑映射$g \colon X \to N$，通过同伦$H$与$f$光滑同伦，且满足$|H(x, t) - f(x)| < \delta(x)$，使得$g$和$\partial g$都与每个$Z_i$横截。
:::

::: proof
由@thm:trnv-parametric，对几乎每个$\mathbf{s} \in B$，映射$F(\cdot, \mathbf{s})$和$\partial F(\cdot, \mathbf{s})$都与每个$Z_i$横截。选取一个这样的$\mathbf{s}$，并借助@lem:pou-step的阶跃函数$h$令$g = F(\cdot, \mathbf{s})$和$H(x, t) = F(x, h(t) \mathbf{s})$。
:::

连续的$f$先由@thm:trnv-whitney-approximation变为光滑的。子流形$Z_i$不必是闭的，并且可以相互相交。

## 保留良好的部分

在许多证明中，一个映射在闭集$C$上已经良好，通常在边界上，且不得在那里改变。首先我们需要知道它在附近$C$是良好的。

::: lemma lem:trnv-open-points (良好的点构成开集) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$Z \subseteq N$是闭子流形，且$f \colon X \to N$是光滑的。$X$中使$f$与$Z$横截的点的集合在$X$中是开集。$\partial X$中使$\partial f$与$Z$横截的点的集合在$\partial X$中是开集。
:::

::: proof
设$f$在$x$处与$Z$横截。若$f(x) \notin Z$，则由$Z$是闭集可知，$f$在$x$附近避开$Z$。若$f(x) \in Z$，取一个淹没$\Phi \colon V \to \mathbb{R}^k$，其$Z \cap V = \Phi^{-1}(\mathbf{0})$如@thm:trnv-preimage-boundary的证明中那样。在那里，$f$在$f^{-1}(Z \cap V)$的点$x'$处与$Z$横截，当且仅当$d(\Phi \circ f)_{x'}$的秩为$k$。满射的线性映射在小改变后仍为满射，所以这对$x$附近的所有$x'$都成立。对于$\partial f$，这一断言与对流形$\partial X$的断言相同。
:::

::: theorem thm:trnv-extension (横截延拓定理) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$Z \subseteq N$是闭集构成的子流形，$C \subseteq X$是闭集，$f \colon X \to N$是光滑的。假设$f$在$C$上的点处与$Z$相交横截，且在$C \cap \partial X$上的点处与$\partial f$相交横截。设$\delta \colon X \to (0, \infty)$是连续的。存在一个光滑的$g \colon X \to N$和一个光滑的同伦$H$，从$f$同伦到$g$，满足$|H(x, t) - f(x)| < \delta(x)$。

1. $g \pitchfork Z$，且$\partial g \pitchfork Z$；
2. 对所有$t$以及$C$的邻域中的所有$x$，都有$H(x, t) = f(x)$，所以在那里$g = f$。
:::

@fig:trnv-extension展示了区间上的方法：推力在$C$附近被关闭。

::: figure fig:trnv-extension {fig=g9-trnv-extension width=1.0}
区间$X$上的函数$f$，满足$Z = \{0\}$。(a) 在$C$上，图像与水平线$0$成一定角度相交。在$C$外，它在一个点处接触该水平线。(b) 因子$\gamma$在$C$附近为$0$，在远离$C$的地方为$1$。(c) 函数$g = f + s\gamma^2$在$C$附近等于$f$，并且处处与$Z$横截。虚线曲线是$f$的图像。
:::

::: proof
由@lem:trnv-open-points，$f$与$Z$横截的点集$T$是开集。$\partial X$中使$\partial f$不横截的点集$L$在$\partial X$中是闭集，所以在$X$中也是闭集。因此$O = T \setminus L$是开集，且$C \subseteq O$。选取光滑的$\gamma \colon X \to [0, 1]$，它在$C$的邻域上为$0$，在闭集$X \setminus O$上为$1$。取@eq:trnv-family中的$F$，令
$$ G(x, \mathbf{s}) = F(x, \gamma(x)^2 \mathbf{s}) . $$ {#eq:trnv-family-fixed}
我们证明$G$和$\partial G$在$X \times B$上与$Z$横截。若$\gamma(x) \neq 0$，则$\mathbf{s} \mapsto G(x, \mathbf{s})$是淹没，所以$G$和$\partial G$在$(x, \mathbf{s})$处与每个子流形横截。若$\gamma(x) = 0$，则$\gamma^2$在$x$处的导数为$0$，所以$dG$在$(x, \mathbf{s})$处将$(v, \mathbf{w})$映到$df_x(v)$。这样的$x$位于$O$中。所以$f$在$x$处与$Z$横截；若$x \in \partial X$，$\partial f$也横截。因此$G$以及第二种情形下的$\partial G$，在$(x, \mathbf{s})$处与$Z$横截。

由@thm:trnv-parametric，某个$\mathbf{s} \in B$给出$g = G(\cdot, \mathbf{s})$，满足$g \pitchfork Z$和$\partial g \pitchfork Z$。同伦是$H(x, t) = G(x, h(t) \mathbf{s})$。在$\gamma = 0$的地方，它是常值的。
:::

::: corollary cor:trnv-fixed-boundary (边界保持不动) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$Z \subseteq N$是闭子流形，且$f \colon X \to N$光滑并满足$\partial f \pitchfork Z$。则存在满足$g \pitchfork Z$的映射$g$，并通过在$\partial X$附近为常值的同伦与$f$光滑同伦。
:::

::: proof
在$\partial X$的点处，由于$\partial f$横截，映射$f$与$Z$横截。所以@thm:trnv-extension以$C = \partial X$适用。
:::

::: example ex:trnv-not-closed (为什么$Z$必须是闭的)
函数$f(x) = e^{-1/x^2} \sin(1/x)$（规定$f(0) = 0$）在$\mathbb{R}$上是光滑的。它在任意接近$0$的地方有正的局部极大值，并且这些值趋于$0$。设$Z \subset \mathbb{R}$是这些值的集合。它唯一的极限点$0$不在$Z$中，所以$Z$是维数为$0$的子流形，但不是闭的。令$C = \{0\}$。由于$f(0) \notin Z$，映射$f$在$C$的点处与$Z$横截。但在任意接近$0$的点处，$f$与$Z$都不横截。所以任何在$C$附近与$f$一致的映射，都不与$Z$横截。本节第一个定理仍然适用：某个在$f$附近的映射与$Z$横截，并且它与$f$在任意接近$0$的点处都不同。
:::

::: pitfall pit:trnv-homotopy-members (横截同伦可以经过不良映射)
同伦$H$作为$X \times [0, 1]$上的映射可以与$Z$横截，即使某个映射$H(\cdot, t)$不横截。取$\mathbb{R}$上的$H(x, t) = x^2 - \tfrac12 + t$和$Z = \{0\}$。对$t$的导数为$1$，所以$H \pitchfork Z$。但$H(x, \tfrac12) = x^2$与$Z$不横截。这就是@fig:trnv-opening中穿过抛物线顶点的直线。点的计数可以沿这样的同伦改变，这里从$2$变为$0$。
:::

::: check chk:trnv-theorem
1. 设$f \colon S^1 \to N$是光滑的，且$Z \subset N$的余维数为$2$。@thm:trnv-homotopy给出了什么？
2. 为何@thm:trnv-extension的证明使用了$\gamma^2$而非$\gamma$？
3. 设$f, g \colon M \to N$是既与$Z$横截又彼此同伦的光滑映射，且$Z$是闭集。求作为$M \times [0, 1]$上的映射与$Z$横截的一个同伦。
:::
