---
title: 纤维积的点
---

## 一对点纤维积中的点

一个点$z$属于$X \times_S Y$，给出一对$(p(z), q(z))$。这两个点在$S$中有相同的像。$z$是否由这对点决定？对于值域为固定环的点，答案是肯定的，根据定义。而对于空间中的点，则不然。下一个命题说明有多少个点对应于一对点。

::: proposition prop:fpr-points (一对点上的点) {lean="none: the proof is long and is left to a later pass"}
设$f : X \to S$和$g : Y \to S$是态射，$x \in X$和$y \in Y$，且$f(x) = g(y) = s$。由@prop:schm-points的态射$i_x : \operatorname{Spec}\kappa(x) \to X$和$i_y : \operatorname{Spec}\kappa(y) \to Y$给出一个态射
$$ \operatorname{Spec}\big( \kappa(x) \otimes_{\kappa(s)} \kappa(y) \big) \to X \times_S Y . $$ {#eq:fpr-points}

1. 它是一个关于点集$z$的同胚，包含$p(z) = x$和$q(z) = y$，并带有子集的拓扑结构。左侧的点与其像点具有相同的剩余域。
2. 环$\kappa(x) \otimes_{\kappa(s)} \kappa(y)$不是零环。所以，对每一对满足$f(x) = g(y)$的$(x, y)$，至少有一个点位于其上。
:::

::: proof
1. 由@thm:fpr-existence的第2部分可知，所有位于$(x, y)$上的点都落在一个仿射开集$\operatorname{Spec}(A \otimes_R B)$中，其中$\operatorname{Spec} R$、$\operatorname{Spec} A$和$\operatorname{Spec} B$分别是$s$、$x$和$y$的邻域。因此我们可以假设$S = \operatorname{Spec} R$、$X = \operatorname{Spec} A$和$Y = \operatorname{Spec} B$。

   *$x$上的点。* 我们用@prop:aff-fibre表示$p : \operatorname{Spec}(A \otimes_R B) \to \operatorname{Spec} A$。$(A \otimes_R B) \otimes_A \kappa(x) = \kappa(x) \otimes_R B$的谱与集合$p^{-1}(x)$同胚，且剩余域相同（@sec:aff-fibres）。

   *$x$和$y$上的点。* 我们对$\operatorname{Spec}(\kappa(x) \otimes_R B) \to \operatorname{Spec} B$和点$y$使用相同的命题。$\kappa(x) \otimes_R \kappa(y)$的谱同胚于$x$和$y$上的点集，且剩余域同样相同，如@sec:aff-fibres中所述。

   *基域。* 从$\kappa(s)$到一个环的同态由其与$R \to \kappa(s)$的复合决定，因为$\kappa(s)$中的元素是$R$中元素之像的分数。所以，从$\kappa(x)$和$\kappa(y)$到一个环的两个同态在$R$上一致，当且仅当它们在$\kappa(s)$上一致。由@thm:tnsm-algebra的第3部分可知，环$\kappa(x) \otimes_R \kappa(y)$和$\kappa(x) \otimes_{\kappa(s)} \kappa(y)$具有相同的泛性质。因此它们相等。
2. 两个因子都是在$\kappa(s)$上的非零向量空间。根据@thm:tnsm-free，两个基的元素的张量构成张量积的一个基。
:::

所以，$X \times_S Y$中位于$(x, y)$上的点，就是两个域的张量积的素理想。这个环可以有一个素理想，也可以有多个或无穷多个。它可以含有幂零元素，尽管两个因子都是域。但它永远不是零环。

::: example ex:fpr-fields (域的谱的乘积)
1. *两个点。* 由@prop:tnsm-cc，$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} = \mathbb{C} \times \mathbb{C}$。因此$\operatorname{Spec}\mathbb{C} \times_{\mathbb{R}} \operatorname{Spec}\mathbb{C}$有两个点，对应一对。集合$\operatorname{Hom}_{\mathbb{R}}(\operatorname{Spec}\mathbb{C}, \operatorname{Spec}\mathbb{C})$有两个元素，即恒等映射和共轭$c$。这两个点是映射$(\mathrm{id}, \mathrm{id})$和$(\mathrm{id}, c)$的像。
2. *一个幂零函数。* 设$k = \mathbb{F}_p(t)$和$K = k(u)$满足$u^p = t$，因此$K = \mathbb{F}_p(t^{1/p})$。由@ex:tnsm-inseparable知，$K \otimes_k K = K[\varepsilon]/(\varepsilon^p)$，其中$\varepsilon = u \otimes 1 - 1 \otimes u$。所以$\operatorname{Spec} K \times_k \operatorname{Spec} K$有一个点，且它不是约化的。
3. *无穷多个点。* 设$n \ge 1$和$K_n = \mathbb{Q}(\sqrt[n]{2}) = \mathbb{Q}[x]/(x^n - 2)$。多项式$x^n - 2$在$\mathbb{Q}$上不可约，并且在$\mathbb{C}$中有$n$个根。所以由@thm:tnsm-fields得$K_n \otimes_{\mathbb{Q}} \mathbb{C} = \mathbb{C}^n$。因此$\mathbb{C} \otimes_{\mathbb{Q}} \mathbb{C} = \mathbb{C} \otimes_{K_n} (K_n \otimes_{\mathbb{Q}} \mathbb{C})$是$n$个环$\mathbb{C} \otimes_{K_n} \mathbb{C}$的乘积，其中没有一个环是$0$。这对每个$n$都成立，所以$\operatorname{Spec}\mathbb{C} \times_{\mathbb{Q}} \operatorname{Spec}\mathbb{C}$有无穷多个点。
4. *没有点。* 对于不同的素数$p$和$q$，我们有$\mathbb{F}_p \otimes_{\mathbb{Z}} \mathbb{F}_q = 0$，因为$p$和$q$在其中都是$0$。所以$\operatorname{Spec}\mathbb{F}_p \times_{\mathbb{Z}} \operatorname{Spec}\mathbb{F}_q = \varnothing$。这两个点在$\operatorname{Spec}\mathbb{Z}$中的像不同，所以没有点对。同样，$X \times_{\mathbb{Z}} Y = \varnothing$对$\mathbb{F}_p$上的任意概形$X$和$\mathbb{F}_q$上的任意概形$Y$都成立。
:::

