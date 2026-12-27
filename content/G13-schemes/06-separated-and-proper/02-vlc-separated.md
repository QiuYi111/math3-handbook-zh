---
title: 分离态射
---

## 直线的对角线

仿射线与自身的乘积是平面 $\operatorname{Spec} k[x, y]$。对角线 $\{x = y\}$在其中是闭集，其理想为 $(x - y)$。现在设 $X$为具有两个原点的直线，其组成部分为 $U_1 = \operatorname{Spec} k[t]$和 $U_2 = \operatorname{Spec} k[u]$。乘积 $X \times_k X$被四个平面 $U_i \times_k U_j$所覆盖。在 $U_1 \times_k U_2$中，对角线上的一个点是位于 $X$且同时在 $U_1$和 $U_2$中的一个点。因此，在那里对角线是直线 $t = u$去掉点 $(0, 0)$（@fig:vlc-diagonal）。它不是闭集。缺失的点是两个原点构成的点对 $(o_1, o_2)$。

::: figure fig:vlc-diagonal {fig=g13-vlc-diagonal width=0.95}
有两个原点的直线在覆盖乘积的四个平面上的对角线。在平面$U_1 \times U_1$和$U_2 \times U_2$中，它是闭的直线。在平面$U_1 \times U_2$和$U_2 \times U_1$中，缺少点对$(o_1, o_2)$和$(o_2, o_1)$。它们是两个空心小圆圈。
:::

对拓扑空间$X$，对角线在乘积$X \times X$中是闭集，当且仅当$X$是豪斯多夫空间。概形的乘积比乘积拓扑有更多的闭集。因此我们可以保留这个条件，但改用概形的乘积，而不管那些分离两点的开集。

## 对角线是一个浸入。

设$f : X \to S$是一个态射，并设$p$和$q$是$X \times_S X$的两个投影。$f$的**对角态射**是态射$\Delta_X = (\mathrm{id}_X, \mathrm{id}_X)$，即@eq:fpr-diagonal上的态射。对于$X$的开集$U$和$V$，我们用$U \times_S V$表示$X \times_S X$的开子概形$p^{-1}(U) \cap q^{-1}(V)$。

::: proposition prop:vlc-diagonal (对角线是一个浸入。)
设$f : X \to S$是概形之间的态射。

1. 对于$X$的开集$U$和$V$，有$\Delta_X^{-1}(U \times_S V) = U \cap V$。
2. 存在$X \times_S X$的开子概形$O$，使得$\Delta_X$是先作闭浸入$X \to O$、再与$O$的包含映射复合的映射。所以$\Delta_X$是浸入。
3. $\Delta_X$是闭浸入当且仅当集合$\Delta_X(X)$在$X \times_S X$中是闭集。
:::

::: proof
1. 点$x$位于左侧，当且仅当$p(\Delta_X(x)) = x$在$U$中，且$q(\Delta_X(x)) = x$在$V$中。
2. 取$S$的仿射开集$W = \operatorname{Spec} R$和$X$的仿射开集$U = \operatorname{Spec} A$，满足$f(U) \subseteq W$。由@thm:fpr-existence得$U \times_S U = \operatorname{Spec}(A \otimes_R A)$。由第1部分，它在$\Delta_X$下的原像是$U$。态射$U \to U \times_S U$来自乘法$A \otimes_R A \to A$，$a \otimes b \mapsto ab$。这是满射，所以$U \to U \times_S U$是闭浸入。令$O$为所有这些集合$U \times_S U$的并。这些集合$U$覆盖$X$，所以$\Delta_X(X) \subseteq O$。态射是否为闭浸入，可以在目标的开覆盖上检验。所以$X \to O$是闭浸入。
3. 一个闭浸入具有闭图像。反之，设$\Delta_X(X)$为闭集。则$O$与$\Delta_X(X)$的补集构成$X \times_S X$的一个开覆盖。在$O$上，该态射是闭浸入（由第2部分可知）。在补集上，它是从空方案出发的态射，这也是一种闭浸入。
:::

::: lean prop:vlc-diagonal
:::

::: definition def:vlc-separated (分离态射)
态射$f : X \to S$的对角态射$\Delta_X : X \to X \times_S X$是闭浸入时，称它为**分离态射**。这时也说$X$在$S$上*分离*。概形在$\operatorname{Spec}\mathbb{Z}$上分离时，称它为*分离的*。
:::

::: lean def:vlc-separated
:::

