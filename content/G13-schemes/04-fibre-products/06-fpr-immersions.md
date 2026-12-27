---
title: 浸入
---

## 开浸入与闭浸入

方案的开子集只有一种方式成为方案。闭子集则不同：在直线上的点$x = 0$处，有环$k[x]/(x)$、$k[x]/(x^2)$、$k[x]/(x^3)$等等。因此，方案的闭部分需要把函数层作为数据的一部分。

::: definition def:fpr-immersions (浸入)
设$i : Z \to X$是方案间的态射。

1. $i$是**方案的开浸入**，如果它是$Z$到$X$的一个开子方案的同构。
2. 如果$i(Z)$在$X$中是闭的，映射$i : Z \to i(Z)$是同胚，且层同态$\mathcal{O}_X \to i_*\mathcal{O}_Z$是满射，则称$i$为**方案的闭浸入**。
3. $i$是**方案的浸入**，如果它是闭浸入$Z \to U$后接开浸入$U \to X$。

$X$的**闭子方案**是一个闭浸入$i : Z \to X$。两个闭浸入$i$和$i'$给出同一个闭子方案，当且仅当存在同构$u$使$i' = i \circ u$成立。
:::

::: lean def:fpr-immersions
:::

层同态是满射，当且仅当它在所有茎上都是满射。设$i : Z \to i(Z)$是到闭集上的同胚。$i_*\mathcal{O}_Z$在$x = i(z)$处的茎是$\mathcal{O}_{Z, z}$，在$i(Z)$外的点处是$0$。所以条件2的第三部分说明：对每个$z \in Z$，$\mathcal{O}_{X, i(z)} \to \mathcal{O}_{Z, z}$都是满射。特别地，$z$和$i(z)$有相同的剩余域。

开浸入或闭浸入的条件可以在$X$的一个开覆盖的每个成员上检验。如果$X = \bigcup_j U_j$，且每个$i^{-1}(U_j) \to U_j$都是闭浸入，那么$i$也是闭浸入。这是因为“闭”、“到像上的同胚”和茎上的条件是$X$上的局部条件。

::: pitfall pit:fpr-surjective-sheaf (在茎上是满射)
闭浸入不必在全局函数上是满射。设$Z$是$\mathbb{P}^1_k$的两个闭点$0$和$\infty$的并，且$\mathcal{O}(Z) = k \times k$。$\mathbb{P}^1_k$上的全局函数只有常数，因此$k \to k \times k$不是满射。对于仿射$X$，下一定理排除了这种情况。
:::

## 仿射方案的闭子方案

::: theorem thm:fpr-closed-affine (仿射方案的闭子方案) {lean="none: the proof is long and is left to a later pass"}
设 $X = \operatorname{Spec} A$。

1. 对于$A$中的每一个理想$I$，映射$\operatorname{Spec} A/I \to X$是一个闭浸入，其像为$V(I)$。
2. 设$i : Z \to X$是闭浸入。则$Z$是仿射的，且$A \to \Gamma(Z, \mathcal{O}_Z)$是满射。设其核为$I$，则$Z = \operatorname{Spec} A/I$是一个闭子方案。
3. 所以$I \mapsto \operatorname{Spec} A/I$是从$A$的理想到$X$的闭子方案的双射。映射$\operatorname{Spec} A/J \to X$通过$\operatorname{Spec} A/I$分解，当且仅当$I \subseteq J$。
:::

理想$I = A$属于空方案，$I = (0)$属于$X$。

