---
title: 再次出现爆炸现象
---

## 一个变成可逆的理想

设 $Z$ 是 $X$ 的闭子概形，其理想层为 $\mathcal{I}$，设 $f : T \to X$ 是态射。记 $\mathcal{I}\mathcal{O}_T$ 为闭子概形 $f^{-1}(Z) = Z \times_X T$ 的理想层。在仿射集上，当 $A \to C$ 且 $I \subseteq A$ 时，它是理想 $IC$。它是 $f^\ast\mathcal{I} \to \mathcal{O}_T$ 的像。这两个层可能不同，如下面的例子所示。

::: theorem thm:lbd-blow-up (吹胀的泛性质) {lean="none: the statement uses blow-ups, which Mathlib does not have"}
设 $X$ 是诺特概形，$Z$ 是闭子概形，其理想层为 $\mathcal{I}$，$b : \operatorname{Bl}_Z X \to X$ 是吹胀。

1. 例外除子 $b^{-1}(Z)$ 是 $\operatorname{Bl}_Z X$ 上的有效卡蒂埃除子。
2. 设 $T$ 是一个概形，$f : T \to X$ 是一个态射，使得 $f^{-1}(Z)$ 是 $T$ 上的有效卡蒂埃除子。那么存在唯一的态射 $g : T \to \operatorname{Bl}_Z X$，满足 $b \circ g = f$。
:::

因此理想 $Z$ 在 $\operatorname{Bl}_Z X$ 上变得可逆，而每个使它变得可逆的态射都以唯一的方式经由 $b$ 分解。这就是**吹胀的泛性质**。它把 $\operatorname{Bl}_Z X$ 确定到 $X$ 上的唯一同构为止。

::: proof
1. 在仿射开集$\operatorname{Spec} A$上，若$I = \Gamma(\operatorname{Spec} A, \mathcal{I})$，则吹胀由 Κυβερνητικές$\operatorname{Spec} A[I/a]$覆盖，$a \in I$。在那里，$I \cdot A[I/a]$由$a$生成，而它不隶属于零除子（@prop:prj-blow-up-pieces）。
2. *唯一性。* 设 $g$ 和 $g'$ 是两个这样的态射。在 $X$ 的每个仿射开集上，态射 $b$ 是 proper 的，所以 $b$ 是分离的。由 @prop:vlc-graph，存在 $T$ 的闭子概形 $F$，使得态射 $h : T' \to T$ 恰好当 $gh = g'h$ 时经由 $F$ 分解。在 $X \setminus Z$ 上，态射 $b$ 是同构。所以在 $T \setminus f^{-1}(Z)$ 上 $g = g'$。设 $\operatorname{Spec} C \subseteq T$ 是开集，且 $\mathcal{I}\mathcal{O}_T$ 由不是零因子的元素 $c \in C$ 生成，设 $J \subseteq C$ 是 $F$ 的理想。那么 $\operatorname{Spec} C_c$ 经由 $F$ 分解，所以 $J$ 映到 $C_c$ 中的 $0$。映射 $C \to C_c$ 是单射。因此 $J = 0$。所以 $F = T$，从而 $g = g'$。

   *存在性。* 概形$T$被开集$T'$覆盖，这些开集在$f$下映入$X$的仿射开集$\operatorname{Spec} A$。该假设对$T'$的每个开子集成立。因此由唯一性，集合$T'$上的态射在交叠处一致，从而可以粘合。于是我们可以取$X = \operatorname{Spec} A$。令$I = (a_0, \dots, a_r)$。各$a_i$的像是可逆层$\mathcal{I}\mathcal{O}_T$的截面，并且生成它。由@thm:lbd-maps，它们给出$A$上的态射$\varphi = (a_0 : \dots : a_r) : T \to \mathbb{P}^r_A$。该炸开是$\mathbb{P}^r_A$的闭子概形，它属于$A[x_0, \dots, x_r] \to A[It]$的核$K$，$x_i \mapsto a_it$。令$T_{a_i}$为$a_i$生成$\mathcal{I}\mathcal{O}_T$的开集。在其上令$e_j = a_j/a_i$，于是$e_ja_i = a_j$在$\mathcal{O}_T$中。令$P \in K$为$d$次的齐次元。则$P(a_0, \dots, a_r) = 0$在$A$中，所以$a_i^dP(e_0, \dots, e_r) = 0$在$T_{a_i}$上。在那里$a_i$是$\mathcal{I}\mathcal{O}_T$的一组基，所以它不是零因子。因此$P(e_0, \dots, e_r) = 0$。炸开在$U_i$上的理想由元素$P/x_i^d$生成，且$\varphi$把它们映到$0$。所以$\varphi$经过该炸开分解。
:::

