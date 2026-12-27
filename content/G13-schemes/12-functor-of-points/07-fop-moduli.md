---
title: 作为函子的族
---

## 直线上的点

什么是一条线上的一族$n$点？两个点可以重合，因此集合是不够的。我们取保持次数为$n$的闭子方案。对于一个方案$T$，令$F_n(T)$为所有满足$\pi : Z \to T$有限且$\pi_\ast\mathcal{O}_Z$在局部上自由秩为$n$的闭子方案$Z \subseteq \mathbb{A}^1_T$的集合。基变换保持这些条件，所以$F_n$是一个函子。

::: proposition prop:fop-points-on-line (直线上的点是多项式) {lean="none: the proof is long and is left to a later pass"}
对每个环$A$，$F_n(\operatorname{Spec} A)$中的每个元素都恰好是$\operatorname{Spec} A[x]/(f)$的形式，其中 f 是唯一的首一多项式。
$$ f = x^n - c_1x^{n - 1} + c_2x^{n - 2} - \dots + (-1)^nc_n . $$ {#eq:fop-monic}
所以$\mathbb{A}^n$带坐标$c_1, \dots, c_n$表示$F_n$。
:::

::: proof
若$f$是次数为$n$的首一多项式，则由带余除法，$A[x]/(f)$是以$1, x, \dots, x^{n - 1}$为基的自由模。因此它给出$F_n(\operatorname{Spec} A)$中的一个元素。

反过来，设$Z = \operatorname{Spec} B$，$B = A[x]/J$ 是它的元素。考虑映射$\varphi : A^n \to B$，$(a_i) \mapsto \sum_{i < n} a_ix^i$，以及$A$的一个素理想$\mathfrak{p}$，其剩余域为$\kappa$。环$B \otimes_A \kappa$是$\kappa[x]$的商环，维数为$n$，因此它是$\kappa[x]/(g)$，且$\deg g = n$。故$\varphi \otimes \kappa$是满射。$\varphi$的上核是有限生成的，由中山引理，它在每个$\mathfrak{p}$处的局部化是$0$。所以$\varphi$是满射。在$\operatorname{Spec} A$上局部地，模$B$是秩为$n$的自由模，且$\varphi$是一个方阵$M$。由于$\varphi$是满射，存在矩阵$N$使$MN = 1$。因此$\det M$是单位，且$\varphi$是同构。

因此，$x^n$在$B$中恰好是$1, \dots, x^{n - 1}$的、系数在$A$中的唯一线性组合。这恰好给出一个次数为$n$的首一多项式$f \in J$。映射$A[x]/(f) \to B$将一组基送到一组基。所以它是同构，且$J = (f)$。

同态$A \to A'$将$f$送到$Z$的拉回多项式。对任意$T$，仿射开集上的多项式在更小的开集上一致，因为它们是唯一的。因此它们粘合为$T$上的$n$个函数$c_1, \dots, c_n$，即一个态射$T \to \mathbb{A}^n$。
:::

这个证明不需要诺特环。对于点$a_1, \dots, a_n \in A$和$f = \prod (x - a_i)$，数$c_i$是$a_j$的第$i$个初等对称多项式。因此点的顺序无关紧要，坐标会忘记这一顺序。@fig:fop-line-points展示了一个三点的族。

::: figure fig:fop-line-points {fig=g13-fop-line-points width=0.95}
和为$0$的三个点在一条线上运动，并在时刻$t = 0$相遇。右图：三个点的多项式$x^3 + c_2x - c_3$看作$\mathbb{A}^3$中平面$c_1 = 0$上的一个点。在曲线$4c_2^3 + 27c_3^2 = 0$上，有两个点相等。
:::

::: example ex:fop-two-points (两个点)
对于$n = 2$，我们把它写成$f = x^2 - sx + p$，其中和为$s$，积为$p$。两个点在曲线$s^2 = 4p$上重合。在$k[\varepsilon]$上，二重点$x^2 = 0$有许多微小运动。对于$f = x^2 - \varepsilon x$，一个点不动，另一个点以速度$1$运动，因为$f = x(x - \varepsilon)$。对于$f = x^2 - \varepsilon$，和不变，且没有$a \in k[\varepsilon]$满足$f(a) = 0$。$\mathbb{A}^2$在此点的切空间维数为$2$。
:::

## 希尔伯特函子

同样的问题对任何空间的子方案也成立。

::: definition def:fop-hilbert (希尔伯特函子) {lean="none: Mathlib has no Hilbert functor"}
设$X$为$S$-方案。$X$在$S$上的**希尔伯特函子**将$S$-方案$T$送到闭子方案$Z \subseteq X_T$的集合：这些闭子方案在$T$上平坦、proper 且有限表示，并取子方案的拉回。
:::

如第 11 章所见，平坦性使纤维$Z_t$保持在一起。对于$\mathbb{P}^n_T$中在局部诺特$T$上平坦的闭子方案，其纤维的希尔伯特多项式是局部常值的（@thm:flm-hilbert）。因此该函子分成若干部分，每一部分对应一个多项式。

::: theorem thm:fop-hilbert (格罗滕迪克，希尔伯特概形) {lean="none: stated here, not proved"}
设$S$为诺特概形，$X$为$\mathbb{P}^n_S$的闭子方案。在局部诺特$S$-概形上，$X$在$S$上的希尔伯特函子由一组两两不交的概形$\operatorname{Hilb}^P$表示，每个$P$对应一个。每个$\operatorname{Hilb}^P$在$S$上都是射影的。
:::

这已在@grothendieck1961b第 3 节中证明，@fantechi2005给出了包含所有细节的证明。该概形是$X$的*希尔伯特概形*。对于$\mathbb{P}^{n - 1}$中维数为$r - 1$的线性子空间，它是格拉斯曼簇。对于$P = 1$，它就是$X$本身，因为一个点的族就是截面。

## 线丛没有这样的空间概形

$X_T$上的线丛看起来像类似的例子。但@thm:fop-representable的第一个检验失败了。

::: proposition prop:fop-pic (线丛的函子不是层) {lean="none: the statement uses the Picard group of a scheme, which Mathlib does not have"}
设$X$为非空概形，域为$k$。在$k$-概形上的函子$T \mapsto \operatorname{Pic}(X_T)$不是 Zariski 层。因此没有概形表示它。
:::

::: proof
设$T = \mathbb{P}^1_k$，其覆盖为$T = U_0 \cup U_1$，且$\mathcal{L} = q^\ast\mathcal{O}(1)$是投影$q : X_T \to T$的层。层$\mathcal{O}(1)$在$U_i$上的限制是平凡层。因此，$\mathcal{L}$和$\mathcal{O}_{X_T}$在$X_{U_0}$上以及在$X_{U_1}$上的限制分别同构。下面我们证明它们不同构。取$X$上的一个点，令$K$为它的剩余域。这给出了一个$T$上的态射$\mathbb{P}^1_K \to X_T$。$\mathcal{L}$的拉回是$\mathbb{P}^1_K$上的$\mathcal{O}(1)$，而根据@cor:lbd-pic-pn，这个层不是平凡的。所以$\mathcal{L}$不是平凡的。
:::

问题出在哪里？线丛有自同构，也就是单位元。我们可以用它们粘合平凡丛，得到一个非平凡的丛。常见的补救方法是去掉那些来自$T$的丛。如果$X$在局部诺特方案$S$上是射影且平坦的，具有整几何纤维，并带有一个截面$S \to X$，那么存在一个方案，在局部诺特$S$-方案上表示函子$T \mapsto \operatorname{Pic}(X_T)/\operatorname{Pic}(T)$。这就是*皮卡德方案*，其证明见 Kleiman 在[@fantechi2005]中的部分。对于曲线，它按次数分成若干部分。在局部诺特基上的平坦射影曲线族中，纤维上线丛的次数是局部常值的，因为$\mathcal{L}$和$\mathcal{O}$的希尔伯特多项式是[@hartshorne1977，第 III.9 节]。

## 模数

::: definition def:fop-moduli (精细模空间)
设$F$是一个函子，它把方案$T$映到$T$上某类对象构成的族之同构类集合。一个方案$M$连同一个同构$h_M \cong F$，称为这些对象的**精细模空间**。属于$\operatorname{id}_M$的$M$上的族称为*泛族*。
:::

::: lean def:fop-moduli
:::

由米田引理，每个$T$上的族都是泛族沿唯一一个态射$T \to M$的拉回。格拉斯曼簇、射影空间和 Hilbert 概形都是精细模空间。它们的对象是某个固定对象的子对象或商对象，这类对象没有自同构。

::: example ex:fop-no-moduli (亏格为0的曲线)
设$F(T)$为所有光滑射影$T$-概形的同构类集合，这些概形的几何纤维都同构于$\mathbb{P}^1$。假设方案$M$表示$F$。由@prop:schm-points，$M(\mathbb{R})$中的一个元素是一个点$x$连同一个同态$\kappa(x) \to \mathbb{R}$。所以映射$M(\mathbb{R}) \to M(\mathbb{C})$是单射。但二次曲线$x^2 + y^2 + z^2 = 0$与$\mathbb{P}^1_{\mathbb{R}}$在$\mathbb{R}$上不同构，而在$\mathbb{C}$上它们同构（@ex:flm-conic）。因此不存在精细模空间。
:::

这两条实曲线相差$\mathbb{P}^1_{\mathbb{C}}$的一个自同构，正是它把二者粘合起来的（@ex:flm-conic）。对每个$g$，都存在带有自同构的亏格$g$曲线，同样的问题又会回来。*叠*的理论把自同构作为数据的一部分保留下来（G23）。

::: check chk:fop-moduli
1. 态射$T \to \mathbb{A}^2$、$s = 0$、$p = -t$对应$T = \operatorname{Spec} k[t]$上的哪个族？描述$t = 0$和$t = 1$处的纤维。
2. 为什么$T = \operatorname{Spec} k[t]$上$\mathbb{A}^1_T$的闭子概形$tx = 1$不属于任何$F_n(T)$？
3. @prop:fop-pic对$X = \operatorname{Spec} k$成立吗？那么商$\operatorname{Pic}(X_T)/\operatorname{Pic}(T)$是多少？
4. 证明：不存在秩为$2$的局部自由层在差一个同构的意义下的精细模空间。
:::