::: proof
1. 由@prop:aff-closed的第1部分，该映射是到闭集$V(I)$上的同胚。在素理想$\mathfrak{p} \in V(I)$处，茎上的同态是$A_{\mathfrak{p}} \to A_{\mathfrak{p}}/IA_{\mathfrak{p}}$，它是满射。
2. 设$B = \Gamma(Z, \mathcal{O}_Z)$，并设$\varphi : A \to B$是$i$给出的同态。由@eq:aff-preimage，对$g \in A$有$i^{-1}(D(g)) = Z_{\varphi(g)}$。

   *形如$Z_{\varphi(g)}$的仿射部分。* 设$x \in X$。我们寻找$g \in A$，使其满足$x \in D(g)$和$Z_{\varphi(g)}$且为仿射。若$x \notin i(Z)$，则存在以$x$为中心的基本开集$D(g)$，它不与闭集$i(Z)$相交。于是$Z_{\varphi(g)} = \varnothing$，这是零环的仿射方案。若$x = i(z)$，取$z$在$Z$中的一个仿射开邻域$W$。由于$i$是其像上的同胚，故$i(W) = i(Z) \cap O$对$X$的开集$O$成立。取$g$使得$x \in D(g) \subseteq O$成立。则$Z_{\varphi(g)} = i^{-1}(D(g)) \subseteq W$。因此$Z_{\varphi(g)}$是仿射方案$W$中函数$\varphi(g)|_W$的基本开集，且为仿射。

   *概形$Z$是仿射的。* 第一步中的集合$D(g)$覆盖了$X$，且$X$是拟紧的（@prop:prsp-quasi-compact）。因此其中有限多个，即$D(g_1), \dots, D(g_n)$，覆盖了$X$。于是$g_1, \dots, g_n$生成理想$A$。元素$\varphi(g_1), \dots, \varphi(g_n)$生成理想$B$，因为$\varphi$把方程$1 = \sum_j c_jg_j$映为$B$中的相应方程。集合$Z_{\varphi(g_j)}$是仿射的。由@thm:schm-affine-criterion，$Z$是仿射的，所以$Z = \operatorname{Spec} B$。

   *同态$\varphi$是满射。* 由@prop:lclz-exact-local，只需对$A$的每个素理想$\mathfrak{p}$，证明$A_{\mathfrak{p}} \to B_{\mathfrak{p}} = B \otimes_A A_{\mathfrak{p}}$是满射。事实是：$B_{\mathfrak{p}}$的素理想，就是满足$\varphi^{-1}(\mathfrak{q}') \subseteq \mathfrak{p}$的$B$的素理想$\mathfrak{q}'$。这一条件表示$\mathfrak{p}$属于点$i(\mathfrak{q}')$的闭包。若$\mathfrak{p} \notin i(Z)$，则不存在这样的$\mathfrak{q}'$，因为$i(Z)$是闭的。所以$B_{\mathfrak{p}} = 0$。若$\mathfrak{p} = i(\mathfrak{q})$，则$\mathfrak{q}$属于$\mathfrak{q}'$的闭包，因为$i$是到$i(Z)$上的同胚。所以$\mathfrak{q}' \subseteq \mathfrak{q}$。因此$B_{\mathfrak{p}}$是局部环，其中$B \setminus \mathfrak{q}$的元素都是单位，且$B_{\mathfrak{p}} = B_{\mathfrak{q}}$。同态$A_{\mathfrak{p}} \to B_{\mathfrak{q}}$是$i$在茎上的同态，它是满射。

   所以$\varphi$给出一个同构$A/I \to B$，而$\operatorname{Spec} B \to \operatorname{Spec} A/I$在$X$上是同构。
3. 由第2部分可知，每个闭子概形都来自一个理想。@prop:aff-closed的第4部分是关于因式分解的陈述。如果$I$和$J$给出同一个闭子概形，则$I \subseteq J$，并且$J \subseteq I$。
:::

@fig:fpr-closed展示了一维直线的闭子概形。对于域$k$上的一维直线，除$(0)$外的理想都是形如$(F)$的理想，其中$F$是首一多项式。因此，不是整条直线的闭子概形，就是有限个闭点组成的集合，每个点带一个重数。在多个变量的情形下，情况更复杂：$k[x, y]$中的理想$(x, y^2)$和$(x^2, xy, y^2)$，与$(x, y)$有相同的零点集。

::: figure fig:fpr-closed {fig=g13-fpr-closed width=0.95}
线$\operatorname{Spec} k[x]$的闭子方案及其理想。较大的理想对应较小的子方案。某点周围的圆盘表示重数。
:::

::: corollary cor:fpr-closed-pieces (仿射部分上的闭子方案) {lean="none: the proof is long and is left to a later pass"}
设$i : Z \to X$为闭浸入，$U = \operatorname{Spec} A$是$X$的一个仿射开集。则对$A$的理想$I$，有$i^{-1}(U) = \operatorname{Spec} A/I$。特别地，$i^{-1}(U)$是仿射的。态射$g : T \to X$通过$i$的分解方式至多有一种。
:::

::: proof
限制$i^{-1}(U) \to U$是一个闭浸入，且@thm:fpr-closed-affine适用。对于最后一句话，令$h, h' : T \to Z$与$i \circ h = i \circ h' = g$。在$g^{-1}(U)$上，由@prop:aff-closed的第3部分可知它们相等，且集合$g^{-1}(U)$覆盖了$T$。
:::

## 组合与基变换

::: proposition prop:fpr-immersions (复合与基变换下的浸入)
1. 两个闭浸入的复合仍是闭浸入。闭浸入的基变换仍是闭浸入。
2. 同样的结论适用于开浸入和浸入。
3. 一个开浸入后接一个闭浸入是一个浸入。
:::

::: proof
1. *复合。* 对$Z \to Y \to X$，取$X$的一个仿射开集$\operatorname{Spec} A$。它在$Y$和$Z$中的原像分别是$\operatorname{Spec} A/I$和$\operatorname{Spec} A/J$，且$I \subseteq J$。因此，该复合限制在$X$的一个仿射覆盖的每个成员上，都是闭浸入。

   *基变换。* 设$i : Z \to X$为闭浸入，$g : X' \to X$。取$X$的仿射开集$U = \operatorname{Spec} A$和$X'$的仿射开集$U' = \operatorname{Spec} A'$，满足$g(U') \subseteq U$。设$i^{-1}(U) = \operatorname{Spec} A/I$。由@lem:fpr-open和@lem:fpr-affine，$U'$在$Z \times_X X'$中的原像为$A/I \otimes_A A' = A'/IA'$的谱。因此它是$U'$的闭子概形。集合$U'$覆盖$X'$。
2. 对开浸入，复合由定义即可看出；基变换则见@ex:fpr-open-intersection。浸入$Z \to U \to X$的基变换为$Z' \to g^{-1}(U) \to X'$，即先闭浸入，再开浸入。对浸入的复合，需要用到第3部分。
3. 设$V \to Z$为开浸入，$Z \to X$为闭浸入。由于$Z$带有$X$的子空间拓扑，存在开集$O \subseteq X$，使得$V = Z \cap O$成立。则$V \to O$是$Z \to X$到$O$的基变换，因此是闭浸入。它后面接着开浸入$O \to X$。

*第2部分，浸入的复合。* 设$Y \to V \to Z \to U \to X$中的四个态射依次为闭、开、闭、开。由第3部分，可以把$V \to Z \to U$换成$V \to O \to U$，先闭后开。现在$Y \to V \to O$是闭浸入，$O \to U \to X$是开浸入。
:::

::: lean prop:fpr-immersions
:::

浸入定义中两种态射的先后顺序是有讲究的。由第3部分，另一种顺序也给出浸入。但并非每个浸入都能写成一个开浸入后接一个闭浸入。Stacks 项目有一个反例：一个非 Noether 概形$X$上的$Z$不是约化的([@stacksproject2026, Tag 01QW])。在@sec:fpr-reduced中我们会看到，当$Z$是约化时，两种顺序一致。

## 相交

::: definition def:fpr-intersection (闭子概形的相交) {lean="none: the definition is left to a later pass, with the results that use it"}
设$Z$和$Z'$是$X$的闭子概形。它们的**概形论交集**是$Z \cap Z' = Z \times_X Z'$。
:::

由@prop:fpr-immersions，态射$Z \times_X Z' \to Z' \to X$使它成为$X$的闭子概形。到$X$的态射通过$Z \cap Z'$分解，当且仅当它既通过$Z$分解，又通过$Z'$分解。由@prop:fpr-points，其底层集合是两个集合的交集。在仿射部分上，它由两个理想之和给出（@exr:fpr-sum-ideals）。

::: example ex:fpr-conic-lines (圆锥曲线与过一点的直线)
设$k$是一个域。方程为$x^2 = yz$的圆锥曲线$Q$和方程为$y = cz$（$c \in k$）的直线$L_c$，是$\mathbb{P}^2_k$的闭子概形。在三个仿射部分上，各有一个坐标取$1$，方程生成一个理想。在两个部分的交叠上，这两个方程相差一个单位，所以理想在那里一致。这些部分粘成一个闭子概形，如下一节中@lem:fpr-ideals的证明那样。在部分$z = 1$上，它们的理想分别是$(y - x^2)$和$(y - c)$。若一个点同时满足$z = 0$，则$x^2 = 0$且$y = 0$，所以这样的点不存在。因此
$$ Q \cap L_c = \operatorname{Spec} k[x]/(x^2 - c) . $$ {#eq:fpr-conic-line}
所有直线$L_c$都经过点$(1 : 0 : 0)$，该点不在$Q$上。当$k = \mathbb{R}$或$c > 0$时，交集有两个点；当$c < 0$时，交集是一个点，剩余域为$\mathbb{C}$。直线$L_0$是切线，而$Q \cap L_0 = \operatorname{Spec} k[x]/(x^2)$记下了这一点（@fig:fpr-nonreduced-intersection）。在@eq:fpr-conic-line中，环的维数在所有情形下都是$2$。这正是 Bézout 定理中的数$2 \cdot 1$，切线也不需要特殊处理。
:::

::: figure fig:fpr-nonreduced-intersection {fig=g13-fpr-nonreduced-intersection width=0.95}
在部分$z = 1$中，圆锥曲线$y = x^2$与直线$y = 1$、$y = 0$、$y = -1$。它们的交集分别是两个点、一个二重点，以及一个剩余域为$\mathbb{C}$的点；这个点在实图形中是看不到的。
:::

::: check chk:fpr-immersions
1. $\operatorname{Spec}\mathbb{Z}$的哪些闭子概形，其底层集合是$\{(2), (3)\}$？
2. $\operatorname{Spec} k[x, 1/x] \to \operatorname{Spec} k[x]$是闭浸入、开浸入还是两者都不是？
3. 设$i$是一个闭浸入且是一个开浸入。关于它的像，你能说些什么？
4. 求曲线$y = x^3$与$y = 0$在$\mathbb{A}^2_k$中的交点。它有多少个点？其在$k$上的环的维数是多少？
:::
