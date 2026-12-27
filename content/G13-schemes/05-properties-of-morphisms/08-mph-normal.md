---
title: 正常方案与正规化
---

## 一个缺失的函数

在域$k$上的边界$y^2 = x^3$处，商$t = y/x$是一个有理函数带有$t^2 = x$。因此$t$是环$k[x, y]/(y^2 - x^3)$上的整数元素。但$t$不在这个环中，该环是$k[t^2, t^3]$。数论中同样存在这种情况：数$\varphi = (1 + \sqrt{5})/2$满足$\varphi^2 = \varphi + 1$，它是环$\mathbb{Z}[\sqrt{5}]$中元素的分数形式，但本身不是该环的元素。若一个整环$A$的每个属于其分式域且在$A$上整的元素都属于$A$（@def:intx-normal），则称该整环为积分闭合的。

::: definition def:mph-normal (正常方案)
一个方案$X$是**正常方案**，如果对每个$x \in X$，其局部环$\mathcal{O}_{X,x}$都是整闭整环。
:::

::: lean def:mph-normal
:::

::: proposition prop:mph-normal-affine (仿射片上的正常方案) {lean="none: the proof is long and is left to a later pass"}
1. 一个域$A$的方案$\operatorname{Spec} A$是正常的，当且仅当$A$是整闭的。
2. 积分方案$X$是正常的，当且仅当某个由非空仿射开集组成的覆盖中的每个成员$U$都满足$\mathcal{O}_X(U)$是整闭的。于是，对每个非空开集$U$，$\mathcal{O}_X(U)$都是整闭的。
:::

::: proof
第一部分是@prop:intx-normal-local的第二部分，因为局部环是$A_{\mathfrak{p}}$。第二部分的第一句话成立，因为环$\mathcal{O}_X(U)$是整环。对于最后一句话，设$U$是一个非空开集，设$c \in K(X)$在$\mathcal{O}_X(U)$上整。对每个满足$U' \ne \varnothing$的仿射开集$U' \subseteq U$，元素$c$在$\mathcal{O}_X(U')$上整，因此它属于$\mathcal{O}_X(U')$。这些函数在$K(X)$上一致，因此可以粘合为$U$上的一个函数。
:::

唯一分解整环是整闭的（@prop:intx-ufd-normal）。因此，$\operatorname{Spec}\mathbb{Z}$、$\mathbb{A}^n_k$、$\mathbb{A}^n_{\mathbb{Z}}$、$\mathbb{P}^n_k$和$\mathbb{P}^n_{\mathbb{Z}}$都是正常的。正常方案的不相交并仍是正常的，所以正常方案不必是不可约的。对于$k[x, y]/(y^2 - g(x))$，有一个利用$g$的平方因子的检验方法（@exr:mph-normal-double-cover）。

## 正规化

我们想要补充缺失的函数。在仿射开集上，取整闭包。这些部分能否拼合在一起？新环的规模有多大？

我们从第二个问题开始。@thm:intx-finite-closure关于有限整闭包，要求扩张是可分的；在非完美域上，这可能不成立。对于多项式环，有一种绕开的方法。

::: lemma lem:mph-finite-closure (多项式环的有限闭包) {lean="none: the proof is long and is left to a later pass"}
设$k$为一个域，$P = k[y_1, \dots, y_d]$为以域$F$为分式域的多项式环，$L$是$F$的有限扩张。$P$在$L$中的整闭包是一个有限$P$-模。
:::

::: proof
若$k$的特征为$0$，则$L$关于$F$可分离。环$P$是诺特环且整闭，因此@thm:intx-finite-closure得出该结论。设$k$的特征为$p > 0$，且设$\Omega$是$L$的一个代数闭包。记$L = F(a_1, \dots, a_r)$。