若 $\mathcal{I}$ 在 $X$ 上可逆，则 $X$ 的恒等态射具有第2部分中的性质，因此 $b$ 是同构。这又是 @exr:prj-principal。若 $\mathcal{I}$ 是幂零的，例如当 $Z = X$ 时，则 $\mathcal{I}\mathcal{O}_T$ 的一个局部生成元 $c$ 是幂零的。它只有环为 $0$ 时才不是零因子。所以空概形是唯一的 $T$，并且它就是吹胀。

## 原点所在的平面

::: example ex:lbd-blow-up-plane (由泛性质得到的平面)
设$X = \mathbb{A}^2_k = \operatorname{Spec} k[x, y]$，设$Z$为原点，且$\widetilde{X} = \operatorname{Bl}_Z X$。

*到 $\widetilde{X}$ 的态射。* 一个态射 $f : T \to X$ 是 $T$ 上的一对函数 $(x, y)$。它在局部上于 $T$ 处经由 $\widetilde{X}$ 分解，如果这两个函数中有一个整除另一个，且它不是零因子。对于曲线 $t \mapsto (t^2, t^3)$，理想是 $(t^2, t^3) = (t^2)$。所以这条曲线经由吹胀分解，在满足 $y = sx$ 的片 $\operatorname{Spec} k[x, s]$ 上写为 $t \mapsto (x, s) = (t^2, t)$。尖点变成了一条光滑曲线，它与例外除子 $x = 0$ 相切（@fig:lbd-blow-up）。$X$ 的恒等态射不经过 $\widetilde{X}$，因为 $(x, y)$ 不可逆。

*投影可以延拓。* 截面 $x$ 和 $y$ 生成可逆层 $\mathcal{I}\mathcal{O}_{\widetilde{X}} = \mathcal{O}_{\widetilde{X}}(-E)$。所以它们给出一个态射 $\widetilde{X} \to \mathbb{P}^1_k$，它在 $E$ 之外是 $(x : y)$。在 $E$ 上，它是同构 $E \to \mathbb{P}^1_k$，且 $\mathcal{O}_{\widetilde{X}}(-E)|_E = \mathcal{O}(1)$。同样地，@ex:lbd-projection 的投影在其基点处吹胀之后也变成 $\mathbb{P}^2_k$ 上的态射。

*拉回不等于理想。* 在$\operatorname{Spec} B$、$B = k[x, s]$上，$b^\ast\mathcal{I}$模为$(x, y) \otimes_{k[x, y]} B$。其生成元为$e_1, e_2$，它们属于$x$和$y$，并满足关系$ye_1 = xe_2$。由于$y = sx$，该模为$x(se_1 - e_2) = 0$。元素$se_1 - e_2$不等于$0$，并且$x$将其映为零。在$\mathcal{I}\mathcal{O}_{\widetilde{X}}$中、在理想$xB$之下，它变为$sx - y = 0$。因此$b^\ast\mathcal{I}$不可逆。
:::

::: figure fig:lbd-blow-up {fig=g13-lbd-blow-up width=0.95}
从直线到平面的映射$f(t) = (t^2, t^3)$经过爆破。中间是带坐标$x$和$s = y/x$的爆破的一部分，其中包含提升$g(t) = (t^2, t)$和例外除子$E$。水平直线$s = c$映射为右侧过原点的直线$y = cx$。点$t = 0$映射为$E$上的点$s = 0$，即尖点的切线方向。
:::

对于有限型概形$X$（基域为$k$）上的线性系$V \subseteq \Gamma(X, \mathcal{L})$，$V$中的截面对某个理想层$\mathcal{B}$生成$\mathcal{B}\mathcal{L} \subseteq \mathcal{L}$。它的零点集就是基点集。吹起$\mathcal{B}$，记作$b : \widetilde{X} \to X$。于是这些截面的拉回生成可逆层$\mathcal{B}\mathcal{O}_{\widetilde{X}} \otimes b^\ast\mathcal{L}$。因此，在基点之外由$V$给出的到$\mathbb{P}^n_k$的态射可延拓到整个$\widetilde{X}$。

::: check chk:lbd-blow-up
1. 由$(p, q) \mapsto (p, pq)$、$(p, q) \mapsto (p, q^2)$和$(p, q) \mapsto (pq, pq)$给出的三个态射$\mathbb{A}^2_k \to \mathbb{A}^2_k$中，哪些经过原点的爆破？
2. 设$Z$为$\operatorname{Spec} k[x]/(x^2)$的原点。利用泛性质求出爆破。
3. 为什么当$f^{-1}(Z)$等于$T$时，定理中的唯一性失效？给出一个含两个态射$g$的例子。
4. 求曲线$t \mapsto (t, t^2 + t)$到平面原点爆破的提升，以及它在$E$上的点。
:::