## 两条直线的乘积

::: example ex:fpr-plane (点比点对多)
设$k$是代数闭域。平面是$\mathbb{A}^2_k = \mathbb{A}^1_k \times_k \mathbb{A}^1_k$，投影是坐标$x$和$y$。设$\eta$是直线的泛点。我们按平面中各点对应的点对来分类。

1. *在闭点构成的点对$(a, b)$之上。* 这里$k \otimes_k k = k$，所以只有一个点$(x - a, y - b)$。
2. *在$(a, \eta)$之上。* 这里$k \otimes_k k(y) = k(y)$。这个点是竖直直线$x = a$的泛点。在$(\eta, b)$之上，我们得到一条水平直线的泛点。
3. *在$(\eta, \eta)$之上。* 环$k(x) \otimes_k k(y)$是$k[x, y]$在非零多项式的乘积$g(x)h(y)$处的局部化。它的素理想就是$k[x, y]$中不包含这种乘积的素理想。它们是$(0)$以及所有既不是竖直线也不是水平线的不可约曲线$F = 0$的理想$(F)$。

所以，对角线$x = y$、抛物线$y = x^2$以及整个平面的泛点都位于点对$(\eta, \eta)$之上（@fig:fpr-product-points）。拓扑也不是乘积拓扑。对角线在平面中是闭集。在两个空间的乘积中，围绕点对$(a, b)$（其中$a \neq b$）的每个开集都包含点对$(c, c)$，因为直线上任意两个非空开集都相交。所以对角线在那里不是闭集。
:::

::: figure fig:fpr-product-points {fig=g13-fpr-product-points width=0.72}
这是代数闭域$k$上平面中的点对应两条直线上点对的示意图。直线的泛点画在两端，用空心圆点表示。在$(\eta, \eta)$之上，有平面的泛点，以及所有非竖直、非水平曲线的泛点，例如对角线。方框中画出了$(\eta, \eta)$之上的三个点。
:::

域谱的态射可以解释第三种情况。对于$k$上的域$K$，从$\operatorname{Spec} K$到平面的$k$-态射是一个点对$(a, b) \in K^2$。如果$a$和$b$在$k$上都超越，那么它们都映到$\eta$。平面中的这个点仍能记住$a$和$b$是否满足某个方程$F(a, b) = 0$。

## 某点的纤维