*更大的基域。* 通过反复使用@prop:sepn-inseparable-form，$a_i$关于$F$的最小多项式具有形式$g_i(z^q)$，其中$g_i \in F[z]$是可分离的，$q$是$p$的幂。如果我们只要求$a_i$是$g_i(z^q)$的零点，则可以取一个$q$适用于所有$i$。要从$q'$提升到更大的幂$q$，只需将$g_i$的系数替换为其指数为$q/q'$的幂。新多项式以旧零点的幂作为零点，且这些零点仍然互不相同。$g_i$的系数是$P$的多项式的商。令$k' \subseteq \Omega$为由$k$通过引入这些多项式中出现的$k$中有限多个元素的$q$次根所生成的扩张。它在$k$上是有限的。
$$ P' = k'[y_1^{1/q}, \dots, y_d^{1/q}] \subseteq \Omega , $$ {#eq:mph-purely-inseparable}
且设$E$为其分式域。元素$y_i^{1/q}$代数无关，因此$P'$是$k'$上的多项式环。它是有限$P$-模：$k'$相对于$k$的基乘以$y_i^{1/q}$中指数小于$q$的单项式生成它。

*在更大基域上的可分性。* $g_i$的每个系数都是$E$中的$q$次幂。所以$g_i(z^q) = h_i(z)^q$，其中$h_i \in E[z]$，且其次数与$g_i$的次数相同。若$h_i$的零点的$q$次幂是$g_i$的零点，那么这些零点互不相同。所以$h_i$互不相同的零点的个数等于它的次数，因而它是可分的。由于$h_i(a_i) = 0$，域$L' = E(a_1, \dots, a_r)$是$E$的有限可分扩张。

*结论。* 这个环$P'$是诺特环且整闭的。由@thm:intx-finite-closure可知，$C'$是$P'$在$L'$中的整闭包，是一个有限$P'$-模，因此也是一个有限$P$-模。$P$在$L$中的整闭包是$P$-子模，属于$C'$。环$P$是诺特环，所以这个子模是有限生成的。
:::

::: theorem thm:mph-normalization (正规化) {lean="none: the proof is long and is left to a later pass"}
设$X$是一个积分方案，其函数域为$K$，设$L$是$K$的一个代数扩张域。

1. 存在一个积分方案$X'$，其函数域为$L$，以及一个积分态射$\nu : X' \to X$，具有如下性质：对于$X$的每个非空仿射开集$U$，方案$\nu^{-1}(U)$是$\mathcal{O}_X(U)$在$L$中的积分闭包的谱。方案$X'$是正常的，且$\nu$是满射的。
2. 设$T$为正常的积分方案，$g : T \to X$为像稠密的态射，$\sigma : L \to K(T)$为$K$上的同态。存在唯一的态射$h : T \to X'$，满足$\nu \circ h = g$，且在函数域上给出$\sigma$。
3. 设$X$是域$k$上的有限型方案，且$L$在$K$上有限。则$\nu$是有限态射。
4. 设$X = \operatorname{Spec} R$，其中$R$是数域$K$的一个序。它是$K$的子环，是有限$\mathbb{Z}$-模，且以$K$为分式域。设$L$在$K$上有限。则$X' = \operatorname{Spec}\mathcal{O}_L$，其中$\mathcal{O}_L$是$L$的整数环，且$\nu$是有限的。
:::

::: proof
1. 对于一个非空仿射开集 $U = \operatorname{Spec} A$，设 $A'$ 是 $A$ 在 $L$ 中的整闭包，且设 $X'_U = \operatorname{Spec} A'$，带有从 $\nu_U$ 到 $U$ 的态射。由 @lem:intx-denominators 知，$A'$ 的分式域是 $L$。$L$ 中任一关于 $A'$ 整的元素也关于 $A$ 整，因此 $A'$ 是整闭的。对于非零的 $a \in A$，$A_a$ 在 $L$ 中的整闭包是 $A'_a$，由 @prop:intx-normal-local 的第1部分可知。所以 $\nu_U^{-1}(U_a) = X'_{U_a}$。

   设$U$和$V$是非空仿射开集。由@prop:schm-basis的第3部分，$U \cap V$可被非空开集$W$覆盖，这些开集都是二者的基本开集。在$W$上，$X'_U$和$X'_V$都是$L$的同一个子环的谱，该子环是$\mathcal{O}_X(W)$的整闭包。这个环的恒等映射给出$W$上的同构。这些同构在更小的集合上一致，因此可以粘合为$U \cap V$上的同构。余循环条件成立，因为所有映射都是$L$的子环上的恒等映射。由@thm:schm-glue我们得到方案$X'$和态射$\nu$，满足$\nu^{-1}(U) = X'_U$。

   态射$\nu$是整的。因为$A \subseteq A'$，由@thm:intx-lying-over知它是满射。方案$X'$可被若干积分方案覆盖，它们有相同的泛点$\operatorname{Spec} L$。因此它是不可约且约化的，并由@prop:schm-integral知它是积分的。由@prop:mph-normal-affine知它是正常的。
2. *仿射情形。* 设$T = \operatorname{Spec} C$和$X = \operatorname{Spec} A$。$g$的像是稠密的，所以$A \to C$是单射，且泛点映到泛点。对于$b \in A'$，元素$\sigma(b) \in K(T)$在$A$上整，因此在$C$上也整。整环$C$是整闭的，所以$\sigma(b) \in C$。因此$\sigma$限制为$A$上的同态$A' \to C$，从而得到$h$。它是唯一的，因为$C \to K(T)$是单射。

   一般情形。用非空仿射开集覆盖 $T$，这些开集的像位于 $X$ 的仿射开集内。这些片段上的映射 $h$ 在重叠区域由唯一性一致，因此可以拼接。
3. 设$U = \operatorname{Spec} A$是非空仿射开集。由@prop:nlst-finite-field-normalization，$A$在多项式环$P = k[y_1, \dots, y_d]$上有限。所以$K$和$L$都是$P$的分式域的有限扩张。$L$中$A$的整闭包$A'$，就是$L$中$P$的整闭包（@prop:intx-tower）。由@lem:mph-finite-closure知它是有限$P$-模，所以它是有限$A$-模。
4. 环$R$是有限$\mathbb{Z}$-模，分式域为$K$。因此，它在$L$中的整闭包就是$\mathbb{Z}$的整闭包，等于$\mathcal{O}_L$。扩张$L/\mathbb{Q}$是可分的，所以由@thm:intx-finite-closure知$\mathcal{O}_L$是有限$\mathbb{Z}$-模，从而是有限$R$-模。
:::

概形$X'$连同态射$\nu$称为$X$在$L$中的*正规化*。当$L = K$时，它就是**整概形**$X$的正规化。此时第2部分说明：从正规整概形到$X$的像稠密的态射，恰好有一种方式穿过正规化分解。在G7中，这对应于代数簇情形的@thm:vspc-normalization。

在更多情形下，正规化是有限态射。对$\mathbb{Z}$上有限型的任意整概形$X$，其正规化是有限态射，这由Nagata环的理论得出[@stacksproject2026，Tags 0335 和 035S]。此处不作证明。对任意诺特整概形，$\nu$是整态射，但不必是有限态射。一个例子是[@stacksproject2026，Tag 09E1]中的环$R$。

## 三种归一化

接下来两个例子计算@fig:mph-normalization的归一化。

::: figure fig:mph-normalization {fig=g13-mph-normalization width=0.95}
三种正规化。左：直线映到尖点，奇点上方只有一个点。中：直线映到结点，奇点上方有两个点。右：$\operatorname{Spec}\mathbb{Z}[\varphi]$映到$\operatorname{Spec}\mathbb{Z}[\sqrt{5}]$，在$2$、$3$、$5$和$7$处的剩余域分别为各自的剩余域。在$2$处的二重点上方有一个点，其剩余域有$4$个元素。
:::

::: example ex:mph-cusp-node (尖点与结点)
1. *尖点。* 环$A = k[x, y]/(y^2 - x^3) \cong k[t^2, t^3]$的分式域为$k(t)$，其中$t = y/x$。整闭包包含$t$，而$k[t]$是整闭的。所以$A' = k[t]$，正规化为$\mathbb{A}^1_k \to \operatorname{Spec} A$，其中$t \mapsto (t^2, t^3)$。原点上的纤维是$\operatorname{Spec} k[t]/(t^2, t^3)$，即一个二重点。该态射是双射、有限的，但不是同构（@exr:mph-bijective）。
2. *结点。* 设$2 \ne 0$是$k$中的多项式，且$A = k[x, y]/(y^2 - x^2(x + 1))$。令$t = y/x$，得$t^2 = x + 1$。所以$x = t^2 - 1$和$y = t^3 - t$都在$k[t]$中，且$A' = k[t]$。原点上的纤维由$t^2 - 1 = 0$给出，包含两个点$t = 1$和$t = -1$，即两支的斜率。
:::

::: example ex:mph-normal-root-five (两个整数上的二重点)
设$R = \mathbb{Z}[\sqrt{5}]$。由@prop:intx-quadratic知，整闭包是$\mathcal{O} = \mathbb{Z}[\varphi]$，其中$\varphi = (1 + \sqrt{5})/2$。因为$2\varphi = 1 + \sqrt{5}$，所以$2\mathcal{O} \subseteq R$。于是$R[1/2] = \mathcal{O}[1/2]$，且$\nu$在素理想$2$之外是同构。特别地，$\operatorname{Spec} R$在$5$上方的二重点在@ex:mph-root-five中是正规点。

在$2$上，概形$\operatorname{Spec} R$只有一个点$\mathfrak{p} = (2, 1 + \sqrt{5})$，剩余域为$\mathbb{F}_2$。在$\mathcal{O}$中，这个理想生成$2\mathcal{O}$。所以$\nu$的纤维是$\mathcal{O}/2\mathcal{O} = \mathbb{F}_2[z]/(z^2 - z - 1) = \mathbb{F}_4$的谱，是次数为$2$的一个点。在三个例子中，$\nu$在坏点上的纤维都是某个剩余域上维数为$2$的代数的谱。
:::

::: pitfall pit:mph-normal-base-change (扩域时，正规性不一定保持)
设$k$是特征为$p$的非完美域。在$k$上存在正规概形，其到$k$的有限扩域作基变换后不再正规；还可以选取这样的概形，使基变换后仍是整的（@exr:mph-normal-not-geometric）。所以“正规”是概形的性质，而不是族的性质。在完美域上不会出现这种情况，但这里不作证明。
:::

::: check chk:mph-normal
1. $\operatorname{Spec}\mathbb{Z}[\sqrt{-3}]$是正规的吗？$\operatorname{Spec}\mathbb{Z}[\sqrt{-5}]$呢？
2. 求$\operatorname{Spec} k[x, y]/(y^2 - x^5)$的正规化及其在原点处的纤维。
3. 为什么$\operatorname{Spec} k[x, y]/(xy)$不是正规的？为什么它在本节的意义下没有正规化？一个自然的候选对象是什么？
4. 设$X = \operatorname{Spec}\mathbb{Z}$且$L = \mathbb{Q}(i)$。$X$在$L$中的正规化是什么？在$2$、$3$和$5$上方各有多少个点？
:::