由第3部分，这是对一个子集的条件。$A \otimes_R A \to A$的核由元素$a \otimes 1 - 1 \otimes a$生成。因为若$\sum_i a_ib_i = 0$，则$\sum_i a_i \otimes b_i = \sum_i (a_i \otimes 1)(1 \otimes b_i - b_i \otimes 1)$。这些元素是对角线的方程，正如$x - y$是直线的方程。

## 在仿射小块上检验

::: proposition prop:vlc-cover (覆盖上的分离性) {lean="none: the proof is long and is left to a later pass"}
设 $S = \operatorname{Spec} R$，设 $X = \bigcup_i U_i$为一个仿射开集的覆盖。则 $X$在 $S$上是分离的，当且仅当对任意 $i$和 $j$，交集 $U_i \cap U_j$是仿射的，且同态
$$ \mathcal{O}_X(U_i) \otimes_R \mathcal{O}_X(U_j) \to \mathcal{O}_X(U_i \cap U_j) , \qquad a \otimes b \mapsto a|_{U_i \cap U_j} \, b|_{U_i \cap U_j} $$ {#eq:vlc-cover}
是满射的。
:::

::: proof
仿射开集$U_i \times_S U_j = \operatorname{Spec}(\mathcal{O}_X(U_i) \otimes_R \mathcal{O}_X(U_j))$覆盖$X \times_S X$，且$U_i \times_S U_j$在$\Delta_X$下的原像是$U_i \cap U_j$。所以$\Delta_X$是闭浸入，当且仅当所有态射$U_i \cap U_j \to U_i \times_S U_j$都是闭浸入。由@thm:fpr-closed-affine，到仿射概形的态射是闭浸入，当且仅当它的源是仿射的且环同态是满射。
:::

::: example ex:vlc-two-gluings (同样的部分，两个结果)
将$U_1 = \operatorname{Spec} k[t]$和$U_2 = \operatorname{Spec} k[u]$沿$D(t)$和$D(u)$粘合。

1. 由$u = t$，得到有两个原点的直线。对于$U_1$和$U_2$的同态@eq:vlc-cover是$k[t] \otimes_k k[u] \to k[t, t^{-1}]$，其中$t \mapsto t$且$u \mapsto t$。它的像是$k[t]$，所以$X$在$k$上不分离。我们来计算对角线在$U_1 \times_k U_2$中的闭包。在对角线上为零的多项式$g(t, u)$满足$g(t, t) = 0$，所以它是$t - u$的倍数。因此闭包是整条直线$t = u$，其中包含点对$(o_1, o_2)$。
2. 由$u = t^{-1}$得$\mathbb{P}^1_k$。现在$u \mapsto t^{-1}$，且该同态是满射。所以$\mathbb{P}^1_k$在$k$上是分离的。
3. 有两个原点的平面不分离，原因不同。它的两个平面在去掉原点的平面中相交，而它不是仿射的（@ex:schm-two-origins）。
:::

::: proposition prop:vlc-examples (最初的分离态射)
1. 仿射态射是分离的。因此，闭浸入和有限态射都是分离的。
2. 浸入是分离的。
3. 对于每个方案$S$和每个$n \ge 0$，映射$\mathbb{P}^n_S \to S$是分离的。
:::

::: proof
设$S = \bigcup_i S_i$是开覆盖，并设$X_i$是$S_i$在$X$中的原像。开集$X_i \times_{S_i} X_i$覆盖$X \times_S X$，且$\Delta_X$限制为$\Delta_{X_i}$。所以一个态射是分离的，如果它的限制$X_i \to S_i$是分离的。我们可以假设$S = \operatorname{Spec} R$。

1. 然后 $X = \operatorname{Spec} A$ 是仿射的，且 @prop:vlc-cover 适用于只有一个成员的覆盖。
2. 如果两个态射$T \to X$到$S$的复合相同，且$X \to S$是浸入，则这两个态射相等。所以$X$本身具有$X \times_S X$的性质，且$\Delta_X$是同构。
3. 用仿射开集$U_i$覆盖$\mathbb{P}^n_R$，这些开集对应@eq:schm-pieces的环$A_i = R[x_0/x_i, \dots, x_n/x_i]$。对应$i$和$j$的集合的交是仿射的，其环是$A_i$加上$x_j/x_i$的逆元（@eq:schm-overlap）。这个逆元是$x_i/x_j \in A_j$。所以该环由$A_i$和$A_j$的像生成。
:::

::: lean prop:vlc-examples
:::

::: proposition prop:vlc-separated-rules (分离态射的规则)
1. 分离态射是目标空间上的局部性质。它们在基变换和复合下保持不变。
2. 设$f : X \to Y$和$g : Y \to S$为态射。若$g \circ f$是分离的，则$f$是分离的。
:::

::: proof
1. @prop:vlc-examples的证明表明该性质在目标上是局部的。对于态射$S' \to S$和$X' = X \times_S S'$，概形$X' \times_{S'} X'$是$(X \times_S X) \times_S S'$，从取值为$T$的点可以看出这一点。所以$\Delta_{X'}$是$\Delta_X$的基变换，而闭浸入在基变换下保持（@prop:fpr-immersions）。复合见@exr:vlc-composition。
2. $X \times_Y X$的$T$-值点，是$X \times_S X$的$T$-值点$(a, b)$，且满足$f \circ a = f \circ b$。因此，态射$m : X \times_Y X \to X \times_S X$是浸入$\Delta_Y : Y \to Y \times_S Y$的基变换。所以它是浸入，且是单射。$g \circ f$的对角线是$m \circ \Delta$，其中$\Delta$是$f$的对角线。因此，$\Delta(X)$是闭集在$m$下的原像，因而是闭集。
:::

::: lean prop:vlc-separated-rules
:::

由这些规则，仿射概形$S$上的概形在$S$上分离，当且仅当它在$\operatorname{Spec}\mathbb{Z}$上分离。因此在仿射基上，“分离”一词不必提及基。

## 准分离是更弱的条件

第五章称$f$为准分离的，如果仿射开集的原像是准分离概形（@def:mph-quasi-compact）。这个名称可由对角线来解释。

::: proposition prop:vlc-quasi-separated (拟分离性与对角线)
态射$f : X \to S$是准分离的，当且仅当$\Delta_X : X \to X \times_S X$是准紧的。因此，分离态射都是准分离的。
:::

::: proof
集合$U \times_S V$本身是仿射的，其中$W \subseteq S$、$U, V \subseteq f^{-1}(W)$是仿射开集，并且它们覆盖$X \times_S X$。$U \times_S V$在$\Delta_X$下的原像是$U \cap V$。若$f$是准分离的，则所有这些$U \cap V$都是准紧的，且由@thm:mph-affine-local可知$\Delta_X$是准紧的。反之，设$\Delta_X$是准紧的，设$W \subseteq S$是仿射开集，设$P$与$Q$是$f^{-1}(W)$中的准紧开子集。它们是仿射开集$U_i$与$V_j$的有限并。每个$U_i \cap V_j$都是某个仿射开集的原像，因此是准紧的。所以$P \cap Q$是准紧的。

由@cor:fpr-closed-pieces，闭浸入是仿射的，因此是准紧的。这就给出了最后的结论。
:::

::: lean prop:vlc-quasi-separated
:::

## G7中的簇

设$k$是代数闭域。由@thm:schm-varieties，$k$上有限型的约化概形$Y$等同于一个预簇$Y_0$，即它的闭点集。G7中的分离预簇，正是在$Y_0 \times Y_0$中对角线为闭集的那些预簇（@def:vspc-variety）。

::: proposition prop:vlc-g7 (两个定义一致) {lean="none: the statement compares with the definition of G7, a link that is left to a later pass"}
设$k$是一个代数闭域，$Y$是$k$上的有限型约化方案。则$Y$在$k$上是分离的，当且仅当$Y_0$是分离的预流形。
:::

因此，函子$Y \mapsto Y_0$给出了$k$上有限型的约化分离概形与G7中的簇之间的等价。证明是@exr:vlc-g7。它把@prop:vspc-products中预簇的乘积与$Y \times_k Y$作比较。$Y \times_k Y$的闭点正是闭点对。$Y \times_k Y$的闭集由它的闭点决定（@lem:schm-closed-points）。

::: check chk:vlc-separated
1. 为什么仿射概形之间的态射都是分离的？
2. 将三个$\mathbb{A}^1_k$的副本沿原点的补集按恒等映射粘合。对角线闭包中有多少个点不在对角线上？
3. 设$X \to S$是态射，使得$X \to X \times_S X$是开浸入且像为闭集。$X \to S$是分离的吗？
4. 设$S$是有两个原点的直线。恒等态射$S \to S$是分离的吗？$S \to \operatorname{Spec} k$是分离的吗？
:::