::: definition def:fpr-fibre (态射的纤维)
设$f : X \to S$是态射，$s \in S$。态射$f$在$s$上的**纤维**是由如下定义的一个$\kappa(s)$-概形
$$ X_s = X \times_S \operatorname{Spec}\kappa(s) . $$ {#eq:fpr-fibre}
:::

::: lean def:fpr-fibre
:::

由@prop:fpr-points应用于$\operatorname{Spec}\kappa(s)$的唯一一点，$X_s$的点就是满足$f(x) = s$的点$x \in X$，每个$x$对应一个，且剩余域相同。投影$X_s \to X$是到$f^{-1}(s)$的同胚。为验证拓扑，取仿射开集$\operatorname{Spec} R \ni s$和$\operatorname{Spec} B \subseteq f^{-1}(\operatorname{Spec} R)$。$X_s$在$\operatorname{Spec} B$上的开部分是$\operatorname{Spec}(B \otimes_R \kappa(s))$，而@prop:aff-fibre适用于它。所以新纤维在仿射部分上就是@sec:aff-fibres的纤维。特别地，$X_s = \varnothing$当且仅当$s$不在$f$的像中。

态射$f : X \to S$是一族概形$X_s$，每个点$s$上各有一个。即使对于两条直线之间的映射，各成员也可能不同。

::: example ex:fpr-square-map (正方形映射的纤维)
设$f : \mathbb{A}^1_{\mathbb{R}} \to \mathbb{A}^1_{\mathbb{R}}$是态射$x \mapsto x^2$，即$\mathbb{R}[t] \to \mathbb{R}[x]$，其中$t \mapsto x^2$。点$t = a$上的纤维是$\operatorname{Spec}\mathbb{R}[x]/(x^2 - a)$（@fig:fpr-square-map）。

1. 对于$a = 1$，环是$\mathbb{R} \times \mathbb{R}$，即两个剩余域为$\mathbb{R}$的点。
2. 对于$a = 0$，它是$\mathbb{R}[x]/(x^2)$。纤维是一个点，重数为$2$。
3. 对于$a = -1$来说是$\mathbb{C}$。纤维是一个点，其剩余域的度为$2$。
4. 在一般点上，该环是$\mathbb{R}(t)[x]/(x^2 - t) = \mathbb{R}(x)$，是$\mathbb{R}(t)$上的次数为$2$的域。

实分析看到两个点、一个点和没有点。正如@prop:aff-fibre-degree所述，在所有情况下，纤维的环在剩余域上的维数都是$2$。
:::

::: figure fig:fpr-square-map {fig=g13-fpr-square-map width=0.95}
$x \mapsto x^2$在$a = -1$、$0$和$1$上的纤维。映射的图像被旋转，使一个纤维成为位于$a$上方的点集。在$-1$上方有一个剩余域为$\mathbb{C}$的点，在$0$上方有一个二重点，在$1$上方有两个点。
:::

::: example ex:fpr-hyperbolas (一组双曲线)
设$k$是域，设$f : \mathbb{A}^2_k \to \mathbb{A}^1_k$是态射$(x, y) \mapsto xy$。纤维$t = c$上的纤维是曲线$xy = c$（@fig:fpr-hyperbolas）。

1. 对于$c \in k^\times$，环是$k[x, y]/(xy - c) = k[x, x^{-1}]$，因为$y = cx^{-1}$。所以这些纤维都同构于去掉一个点的直线。
2. 对于$c = 0$，环是$k[x, y]/(xy)$，纤维是两条坐标轴的并。它连通且可约。
3. 在泛点上，环是$k(t)[x, x^{-1}]$。这里$k[x, y] \otimes_{k[t]} k(t)$是$k[x, y]$在$xy$中非零多项式处的局部化。

泛纤维看起来像第1部分中的纤维。在$0$上的特殊纤维不同：一条双曲线变成两条相交的直线。
:::

::: figure fig:fpr-hyperbolas {fig=g13-fpr-hyperbolas width=0.95}
$(x, y) \mapsto xy$在$t = -1$、$-1/4$、$0$、$1/4$和$1$处的纤维的实点。当$t \to 0$时，双曲线趋近于两条坐标轴。
:::

::: check chk:fpr-points
1. $\operatorname{Spec}\mathbb{Q}(\sqrt[3]{2}) \times_{\mathbb{Q}} \operatorname{Spec}\mathbb{Q}(\sqrt[3]{2})$有多少个点？哪些次数的剩余域在$\mathbb{Q}$上？
2. 设$k$是代数闭的。哪些$\mathbb{A}^2_k$中的点与$xy = 1$的通用点对应相同的点对？
3. 求$\mathbb{A}^1_k \to \mathbb{A}^1_k$、$x \mapsto x^3 - x^2$在$0$处的纤维，其中$k$是一个域。
4. 哪些点在$\mathbb{A}^1_{\mathbb{R}} \times_{\mathbb{R}} \mathbb{A}^1_{\mathbb{R}}$上投影到点对$(x^2 + 1)$和$(y^2 + 1)$上？
:::
